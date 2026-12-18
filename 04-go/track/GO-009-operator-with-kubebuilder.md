# GO-009 — A real operator with Kubebuilder / Operator SDK: CRD, reconcile, status, RBAC

> **In one sentence:** Kubebuilder (and Operator SDK, which builds on it) generates the CRD, the informer/queue plumbing from GO-008 and the RBAC for you, so an operator is mostly **one `Reconcile` function**; here it rebuilds CE-008's `Website` operator (the Bash loop and the kopf version) the way production operators are written.

**Level:** L4 · Platform. **Builds on:** [GO-007](GO-007-client-go-basics.md), [GO-008](GO-008-informers-caches-workqueues.md). **Theory:** core-engineering CE-004 and CE-008. **Python version:** [PY-012](../../03-python/track/PY-012-operator-in-python-kopf.md).

---

## 1. What the tools generate

```bash
# install kubebuilder (see book.kubebuilder.io for the current release) — or operator-sdk, same layout
mkdir website-operator && cd website-operator
kubebuilder init --domain example.com --repo github.com/NookireddiDileep/website-operator
kubebuilder create api --group lab --version v1 --kind Website --resource --controller
```

```text
api/v1/website_types.go          ← YOU write: Spec and Status structs (the CRD schema)
internal/controller/website_controller.go   ← YOU write: Reconcile()
config/crd/                      ← generated CRD YAML (make manifests)
config/rbac/                     ← generated RBAC from // +kubebuilder:rbac markers
config/manager/                  ← the operator Deployment
cmd/main.go                      ← manager: caches, leader election, health probes, metrics
Makefile                         ← make generate manifests test run docker-build deploy
```

**controller-runtime** (the library underneath) wraps GO-008: one shared cache, informers, work queues, and a `client.Client` that **reads from the cache and writes to the API**.

## 2. The API (types)

```go
// api/v1/website_types.go
type WebsiteSpec struct {
	// +kubebuilder:validation:MinLength=1
	Message string `json:"message"`
	// +kubebuilder:validation:Minimum=1
	// +kubebuilder:validation:Maximum=5
	// +kubebuilder:default=1
	Replicas int32 `json:"replicas,omitempty"`
}

type WebsiteStatus struct {
	ReadyReplicas      int32              `json:"readyReplicas,omitempty"`
	ObservedGeneration int64              `json:"observedGeneration,omitempty"`
	Conditions         []metav1.Condition `json:"conditions,omitempty"`
}

// +kubebuilder:object:root=true
// +kubebuilder:subresource:status
// +kubebuilder:printcolumn:name="Replicas",type=integer,JSONPath=`.spec.replicas`
// +kubebuilder:printcolumn:name="Ready",type=integer,JSONPath=`.status.readyReplicas`
type Website struct {
	metav1.TypeMeta   `json:",inline"`
	metav1.ObjectMeta `json:"metadata,omitempty"`
	Spec   WebsiteSpec   `json:"spec,omitempty"`
	Status WebsiteStatus `json:"status,omitempty"`
}
```

`make manifests` turns the markers into the same CRD validation you wrote by hand in CE-008 lab O1.

## 3. Reconcile

```go
// +kubebuilder:rbac:groups=lab.example.com,resources=websites,verbs=get;list;watch;update;patch
// +kubebuilder:rbac:groups=lab.example.com,resources=websites/status,verbs=get;update;patch
// +kubebuilder:rbac:groups=apps,resources=deployments,verbs=get;list;watch;create;update;patch;delete
// +kubebuilder:rbac:groups="",resources=configmaps,verbs=get;list;watch;create;update;patch;delete

func (r *WebsiteReconciler) Reconcile(ctx context.Context, req ctrl.Request) (ctrl.Result, error) {
	log := logf.FromContext(ctx)

	var site labv1.Website
	if err := r.Get(ctx, req.NamespacedName, &site); err != nil {
		return ctrl.Result{}, client.IgnoreNotFound(err)        // deleted: owned children are GC'd
	}

	// 1. ConfigMap: desired state, created or updated
	cm := &corev1.ConfigMap{ObjectMeta: metav1.ObjectMeta{Name: site.Name + "-page", Namespace: site.Namespace}}
	if _, err := controllerutil.CreateOrUpdate(ctx, r.Client, cm, func() error {
		cm.Data = map[string]string{"index.html": "<h1>" + site.Spec.Message + "</h1>\n"}
		return controllerutil.SetControllerReference(&site, cm, r.Scheme)   // ownerReference
	}); err != nil {
		return ctrl.Result{}, err
	}

	// 2. Deployment
	dep := &appsv1.Deployment{ObjectMeta: metav1.ObjectMeta{Name: site.Name, Namespace: site.Namespace}}
	if _, err := controllerutil.CreateOrUpdate(ctx, r.Client, dep, func() error {
		replicas := site.Spec.Replicas
		labels := map[string]string{"app": site.Name}
		dep.Spec.Replicas = &replicas
		dep.Spec.Selector = &metav1.LabelSelector{MatchLabels: labels}
		dep.Spec.Template.Labels = labels
		dep.Spec.Template.Spec.Containers = []corev1.Container{{
			Name: "web", Image: "registry.access.redhat.com/ubi9/httpd-24",
			Ports:        []corev1.ContainerPort{{ContainerPort: 8080}},
			VolumeMounts: []corev1.VolumeMount{{Name: "page", MountPath: "/var/www/html"}},
		}}
		dep.Spec.Template.Spec.Volumes = []corev1.Volume{{Name: "page", VolumeSource: corev1.VolumeSource{
			ConfigMap: &corev1.ConfigMapVolumeSource{LocalObjectReference: corev1.LocalObjectReference{Name: cm.Name}}}}}
		return controllerutil.SetControllerReference(&site, dep, r.Scheme)
	}); err != nil {
		return ctrl.Result{}, err
	}

	// 3. Status
	site.Status.ReadyReplicas = dep.Status.ReadyReplicas
	site.Status.ObservedGeneration = site.Generation
	meta.SetStatusCondition(&site.Status.Conditions, metav1.Condition{
		Type: "Ready", Status: conditionStatus(dep.Status.ReadyReplicas == site.Spec.Replicas),
		Reason: "Reconciled", ObservedGeneration: site.Generation,
	})
	if err := r.Status().Update(ctx, &site); err != nil {
		return ctrl.Result{}, err                                 // conflict → requeued automatically
	}
	log.Info("reconciled", "ready", dep.Status.ReadyReplicas)
	return ctrl.Result{}, nil
}

func conditionStatus(ok bool) metav1.ConditionStatus {
	if ok { return metav1.ConditionTrue }
	return metav1.ConditionFalse
}

func (r *WebsiteReconciler) SetupWithManager(mgr ctrl.Manager) error {
	return ctrl.NewControllerManagedBy(mgr).
		For(&labv1.Website{}).
		Owns(&appsv1.Deployment{}).          // a change to an owned Deployment re-queues its Website
		Owns(&corev1.ConfigMap{}).
		Complete(r)
}
```

`Owns()` is what makes **drift correction** work: scale the Deployment by hand and the owning Website is reconciled straight away (the gap PY-012 L2 showed).

## 4. Run and deploy

```bash
make generate manifests          # deepcopy code, CRD + RBAC YAML
make install                     # CRD into the cluster
make run                         # operator runs locally with your kubeconfig
oc apply -f config/samples/lab_v1_website.yaml && oc get website -w
make docker-build docker-push IMG=quay.io/<you>/website-operator:0.1.0
make deploy IMG=quay.io/<you>/website-operator:0.1.0
```

With Operator SDK you can also generate an **OLM bundle** (`make bundle`) so the operator installs through OperatorHub the way CE-008 section 5 describes (GO-010).

## 5. Try it yourself

**L1.** Scaffold the project; write the types; `make manifests`; compare the CRD with CE-008's hand-written one.
**L2.** Write `Reconcile`; `make run`; create, change and delete a Website.
**L3.** Scale the Deployment by hand and delete the ConfigMap: how fast does the operator fix each?
**L4.** Add a validation webhook or a CEL rule (`+kubebuilder:validation:XValidation`) that rejects messages longer than 200 characters.
**L5.** Build the image, deploy to your project's namespace (namespace-scoped manager: `cache.Options{DefaultNamespaces: …}`), check its RBAC with `oc auth can-i --as=system:serviceaccount:…`.

## 6. Real production scenarios

**S1. Operator kept "fixing" a field another controller (HPA) also set** — decide ownership: don't set `replicas` if an HPA manages it.

**S2. Status updates failing with conflicts** — read-modify-write on a stale object; return the error and let the queue retry, or use `Patch` for status.

**S3. RBAC errors in the operator logs after adding a feature** — forgot the `+kubebuilder:rbac` marker; `make manifests` and redeploy.

## 7. Interview questions

1. **What does controller-runtime give you over raw client-go?** Manager, shared cache, client that reads from cache, work queues, `Owns`/`Watches`, leader election, metrics and health endpoints.
2. **Why `SetControllerReference`?** Owner reference: garbage collection and re-queue of the owner on child changes.
3. **Why `ObservedGeneration` and conditions in status?** Show which spec version was processed and the result in a standard way.
4. **CreateOrUpdate vs Server-Side Apply?** Read-mutate-write helper vs declaring the fields you own and letting the API server merge.

## Done when

- [ ] The Go `Website` operator works end to end; it's the Go capstone (with GO-005's plugin)
