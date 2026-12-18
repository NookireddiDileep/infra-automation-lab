# GO-001 — Why Kubernetes is written in Go; toolchain, `go mod`, how a binary is built

> **In one sentence:** Go compiles to a **single static binary** with built-in concurrency and fast start-up, which is why Kubernetes, OpenShift, etcd, Prometheus, Podman's tooling and almost every operator are written in it, and reading or writing Go is how you go from *using* the platform to *extending* it.

**Level:** L0 · Layman. **Next:** GO-002 — types, structs, slices and maps.
**Why Go for my goals:** layers 3–6 of my stack (Kubernetes, OpenShift, platform, AI infrastructure) are built in Go. Controllers (CE-004), operators (CE-008), `oc` plugins and GPU device plugins are all Go. GO-009 rebuilds the CE-008 `Website` operator the production way.

---

## 1. The idea in plain words

| | Bash | Python | Go |
| --- | --- | --- | --- |
| Runs as | Script + external commands | Script + interpreter + packages | **One compiled binary** |
| Ship to a server | Copy the script | Copy + venv + dependencies | Copy **one file**, nothing else needed |
| Types checked | Never | At run time | **At compile time** |
| Concurrency | Background jobs | Threads/async (GIL) | **Goroutines + channels**, built in, all cores |
| Start-up | Instant | ~50 ms + imports | Instant |
| Kubernetes ecosystem | Calls `oc` | Client library | **Native**: the same libraries Kubernetes uses |

A Go binary is like a **packed lunch box**: everything inside, no kitchen needed where you eat it. That's why container images for Go tools can be tiny (even `FROM scratch`).

## 2. Toolchain

```bash
sudo dnf install -y golang         # RHEL 9 (or download from go.dev for the newest version)
go version
go env GOPATH GOOS GOARCH
```

| Command | Does |
| --- | --- |
| `go mod init github.com/you/tool` | Start a module (creates `go.mod`) |
| `go run .` | Compile to a temp file and run |
| `go build -o bin/tool .` | Build a binary |
| `go test ./...` | Run all tests |
| `go vet ./...` | Find suspicious code |
| `gofmt -w .` / `go fmt ./...` | Format (one style for everyone) |
| `go get pkg@v1.2.3` | Add/upgrade a dependency |
| `go mod tidy` | Clean up `go.mod` / `go.sum` |
| `go doc fmt.Println` | Offline docs |

## 3. Hello, cluster tool

```text
hello/
├── go.mod
└── main.go
```

```go
// main.go
package main

import (
	"fmt"
	"os"
	"runtime"
)

func main() {
	host, err := os.Hostname()
	if err != nil {
		fmt.Fprintln(os.Stderr, "error:", err)
		os.Exit(1)
	}
	fmt.Printf("hello from %s (%s/%s, %s)\n", host, runtime.GOOS, runtime.GOARCH, runtime.Version())
}
```

```bash
go mod init github.com/NookireddiDileep/hello
go run .
go build -o hello . && ls -lh hello && file hello
CGO_ENABLED=0 GOOS=linux GOARCH=arm64 go build -o hello-arm64 .   # cross-compile for ARM in one line
```

## 4. How a build works

```mermaid
flowchart LR
    S["*.go files<br/>(package main + imports)"] --> M["go.mod / go.sum<br/>(exact dependency versions + checksums)"]
    M --> C["compiler: type-check,<br/>compile each package"]
    C --> L["linker: your code + deps + Go runtime<br/>(scheduler, garbage collector)"]
    L --> B["one binary"]
```

- `go.mod` lists your module path, Go version and dependencies; `go.sum` holds checksums so builds are reproducible.
- The **runtime** inside every binary includes the goroutine scheduler and the garbage collector.
- With `CGO_ENABLED=0` the binary is fully static: no libc needed.

## 5. Try it yourself

**L1.** Install Go; build and run `hello`; check the binary size and `ldd hello` (static or not?).
**L2.** Cross-compile for `linux/arm64` and `darwin/amd64`; `file` each.
**L3.** Build a 2-line Containerfile `FROM scratch` + `COPY hello /` + `ENTRYPOINT ["/hello"]`; run with podman; compare image size with a UBI Python image.
**L4.** Break the code (unused import, wrong type) and read the compiler errors.
**L5.** `go doc os.Hostname`, `go vet`, `gofmt -d .`.

## 6. Real production scenarios

**S1. A Python tool needs a venv on 200 bastions** — a Go binary is one file to copy (or one RPM/image).

**S2. You need to read why the kubelet or an operator behaves a certain way** — the answer is in Go source; reading Go is a troubleshooting skill.

**S3. A tool must run on x86 and ARM nodes** — cross-compile both from one machine.

## 7. Interview questions

1. **Why is Kubernetes written in Go?** Static binaries, fast, built-in concurrency, strong standard library for networking, compile-time types.
2. **What's in `go.mod` and `go.sum`?** Module path, Go version, dependency versions; checksums for reproducibility.
3. **How do you cross-compile?** Set `GOOS`/`GOARCH` (and `CGO_ENABLED=0` for static).

## Done when

- [ ] L1–L5 done
