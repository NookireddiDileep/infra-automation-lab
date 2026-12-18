# 03 · Python for infrastructure — from layman to expert (planned)

Same format as the [Bash track](../01-bash/README.md): one article per topic, theory + labs + real scenarios, levels L0–L5.

| ID | Level | Article |
|---|---|---|
| PY-001 | L0 | What Python is, how a script runs, `venv` and `pip` |
| PY-002 | L0 | Types and data structures: strings, lists, dicts, sets |
| PY-003 | L1 | Functions, modules and exceptions |
| PY-004 | L1 | Files, JSON, YAML and CSV with `pathlib` |
| PY-005 | L2 | `subprocess`, `argparse` and `logging`: proper CLI tools |
| PY-006 | L2 | REST APIs with `requests`: tokens, retries, timeouts |
| PY-007 | L3 | Testing with `pytest` and mocking the cluster |
| PY-008 | L3 | Packaging (`pyproject.toml`), linting (`ruff`), CI |
| PY-009 | L3 | Concurrency for ops: threads, processes, `asyncio` |
| PY-010 | L4 | The Kubernetes Python client against OpenShift: audit and reports |
| PY-011 | L4 | Prometheus HTTP API: querying metrics and building reports |
| PY-012 | L5 | A small operator in Python (`kopf`) |
| PY-013 | L5 | GPU / AI tooling: `nvidia-smi` / DCGM metrics, capacity reports |

## Code layout

Planned layout:
```
03-python/
├── exercises/        p1-ping-check/ · p2-sys-health/ · p3-ocp-api/
└── tools/ocp-audit/  pyproject.toml · src/ · tests/
```
Always use a virtualenv: `python3 -m venv .venv && source .venv/bin/activate`. Plan and exit criteria: [../ROADMAP.md](../ROADMAP.md#phase-3--python-for-ops-5-weeks-28-dec-2026--30-jan-2027).
