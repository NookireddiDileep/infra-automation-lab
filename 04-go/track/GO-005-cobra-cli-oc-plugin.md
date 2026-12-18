# GO-005 — CLI tools with `cobra`; building an `oc` plugin

> **In one sentence:** `cobra` (the library behind `kubectl`, `oc`, `helm` and `gh`) gives a Go tool subcommands, flags, help and shell completion, and any executable named `oc-<name>` on your PATH becomes **`oc <name>`**, so your tool can feel like part of OpenShift's own CLI.

**Level:** L2. **Builds on:** [GO-003](GO-003-errors-packages-interfaces.md), [GO-004](GO-004-testing-table-driven.md). **Next:** GO-006 — concurrency.

---

## 1. A cobra CLI

```bash
go get github.com/spf13/cobra@latest
```

```go
// cmd/root.go
package cmd

import (
	"fmt"
	"os"

	"github.com/spf13/cobra"
)

var (
	namespace   string
	maxRestarts int
	output      string
)

var rootCmd = &cobra.Command{
	Use:          "podhealth",
	Short:        "Report unhealthy pods",
	SilenceUsage: true,                      // don't print usage on runtime errors
}

var checkCmd = &cobra.Command{
	Use:   "check",
	Short: "List pods that are not Running or restart too often",
	Args:  cobra.NoArgs,
	RunE: func(cmd *cobra.Command, args []string) error {    // return errors, don't os.Exit inside
		if maxRestarts < 0 {
			return fmt.Errorf("--max-restarts must be >= 0")
		}
		return runCheck(cmd.Context(), namespace, maxRestarts, output, cmd.OutOrStdout())
	},
}

func init() {
	checkCmd.Flags().StringVarP(&namespace, "namespace", "n", "", "namespace (default: all)")
	checkCmd.Flags().IntVar(&maxRestarts, "max-restarts", 5, "flag pods above this many restarts")
	checkCmd.Flags().StringVarP(&output, "output", "o", "table", "table|json")
	rootCmd.AddCommand(checkCmd)
}

func Execute() {
	if err := rootCmd.Execute(); err != nil {
		os.Exit(1)
	}
}
```

```go
// main.go
package main

import "github.com/NookireddiDileep/podhealth/cmd"

func main() { cmd.Execute() }
```

You get `podhealth --help`, `podhealth check -h`, flag parsing, typo suggestions and `podhealth completion bash` for free.

| Habit | Why |
| --- | --- |
| `RunE` returning `error` | One place handles exit codes; testable |
| Write to `cmd.OutOrStdout()` | Tests can capture output (`cmd.SetOut(&buf)`) |
| Validate flags before work | Same rule as BASH-006 |
| `-o json` option | Other tools can consume the output |

## 2. `oc` and `kubectl` plugins

```mermaid
flowchart LR
    U["oc podhealth check -n app"] --> O["oc looks for an executable<br/>named oc-podhealth on PATH"]
    O --> P["runs: oc-podhealth check -n app"]
    P --> K["uses the same kubeconfig<br/>(current context, token)"]
```

```bash
go build -o oc-podhealth .
sudo install -m 0755 oc-podhealth /usr/local/bin/
oc plugin list
oc podhealth check -n openshift-dns
kubectl podhealth check            # the same binary works for kubectl if named kubectl-podhealth (or symlinked)
```

To respect `--context`, `--namespace` and `--kubeconfig` like `oc` does, use `k8s.io/cli-runtime/pkg/genericclioptions` (`ConfigFlags`), which plugs those standard flags into cobra (GO-007 connects them to client-go).

**Distribution:** Krew is the plugin manager for kubectl plugins; for internal tools, an RPM or a release binary on an internal page is enough.

## 3. Try it yourself

**L1.** Build `podhealth` with `check` reading a saved `pods.json` (flag `--file`) instead of the cluster; table and JSON output.
**L2.** Add a `version` subcommand that prints a version set at build time: `go build -ldflags "-X main.version=0.1.0"`.
**L3.** Rename to `oc-podhealth`, put it on PATH, run `oc plugin list` and `oc podhealth check --file …`.
**L4.** Test the command: set args with `rootCmd.SetArgs([]string{"check","--file","testdata/pods.json","-o","json"})`, capture output into a buffer, assert.
**L5.** Generate bash completion and try it.

## 4. Real production scenarios

**S1. A team's Bash triage script (BASH-013) grew to 600 lines** — a Go plugin `oc triage` with subcommands, tests and one binary to distribute.

**S2. A plugin ignored the user's current namespace** — use `genericclioptions.ConfigFlags` so `-n` and the context behave like `oc`.

**S3. "Which version of the tool produced this report?"** — build-time version via `-ldflags`.

## 5. Interview questions

1. **How do `oc`/`kubectl` plugins work?** Any executable named `oc-<name>`/`kubectl-<name>` on PATH becomes a subcommand.
2. **Why cobra?** Subcommands, flags, help and completion; the same library as kubectl/oc.
3. **How do you inject a version into a Go binary?** `-ldflags "-X pkg.var=value"`.

## Done when

- [ ] `oc podhealth check` works from PATH with tests (first part of the Go capstone)
