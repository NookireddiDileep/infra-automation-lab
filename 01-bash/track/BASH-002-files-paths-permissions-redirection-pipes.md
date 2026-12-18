# BASH-002 — Files, paths, permissions, redirection and pipes

> **In one sentence:** every program reads from fd 0, writes to fd 1 and complains on fd 2, and the shell's real power is **rewiring those three pipes** to files and to other programs before the program even starts.

**Level:** L0 · Layman. **Builds on:** [BASH-001](BASH-001-what-a-shell-is-and-how-a-command-runs.md). **Next:** BASH-003 — variables and quoting.

### The names, in full

| Short name | Full form | Plain meaning |
| --- | --- | --- |
| **stdin / stdout / stderr** | standard input / output / error | fd 0, fd 1, fd 2: where a program reads, writes results, writes errors |
| **fd** | file descriptor | A number pointing to an open file, pipe, socket or terminal |
| **inode** | index node | The file's real record on disk: owner, mode, size, data blocks. Names point to it |
| **umask** | user file-creation mask | Bits removed from the default permissions of new files |
| **SUID / SGID** | set user ID / set group ID | Run a program as its owner / group, not as the caller |

---

## 1. The idea in plain words

Picture a **water filter on a kitchen tap**: water comes in (stdin), clean water goes out (stdout), sludge goes to a separate drain (stderr). You can attach a bucket to any outlet (redirect to a file) or a hose straight into the next filter (a pipe). The filter itself never knows where its water comes from or goes.

That's why `grep` works the same whether it reads a file, your keyboard or the output of `oc get pods`.

```mermaid
flowchart LR
    IN["file or keyboard"] -- "fd 0 stdin" --> P1["oc get pods -A"]
    P1 -- "fd 1 → pipe" --> P2["grep -v Running"]
    P2 -- "fd 1" --> OUT["terminal / file"]
    P1 -- "fd 2 stderr" --> ERR["terminal (errors)"]
    P2 -- "fd 2 stderr" --> ERR
```

---

## 2. Paths and files

| Thing | Example | Notes |
| --- | --- | --- |
| Absolute path | `/etc/chrony.conf` | Starts at `/`; same from anywhere |
| Relative path | `../logs/app.log` | Relative to the current folder (`pwd`) |
| Home | `~`, `~dileep` | Expanded by the shell, not the program |
| Hidden file | `.bashrc` | Just a name starting with `.`; `ls -a` shows it |
| Hard link | `ln a b` | Two names, **one inode**; the data stays until the last name and the last open fd are gone |
| Symbolic link | `ln -s /opt/app-2.1 /opt/app` | A small file holding a path; can dangle |

A file's **name is not the file**. The name points to an inode; deleting a name (`rm`) removes one pointer. That's why a deleted log file that a process still has open keeps using disk space (scenario S2).

## 3. Permissions in one table

`-rwxr-x--- 1 dileep ops 1203 app.sh`

| Part | Means |
| --- | --- |
| `-` | type: `-` file, `d` folder, `l` symlink |
| `rwx` | owner: read, write, execute |
| `r-x` | group `ops`: read, execute |
| `---` | everyone else: nothing |

| On a **file** | On a **folder** |
| --- | --- |
| `r` read content | `r` list names |
| `w` change content | `w` create, delete, rename entries **inside** (so you can delete a file you can't write!) |
| `x` run it | `x` enter it and reach things inside |

Numeric: `r=4 w=2 x=1` → `chmod 750 app.sh` = `rwxr-x---`. New files start at `666` (folders `777`) minus the **umask** (`022` → files `644`, folders `755`).

Special bits: **SUID** (`chmod u+s`, e.g. `/usr/bin/passwd`), **SGID** on a folder (new files inherit the group: good for shared team folders), **sticky** on a folder (`/tmp`: only the owner can delete their files).

On RHEL, **SELinux** is a second gate after these permissions; `ls -Z` shows its labels.

---

## 4. Redirection: rewiring fds before the program starts

| Syntax | Effect |
| --- | --- |
| `cmd > file` | stdout to file (truncate) |
| `cmd >> file` | stdout to file (append) |
| `cmd 2> err.log` | stderr to file |
| `cmd > all.log 2>&1` | stdout to file, then stderr to **where stdout points now** |
| `cmd &> all.log` | Bash shortcut for the line above |
| `cmd < input.txt` | stdin from file |
| `cmd 2>/dev/null` | throw errors away |
| `cmd <<'EOF' … EOF` | here-document: multi-line stdin (quoted `'EOF'` = no expansion inside) |
| `cmd <<< "text"` | here-string: one string as stdin |
| `set -o noclobber` | `>` refuses to overwrite; `>|` forces |

**Order matters**, read left to right:

```text
cmd > file 2>&1     →  fd1 → file ; fd2 → (copy of fd1) = file      ✅ both in file
cmd 2>&1 > file     →  fd2 → (copy of fd1) = terminal ; fd1 → file ❌ errors still on screen
```

### Pipes

`cmd1 | cmd2` connects cmd1's fd 1 to cmd2's fd 0 through a kernel buffer. Both run **at the same time**, each in its own process.

- Only **stdout** goes through the pipe. To pipe errors too: `cmd1 2>&1 | cmd2` (or `|&`).
- The pipeline's exit code is the **last** command's, unless `set -o pipefail` (BASH-009). `${PIPESTATUS[@]}` holds every one.
- `tee` copies a stream: `oc get co | tee co.txt | grep -v True`.

---

## 5. Try it yourself

**L1. See a program's open fds**

```bash
sleep 300 > /tmp/out.txt 2>/tmp/err.txt &
ls -l /proc/$!/fd
kill $!
```

Which fd points where? What does fd 0 point to?

**L2. The order of `2>&1`**

```bash
ls /etc/hosts /nope > /tmp/a.txt 2>&1; echo "--- a"; cat /tmp/a.txt
ls /etc/hosts /nope 2>&1 > /tmp/b.txt; echo "--- b"; cat /tmp/b.txt
```

Explain why one error appeared on your screen.

**L3. Pipes run together; exit codes**

```bash
false | true; echo "status: $?  all: ${PIPESTATUS[*]}"
set -o pipefail; false | true; echo "with pipefail: $?"; set +o pipefail
yes | head -3          # why does `yes` stop?
```

**L4. Permissions on folders**

```bash
mkdir -p /tmp/perm/box && touch /tmp/perm/box/f && chmod 644 /tmp/perm/box/f
chmod 300 /tmp/perm/box; ls /tmp/perm/box; cat /tmp/perm/box/f   # w+x, no r
chmod 600 /tmp/perm/box; cat /tmp/perm/box/f                      # r+w, no x
chmod 755 /tmp/perm/box
umask; touch /tmp/perm/new; ls -l /tmp/perm/new
```

**L5. A deleted file still filling the disk**

```bash
dd if=/dev/zero of=/tmp/big bs=1M count=200 status=none
tail -f /tmp/big > /dev/null & PID=$!
rm /tmp/big; df -h /tmp | tail -1
ls -l /proc/$PID/fd | grep deleted
kill $PID; sleep 1; df -h /tmp | tail -1
```

**L6. Here-docs: expanded or not**

```bash
NAME=web
cat <<EOF
unquoted: $NAME $(hostname)
EOF
cat <<'EOF'
quoted: $NAME $(hostname)
EOF
```

When generating YAML for `oc apply -f -`, which one do you want?

---

## 6. Real production scenarios

**S1. "My script's log only has half the output"** — errors went to the terminal or to cron mail because only stdout was redirected. Fix: `exec >>"$LOG" 2>&1` near the top of the script (BASH-010).

**S2. `df` says 100% but `du` can't find the space** — a process holds a deleted file open (rotated log, deleted dump). Find: `lsof +L1` or `find /proc/*/fd -lname '*(deleted)' 2>/dev/null`. Fix: restart or reload the process, or truncate safely: `: > /proc/<pid>/fd/<n>`.

**S3. Team folder where new files get the wrong group** — set SGID on the folder (`chmod g+s /srv/team`) and a group-friendly umask (`002`) for the team.

**S4. `oc get … | grep` shows nothing but the command failed** — the error went to stderr, not through the pipe, and the pipeline returned grep's status. Use `2>&1` deliberately and `set -o pipefail` in scripts.

**S5. "Permission denied" but `ls -l` looks fine** — a parent folder lacks `x`, or SELinux denies it (`ls -Z`, `ausearch -m avc -ts recent`), or the file system is read-only/`noexec`.

---

## 7. Interview questions you should be able to answer

1. **What are fd 0, 1 and 2?** stdin, stdout, stderr; every process starts with them, inherited from its parent.
2. **Difference between `> file 2>&1` and `2>&1 > file`?** Redirections apply left to right; `2>&1` copies where fd 1 points *at that moment*.
3. **What does `w` on a folder allow?** Creating, deleting and renaming entries, even files you can't write.
4. **`df` shows full but `du` doesn't add up. Why?** Deleted-but-open files; find with `lsof +L1`.
5. **Hard link vs symlink?** Same inode vs a file holding a path.
6. **What is the exit status of a pipeline, and how do you change that?** The last command's; `set -o pipefail`; `PIPESTATUS` for all.
7. **What's the umask, and what does `022` give new files?** Bits removed; files `644`, folders `755`.

## Done when

- [ ] I can draw a pipeline with fds and say where stderr goes
- [ ] I ran L1–L6 and explained each result
- [ ] I can fix S2 on a real server in under 5 minutes

## Glossary

| Term | Meaning |
| --- | --- |
| **Redirection** | Pointing a fd at a file before the program starts |
| **Pipe** | A kernel buffer joining one process's stdout to the next one's stdin |
| **Here-document** | Inline multi-line stdin (`<<EOF`) |
| **noclobber** | Shell option that stops `>` overwriting files |
| **Sticky bit** | On a folder, only owners can delete their own files |
