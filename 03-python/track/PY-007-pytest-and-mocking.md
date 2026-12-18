# PY-007 — Testing with `pytest` and mocking the cluster

> **In one sentence:** tests are small functions that call your code with known input and `assert` the result, and **mocking** swaps the real cluster, network or `oc` call for saved responses, so a tool that manages production can be tested on a laptop in seconds.

**Level:** L3 · Production. **Builds on:** [PY-005](PY-005-subprocess-argparse-logging.md), [PY-006](PY-006-rest-apis-requests.md). **Bash equivalent:** [BASH-012](../../01-bash/track/BASH-012-shellcheck-bats-ci.md). **Next:** PY-008 — packaging, linting, CI.

---

## 1. The idea in plain words

You wouldn't test a new fire alarm by setting the building on fire. You hold a **test flame** to the sensor. Mocks are test flames: fake but realistic inputs for code that normally talks to something you can't break.

## 2. pytest basics

```bash
python -m pip install pytest pytest-cov
```

```python
# src/ocp_audit/checks.py
def bad_pods(pods: dict, max_restarts: int = 5) -> list[str]:
    out = []
    for p in pods["items"]:
        ns, name = p["metadata"]["namespace"], p["metadata"]["name"]
        phase = p["status"].get("phase")
        restarts = sum(c.get("restartCount", 0) for c in p["status"].get("containerStatuses", []))
        if phase not in ("Running", "Succeeded") or restarts > max_restarts:
            out.append(f"{ns}/{name}")
    return out
```

```python
# tests/test_checks.py
import json, pytest
from pathlib import Path
from ocp_audit.checks import bad_pods

FIXTURES = Path(__file__).parent / "fixtures"

@pytest.fixture
def pods():
    return json.loads((FIXTURES / "pods.json").read_text())   # saved `oc get pods -A -o json`

def test_pending_pod_is_flagged(pods):
    assert "db/pg-0" in bad_pods(pods)

def test_healthy_pod_is_not_flagged(pods):
    assert "app/web-1" not in bad_pods(pods)

@pytest.mark.parametrize("limit, expected", [(5, True), (10, False)])
def test_restart_threshold(pods, limit, expected):
    assert ("app/web-2" in bad_pods(pods, max_restarts=limit)) is expected
```

```bash
pytest -q                    # run all tests
pytest -k restart -vv        # only matching tests, verbose
pytest --cov=ocp_audit       # coverage
```

## 3. Mocking what you can't touch

```mermaid
flowchart LR
    T["test"] --> C["your function"]
    C -- "subprocess.run / requests.get<br/>(replaced by a mock)" --> M["fake response from<br/>tests/fixtures/*.json"]
    T -. "asserts on result AND on how the mock was called" .-> M
```

**Mock `subprocess.run`** (code from PY-005):

```python
from unittest import mock
from ocp_audit import cli

def test_audit_reads_pods_via_oc(pods_json_text):
    fake = mock.Mock(stdout=pods_json_text, returncode=0)
    with mock.patch("ocp_audit.cli.subprocess.run", return_value=fake) as run:
        report = cli.audit_namespace("app")
    run.assert_called_once()
    assert run.call_args.args[0][:3] == ["oc", "get", "pods"]
    assert report.problems
```

Patch where the name is **used** (`ocp_audit.cli.subprocess.run`), not where it's defined.

**Mock HTTP** with the `responses` library (for `requests`):

```python
import responses

@responses.activate
def test_retries_then_succeeds():
    url = "https://api.lab.example.com:6443/api/v1/pods"
    responses.add(responses.GET, url, status=503)
    responses.add(responses.GET, url, json={"items": [], "metadata": {}}, status=200)
    assert list(list_all(make_session("t"), url)) == []
```

**Other fixtures:** `tmp_path` (a temp folder per test), `monkeypatch` (set env vars, replace functions), `caplog` (check log messages), `capsys` (check printed output).

## 4. What to test

| Test | Example |
| --- | --- |
| Logic with saved real data | `bad_pods` against a saved cluster JSON |
| Edge cases | Pod with no `containerStatuses`; empty list; 10,000 pods |
| Error paths | `oc` returns non-zero; API returns 403; timeout |
| CLI | `main(["--format","json"])` exit code and output |
| Never in unit tests | A real cluster; that's an integration test, run separately |

## 5. Try it yourself

**L1.** Turn `checks.py` and the tests above into a working project; `pytest` passes.
**L2.** Add a fixture file with a pod that has no `containerStatuses`; does `bad_pods` survive?
**L3.** Mock `subprocess.run` for `audit_namespace`; assert the command line used.
**L4.** Test the retrying session with `responses`: 503, 503, 200.
**L5.** Test `main()` exit codes for OK, problems and unreachable cluster with `monkeypatch`.

## 6. Real production scenarios

**S1. A script broke on the first pod without `containerStatuses` (still being scheduled)** — an edge-case fixture would have caught it.

**S2. Nobody dares to refactor the audit tool** — no tests. Fixtures from real (anonymised) cluster output make refactoring safe.

**S3. Tests passed but the tool failed in prod because the mock didn't match reality** — build fixtures from **real** saved outputs, refresh them after cluster upgrades.

## 7. Interview questions

1. **How do you test code that talks to a cluster?** Unit tests with saved JSON fixtures and mocks for subprocess/HTTP; separate integration tests.
2. **Where do you patch with `mock.patch`?** Where the object is looked up (the module that uses it).
3. **What are pytest fixtures?** Reusable setup injected by argument name.

## Done when

- [ ] L1–L5 done; tests run in < 2 s with no cluster
