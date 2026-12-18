# BASH-010 — Logging, locking, idempotency, dry-run and config files

> **In one sentence:** a script someone else can trust at 3 AM **logs what it did**, **refuses to run twice at once**, can be **run again safely**, shows what it **would** do before doing it, and keeps settings in a **config file**, not in its code.

**Level:** L3 · Production. **Builds on:** [BASH-009](BASH-009-strict-mode-traps-error-handling.md). **Next:** BASH-011 — cron vs systemd timers.

---

## 1. The idea in plain words

Compare a script to a **maintenance engineer on night shift**. A good one:

| Habit | Script feature |
| --- | --- |
| Writes everything in the logbook, with times | Logging with timestamps and levels |
| Puts a "work in progress" sign on the panel | A lock: only one copy runs |
| Checks before touching: "already done?" | Idempotency |
| Says "here's my plan" before acting | Dry-run |
| Follows the site's settings sheet | Config file |

## 2. Logging

```bash
LOG=${LOG:-/var/log/myjob/myjob.log}
mkdir -p "${LOG%/*}"
exec > >(tee -a "$LOG") 2>&1                 # everything to screen AND file
log()  { printf '%s %-5s %s\n' "$(date '+%F %T')" "$1" "${*:2}"; }
info() { log INFO "$@"; }
warn() { log WARN "$@"; }
die()  { log ERROR "$@"; exit 1; }
```

- Running unattended (cron/systemd)? Log to the **journal** instead: `logger -t myjob "message"`, read with `journalctl -t myjob`. Under systemd, plain stdout already goes to the journal.
- Log **decisions**, not only actions: "node-03 skipped: already cordoned".
- Never log secrets.

## 3. Locking with `flock`

Two copies of a patch script on the same host = disaster. `flock` uses a kernel lock on a file that's released automatically when the process dies.

```bash
exec 9>/run/lock/myjob.lock          # open fd 9 on the lock file
flock -n 9 || die "another run is in progress"
# … work … (lock released when the script exits)
```

or wrap a whole command: `flock -n /run/lock/myjob.lock /usr/local/bin/myjob.sh`.

A PID file checked with `if [[ -f pidfile ]]` has a race and goes stale after a crash; `flock` has neither problem.

## 4. Idempotency: safe to run again

| Not idempotent | Idempotent |
| --- | --- |
| `echo "nameserver 10.0.0.2" >> /etc/resolv.conf` | `grep -qxF "nameserver 10.0.0.2" /etc/resolv.conf \|\| echo … >> …` |
| `useradd app` (fails 2nd time) | `id app &>/dev/null \|\| useradd app` |
| `oc create ns app` | `oc create ns app --dry-run=client -o yaml \| oc apply -f -` |
| `mkdir /data/x` | `mkdir -p /data/x` |

Pattern: **check current state → change only if different → report "changed" or "ok"**. That's exactly what Ansible modules do for you (ANS-001); learning it in Bash makes Ansible obvious.

## 5. Dry-run

```bash
DRY_RUN=${DRY_RUN:-true}
run() {
  if [[ $DRY_RUN == true ]]; then info "DRY-RUN: $*"; else info "RUN: $*"; "$@"; fi
}
run oc adm cordon "$node"
run oc adm drain "$node" --ignore-daemonsets --delete-emptydir-data --timeout=300s
```

Default to dry-run; apply only with an explicit flag (`-y`, BASH-006).

## 6. Config files

```bash
# /etc/myjob/myjob.conf  (KEY=value lines only, owned by root, mode 600 if it has secrets)
THRESHOLD=80
NAMESPACES="app db"
```

```bash
CONF=${CONF:-/etc/myjob/myjob.conf}
[[ -r $CONF ]] || die "cannot read $CONF"
# shellcheck source=/dev/null
source "$CONF"
: "${THRESHOLD:?missing in $CONF}"
```

`source` runs the file as code, so it must be trusted (owned by root, not writable by others). For untrusted input, parse `KEY=value` lines with `while IFS='=' read -r k v` instead.

Order of precedence to document: **defaults in script < config file < environment < command-line options**.

## 7. Try it yourself

**L1.** Add the logging block to `sys-health.sh`; run it twice; check the log has both runs with timestamps.
**L2. Locking**: in two terminals run `flock -n /tmp/demo.lock -c 'echo got lock; sleep 20'`. What does the second one print? Kill the first with `kill -9`; is the lock released?
**L3. Idempotent line in a file**: write `ensure_line FILE LINE` that adds a line only if missing and prints `changed` or `ok`. Run it 3 times.
**L4. Dry-run wrapper**: build `run()` and a fake "restart services" script that prints its plan by default and acts with `-y`.
**L5. Config precedence**: support defaults, a config file and `-t` overriding `THRESHOLD`; prove the order with three runs.

## 8. Real production scenarios

**S1. Two cron runs overlapped and both drained nodes** — the job took longer than its interval. Add `flock -n`, and alert when it's skipped.

**S2. Re-running a half-failed onboarding script created duplicates** — not idempotent. Check-then-act for each step, or use `oc apply`.

**S3. Nobody knew what a script did last night** — no log. `exec > >(tee -a "$LOG") 2>&1` or journal logging, with timestamps and decisions.

**S4. A config file edited by an app team ran their command as root** — `source` of a writable file. Root-owned, mode 600/644, or parse instead of source.

## 9. Interview questions

1. **Prevent two copies of a script running?** `flock -n` on a lock file; released when the process dies.
2. **What makes a script idempotent?** Check current state, change only what differs, safe to re-run.
3. **Log everything a script prints, to screen and file?** `exec > >(tee -a "$LOG") 2>&1`.
4. **Why is `source config.conf` risky?** It runs code; the file must be trusted.
5. **Precedence of settings?** Defaults < config < environment < CLI options.

## Done when

- [ ] My script template has logging, `flock`, `run()` dry-run and a config loader
- [ ] L1–L5 done
