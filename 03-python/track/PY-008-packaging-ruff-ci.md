# PY-008 — Packaging (`pyproject.toml`), linting (`ruff`) and CI

> **In one sentence:** a tool becomes something others can install with one command when it has a `pyproject.toml` (name, version, dependencies, a console command), and stays healthy when `ruff` and `pytest` run on every push.

**Level:** L3. **Builds on:** [PY-007](PY-007-pytest-and-mocking.md). **Next:** PY-009 — concurrency.

---

## 1. Project layout

```text
03-python/tools/ocp-audit/
├── pyproject.toml
├── README.md
├── src/ocp_audit/{__init__.py, checks.py, report.py, cli.py}
└── tests/{test_checks.py, fixtures/pods.json}
```

The **`src/` layout** makes tests import the *installed* package, which catches packaging mistakes.

## 2. pyproject.toml

```toml
[build-system]
requires = ["setuptools>=68"]
build-backend = "setuptools.build_meta"

[project]
name = "ocp-audit"
version = "0.1.0"
description = "Audit an OpenShift cluster: unhealthy pods, restart storms, Pending PVCs, node pressure"
requires-python = ">=3.9"
dependencies = ["requests>=2.31", "pyyaml>=6"]

[project.optional-dependencies]
k8s = ["kubernetes>=29"]
dev = ["pytest", "pytest-cov", "responses", "ruff"]

[project.scripts]
ocp-audit = "ocp_audit.cli:main"        # creates an `ocp-audit` command

[tool.ruff]
line-length = 110
[tool.ruff.lint]
select = ["E", "F", "W", "I", "B", "UP", "S"]   # errors, pyflakes, imports, bugbear, pyupgrade, bandit security

[tool.pytest.ini_options]
testpaths = ["tests"]
```

```bash
python -m pip install -e '.[dev]'    # editable install: code changes apply immediately
ocp-audit --help
python -m build                      # wheel + sdist in dist/ (pip install build)
```

`main()` should `return` an exit code; the console script wrapper passes it to `sys.exit`.

## 3. ruff: lint + format

```bash
ruff check .            # lint
ruff check . --fix      # auto-fix safe issues
ruff format .           # format (Black-compatible)
```

The `S` rules (from bandit) flag `subprocess` with `shell=True`, hardcoded passwords, `yaml.load`, `verify=False`, and similar security issues from PY-004 to PY-006.

## 4. CI

```yaml
  python:
    runs-on: ubuntu-latest
    defaults: {run: {working-directory: 03-python/tools/ocp-audit}}
    strategy: {matrix: {python: ["3.9", "3.12"]}}       # RHEL 9 default and a newer one
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: {python-version: "${{ matrix.python }}"}
      - run: python -m pip install -e '.[dev]'
      - run: ruff check . && ruff format --check .
      - run: pytest --cov=ocp_audit --cov-report=term-missing
```

## 5. Shipping to servers

| Way | When |
| --- | --- |
| `pipx install git+https://github.com/<you>/…#subdirectory=…` | One engineer, one bastion |
| A wheel in an internal package index | Several teams |
| An RPM (via `rpmbuild` or `pyproject-rpm-macros`) | RHEL fleets managed with dnf/Satellite |
| A container image | Runs as a Job/CronJob on OpenShift |

## 6. Try it yourself

**L1.** Create the layout and `pyproject.toml`; `pip install -e .`; run `ocp-audit --help`.
**L2.** Run `ruff check .`; fix findings; introduce `shell=True` and see the `S` rule fire.
**L3.** Build a wheel; install it in a fresh venv; run the command.
**L4.** Add the CI job; break a test and watch CI fail.
**L5.** Write a `Containerfile` (UBI9 Python base) that installs the wheel; run it with `podman run` against a mounted kubeconfig.

## 7. Real production scenarios

**S1. "Copy these 6 .py files and pip install these 4 things"** — a package with dependencies and a console command.

**S2. A security review found `verify=False` and `shell=True`** — ruff's `S` rules in CI catch them before review.

**S3. Works on Python 3.12 laptop, fails on RHEL 9 (3.9)** — CI matrix with 3.9; `requires-python`.

## 8. Interview questions

1. **How do you package a Python CLI?** `pyproject.toml` with dependencies and `[project.scripts]`; build a wheel.
2. **What's an editable install?** `pip install -e .`: the environment points at your source folder.
3. **What do you run in CI for Python?** Lint/format (ruff), tests with coverage, across supported Python versions.

## Done when

- [ ] `ocp-audit` installs with `pip install .`, has `--help`, ruff clean, tests in CI (ROADMAP exit criterion)
