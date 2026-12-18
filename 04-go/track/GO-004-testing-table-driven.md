# GO-004 — Testing with `go test` and table-driven tests

> **In one sentence:** Go's testing is built in: files ending `_test.go`, functions starting `Test`, and the **table-driven** pattern (a slice of cases looped through one test) that the whole Kubernetes code base uses, so adding a new edge case is one line.

**Level:** L1. **Builds on:** [GO-003](GO-003-errors-packages-interfaces.md). **Python equivalent:** [PY-007](../../03-python/track/PY-007-pytest-and-mocking.md). **Next:** GO-005 — CLI tools with cobra.

---

## 1. A first test

```go
// internal/check/check_test.go
package check

import (
	"context"
	"slices"
	"testing"
)

type fakeLister struct{ pods []Pod }

func (f fakeLister) ListPods(_ context.Context, _ string) ([]Pod, error) { return f.pods, nil }

func TestBadPods(t *testing.T) {
	tests := []struct {
		name        string
		pods        []Pod
		maxRestarts int
		want        []string
	}{
		{"all healthy", []Pod{{Name: "web-1", Phase: "Running"}}, 5, nil},
		{"pending is bad", []Pod{{Name: "pg-0", Phase: "Pending"}}, 5, []string{"app/pg-0"}},
		{"restart storm", []Pod{{Name: "web-2", Phase: "Running", Restarts: 7}}, 5, []string{"app/web-2"}},
		{"restarts at limit ok", []Pod{{Name: "web-3", Phase: "Running", Restarts: 5}}, 5, nil},
		{"empty namespace", nil, 5, nil},
	}
	for _, tc := range tests {
		t.Run(tc.name, func(t *testing.T) {
			got, err := BadPods(context.Background(), fakeLister{tc.pods}, "app", tc.maxRestarts)
			if err != nil {
				t.Fatalf("unexpected error: %v", err)
			}
			if !slices.Equal(got, tc.want) {
				t.Errorf("got %v, want %v", got, tc.want)
			}
		})
	}
}
```

(`slices` is in the standard library from Go 1.21; on older Go use `reflect.DeepEqual`.)

```bash
go test ./...                     # all packages
go test ./internal/check -run 'TestBadPods/restart' -v
go test -cover ./...              # coverage %
go test -race ./...               # find data races in concurrent code (GO-006)
```

## 2. Patterns

| Pattern | Use |
| --- | --- |
| **Table-driven** + `t.Run` | Many cases, one test body; each case named in output |
| `t.Fatalf` vs `t.Errorf` | Stop this test vs record and continue |
| `t.Helper()` | In helper functions: errors point at the caller's line |
| `t.TempDir()` | Fresh folder, removed after the test |
| `testdata/` folder | Fixture files (saved `oc get -o json`); ignored by the build |
| Golden files | Compare output with `testdata/*.golden`; `-update` flag to regenerate |
| Fakes via interfaces | GO-003; for Kubernetes: `fake.NewSimpleClientset()` (GO-007), envtest (GO-010) |

## 3. Fixtures from real clusters

```go
func loadPods(t *testing.T, name string) []Pod {
	t.Helper()
	data, err := os.ReadFile(filepath.Join("testdata", name))
	if err != nil {
		t.Fatal(err)
	}
	pods, err := ParsePodList(data)     // your function under test
	if err != nil {
		t.Fatal(err)
	}
	return pods
}
```

The daily labs in this repo use the same idea: `samples/*.json` + `expected/*.report`, checked in all four languages.

## 4. Try it yourself

**L1.** Write `BadPods` (GO-003) and the table test above; `go test -v`.
**L2.** Add a case for a pod with no phase (`""`); decide what the right answer is, then make it pass.
**L3.** Add `ParsePodList` and test it with `testdata/pods.json` (from BASH-008).
**L4.** Add a golden-file test for a Markdown report function, with an `-update` flag.
**L5.** Add `go test ./...` and `go vet ./...` to CI.

```yaml
  go:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-go@v5
        with: {go-version: stable}
      - run: cd 04-go && go vet ./... && go test -race ./...
```

## 5. Real production scenarios

**S1. A refactor changed which pods were flagged** — the table test caught it before merge.

**S2. A bug report "fails when the namespace is empty"** — add one line to the table, reproduce, fix.

**S3. Flaky tests in concurrent code** — `go test -race` finds the data race.

## 6. Interview questions

1. **What's a table-driven test?** A slice of input/expected cases looped through `t.Run`.
2. **How do you test Kubernetes client code without a cluster?** Fakes behind interfaces, the fake clientset, or envtest.
3. **What does `-race` do?** Detects concurrent unsynchronised memory access.

## Done when

- [ ] L1–L5 done; tests in CI
