# BASH-008 — `find`, `xargs`, `sort`/`uniq`/`cut` and `jq` for `oc -o json`

> **In one sentence:** `find` picks files by any property, `xargs` turns a list into command arguments (in parallel if you want), `sort | uniq -c` counts anything, and `jq` is to JSON what `awk` is to text, which makes it the main tool for `oc get … -o json`.

**Level:** L2 · Ops-ready. **Builds on:** [BASH-007](BASH-007-grep-sed-awk-for-logs.md). **Next:** BASH-009 — strict mode and traps.

---

## 1. find

```bash
find /var/log -name '*.log' -size +100M                 # big logs
find /tmp -type f -mtime +7 -print                      # older than 7 days (check first!)
find /tmp -type f -mtime +7 -delete                     # …then delete
find /etc -newer /etc/chrony.conf -type f               # changed after a reference file
find / -xdev -type f -perm -4000 2>/dev/null            # SUID files on / only (security audit)
find /data -user 1001 -exec chown appuser: {} +         # fix ownership in bulk
```

| Test | Means |
| --- | --- |
| `-name` / `-iname` | Name pattern (quote it!) |
| `-type f/d/l` | File / folder / symlink |
| `-mtime +7` / `-mmin -30` | Modified > 7 days / < 30 min ago |
| `-size +100M` | Bigger than 100 MiB |
| `-user`, `-perm` | Owner, permission bits |
| `-xdev` | Stay on one file system |
| `-maxdepth N` | Don't go deeper |

`-exec cmd {} +` runs `cmd` with many files at once; `\;` runs once per file (slow). Always run with `-print` before `-delete`.

## 2. xargs

```bash
cat hosts.txt | xargs -I{} ping -c1 -W1 {}                           # one per line
find /var/log -name '*.gz' -mtime +30 -print0 | xargs -0 rm -f       # safe with odd names
xargs -P 8 -I{} ssh -n -o ConnectTimeout=5 {} uptime < hosts.txt    # 8 in parallel
oc get pods -n app -o name | xargs -r oc delete -n app               # -r: do nothing if empty
```

`-0` pairs with `find -print0`; `-r` (`--no-run-if-empty`) avoids running the command with no arguments.

## 3. sort, uniq, cut, wc, head, tail

```bash
cut -d: -f1,7 /etc/passwd            # fields 1 and 7
sort -t, -k3,3nr data.csv            # by column 3, numeric, reverse
sort -u names.txt                    # unique
sort | uniq -c | sort -rn | head     # the "count and rank anything" idiom
sort -V versions.txt                 # version order: 4.9 < 4.10
tail -F /var/log/messages            # follow, survives rotation
wc -l                                # count lines
```

`uniq` only merges **adjacent** duplicates, so sort first.

## 4. jq: JSON in the shell

`oc` and `kubectl` give **JSON**; text columns change between versions, JSON fields don't. jq reads JSON and filters it with a small language:

| jq | Means |
| --- | --- |
| `.items[]` | Each element of the `items` array |
| `.metadata.name` | A field |
| `select(cond)` | Keep only matching elements |
| `\|` | Pipe inside jq |
| `[...]`, `{a: .x}` | Build an array / object |
| `length`, `keys`, `map(f)`, `sort_by(f)`, `group_by(f)` | Built-ins |
| `-r` | Raw strings (no quotes) |
| `@tsv`, `@csv` | Table output |
| `--arg n v` | Pass a shell variable in safely |

```bash
# pods not Running/Succeeded, as namespace/name phase
oc get pods -A -o json | jq -r '.items[]
  | select(.status.phase != "Running" and .status.phase != "Succeeded")
  | "\(.metadata.namespace)/\(.metadata.name) \(.status.phase)"'

# restarts per pod, highest first
oc get pods -A -o json | jq -r '.items[]
  | [.metadata.namespace, .metadata.name, ([.status.containerStatuses[]?.restartCount] | add // 0)]
  | @tsv' | sort -t$'\t' -k3,3nr | head

# ClusterOperators not healthy
oc get co -o json | jq -r '.items[]
  | select(any(.status.conditions[]; (.type=="Degraded" and .status=="True") or (.type=="Available" and .status=="False")))
  | .metadata.name'

# PVCs Pending in one namespace, passing the name in safely
ns=app; oc get pvc -n "$ns" -o json | jq -r --arg ns "$ns" '.items[] | select(.status.phase=="Pending") | "\($ns)/\(.metadata.name)"'
```

`?` (as in `containerStatuses[]?`) means "don't fail if missing". `// 0` gives a default.

**jq vs JSONPath:** `-o jsonpath` is built into `oc` (no install) and good for simple fields; jq handles conditions, `and/or`, grouping and maths. See core-engineering CE-006 in openshift-lab-records for JSONPath.

## 5. Try it yourself

**L1.** Find the 5 largest files under `/var` (`find /var -xdev -type f -printf '%s %p\n' | sort -rn | head -5`). Explain `-xdev`.
**L2.** Delete `*.tmp` files older than 3 days under `/tmp/lab`, with a dry run first.
**L3.** Count login shells in `/etc/passwd` and rank them.
**L4.** Parallel `uptime` on 3 hosts (or `localhost` three times) with `xargs -P`.
**L5.** On sample JSON (or the cluster): list `namespace/name restarts` for pods with restarts > 0, sorted.
**L6.** Make a TSV of nodes: name, Ready status, kubelet version (`.status.nodeInfo.kubeletVersion`).

Sample JSON for practice without a cluster:

```bash
cat > /tmp/pods.json <<'EOF'
{"items":[
 {"metadata":{"namespace":"app","name":"web-1"},"status":{"phase":"Running","containerStatuses":[{"restartCount":0}]}},
 {"metadata":{"namespace":"app","name":"web-2"},"status":{"phase":"Running","containerStatuses":[{"restartCount":7}]}},
 {"metadata":{"namespace":"db","name":"pg-0"},"status":{"phase":"Pending"}}
]}
EOF
jq -r '.items[] | select(.status.phase!="Running") | .metadata.name' /tmp/pods.json
```

## 6. Real production scenarios

**S1. `/var` full at 3 AM** — `du -xh --max-depth=1 /var | sort -h`, then `find … -size +500M`; check deleted-but-open files (BASH-002 S2) before deleting anything.

**S2. "Argument list too long" with `rm /logs/*`** — too many names for one command; use `find … -delete` or `xargs`.

**S3. A script broke after an `oc` upgrade** — it parsed text columns that moved. Parse JSON with jq or JSONPath.

**S4. Bulk delete deleted everything** — `xargs` with an empty input ran `oc delete` with no name filter in some tools. Use `-r`, review the list, and use `--dry-run=client` first.

## 7. Interview questions

1. **Delete files older than 30 days safely?** `find … -mtime +30 -print` first, then `-delete`.
2. **Why `-print0 | xargs -0`?** Names with spaces or newlines.
3. **Count unique values in a column and rank them?** `cut`/`awk` → `sort | uniq -c | sort -rn`.
4. **Why parse `-o json` instead of the table?** Stable fields; columns change.
5. **Filter pods by phase with jq?** `.items[] | select(.status.phase=="Pending")`.

## Done when

- [ ] L1–L6 done
- [ ] I can write the "not Running pods" jq filter from memory
