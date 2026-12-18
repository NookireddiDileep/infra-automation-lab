# GO-007 — `client-go`: kubeconfig, list, get, watch

> **In one sentence:** `client-go` is the same library `kubectl` and the Kubernetes controllers use to talk to the API server: build a config from a kubeconfig (or the pod's ServiceAccount), create a **clientset**, then list, get, create, update and **watch** typed objects.

**Level:** L3. **Builds on:** [GO-002](GO-002-types-structs-slices-maps.md)–[GO-006](GO-006-concurrency-goroutines-channels-context.md). **Python equivalent:** [PY-010](../../03-python/track/PY-010-kubernetes-python-client.md). **Next:** GO-008 — informers, caches, work queues.

---

## 1. Libraries

| Module | Gives you |
| --- | --- |
| `k8s.io/client-go/kubernetes` | Typed clientset for built-in types (`CoreV1().Pods(ns)`) |
| `k8s.io/client-go/dynamic` | Untyped client for any `GroupVersionResource` (OpenShift types, CRDs) |
| `k8s.io/client-go/tools/clientcmd` | Load kubeconfig like `oc` does |
| `k8s.io/client-go/rest` | `InClusterConfig()` for pods |
| `k8s.io/api/core/v1` | The type definitions (`Pod`, `Node`) |
| `k8s.io/apimachinery` | `metav1.ListOptions`, errors, labels, `wait` |
| `github.com/openshift/client-go` | Typed clients for OpenShift APIs (`config/v1` ClusterOperators, `route/v1`) |

Keep `k8s.io/client-go`, `k8s.io/api` and `k8s.io/apimachinery` on the **same minor version** (e.g. all `v0.31.x`).

## 2. Connecting (out of cluster or in cluster)

```go
func restConfig(kubeconfig string) (*rest.Config, error) {
	if cfg, err := rest.InClusterConfig(); err == nil {
		return cfg, nil                       // running in a pod: ServiceAccount token + CA
	}
	rules := clientcmd.NewDefaultClientConfigLoadingRules()   // $KUBECONFIG or ~/.kube/config
	if kubeconfig != "" {
		rules.ExplicitPath = kubeconfig
	}
	return clientcmd.NewNonInteractiveDeferredLoadingClientConfig(rules, &clientcmd.ConfigOverrides{}).ClientConfig()
}

cfg, err := restConfig("")
if err != nil { log.Fatal(err) }
cfg.QPS, cfg.Burst = 20, 40                  // client-side rate limits: be polite to the API server
cs, err := kubernetes.NewForConfig(cfg)
```

## 3. List, get, update

```go
ctx := context.Background()
pods, err := cs.CoreV1().Pods("").List(ctx, metav1.ListOptions{     // "" = all namespaces
	FieldSelector: "status.phase!=Running,status.phase!=Succeeded",  // filtered by the API server
	Limit:         500,
})
for _, p := range pods.Items {
	fmt.Printf("%s/%s %s\n", p.Namespace, p.Name, p.Status.Phase)
}
// next page: ListOptions{Continue: pods.Continue}

node, err := cs.CoreV1().Nodes().Get(ctx, "worker-03", metav1.GetOptions{})
if apierrors.IsNotFound(err) { /* handle */ }

// change safely: retry on conflict (someone else updated it since we read it)
err = retry.RetryOnConflict(retry.DefaultRetry, func() error {
	n, err := cs.CoreV1().Nodes().Get(ctx, "worker-03", metav1.GetOptions{})
	if err != nil { return err }
	n.Spec.Unschedulable = true                                       // = oc adm cordon
	_, err = cs.CoreV1().Nodes().Update(ctx, n, metav1.UpdateOptions{})
	return err
})
```

Every object has a `resourceVersion`; an `Update` with an old one gets **409 Conflict**: optimistic concurrency. `RetryOnConflict` re-reads and retries.

## 4. OpenShift types with the dynamic client

```go
dyn, _ := dynamic.NewForConfig(cfg)
gvr := schema.GroupVersionResource{Group: "config.openshift.io", Version: "v1", Resource: "clusteroperators"}
list, err := dyn.Resource(gvr).List(ctx, metav1.ListOptions{})
for _, co := range list.Items {
	conds, _, _ := unstructured.NestedSlice(co.Object, "status", "conditions")
	for _, c := range conds {
		m := c.(map[string]any)
		if m["type"] == "Degraded" && m["status"] == "True" {
			fmt.Println("degraded:", co.GetName())
		}
	}
}
```

## 5. Watch

```go
w, err := cs.CoreV1().Events("app").Watch(ctx, metav1.ListOptions{FieldSelector: "type=Warning"})
defer w.Stop()
for ev := range w.ResultChan() {
	e, ok := ev.Object.(*corev1.Event)
	if !ok { continue }
	fmt.Println(ev.Type, e.InvolvedObject.Kind, e.InvolvedObject.Name, e.Reason, e.Message)
}
```

A raw watch can end (timeouts, `410 Gone` when the resourceVersion is too old); production code uses **informers** (GO-008), which re-list and re-watch automatically.

## 6. Testing with the fake clientset

```go
cs := fake.NewSimpleClientset(&corev1.Pod{
	ObjectMeta: metav1.ObjectMeta{Name: "pg-0", Namespace: "db"},
	Status:     corev1.PodStatus{Phase: corev1.PodPending},
})
got, _ := listBadPods(ctx, cs)      // your function takes kubernetes.Interface, not *Clientset
```

Accept `kubernetes.Interface` in your functions (GO-003) so the fake drops in.

## 7. Try it yourself

**L1.** Connect with your kubeconfig; list nodes with Ready status and kubelet version.
**L2.** Implement `oc podhealth check` (GO-005) against the real API with a field selector.
**L3.** List ClusterOperators with the dynamic client; print degraded ones.
**L4.** Watch Warning events in your project while you break a deployment.
**L5.** Unit-test `listBadPods` with the fake clientset.
**L6.** Cordon and uncordon a node **only in a lab where you're allowed** with `RetryOnConflict`; otherwise do it on a ConfigMap in your project.

## 8. Real production scenarios

**S1. A tool hammered the API server** — no QPS limits, listing all pods every second. Set `QPS/Burst`, use field selectors, and informers for repeated reads.

**S2. Updates failed randomly with "the object has been modified"** — 409 conflicts; `RetryOnConflict`.

**S3. A watcher silently stopped after an hour** — raw watches end; use informers.

## 9. Interview questions

1. **How does a Go program authenticate to the cluster?** kubeconfig via clientcmd, or `InClusterConfig()` with the ServiceAccount.
2. **Typed vs dynamic client?** Built-in types with Go structs vs any resource as unstructured maps.
3. **What is a 409 Conflict and how do you handle it?** Stale `resourceVersion`; re-read and retry.
4. **Why not raw watches in production?** They end and need re-listing; informers handle that.

## Done when

- [ ] `oc podhealth` works against the cluster and in unit tests with the fake clientset
