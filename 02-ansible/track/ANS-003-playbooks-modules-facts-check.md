# ANS-003 — Playbooks, modules vs `shell`, facts and `--check --diff`

> **In one sentence:** a playbook is a YAML runbook of **plays** (which hosts, as whom) and **tasks** (one module each), and the craft is picking a real module for every step so check mode, diff and idempotency work, and using `command`/`shell` only with `creates`, `changed_when` and `failed_when` to tell Ansible the truth.

**Level:** L1. **Builds on:** [ANS-001](ANS-001-what-ansible-is-and-how-a-task-runs.md), [ANS-002](ANS-002-inventory-adhoc-connections.md). **Next:** ANS-004 — variables and templates.

---

## 1. Anatomy of a playbook

```yaml
# baseline.yml
- name: RHEL baseline                 # play
  hosts: rhel9                        # which hosts
  become: true                        # sudo
  gather_facts: true
  vars:
    ntp_servers: [ntp1.example.com, ntp2.example.com]

  tasks:
    - name: Required packages are present            # task (always name it)
      ansible.builtin.dnf:
        name: [chrony, tmux, sos]
        state: present

    - name: Root login over SSH is disabled
      ansible.builtin.lineinfile:
        path: /etc/ssh/sshd_config
        regexp: '^#?PermitRootLogin'
        line: PermitRootLogin no
        validate: /usr/sbin/sshd -t -f %s            # test the new file before saving
      notify: Reload sshd                            # handler (ANS-005)

    - name: Ops admins group exists
      ansible.builtin.group:
        name: opsadm
        state: present

  handlers:
    - name: Reload sshd
      ansible.builtin.service:
        name: sshd
        state: reloaded
```

Use **FQCNs** (fully qualified collection names) like `ansible.builtin.dnf`: no ambiguity, and `ansible-lint` expects them.

## 2. The modules you'll use most

| Job | Module |
| --- | --- |
| Packages | `dnf`, `package` |
| Services | `service`, `systemd` |
| Files | `copy`, `template`, `file`, `lineinfile`, `blockinfile`, `fetch` |
| Users and groups | `user`, `group`, `authorized_key` |
| Download / archive | `get_url`, `unarchive` |
| Firewall / SELinux | `ansible.posix.firewalld`, `ansible.posix.seboolean`, `community.general.sefcontext` |
| Mounts | `ansible.posix.mount` |
| Cron / timers | `cron`, `systemd` |
| Checks | `stat`, `wait_for`, `uri`, `assert` |
| Reboot | `reboot` (waits for the host to come back) |
| Last resort | `command`, `shell`, `raw`, `script` |

## 3. `command` and `shell`: when you must

`command` runs a program **without a shell** (no pipes, no `$VAR`); `shell` runs through `/bin/sh`. Neither knows if it changed anything. Tell Ansible:

```yaml
- name: Register system with Insights (once)
  ansible.builtin.command: insights-client --register
  args:
    creates: /etc/insights-client/.registered     # skip if this file exists

- name: Read current kernel (read-only)
  ansible.builtin.command: uname -r
  register: kernel
  changed_when: false                             # never "changed"

- name: Check a cluster operator
  ansible.builtin.shell: set -o pipefail && oc get co dns -o jsonpath='{.status.conditions[?(@.type=="Degraded")].status}'
  register: dns_degraded
  changed_when: false
  failed_when: dns_degraded.stdout != "False"
```

`register` saves the result (`stdout`, `stderr`, `rc`, `changed`, `failed`) for later tasks. Print it with `ansible.builtin.debug: var=kernel`.

## 4. Facts

```yaml
- ansible.builtin.debug:
    msg: "{{ ansible_facts['hostname'] }} runs {{ ansible_facts['distribution'] }} {{ ansible_facts['distribution_version'] }} with {{ ansible_facts['memtotal_mb'] }} MB"
```

- `gather_facts: false` speeds up plays that don't need them.
- `ansible_facts['mounts']`, `['default_ipv4']['address']`, `['kernel']` and `['os_family']` are the ones used most.
- **Custom facts:** files in `/etc/ansible/facts.d/*.fact` on the node appear under `ansible_local`.

## 5. Check and diff

```bash
ansible-playbook baseline.yml --check --diff --limit web-01   # what would change, line by line
ansible-playbook baseline.yml --syntax-check
ansible-playbook baseline.yml --list-tasks
ansible-playbook baseline.yml --start-at-task "Root login over SSH is disabled"
ansible-playbook baseline.yml --step                          # confirm each task
```

Modules support check mode; `command`/`shell` are skipped in check mode unless you set `check_mode: false` on read-only ones.

## 6. Try it yourself

**L1.** Write `baseline.yml` above; run `--syntax-check`, `--check --diff`, then for real, then again (expect `changed=0`).
**L2.** Replace the `lineinfile` with a `shell: sed -i …`. Run twice. What changed in the recap and in `--check` output?
**L3.** Add a `command: uname -r` with `register` and `changed_when: false`; print it with `debug`.
**L4.** Add `validate:` to the sshd task and deliberately write an invalid line; what happens to the file?
**L5.** Print 5 facts you'd want in a server inventory report.

## 7. Real production scenarios

**S1. A playbook locked everyone out of SSH** — broken `sshd_config`. Always `validate:` config files and use `reloaded`, not `restarted`.

**S2. "Changed" every run makes reports useless** — fix every `command`/`shell` with `creates` or `changed_when`.

**S3. A task piped into `grep` passed although the first command failed** — `shell` without `set -o pipefail`; `ansible-lint` flags this.

## 8. Interview questions

1. **`command` vs `shell`?** No shell features vs through `/bin/sh`; prefer modules over both.
2. **Make a `command` task idempotent?** `creates`/`removes`, `changed_when`, `failed_when`.
3. **What does `--check --diff` do?** Simulates the run and shows file differences.
4. **What's `register`?** Saves a task's result into a variable.
5. **How do you validate a config before writing it?** The `validate:` option with the service's own test command.

## Done when

- [ ] I write playbooks with FQCN modules and no unexplained `shell`
- [ ] L1–L5 done
