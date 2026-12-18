# PY-001 — What Python is, how a script runs, `venv` and `pip`

> **In one sentence:** Python is an interpreter that compiles your file to bytecode and runs it in a virtual machine, and the one habit that saves you from "it broke the server's Python" is **one virtual environment per project**, so the packages you install never touch the system Python that `dnf` and other tools depend on.

**Level:** L0 · Layman. **Next:** PY-002 — types and data structures.
**Why Python for my goals:** when a Bash script grows past ~200 lines, needs real data structures, talks to REST APIs or needs tests (BASH-015 section 5), it moves to Python. Python is also the language of Ansible modules (ANS-013) and of the AI/ML ecosystem around GPU infrastructure.

---

## 1. The idea in plain words

Bash runs **other programs**; Python runs **your logic itself**. In Bash, counting errors per host forks `grep`, `awk`, `sort`. In Python, it's a dictionary in memory: no forks, real data types, real error handling.

| Bash | Python |
| --- | --- |
| Everything is text | Numbers, lists, dictionaries, objects |
| `$?` exit codes | Exceptions with messages and tracebacks |
| `jq`, `awk` for data | Built-in `json`, `csv`; libraries for YAML, HTTP, Kubernetes |
| bats tests (BASH-012) | `pytest`, the standard test tool |
| Great for gluing commands | Great for tools that grow |

## 2. How a script runs

```mermaid
flowchart LR
    S["report.py (source)"] --> C["compile to bytecode<br/>(__pycache__/*.pyc for imported modules)"]
    C --> VM["Python virtual machine<br/>(CPython) runs bytecode"]
    VM --> I["imports: standard library<br/>+ site-packages of the ACTIVE environment"]
    VM --> O["output, exit code<br/>(0, or 1 on an uncaught exception)"]
```

```python
#!/usr/bin/env python3
"""hello.py — first script."""
import platform
import sys

def main() -> int:
    print(f"Python {platform.python_version()} on {platform.node()}")
    print(f"Running from: {sys.executable}")
    return 0

if __name__ == "__main__":       # run main() only when executed, not when imported (like BASH-012's guard)
    sys.exit(main())
```

```bash
python3 hello.py
chmod +x hello.py && ./hello.py
python3 -c 'import sys; print(sys.path)'   # where imports are searched
python3 -i hello.py                         # run, then stay in the interactive prompt
```

## 3. Virtual environments: never `pip install` into the system

RHEL's own tools (`dnf`, `firewalld`, `insights-client`) use the **system Python**. `sudo pip install` can overwrite libraries they need and break them.

```bash
cd ~/work/ocp-audit
python3 -m venv .venv                 # a private Python for this project
source .venv/bin/activate             # BASH-001: `source`, because it changes your shell's PATH
which python; python -m pip --version # both point inside .venv now
python -m pip install requests pyyaml kubernetes
python -m pip freeze > requirements.txt
deactivate
```

```text
.venv/
├── bin/python  → the interpreter for this project
├── bin/pip
└── lib/python3.x/site-packages/   ← packages installed here only
```

| Command | Use |
| --- | --- |
| `python -m pip install -r requirements.txt` | Recreate the environment anywhere |
| `python -m pip list --outdated` | What can be upgraded |
| `pipx install ruff` | Command-line tools, each in its own isolated venv |
| `dnf install python3.12` | A newer interpreter on RHEL 9 alongside the default 3.9 |

Always use `python -m pip`, so pip belongs to the Python you mean.

## 4. Try it yourself

**L1.** Run `hello.py` with the system Python, then inside a venv. Compare `sys.executable`.
**L2.** In the venv, `pip install requests`; outside the venv, `python3 -c 'import requests'`. What happens and why?
**L3.** Use `python3 -X importtime -c 'import json'` and `python3 -m dis hello.py | head` to peek at imports and bytecode.
**L4.** Make an exception happen (`1/0`); read the traceback bottom-up; check the exit code with `echo $?`.
**L5.** Create `requirements.txt`, delete the venv, recreate it from the file.

## 5. Real production scenarios

**S1. `sudo pip install` broke `dnf` on a server** — a system library was replaced. Fix: reinstall the affected RPMs; prevent with venvs or `pipx`, never `sudo pip`.

**S2. A script works on my laptop but not on the bastion** — different Python version or missing packages. Pin versions in `requirements.txt`; check `python3 --version` first.

**S3. Cron runs the script with the wrong Python** — use the venv's interpreter explicitly: `/opt/ocp-audit/.venv/bin/python /opt/ocp-audit/audit.py` (BASH-011).

## 6. Interview questions

1. **Why virtual environments?** Isolate project packages from the system Python and from each other.
2. **What does `if __name__ == "__main__"` do?** Runs code only when executed directly, not when imported.
3. **How does Python find imports?** `sys.path`: script folder, standard library, the active environment's site-packages.
4. **Interpreted or compiled?** Compiled to bytecode, run by the CPython virtual machine.

## Done when

- [ ] I create a venv per project without thinking about it
- [ ] L1–L5 done
