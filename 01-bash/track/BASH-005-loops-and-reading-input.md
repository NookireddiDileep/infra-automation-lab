# BASH-005 — Loops and reading input safely

> **In one sentence:** use `for` over **lists you already have** (arrays, globs, ranges) and `while IFS= read -r` over **lines of input**, never `for x in $(cat file)`, which splits on every space and expands wildcards.

**Level:** L1 · Scripter. **Builds on:** [BASH-003](BASH-003-variables-quoting-expansions.md), [BASH-004](BASH-004-conditions-and-tests.md). **Next:** BASH-006 — arguments and functions.
**My session note:** [week01 Wed — loops](../week01-foundations/wed-loops.md).

---

## 1. The idea in plain words

A loop is a **checklist you walk down**. The question is only *where the checklist comes from*:

| The list is… | Use |
| --- | --- |
| A fixed set of words or an array | `for x in a b c` / `for x in "${arr[@]}"` |
| Files matching a pattern | `for f in /var/log/*.log` |
| Numbers | `for i in {1..5}` or `for ((i=1; i<=n; i++))` |
| **Lines** from a file or a command | `while IFS= read -r line; do …; done < file` |
| "Until something becomes true" | `until oc get pod x &>/dev/null; do sleep 5; done` |

## 2. Why `while IFS= read -r` is the standard

```bash
while IFS= read -r line || [[ -n $line ]]; do
  printf '[%s]\n' "$line"
done < hosts.txt
```

| Piece | Why |
| --- | --- |
| `IFS=` | Keep leading/trailing spaces |
| `-r` | Keep backslashes as-is |
| `\|\| [[ -n $line ]]` | Still process a last line with no newline at the end |
| `< hosts.txt` after `done` | Feed the whole loop from the file |

Split fields as you read: `while IFS=: read -r user _ uid _; do …; done < /etc/passwd`.

### The pipe-into-while trap

```bash
count=0
oc get pods --no-headers | while read -r name _; do ((count++)); done
echo "$count"     # 0 !  the loop ran in a subshell (a pipe stage)
```

Fix with **process substitution**, so the loop runs in your shell:

```bash
while read -r name _; do ((count++)); done < <(oc get pods --no-headers)
```

```mermaid
flowchart LR
    subgraph bad["cmd | while …"]
      A1["oc get pods"] --> B1["while loop<br/>(child process: changes lost)"]
    end
    subgraph good["while … < <(cmd)"]
      A2["oc get pods<br/>(child)"] -- "/dev/fd/63" --> B2["while loop<br/>(your shell: changes kept)"]
    end
```

### Loop control

`break` (leave), `continue` (next item), `break 2` (leave two levels). A loop's output can be redirected as a whole: `done > report.txt`.

### Loops that read stdin by accident

`ssh`, `ffmpeg` and some others read stdin and **swallow the rest of your list**:

```bash
while read -r host; do ssh "$host" uptime; done < hosts.txt   # stops after 1 host!
while read -r host; do ssh -n "$host" uptime; done < hosts.txt   # -n: don't read stdin
# or: ssh "$host" uptime < /dev/null
```

## 3. Try it yourself

**L1. `for $(cat)` vs `while read`**

```bash
printf 'node-01\nnode 02\n*\n' > /tmp/list.txt
for x in $(cat /tmp/list.txt); do echo "[$x]"; done
while IFS= read -r x; do echo "[$x]"; done < /tmp/list.txt
```

**L2. Skip blanks and comments**

```bash
printf 'node-01\n\n# old\nnode-02\n' > /tmp/hosts.txt
while IFS= read -r h; do
  [[ -z $h || $h == \#* ]] && continue
  echo "check $h"
done < /tmp/hosts.txt
```

**L3. The subshell trap**

Run both versions of the counter in section 2 against `printf 'a\nb\nc\n'` and compare.

**L4. Wait until ready, with a timeout**

```bash
deadline=$((SECONDS + 30))
until [[ -f /tmp/ready ]]; do
  (( SECONDS >= deadline )) && { echo "timed out"; break; }
  sleep 2
done &
sleep 5; touch /tmp/ready; wait
```

**L5. Files with spaces and newlines**

```bash
mkdir -p /tmp/fl && touch "/tmp/fl/a b.log" /tmp/fl/c.log
find /tmp/fl -name '*.log' -print0 | while IFS= read -r -d '' f; do echo "<$f>"; done
```

**L6. Your `ping_check.sh`**: rewrite it to read hosts with `while IFS= read -r`, skip comments, use `ping -c1 -W1`, and print a summary `UP=n DOWN=m` (counters must survive the loop).

## 4. Real production scenarios

**S1. "The loop only processed the first host"** — a command inside read stdin (ssh, `oc rsh`, `kubectl exec -i`). Use `ssh -n` or `< /dev/null`.

**S2. Counters are zero after the loop** — pipe-into-while subshell. Use `< <(cmd)` or `shopt -s lastpipe` (scripts only).

**S3. A retry loop that never ends** — no timeout. Always bound waits with `SECONDS` or a counter, and exit non-zero on timeout.

**S4. A loop that runs `oc` 500 times is slow** — fetch once (`oc get pods -A -o json`) and loop over parsed data (BASH-008).

## 5. Interview questions

1. **Why not `for line in $(cat file)`?** Splits on all whitespace and globs; loses empty lines.
2. **What do `IFS=` and `-r` do in `read`?** Keep spaces; keep backslashes.
3. **Why is a variable empty after `cmd | while …`?** The loop ran in a subshell.
4. **Your SSH loop stops after one host. Why?** ssh read the loop's stdin.
5. **Handle file names with newlines?** `find -print0` + `read -r -d ''`.

## Done when

- [ ] I write `while IFS= read -r` from memory
- [ ] L1–L6 done, `ping_check.sh` rewritten
- [ ] I can explain S1 and S2 in one sentence each
