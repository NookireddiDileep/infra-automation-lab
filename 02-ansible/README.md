# 02 · Ansible — from layman to expert (planned)

Same format as the [Bash track](../01-bash/README.md): one article per topic, theory + labs + real scenarios, levels L0–L5.

| ID | Level | Article |
|---|---|---|
| ANS-001 | L0 | What Ansible is and how a task runs (SSH, Python on the target, modules, idempotency) |
| ANS-002 | L0 | Inventory, ad-hoc commands and connection troubleshooting |
| ANS-003 | L1 | Playbooks, modules vs `shell`, facts, `--check --diff` |
| ANS-004 | L1 | Variables and precedence, Jinja2 templates |
| ANS-005 | L1 | Loops, conditionals, handlers, tags |
| ANS-006 | L2 | Roles, collections, `ansible-galaxy` |
| ANS-007 | L2 | Secrets with `ansible-vault` |
| ANS-008 | L3 | Error handling and rolling changes: `block`/`rescue`, `serial`, `max_fail_percentage`, `delegate_to` |
| ANS-009 | L3 | Quality: `ansible-lint`, Molecule tests, CI |
| ANS-010 | L3 | RHEL patching at scale: pre-check → update → reboot → post-check → report |
| ANS-011 | L4 | OpenShift day-2 with `kubernetes.core` / `redhat.openshift`: namespace onboarding as code |
| ANS-012 | L4 | Ansible Automation Platform (AAP) and Event-Driven Ansible |
| ANS-013 | L5 | Performance and design at scale: forks, strategies, fact caching, custom modules |
| ANS-014 | L5 | GPU / AI fleet configuration (drivers, node prep, validation) |

## Code layout

Planned layout:
```
02-ansible/
├── ansible.cfg
├── inventories/lab/hosts.yml
├── playbooks/      baseline.yml · patching.yml · ocp-onboarding.yml
└── roles/          rhel_patching/ · ocp_onboarding/
```
Lab target: RHEL VMs (GCP lab) + the OpenShift training cluster. Plan and exit criteria: [../ROADMAP.md](../ROADMAP.md#phase-2--ansible-4-weeks-30-nov--26-dec-2026).
