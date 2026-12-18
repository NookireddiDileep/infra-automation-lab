# BASH-015 — Bash internals: subshells, file descriptors, signals, process substitution, performance

> **In one sentence:** an expert reads a script and sees **processes**: which parts run in a child (and lose their changes), which fds point where, which signals reach whom, and how many forks a loop costs, and knows when the honest answer is "rewrite this in Python or Go".

**Level:** L5 · Expert / SME. **Builds on:** the whole track. **Next:** BASH-016 — GPU / AI node scripting.

---

## 1. Where does this code run?

| Construct | Runs in | Changes to variables/`cd` survive? |
| --- | --- | --- |
| `{ cmd; }` | Current shell | Yes |
| `( cmd )` | **Subshell** (forked copy) | No |
| `$( cmd )` | Subshell | No |
| `cmd1 \| cmd2` | Each stage in its own subshell (the last one too, unless `shopt -s lastpipe` in a script) | No |
| `cmd &` | Background subshell | No |
| `<( cmd )` / `>( cmd )` | Child process, connected through `/dev/fd/N` | No (but the *reader* can be your shell) |
| function call | Current shell | Yes (use `local`) |

`$BASHPID` shows the real PID of the current (sub)shell; `$$` always shows the parent script's PID.

```mermaid
flowchart TB
    S["script (PID 100)"] -->|"( … )"| A["subshell PID 101<br/>copy of variables"]
    S -->|"cmd1 | cmd2"| B["PID 102: cmd1"]
    S -->|""| C["PID 103: cmd2"]
    S -->|"$(…)"| D["PID 104: output captured"]
    S -->|"{ …; } and functions"| S
```

## 2. File descriptors beyond 0, 1, 2

```bash
exec 3>/tmp/audit.log          # open fd 3 for writing, for the whole script
echo "step 1 done" >&3
exec 4</etc/hosts; read -r first <&4   # fd 4 for reading
exec 3>&- 4<&-                 # close them
{ out=$(cmd 2>&1 1>&3); } 3>&1 # capture stderr only, let stdout through (swap trick)
ls -l /proc/$$/fd              # see them
```

`exec` with only redirections changes the **current** shell's fds; that's how `exec > >(tee -a log) 2>&1` (BASH-010) works.

**Process substitution** `<(cmd)` gives a path like `/dev/fd/63` that a program can open as a file:

```bash
diff <(ssh -n node-01 rpm -qa | sort) <(ssh -n node-02 rpm -qa | sort)   # package drift between two nodes
```

## 3. Signals

| Signal | Number | Default | Typical sender |
| --- | --- | --- | --- |
| SIGHUP | 1 | Terminate | Terminal closed; also "reload" for many daemons |
| SIGINT | 2 | Terminate | Ctrl+C (sent to the whole **foreground process group**) |
| SIGKILL | 9 | Kill, can't be caught | `kill -9`, OOM killer |
| SIGTERM | 15 | Terminate | `kill`, systemd stop, kubelet stopping a pod |
| SIGCHLD | 17 | Ignore | A child finished |

- Bash **waits for a foreground child before running a trap**: a long `sleep 300` delays your TERM trap. Use `sleep 300 & wait $!`; `wait` is interrupted by signals.
- Killing a script doesn't kill its background children automatically. Kill the **process group**: `kill -TERM -- -$PGID`, or `trap 'kill $(jobs -p) 2>/dev/null' EXIT`.
- **PID 1 in a container** gets no default signal handling: a Bash entrypoint must `trap` TERM or use `exec app` so the app becomes PID 1. This is why some pods take the full 30-second grace period to stop.

## 4. Performance: forks are the cost

Every external command and every `$(…)` is a fork + exec (BASH-001). In a loop over 100,000 lines this dominates.

| Slow | Fast | Why |
| --- | --- | --- |
| `while read l; do echo "$l" \| cut -d, -f2; done` | `cut -d, -f2 file` or `awk -F, '{print $2}'` | One process instead of 200,000 |
| `n=$(expr $n + 1)` | `((n++))` | Builtin arithmetic |
| `b=$(basename "$f")` in a loop | `b=${f##*/}` | Parameter expansion, no fork |
| `cat f \| grep x` | `grep x f` | One less process |
| `oc get pod $p` per pod | one `oc get pods -o json` + jq | One API call |

Measure with `time`, and `strace -c -f` to count system calls.

## 5. When not to use Bash

| Signal | Move to |
| --- | --- |
| Data structures beyond flat lists and simple maps | Python |
| Script > ~200 lines, or several people maintain it | Python / Go, with tests |
| Talking to REST APIs with auth, retries, pagination | Python (`requests`) or Go |
| Desired state across many machines | Ansible |
| Part of Kubernetes itself (controller, plugin, operator) | Go |
| Needs to run on Windows too | Python / Go |

## 6. Debugging any script

```bash
bash -n script.sh                         # syntax only
bash -x script.sh                         # trace every command
PS4='+ ${BASH_SOURCE##*/}:${LINENO}:${FUNCNAME[0]:-main}: ' bash -x script.sh   # trace with file:line:function
set -x; …; set +x                         # trace just one part
trap 'echo "line $LINENO: $BASH_COMMAND" >&2' DEBUG   # every command (very verbose)
```

## 7. Try it yourself

**L1.** Print `$$` and `$BASHPID` in the main script, in `( )`, in `$( )` and in both sides of a pipe.
**L2.** Write a script with `sleep 60` in the foreground and a TERM trap; send TERM; how long until the trap runs? Rewrite with `sleep 60 & wait $!`.
**L3.** Start 3 background sleeps from a script, kill the script; are the sleeps still alive? Fix with a trap.
**L4.** Process 100,000 CSV lines with a `while read | cut` loop and with `awk`; compare `time`.
**L5.** Build a container whose entrypoint is a Bash script without `exec`; `docker/podman stop` it and time it; then add `exec` and compare.
**L6.** Take any older script of yours; run with the `PS4` trace and find one bug or one wasted fork.

## 8. Real production scenarios

**S1. Pods take 30 seconds to terminate every time** — Bash entrypoint as PID 1 ignoring SIGTERM. `exec` the app or trap TERM and forward it.

**S2. A cleanup script left orphan processes running** — background children survived. Kill the process group in an EXIT trap.

**S3. A report script took 40 minutes** — a fork per line. Same output with one `awk` in seconds.

**S4. A 900-line Bash "tool" nobody dares to touch** — rewrite in Python with tests; keep a thin Bash wrapper if needed.

## 9. Interview questions

1. **Which constructs create a subshell?** `( )`, `$( )`, pipeline stages, `&`, process substitution.
2. **Why does my trap run late?** Bash waits for the foreground child; use `cmd & wait $!`.
3. **Why is a Bash PID 1 in a container a problem?** No default signal handling; SIGTERM ignored until SIGKILL.
4. **How do you speed up a slow Bash loop?** Remove forks: builtins, parameter expansion, one awk/jq pass.
5. **When would you not write Bash?** Complex data, APIs, long-lived team tools, anything that needs real tests or runs inside Kubernetes.

## Done when

- [ ] I can mark every line of a script as "current shell" or "child process"
- [ ] L1–L6 done
- [ ] I can review someone else's script and point out subshell, signal and performance bugs
