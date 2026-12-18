# PY-013 — GPU / AI tooling: `nvidia-smi` and DCGM metrics, capacity reports

> **In one sentence:** GPUs are the most expensive resource in an AI cluster, so the platform team needs tools that answer **"which GPUs are busy, idle, hot or broken, and who is using them?"**, and Python joins three sources to answer it: `nvidia-smi` on nodes, **DCGM metrics** in Prometheus, and **pod GPU requests** from the Kubernetes API.

**Level:** L5 · layer 6 of my stack (AI infrastructure). **Builds on:** [PY-010](PY-010-kubernetes-python-client.md), [PY-011](PY-011-prometheus-http-api.md). **Bash version:** [BASH-016](../../01-bash/track/BASH-016-gpu-ai-node-scripting.md). **Theory:** GPU Operator section of core-engineering CE-008.

---

## 1. Three views of the same GPUs

```mermaid
flowchart LR
    N["Node: nvidia-smi<br/>(per GPU: util, memory, temp, ECC)"] --> R["Python report"]
    D["Prometheus: DCGM exporter metrics<br/>(DCGM_FI_DEV_GPU_UTIL, FB_USED, …)"] --> R
    K["Kubernetes API: pods with<br/>limits nvidia.com/gpu, node allocatable"] --> R
    R --> O["idle-but-allocated GPUs,<br/>hot/faulty GPUs, usage per namespace"]
```

| Question | Best source |
| --- | --- |
| Is GPU 3 on node-07 healthy right now? | `nvidia-smi` on the node (or DCGM) |
| How busy were GPUs over the last week? | DCGM metrics in Prometheus (`query_range`) |
| Who **has** the GPUs (allocated)? | Kubernetes API: pod `limits["nvidia.com/gpu"]` |
| Allocated but idle (waste)? | Join Kubernetes allocation with DCGM utilisation |

## 2. Parsing `nvidia-smi` properly

```python
import csv, io, subprocess

FIELDS = ["index", "name", "uuid", "temperature.gpu", "utilization.gpu",
          "memory.used", "memory.total", "ecc.errors.uncorrected.volatile.total"]

def read_gpus(source: str | None = None) -> list[dict]:
    """Return one dict per GPU. `source` = path to saved CSV output, for tests/offline use."""
    if source:
        text = open(source).read()
    else:
        text = subprocess.run(
            ["nvidia-smi", f"--query-gpu={','.join(FIELDS)}", "--format=csv,noheader,nounits"],
            capture_output=True, text=True, timeout=30, check=True).stdout
    gpus = []
    for row in csv.reader(io.StringIO(text), skipinitialspace=True):   # handles names with spaces (BASH-016's bug)
        g = dict(zip(FIELDS, row))
        for k in FIELDS[3:]:
            g[k] = int(g[k]) if g[k].strip().isdigit() else None          # "[N/A]" → None
        gpus.append(g)
    return gpus
```

(Add `from __future__ import annotations` for Python 3.9.)

The CSV reader fixes the name-with-spaces problem from BASH-016 for free: one reason this job moves from Bash to Python.

## 3. DCGM metrics (on OpenShift with the GPU Operator)

| Metric | Meaning |
| --- | --- |
| `DCGM_FI_DEV_GPU_UTIL` | GPU utilisation % |
| `DCGM_FI_DEV_FB_USED` / `DCGM_FI_DEV_FB_FREE` | Framebuffer (GPU memory) used / free, MiB |
| `DCGM_FI_DEV_GPU_TEMP` | Temperature °C |
| `DCGM_FI_DEV_POWER_USAGE` | Power, watts |
| `DCGM_FI_DEV_XID_ERRORS` | Last XID error code |

Labels typically include the GPU index/UUID, the node (`Hostname`), and, when pod mapping is enabled, `namespace`/`pod`. Check the labels on your cluster with `/api/v1/series?match[]=DCGM_FI_DEV_GPU_UTIL`.

```python
util_7d = prom_query(s, base, 'avg_over_time(DCGM_FI_DEV_GPU_UTIL[7d])')            # PY-011
idle = [(m.get("Hostname"), m.get("gpu"), v) for m, v in util_7d if v < 10]
```

## 4. Allocated vs used: the waste report

```python
def gpu_allocations(core):
    alloc = []
    for p in core.list_pod_for_all_namespaces(field_selector="status.phase=Running").items:
        n = sum(int((c.resources.limits or {}).get("nvidia.com/gpu", 0)) for c in p.spec.containers)
        if n:
            alloc.append({"ns": p.metadata.namespace, "pod": p.metadata.name,
                          "node": p.spec.node_name, "gpus": n})
    return alloc
```

Join allocations with DCGM utilisation per pod (or per node when pod labels aren't available) and list **pods holding GPUs at < 10% average utilisation for 24 h**: the first conversation to have with a team before buying more GPUs.

## 5. Try it yourself

Sample data so no GPU is needed:

```bash
cat > /tmp/gpus.csv <<'EOF'
0, NVIDIA A100-SXM4-80GB, GPU-aaaa, 41, 87, 61234, 81920, 0
1, NVIDIA A100-SXM4-80GB, GPU-bbbb, 88, 99, 80011, 81920, 2
2, NVIDIA A100-SXM4-80GB, GPU-cccc, 39, 0, 0, 81920, [N/A]
EOF
```

**L1.** `read_gpus("/tmp/gpus.csv")`; print a health table flagging temp > 85, memory > 95% and ECC > 0.
**L2.** Write pytest tests for `read_gpus` covering `[N/A]` and names with spaces.
**L3.** With saved pod JSON containing `nvidia.com/gpu` limits, build the allocation table per namespace.
**L4.** Build the "allocated but idle" join from two saved inputs (allocations + a saved DCGM query response).
**L5.** On a GPU VM or a cluster with the GPU Operator: run L1 live and query DCGM metrics for real.

## 6. Real production scenarios

**S1. "We need 16 more GPUs"** — the waste report shows 12 allocated GPUs idle for a week; reclaim first.

**S2. Jobs on one node slow for days** — DCGM temperature/power history shows throttling; hardware ticket.

**S3. A Bash GPU check broke on a new GPU model name** — CSV parsing in Python is robust to spaces and `[N/A]`.

## 7. Interview questions

1. **How do you find idle GPUs in a Kubernetes cluster?** Join pod GPU limits with DCGM utilisation over time.
2. **Which metrics matter for GPU health?** Utilisation, memory used, temperature, power, ECC and XID errors.
3. **Why move GPU tooling from Bash to Python?** Robust parsing, joins across sources, tests, API clients.

## Done when

- [ ] L1–L4 done offline with tests; L5 when GPU access is available
