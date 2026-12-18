# BASH-006 — Arguments, functions and `getopts`

> **In one sentence:** a good ops script reads its options the standard way (`getopts`), checks them before doing anything, and is built from **small functions** that each do one job and report success through their exit code.

**Level:** L1 · Scripter. **Builds on:** [BASH-003](BASH-003-variables-quoting-expansions.md)–[BASH-005](BASH-005-loops-and-reading-input.md). **Next:** BASH-007 — grep, sed, awk.

---

## 1. The idea in plain words

A script is a **tool on the team's shelf**. A good tool:

- tells you how to use it (`-h`),
- refuses bad input early, with a clear message,
- has a safe default (dry-run) for anything that changes things,
- is made of named steps you can read like a runbook.

## 2. Arguments

```bash
./drain.sh -n node-03 -t 300 --dry-run
#  $0       $1  $2     $3  $4  $5
```

`shift` drops `$1` and moves the rest left. `"$@"` passes all of them on unchanged.

### `getopts`: the standard short-option parser

```bash
usage() {
  cat <<EOF
Usage: ${0##*/} -n NODE [-t SECONDS] [-y] [-h]
  -n  node name (required)
  -t  drain timeout in seconds (default 300)
  -y  really do it (default: dry run)
EOF
}

node="" timeout=300 apply=false
while getopts ":n:t:yh" opt; do
  case $opt in
    n) node=$OPTARG ;;
    t) timeout=$OPTARG ;;
    y) apply=true ;;
    h) usage; exit 0 ;;
    :) echo "option -$OPTARG needs a value" >&2; usage >&2; exit 2 ;;
    \?) echo "unknown option -$OPTARG" >&2; usage >&2; exit 2 ;;
  esac
done
shift $((OPTIND - 1))          # what's left in "$@" are plain arguments

[[ -n $node ]] || { echo "-n is required" >&2; usage >&2; exit 2; }
[[ $timeout =~ ^[0-9]+$ ]] || { echo "-t must be a number" >&2; exit 2; }
```

| In the option string | Means |
| --- | --- |
| leading `:` | Silent mode: you handle errors in `:` and `\?` cases |
| `n:` | `-n` takes a value (`$OPTARG`) |
| `y` | `-y` is a flag |

`getopts` handles short options only. For `--long` options, loop with `case "$1"` and `shift` yourself, or keep to short ones.

## 3. Functions

```bash
log()  { printf '%s %s\n' "$(date +%FT%T)" "$*" >&2; }
die()  { log "ERROR: $*"; exit 1; }

node_ready() {                       # returns 0 if Ready
  local node=$1 status
  status=$(oc get node "$node" -o jsonpath='{.status.conditions[?(@.type=="Ready")].status}') || return 2
  [[ $status == True ]]
}

if node_ready node-03; then log "node-03 Ready"; else log "node-03 not Ready"; fi
```

| Rule | Why |
| --- | --- |
| `local` for every variable inside | Otherwise it overwrites the caller's variables (functions share the shell) |
| Return **status** with `return N` / last command | `return` is only 0–255; it's success/failure, not data |
| Return **data** by printing it | `ip=$(get_ip node-03)` |
| Logs and errors to **stderr** (`>&2`) | So `$(…)` captures only the data |
| A `main "$@"` at the bottom | The script reads top-down; easy to `source` for tests |

Structure of every script from here on:

```bash
#!/usr/bin/env bash
# purpose, usage, author
set -euo pipefail              # BASH-009
# constants and defaults
# functions: log, die, usage, then the real steps
main() { parse_args "$@"; check_prereqs; do_work; report; }
main "$@"
```

## 4. Try it yourself

**L1. Arguments**

```bash
cat > /tmp/args.sh <<'EOF'
#!/usr/bin/env bash
echo "count=$#"; for a in "$@"; do echo "[$a]"; done
shift; echo "after shift: $*"
EOF
bash /tmp/args.sh one "two words" three
```

**L2. `getopts`**: save the parser above as `/tmp/drain.sh`, add `echo "node=$node timeout=$timeout apply=$apply rest=$*"`, then try: `-n n1`, `-n n1 -y extra`, `-t abc -n n1`, `-x`, no arguments, `-h`.

**L3. `local` matters**

```bash
x=outside
f() { x=changed; }; f; echo "$x"
x=outside
g() { local x=changed; }; g; echo "$x"
```

**L4. Return data vs status**

```bash
get_count() { echo 42; return 3; }
n=$(get_count); echo "data=$n status=$?"
```

**L5. Build `sys-health.sh`** with functions `check_load`, `check_mem`, `check_disk`, `check_failed_units`, each returning 0/1 and printing one line; options `-t` (disk threshold, default 80) and `-h`; final exit code non-zero if any check failed.

## 5. Real production scenarios

**S1. A script run with a typo in an option did something anyway** — no argument checking. Validate every input before the first change; exit **2** for usage errors.

**S2. A helper function silently changed the caller's loop variable** — missing `local`. Make `local` a habit.

**S3. `result=$(myfunc)` captured log lines too** — logs went to stdout. Send logs to stderr.

**S4. Destructive script with no safety catch** — default to dry-run; require `-y` to apply, and print exactly what would change.

## 6. Interview questions

1. **How do you parse options in Bash?** `getopts` with an option string; `OPTARG`, `OPTIND`, `shift $((OPTIND-1))`.
2. **How does a function return a value?** Print it and capture with `$(…)`; `return` gives only a status.
3. **Why `local`?** Functions share the shell's variables.
4. **Why logs to stderr?** Keeps stdout clean for data and pipes.
5. **Which exit code for bad usage?** 2, by convention.

## Done when

- [ ] I can write a `getopts` block with validation from memory
- [ ] `sys-health.sh` built, shellcheck-clean, with `-h`
- [ ] Every function I write uses `local` and logs to stderr
