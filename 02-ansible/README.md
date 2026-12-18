# 02 · Ansible — from layman to expert

Same format as the [Bash track](../01-bash/README.md): one article per topic, theory + labs + real scenarios, levels L0–L5.

| ID | Level | Article |
|---|---|---|
| [ANS-001](track/ANS-001-what-ansible-is-and-how-a-task-runs.md) | L0 | What Ansible is and how a task runs (SSH, Python on the target, modules, idempotency) |
| [ANS-002](track/ANS-002-inventory-adhoc-connections.md) | L0 | Inventory, ad-hoc commands and connection troubleshooting |
| [ANS-003](track/ANS-003-playbooks-modules-facts-check.md) | L1 | Playbooks, modules vs `shell`, facts, `--check --diff` |
| [ANS-004](track/ANS-004-variables-precedence-templates.md) | L1 | Variables and precedence, Jinja2 templates |
| [ANS-005](track/ANS-005-loops-conditionals-handlers-tags.md) | L1 | Loops, conditionals, handlers, tags |
| [ANS-006](track/ANS-006-roles-collections-galaxy.md) | L2 | Roles, collections, `ansible-galaxy` |
| [ANS-007](track/ANS-007-ansible-vault.md) | L2 | Secrets with `ansible-vault` |
| [ANS-008](track/ANS-008-error-handling-rolling-changes.md) | L3 | Error handling and rolling changes: `block`/`rescue`, `serial`, `max_fail_percentage`, `delegate_to` |
| [ANS-009](track/ANS-009-ansible-lint-molecule-ci.md) | L3 | Quality: `ansible-lint`, Molecule tests, CI |
| [ANS-010](track/ANS-010-rhel-patching-at-scale.md) | L3 | RHEL patching at scale: pre-check → update → reboot → post-check → report |
| [ANS-011](track/ANS-011-openshift-day2-kubernetes-core.md) | L4 | OpenShift day-2 with `kubernetes.core` / `redhat.openshift`: namespace onboarding as code |
| [ANS-012](track/ANS-012-aap-and-event-driven-ansible.md) | L4 | Ansible Automation Platform (AAP) and Event-Driven Ansible |
| [ANS-013](track/ANS-013-performance-design-at-scale.md) | L5 | Performance and design at scale: forks, strategies, fact caching, custom modules |
| [ANS-014](track/ANS-014-gpu-ai-fleet-configuration.md) | L5 | GPU / AI fleet configuration (drivers, node prep, validation) |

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
