# 04 · Go for Kubernetes (1 Feb – 13 Mar 2027)

Planned layout:
```
04-go/
├── basics/          g1-ping-check/ · g2-cli/ · g3-concurrency/
├── oc-podhealth/    client-go CLI plugin
└── ns-operator/     Kubebuilder operator (NamespaceOnboarding CRD)
```
Plan and exit criteria: [../ROADMAP.md](../ROADMAP.md#phase-4--go-for-kubernetes-6-weeks-1-feb--13-mar-2027).

## Learning track — from layman to expert (planned)

Same format as the [Bash track](../01-bash/README.md): one article per topic, theory + labs + real scenarios, levels L0–L5.

| ID | Level | Article |
|---|---|---|
| GO-001 | L0 | Why Kubernetes is written in Go; toolchain, `go mod`, how a binary is built |
| GO-002 | L0 | Types, structs, slices and maps |
| GO-003 | L1 | Errors, packages and interfaces |
| GO-004 | L1 | Testing with `go test` and table-driven tests |
| GO-005 | L2 | CLI tools with `cobra`; building an `oc` plugin |
| GO-006 | L2 | Concurrency: goroutines, channels, `context` and timeouts |
| GO-007 | L3 | `client-go`: kubeconfig, list, get, watch |
| GO-008 | L3 | Informers, caches and work queues (the inside of every controller) |
| GO-009 | L4 | A real operator with Kubebuilder / Operator SDK: CRD, reconcile, status, RBAC |
| GO-010 | L4 | Testing operators (envtest) and shipping them (images, bundles, OLM) |
| GO-011 | L5 | Controller design at scale: leader election, rate limits, finalizers, conversion webhooks |
| GO-012 | L5 | A GPU-aware controller (node labels, device plugin resources) |

Theory behind GO-007 to GO-011: core-engineering CE-004 (controllers) and CE-008 (operators) in [openshift-lab-records](https://github.com/NookireddiDileep/openshift-lab-records/tree/main/core-engineering).
