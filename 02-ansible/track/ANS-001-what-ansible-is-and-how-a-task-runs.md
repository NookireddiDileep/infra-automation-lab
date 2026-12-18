# ANS-001 — What Ansible is and how a task runs

> **In one sentence:** Ansible is an **agentless** tool that connects to each machine over SSH, copies a small Python program (a **module**) there, runs it to bring one thing to the **desired state**, and reports back `ok`, `changed` or `failed`, so running it twice changes nothing the second time.

**Level:** L0 · Layman. **Next:** ANS-002 — inventory and connections.
**Bridge from Bash:** everything BASH-010 (idempotency) and BASH-014 (fleet runs with forks, waves and per-host results) built by hand, Ansible gives you as a feature.

### The names, in full

| Short name | Full form | Plain meaning |
| --- | --- | --- |
| **Control node** | — | The machine where you run `ansible` (your bastion) |
| **Managed node** | — | A server Ansible configures; needs SSH and Python, no agent |
| **Module** | — | A small program that does one job idempotently (`dnf`, `copy`, `service`, `user`) |
| **Task / play / playbook** | — | One module call / a list of tasks for a group of hosts / a YAML file of plays |
| **Inventory** | — | The list of hosts and groups |
| **YAML** | YAML Ain't Markup Language | The indentation-based format playbooks are written in |
| **AAP** | Ansible Automation Platform | Red Hat's product around Ansible: web UI, RBAC, scheduling, credentials (ANS-012) |

---

## 1. The idea in plain words

A Bash script says **how**: "run `dnf install chrony`, then edit this file, then restart". Ansible says **what**: "chrony **is installed**, this file **looks like this**, the service **is running**". Each module checks the current state first and acts only if it's different.

| Bash (imperative) | Ansible (declarative) |
| --- | --- |
| `dnf -y install chrony` | `dnf: name=chrony state=present` |
| `echo "server ntp1" >> /etc/chrony.conf` (duplicates on re-run) | `lineinfile: path=/etc/chrony.conf line="server ntp1"` (adds once) |
| `systemctl restart chronyd` (always) | `service: name=chronyd state=started` + restart **only if config changed** (handler) |

## 2. What happens when a task runs

```mermaid
sequenceDiagram
    participant You as ansible-playbook (control node)
    participant SSH
    participant Node as managed node
    You->>You: read inventory, playbook, variables; gather list of hosts
    loop for each host (up to `forks` in parallel, default 5)
      You->>SSH: connect (your SSH keys/config)
      You->>Node: gather facts (setup module) unless disabled
      You->>You: render task: module + arguments (Jinja2 templates filled in)
      You->>Node: copy module as a self-contained Python file (AnsiballZ) into ~/.ansible/tmp
      Node->>Node: run with Python: check state → change if needed
      Node-->>You: JSON result {changed, failed, msg, …}
      You->>Node: remove temp file
    end
    You->>You: print ok / changed / failed / skipped per host; PLAY RECAP
```

Key points:
- **No agent, no daemon** on the servers: SSH + Python is all.
- **Push model**: you start it; nothing runs on its own (unless AAP or cron schedules it).
- **Tasks run in order, each task on all hosts** before the next task (the default "linear" strategy).
- **Facts** (`ansible_facts`): OS, IPs, memory, disks… collected at the start, usable in conditions and templates.
- Exit code of `ansible-playbook`: `0` when every host succeeded; non-zero when any host failed or was unreachable (`2` = a host failed), so CI and wrapper scripts can trust it.

## 3. Your first commands

```bash
python3 -m pip install --user ansible-core        # or: dnf install ansible-core (RHEL 9 AppStream)
ansible --version
ansible localhost -m ping                         # module "ping": checks Python works, not ICMP
ansible localhost -m setup -a 'filter=ansible_distribution*'
ansible-doc dnf                                   # offline docs for any module (like man)
ansible-doc -l | wc -l                            # how many modules you have
```

A first playbook:

```yaml
# site.yml
- name: Baseline time sync
  hosts: localhost
  become: true
  tasks:
    - name: chrony is installed
      ansible.builtin.dnf:
        name: chrony
        state: present

    - name: chronyd is running and enabled
      ansible.builtin.service:
        name: chronyd
        state: started
        enabled: true
```

```bash
ansible-playbook site.yml --check --diff    # dry run: what WOULD change
ansible-playbook site.yml                    # first run: changed
ansible-playbook site.yml                    # second run: ok, changed=0  ← idempotency
```

## 4. Try it yourself

Use a RHEL/Rocky VM (or two). `localhost` works for most labs.

**L1.** Install `ansible-core`; run `ansible localhost -m ping` and `-m setup`. Find your OS version and memory in the facts.
**L2.** Run the playbook above three times; read the `PLAY RECAP` each time. Then stop chronyd by hand and run it again: which task reports `changed`?
**L3.** Run with `-vvv`; find the SSH command (for a remote host), the `AnsiballZ_dnf.py` file name and the JSON result.
**L4.** Run `ansible localhost -m shell -a 'dnf -y install chrony'` twice. What does it report the second time, and why is that a lie?
**L5.** `ansible-doc lineinfile`: read the `state`, `regexp` and `line` options, and write a task that ensures `PermitRootLogin no` in `sshd_config` (with `--check --diff` only).

## 5. Real production scenarios

**S1. "It always says changed"** — the task uses `shell`/`command` (Ansible can't know what it did). Use a real module, or add `changed_when:` / `creates:` (ANS-003).

**S2. A new RHEL minimal host fails with "python not found"** — managed nodes need Python. Use the `raw` module to install it first, or check `ansible_python_interpreter`.

**S3. A playbook hangs on host 12** — waiting for a password prompt or SSH host-key confirmation. Use keys, `become` with a vault-stored password or passwordless sudo for the automation user, and managed `known_hosts`.

**S4. Someone ran a playbook against production by mistake** — inventories per environment, `--limit`, `--check` first, and AAP with RBAC for production (ANS-012).

## 6. Interview questions

1. **How does Ansible work without an agent?** SSH to the node, copies a Python module, runs it, reads JSON back, deletes it.
2. **What is idempotency and why does it matter?** Same result however many times you run it; safe re-runs and drift correction.
3. **Why avoid `shell` and `command`?** No idempotency, no check mode, always `changed`.
4. **What are facts?** Data gathered from each host at the start (OS, network, hardware) for use in tasks.
5. **Push vs pull?** Ansible pushes from a control node; agents like Puppet pull.

## Done when

- [ ] I can draw the task flow from memory
- [ ] L1–L5 done; my first playbook shows `changed=0` on the second run

## Glossary

| Term | Meaning |
| --- | --- |
| **Agentless** | Nothing installed or running on managed nodes besides SSH and Python |
| **AnsiballZ** | The packaged module file Ansible copies to the node |
| **Check mode** | `--check`: report what would change, change nothing |
| **Diff mode** | `--diff`: show line changes to files |
| **Play recap** | The final per-host summary: ok, changed, unreachable, failed, skipped |
