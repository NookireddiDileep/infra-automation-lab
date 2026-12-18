# BASH-004 — Conditions and tests: exit status, `[[ ]]`, `&&` and `||`

> **In one sentence:** Bash has no true/false values; `if` simply **runs a command and checks its exit code** (0 = true), and `[[ … ]]` is just a command built for testing strings, numbers and files.

**Level:** L1 · Scripter. **Builds on:** [BASH-003](BASH-003-variables-quoting-expansions.md). **Next:** BASH-005 — loops.

---

## 1. The idea in plain words

An `if` in Bash asks one question: **"did this command succeed?"** That's why these all work:

```bash
if grep -q '^node-01' /etc/hosts; then echo "found"; fi
if systemctl is-active --quiet chronyd; then echo "time ok"; fi
if oc whoami &>/dev/null; then echo "logged in"; fi
if [[ -f /etc/chrony.conf ]]; then echo "file exists"; fi
```

`[[ -f file ]]` is a command too. It exits 0 when the test is true.

## 2. How it runs

```mermaid
flowchart LR
    I["if CMD; then A; else B; fi"] --> R["run CMD"]
    R --> S{"exit code 0?"}
    S -- yes --> A["run A"]
    S -- no --> B["run B"]
```

### The test tools

| Form | What it is | Use |
| --- | --- | --- |
| `[[ … ]]` | Bash keyword | **Default in Bash**: no word splitting inside, supports `&&`, `\|\|`, `=~`, patterns |
| `[ … ]` / `test` | POSIX builtin (and `/usr/bin/[`) | Only for `sh`-portable scripts; quote everything |
| `(( … ))` | Arithmetic | Numbers: `(( used > 80 ))` |

### Common tests

| Files | Strings | Numbers (in `[[ ]]`) |
| --- | --- | --- |
| `-e` exists | `-z "$s"` empty | `-eq` `-ne` |
| `-f` regular file | `-n "$s"` not empty | `-lt` `-le` |
| `-d` folder | `"$a" == "$b"` equal | `-gt` `-ge` |
| `-s` not empty | `"$a" != "$b"` | or use `(( a > b ))` |
| `-r` `-w` `-x` | `"$s" == web-*` pattern | |
| `-L` symlink | `"$s" =~ ^node-[0-9]+$` regex | |
| `f1 -nt f2` newer | | |

In `[[ ]]`, a **quoted** right side of `==` is literal text; **unquoted** is a pattern. Regex captures land in `BASH_REMATCH`.

### Short-circuit

```bash
mkdir -p "$dir" && cd "$dir"            # cd only if mkdir worked
command -v jq >/dev/null || { echo "jq missing" >&2; exit 1; }
[[ -r $cfg ]] || die "cannot read $cfg"
```

Careful: `a && b || c` is **not** if/else; `c` runs if `a` **or** `b` fails.

### `case` for many choices

```bash
case "$phase" in
  Running|Succeeded) echo ok ;;
  Pending)           echo waiting ;;
  CrashLoop*|Error)  echo broken ;;
  *)                 echo "unknown: $phase" ;;
esac
```

## 3. Try it yourself

**L1. `if` on any command**

```bash
if ping -c1 -W1 127.0.0.1 >/dev/null; then echo up; else echo down; fi
if ! id nosuchuser &>/dev/null; then echo "user missing"; fi
```

**L2. `[` vs `[[` with an empty or spaced value**

```bash
v=""; [ $v == "" ] && echo eq      # error: why?
[[ $v == "" ]] && echo eq          # fine: why?
v="a b"; [ $v == "a b" ]; echo $?  # "too many arguments"
```

**L3. Number vs string comparison**

```bash
[[ 10 > 9 ]] && echo "string: 10>9" || echo "string: 10<9"
(( 10 > 9 )) && echo "number: 10>9"
```

**L4. Regex with captures**

```bash
img=quay.io/org/app:1.4.2
if [[ $img =~ :([0-9]+)\.([0-9]+)\.([0-9]+)$ ]]; then
  echo "major=${BASH_REMATCH[1]} minor=${BASH_REMATCH[2]}"
fi
```

**L5. Disk check with a threshold**

```bash
used=$(df --output=pcent / | tail -1 | tr -dc '0-9')
if (( used >= 80 )); then echo "WARN / at ${used}%"; else echo "OK / at ${used}%"; fi
```

**L6. The `&& ||` trap**

```bash
true && false || echo "this runs although the first part was true"
```

## 4. Real production scenarios

**S1. A check that "passes" when the command isn't even installed** — `if mycheck | grep -q OK` returns grep's status; if `mycheck` is missing, grep finds nothing and the else-branch hides the real error. Check tools first with `command -v` and use `set -o pipefail`.

**S2. Numeric compare on a value with a `%`** — `[[ "85%" -gt 80 ]]` fails. Strip non-digits first (`tr -dc '0-9'` or `${v%\%}`).

**S3. Version comparison** — `[[ 4.10 > 4.9 ]]` is false as strings. Use `sort -V`: `[[ $(printf '%s\n' "$a" "$b" | sort -V | head -1) == "$b" ]]`.

**S4. `if [ -f $file ]` true for an empty `file`** — `[ -f ]` with no argument is a one-argument test (true). Always quote, or use `[[ ]]`.

## 5. Interview questions

1. **What does `if` actually test?** A command's exit code; 0 means true.
2. **`[` vs `[[`?** POSIX command vs Bash keyword; `[[` has no splitting, supports patterns, regex and `&&`.
3. **Compare numbers?** `-gt` etc. inside `[[ ]]`, or `(( ))`; never `>` inside `[[ ]]` for numbers.
4. **Is `a && b || c` an if/else?** No; `c` also runs when `b` fails.
5. **Get a regex capture?** `[[ $s =~ re ]]` then `BASH_REMATCH`.

## Done when

- [ ] I can write `if`, `case` and guard lines without looking up syntax
- [ ] L1–L6 done
- [ ] I can explain S1 and S4
