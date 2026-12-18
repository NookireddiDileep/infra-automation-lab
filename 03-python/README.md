# 03 · Python for infrastructure — from layman to expert

Same format as the [Bash track](../01-bash/README.md): one article per topic, theory + labs + real scenarios, levels L0–L5.

| ID | Level | Article |
|---|---|---|
| [PY-001](track/PY-001-what-python-is-venv-pip.md) | L0 | What Python is, how a script runs, `venv` and `pip` |
| [PY-002](track/PY-002-types-and-data-structures.md) | L0 | Types and data structures: strings, lists, dicts, sets |
| [PY-003](track/PY-003-functions-modules-exceptions.md) | L1 | Functions, modules and exceptions |
| [PY-004](track/PY-004-files-json-yaml-csv-pathlib.md) | L1 | Files, JSON, YAML and CSV with `pathlib` |
| [PY-005](track/PY-005-subprocess-argparse-logging.md) | L2 | `subprocess`, `argparse` and `logging`: proper CLI tools |
| [PY-006](track/PY-006-rest-apis-requests.md) | L2 | REST APIs with `requests`: tokens, retries, timeouts |
| [PY-007](track/PY-007-pytest-and-mocking.md) | L3 | Testing with `pytest` and mocking the cluster |
| [PY-008](track/PY-008-packaging-ruff-ci.md) | L3 | Packaging (`pyproject.toml`), linting (`ruff`), CI |
| [PY-009](track/PY-009-concurrency-for-ops.md) | L3 | Concurrency for ops: threads, processes, `asyncio` |
| [PY-010](track/PY-010-kubernetes-python-client.md) | L4 | The Kubernetes Python client against OpenShift: audit and reports |
| [PY-011](track/PY-011-prometheus-http-api.md) | L4 | Prometheus HTTP API: querying metrics and building reports |
| [PY-012](track/PY-012-operator-in-python-kopf.md) | L5 | A small operator in Python (`kopf`) |
| [PY-013](track/PY-013-gpu-ai-tooling.md) | L5 | GPU / AI tooling: `nvidia-smi` / DCGM metrics, capacity reports |

## Code layout

Planned layout:
```
03-python/
├── exercises/        p1-ping-check/ · p2-sys-health/ · p3-ocp-api/
└── tools/ocp-audit/  pyproject.toml · src/ · tests/
```
Always use a virtualenv: `python3 -m venv .venv && source .venv/bin/activate`. Plan and exit criteria: [../ROADMAP.md](../ROADMAP.md#phase-3--python-for-ops-5-weeks-28-dec-2026--30-jan-2027).
