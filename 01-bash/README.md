# 01 · Bash — from layman to expert

One article per topic, in the same style as my core-engineering series: **plain idea → what happens inside → hands-on labs → real production scenarios → interview questions → done when**. Each level ends in something I can *show* (working, shellcheck-clean code) and *explain* (aloud, without notes).

🧭 **Why Bash for my goals:** every platform job starts on a Linux shell. Bash is the glue on the bastion: `oc`/`jq` triage, pre/post-checks around changes, cron and systemd jobs, node checks on OpenShift and GPU servers. It's also the first thing interviewers test live.

## Levels

| Level | You can… | Proof |
|---|---|---|
| **L0 · Layman** | Explain what a shell is and what happens when you press Enter | Trace a command with `strace`; explain exit codes |
| **L1 · Scripter** | Write correct small scripts: variables, quoting, tests, loops, functions, arguments | `ping_check.sh`, `sys-health.sh` |
| **L2 · Ops-ready** | Slice logs and JSON fast with `grep`/`awk`/`sed`/`jq` | `log-analyser.sh`, live one-liners in < 2 min |
| **L3 · Production** | Write scripts that are safe to run unattended: strict mode, traps, logs, locks, dry-run, timers, tests | `ocp-health.sh` on a systemd timer, CI green |
| **L4 · Platform** | Automate OpenShift and fleets: `oc` triage suites, pre/post-check gates, parallel runs with timeouts | Change-gate script used before a real upgrade |
| **L5 · Expert / SME** | Explain Bash internals, debug any script, know when *not* to use Bash; GPU/AI node checks | Review someone else's script and find the bugs |

## Articles

| ID | Level | Article | Status |
|---|---|---|---|
| [BASH-001](track/BASH-001-what-a-shell-is-and-how-a-command-runs.md) | L0 | What a shell is and how a command runs | ✍️ draft |
| [BASH-002](track/BASH-002-files-paths-permissions-redirection-pipes.md) | L0 | Files, paths, permissions, redirection and pipes | ✍️ draft |
| [BASH-003](track/BASH-003-variables-quoting-expansions.md) | L1 | Variables, quoting and the order of expansions | ✍️ draft |
| [BASH-004](track/BASH-004-conditions-and-tests.md) | L1 | Conditions and tests: exit status, `[[ ]]`, `&&` and `\|\|` | ✍️ draft |
| [BASH-005](track/BASH-005-loops-and-reading-input.md) | L1 | Loops and reading input safely (`while IFS= read -r`) | ✍️ draft |
| [BASH-006](track/BASH-006-arguments-functions-getopts.md) | L1 | Arguments, functions and `getopts` | ✍️ draft |
| [BASH-007](track/BASH-007-grep-sed-awk-for-logs.md) | L2 | `grep`, `sed`, `awk` for logs | ✍️ draft |
| [BASH-008](track/BASH-008-find-xargs-sort-jq.md) | L2 | `find`, `xargs`, `sort`/`uniq`/`cut` and `jq` for `oc -o json` | ✍️ draft |
| [BASH-009](track/BASH-009-strict-mode-traps-error-handling.md) | L3 | Strict mode, traps and error handling (and where `set -e` lies) | ✍️ draft |
| [BASH-010](track/BASH-010-logging-locking-idempotency.md) | L3 | Logging, locking (`flock`), idempotency, dry-run and config files | ✍️ draft |
| [BASH-011](track/BASH-011-cron-vs-systemd-timers.md) | L3 | Running unattended: cron vs systemd timers | ✍️ draft |
| [BASH-012](track/BASH-012-shellcheck-bats-ci.md) | L3 | Quality: shellcheck, bats tests, CI | ✍️ draft |
| [BASH-013](track/BASH-013-bash-for-openshift.md) | L4 | Bash for OpenShift: `oc` + `jq` triage and pre/post-check gates | ✍️ draft |
| [BASH-014](track/BASH-014-fleet-operations.md) | L4 | Fleet operations: parallel SSH, timeouts, retries, safe patch orchestration | ✍️ draft |
| [BASH-015](track/BASH-015-bash-internals.md) | L5 | Bash internals: subshells, file descriptors, signals, process substitution, performance | ✍️ draft |
| [BASH-016](track/BASH-016-gpu-ai-node-scripting.md) | L5 | GPU / AI node scripting: `nvidia-smi` queries, node readiness checks | ✍️ draft |

**Capstone:** `ocp-health` (see [ROADMAP](../ROADMAP.md#capstones-one-per-phase-in-capstones)).

## How each article is used

1. **Answer first:** read only the one-line question at the top of a lab and try it from memory, with `man`, `help` and `--help`.
2. **Read the theory**, then do the labs: build → break → investigate → fix.
3. **Real scenarios:** each one is a problem I've met (or will meet) at work, written up as symptom → cause → fix.
4. **Done when:** the checklist at the end; tick it only when I can do it without notes.

## Earlier week-by-week session notes

These stay as they are and are linked from the matching article.

| Week | Day | Topic | Script | Note |
|---|---|---|---|---|
| W1 | Mon | Variables, quoting, `$( )`, `$?` | | |
| W1 | Tue | `if`, `[[ ]]`, file tests | | |
| W1 | Wed | `for`, `while`, `while read -r` | `ping_check.sh` | [wed-loops.md](week01-foundations/wed-loops.md) |
| W1 | Thu | `$1 $@ $# shift`, `getopts` | | |
| W1 | Fri | Functions, `local`, return values | | |
| W1 | Sat | **Project:** `sys-health.sh` | | |
| W2 | Mon–Sat | grep / awk / sed / sort-uniq / jq → **log-analyser** | | |
| W3 | Mon–Sat | strict mode, trap, logging, flock, arrays, timers, shellcheck → **ocp-health** | | |
