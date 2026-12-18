# ANS-013 — Performance and design at scale: forks, strategies, fact caching, custom modules

> **In one sentence:** at a few thousand hosts, Ansible's speed depends on **how many hosts run at once, how many SSH round-trips each task costs and whether facts are gathered again every time**, and its maintainability depends on a clean project design, and sometimes on writing your own module.

**Level:** L5 · Expert / SME. **Builds on:** the whole track. **Next:** ANS-014 — GPU / AI fleet configuration.

---

## 1. Where the time goes

```mermaid
flowchart LR
    F["forks: how many hosts in parallel"] --> T["per task: SSH connect → copy module → run → return"]
    T --> FA["facts: gathered at every play start"]
    FA --> S["strategy: linear waits for the slowest host on each task"]
```

| Lever | Setting | Effect |
| --- | --- | --- |
| Parallelism | `forks = 50` (ansible.cfg) | Default is 5; raise it within control-node CPU/RAM limits |
| SSH reuse | `ssh_args = -o ControlMaster=auto -o ControlPersist=60s` (default on) | One TCP/SSH handshake per host, reused |
| Fewer round-trips | `pipelining = True` | Sends the module over the open SSH session instead of copying a file (needs `requiretty` off in sudoers) |
| Facts | `gather_facts: false` where unused; `gather_subset: [!all, network]` | Skip a slow step |
| Fact caching | `fact_caching = jsonfile` (or `redis`), `fact_caching_timeout = 86400`, `gathering = smart` | Gather once a day, reuse |
| Strategy | `strategy: free` | Each host runs ahead without waiting for others on every task |
| Async | `async: 3600` + `poll: 0`, then `async_status` | Start long jobs everywhere, check later |
| Fewer tasks | Pass lists to modules (`dnf: name=[…]`) | One transaction instead of many |

Measure with the profiling callbacks:

```ini
[defaults]
callbacks_enabled = ansible.posix.profile_tasks, ansible.posix.timer
```

## 2. Project design for many teams

```text
automation/
├── collections/requirements.yml      # pinned
├── inventories/{dev,test,prod}/      # each with group_vars/host_vars
├── playbooks/                        # thin: choose hosts, call roles
├── roles/                            # one job each, Molecule-tested
├── execution-environment.yml         # ANS-012
└── .ansible-lint, .github/workflows/
```

| Principle | Why |
| --- | --- |
| Thin playbooks, fat roles | Logic is testable and reusable |
| Data in inventory, not in playbooks | Same code for every environment |
| One source of truth for hosts | Dynamic inventory from CMDB/VMware/Satellite |
| Versioned collections and EEs | Reproducible runs |
| Everything through CI + AAP | Review, audit, no laptop runs on prod |

## 3. Writing a custom module

When no module exists and `command` would hide state, write one. A module is a Python program that reads JSON arguments and prints a JSON result.

```python
#!/usr/bin/python
# library/sysctl_check.py — report whether a kernel parameter has the wanted value
from ansible.module_utils.basic import AnsibleModule

def main():
    module = AnsibleModule(
        argument_spec=dict(name=dict(type="str", required=True),
                           value=dict(type="str", required=True)),
        supports_check_mode=True,
    )
    name, wanted = module.params["name"], module.params["value"]
    path = "/proc/sys/" + name.replace(".", "/")
    try:
        with open(path) as f:
            current = f.read().strip()
    except OSError as e:
        module.fail_json(msg=f"cannot read {path}: {e}")
    module.exit_json(changed=False, name=name, current=current, wanted=wanted, matches=(current == wanted))

if __name__ == "__main__":
    main()
```

```yaml
- name: vm.swappiness is 10
  sysctl_check: {name: vm.swappiness, value: "10"}
  register: s
- ansible.builtin.debug: {msg: "{{ s.current }} (matches={{ s.matches }})"}
```

Put it in `library/` next to the playbook (or in a collection's `plugins/modules/`). Rules: **idempotent**, **check mode**, `fail_json` with a clear `msg`, documentation block for `ansible-doc`. (For this exact job `ansible.posix.sysctl` already exists; the example shows the shape.)

## 4. Try it yourself

**L1.** Time a 10-task play on 3+ hosts with `profile_tasks`: default, then `forks=20`, `pipelining=True`, fact caching, `strategy: free`.
**L2.** Run a 2-minute `sleep` task on all hosts with `async`/`poll: 0` and collect results with `async_status`.
**L3.** Write `sysctl_check`; add check-mode support and a `DOCUMENTATION` string; view it with `ansible-doc -M library sysctl_check`.
**L4.** Restructure your repo into the layout above; prove `ansible-lint` and Molecule still pass.

## 5. Real production scenarios

**S1. A 2,000-host run took 4 hours** — forks 5, facts every play, no pipelining. Tuned: forks 100, fact cache, pipelining, `free` strategy where order doesn't matter.

**S2. Control node ran out of memory** — forks too high for its RAM; size the controller or use AAP execution nodes (mesh) close to the hosts.

**S3. A 600-line playbook with copied blocks for each environment** — data into inventory, logic into roles.

## 6. Interview questions

1. **How do you speed up Ansible on thousands of hosts?** Forks, pipelining, SSH ControlPersist, fact caching/gather_subset, free strategy, async, fewer tasks.
2. **What does pipelining do?** Runs the module over the existing SSH session without copying a file.
3. **When would you write a module?** When no module exists and state must be checked properly; Python with AnsibleModule.
4. **linear vs free strategy?** Wait for all hosts per task vs each host proceeds on its own.

## Done when

- [ ] L1 shows a measured speed-up, recorded in the repo
- [ ] Custom module works with check mode and docs
