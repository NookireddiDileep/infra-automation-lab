# PY-005 — `subprocess`, `argparse` and `logging`: proper CLI tools

> **In one sentence:** a Python ops tool runs external commands **safely** with `subprocess.run([...])` (a list, no shell, with a timeout), takes options with `argparse` (free `--help`), and reports through `logging` with levels and timestamps, which is everything BASH-006 and BASH-010 did, with fewer traps.

**Level:** L2 · Ops-ready. **Builds on:** [PY-003](PY-003-functions-modules-exceptions.md), [PY-004](PY-004-files-json-yaml-csv-pathlib.md). **Next:** PY-006 — REST APIs.

---

## 1. subprocess

```python
import subprocess, json

def run(cmd: list[str], timeout: int = 60) -> str:
    """Run a command, return stdout; raise on failure or timeout."""
    res = subprocess.run(cmd, capture_output=True, text=True, timeout=timeout, check=True)
    return res.stdout

pods = json.loads(run(["oc", "get", "pods", "-A", "-o", "json"]))
```

| Option | Why |
| --- | --- |
| A **list** of arguments | No shell: no word splitting, no injection (BASH-003 problems gone) |
| `capture_output=True, text=True` | stdout/stderr as strings |
| `check=True` | Raise `CalledProcessError` on non-zero exit |
| `timeout=` | Raise `TimeoutExpired`; never hang forever |
| `shell=True` | **Avoid**; only for fixed strings you wrote, never with user input |

```python
try:
    out = run(["oc", "get", "ns", name])
except subprocess.CalledProcessError as e:
    log.error("oc failed (%s): %s", e.returncode, e.stderr.strip())
except subprocess.TimeoutExpired:
    log.error("oc timed out")
```

For pipelines, do the second step in Python (`json`, `re`) instead of `| grep`.

## 2. argparse

```python
import argparse
from pathlib import Path

def parse_args(argv=None) -> argparse.Namespace:
    p = argparse.ArgumentParser(description="Audit an OpenShift cluster and print a report.")
    p.add_argument("-n", "--namespace", action="append", help="namespace to check (repeatable); default: all")
    p.add_argument("--max-restarts", type=int, default=5, help="flag pods above this (default: %(default)s)")
    p.add_argument("--format", choices=["table", "json", "csv"], default="table")
    p.add_argument("-o", "--output", type=Path, help="write to a file instead of stdout")
    p.add_argument("-v", "--verbose", action="count", default=0, help="-v info, -vv debug")
    p.add_argument("--apply", action="store_true", help="actually make changes (default: dry run)")
    return p.parse_args(argv)
```

You get `-h/--help`, type checks, choices and error messages (exit code 2) for free. Subcommands (`tool check`, `tool fix`): `p.add_subparsers(dest="cmd", required=True)`. Passing `argv` makes it testable: `parse_args(["--format", "json"])`.

## 3. logging

```python
from __future__ import annotations   # lets RHEL 9's Python 3.9 accept `Path | None`
import logging
from pathlib import Path
log = logging.getLogger("ocp_audit")

def setup_logging(verbosity: int, logfile: Path | None = None) -> None:
    level = [logging.WARNING, logging.INFO, logging.DEBUG][min(verbosity, 2)]
    handlers = [logging.StreamHandler()]                      # stderr
    if logfile:
        handlers.append(logging.FileHandler(logfile))
    logging.basicConfig(level=level, handlers=handlers,
                        format="%(asctime)s %(levelname)-7s %(name)s: %(message)s")

log.info("checking %d namespaces", len(namespaces))          # %-style args: formatted only if logged
log.warning("pod %s/%s restarted %d times", ns, pod, n)
log.exception("unexpected error")                           # inside except: adds the traceback
```

- Logs go to **stderr**; the report goes to **stdout** (same rule as BASH-006).
- Under systemd, stderr lands in the journal; no file handler needed.
- Never log tokens or passwords.

## 4. The skeleton every tool uses

```python
def main(argv=None) -> int:
    args = parse_args(argv)
    setup_logging(args.verbose)
    try:
        report = audit(args)
    except ClusterUnreachable as e:
        log.error("%s", e); return 3
    write(report, args.format, args.output)
    return 1 if report.problems else 0

if __name__ == "__main__":
    sys.exit(main())
```

Exit codes like the Bash gate (BASH-013): 0 OK, 1 problems found, 2 usage, 3 can't reach the cluster.

## 5. Try it yourself

**L1.** Port `ping_check.sh` (BASH-005 L6) to Python with `subprocess.run(["ping","-c1","-W1",h], timeout=5)`.
**L2.** Port `sys-health.sh` (BASH-006 L5) with `argparse` (`-t`, `--format json`) and `logging` (`-v`).
**L3.** Call `run(["oc","get","pods","-A","-o","json"])` (or a fake `oc` script on PATH that prints `/tmp/pods.json`) and list not-Running pods.
**L4.** Show why `subprocess.run(f"ls {name}", shell=True)` is dangerous with `name = "x; echo pwned"`, then fix it.
**L5.** Test `parse_args` with three argument lists in a few `assert` lines.

## 6. Real production scenarios

**S1. A script hung forever on one `ssh`** — no `timeout=`. Always set one.

**S2. A hostname with a `;` ran a second command** — `shell=True` with input. Use argument lists.

**S3. JSON report polluted with log lines** — logs printed to stdout. Logging to stderr, data to stdout.

## 7. Interview questions

1. **Run a command safely from Python?** `subprocess.run([...], capture_output=True, text=True, timeout=…, check=True)`.
2. **Why avoid `shell=True`?** Injection and quoting problems.
3. **Why `logging` instead of `print`?** Levels, timestamps, destinations, tracebacks, configurable verbosity.
4. **What do you get from argparse for free?** Help text, type checks, choices, error handling.

## Done when

- [ ] `ping_check` and `sys-health` ported with argparse, logging and timeouts
