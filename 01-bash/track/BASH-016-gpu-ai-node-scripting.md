# BASH-016 — GPU / AI node scripting: `nvidia-smi` queries and node readiness checks

> **In one sentence:** a GPU node is "ready" only when **hardware, driver, container runtime and Kubernetes** all agree it has working GPUs, and a short Bash check that asks each layer in turn finds which one is lying, which is the first skill of AI-infrastructure operations.

**Level:** L5 · Expert, layer 6 of my stack (AI infrastructure). **Builds on:** [BASH-007](BASH-007-grep-sed-awk-for-logs.md), [BASH-013](BASH-013-bash-for-openshift.md).
**Theory behind it:** the NVIDIA GPU Operator section in core-engineering CE-008 ([openshift-lab-records](https://github.com/NookireddiDileep/openshift-lab-records/blob/main/core-engineering/CE-008-operators-from-scratch.md)).
**No GPU?** Every lab below has a sample-file version; the parsing is the skill, and saved outputs behave the same.

---

## 1. The idea in plain words

Four layers must line up, like a **relay race** where each runner hands the baton to the next:

```mermaid
flowchart LR
    H["1 Hardware<br/>lspci: NVIDIA card present"] --> D["2 Driver<br/>nvidia-smi works,<br/>no XID errors"]
    D --> R["3 Container runtime<br/>toolkit exposes /dev/nvidia*"]
    R --> K["4 Kubernetes<br/>node advertises nvidia.com/gpu"]
    K --> P["GPU pods schedule and run"]
```

If pods can't get GPUs, check the layers **left to right**; the first one that fails is the problem.

## 2. The commands per layer

| Layer | Check | Healthy looks like |
| --- | --- | --- |
| 1 Hardware | `lspci -nn \| grep -i nvidia` | One line per GPU, vendor `10de` |
| 2 Driver | `nvidia-smi` | Table with every GPU; no "No devices were found" |
| 2 Driver | `nvidia-smi -q -d ECC,TEMPERATURE` | No uncorrectable ECC errors; temps in range |
| 2 Driver | `journalctl -k \| grep -i xid` | Nothing new; XID errors mean the GPU or driver faulted |
| 3 Runtime | `ls /dev/nvidia*` | `nvidia0…N`, `nvidiactl`, `nvidia-uvm` |
| 4 Kubernetes | `oc get node N -o jsonpath='{.status.allocatable.nvidia\.com/gpu}'` | Number = physical GPUs (or MIG slices) |
| 4 Kubernetes | `oc get pods -n nvidia-gpu-operator -o wide` | Driver, toolkit, device-plugin, validator pods Running on the node |

### Machine-readable queries

`nvidia-smi` has a stable CSV interface: use it in scripts, never the pretty table.

```bash
nvidia-smi --query-gpu=index,name,uuid,temperature.gpu,utilization.gpu,memory.used,memory.total,ecc.errors.uncorrected.volatile.total \
           --format=csv,noheader,nounits
```

```text
0, NVIDIA A100-SXM4-80GB, GPU-1a2b…, 41, 87, 61234, 81920, 0
1, NVIDIA A100-SXM4-80GB, GPU-3c4d…, 79, 99, 80011, 81920, 2
```

`nvidia-smi --help-query-gpu` lists every field.

## 3. A GPU health check script

```bash
#!/usr/bin/env bash
# gpu-health.sh — check every GPU on this node; exit 0 healthy, 1 problems, 3 no driver
set -euo pipefail
MAX_TEMP=${MAX_TEMP:-85}
MAX_MEM_PCT=${MAX_MEM_PCT:-95}
SRC=${SRC:-}                      # set SRC=sample.csv to test without a GPU

query() {
  if [[ -n $SRC ]]; then cat "$SRC"; return; fi
  command -v nvidia-smi >/dev/null || { echo "nvidia-smi not found: driver layer missing" >&2; exit 3; }
  nvidia-smi --query-gpu=index,name,temperature.gpu,utilization.gpu,memory.used,memory.total,ecc.errors.uncorrected.volatile.total \
             --format=csv,noheader,nounits
}

problems=0
while IFS=', ' read -r idx name temp util used total ecc; do
  [[ -z $idx ]] && continue
  mem_pct=$(( used * 100 / total ))
  status=OK; why=""
  (( temp > MAX_TEMP ))      && { status=WARN; why+=" temp=${temp}C"; }
  (( mem_pct > MAX_MEM_PCT )) && { status=WARN; why+=" mem=${mem_pct}%"; }
  [[ $ecc =~ ^[0-9]+$ ]] && (( ecc > 0 )) && { status=FAIL; why+=" ecc_uncorrected=$ecc"; }
  printf 'GPU%-2s %-4s util=%3s%% mem=%3s%% temp=%sC%s\n' "$idx" "$status" "$util" "$mem_pct" "$temp" "$why"
  [[ $status == OK ]] || problems=1
done < <(query)

if [[ -z $SRC ]] && journalctl -k --since "-1h" 2>/dev/null | grep -qi 'NVRM: Xid'; then
  echo "FAIL: XID errors in the kernel log in the last hour"; problems=1
fi
exit "$problems"
```

Note `IFS=', '`: the CSV separates fields with a comma and a space, so both characters split. **This version has a deliberate bug** for lab L3: GPU names contain spaces (`NVIDIA A100-SXM4-80GB`), so they split into several fields and shift every value after them; under `set -e` the arithmetic on a non-number then stops the script. Finding and fixing it is the exercise.

## 4. The Kubernetes side

```bash
# GPUs per node: capacity vs allocatable vs requested by pods
oc get nodes -o json | jq -r '.items[]
  | select(.status.capacity["nvidia.com/gpu"] != null)
  | "\(.metadata.name) capacity=\(.status.capacity["nvidia.com/gpu"]) allocatable=\(.status.allocatable["nvidia.com/gpu"])"'

oc get pods -A -o json | jq -r '.items[]
  | select(.status.phase=="Running")
  | {node: .spec.nodeName, gpus: ([.spec.containers[].resources.limits["nvidia.com/gpu"] // "0" | tonumber] | add)}
  | select(.gpus > 0) | "\(.node) \(.gpus)"' | awk '{s[$1]+=$2} END {for (n in s) print n, "gpus_in_use=" s[n]}'

# GPU nodes NFD labelled but with no allocatable GPUs = device plugin or driver problem
oc get nodes -l feature.node.kubernetes.io/pci-10de.present=true -o json | jq -r '.items[]
  | select((.status.allocatable["nvidia.com/gpu"] // "0") == "0") | .metadata.name'
```

## 5. Try it yourself

Sample data for machines without a GPU:

```bash
cat > /tmp/gpus.csv <<'EOF'
0, NVIDIA A100-SXM4-80GB, 41, 87, 61234, 81920, 0
1, NVIDIA A100-SXM4-80GB, 88, 99, 80011, 81920, 2
2, NVIDIA A100-SXM4-80GB, 39, 0, 0, 81920, [N/A]
EOF
```

**L1.** Run the four-layer checks on a GPU machine (a cloud GPU VM for an hour is enough), or read them and predict the healthy output.
**L2.** Run `SRC=/tmp/gpus.csv bash gpu-health.sh`. Which GPUs are flagged and why? What's the exit code?
**L3.** The script above has a parsing bug with GPU names. Prove it with the sample file and fix it (hint: `IFS=','` then trim, or drop `name` from the query).
**L4.** `[N/A]` appears in real output (no ECC support, or MIG mode). Make the script handle any non-numeric value without crashing under `set -e`.
**L5.** Write the jq report "node, GPUs allocatable, GPUs requested by running pods, free" for the cluster (or saved JSON).
**L6.** Turn `gpu-health.sh` into a systemd timer that logs to the journal every 5 minutes (BASH-011).

## 6. Real production scenarios

**S1. GPU pods `Pending`: `Insufficient nvidia.com/gpu`, but the node has 8 GPUs** — layer 4 shows `allocatable` 0: device plugin pod not running, often because the driver pod failed first. Walk the layers left to right.

**S2. Training jobs slow on one node only** — one GPU at 88°C throttling, or uncorrected ECC errors. Per-GPU health check, then drain and replace.

**S3. After a cluster upgrade, driver pods `CrashLoopBackOff`** — the new RHCOS kernel needs a matching driver build. Check driver pod logs; driver/kernel compatibility is a pre-upgrade gate item (BASH-013).

**S4. XID errors in the kernel log** — the GPU or driver faulted. Note the XID number and GPU, drain the node, and follow NVIDIA's XID guidance or open a hardware case.

## 7. Interview questions

1. **GPU pods won't schedule. How do you find the broken layer?** Hardware → driver → runtime → Kubernetes resource, left to right, with one command each.
2. **Why `--query-gpu … --format=csv` in scripts?** Stable machine-readable output; the table changes.
3. **What are XID errors?** GPU/driver fault reports in the kernel log.
4. **How do you see GPU allocation across a cluster?** Node `allocatable["nvidia.com/gpu"]` and pod `limits["nvidia.com/gpu"]` with jq.

## Done when

- [ ] I can name the four layers and the one check for each, from memory
- [ ] `gpu-health.sh` fixed (L3, L4), tested against sample files
- [ ] The cluster GPU report (L5) works on saved JSON
