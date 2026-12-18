# ANS-006 — Roles, collections and `ansible-galaxy`

> **In one sentence:** a **role** packages tasks, handlers, templates and defaults for one job (like "rhel_patching") so any playbook can reuse it, and a **collection** packages roles, modules and plugins for distribution, which is how Red Hat, NetApp, Kubernetes and others ship their Ansible content.

**Level:** L2. **Builds on:** [ANS-003](ANS-003-playbooks-modules-facts-check.md)–[ANS-005](ANS-005-loops-conditionals-handlers-tags.md). **Next:** ANS-007 — ansible-vault.

---

## 1. The idea in plain words

A playbook full of tasks is a **long recipe**. A role is a **ready-made sauce**: you add `chrony` to any dish without copying the steps. A collection is the **whole spice brand**: many sauces plus special tools (modules), installed together.

## 2. Role layout

```text
roles/chrony/
├── defaults/main.yml      # overridable settings (ntp_servers: [...])
├── vars/main.yml          # internal constants
├── tasks/main.yml         # entry point (can include other task files)
├── handlers/main.yml
├── templates/chrony.conf.j2
├── files/                 # static files for copy
├── meta/main.yml          # author, platforms, dependencies
└── README.md              # what it does, variables, example
```

```bash
ansible-galaxy role init roles/chrony    # creates the skeleton
```

Using roles:

```yaml
- hosts: rhel9
  become: true
  roles:
    - role: chrony
      vars: {ntp_servers: [ntp1.example.com]}

# or dynamically inside tasks
  tasks:
    - ansible.builtin.import_role: {name: chrony}     # static: parsed at start; tags/when apply to every task
    - ansible.builtin.include_role: {name: chrony}    # dynamic: decided at run time; can loop
```

**import vs include:** `import_*` is static (resolved when the playbook loads; `--list-tasks` shows them); `include_*` is dynamic (resolved during the run; can use loops and runtime variables).

## 3. Collections

```text
namespace.collection        examples
ansible.builtin             the core modules
ansible.posix               firewalld, mount, selinux, sysctl
community.general           hundreds of community modules
kubernetes.core             k8s, helm, k8s_info (Kubernetes/OpenShift)
redhat.openshift            OpenShift-specific modules (routes, login)
redhat.rhel_system_roles    Red Hat's supported roles: timesync, selinux, firewall, storage…
```

```yaml
# collections/requirements.yml
collections:
  - name: ansible.posix
  - name: kubernetes.core
    version: ">=3.0.0"
roles:
  - name: geerlingguy.firewall
```

```bash
ansible-galaxy collection install -r collections/requirements.yml -p ./collections
ansible-galaxy collection list
ansible-doc kubernetes.core.k8s
```

Pin versions in `requirements.yml` so lab and prod run the same code. On RHEL with AAP, **certified collections** come from Red Hat Automation Hub; **RHEL System Roles** (`rhel-system-roles` package) give supported roles for timesync, SELinux, firewall, storage, network and more: check them before writing your own.

## 4. A good role

| Quality | How |
| --- | --- |
| Works with defaults alone | Sensible `defaults/main.yml` |
| Idempotent | `changed=0` on the 2nd run |
| Check-mode safe | Modules, not `shell` |
| Documented | README: purpose, variables table, example, supported OS |
| Tested | Molecule (ANS-009) |
| One job | `chrony` role doesn't also harden SSH |

## 5. Try it yourself

**L1.** `ansible-galaxy role init roles/chrony`; move the chrony tasks, template and handler from ANS-004/005 into it; call it from `site.yml`.
**L2.** Override `ntp_servers` at play level and in group_vars; confirm precedence.
**L3.** Install `ansible.posix` and `kubernetes.core` from a `requirements.yml`; list them.
**L4.** Install `rhel-system-roles` (RHEL) and use `rhel-system-roles.timesync` instead of your own role; compare.
**L5.** Use `include_role` in a loop over two configurations; then try the same with `import_role` and read the error.

## 6. Real production scenarios

**S1. Five teams have five slightly different NTP playbooks** — one role with defaults, overridden per environment.

**S2. A collection upgrade broke playbooks overnight** — unpinned versions. Pin in `requirements.yml`; upgrade deliberately.

**S3. Reinventing what Red Hat supports** — check RHEL System Roles first (timesync, selinux, firewall, storage, network, kdump…).

## 7. Interview questions

1. **What's in a role?** defaults, vars, tasks, handlers, templates, files, meta.
2. **Role vs collection?** Reusable task bundle vs distributable package of roles, modules and plugins.
3. **`import_role` vs `include_role`?** Static at parse time vs dynamic at run time.
4. **How do you pin dependencies?** `requirements.yml` with versions.
5. **What are RHEL System Roles?** Red Hat-supported roles for common RHEL configuration.

## Done when

- [ ] My chrony role passes a 2nd run with `changed=0`, has a README with a variables table
- [ ] L1–L5 done
