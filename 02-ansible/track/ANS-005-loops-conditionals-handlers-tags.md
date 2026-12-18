# ANS-005 — Loops, conditionals, handlers and tags

> **In one sentence:** `loop` repeats a task over a list, `when` skips it unless a condition holds, **handlers** run once at the end only if something notified them (so a service restarts once, and only when its config changed), and **tags** let you run just a slice of a big playbook.

**Level:** L1. **Builds on:** [ANS-004](ANS-004-variables-precedence-templates.md). **Next:** ANS-006 — roles and collections.

---

## 1. Loops

```yaml
- name: Admin users exist
  ansible.builtin.user:
    name: "{{ item.name }}"
    groups: "{{ item.groups }}"
    state: "{{ item.state | default('present') }}"
  loop: "{{ admin_users }}"
  loop_control:
    label: "{{ item.name }}"            # print only the name, not the whole dict
```

```yaml
admin_users:
  - {name: dileep, groups: wheel}
  - {name: olduser, groups: wheel, state: absent}
```

- Loop over dicts: `loop: "{{ mydict | dict2items }}"` → `item.key`, `item.value`.
- Many modules take a list directly: `dnf: name=[a,b,c]` is **one** transaction, faster than looping.
- `until` / `retries` / `delay` = retry a task until a condition: waiting for a URL or pod.

```yaml
- name: Wait for the app health endpoint
  ansible.builtin.uri:
    url: "http://{{ inventory_hostname }}:8080/health"
    status_code: 200
  register: health
  until: health.status == 200
  retries: 20
  delay: 15
```

## 2. Conditionals

```yaml
- name: Install on RHEL 9 only
  ansible.builtin.dnf: {name: insights-client, state: present}
  when:
    - ansible_facts['distribution'] == 'RedHat'
    - ansible_facts['distribution_major_version'] | int >= 9

- name: Reboot only if the kernel changed
  ansible.builtin.reboot:
  when: kernel_update is changed
```

`when` is already Jinja: write `when: x == 1`, not `when: "{{ x == 1 }}"`. Test results with `is changed`, `is failed`, `is succeeded`, `is defined`.

## 3. Handlers

```mermaid
sequenceDiagram
    participant T1 as task: template sshd_config
    participant T2 as task: template banner
    participant H as handler: Reload sshd
    T1->>H: notify (changed)
    T2->>H: notify (changed)
    Note over H: queued once, runs at the END of the play<br/>(or at meta: flush_handlers)
    H->>H: systemctl reload sshd (once)
```

- A handler runs **only if** a notifying task reported `changed`, **once**, after all tasks in the play.
- If the play fails before the end, handlers don't run (`--force-handlers` or `force_handlers: true` changes that).
- `ansible.builtin.meta: flush_handlers` runs them now (e.g. restart before a health check).
- `listen: "restart web stack"` lets several handlers react to one topic.

## 4. Tags

```yaml
- name: Packages
  ansible.builtin.dnf: {name: [chrony], state: present}
  tags: [packages]

- name: SSH hardening
  ansible.builtin.include_tasks: ssh.yml
  tags: [security, ssh]
```

```bash
ansible-playbook site.yml --tags ssh
ansible-playbook site.yml --skip-tags packages
ansible-playbook site.yml --list-tags
```

Special tags: `always` (runs unless skipped explicitly), `never` (runs only when asked for).

## 5. Try it yourself

**L1.** Create and remove users from a list with `loop` and `loop_control.label`.
**L2.** Make a task run only on hosts with more than 4 GB RAM (`ansible_facts['memtotal_mb']`).
**L3.** Two templates notifying the same handler: change one, then both, then none; how many times does the handler run each time?
**L4.** Make a task fail after a template changed; does the handler run? Try `--force-handlers`.
**L5.** Add tags to `baseline.yml` and run only the SSH part.
**L6.** Use `until` to wait for a file to appear (create it from another terminal).

## 6. Real production scenarios

**S1. Service restarted 5 times in one run** — tasks restart it directly. Use one handler notified by all config tasks.

**S2. A config changed but the service was never reloaded** — the play failed later and handlers were skipped. Use `force_handlers: true` for critical config, or `flush_handlers` at the right point.

**S3. Installing 40 packages one by one took 10 minutes** — loop around `dnf`. Pass the whole list to `name:` in one task.

## 7. Interview questions

1. **When do handlers run?** At the end of the play, once, only if notified by a changed task.
2. **Run handlers earlier?** `meta: flush_handlers`.
3. **Retry a task until it passes?** `until`, `retries`, `delay`.
4. **What are tags for?** Running or skipping parts of a playbook.
5. **Why `loop_control.label`?** Cleaner output, no secrets printed from item dicts.

## Done when

- [ ] L1–L6 done
- [ ] I can explain handler timing with a failure in the middle
