# BASH-003 — Variables, quoting and the order of expansions

> **In one sentence:** Bash rewrites every line through a fixed sequence of expansions before running it, and **unquoted variables get split into words and treated as wildcards**, which is the cause of most broken scripts, so the rule is: *quote every expansion unless you want splitting*.

**Level:** L1 · Scripter. **Builds on:** [BASH-001](BASH-001-what-a-shell-is-and-how-a-command-runs.md), [BASH-002](BASH-002-files-paths-permissions-redirection-pipes.md). **Next:** BASH-004 — conditions and tests.

---

## 1. The idea in plain words

A variable is a **labelled box** holding text. `$NAME` means "open the box and pour the text here". The trouble: when Bash pours *unquoted* text, it then **cuts it at spaces** and **expands any `*` or `?`** in it, so one box can become many arguments, or a list of files you never meant.

Double quotes are a **lid**: `"$NAME"` pours the text as exactly one argument, whatever's inside.

## 2. Variables

```bash
host=node-01                 # no spaces around =
count=3
readonly CLUSTER=ocp-prod    # can't be changed
export KUBECONFIG=~/kc       # copied into child processes (BASH-001)
unset count
echo "$host ${host}-backup"  # braces when text follows
```

Everything is text. Integer maths uses `$(( ))`: `next=$((count + 1))`, `((count++))`.

### Special variables

| Variable | Meaning |
| --- | --- |
| `$0` | Script name |
| `$1 … $9`, `${10}` | Positional arguments |
| `$#` | Number of arguments |
| `"$@"` | All arguments, **each kept separate** (use this) |
| `"$*"` | All arguments joined into one string |
| `$?` | Exit code of the last command |
| `$$` | PID of this shell |
| `$!` | PID of the last background job |

### Arrays

```bash
nodes=(node-01 node-02 "node 03")
echo "${nodes[0]}"         # first
echo "${#nodes[@]}"        # count: 3
for n in "${nodes[@]}"; do echo "[$n]"; done   # 3 items, spaces kept
declare -A owner=([web]=teamA [db]=teamB)      # associative (Bash 4+)
echo "${owner[db]}"
mapfile -t lines < hosts.txt                   # file → array, one line each
```

## 3. The order of expansions

Bash applies these **in order**, then removes quotes and runs the command:

```mermaid
flowchart TB
    A["1. Brace  {a,b} {1..5}"] --> B["2. Tilde  ~ → /home/dileep"]
    B --> C["3. Parameter, command, arithmetic<br/>$VAR  $(cmd)  $((1+2))  (left to right)"]
    C --> D["4. Word splitting<br/>(only on UNQUOTED results, by $IFS)"]
    D --> E["5. Pathname (glob)  * ? [..]<br/>(only on UNQUOTED words)"]
    E --> F["6. Quote removal → run"]
```

Steps 4 and 5 are where the damage happens, and **double quotes switch both off**.

### Quoting rules

| Quote | Expands `$VAR`, `$(cmd)`? | Splits / globs? | Use for |
| --- | --- | --- | --- |
| none | yes | **yes** | Almost never on variables |
| `"double"` | yes | no | Every variable and `$(…)` |
| `'single'` | no | no | Literal text: `awk '{print $1}'`, JSONPath |
| `$'…'` | escapes like `\n`, `\t` | no | `IFS=$'\n'` |

### Parameter expansion: string tools built in

| Syntax | Result (with `f=/var/log/app.log.1`) |
| --- | --- |
| `${f##*/}` | `app.log.1` (like `basename`) |
| `${f%/*}` | `/var/log` (like `dirname`) |
| `${f%.*}` | `/var/log/app.log` (drop last suffix) |
| `${f/log/LOG}` | `/var/LOG/app.log.1` (first match) |
| `${#f}` | `18` (length) |
| `${NS:-default}` | `default` if `NS` unset or empty |
| `${NS:?NS must be set}` | exit with that message if unset/empty |
| `${NS,,}` / `${NS^^}` | lower / upper case |

`${VAR:?msg}` is a one-line guard for required settings in every ops script.

## 4. Try it yourself

**L1. One variable, many arguments**

```bash
f="my report.txt"; touch "$f"
ls -l $f        # what does ls receive?
ls -l "$f"
printf '[%s]\n' $f
printf '[%s]\n' "$f"
```

**L2. A variable that globs**

```bash
cd /tmp && touch a.conf b.conf
pattern="*.conf"
echo $pattern       # files!
echo "$pattern"     # text
```

**L3. `"$@"` vs `$*`**

```bash
show() { printf '[%s] ' "$@"; echo; printf '[%s] ' $*; echo; printf '[%s] ' "$*"; echo; }
show "node 01" node-02
```

**L4. Parameter expansion on a real path**

```bash
img=quay.io/org/app:1.4.2
echo "${img##*:}"   "${img%:*}"   "${img#*/}"
unset NS; echo "${NS:-openshift-ingress}"
( : "${NS:?NS must be set}" ) ; echo "exit: $?"
```

**L5. Arrays from command output, safely**

```bash
mapfile -t pods < <(printf 'web-1\nweb 2\ndb-0\n')
echo "count=${#pods[@]}"; printf '<%s>\n' "${pods[@]}"
```

Compare with `pods=($(printf 'web-1\nweb 2\ndb-0\n'))`. Why is the count different?

## 5. Real production scenarios

**S1. `rm -rf $DIR/` deletes the wrong thing** — if `DIR` is empty, the command becomes `rm -rf /`. Guard: `rm -rf -- "${DIR:?}/"` (stops if empty).

**S2. File names with spaces break a backup loop** — `for f in $(ls)` splits names. Use globs directly (`for f in /data/*.log`) or `find … -print0 | while IFS= read -r -d '' f` (BASH-005).

**S3. JSONPath or awk fields come out empty** — double quotes let Bash expand `$1` or `{.items[*]}` first. Use single quotes for code meant for another tool.

**S4. A password with `$` or `!` in it breaks a script** — the shell expanded it. Read secrets from a file or environment and always quote: `"$PASS"`. Never put secrets in the command line (they show in `ps`).

## 6. Interview questions

1. **Why quote variables?** To stop word splitting and globbing on their values.
2. **`"$@"` vs `"$*"`?** Separate words vs one joined string.
3. **In what order does Bash expand?** Brace, tilde, parameter/command/arithmetic, word splitting, globbing, quote removal.
4. **How do you require a variable to be set?** `${VAR:?message}`.
5. **Get the file name from a path without `basename`?** `${path##*/}`.
6. **Why `mapfile -t` instead of `arr=($(cmd))`?** It splits on lines only, with no globbing.

## Done when

- [ ] I quote by default and can explain every place I don't
- [ ] L1–L5 done, results explained
- [ ] I can write the S1 guard from memory
