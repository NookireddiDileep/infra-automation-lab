# PY-003 — Functions, modules and exceptions

> **In one sentence:** functions give each step a name and a contract, modules split a tool into files you can import and test, and **exceptions** replace Bash's "check `$?` after every line" with errors that stop the program by default and can be caught exactly where you know how to handle them.

**Level:** L1. **Builds on:** [PY-002](PY-002-types-and-data-structures.md). **Bash equivalent:** [BASH-006](../../01-bash/track/BASH-006-arguments-functions-getopts.md), [BASH-009](../../01-bash/track/BASH-009-strict-mode-traps-error-handling.md). **Next:** PY-004 — files, JSON, YAML, CSV.

---

## 1. Functions

```python
def disk_usage_pct(path: str = "/") -> float:
    """Return used space of `path` in percent."""
    import shutil
    total, used, _free = shutil.disk_usage(path)
    return used * 100 / total

def check_disks(paths: list[str], threshold: float = 80.0) -> list[str]:
    """Return the paths at or above `threshold` percent."""
    return [p for p in paths if disk_usage_pct(p) >= threshold]

full = check_disks(["/", "/var"], threshold=85)
```

| Habit | Why |
| --- | --- |
| Type hints (`path: str -> float`) | Readable contract; editors and `mypy` catch mistakes |
| Docstring | `help(check_disks)` explains it |
| Return values, don't print inside | The caller decides how to show results; easy to test |
| Keyword arguments for options | `check_disks(paths, threshold=85)` reads clearly |
| `*args`, `**kwargs` only when needed | Explicit is better |

Variables inside a function are **local by default** (unlike Bash, BASH-006).

## 2. Modules and packages

```text
ocp_audit/
├── pyproject.toml
├── src/ocp_audit/
│   ├── __init__.py
│   ├── checks.py       # def bad_pods(pods): …
│   ├── report.py       # def to_markdown(rows): …
│   └── cli.py          # argparse + main()
└── tests/test_checks.py
```

```python
from ocp_audit.checks import bad_pods        # import one name
import ocp_audit.report as report            # import a module
```

The **standard library** covers most ops needs: `os`, `pathlib`, `shutil`, `subprocess`, `json`, `csv`, `re`, `datetime`, `logging`, `argparse`, `socket`, `concurrent.futures`, `ipaddress`, `hashlib`.

## 3. Exceptions

```mermaid
flowchart TB
    R["raise / error in a call"] --> U{"caught by an except<br/>for that type, here or in a caller?"}
    U -- yes --> H["handle: retry, skip, log, re-raise"]
    U -- no --> T["program stops: traceback, exit code 1"]
    H --> F["finally: always runs (cleanup)"]
```

```python
import json, logging, sys

def load_config(path: str) -> dict:
    try:
        with open(path) as f:                       # `with` closes the file even on error
            return json.load(f)
    except FileNotFoundError:
        logging.error("config %s not found", path)
        raise                                       # re-raise: the caller decides
    except json.JSONDecodeError as e:
        raise ValueError(f"{path}: invalid JSON at line {e.lineno}") from e

try:
    cfg = load_config("/etc/ocp-audit.json")
except (FileNotFoundError, ValueError) as e:
    print(f"ERROR: {e}", file=sys.stderr)
    sys.exit(2)
```

| Rule | Why |
| --- | --- |
| Catch **specific** exceptions | `except Exception:` hides bugs |
| Never bare `except:` | Also catches Ctrl+C (`KeyboardInterrupt`) and `sys.exit` |
| Catch where you can **do** something | Otherwise let it rise |
| `raise … from e` | Keeps the original cause in the traceback |
| `with` for files, locks, connections | Cleanup guaranteed (like `trap EXIT`) |
| Custom exceptions for your domain | `class ClusterUnreachable(Exception): pass` |

## 4. Try it yourself

**L1.** Write `disk_usage_pct` and `check_disks`; call `help()` on them.
**L2.** Split the code into `checks.py` and `main.py`; import and run.
**L3.** Call `load_config` with a missing file, an invalid JSON file and a good one; read each traceback.
**L4.** Write `retry(func, attempts=3, delay=2)` that retries on `ConnectionError` with backoff (compare BASH-009's `retry`).
**L5.** Define `ClusterUnreachable` and raise it from a function that checks `socket.create_connection((host, 6443), timeout=3)`.

## 5. Real production scenarios

**S1. A report "succeeded" but was empty** — a broad `except Exception: pass` swallowed the real error. Catch specific errors and log them.

**S2. Ctrl+C wouldn't stop a script** — a bare `except:` caught `KeyboardInterrupt`.

**S3. One unreachable host aborted a 300-host audit** — catch the network error per host, record it, continue, and report failures at the end.

## 6. Interview questions

1. **How do exceptions differ from exit codes?** They stop by default, carry type and message, and can be caught anywhere up the call stack.
2. **Why not `except Exception:` everywhere?** Hides bugs; catch what you can handle.
3. **What does `with` guarantee?** Cleanup (`__exit__`) even when an exception happens.
4. **What does `raise … from e` do?** Chains the original exception as the cause.

## Done when

- [ ] L1–L5 done; my functions return values and raise specific errors
