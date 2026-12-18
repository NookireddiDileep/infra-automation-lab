# GO-008 — Informers, caches and work queues: the inside of every controller

> **In one sentence:** an **informer** lists and then watches a resource, keeps a local **cache** so reads cost the API server nothing, and calls your handlers on add/update/delete; handlers only put a **key** (`namespace/name`) on a rate-limited **work queue**, and workers pull keys and reconcile, which is exactly how the kube-controller-manager, every OpenShift operator and CE-004's "watch → cache → queue → reconcile" work.

**Level:** L3. **Builds on:** [GO-006](GO-006-concurrency-goroutines-channels-context.md), [GO-007](GO-007-client-go-basics.md). **Theory:** core-engineering CE-004 section 4 (inside a controller). **Next:** GO-009 — a real operator.

---

## 1. The machinery

```mermaid
flowchart LR
    API["API server"] -- "LIST then WATCH" --> R["Reflector"]
    R --> D["DeltaFIFO"]
    D --> I["Indexer (local cache)"]
    D --> H["Event handlers<br/>OnAdd / OnUpdate / OnDelete"]
    H -- "enqueue key ns/name" --> Q["Rate-limited work queue<br/>(dedups keys)"]
    Q --> W["Workers: reconcile(key)"]
    W -- "read from cache (Lister)" --> I
    W -- "writes go to the API" --> API
    W -- "error → AddRateLimited(key)" --> Q
```

| Piece | Job |
| --- | --- |
| **Reflector** | LIST once, then WATCH from that resourceVersion; re-lists if the watch breaks |
| **Indexer / Lister** | In-memory cache; `lister.Pods(ns).Get(name)` reads here, not the API |
| **SharedInformerFactory** | One informer per resource type shared by all your controllers (one watch, many users) |
| **Resync period** | Re-delivers every cached object periodically, so drift gets reconciled even without events |
| **Work queue** | Holds keys; the same key added 10 times while waiting is processed once; failures back off |

## 2. A minimal controller

```go
type Controller struct {
	cs     kubernetes.Interface
	lister listersv1.PodLister
	synced cache.InformerSynced
	queue  workqueue.TypedRateLimitingInterface[string]
}

func NewController(cs kubernetes.Interface, f informers.SharedInformerFactory) *Controller {
	inf := f.Core().V1().Pods()
	c := &Controller{
		cs:     cs,
		lister: inf.Lister(),
		synced: inf.Informer().HasSynced,
		queue:  workqueue.NewTypedRateLimitingQueue(workqueue.DefaultTypedControllerRateLimiter[string]()),
	}
	inf.Informer().AddEventHandler(cache.ResourceEventHandlerFuncs{
		AddFunc:    c.enqueue,
		UpdateFunc: func(_, newObj any) { c.enqueue(newObj) },
		DeleteFunc: c.enqueue,
	})
	return c
}

func (c *Controller) enqueue(obj any) {
	if key, err := cache.DeletionHandlingMetaNamespaceKeyFunc(obj); err == nil {
		c.queue.Add(key)                                 // only the KEY, never the object
	}
}

func (c *Controller) Run(ctx context.Context, workers int) error {
	defer c.queue.ShutDown()
	if !cache.WaitForCacheSync(ctx.Done(), c.synced) {   // never act on a half-filled cache
		return fmt.Errorf("cache sync failed")
	}
	for i := 0; i < workers; i++ {
		go wait.UntilWithContext(ctx, c.worker, time.Second)
	}
	<-ctx.Done()
	return nil
}

func (c *Controller) worker(ctx context.Context) {
	for c.processNext(ctx) {}
}

func (c *Controller) processNext(ctx context.Context) bool {
	key, quit := c.queue.Get()
	if quit {
		return false
	}
	defer c.queue.Done(key)
	if err := c.reconcile(ctx, key); err != nil {
		c.queue.AddRateLimited(key)                      // retry with backoff
		return true
	}
	c.queue.Forget(key)                                  // success: reset backoff
	return true
}

func (c *Controller) reconcile(ctx context.Context, key string) error {
	ns, name, _ := cache.SplitMetaNamespaceKey(key)
	pod, err := c.lister.Pods(ns).Get(name)              // from the cache
	if apierrors.IsNotFound(err) {
		return nil                                       // deleted: nothing to do (or clean up)
	}
	if err != nil {
		return err
	}
	// level-triggered: look at the CURRENT state, not at what the event said
	if restarts(pod) > 5 {
		log.Printf("restart storm: %s", key)
	}
	return nil
}
```

```go
factory := informers.NewSharedInformerFactory(cs, 10*time.Minute)   // resync every 10 min
ctrl := NewController(cs, factory)
factory.Start(ctx.Done())
_ = ctrl.Run(ctx, 2)
```

(The typed work queue API exists in recent client-go versions; older examples use `workqueue.RateLimitingInterface` with `interface{}` keys. Use whatever matches your client-go version.)

## 3. Why it's built this way

| Design choice | Reason |
| --- | --- |
| Queue keys, not objects | The object may change again before processing; always read the latest from the cache |
| Level-triggered reconcile | Missing an event is harmless; the next resync or event brings the state back |
| Dedup in the queue | 100 updates to one object → 1 reconcile |
| Rate-limited retries | A broken object doesn't spin the CPU or hammer the API |
| Shared informers | One watch per type, however many controllers |
| `WaitForCacheSync` | Acting on an empty cache would "fix" things that aren't broken |

## 4. Try it yourself

**L1.** Run the controller against your project; create, update, delete pods; log each reconcile.
**L2.** Patch a pod's label 20 times quickly; count reconciles (dedup).
**L3.** Make `reconcile` return an error for one pod; watch the backoff in the logs.
**L4.** Read 1,000 pods via the lister vs the API in a loop; time both.
**L5.** Add a namespace-filtered informer with `informers.WithNamespace("app")`.

## 5. Real production scenarios

**S1. Operator acted on startup and "fixed" healthy objects** — no `WaitForCacheSync`.

**S2. Heavy API load from a custom controller** — reading via `Get` instead of the lister.

**S3. A controller missed a change during a restart** — level-triggered reconcile + resync recovers.

## 6. Interview questions

1. **What does an informer do?** List + watch into a local cache and call handlers on changes.
2. **Why put keys on the queue, not objects?** Always reconcile against the latest state; dedup.
3. **Level- vs edge-triggered?** React to the current state vs to each event; controllers are level-triggered.
4. **What's resync?** Periodic re-delivery of cached objects to correct drift.

## Done when

- [ ] L1–L5 done; I can draw section 1 from memory and map it to CE-004
