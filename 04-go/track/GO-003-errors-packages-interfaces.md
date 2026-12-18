# GO-003 — Errors, packages and interfaces

> **In one sentence:** Go has no exceptions: functions **return an error value you must check**, packages organise code by folder, and **interfaces** describe behaviour ("anything that can `Get` a node") so you can swap the real cluster for a fake in tests.

**Level:** L1. **Builds on:** [GO-002](GO-002-types-structs-slices-maps.md). **Next:** GO-004 — testing.

---

## 1. Errors are values

```go
func readHosts(path string) ([]string, error) {
	data, err := os.ReadFile(path)
	if err != nil {
		return nil, fmt.Errorf("read hosts %s: %w", path, err)   // wrap with context
	}
	var hosts []string
	for _, l := range strings.Split(string(data), "\n") {
		l = strings.TrimSpace(l)
		if l == "" || strings.HasPrefix(l, "#") {
			continue
		}
		hosts = append(hosts, l)
	}
	return hosts, nil
}

hosts, err := readHosts("hosts.txt")
if err != nil {
	log.Fatalf("startup: %v", err)      // e.g. "startup: read hosts hosts.txt: open hosts.txt: no such file or directory"
}
```

| Rule | Why |
| --- | --- |
| Check `err` right after every call that returns one | Nothing is ignored silently |
| Wrap with `%w` and context | Error messages read like a path: what → why |
| `errors.Is(err, fs.ErrNotExist)` | Test for a specific cause through wrapping |
| `errors.As(err, &target)` | Get a specific error type out |
| `panic` only for programmer bugs | Not for "file missing" or "API returned 500" |
| `defer f.Close()` | Cleanup at function exit (like `finally` / `trap EXIT`) |

Kubernetes clients return typed errors: `apierrors.IsNotFound(err)`, `apierrors.IsConflict(err)`, `apierrors.IsAlreadyExists(err)`; operators branch on these constantly.

## 2. Packages

```text
podhealth/
├── go.mod                      module github.com/NookireddiDileep/podhealth
├── main.go                     package main
└── internal/
    ├── check/check.go          package check   (exported: func BadPods)
    └── report/report.go        package report
```

- One folder = one package. `internal/` packages can only be imported by code in this module.
- **Capitalised names are exported** (`BadPods`), lower-case are private (`countRestarts`).
- Import by module path: `import "github.com/NookireddiDileep/podhealth/internal/check"`.

## 3. Interfaces: behaviour, not type

```go
// What the check needs, nothing more
type PodLister interface {
	ListPods(ctx context.Context, namespace string) ([]Pod, error)
}

func BadPods(ctx context.Context, l PodLister, ns string, maxRestarts int) ([]string, error) {
	pods, err := l.ListPods(ctx, ns)
	if err != nil {
		return nil, fmt.Errorf("list pods in %s: %w", ns, err)
	}
	var bad []string
	for _, p := range pods {
		if p.Phase != "Running" || p.Restarts > maxRestarts {
			bad = append(bad, ns+"/"+p.Name)
		}
	}
	return bad, nil
}
```

Any type with a `ListPods` method satisfies `PodLister`, **without declaring it** (implicit implementation). The real one calls the Kubernetes API (GO-007); a fake one returns fixed data in tests (GO-004).

```mermaid
flowchart LR
    B["BadPods(l PodLister)"] --> I["interface PodLister<br/>ListPods(ctx, ns)"]
    I --> R["realLister: client-go → API server"]
    I --> F["fakeLister: fixed slice (tests)"]
```

Common standard interfaces: `io.Reader`, `io.Writer`, `error` (anything with `Error() string`), `fmt.Stringer`. Kubernetes' `client.Client` and `kubernetes.Interface` are interfaces too, with fake implementations for tests.

## 4. Try it yourself

**L1.** Write `readHosts`; call it with a missing file and print the wrapped error; check it with `errors.Is(err, fs.ErrNotExist)`.
**L2.** Split the code into `internal/check` and `main`; build.
**L3.** Define `PodLister`, a `fakeLister` with 3 pods, and call `BadPods` with it.
**L4.** Write a custom error type `UnreachableError{Host string}` and detect it with `errors.As`.
**L5.** Use `defer` to close a file and print "closed" even when the function returns an error early.

## 5. Real production scenarios

**S1. A tool printed "permission denied" with no clue which file** — wrap errors with context.

**S2. A controller treated "not found" as fatal and crashed** — use `apierrors.IsNotFound` to handle it as "create it".

**S3. Untestable code that calls the API directly everywhere** — depend on small interfaces; inject real or fake.

## 6. Interview questions

1. **How does Go handle errors?** Returned values checked by the caller; wrapped with `%w`; `errors.Is/As`.
2. **What's an interface in Go?** A set of methods; types satisfy it implicitly.
3. **How do you make a function testable without a cluster?** Accept an interface; pass a fake in tests.
4. **Exported vs unexported?** Capitalised names are visible outside the package.

## Done when

- [ ] L1–L5 done
