# PY-004 — Files, JSON, YAML and CSV with `pathlib`

> **In one sentence:** ops tools read configs (YAML/JSON), parse logs (text) and write reports (CSV/Markdown/JSON), and `pathlib` plus the `json`, `csv` and `yaml` libraries do all of it safely, including **atomic writes** so a crash never leaves half a file.

**Level:** L1. **Builds on:** [PY-003](PY-003-functions-modules-exceptions.md). **Next:** PY-005 — subprocess, argparse, logging.

---

## 1. pathlib

```python
from pathlib import Path

log_dir = Path("/var/log")
for p in sorted(log_dir.glob("*.log")):                   # like: for f in /var/log/*.log
    print(p.name, p.stat().st_size)
big = [p for p in log_dir.rglob("*") if p.is_file() and p.stat().st_size > 100 * 2**20]
cfg = Path.home() / ".config" / "ocp-audit" / "config.yaml"  # join paths with /
cfg.parent.mkdir(parents=True, exist_ok=True)               # mkdir -p
text = Path("/etc/os-release").read_text()
p = Path("/var/log/app.log.1"); p.name, p.stem, p.suffix, p.parent   # BASH-003 ${f##*/} etc.
```

## 2. Reading big files line by line

```python
errors = 0
with open("/var/log/messages", encoding="utf-8", errors="replace") as f:
    for line in f:                       # streams: doesn't load the whole file
        if "Out of memory" in line:
            errors += 1
```

`errors="replace"` stops one bad byte from crashing the parser. For gzip'd logs: `import gzip; gzip.open(p, "rt")`.

## 3. JSON

```python
import json
data = json.loads(Path("/tmp/pods.json").read_text())         # str → dict
for item in data["items"]:
    restarts = sum(c.get("restartCount", 0) for c in item["status"].get("containerStatuses", []))
print(json.dumps({"total": len(data["items"])}, indent=2))   # dict → str
```

## 4. YAML

```bash
python -m pip install pyyaml
```

```python
import yaml
cfg = yaml.safe_load(Path("config.yaml").read_text())   # ALWAYS safe_load (plain load can build arbitrary objects)
docs = list(yaml.safe_load_all(Path("multi.yaml").read_text()))   # several documents (---)
Path("out.yaml").write_text(yaml.safe_dump(cfg, sort_keys=False))
```

YAML gotchas carry over from Ansible (ANS-004): `no` → `False`, `4.10` → `4.1`, `08` may be read oddly. Quote strings in configs.

## 5. CSV

```python
import csv
rows = [{"node": "node-01", "cpu_pct": 41}, {"node": "node-02", "cpu_pct": 88}]
with open("report.csv", "w", newline="") as f:
    w = csv.DictWriter(f, fieldnames=["node", "cpu_pct"])
    w.writeheader(); w.writerows(rows)

with open("report.csv", newline="") as f:
    for r in csv.DictReader(f):
        print(r["node"], int(r["cpu_pct"]))           # values come back as strings
```

## 6. Atomic writes

A report or config written directly can be left half-written if the script dies. Write to a temp file **in the same folder**, then rename (rename is atomic on one file system):

```python
import os, tempfile
def write_atomic(path: Path, content: str) -> None:
    fd, tmp = tempfile.mkstemp(dir=path.parent, prefix=f".{path.name}.")
    try:
        with os.fdopen(fd, "w") as f:
            f.write(content); f.flush(); os.fsync(f.fileno())
        os.replace(tmp, path)
    except BaseException:
        os.unlink(tmp); raise
```

## 7. Try it yourself

**L1.** List the 5 largest files under `/var/log` with `pathlib` (compare BASH-008 L1).
**L2.** Parse `/tmp/pods.json`: write `pods.csv` with namespace, name, phase, restarts.
**L3.** Read a YAML config with thresholds and defaults; merge defaults with the file's values (`{**defaults, **cfg}`).
**L4.** Errors per hour from `/tmp/app.log` into a Markdown table.
**L5.** Use `write_atomic`; kill the script with `kill -9` in the middle of a slow write loop and check the target file is either old or new, never half.

## 8. Real production scenarios

**S1. A monitoring check read a half-written status file and alerted** — atomic writes.

**S2. Loading a 20 GB log into memory killed the bastion** — iterate line by line.

**S3. `yaml.load` on a user-supplied file** — unsafe object construction; use `safe_load`.

## 9. Interview questions

1. **Read a huge file efficiently?** Iterate over the file object line by line.
2. **`yaml.load` vs `yaml.safe_load`?** safe_load builds only plain types.
3. **Write a file atomically?** Temp file in the same folder, fsync, `os.replace`.
4. **Why `newline=""` with csv?** Lets the csv module control line endings.

## Done when

- [ ] L1–L5 done; I have a reusable `write_atomic`
