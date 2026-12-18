# PY-012 — A small operator in Python with `kopf`

> **In one sentence:** `kopf` (Kubernetes Operator Pythonic Framework) lets you write an operator as a few decorated Python functions ("when a `Website` is created or changed, do this"), which makes the controller ideas from CE-004 and CE-008 concrete before you write the production-grade version in Go.

**Level:** L5 · Expert. **Builds on:** [PY-010](PY-010-kubernetes-python-client.md). **Theory:** core-engineering CE-004 (controllers) and CE-008 (operators) in [openshift-lab-records](https://github.com/NookireddiDileep/openshift-lab-records/tree/main/core-engineering), whose lab builds the same `Website` operator as a Bash loop. **Go version:** GO-009.

---

## 1. From the Bash mini-operator to kopf

| Bash mini-operator (CE-008) | kopf |
| --- | --- |
| `while true; sleep 10` polling | **Watches** events: reacts within a second |
| `oc apply` heredocs | Kubernetes client calls with real objects |
| No retries, no error handling | Failed handlers are **retried** with backoff |
| Status patched by hand | Return value of a handler becomes status |
| Runs in your terminal | Runs as a Deployment in the cluster |

## 2. The operator

```bash
python -m pip install kopf kubernetes
```

```python
# website_operator.py
import kopf
import kubernetes

def child_objects(name: str, message: str, replicas: int):
    page = {
        "apiVersion": "v1", "kind": "ConfigMap",
        "metadata": {"name": f"{name}-page"},
        "data": {"index.html": f"<h1>{message}</h1>\n"},
    }
    deploy = {
        "apiVersion": "apps/v1", "kind": "Deployment",
        "metadata": {"name": name},
        "spec": {
            "replicas": replicas,
            "selector": {"matchLabels": {"app": name}},
            "template": {
                "metadata": {"labels": {"app": name}},
                "spec": {"containers": [{
                    "name": "web", "image": "registry.access.redhat.com/ubi9/httpd-24",
                    "ports": [{"containerPort": 8080}],
                    "volumeMounts": [{"name": "page", "mountPath": "/var/www/html"}]}],
                    "volumes": [{"name": "page", "configMap": {"name": f"{name}-page"}}]},
            },
        },
    }
    return page, deploy

@kopf.on.create("lab.example.com", "v1", "websites")
@kopf.on.update("lab.example.com", "v1", "websites")
def reconcile(spec, name, namespace, body, logger, **_):
    page, deploy = child_objects(name, spec["message"], spec.get("replicas", 1))
    for obj in (page, deploy):
        kopf.adopt(obj, owner=body)                       # ownerReferences → garbage collection (CE-004)
    core = kubernetes.client.CoreV1Api()
    apps = kubernetes.client.AppsV1Api()
    _apply(lambda: core.create_namespaced_config_map(namespace, page),
           lambda: core.replace_namespaced_config_map(page["metadata"]["name"], namespace, page))
    _apply(lambda: apps.create_namespaced_deployment(namespace, deploy),
           lambda: apps.patch_namespaced_deployment(name, namespace, deploy))
    logger.info("reconciled %s/%s", namespace, name)
    return {"replicas": spec.get("replicas", 1)}           # stored under status.reconcile

def _apply(create, update):
    try:
        create()
    except kubernetes.client.ApiException as e:
        if e.status != 409:                               # 409 = already exists → update instead
            raise
        update()

@kopf.timer("lab.example.com", "v1", "websites", interval=30)
def report_ready(name, namespace, patch, **_):
    d = kubernetes.client.AppsV1Api().read_namespaced_deployment(name, namespace)
    patch.status["ready"] = f"{d.status.ready_replicas or 0}/{d.spec.replicas}"
```

```bash
oc apply -f website-crd.yaml                 # the same CRD as CE-008 lab O1
kopf run website_operator.py --namespace ce008 --verbose     # runs locally with your kubeconfig
oc apply -f shop-website.yaml && oc get web -w
```

Deletion needs no handler: the children carry `ownerReferences`, so the garbage collector removes them (CE-004).

## 3. What kopf does for you

```mermaid
flowchart LR
    W["watch Website objects"] --> Q["per-object queue"]
    Q --> H["handler: reconcile()"]
    H -- "exception" --> R["retry with backoff<br/>(status shows the error)"]
    H -- "ok" --> S["record progress in annotations,<br/>write return value to status"]
    T["timer every 30 s"] --> P["report_ready() patches status"]
```

kopf stores its progress in annotations on the object (`kopf.zalando.org/...`) so a restarted operator knows which changes it already handled.

## 4. Deploying it

Build an image with the script, run it as a Deployment with a ServiceAccount that may `get/list/watch/patch` Websites and `create/update/patch` ConfigMaps and Deployments in its namespaces. That RBAC is exactly what a CSV's `permissions` would declare for OLM (CE-008).

## 5. Try it yourself

**L1.** Run the operator locally against your project (CRD from CE-008); create, change and delete a Website.
**L2.** Scale the Deployment by hand: does the operator put it back? (Hint: this handler only reacts to Website changes. Add `@kopf.on.event` or a timer that re-applies, and discuss the trade-off.)
**L3.** Make the handler fail when `message` is empty (`raise kopf.PermanentError`); watch the status and events.
**L4.** Add a `kopf.on.field("spec.replicas")` handler that logs only replica changes.
**L5.** Containerise and deploy with least-privilege RBAC; delete the pod mid-update and confirm it resumes.

## 6. Real production scenarios

**S1. A team needs a quick internal operator (e.g. "Namespace onboarding" from a small CR)** — kopf gets it running in a day; move to Go if it becomes critical.

**S2. The operator fought with a human editing the Deployment** — decide what the operator owns; document "edit the CR, not the children" (CE-008 section 11).

**S3. Operator crashed and missed changes** — kopf's level-triggered handlers and stored progress let it catch up on restart.

## 7. Interview questions

1. **What does an operator framework give you over a polling script?** Watches, queues, retries, ownership, status handling, restart-safety.
2. **Why `kopf.adopt`?** Sets `ownerReferences` so children are garbage-collected with the CR.
3. **When would you write an operator in Python vs Go?** Python for quick, internal ones; Go (controller-runtime) for production-grade, high-scale or vendor operators.

## Done when

- [ ] L1–L5 done; I can explain how it maps to CE-004's reconcile loop
