# BASH-001 — What a shell is and how a command runs

> **In one sentence:** a shell is a program that reads what you type, turns it into a program name and a list of arguments, asks the kernel to start that program, waits for it, and keeps its **exit code**, and almost every "it works for me but not in cron/sudo/ssh" problem comes from one of those steps.

**Level:** L0 · Layman. No scripting needed yet.
**Next:** BASH-002 — files, paths, permissions, redirection and pipes.

### The names, in full

| Short name | Full form | Plain meaning |
| --- | --- | --- |
| **Bash** | **Bourne-Again SHell** | The default shell on RHEL; a newer version of the original Bourne shell (`sh`) |
| **Terminal** | Terminal emulator | The window that shows text and sends your keys; *not* the shell |
| **TTY** | **TeleTYpewriter** | The kernel's device for a terminal session (`/dev/pts/0`) |
| **PID** | **Process ID** | The number the kernel gives every running program |
| **fd** | **File descriptor** | A numbered handle to an open file: 0 = input, 1 = output, 2 = errors |
| **PATH** | — | The list of folders Bash searches for commands |

---

## 1. The idea in plain words

Think of a **restaurant**:

- **You** (the customer) say "one masala dosa, no onions".
- The **waiter** (the shell) writes it on a slip, works out which kitchen station makes it, hands the slip over, waits, and tells you whether it worked.
- The **kitchen** (the kernel) actually does the work: CPU, memory, disk, network.
- The **table and menu** (the terminal) is just where you sit and read; it doesn't cook.

The shell never "does" `ls` itself. It **finds** the `ls` program, **starts** it, **waits** for it and **remembers how it ended**. Everything in Bash scripting builds on that.

```mermaid
flowchart LR
    K["Keyboard"] --> T["Terminal<br/>(window)"]
    T -- "/dev/pts/0" --> B["Bash<br/>(the shell)"]
    B -- "fork + execve" --> P["Program<br/>(ls, systemctl, oc…)"]
    P -- "system calls" --> KR["Linux kernel"]
    P -- "exit code" --> B
    P -- "output via fd 1 / fd 2" --> T
```

### Coming from RHEL operations?

You already use the shell all day. What's new here is **naming each step**, because each step is a place where scripts break:

| What you see daily | Which step it is |
| --- | --- |
| `command not found` | Step 4: lookup failed (PATH) |
| `Permission denied` running `./script.sh` | Step 5: the kernel refused to execute (no `x` bit, or `noexec` mount) |
| Script works by hand, fails in cron | Steps 4–5: different PATH and environment |
| `echo $?` after a failure | Step 7: the exit code |

---

## 2. What happens when you press Enter, step by step

Take `ls -l /etc/*.conf > /tmp/out.txt`.

```mermaid
sequenceDiagram
    participant You
    participant Bash
    participant Kernel
    participant ls as /usr/bin/ls
    You->>Bash: ls -l /etc/*.conf > /tmp/out.txt ⏎
    Bash->>Bash: 1. read the line
    Bash->>Bash: 2. split into words and operators
    Bash->>Bash: 3. expansions: /etc/*.conf → /etc/chrony.conf /etc/dnf.conf …
    Bash->>Bash: 4. find "ls": alias? function? builtin? PATH search → /usr/bin/ls
    Bash->>Kernel: 5. fork (clone): make a child copy of Bash
    Kernel-->>Bash: child PID 4321
    Note over Bash: in the child: open /tmp/out.txt as fd 1 (redirection)
    Bash->>Kernel: 5b. child: execve("/usr/bin/ls", ["ls","-l","/etc/chrony.conf",…])
    Kernel->>ls: replace the child with ls; it runs
    ls->>Kernel: exit(0)
    Bash->>Kernel: 6. parent: wait for PID 4321
    Kernel-->>Bash: 7. status 0 → $? = 0
    Bash->>You: prompt again
```

1. **Read.** Bash reads one line (or more, if the command isn't finished, like an open quote).
2. **Split.** It breaks the line into **words** (`ls`, `-l`, `/etc/*.conf`) and **operators** (`>`, `|`, `;`, `&&`).
3. **Expand.** It replaces things: `~` → your home, `$VAR` → its value, `$(cmd)` → its output, `*.conf` → matching file names. **The program never sees `*`**; it gets the list. (BASH-003 covers the exact order.)
4. **Look up the command name**, in this order:
   1. an **alias** (`alias ll='ls -l'`, interactive shells only)
   2. a **function** you defined
   3. a **builtin** (part of Bash itself: `cd`, `echo`, `read`, `export`, `[[`)
   4. the **hash table** (remembered locations of commands already found)
   5. each folder in **`$PATH`**, left to right; first match wins
   6. none found → `command not found`, exit code **127**
5. **Start it** (external commands only):
   - **fork**: the kernel makes a child copy of Bash (modern Linux does this with the `clone` system call).
   - in the child, Bash sets up **redirections** (here: fd 1 → `/tmp/out.txt`).
   - **execve**: the child asks the kernel to *replace itself* with `/usr/bin/ls`, passing the arguments and the **exported environment**.
6. **Wait.** The parent Bash waits for the child to finish (unless you used `&`).
7. **Keep the exit code** in `$?`: `0` = success, anything else = some kind of failure.

**Builtins skip step 5.** That's why `cd` *must* be a builtin: a child process changing its own folder can't change the parent's.

### Exit codes you must know

| Code | Meaning |
| --- | --- |
| `0` | Success |
| `1` | General error (the program's own choice) |
| `2` | Misuse: wrong options (many tools, and Bash builtins) |
| `126` | Found, but **not executable** (no `x` bit, `noexec` mount, wrong format) |
| `127` | **Command not found** |
| `128 + N` | Killed by signal N: `130` = Ctrl+C (SIGINT, 2), `137` = SIGKILL (9, often the OOM killer), `143` = SIGTERM (15) |

`137` is worth remembering for OpenShift too: a container killed by the OOM killer reports exit code 137.

---

## 3. How a script runs: the shebang

```bash
#!/usr/bin/env bash
echo "hello from $0, PID $$"
```

| You run | What happens |
| --- | --- |
| `./hello.sh` | Kernel reads the first line `#!/usr/bin/env bash`, starts `bash` with the file as its argument. Needs the `x` bit |
| `bash hello.sh` | You start Bash yourself; the shebang is just a comment. No `x` bit needed |
| `source hello.sh` (or `. hello.sh`) | **No new process.** Your current shell runs the lines itself, so variables and `cd` stay after it ends |

`#!/usr/bin/env bash` finds `bash` through PATH; `#!/bin/bash` uses a fixed path. On RHEL both work; `env` is more portable.

---

## 4. Variables vs environment, and the startup files

- A **shell variable** (`NAME=web`) lives only in this Bash.
- `export NAME` turns it into an **environment variable**: copied into every child at step 5.
- A child can **never** change its parent's variables. To "return" a value, a script prints it (`result=$(./get-value.sh)`) or you `source` it.

Which files Bash reads at start:

| Kind of shell | Example | Reads |
| --- | --- | --- |
| **Login** | SSH login, `su -`, console login | `/etc/profile`, then the first of `~/.bash_profile`, `~/.bash_login`, `~/.profile` (on RHEL, `~/.bash_profile` also sources `~/.bashrc`) |
| **Interactive, non-login** | A new terminal tab, `bash` typed at a prompt | `~/.bashrc` (which on RHEL sources `/etc/bashrc`) |
| **Non-interactive** | A script, cron, `ssh host 'cmd'`* | None of the above; only the file named in `$BASH_ENV`, if set |

\* For commands run over SSH, Bash on RHEL may still read `~/.bashrc`. Don't rely on either behaviour in automation: set what you need in the script.

---

## 5. Try it yourself

Use any RHEL, Rocky, Fedora or Ubuntu VM, or a Killercoda playground. Nothing here needs root except installing `strace`.

**L1. Watch a command start (fork + execve)**

> Question first: how many processes does `ls /etc > /dev/null` create, and which system calls does it take?

```bash
sudo dnf install -y strace        # or: sudo apt install -y strace
strace -f -e trace=process bash -c 'ls /etc > /dev/null; echo done'
```

Find the `clone` (the fork), the `execve("/usr/bin/ls", …)` and the `wait4`. Why is there **no** `execve` for `echo`?

**L2. Builtin, alias, function or file?**

```bash
type -a ls echo cd printf test [[ systemctl
command -v ls
alias ll='ls -l'; type ll
myfn() { echo "I am a function"; }; type myfn
hash; hash -r; hash
```

Why do `echo` and `test` show up as **both** a builtin and a file? Which one runs?

**L3. PATH order decides what runs (safe demo)**

```bash
mkdir -p /tmp/pathlab && cat > /tmp/pathlab/ls <<'EOF'
#!/usr/bin/env bash
echo "NOT the real ls: $0"
EOF
chmod +x /tmp/pathlab/ls
PATH=/tmp/pathlab:$PATH ls        # only for this one command
ls                                 # back to normal
```

Now explain why `.` (current folder) should never be in root's PATH.

**L4. Read the exit codes**

```bash
ls /etc > /dev/null; echo "ok: $?"
ls /nope; echo "missing file: $?"
nosuchcommand; echo "not found: $?"
touch /tmp/noexec.sh; /tmp/noexec.sh; echo "not executable: $?"
sleep 30   # press Ctrl+C
echo "interrupted: $?"
bash -c 'kill -9 $$'; echo "killed: $?"
```

Match each number to the table in section 2.

**L5. A child can't change its parent**

```bash
NAME=web
bash -c 'echo "child sees: [$NAME]"'
export NAME
bash -c 'echo "child sees: [$NAME]"; NAME=db; echo "child set: $NAME"'
echo "parent still: $NAME"
```

**L6. Run vs source**

```bash
cat > /tmp/goto.sh <<'EOF'
cd /var/log
STATE=changed
EOF
bash /tmp/goto.sh; pwd; echo "STATE=[$STATE]"
source /tmp/goto.sh; pwd; echo "STATE=[$STATE]"
cd -
```

Why does only `source` change your folder? When is that useful (`~/.bashrc`, `venv/bin/activate`)?

**L7. Which startup files ran?**

```bash
echo 'echo "[bashrc ran]"' >> ~/.bashrc
bash              # interactive, non-login → see the message? then type: exit
bash -l           # login → which files ran? then: exit
bash -c 'echo script'   # non-interactive → message?
sed -i '/\[bashrc ran\]/d' ~/.bashrc     # clean up
```

---

## 6. Real production scenarios

**S1. "The script works when I run it, but fails from cron"**
- **Symptom:** cron mails `oc: command not found` or the script finds no config.
- **Cause:** cron runs a **non-interactive** shell with a minimal PATH (often just `/usr/bin:/bin`), no `~/.bashrc`, and a different working folder.
- **Fix:** in the script, set `PATH` explicitly, use full paths to config files, `cd` to a known folder, and log to a file. Never depend on your interactive setup.

**S2. "`sudo mytool` says command not found, but `mytool` works"**
- **Cause:** sudo resets PATH to `secure_path` from `/etc/sudoers` (on RHEL: `/sbin:/bin:/usr/sbin:/usr/bin`). `/usr/local/bin` or `~/bin` isn't in it.
- **Fix:** call it with the full path (`sudo /usr/local/bin/mytool`), or install it into a `secure_path` folder. Don't loosen `secure_path`.

**S3. `bad interpreter: /bin/bash^M: no such file or directory`**
- **Cause:** the script was saved on Windows with CRLF line endings; the kernel reads the shebang as `/bin/bash\r`.
- **Check:** `head -1 script.sh | od -c | head -2` shows `\r`.
- **Fix:** `sed -i 's/\r$//' script.sh` (or `dos2unix`), and set your editor to LF.

**S4. Exit code 137 in a pod or a job**
- **Cause:** killed with SIGKILL (128 + 9), very often by the **OOM killer** for using more memory than its limit.
- **Check:** on a node `journalctl -k | grep -i oom`; on OpenShift `oc describe pod` shows `OOMKilled`.

**S5. `./deploy.sh: Permission denied` even after `chmod +x`**
- **Cause:** the file system is mounted `noexec` (common for `/tmp` and some home folders on hardened servers), or SELinux denies it.
- **Check:** `findmnt -T ./deploy.sh -o TARGET,OPTIONS` for `noexec`; `ausearch -m avc -ts recent` for SELinux.
- **Fix:** run it as `bash ./deploy.sh`, or keep scripts on a normal mount; fix the SELinux label rather than disabling SELinux.

---

## 7. Interview questions you should be able to answer

1. **What happens, step by step, when you type `ls` and press Enter?** Read, split, expand, look up (alias → function → builtin → hash → PATH), fork, execve, wait, exit code in `$?`.
2. **Why is `cd` a builtin?** A child process can't change its parent's working directory.
3. **Difference between `./script.sh`, `bash script.sh` and `source script.sh`?** New process via shebang (needs `x`), new process without the `x` bit, same process (changes stay).
4. **What do exit codes 126, 127 and 137 mean?** Not executable, not found, killed by SIGKILL (often OOM).
5. **Shell variable vs environment variable?** Only exported variables are copied to child processes.
6. **Why does a script behave differently in cron?** Non-interactive shell: minimal PATH, no profile or bashrc, different folder.
7. **Why shouldn't `.` be in root's PATH?** Anyone who can write a file named like a common command into the current folder can get root to run it.

---

## Done when

- [ ] I can draw the 7 steps from memory and point to where `command not found`, `Permission denied` and exit code 137 come from
- [ ] I ran L1–L7 and can explain each result without notes
- [ ] I can fix S1 (cron) and S2 (sudo) on a real server
- [ ] I answered the 7 interview questions aloud, about 1 minute each

## Glossary

| Term | Meaning |
| --- | --- |
| **Builtin** | A command that is part of Bash itself; no new process |
| **fork / clone** | Make a child copy of the current process |
| **execve** | Replace the current process with a new program |
| **Exit code** | A number 0–255 a process returns; `0` = success |
| **Shebang** | The `#!` first line telling the kernel which interpreter runs the file |
| **Login / interactive / non-interactive shell** | Three ways Bash starts, each reading different startup files |
| **Environment** | The exported variables copied into every child process |
| **secure_path** | The fixed PATH sudo uses |
