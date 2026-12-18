# PY-011 — Prometheus HTTP API: querying metrics and building reports

> **In one sentence:** OpenShift already collects thousands of metrics in Prometheus, and a few lines of Python calling its **HTTP API** with PromQL turn them into capacity and health reports (CPU and memory per namespace, nodes near their limits, top restarting pods) without touching any node.

**Level:** L4 · Platform. **Builds on:** [PY-006](PY-006-rest-apis-requests.md), [PY-010](PY-010-kubernetes-python-client.md). **Next:** PY-012 — an operator in Python.

---

## 1. The idea in plain words

Prometheus is a **time-series database of numbers with labels**: "CPU used by namespace=app at 10:05 = 3.2 cores". **PromQL** asks questions of it; the **HTTP API** returns the answers as JSON.

```mermaid
flowchart LR
    E["exporters: kubelet/cAdvisor, node-exporter,<br/>kube-state-metrics, DCGM (GPUs)"] --> P["Prometheus (openshift-monitoring)"]
    P --> T["Thanos Querier<br/>(route in openshift-monitoring)"]
    T -- "GET /api/v1/query?query=… + bearer token" --> PY["your Python report"]
```

On OpenShift, query through the **Thanos Querier** route; it needs a token with permission to read cluster metrics (the `cluster-monitoring-view` ClusterRole).

```bash
oc get route thanos-querier -n openshift-monitoring -o jsonpath='{.spec.host}'
oc adm policy add-cluster-role-to-user cluster-monitoring-view -z ocp-audit -n ops-tools   # for an automation ServiceAccount
```

## 2. The API

| Endpoint | Returns |
| --- | --- |
| `/api/v1/query?query=…&time=…` | **Instant** vector: one value per series at one time |
| `/api/v1/query_range?query=…&start=…&end=…&step=…` | **Range**: a series of values per series |
| `/api/v1/series`, `/api/v1/labels` | Discover what exists |
| `/api/v1/alerts`, `/api/v1/rules` | Current alerts and rules |

```python
def prom_query(s, base, promql, ts=None):
    params = {"query": promql}
    if ts: params["time"] = ts
    r = s.get(f"{base}/api/v1/query", params=params, timeout=(5, 60)); r.raise_for_status()
    body = r.json()
    if body["status"] != "success":
        raise RuntimeError(body.get("error"))
    return [(res["metric"], float(res["value"][1])) for res in body["data"]["result"]]
```

(`s` is the session from PY-006, with the token and the cluster CA.)

## 3. Useful PromQL for reports

| Question | PromQL |
| --- | --- |
| CPU cores used per namespace (5 min avg) | `sum by (namespace) (rate(container_cpu_usage_seconds_total{container!=""}[5m]))` |
| Memory working set per namespace (bytes) | `sum by (namespace) (container_memory_working_set_bytes{container!=""})` |
| Requested CPU per namespace | `sum by (namespace) (kube_pod_container_resource_requests{resource="cpu"})` |
| Node memory available % | `100 * node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes` |
| Root filesystem free % per node | `100 * node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"}` |
| Restarts in the last hour | `topk(10, increase(kube_pod_container_status_restarts_total[1h]))` |
| Firing alerts | `ALERTS{alertstate="firing"}` |

Metric names can differ slightly by OpenShift version; check them with `/api/v1/series` or in the console under **Observe → Metrics** first.

## 4. A capacity report

```python
used = dict((m["namespace"], v) for m, v in prom_query(s, base,
    'sum by (namespace) (rate(container_cpu_usage_seconds_total{container!=""}[1h]))'))
req = dict((m["namespace"], v) for m, v in prom_query(s, base,
    'sum by (namespace) (kube_pod_container_resource_requests{resource="cpu"})'))

print("| namespace | requested cores | used cores (1h avg) | used / requested |")
print("|---|---:|---:|---:|")
for ns in sorted(req, key=lambda n: req[n], reverse=True)[:15]:
    u = used.get(ns, 0.0)
    print(f"| {ns} | {req[ns]:.2f} | {u:.2f} | {u / req[ns]:.0%} |")
```

Namespaces using 10% of what they request are the right-sizing targets (compare daily lab [day-007 quota right-sizing](../../daily-labs/day-007-quota-rightsizing-report/README.md)).

## 5. Try it yourself

**L1.** Get the Thanos route and a token with `cluster-monitoring-view` (or use your own if you have it); run `up` as a query.
**L2.** Implement `prom_query`; print CPU per namespace.
**L3.** Build the requested-vs-used report; add memory.
**L4.** Use `query_range` for the last 24 h of one node's memory available %, step 15m; print min/avg/max.
**L5.** Save one real JSON response as a fixture and unit-test your report function (PY-007).

## 6. Real production scenarios

**S1. "We need more nodes"** — the report shows big requests and low usage: right-size requests first.

**S2. A capacity review needed numbers for the last month** — `query_range` with a 1h step, aggregated in Python, exported to CSV.

**S3. Report broke after an upgrade** — a metric or label changed. Check `/api/v1/series` for the new name; keep queries in one config file.

## 7. Interview questions

1. **Instant vs range query?** One value per series at a time vs values over a window.
2. **How do you query OpenShift metrics from a script?** Thanos Querier route, bearer token with `cluster-monitoring-view`, `/api/v1/query`.
3. **`rate` vs `increase`?** Per-second average vs total increase over the window.

## Done when

- [ ] Requested-vs-used CPU and memory report works and is unit-tested
