# GO-011 — Controller design at scale: leader election, rate limits, finalizers, conversion webhooks

> **In one sentence:** a controller that's correct on a lab cluster can still take down a production one, so expert design adds **leader election** (one active replica), **client and queue rate limits**, **finalizers** for cleanup outside the cluster, **server-side apply** to share fields politely, and **versioned APIs** with conversion, which is the difference between "an operator" and "a platform component".

**Level:** L5 · Expert / SME. **Builds on:** [GO-008](GO-008-informers-caches-workqueues.md)–[GO-010](GO-010-testing-and-shipping-operators.md). **Theory:** CE-004 (leader election, finalizers, controllers fighting). **Next:** GO-012 — a GPU-aware controller.

---

## 1. The checklist

| Concern | What goes wrong | Design answer |
| --- | --- | --- |
| **High availability** | 2 replicas both reconcile → fights, duplicate actions | **Leader election** with a Lease; only the leader runs controllers (`LeaderElection: true` in the manager) |
| **API load** | Thousands of GETs/sec, throttled by API Priority and Fairness | Read from the cache; `QPS`/`Burst` on the client; watch only needed namespaces/labels (cache selectors) |
| **Retry storms** | A broken object retried in a tight loop | Work-queue rate limiter (exponential per item + overall bucket); `RequeueAfter` for "check later" |
| **Memory** | Caching every Secret/ConfigMap in a 30k-object cluster | Cache selectors (`ByObject` label/field selectors), metadata-only watches, `DefaultNamespaces` |
| **External resources** | CR deleted, the cloud LB/DNS record it created stays forever | **Finalizer**: block deletion until cleanup is done, then remove it |
| **Field ownership** | Your operator, an HPA and Argo CD all write the same object | **Server-side apply** with a field manager; own only your fields |
| **API evolution** | v1alpha1 → v1 changes a field shape | Multiple versions, one storage version, **conversion webhook** (or hub-and-spoke conversion in controller-runtime) |
| **Observability** | "Is it working?" unanswerable | Conditions on every CR, Events, Prometheus metrics (reconcile count, errors, duration, queue depth) |
| **Safety** | A bug deletes data across the fleet | Dry-run modes, guardrails in reconcile, canary clusters, pausing annotation (`…/paused: "true"`) |

## 2. Finalizers

```go
const fin = "lab.example.com/cleanup"

if site.DeletionTimestamp.IsZero() {
	if controllerutil.AddFinalizer(&site, fin) {          // add once
		return ctrl.Result{}, r.Update(ctx, &site)
	}
} else {
	if controllerutil.ContainsFinalizer(&site, fin) {
		if err := r.deleteExternalDNS(ctx, &site); err != nil {
			return ctrl.Result{}, err                     // keep the finalizer; retry later
		}
		controllerutil.RemoveFinalizer(&site, fin)
		return ctrl.Result{}, r.Update(ctx, &site)
	}
	return ctrl.Result{}, nil
}
```

```mermaid
sequenceDiagram
    participant U as user
    participant API as API server
    participant C as controller
    U->>API: delete Website shop
    API->>API: set deletionTimestamp (object stays: finalizer present)
    API->>C: update event
    C->>C: clean external DNS record
    C->>API: remove finalizer
    API->>API: no finalizers left → object deleted → GC deletes children
```

The CE-008 break-and-fix row "CR stuck in Terminating" is this mechanism when the controller is gone.

## 3. Server-side apply

```go
patch := &appsv1.Deployment{ /* only the fields this operator owns */ }
err := r.Patch(ctx, patch, client.Apply, client.FieldOwner("website-operator"), client.ForceOwnership)
```

The API server records which manager owns which field (`metadata.managedFields`, the same field CE-004 used to find "who changed this"). Two managers setting the same field get a **conflict** instead of silently overwriting each other.

## 4. Leader election and the manager

```go
mgr, err := ctrl.NewManager(cfg, ctrl.Options{
	LeaderElection:          true,
	LeaderElectionID:        "website-operator.lab.example.com",
	HealthProbeBindAddress:  ":8081",
	Metrics:                 metricsserver.Options{BindAddress: ":8443", SecureServing: true},
	Cache: cache.Options{DefaultNamespaces: map[string]cache.Config{"ce008": {}}},
})
```

`oc get lease -n <operator-ns>` shows the current holder, exactly like the kube-controller-manager's lease in CE-004.

## 5. Try it yourself

**L1.** Run 2 replicas of your GO-009 operator with leader election; kill the leader; time the hand-over.
**L2.** Add a finalizer that "cleans" an external resource (write/delete a file in a ConfigMap as a stand-in); delete a Website and watch `deletionTimestamp`.
**L3.** Stop the operator, delete a Website: see it stuck `Terminating`; start the operator and watch it finish.
**L4.** Switch Deployment writes to server-side apply; manually set an annotation with `oc annotate`; confirm the operator leaves it alone (different field manager).
**L5.** Add Prometheus metrics: a counter of reconciles by result; scrape `/metrics`.
**L6.** Add a `v2` API version with a renamed field and a conversion function; store `v1`, read `v2`.

## 6. Real production scenarios

**S1. API server throttled after an operator upgrade** — a new watch on all Secrets cluster-wide. Cache selectors and namespace scoping.

**S2. Thousands of CRs stuck `Terminating` after an operator was uninstalled** — finalizers with no controller. Uninstall order: delete CRs first, then the operator (CE-008 lab O12).

**S3. Operator and GitOps tool flipping a field forever** — server-side apply ownership; decide one owner per field.

## 7. Interview questions

1. **Why leader election?** Only one replica reconciles; others are hot standbys.
2. **What is a finalizer for?** Cleanup that must happen before an object disappears, often outside the cluster.
3. **How do you keep a controller from overloading the API server?** Cache reads, scoped informers, client QPS/Burst, rate-limited queues, no tight requeues.
4. **Server-side apply vs update?** Field ownership and conflict detection vs whole-object replace.
5. **How do you change a CRD's schema safely?** New version, conversion, storage version migration, keep old versions served until clients move.

## Done when

- [ ] L1–L5 done on my operator; I can review another operator against the checklist
