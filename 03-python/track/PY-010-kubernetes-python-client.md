# PY-010 — The Kubernetes Python client against OpenShift: audits and reports

> **In one sentence:** the official `kubernetes` Python client (plus `openshift`'s dynamic client for OpenShift-only types) gives typed, paginated, authenticated access to every object, so a cluster audit becomes ordinary Python over lists and dicts, with no `oc` or text parsing.

**Level:** L4 · Platform. **Builds on:** [PY-006](PY-006-rest-apis-requests.md)–[PY-009](PY-009-concurrency-for-ops.md). **Bash version:** [BASH-013](../../01-bash/track/BASH-013-bash-for-openshift.md). **Ansible version:** [ANS-011](../../02-ansible/track/ANS-011-openshift-day2-kubernetes-core.md).

---

## 1. Two clients

| Client | Good for |
| --- | --- |
| **Typed API classes** (`CoreV1Api`, `AppsV1Api`…) | Built-in Kubernetes types: pods, nodes, deployments, events |
| **Dynamic client** (`kubernetes.dynamic`) | Any type by `apiVersion` + `kind`, including OpenShift (`ClusterOperator`, `Route`, `MachineConfigPool`) and CRDs |

```bash
python -m pip install kubernetes
```

## 2. Connecting

```python
from kubernetes import client, config
from kubernetes.dynamic import DynamicClient

def connect():
    try:
        config.load_incluster_config()       # running in a pod with a ServiceAccount
    except config.ConfigException:
        config.load_kube_config()            # KUBECONFIG or ~/.kube/config (after `oc login`)
    api_client = client.ApiClient()
    return client.CoreV1Api(api_client), DynamicClient(api_client)

core, dyn = connect()
```

The same code works from the bastion (kubeconfig) and as an OpenShift CronJob (in-cluster ServiceAccount): that's how the audit can run on a schedule inside the cluster.

## 3. An audit

```python
from collections import Counter

def pod_problems(core, max_restarts=5):
    rows = []
    for p in core.list_pod_for_all_namespaces(watch=False, limit=500).items:   # see pagination note below
        cs = p.status.container_statuses or []
        restarts = sum(c.restart_count for c in cs)
        waiting = [c.state.waiting.reason for c in cs if c.state and c.state.waiting]
        if p.status.phase not in ("Running", "Succeeded") or restarts > max_restarts or waiting:
            rows.append({"ns": p.metadata.namespace, "pod": p.metadata.name, "phase": p.status.phase,
                         "restarts": restarts, "waiting": ",".join(waiting)})
    return rows

def degraded_operators(dyn):
    co_api = dyn.resources.get(api_version="config.openshift.io/v1", kind="ClusterOperator")
    out = []
    for co in co_api.get().items:
        cond = {c.type: c.status for c in co.status.conditions}
        if cond.get("Available") != "True" or cond.get("Degraded") == "True":
            out.append(co.metadata.name)
    return out

def node_pressure(core):
    bad = []
    for n in core.list_node().items:
        cond = {c.type: c.status for c in n.status.conditions}
        flags = [t for t in ("MemoryPressure", "DiskPressure", "PIDPressure") if cond.get(t) == "True"]
        if cond.get("Ready") != "True" or flags or n.spec.unschedulable:
            bad.append({"node": n.metadata.name, "ready": cond.get("Ready"), "pressure": flags})
    return bad

def pending_pvcs(core):
    return [f"{p.metadata.namespace}/{p.metadata.name}"
            for p in core.list_persistent_volume_claim_for_all_namespaces().items
            if p.status.phase == "Pending"]
```

**Pagination:** for very large clusters pass `limit` and loop with `_continue=resp.metadata._continue` (same idea as PY-006).

**Typed vs dict:** typed objects use snake_case (`container_statuses`); the dynamic client and raw JSON use camelCase (`containerStatuses`). `client.ApiClient().sanitize_for_serialization(obj)` turns a typed object into a plain dict for JSON reports.

## 4. Watching instead of polling

```python
from kubernetes import watch
w = watch.Watch()
for ev in w.stream(core.list_namespaced_event, namespace="app", timeout_seconds=300):
    e = ev["object"]
    if e.type == "Warning":
        print(e.last_timestamp, e.involved_object.kind, e.involved_object.name, e.reason, e.message)
```

This is the same **watch** mechanism controllers use (CE-004; GO-008).

## 5. Running it as an OpenShift CronJob

```yaml
apiVersion: batch/v1
kind: CronJob
metadata: {name: ocp-audit, namespace: ops-tools}
spec:
  schedule: "*/30 * * * *"
  jobTemplate:
    spec:
      template:
        spec:
          serviceAccountName: ocp-audit          # bound to a read-only ClusterRole
          restartPolicy: Never
          containers:
            - name: audit
              image: quay.io/<you>/ocp-audit:0.1.0
              args: ["--format", "json"]
```

## 6. Try it yourself

**L1.** Connect with your kubeconfig; list nodes and print name, Ready, kubelet version.
**L2.** Implement the four audit functions; print a Markdown report.
**L3.** Use the dynamic client to list `MachineConfigPool`s and flag any not `Updated`.
**L4.** Watch Warning events in your project for 5 minutes while you break a deployment (bad image).
**L5.** Make `pod_problems` testable: accept a list of pod dicts, and feed it saved JSON in pytest (PY-007).
**L6.** Package as `ocp-audit`, build an image, run it as a CronJob with a read-only ServiceAccount.

## 7. Real production scenarios

**S1. A Bash audit broke after `oc` output changed** — the Python client returns structured objects; nothing to parse.

**S2. The audit OOMKilled on a 30,000-pod cluster** — listing everything in one call; use `limit`/`_continue` pagination and process page by page.

**S3. Audit job had cluster-admin** — dedicated ServiceAccount, read-only ClusterRole.

## 8. Interview questions

1. **Typed client vs dynamic client?** Built-in types with classes vs any `apiVersion/kind`, including OpenShift types and CRDs.
2. **How does the same script run both outside and inside the cluster?** `load_incluster_config()` with a fallback to `load_kube_config()`.
3. **Polling vs watch?** Watch streams changes as they happen; cheaper for the API server and faster.

## Done when

- [ ] `ocp-audit` reports pods, operators, nodes, PVCs, tested with fixtures, runs as a CronJob (Python capstone)
