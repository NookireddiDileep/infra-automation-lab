# PY-009 — Concurrency for ops: threads, processes and `asyncio`

> **In one sentence:** ops tools mostly **wait** (for SSH, APIs, DNS), so running many waits at once with a **thread pool** (or `asyncio`) turns a 20-minute 400-host check into 30 seconds, while CPU-heavy work (parsing huge logs) needs **processes** instead.

**Level:** L3. **Builds on:** [PY-005](PY-005-subprocess-argparse-logging.md), [PY-006](PY-006-rest-apis-requests.md). **Bash equivalent:** `xargs -P` in [BASH-014](../../01-bash/track/BASH-014-fleet-operations.md). **Next:** PY-010 — the Kubernetes Python client.

---

## 1. Which tool for which job

| Work is mostly… | Use | Why |
| --- | --- | --- |
| Waiting on network/disk (I/O-bound): SSH, HTTP, DNS, `oc` calls | `concurrent.futures.ThreadPoolExecutor` | Threads release the GIL while waiting |
| Many thousands of network calls, one event loop | `asyncio` (+ `httpx`/`aiohttp`, `asyncssh`) | Very low overhead per task |
| CPU (parsing, compressing, hashing big data) | `ProcessPoolExecutor` / `multiprocessing` | Separate processes use several cores |

The **GIL** (Global Interpreter Lock) lets only one thread run Python bytecode at a time in CPython; waiting on I/O releases it, so threads are fine for I/O, not for CPU.

## 2. Thread pool: the workhorse

```python
from concurrent.futures import ThreadPoolExecutor, as_completed
import socket, time

def check_port(host: str, port: int = 22, timeout: float = 3) -> tuple[str, bool, float]:
    start = time.monotonic()
    try:
        with socket.create_connection((host, port), timeout=timeout):
            return host, True, time.monotonic() - start
    except OSError:
        return host, False, time.monotonic() - start

hosts = [l.strip() for l in open("hosts.txt") if l.strip() and not l.startswith("#")]
results = {}
with ThreadPoolExecutor(max_workers=50) as pool:               # like xargs -P 50
    futures = {pool.submit(check_port, h): h for h in hosts}
    for fut in as_completed(futures):                          # handle each as it finishes
        host, ok, secs = fut.result()
        results[host] = ok
down = sorted(h for h, ok in results.items() if not ok)
print(f"UP {len(hosts) - len(down)}/{len(hosts)}; DOWN: {', '.join(down) or 'none'}")
```

| Rule | Why |
| --- | --- |
| Bound `max_workers` | Don't open 2,000 SSH sessions or hit API rate limits |
| Timeout inside each task | One hung host must not block the pool |
| Catch exceptions per task (`fut.result()` re-raises) | One failure doesn't kill the run |
| Don't share mutable state across threads without a `Lock` | Collect results in the main thread, as above |

## 3. asyncio in brief

```python
import asyncio

async def check_port(host, port=22, timeout=3):
    try:
        _, w = await asyncio.wait_for(asyncio.open_connection(host, port), timeout)
        w.close(); await w.wait_closed(); return host, True
    except (OSError, asyncio.TimeoutError):
        return host, False

async def main(hosts):
    sem = asyncio.Semaphore(200)                       # bound concurrency
    async def guarded(h):
        async with sem: return await check_port(h)
    return await asyncio.gather(*(guarded(h) for h in hosts))

results = asyncio.run(main(hosts))
```

Use `asyncio` when you have thousands of concurrent waits and async libraries for everything you call; otherwise threads are simpler.

## 4. Processes for CPU work

```python
from concurrent.futures import ProcessPoolExecutor
def count_errors(path): return path, sum(1 for l in open(path, errors="replace") if "ERROR" in l)
with ProcessPoolExecutor() as pool:                    # one worker per CPU core by default
    for path, n in pool.map(count_errors, log_files): print(path, n)
```

## 5. Try it yourself

**L1.** Check port 22 on 20 hosts (mix of real, localhost and fake IPs) sequentially, then with 20 threads; compare times.
**L2.** Add per-host timeouts and exception handling; make one host raise and prove the rest finish.
**L3.** Rewrite with `asyncio` and a semaphore; compare.
**L4.** Count `ERROR` lines across 8 large generated log files with threads vs processes; compare times and CPU use (`top`).
**L5.** Call the OpenShift API for pods in 20 namespaces concurrently with a shared `requests.Session` and `max_workers=5` (be gentle with the API server).

## 6. Real production scenarios

**S1. A nightly reachability check took 40 minutes for 800 hosts** — sequential with 3-second timeouts. Thread pool of 50: under a minute.

**S2. A concurrent tool hammered the API server and got 429s** — unbounded concurrency. Bound workers; honour `Retry-After`.

**S3. "Threads made it slower"** — the work was CPU-bound parsing. Use processes.

## 7. Interview questions

1. **Threads vs processes in Python?** Threads for I/O-bound (GIL released while waiting); processes for CPU-bound.
2. **What's the GIL?** A lock letting one thread execute Python bytecode at a time in CPython.
3. **How do you avoid one slow host blocking a concurrent run?** Per-task timeouts, bounded pool, handle each result as it completes.

## Done when

- [ ] L1–L5 done; I can choose threads/async/processes and explain why
