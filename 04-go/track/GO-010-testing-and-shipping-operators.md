# GO-010 — Testing operators (envtest) and shipping them (images, bundles, OLM)

> **In one sentence:** **envtest** runs a real API server and etcd (no kubelet, no nodes) inside your test so you can prove the reconcile loop creates the right objects, and an operator is shipped as an **image** plus an OLM **bundle** (CSV + CRDs) inside a **catalog**, which is exactly what OpenShift's OperatorHub installs (CE-008 section 5).

**Level:** L4. **Builds on:** [GO-004](GO-004-testing-table-driven.md), [GO-009](GO-009-operator-with-kubebuilder.md). **Next:** GO-011 — controller design at scale.

---

## 1. Three levels of tests

| Level | Tool | Proves | Speed |
| --- | --- | --- | --- |
| Unit | `go test` + fake client (`fake.NewClientBuilder()`) | Pure logic: what objects Reconcile *wants* | ms |
| Integration | **envtest** (real kube-apiserver + etcd binaries) | CRD validation, defaulting, ownership, status updates | seconds |
| End-to-end | A real cluster (kind, CRC, lab OpenShift) | Pods actually run, RBAC, upgrades | minutes |

Kubebuilder scaffolds envtest with Ginkgo/Gomega; plain `go test` works too.

## 2. An envtest integration test

```go
// internal/controller/website_controller_test.go (Ginkgo style, as scaffolded)
var _ = Describe("Website controller", func() {
	It("creates a ConfigMap and a Deployment owned by the Website", func() {
		ctx := context.Background()
		site := &labv1.Website{
			ObjectMeta: metav1.ObjectMeta{Name: "shop", Namespace: "default"},
			Spec:       labv1.WebsiteSpec{Message: "hello", Replicas: 2},
		}
		Expect(k8sClient.Create(ctx, site)).To(Succeed())

		dep := &appsv1.Deployment{}
		Eventually(func() error {                      // reconcile runs asynchronously
			return k8sClient.Get(ctx, types.NamespacedName{Name: "shop", Namespace: "default"}, dep)
		}, "10s", "250ms").Should(Succeed())
		Expect(*dep.Spec.Replicas).To(Equal(int32(2)))
		Expect(dep.OwnerReferences).To(HaveLen(1))
		Expect(dep.OwnerReferences[0].Name).To(Equal("shop"))
	})

	It("rejects replicas above 5 (CRD validation)", func() {
		bad := &labv1.Website{ObjectMeta: metav1.ObjectMeta{Name: "big", Namespace: "default"},
			Spec: labv1.WebsiteSpec{Message: "x", Replicas: 9}}
		Expect(k8sClient.Create(context.Background(), bad)).NotTo(Succeed())
	})
})
```

```bash
make test        # downloads the envtest binaries (setup-envtest) and runs the suite
```

envtest has **no controllers for built-in types** (no Deployment → ReplicaSet → Pod chain, no garbage collector): test what *your* operator does, not what Kubernetes does after.

## 3. Shipping

```mermaid
flowchart LR
    C["code"] --> I["operator image<br/>quay.io/you/website-operator:0.2.0"]
    C --> B["bundle: CSV + CRDs + metadata<br/>(make bundle)"]
    B --> BI["bundle image"]
    BI --> CAT["catalog (file-based catalog)<br/>channels: stable → 0.1.0, 0.2.0 (replaces 0.1.0)"]
    CAT --> CS["CatalogSource on the cluster"]
    CS --> OLM["OLM: Subscription → InstallPlan → CSV (CE-008)"]
```

```bash
# Operator SDK (Kubebuilder projects can add the same with the operator-sdk tooling)
make bundle IMG=quay.io/<you>/website-operator:0.2.0 VERSION=0.2.0
make bundle-build bundle-push BUNDLE_IMG=quay.io/<you>/website-operator-bundle:v0.2.0
operator-sdk run bundle quay.io/<you>/website-operator-bundle:v0.2.0 -n ce008-op   # quick install for testing
operator-sdk scorecard ./bundle                                                   # basic bundle checks
```

| Bundle piece | Holds |
| --- | --- |
| **CSV** | Deployment spec, permissions/clusterPermissions (from RBAC markers), owned CRDs, install modes, `replaces` (upgrade graph) |
| **CRDs** | The API |
| **metadata/annotations.yaml** | Package name, channels, default channel |

`replaces: website-operator.v0.1.0` in the 0.2.0 CSV is the upgrade edge OLM follows (CE-008 section 6).

## 4. Try it yourself

**L1.** Add a unit test with `fake.NewClientBuilder().WithObjects(site).Build()` calling `Reconcile` once; assert the Deployment.
**L2.** Run the envtest suite; add the validation test.
**L3.** Break `SetControllerReference` and watch the owner test fail.
**L4.** Generate a bundle; read the CSV's permissions and install modes.
**L5.** On a cluster where you may install operators: `operator-sdk run bundle`, create a Website, then `operator-sdk cleanup`.

## 5. Real production scenarios

**S1. CRD schema change broke existing objects** — no test with old-format objects; envtest suite with fixtures of every released version.

**S2. Upgrade path missing: OLM couldn't upgrade from 0.1.0** — `replaces`/`skipRange` wrong in the CSV; test upgrades with `operator-sdk run bundle-upgrade`.

**S3. Operator needed cluster-admin "to be safe"** — generated RBAC from markers documents exactly what's needed; review `clusterPermissions` like sudo rules.

## 6. Interview questions

1. **How do you test an operator?** Unit with the fake client, integration with envtest, e2e on a cluster.
2. **What's missing in envtest?** Kubelet, nodes and built-in controllers (no pods actually run, no GC).
3. **What's in an OLM bundle?** CSV, CRDs and metadata with channels.
4. **How does OLM know how to upgrade?** `replaces`, `skips`, `olm.skipRange` in CSVs within a channel.

## Done when

- [ ] Unit + envtest tests pass in CI; a bundle generated and inspected
