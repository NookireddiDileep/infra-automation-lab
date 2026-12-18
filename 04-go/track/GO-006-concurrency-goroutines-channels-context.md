# GO-006 — Concurrency: goroutines, channels, `context` and timeouts

> **In one sentence:** a goroutine is a function running concurrently for a few KB of memory, channels pass results between them safely, and `context` carries **deadlines and cancellation** through every call, which together let one Go binary check thousands of hosts or watch thousands of objects, and stop cleanly.

**Level:** L2. **Builds on:** [GO-003](GO-003-errors-packages-interfaces.md). **Python equivalent:** [PY-009](../../03-python/track/PY-009-concurrency-for-ops.md). **Next:** GO-007 — client-go.

---

## 1. The idea in plain words

A restaurant kitchen: **cooks** (goroutines) work in parallel, finished plates go on the **pass** (a channel), the head chef collects them. When the restaurant closes (context cancelled), every cook stops what they're doing.

Unlike Python threads (GIL), goroutines run on **all CPU cores**; the Go runtime schedules many thousands of them over a few OS threads.

## 2. Worker pool with results and timeouts

```go
type result struct {
	host string
	ok   bool
	err  error
	took time.Duration
}

func checkPort(ctx context.Context, host string) result {
	start := time.Now()
	d := net.Dialer{}
	conn, err := d.DialContext(ctx, "tcp", net.JoinHostPort(host, "22"))
	if err != nil {
		return result{host, false, err, time.Since(start)}
	}
	conn.Close()
	return result{host, true, nil, time.Since(start)}
}

func checkAll(ctx context.Context, hosts []string, workers int, perHost time.Duration) []result {
	jobs := make(chan string)
	results := make(chan result)
	var wg sync.WaitGroup

	for i := 0; i < workers; i++ {                // bounded pool, like xargs -P
		wg.Add(1)
		go func() {
			defer wg.Done()
			for h := range jobs {
				hctx, cancel := context.WithTimeout(ctx, perHost)   // per-host deadline
				results <- checkPort(hctx, h)
				cancel()
			}
		}()
	}
	go func() {                                    // feed jobs, then close
		defer close(jobs)
		for _, h := range hosts {
			select {
			case jobs <- h:
			case <-ctx.Done():                     // whole run cancelled
				return
			}
		}
	}()
	go func() { wg.Wait(); close(results) }()      // close results when all workers end

	var out []result
	for r := range results {
		out = append(out, r)
	}
	return out
}
```

```go
ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)  // Ctrl+C / SIGTERM cancel ctx
defer stop()
ctx, cancel := context.WithTimeout(ctx, 2*time.Minute)                                     // overall deadline
defer cancel()
res := checkAll(ctx, hosts, 50, 3*time.Second)
```

```mermaid
flowchart LR
    F["feeder goroutine"] -- "jobs chan" --> W1["worker 1"]
    F -- "jobs chan" --> W2["worker …50"]
    W1 -- "results chan" --> C["collector (main)"]
    W2 -- "results chan" --> C
    X["ctx: timeout / SIGTERM"] -. "cancel" .-> F
    X -. "cancel" .-> W1
    X -. "cancel" .-> W2
```

## 3. Rules that prevent the classic bugs

| Bug | Rule |
| --- | --- |
| Goroutine leak (blocked forever) | Every goroutine must have a way to finish: closed channel or `ctx.Done()` |
| Data race (two goroutines write a map) | Share by communicating (channels), or protect with `sync.Mutex`; run `go test -race` |
| Deadlock: "all goroutines are asleep" | Someone must close or receive from every channel you send on |
| Unbounded concurrency | Fixed worker count or a semaphore (`chan struct{}` of size N) |
| Ignored cancellation | Pass `ctx` as the **first argument** of every function that does I/O |

`golang.org/x/sync/errgroup` simplifies "run N tasks, stop all on first error", and Kubernetes' own `k8s.io/apimachinery/pkg/util/wait` package has polling helpers with backoff.

## 4. Try it yourself

**L1.** Write `checkAll`; run on 20 hosts (some fake IPs); compare 1 worker vs 50.
**L2.** Press Ctrl+C mid-run: does it stop quickly and print partial results?
**L3.** Remove the `close(results)` goroutine; read the deadlock error.
**L4.** Write to a shared map from workers without a mutex; run with `-race`; fix with a mutex or by collecting in main.
**L5.** Rewrite with `errgroup` and `SetLimit(50)`.

## 5. Real production scenarios

**S1. A health checker never exited** — goroutines blocked on a channel nobody read: leak. Use `ctx` and close channels.

**S2. Pod termination took 30 s** — the Go program ignored SIGTERM; use `signal.NotifyContext` and pass ctx down (compare BASH-015 S1).

**S3. Random crashes under load** — concurrent map writes; `-race` finds them.

## 6. Interview questions

1. **Goroutine vs OS thread?** Goroutines are cheap, scheduled by the Go runtime over a few OS threads.
2. **What is `context.Context` for?** Deadlines, cancellation and request-scoped values across calls and goroutines.
3. **How do you bound concurrency?** A worker pool or a semaphore; `errgroup.SetLimit`.
4. **How do you find data races?** `go test -race` / `go run -race`.

## Done when

- [ ] L1–L5 done; my checker stops cleanly on Ctrl+C and timeouts
