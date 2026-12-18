# PY-006 — REST APIs with `requests`: tokens, retries, timeouts

> **In one sentence:** almost every platform (OpenShift, Prometheus, vCenter, ServiceNow, NetBox, AAP) has a REST API, and `requests` with a **session, a bearer token, a timeout, retries with backoff and proper TLS verification** is how a Python tool talks to all of them reliably.

**Level:** L2. **Builds on:** [PY-005](PY-005-subprocess-argparse-logging.md). **Next:** PY-007 — testing with pytest.

---

## 1. The idea in plain words

A REST API is a **counter at a government office**: you go to a window (URL), say what you want (GET to read, POST to create, PUT/PATCH to change, DELETE), show your ID (token), and get a numbered answer (status code) plus a form (JSON).

| Status | Means | Your tool should |
| --- | --- | --- |
| 200 / 201 / 204 | OK / created / no content | Continue |
| 400 | Bad request | Fix input; don't retry |
| 401 / 403 | Not logged in / not allowed | Check token / RBAC; don't retry |
| 404 | Not found | Handle as "missing" |
| 409 | Conflict (already exists) | Often fine for idempotent creates |
| 429 | Too many requests | Retry after waiting (`Retry-After`) |
| 500 / 502 / 503 / 504 | Server trouble | Retry with backoff |

## 2. A well-behaved client

```python
from __future__ import annotations   # `str | bool` hints on Python 3.9
import os
import requests
from requests.adapters import HTTPAdapter
from urllib3.util.retry import Retry

def make_session(token: str, ca_bundle: str | bool = True) -> requests.Session:
    s = requests.Session()
    s.headers.update({"Authorization": f"Bearer {token}", "Accept": "application/json"})
    s.verify = ca_bundle                      # path to the cluster CA, or True for system CAs; never False in prod
    retry = Retry(total=5, backoff_factor=1, status_forcelist=[429, 500, 502, 503, 504],
                  allowed_methods=["GET", "PUT", "DELETE", "HEAD", "OPTIONS"])   # not POST: may not be safe to repeat
    s.mount("https://", HTTPAdapter(max_retries=retry))
    return s

api = "https://api.lab.example.com:6443"
s = make_session(token=os.environ["OCP_TOKEN"], ca_bundle="/etc/pki/ocp-ca.crt")
r = s.get(f"{api}/api/v1/namespaces/openshift-dns/pods", timeout=(5, 30))   # (connect, read) seconds
r.raise_for_status()
for pod in r.json()["items"]:
    print(pod["metadata"]["name"], pod["status"]["phase"])
```

| Habit | Why |
| --- | --- |
| `Session` | Reuses TCP/TLS connections; shared headers |
| `timeout=` on **every** call | `requests` waits forever by default |
| Retries only for idempotent methods and 429/5xx | Don't double-create on POST |
| `raise_for_status()` | Turn 4xx/5xx into exceptions |
| `verify=` the right CA | `verify=False` hides man-in-the-middle attacks |
| Token from env/file/secret store | Never in code or Git |

## 3. Pagination

Kubernetes lists can be chunked: pass `limit`, then follow `metadata.continue`.

```python
def list_all(s, url, **params):
    params = {"limit": 500, **params}
    while True:
        r = s.get(url, params=params, timeout=(5, 60)); r.raise_for_status()
        body = r.json(); yield from body["items"]
        token = body["metadata"].get("continue")
        if not token: break
        params["continue"] = token
```

Many other APIs use `next` links or `page` numbers: same loop shape.

## 4. Getting an OpenShift token

| Way | Use |
| --- | --- |
| `oc whoami -t` | Your own session token: quick tests only |
| ServiceAccount + `oc create token <sa> --duration=1h` | Short-lived token for automation |
| Long-lived token Secret for a ServiceAccount | When a tool must run unattended; store in a secret manager, rotate |

Give the ServiceAccount a **read-only** ClusterRole (e.g. `view` or a custom one) for audit tools.

## 5. Try it yourself

**L1.** `GET https://api.github.com/repos/NookireddiDileep/infra-automation-lab` with a timeout; print stars and default branch; print `r.status_code` and a few headers.
**L2.** Call a URL that returns 503 (e.g. `https://httpbin.org/status/503`) with the retrying session; watch the delays (`logging.basicConfig(level=logging.DEBUG)` shows urllib3 retries).
**L3.** On the training cluster: create a ServiceAccount with `view` in your project, get a short-lived token, list pods via the REST API (no `oc` in the script).
**L4.** Implement `list_all` and count all pods with `limit=50`.
**L5.** Try `verify=False` once and read the warning; then point `verify` at the cluster CA (`oc get cm kube-root-ca.crt -o jsonpath='{.data.ca\.crt}' > ca.crt`).

## 6. Real production scenarios

**S1. A report job hung for 6 hours** — no timeout on `requests.get`.

**S2. A retry loop created 5 duplicate tickets** — retried a POST that had actually succeeded. Retry POST only with an idempotency key or a "check first" step.

**S3. `verify=False` copied into production** — TLS verification off. Ship the CA bundle.

**S4. Audit tool used a cluster-admin token** — least privilege: a ServiceAccount with read-only RBAC.

## 7. Interview questions

1. **What makes an API client production-ready?** Session, timeouts, retries with backoff for safe methods, TLS verification, token handling, pagination, clear errors.
2. **Which errors do you retry?** 429 and 5xx on idempotent requests; never 4xx like 400/401/403.
3. **How do you authenticate to the OpenShift API from a script?** Bearer token from a ServiceAccount with limited RBAC; cluster CA for TLS.

## Done when

- [ ] L1–L5 done; I have a reusable `make_session` and `list_all`
