# BASH-013 — Bash for OpenShift: `oc` + `jq` triage and pre/post-check gates

> **In one sentence:** on the bastion, Bash glues `oc` and `jq` into **repeatable checks**: a 30-second cluster triage, and **gates** that say GO / NO-GO before and after a change, so a human decides on facts, not on a scroll of terminal output.

**Level:** L4 · Platform. **Builds on:** [BASH-008](BASH-008-find-xargs-sort-jq.md) (jq), [BASH-009](BASH-009-strict-mode-traps-error-handling.md)–[BASH-011](BASH-011-cron-vs-systemd-timers.md). **Next:** BASH-014 — fleet operations.
**Related:** daily labs [day-003 pod triage](../../daily-labs/day-003-pod-triage/README.md), [day-010 upgrade gate](../../daily-labs/day-010-clusteroperator-mcp-upgrade-gate/README.md) (same problems solved in four languages).

---

## 1. The idea in plain words

A pilot doesn't "look around the cockpit" before take-off; they run a **checklist**, and every item is pass or fail. An OpenShift change (upgrade, MachineConfig, node drain) deserves the same:

```mermaid
flowchart LR
    PRE["Pre-check gate<br/>COs, nodes, MCPs, etcd, PDBs, certs"] -->|GO| CH["Change<br/>(upgrade / drain / MC)"]
    PRE -->|NO-GO| STOP["Stop: fix first"]
    CH --> POST["Post-check gate<br/>same checks + compare with before"]
    POST -->|OK| DONE["Close change"]
    POST -->|diff| RB["Investigate / roll back"]
```

## 2. Rules for scripts that talk to a cluster

| Rule | How |
| --- | --- |
| Know **which** cluster you're on | Print `oc whoami --show-server` and context; refuse if it doesn't match an expected name |
| Fail fast if not logged in | `oc whoami &>/dev/null \|\| die "not logged in"` |
| Fetch once, parse many times | `oc get pods -A -o json > "$tmp/pods.json"`, then several `jq` queries |
| Parse JSON, not table columns | `-o json` + `jq`, or `-o jsonpath` |
| Read-only by default | Gates only `get`; changes go through `run()` dry-run (BASH-010) |
| Time-bound every wait | `oc wait --for=condition=Ready --timeout=300s`, or a `SECONDS` loop |
| Exit codes mean something | 0 = GO, 1 = NO-GO, 2 = usage error, 3 = can't reach cluster |
| Use a dedicated, least-privilege identity for automation | A ServiceAccount token with a read-only ClusterRole, not your admin login |

## 3. The 30-second triage

```bash
#!/usr/bin/env bash
set -euo pipefail
oc whoami &>/dev/null || { echo "not logged in" >&2; exit 3; }
echo "== $(oc whoami --show-server)  $(oc get clusterversion version -o jsonpath='{.status.desired.version}')"

echo "== ClusterOperators not Available=True/Progressing=False/Degraded=False"
oc get co -o json | jq -r '.items[] | . as $co
  | ([.status.conditions[] | {(.type): .status}] | add) as $c
  | select($c.Available!="True" or $c.Degraded=="True" or $c.Progressing=="True")
  | "\($co.metadata.name)  A=\($c.Available) P=\($c.Progressing) D=\($c.Degraded)"'

echo "== Nodes not Ready or unschedulable"
oc get nodes -o json | jq -r '.items[]
  | select(([.status.conditions[] | select(.type=="Ready")][0].status != "True") or (.spec.unschedulable==true))
  | .metadata.name'

echo "== MachineConfigPools updating or degraded"
oc get mcp -o json | jq -r '.items[]
  | ([.status.conditions[] | {(.type): .status}] | add) as $c
  | select($c.Updated!="True" or $c.Degraded=="True")
  | "\(.metadata.name) updated=\($c.Updated) degraded=\($c.Degraded) machines=\(.status.readyMachineCount)/\(.status.machineCount)"'

echo "== Pods not Running/Succeeded"
oc get pods -A -o json | jq -r '.items[]
  | select(.status.phase!="Running" and .status.phase!="Succeeded")
  | "\(.metadata.namespace)/\(.metadata.name) \(.status.phase)"' | head -20

echo "== Pending CSRs"
oc get csr -o json | jq -r '.items[] | select((.status.conditions // []) | length == 0) | .metadata.name'
```

The `([.status.conditions[] | {(.type): .status}] | add)` trick turns a conditions list into one object, so you can write `$c.Degraded` instead of searching the list each time.

## 4. A pre/post-check gate

```bash
gate() {                                   # gate pre|post
  local phase=$1 fail=0 out="$STATE/$1"
  mkdir -p "$out"
  oc get co -o json        > "$out/co.json"
  oc get nodes -o json     > "$out/nodes.json"
  oc get mcp -o json       > "$out/mcp.json"
  oc get pods -A -o json   > "$out/pods.json"

  check "all COs healthy"      "$(bad_cos "$out/co.json")"        || fail=1
  check "all nodes Ready"      "$(bad_nodes "$out/nodes.json")"   || fail=1
  check "no MCP updating"      "$(bad_mcps "$out/mcp.json")"      || fail=1
  check "no PDB blocks drains" "$(blocking_pdbs)"                 || fail=1

  if [[ $phase == post ]]; then
    diff <(not_running "$STATE/pre/pods.json") <(not_running "$out/pods.json") \
      && echo "OK   no new failing pods" || { echo "FAIL new failing pods (above)"; fail=1; }
  fi
  (( fail == 0 )) && echo "RESULT: GO" || echo "RESULT: NO-GO"
  return "$fail"
}
check() { if [[ -z $2 ]]; then echo "OK   $1"; else echo "FAIL $1:"; sed 's/^/       /' <<<"$2"; return 1; fi; }
```

Saving **pre** and **post** snapshots as files gives you evidence for the change record and lets you `diff` instead of remembering.

A PDB blocks a drain when `status.disruptionsAllowed == 0`:

```bash
blocking_pdbs() { oc get pdb -A -o json | jq -r '.items[] | select(.status.disruptionsAllowed==0) | "\(.metadata.namespace)/\(.metadata.name)"'; }
```

## 5. Try it yourself

All read-only; safe on a shared training cluster.

**L1.** Run the triage script; time it (`time`). Then break one thing in your own project (a pod with a bad image) and see it listed.
**L2.** Write `bad_cos`, `bad_nodes`, `bad_mcps`, `not_running` as functions taking a JSON file, using the jq above.
**L3.** Build the gate with `pre` and `post`; run `pre`, delete a pod in your project, run `post`: does the diff show it as a change (or not, because it was recreated)?
**L4.** Make the gate refuse to run against a cluster whose API URL doesn't contain an expected name (`-c lab`).
**L5.** Run the triage from a systemd timer every 15 minutes, logging to the journal (BASH-011).
**L6.** Test the gate without a cluster: put a fake `oc` on PATH that `cat`s saved JSON files (BASH-012).

## 6. Real production scenarios

**S1. An upgrade started with one MCP still updating** — the pre-check would have said NO-GO. Gate every change.

**S2. Node drain hung for an hour** — a PDB with `disruptionsAllowed: 0`. Check PDBs before draining; always use `--timeout`.

**S3. A script ran against production instead of the lab** — current context was wrong. Print and assert the server/cluster name before any action.

**S4. "Is everything back?" after maintenance, argued by eye** — save pre/post snapshots and diff them.

## 7. Interview questions

1. **What do you check before an OpenShift upgrade?** COs healthy, nodes Ready, MCPs updated, no pending CSRs, PDBs that would block drains, etcd health, operator compatibility.
2. **Why `-o json` + jq in scripts?** Stable fields, conditions, and no breakage when columns change.
3. **How do you make a cluster script safe?** Assert the cluster, read-only by default, dry-run for changes, timeouts, least-privilege identity.
4. **How do you prove a change didn't break anything?** Pre/post snapshots and a diff.

## Done when

- [ ] Triage script runs in < 30 s and is shellcheck-clean
- [ ] Gate with pre/post and diff works, tested with a fake `oc`
