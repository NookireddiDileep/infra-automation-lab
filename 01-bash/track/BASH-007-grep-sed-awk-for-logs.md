# BASH-007 — `grep`, `sed` and `awk` for logs

> **In one sentence:** `grep` **finds** lines, `sed` **edits** lines, `awk` **computes over columns**, and chaining the three answers most "what happened between 02:00 and 02:15?" questions in one line, faster than opening the file.

**Level:** L2 · Ops-ready. **Builds on:** [BASH-002](BASH-002-files-paths-permissions-redirection-pipes.md) (pipes). **Next:** BASH-008 — find, xargs, jq.

---

## 1. The idea in plain words

Think of a huge logbook:

- **grep** = a highlighter: "show me only lines with `ERROR`".
- **sed** = a correction pen: "replace this word everywhere", "delete these lines".
- **awk** = a calculator with columns: "count errors per hour", "sum column 5 where column 3 is `node-02`".

## 2. grep

| Option | Does |
| --- | --- |
| `-i` | Ignore case |
| `-v` | Lines that **don't** match |
| `-E` | Extended regex (`+`, `?`, `\|`, `()` without backslashes) |
| `-F` | Fixed string, no regex (fast, safe for dots) |
| `-w` | Whole word |
| `-c` | Count matching lines |
| `-n` | Line numbers |
| `-o` | Print only the matching part |
| `-A3 -B2 -C2` | Context after / before / both |
| `-r` / `-l` | Recursive / only file names |
| `-q` | Quiet: just the exit code (for `if`) |

```bash
grep -E 'ERROR|FATAL' app.log | grep -v 'healthcheck'
grep -c 'Out of memory' /var/log/messages
journalctl -u kubelet --since "-1h" | grep -iE 'evict|pressure'
oc get pods -A --no-headers | grep -vE 'Running|Completed'
```

## 3. sed

```bash
sed -n '100,120p' big.log                      # print lines 100–120
sed -n '/02:00:/,/02:15:/p' app.log            # from first match to second
sed 's/password=[^ ]*/password=****/g' app.log # mask secrets
sed -i.bak 's/^#\?PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config  # edit in place, keep backup
sed '/^\s*#/d; /^\s*$/d' chrony.conf           # drop comments and blank lines
```

`-i` changes the file. Always use `-i.bak` on servers (or copy first), and check with `diff`.

## 4. awk

awk reads each line, splits it into fields `$1 … $NF` (on spaces by default, `-F` to change), runs your pattern → action pairs, and can keep totals in arrays.

```text
awk  'PATTERN { ACTION }'   file
       │          └─ print, sum, count…
       └─ which lines: /regex/, $3 > 80, NR > 1
```

| Built-in | Meaning |
| --- | --- |
| `$0` | Whole line |
| `$1, $2 … $NF` | Fields; `$NF` = last |
| `NR` | Line number |
| `NF` | Number of fields |
| `-F:` / `FS` | Field separator |
| `BEGIN{}` / `END{}` | Run before / after all lines |

```bash
df -hP | awk 'NR>1 && $5+0 >= 80 {print $6, $5}'                     # filesystems ≥ 80%
awk '{print $1}' access.log | sort | uniq -c | sort -rn | head        # top client IPs
awk '/ERROR/ {split($2,t,":"); c[t[1]]++} END {for (h in c) print h":00", c[h]}' app.log | sort   # errors per hour
oc get pods -A --no-headers | awk '$5 > 5 {print $1"/"$2, "restarts="$5}'  # restart storms
```

`$5+0` forces a number (`85%` → `85`).

## 5. Choosing

```mermaid
flowchart TB
    Q{"What do you need?"} --> F["Find lines → grep"]
    Q --> E["Change text / pick line ranges → sed"]
    Q --> C["Columns, counts, sums, per-key totals → awk"]
    Q --> J["JSON (oc -o json) → jq (BASH-008)"]
```

## 6. Try it yourself

Create a sample log:

```bash
cat > /tmp/app.log <<'EOF'
2026-12-18 01:58:10 INFO  node-01 started
2026-12-18 02:01:02 ERROR node-02 disk full /var
2026-12-18 02:03:44 WARN  node-01 high load 7.2
2026-12-18 02:05:19 ERROR node-02 disk full /var
2026-12-18 02:10:00 INFO  node-03 healthcheck ok
2026-12-18 03:12:30 ERROR node-03 timeout password=abc123
EOF
```

**L1.** Count `ERROR` lines; show them with 1 line of context.
**L2.** Print only the 02:00–02:15 window with `sed`.
**L3.** Mask the password and write a cleaned copy.
**L4.** With `awk`: errors per node; errors per hour.
**L5.** Your server: top 5 processes by memory from `ps aux` using only `awk` and `sort`.
**L6.** On the OpenShift cluster: pods with more than 3 restarts, across all namespaces, in `namespace/pod restarts` format.

<details><summary>Answers to check against</summary>

```bash
grep -c ERROR /tmp/app.log; grep -C1 ERROR /tmp/app.log
sed -n '/ 02:00/,/ 02:15/p' /tmp/app.log      # note: needs a line that matches the end
sed 's/password=[^ ]*/password=****/' /tmp/app.log > /tmp/app.clean.log
awk '$3=="ERROR"{c[$4]++} END{for(n in c) print n, c[n]}' /tmp/app.log
awk '$3=="ERROR"{split($2,t,":"); c[t[1]]++} END{for(h in c) print h, c[h]}' /tmp/app.log | sort
ps aux --sort=-%mem | awk 'NR>1 && NR<=6 {print $2, $4"%", $11}'
oc get pods -A --no-headers | awk '$5+0 > 3 {print $1"/"$2, $5}'
```
</details>

Note on L2: a `sed` range runs until a line matches the end pattern; if none matches, it prints to the end of file. For time windows, `awk '$2 >= "02:00" && $2 < "02:15"'` is safer.

## 7. Real production scenarios

**S1. "What happened in the 10 minutes before the outage?"** — `journalctl --since "02:00" --until "02:15" -p warning` or `awk` on the timestamp column; then count by unit or node.

**S2. Masking secrets before sharing logs with a vendor** — `sed -E 's/(password|token|secret)=[^ ]+/\1=****/gI'` before attaching to a case.

**S3. A `sed -i` that broke sshd** — always `sed -i.bak`, then `sshd -t` (config test) before `systemctl reload sshd`.

**S4. `grep 10.0.0.1` matched `10.0.0.12` and `10a0b0c1`** — dots are regex wildcards. Use `grep -Fw 10.0.0.1`.

## 8. Interview questions

1. **Count error lines per hour from a log in one line.** `awk` with `split` on the time field and an array.
2. **Edit a config in place safely?** `sed -i.bak`, diff, validate, then reload.
3. **Print the last column of each line?** `awk '{print $NF}'`.
4. **Why `grep -F`?** No regex: literal dots, faster.
5. **Lines 100–120 of a 10 GB file without opening it?** `sed -n '100,120p;120q'` (the `q` stops reading early).

## Done when

- [ ] L1–L6 done without the answers
- [ ] I can write an "errors per hour" or "top N" one-liner in under 2 minutes
