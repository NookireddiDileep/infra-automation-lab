# BASH-014 — Fleet operations: parallel SSH, timeouts, retries and safe patch orchestration

> **In one sentence:** running a command on 400 servers is easy; doing it **safely** means limiting how many run at once, bounding every call with a timeout, collecting results per host, and moving in **waves** that stop when failures cross a threshold.

**Level:** L4 · Platform. **Builds on:** [BASH-005](BASH-005-loops-and-reading-input.md) (ssh in loops), [BASH-009](BASH-009-strict-mode-traps-error-handling.md), [BASH-010](BASH-010-logging-locking-idempotency.md). **Next:** BASH-015 — Bash internals.
**Bridge:** this is the manual version of what Ansible does (`forks`, `serial`, `max_fail_percentage`, ANS-008). Knowing it in Bash shows *why* Ansible works the way it does.

---

## 1. The idea in plain words

Patching a fleet is like **reopening lanes on a motorway after roadworks**: you don't open all lanes at once. You open one, watch traffic, then the next, and you close them all again if something goes wrong.

```mermaid
flowchart LR
    L["host list"] --> C["canary: 1–2 hosts"]
    C -->|healthy| W1["wave 1: 10%"]
    W1 -->|failures < 5%| W2["wave 2: 30%"]
    W2 -->|failures < 5%| W3["rest"]
    C -->|unhealthy| S["STOP"]
    W1 -->|too many failures| S
    W2 -->|too many failures| S
```

## 2. SSH for automation

```bash
SSH_OPTS=(-n -o BatchMode=yes -o ConnectTimeout=5 -o ServerAliveInterval=10
          -o ServerAliveCountMax=3 -o StrictHostKeyChecking=yes)
ssh "${SSH_OPTS[@]}" "$host" 'cmd'
```

| Option | Why |
| --- | --- |
| `-n` | Don't read the loop's stdin (BASH-005 S1) |
| `BatchMode=yes` | Never prompt for a password: fail instead |
| `ConnectTimeout=5` | Don't hang on dead hosts |
| `ServerAlive*` | Detect a connection that died mid-run |
| `StrictHostKeyChecking=yes` | Don't silently trust a changed key (manage `known_hosts` properly) |

Wrap the whole remote call in `timeout`: `timeout 600 ssh … 'dnf -y update'` (exit 124 = timed out).

## 3. Parallel runs with results per host

```bash
run_one() {                                  # run_one HOST → writes $RES/HOST.out and $RES/HOST.rc
  local h=$1 rc=0
  local -a opts=(-n -o BatchMode=yes -o ConnectTimeout=5 -o ServerAliveInterval=10 -o ServerAliveCountMax=3)
  timeout 300 ssh "${opts[@]}" "$h" "$REMOTE_CMD" >"$RES/$h.out" 2>&1 || rc=$?
  echo "$rc" >"$RES/$h.rc"
}
export -f run_one
export REMOTE_CMD='uptime' RES=/tmp/fleet-results
mkdir -p "$RES"

grep -vE '^\s*(#|$)' hosts.txt | xargs -P 10 -I{} bash -c 'run_one "$1"' _ {}

total=$(ls "$RES"/*.rc | wc -l); ok=$(grep -lx 0 "$RES"/*.rc | wc -l)
echo "OK $ok / $total"
grep -Lx 0 "$RES"/*.rc | xargs -r -n1 basename | sed 's/\.rc$//'      # failed hosts
```

- `-P 10` = at most 10 at once (Ansible calls this **forks**).
- One output file and one exit-code file **per host**: easy to grep, easy to attach to a change.
- Tools that do this for you: `pdsh`, `parallel-ssh` (`pssh`), GNU `parallel`. Ansible does it with inventories and modules.

## 4. Waves with a failure threshold

```bash
mapfile -t hosts < <(grep -vE '^\s*(#|$)' hosts.txt)
canary=("${hosts[@]:0:2}"); rest=("${hosts[@]:2}")
wave_size=$(( (${#rest[@]} + 9) / 10 ))           # ~10% per wave
max_fail_pct=5

run_wave() {                                        # run_wave host…
  local h failed=0
  printf '%s\n' "$@" | xargs -P 10 -I{} bash -c 'run_one "$1"' _ {}
  for h in "$@"; do [[ $(<"$RES/$h.rc") == 0 ]] || ((failed++)); done
  info "wave: ${#@} hosts, $failed failed"
  (( failed * 100 / $# <= max_fail_pct ))
}

run_wave "${canary[@]}" || die "canary failed, stopping"
for ((i=0; i<${#rest[@]}; i+=wave_size)); do
  run_wave "${rest[@]:i:wave_size}" || die "failure threshold crossed at wave starting $i"
done
```

## 5. A safe patch run per host

The remote side follows the same pre → act → post shape as BASH-013:

1. **Pre-check:** disk space in `/var` and `/boot`, repos reachable, no other `dnf` running, app health OK.
2. **Act:** `dnf -y update --security` (or the full update the change approved), record `rpm -qa --last | head`.
3. **Reboot if needed:** `needs-restarting -r` (from `dnf-utils`/`yum-utils`) exits 1 when a reboot is required; reboot, then wait for SSH with a bounded loop.
4. **Post-check:** kernel version, failed units (`systemctl --failed`), app health, time sync.
5. **Report:** one line per host into a CSV for the change record.

## 6. Try it yourself

Use 3–4 small VMs, containers with sshd, or `localhost` aliases in `~/.ssh/config`.

**L1.** Run `uptime` on all hosts sequentially, then with `xargs -P`; compare times.
**L2.** Add a dead host (wrong IP): without `ConnectTimeout` how long does it hang? With it?
**L3.** Collect per-host `.out`/`.rc` files and print the failed-host list.
**L4.** Implement waves with a canary and a 25% threshold; make one host fail and prove the run stops.
**L5.** Write the remote patch-check part (pre and post only, no real update) and produce the CSV report.

## 7. Real production scenarios

**S1. One hung host blocked the whole patch window** — no timeouts. `ConnectTimeout`, `ServerAlive*`, and `timeout` around every remote call.

**S2. A bad repo config broke all 400 hosts at once** — no canary or waves. Canary first; threshold per wave.

**S3. Nobody could tell which hosts were done** — results only on screen. Per-host files + CSV report.

**S4. The run asked for a password on host 37 and froze** — `BatchMode=yes` makes it fail fast instead.

**S5. When to stop using Bash for this** — once you need inventories, variables per group, templates and idempotent modules: move to Ansible (ANS-008, ANS-010). Keep Bash for quick read-only checks.

## 8. Interview questions

1. **Run a command on 500 servers safely?** Limited parallelism, timeouts, per-host results, canary and waves with a failure threshold.
2. **Why `BatchMode=yes` and `-n`?** No password prompts; don't consume the loop's stdin.
3. **How do you know a server needs a reboot after patching?** `needs-restarting -r`.
4. **What's the Ansible equivalent of waves and threshold?** `serial` and `max_fail_percentage`.

## Done when

- [ ] L1–L5 done
- [ ] I can explain my real patching process as this wave model, with numbers from work
