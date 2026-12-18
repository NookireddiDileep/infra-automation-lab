# BASH-009 — Strict mode, traps and error handling (and where `set -e` lies)

> **In one sentence:** by default Bash **keeps going after errors**, so production scripts start with `set -euo pipefail` and a `trap` for cleanup, but you must also know the places where `set -e` silently does *not* stop, or you'll trust it too much.

**Level:** L3 · Production. **Builds on:** [BASH-004](BASH-004-conditions-and-tests.md), [BASH-006](BASH-006-arguments-functions-getopts.md). **Next:** BASH-010 — logging, locking, idempotency.

---

## 1. The idea in plain words

A default Bash script is a **driver who ignores warning lights**: a failed `cd` and it carries on deleting files in the wrong folder. Strict mode is the dashboard that **stops the car** when a light comes on. `trap` is the **seatbelt**: whatever happens, cleanup runs.

## 2. The three options

| Option | Stops the script when… | Without it |
| --- | --- | --- |
| `set -e` (errexit) | A command fails (non-zero) | Carries on |
| `set -u` (nounset) | You use an unset variable | Uses an empty string |
| `set -o pipefail` | **Any** command in a pipeline fails | Only the last one counts |

```bash
#!/usr/bin/env bash
set -euo pipefail
```

The classic disaster it prevents:

```bash
cd "$BACKUP_DIR"        # fails: folder missing (or BACKUP_DIR unset)
rm -rf ./*              # without -e/-u: runs in whatever folder you were in
```

## 3. Where `set -e` does NOT stop you

| Situation | Example | Why |
| --- | --- | --- |
| Command in an `if`, `while`, `until` test | `if grep -q x f; then` | A failing test is expected |
| Left of `&&` or `\|\|` | `false && echo hi` | Same reason |
| Negated with `!` | `! false` | |
| Inside `$(…)` assigned with `local` / `export` / `declare` | `local v=$(false)` | The status is `local`'s (0). Split it: `local v; v=$(false)` |
| Inside a function called from an `if` or `\|\|` | `myfn \|\| warn` | errexit is off for the whole call |
| Pipeline without `pipefail` | `false \| true` | Last command wins |

```mermaid
flowchart TB
    C["command fails"] --> Q1{"inside if / while / && / || / !?"}
    Q1 -- yes --> GO["script continues"]
    Q1 -- no --> Q2{"inside local/export x=$(…)?"}
    Q2 -- yes --> GO
    Q2 -- no --> Q3{"in a pipeline and no pipefail, not last?"}
    Q3 -- yes --> GO
    Q3 -- no --> STOP["script exits (ERR trap, then EXIT trap)"]
```

**Rule:** strict mode is a safety net, not error handling. Check the things that matter explicitly.

### Expected failures

```bash
count=$(grep -c ERROR app.log || true)   # grep returns 1 when there are no matches
if ! out=$(oc get ns "$ns" 2>&1); then echo "no namespace: $out" >&2; fi
: "${CLUSTER:?CLUSTER must be set}"      # works well with set -u
```

## 4. trap: cleanup and error reports

```bash
tmpdir=$(mktemp -d)
cleanup() { rm -rf "$tmpdir"; }
trap cleanup EXIT                                         # always, on any exit

on_err() { echo "ERROR line $1: '$2' exited $3" >&2; }
trap 'on_err "$LINENO" "$BASH_COMMAND" "$?"' ERR
set -E      # (errtrace) so the ERR trap also fires inside functions

trap 'echo "interrupted"; exit 130' INT TERM
```

| Signal / pseudo | When |
| --- | --- |
| `EXIT` | Always when the shell exits (normal, error, `exit`) |
| `ERR` | A command fails where `set -e` would apply |
| `INT` | Ctrl+C |
| `TERM` | `kill PID`, systemd stop |
| `KILL` (9) | **Can't be trapped**; cleanup won't run |

### Retries with backoff

```bash
retry() {                    # retry 5 oc get co
  local n=$1; shift; local i
  for ((i=1; i<=n; i++)); do
    "$@" && return 0
    echo "attempt $i/$n failed: $*" >&2
    sleep $(( 2 ** i ))
  done
  return 1
}
```

## 5. Try it yourself

**L1. The disaster, safely**

```bash
cat > /tmp/nostrict.sh <<'EOF'
cd /nonexistent
echo "still running in: $(pwd)"
EOF
bash /tmp/nostrict.sh
sed -i '1i set -euo pipefail' /tmp/nostrict.sh; bash /tmp/nostrict.sh; echo "exit=$?"
```

**L2. Find the holes in `set -e`**

```bash
cat > /tmp/holes.sh <<'EOF'
set -euo pipefail
f() { local v=$(false); echo "hole 1: local hid the failure"; }
f
g() { false; echo "hole 2: called from ||, errexit off"; }
g || true
if false; then :; fi; echo "fine: if test"
echo "end"
EOF
bash /tmp/holes.sh
```

**L3. `pipefail`**

```bash
bash -c 'set -e; false | true; echo "no pipefail: continued"'
bash -c 'set -eo pipefail; false | true; echo "never printed"'; echo "exit=$?"
```

**L4. Traps always clean up**

```bash
cat > /tmp/trap.sh <<'EOF'
set -euo pipefail
tmp=$(mktemp); trap 'echo "cleanup $tmp"; rm -f "$tmp"' EXIT
trap 'echo "ERR at line $LINENO: $BASH_COMMAND" >&2' ERR
echo data > "$tmp"
false
EOF
bash /tmp/trap.sh; echo "exit=$?"
```

Then run it again and press Ctrl+C during a `sleep 10` you add. Does cleanup run? What about `kill -9`?

**L5. `retry`**: use the function on `ls /tmp/flag` while another terminal creates `/tmp/flag` after 5 seconds.

## 6. Real production scenarios

**S1. A backup script reported success but wrote an empty file** — `mysqldump … | gzip > file.gz`: dump failed, gzip succeeded. `set -o pipefail` and check the size afterwards.

**S2. Temp files filling `/tmp` from a script killed every night** — no `trap … EXIT`. Use `mktemp` + trap.

**S3. A script stopped on `grep` "failing" when there was nothing to find** — `grep` returns 1 for no matches. Use `|| true` where "no match" is normal.

**S4. Upgrade gate passed although `oc` wasn't logged in** — `status=$(oc get co …)` inside `local` hid the failure. Separate `local` and the assignment, and check `oc whoami` first.

## 7. Interview questions

1. **What does `set -euo pipefail` do, each part?** Exit on error, error on unset variables, a pipeline fails if any stage fails.
2. **Name places where `set -e` doesn't stop the script.** `if`/`while` tests, `&&`/`||`, `!`, `local x=$(…)`, functions called from a condition.
3. **Guarantee cleanup?** `trap cleanup EXIT` (not for SIGKILL).
4. **Why does `grep` break strict-mode scripts?** Exit 1 on no match.
5. **Retry with backoff in Bash?** A loop with `"$@"`, `sleep $((2**i))`, return 1 at the end.

## Done when

- [ ] Every script I write starts with strict mode and an EXIT trap
- [ ] I can list four `set -e` holes from memory
- [ ] L1–L5 done
