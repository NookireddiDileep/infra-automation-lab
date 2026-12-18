# ANS-008 — Error handling and rolling changes: `block`/`rescue`, `serial`, `max_fail_percentage`, `delegate_to`

> **In one sentence:** for changes that can break service, Ansible lets you move through the fleet in **batches** (`serial`), **stop** when too many fail (`max_fail_percentage`), **recover** per host (`block`/`rescue`/`always`) and run steps **elsewhere** (`delegate_to` the load balancer), which turns a risky mass change into a controlled rolling one.

**Level:** L3 · Production. **Builds on:** [ANS-005](ANS-005-loops-conditionals-handlers-tags.md). **Bash equivalent:** [BASH-014](../../01-bash/track/BASH-014-fleet-operations.md) waves. **Next:** ANS-009 — quality and tests.

---

## 1. Rolling through the fleet

```yaml
- name: Rolling app update
  hosts: web
  become: true
  serial: [1, "10%", "30%"]        # canary 1 host, then 10%, then 30% batches
  max_fail_percentage: 5           # stop the play if >5% of a batch fails
  order: sorted                     # predictable order
  tasks: …
```

```mermaid
flowchart LR
    B1["batch 1: 1 host (canary)"] -->|ok| B2["batch 2: 10%"]
    B2 -->|failures ≤ 5%| B3["batch 3+: 30% each"]
    B1 -->|fail| X["play stops"]
    B2 -->|failures > 5%| X
```

| Keyword | Effect |
| --- | --- |
| `serial` | Batch size: number, %, or a list that grows |
| `max_fail_percentage` | Abort when the failed share of a batch exceeds it |
| `any_errors_fatal: true` | Any failure on any host stops everything (good for clusters) |
| `throttle: 2` (task) | At most 2 hosts run this task at once (e.g. an API with a rate limit) |
| `run_once: true` | Task runs on one host only (e.g. a DB migration) |

## 2. block, rescue, always

```yaml
- name: Update one web node safely
  block:
    - name: Take out of the load balancer
      ansible.builtin.uri:
        url: "https://lb.example.com/api/pool/web/members/{{ inventory_hostname }}/disable"
        method: POST
      delegate_to: localhost

    - name: Update packages
      ansible.builtin.dnf: {name: "*", state: latest, security: true}
      register: upd

    - name: Reboot if needed
      ansible.builtin.reboot: {reboot_timeout: 900}
      when: upd is changed

    - name: Health check
      ansible.builtin.uri: {url: "http://{{ inventory_hostname }}:8080/health", status_code: 200}
      register: hc
      until: hc.status == 200
      retries: 20
      delay: 15

  rescue:
    - name: Record the failure
      ansible.builtin.debug:
        msg: "{{ inventory_hostname }} failed at: {{ ansible_failed_task.name }}"
    - name: Fail the host so it counts towards max_fail_percentage
      ansible.builtin.fail: {msg: "update failed, node left out of the pool"}

  always:
    - name: Back into the load balancer only if healthy
      ansible.builtin.uri:
        url: "https://lb.example.com/api/pool/web/members/{{ inventory_hostname }}/enable"
        method: POST
      delegate_to: localhost
      when: hc is defined and hc.status | default(0) == 200
```

- `rescue` runs when a task in `block` fails; if `rescue` ends cleanly, the host is **not** marked failed. Re-fail on purpose if you want it counted.
- `always` runs no matter what (like `trap … EXIT` in BASH-009).
- `ansible_failed_task` and `ansible_failed_result` tell you what broke.

## 3. Other control tools

| Need | Use |
| --- | --- |
| Run a step on another machine (LB, monitoring, bastion) | `delegate_to: host` |
| Don't stop on an expected error | `ignore_errors: true` (rarely), or `failed_when` with a real condition |
| Guard: stop unless conditions are right | `ansible.builtin.assert: {that: [...], fail_msg: ...}` |
| Pause for a human | `ansible.builtin.pause: {prompt: "Canary OK? Enter to continue"}` |
| Silence monitoring during a reboot | A `delegate_to: localhost` call to the monitoring API before and after |

## 4. Try it yourself

Use 4+ hosts (VMs or containers with sshd).

**L1.** Run a play with `serial: [1, 2]` and watch the batches in the output.
**L2.** Make one host fail on purpose (`when: inventory_hostname == 'web-03'` + `fail`); try `max_fail_percentage: 0` and `25`.
**L3.** Build the block/rescue/always above with the LB calls replaced by `debug` messages; break the health check and follow the flow.
**L4.** Add an `assert` at the start: at least 2 GB free in `/var` (`ansible_facts['mounts']`), else stop.
**L5.** Add `any_errors_fatal: true` and compare with L2.

## 5. Real production scenarios

**S1. A bad update took down every web node at once** — no `serial`. Canary + percentage batches + `max_fail_percentage`.

**S2. A failed node stayed out of the load balancer for days** — no `always`/alert. Put re-enable logic in `always` with a health condition, and report hosts left out.

**S3. A cluster (etcd, Galera) lost quorum during patching** — rolled two members at once. `serial: 1` and `any_errors_fatal: true` for quorum systems.

## 6. Interview questions

1. **How do you do a rolling update with Ansible?** `serial`, `max_fail_percentage`, health checks, LB drain via `delegate_to`.
2. **block/rescue/always?** try/catch/finally for tasks.
3. **`run_once` vs `delegate_to`?** One host runs it vs run it on another machine.
4. **Stop the whole play on any failure?** `any_errors_fatal: true`.

## Done when

- [ ] L1–L5 done
- [ ] I can map my real patching process to `serial` + block/rescue/always
