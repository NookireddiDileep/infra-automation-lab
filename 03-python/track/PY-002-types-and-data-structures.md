# PY-002 — Types and data structures: strings, lists, dicts, sets

> **In one sentence:** almost every ops problem is "group these things by that key and count or compare", and Python's **dict, list and set** do that in a few readable lines, with no `sort | uniq -c` pipeline.

**Level:** L0. **Builds on:** [PY-001](PY-001-what-python-is-venv-pip.md). **Next:** PY-003 — functions, modules, exceptions.

---

## 1. The four you'll use daily

| Type | Example | Think of it as | Ops use |
| --- | --- | --- | --- |
| `str` | `"node-01"` | Text | Names, log lines |
| `list` | `["node-01", "node-02"]` | Ordered row of items | Hosts to process, in order |
| `dict` | `{"node-01": "Ready"}` | Labelled boxes (key → value) | Status per host, JSON objects |
| `set` | `{"node-01", "node-02"}` | Bag of unique items | "Which hosts are in A but not B?" |

Plus `int`, `float`, `bool` (`True`/`False`) and `None` (no value). **JSON maps directly:** object → `dict`, array → `list`, string → `str`, number → `int`/`float`, `true` → `True`, `null` → `None`.

## 2. Strings

```python
line = "2026-12-18 02:01:02 ERROR node-02 disk full /var"
parts = line.split()                 # ['2026-12-18', '02:01:02', 'ERROR', 'node-02', 'disk', 'full', '/var']
date, time, level, node, *msg = parts
print(f"{node} at {time}: {' '.join(msg)}")       # f-strings for formatting
line.startswith("2026"), "ERROR" in line, line.lower()
"node-02".removeprefix("node-")                    # '02' (Python 3.9+)
f"{85.4567:.1f}%", f"{1234567:,}", f"{'web':<10}|"  # '85.5%', '1,234,567', 'web       |'
```

## 3. Lists

```python
nodes = ["node-03", "node-01", "node-02"]
nodes.append("node-04"); nodes.sort(); nodes[0]; nodes[-1]; nodes[1:3]; len(nodes)
ready = [n for n in nodes if n != "node-02"]        # list comprehension: filter
sizes = [len(n) for n in nodes]                     # transform
for i, n in enumerate(nodes, start=1): print(i, n)
for node, ip in zip(nodes, ["10.0.0.1", "10.0.0.2"]): print(node, ip)
```

## 4. Dicts

```python
status = {"node-01": "Ready", "node-02": "NotReady"}
status["node-03"] = "Ready"
status.get("node-09", "unknown")                    # no KeyError
for node, st in status.items(): print(node, st)
not_ready = {n: s for n, s in status.items() if s != "Ready"}

from collections import Counter, defaultdict
levels = Counter(l.split()[2] for l in open("/tmp/app.log"))   # {'ERROR': 3, 'INFO': 2, 'WARN': 1}
levels.most_common(2)
by_node = defaultdict(list)
for l in open("/tmp/app.log"):
    p = l.split(); by_node[p[3]].append(p[2])
```

`Counter` replaces `sort | uniq -c | sort -rn`; `defaultdict` replaces awk arrays (BASH-007).

## 5. Sets

```python
inventory = {"node-01", "node-02", "node-03", "node-04"}
patched   = {"node-01", "node-03"}
inventory - patched        # still to patch: {'node-02', 'node-04'}
patched - inventory        # patched but not in inventory (decommissioned?)
inventory & patched        # both
```

## 6. Mutable vs immutable (a classic bug)

```python
def add_host(host, hosts=[]):     # BUG: the default list is created once and shared
    hosts.append(host); return hosts
add_host("a"); add_host("b")       # ['a', 'b'] !
def add_host(host, hosts=None):    # fix
    hosts = [] if hosts is None else hosts
    hosts.append(host); return hosts
```

Lists and dicts can change in place; strings, numbers and tuples can't.

## 7. Try it yourself

Use the `/tmp/app.log` sample from BASH-007.

**L1.** Count log levels with `Counter`; print the two most common.
**L2.** Errors per node and per hour with `defaultdict(int)`; compare with your awk one-liners.
**L3.** Given two host lists (CMDB vs monitoring), print hosts missing from each with sets.
**L4.** Load `/tmp/pods.json` (BASH-008) with `json.load`, and build `{namespace: [pod names]}`.
**L5.** Reproduce the mutable default bug and fix it.

## 8. Real production scenarios

**S1. "Which servers are in the CMDB but not in monitoring?"** — two sets and a difference, instead of two sorted files and `comm`.

**S2. A report crashed on one pod with no restartCount** — `KeyError`; use `.get("restartCount", 0)`.

**S3. A function kept "remembering" hosts between calls** — the mutable default argument bug.

## 9. Interview questions

1. **list vs tuple vs set vs dict?** Ordered mutable / ordered immutable / unique unordered / key-value.
2. **Count occurrences of items?** `collections.Counter`.
3. **Safely read a key that may be missing?** `d.get(key, default)`.
4. **What's wrong with `def f(x=[])`?** The default is shared between calls.

## Done when

- [ ] L1–L5 done, and I reach for `Counter`/sets before writing loops
