# BASH-011 — Running unattended: cron vs systemd timers

> **In one sentence:** cron is the simple old alarm clock; a **systemd timer** is an alarm clock with a logbook, catch-up after downtime, resource limits and a clean environment, which is why new jobs on RHEL should use timers.

**Level:** L3 · Production. **Builds on:** [BASH-001](BASH-001-what-a-shell-is-and-how-a-command-runs.md) (non-interactive shells), [BASH-010](BASH-010-logging-locking-idempotency.md). **Next:** BASH-012 — quality and CI.

---

## 1. The idea in plain words

Both run your script on a schedule. The difference is what happens **around** the run:

| Question | cron | systemd timer |
| --- | --- | --- |
| Where's the output? | Mailed to the user (often lost) | In the journal: `journalctl -u myjob` |
| Server was off at 02:00? | Run skipped | `Persistent=true` runs it at boot |
| Is the last run OK? | You check yourself | `systemctl status myjob` shows result + exit code |
| Two runs overlap? | Yes, unless you lock | No: a service isn't started again while active |
| CPU/memory limits, sandboxing | No | `CPUQuota=`, `MemoryMax=`, `ProtectSystem=`… |
| Random delay to spread load | No | `RandomizedDelaySec=` |
| Effort | One line | Two small files |

## 2. cron

```text
# ┌ minute (0-59)  ┌ hour  ┌ day of month  ┌ month  ┌ day of week (0-7, Sun=0/7)
  */15             *       *               *        *     /usr/local/bin/check.sh >>/var/log/check.log 2>&1
  30               2       *               *        1-5   /usr/local/bin/backup.sh
```

- `crontab -e` (per user) or `/etc/cron.d/myjob` (system; has a **user** column).
- Environment is minimal: set `PATH=` at the top of the crontab or in the script (BASH-001 S1).
- `%` is special in crontab lines (means newline); escape it as `\%` in `date +%F`.

## 3. systemd timer

Two units with the same name:

```ini
# /etc/systemd/system/ocp-health.service
[Unit]
Description=OpenShift health report

[Service]
Type=oneshot
User=svc-health
Environment=KUBECONFIG=/etc/ocp-health/kubeconfig
ExecStart=/usr/local/bin/ocp-health.sh
TimeoutStartSec=10min
Nice=10
```

```ini
# /etc/systemd/system/ocp-health.timer
[Unit]
Description=Run OpenShift health report every 15 minutes

[Timer]
OnCalendar=*:0/15
RandomizedDelaySec=60
Persistent=true

[Install]
WantedBy=timers.target
```

```bash
systemctl daemon-reload
systemctl enable --now ocp-health.timer
systemctl list-timers ocp-health.timer     # next and last run
systemctl start ocp-health.service         # run now, by hand
journalctl -u ocp-health.service -n 50     # output of recent runs
systemd-analyze calendar '*:0/15'          # check a schedule
systemd-analyze verify /etc/systemd/system/ocp-health.*
```

```mermaid
flowchart LR
    T["ocp-health.timer<br/>OnCalendar=*:0/15"] -- "time reached" --> S["ocp-health.service<br/>Type=oneshot"]
    S --> X["/usr/local/bin/ocp-health.sh"]
    X -- "stdout/stderr" --> J["journal"]
    X -- "exit code" --> ST["systemctl status:<br/>last result"]
    S -. "OnFailure=" .-> A["alert unit (optional)"]
```

| `OnCalendar` | Means |
| --- | --- |
| `hourly`, `daily` | Every hour, every day at 00:00 |
| `Mon..Fri 02:30` | Weekdays 02:30 |
| `*:0/15` | Every 15 minutes |
| `*-*-01 03:00` | 1st of every month 03:00 |

**Failure alerts:** add `OnFailure=notify@%n.service` to `[Unit]` in the service and create a small `notify@.service` that sends mail or a webhook.

**Hardening** (add when the script works): `ProtectSystem=strict`, `ReadWritePaths=/var/lib/ocp-health`, `PrivateTmp=yes`, `NoNewPrivileges=yes`, `MemoryMax=256M`.

## 4. Try it yourself

**L1.** Write a cron line that runs `date >> /tmp/cron.txt` every minute; check after 3 minutes; then add `date +%F` and see what `%` does without escaping.
**L2.** Convert it to a timer + service in `/etc/systemd/system` (or `~/.config/systemd/user` with `systemctl --user`).
**L3.** Make the script fail (`exit 3`): check `systemctl status` and `journalctl -u`.
**L4.** Stop the timer, set `OnCalendar` to a time 2 minutes ago, enable `Persistent=true`, start the timer: does it catch up?
**L5.** Add `MemoryMax=50M` and a script that allocates more (`python3 -c 'b=bytearray(200_000_000)'`): what happens and what's the exit status?

## 5. Real production scenarios

**S1. A nightly cron job silently stopped working for weeks** — output went to unread mail. Move to a timer; alert on failure with `OnFailure=`.

**S2. Monthly patch-report job never ran because the server rebooted at that time** — `Persistent=true`.

**S3. 300 servers' cron jobs hit the repo at 02:00 exactly** — `RandomizedDelaySec=` spreads them.

**S4. A runaway script ate all memory on a bastion** — `MemoryMax=` and `CPUQuota=` on the service.

## 6. Interview questions

1. **cron vs systemd timers?** Timers: journal logs, status, catch-up, no overlap, limits, sandboxing.
2. **Why does a job fail in cron but work by hand?** Minimal environment and PATH, different folder, no profile.
3. **Run a timer's job right now?** `systemctl start name.service`.
4. **See when it runs next?** `systemctl list-timers`.
5. **Alert when a scheduled job fails?** `OnFailure=` on the service.

## Done when

- [ ] I can write a timer + service pair from memory
- [ ] L1–L5 done
- [ ] My capstone `ocp-health` runs from a timer
