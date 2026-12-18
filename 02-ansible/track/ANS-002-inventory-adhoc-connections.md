# ANS-002 — Inventory, ad-hoc commands and connection troubleshooting

> **In one sentence:** the inventory is Ansible's **address book with groups**, ad-hoc commands are one-off module calls against any slice of it, and when a host is "UNREACHABLE" the cause is almost always SSH, sudo or Python, in that order.

**Level:** L0 · Layman. **Builds on:** [ANS-001](ANS-001-what-ansible-is-and-how-a-task-runs.md). **Next:** ANS-003 — playbooks and modules.

---

## 1. The idea in plain words

An inventory is like a **company phone list grouped by department**: you can call one person, a department, or "everyone in Bengaluru who is also in Finance". Ansible patterns do the same with hosts and groups.

## 2. Inventory files

INI style:

```ini
# inventories/lab/hosts.ini
[web]
web-01 ansible_host=10.0.0.11
web-02 ansible_host=10.0.0.12

[db]
db-01  ansible_host=10.0.0.21

[rhel9:children]
web
db

[all:vars]
ansible_user=automation
```

YAML style (same content, easier to grow):

```yaml
# inventories/lab/hosts.yml
all:
  vars:
    ansible_user: automation
  children:
    web:
      hosts:
        web-01: {ansible_host: 10.0.0.11}
        web-02: {ansible_host: 10.0.0.12}
    db:
      hosts:
        db-01: {ansible_host: 10.0.0.21}
```

Recommended layout, one inventory per environment, variables in folders:

```text
inventories/
├── lab/
│   ├── hosts.yml
│   ├── group_vars/{all.yml, web.yml}
│   └── host_vars/db-01.yml
└── prod/ …
ansible.cfg
```

```ini
# ansible.cfg (in the project folder; Ansible reads the first of: $ANSIBLE_CONFIG, ./ansible.cfg, ~/.ansible.cfg, /etc/ansible/ansible.cfg)
[defaults]
inventory = inventories/lab/hosts.yml
forks = 20
host_key_checking = True
retry_files_enabled = False
```

**Dynamic inventories** pull hosts from a source of truth (VMware, AWS, Satellite, OpenShift) through **inventory plugins**, so lists never go stale.

## 3. Host patterns

| Pattern | Selects |
| --- | --- |
| `all` | Everything |
| `web` | Group `web` |
| `web:db` | Union |
| `rhel9:&web` | Intersection |
| `all:!db` | Everything except `db` |
| `web-0[1:2]` | Ranges |
| `--limit db-01` | Narrow any run to these |

```bash
ansible-inventory --graph
ansible-inventory --host web-01          # all variables that apply
ansible 'rhel9:!db' --list-hosts
```

## 4. Ad-hoc commands

```bash
ansible all -m ping
ansible web -m ansible.builtin.service -a 'name=chronyd state=restarted' -b      # -b = become (sudo)
ansible all -m ansible.builtin.shell -a 'uptime; df -h /var' -o                 # -o one line per host
ansible db -m ansible.builtin.setup -a 'filter=ansible_memtotal_mb'
ansible all -m ansible.builtin.dnf -a 'name=tmux state=present' -b --check
ansible all -m ping -f 50                                                        # 50 in parallel
```

Ad-hoc is for **questions and one-off fixes**; anything you'd repeat goes into a playbook.

## 5. When a host fails to connect

```mermaid
flowchart TB
    U["UNREACHABLE or FAILED on ping"] --> S{"ssh automation@host works by hand?"}
    S -- no --> S1["SSH: DNS/IP, port, firewall, key, user, host key"]
    S -- yes --> B{"fails only with -b?"}
    B -- yes --> B1["sudo: password needed? user in sudoers? requiretty?"]
    B -- no --> P{"'python' or 'interpreter' in the error?"}
    P -- yes --> P1["Python missing or wrong path: ansible_python_interpreter"]
    P -- no --> T["tmp dir: /home full or noexec, SELinux, quota"]
```

Tools: `ansible host -m ping -vvvv` (shows the exact ssh command), `ssh -vvv` by hand with the same options.

## 6. Try it yourself

**L1.** Write the YAML inventory above for 2–3 VMs (or use `localhost` aliases with `ansible_connection=local`). Show it with `ansible-inventory --graph`.
**L2.** Put a variable in `group_vars/web.yml` and a different value in `host_vars/web-01.yml`; check which wins with `ansible-inventory --host web-01`.
**L3.** Run five ad-hoc commands: ping, uptime, a package check with `--check`, a fact filter, a service status.
**L4.** Break connections one at a time (wrong IP, wrong user, no sudo rights, `ansible_python_interpreter=/usr/bin/python9`); read each error and match it to the flowchart.
**L5.** Run `ansible all -m ping -f 1` and `-f 20` on several hosts; compare times.

## 7. Real production scenarios

**S1. Hosts missing from a run** — not in the group, or the group name typo'd in `hosts:`. Check with `--list-hosts` before running.

**S2. A static inventory drifted from reality (decommissioned servers time out every run)** — move to a dynamic inventory from VMware/Satellite, or validate the list monthly.

**S3. `sudo: a password is required`** — the automation user needs either a sudo password (`--ask-become-pass` or vaulted `ansible_become_password`) or a sudoers rule; prefer a dedicated user with exactly the rights needed.

**S4. Ran against prod when meaning lab** — one `ansible.cfg` per project pointing at lab, prod only via `-i inventories/prod` explicitly, or via AAP.

## 8. Interview questions

1. **Static vs dynamic inventory?** File you maintain vs plugin that queries a source of truth.
2. **Where do you put variables for a group?** `group_vars/<group>.yml` next to the inventory.
3. **Target web servers except one?** `web:!web-02` or `--limit`.
4. **A host is UNREACHABLE. Steps?** Manual SSH with the same user/key, then sudo, then Python; `-vvvv`.
5. **What does `forks` control?** How many hosts run in parallel.

## Done when

- [ ] I can write a grouped YAML inventory with group_vars and host_vars from memory
- [ ] L1–L5 done
