# GO-012 — A GPU-aware controller: node labels and device-plugin resources

> **In one sentence:** the GPU Operator makes GPUs schedulable, but platform teams still need their own controllers on top: one that **watches GPU nodes and pods**, reports allocated vs idle GPUs per node, and **taints or labels unhealthy GPU nodes** so the scheduler stops placing jobs there, which ties together every layer of my stack.

**Level:** L5 · layer 6 (AI infrastructure). **Builds on:** [GO-008](GO-008-informers-caches-workqueues.md)–[GO-011](GO-011-controller-design-at-scale.md). **Same problem in other languages:** [BASH-016](../../01-bash/track/BASH-016-gpu-ai-node-scripting.md), [PY-013](../../03-python/track/PY-013-gpu-ai-tooling.md). **Theory:** GPU Operator in CE-008.

---

## 1. What Kubernetes knows about GPUs

```mermaid
flowchart LR
    DP["NVIDIA device plugin (DaemonSet)"] -- "registers nvidia.com/gpu: 8" --> K["kubelet"]
    K -- "node status: capacity / allocatable" --> API["API server"]
    GFD["GPU Feature Discovery"] -- "labels: nvidia.com/gpu.product, gpu.count, mig…" --> API
    P["pod: limits nvidia.com/gpu: 2"] --> S["scheduler: fits only on nodes with 2 free"]
    S --> API
    CTRL["your controller"] -- "watch nodes + pods (informers)" --> API
    CTRL -- "taint / label / status / metrics" --> API
```

| Signal | Where |
| --- | --- |
| GPUs a node offers | `node.Status.Allocatable["nvidia.com/gpu"]` |
| GPUs a pod uses | Sum of `container.Resources.Limits["nvidia.com/gpu"]` (GPUs can't be overcommitted: requests = limits) |
| GPU model, memory, MIG mode | Node labels from GPU Feature Discovery (`nvidia.com/gpu.product`, `nvidia.com/gpu.memory`, …) |
| Health / utilisation | DCGM metrics in Prometheus (PY-013), or the device plugin reducing allocatable when a GPU goes unhealthy |

## 2. The controller's job

1. Keep a per-node view: **allocatable**, **allocated** (from running pods), **free**.
2. Publish it: Prometheus metrics (`gpu_allocated{node}`, `gpu_free{node}`) and a summary annotation on the node.
3. Guard: if a GPU node's allocatable drops below its expected count (from a label like `lab.example.com/expected-gpus: "8"`) the controller adds a taint `lab.example.com/gpu-degraded=true:NoSchedule` and an Event; it removes the taint when the count is back.

## 3. Core logic

```go
const (
	gpuRes      = corev1.ResourceName("nvidia.com/gpu")
	expectedKey = "lab.example.com/expected-gpus"
	taintKey    = "lab.example.com/gpu-degraded"
)

// Reconcile one node: requests come from the node informer AND from a pod watch mapped to its node
func (r *GPUNodeReconciler) Reconcile(ctx context.Context, req ctrl.Request) (ctrl.Result, error) {
	var node corev1.Node
	if err := r.Get(ctx, req.NamespacedName, &node); err != nil {
		return ctrl.Result{}, client.IgnoreNotFound(err)
	}
	alloc := node.Status.Allocatable[gpuRes]
	if alloc.IsZero() && node.Labels[expectedKey] == "" {
		return ctrl.Result{}, nil                         // not a GPU node
	}

	var pods corev1.PodList                                  // from the cache, indexed by node name
	if err := r.List(ctx, &pods, client.MatchingFields{"spec.nodeName": node.Name}); err != nil {
		return ctrl.Result{}, err
	}
	var used int64
	for _, p := range pods.Items {
		if p.Status.Phase == corev1.PodSucceeded || p.Status.Phase == corev1.PodFailed {
			continue
		}
		for _, c := range p.Spec.Containers {
			if q, ok := c.Resources.Limits[gpuRes]; ok {
				used += q.Value()
			}
		}
	}
	gpuAllocated.WithLabelValues(node.Name).Set(float64(used))            // Prometheus gauges
	gpuFree.WithLabelValues(node.Name).Set(float64(alloc.Value() - used))

	want, _ := strconv.ParseInt(node.Labels[expectedKey], 10, 64)
	degraded := want > 0 && alloc.Value() < want
	return ctrl.Result{}, r.setTaint(ctx, &node, degraded)               // add/remove taint with a patch
}

func (r *GPUNodeReconciler) SetupWithManager(mgr ctrl.Manager) error {
	// index pods by node so List(MatchingFields{"spec.nodeName": …}) reads from the cache
	if err := mgr.GetFieldIndexer().IndexField(context.Background(), &corev1.Pod{}, "spec.nodeName",
		func(o client.Object) []string { return []string{o.(*corev1.Pod).Spec.NodeName} }); err != nil {
		return err
	}
	return ctrl.NewControllerManagedBy(mgr).
		For(&corev1.Node{}).
		Watches(&corev1.Pod{}, handler.EnqueueRequestsFromMapFunc(           // pod change → reconcile its node
			func(_ context.Context, o client.Object) []reconcile.Request {
				if n := o.(*corev1.Pod).Spec.NodeName; n != "" {
					return []reconcile.Request{{NamespacedName: types.NamespacedName{Name: n}}}
				}
				return nil
			})).
		Complete(r)
}
```

Design points from GO-011: watch pods **cluster-wide but cache only what you need** (metadata or a label selector for GPU workloads, if your pods are labelled); patch taints (don't `Update` the whole node, which the kubelet also writes); add leader election; expose metrics.

## 4. Try it yourself

No GPU needed for L1–L4: give a lab node (or a kind/envtest node object) a fake allocatable value.

**L1.** In envtest, create a Node with `allocatable["nvidia.com/gpu"]=8` and label `expected-gpus=8`, plus pods requesting 2 and 3 GPUs; assert `gpu_free=3`.
**L2.** Patch the node's allocatable to 7; assert the taint appears; back to 8, taint removed.
**L3.** Unit-test the GPU-sum logic with table-driven cases: init containers, completed pods, no limits.
**L4.** Add a `gpuwatch` subcommand to your `oc` plugin (GO-005) that prints the same table from the API (no controller).
**L5.** On a cluster with the GPU Operator: run the controller read-only (metrics only, taint disabled by a flag), compare with PY-013's report.

## 5. Real production scenarios

**S1. Jobs kept landing on a node with a dead GPU, failing after an hour** — allocatable dropped but nobody noticed. The controller taints the node and raises an Event/alert.

**S2. "The cluster is full" but GPUs look idle** — allocated vs used: pods holding GPUs while doing nothing (join with DCGM, PY-013).

**S3. The controller fought the kubelet over node status** — it used `Update` on the node; use targeted patches on spec/labels/taints only.

## 6. Interview questions

1. **How does Kubernetes know a node has GPUs?** The device plugin registers `nvidia.com/gpu` with the kubelet, which reports allocatable.
2. **How would you stop scheduling to a node with a failed GPU?** Taint it (automatically, by a controller watching allocatable or DCGM health).
3. **Why index pods by node name in the cache?** Fast per-node lookups without listing all pods each reconcile.
4. **What are the risks of a controller writing to Nodes?** Conflicts with the kubelet and other controllers; patch narrowly, leader-elect, rate-limit.

## Done when

- [ ] L1–L4 done in envtest; I can explain the full path from GPU hardware to a scheduled pod across all six layers of my stack
