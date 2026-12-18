# ANS-009 — Quality: `ansible-lint`, Molecule tests and CI

> **In one sentence:** `ansible-lint` enforces good practice (FQCNs, no bare `shell`, names on tasks), Molecule spins up a throwaway machine to **converge** a role, run it **again to prove idempotency**, and **verify** the result, and CI runs both on every change.

**Level:** L3. **Builds on:** [ANS-006](ANS-006-roles-collections-galaxy.md). **Bash equivalent:** [BASH-012](../../01-bash/track/BASH-012-shellcheck-bats-ci.md). **Next:** ANS-010 — RHEL patching at scale.

---

## 1. ansible-lint

```bash
pip install --user ansible-lint
ansible-lint                         # lints the project
ansible-lint roles/chrony
ansible-lint --profile production    # strictest profile
```

Common rules:

| Rule | Means |
| --- | --- |
| `fqcn` | Use `ansible.builtin.copy`, not `copy` |
| `name[missing]` | Every task needs a name |
| `no-changed-when` | `command`/`shell` without `changed_when` |
| `risky-shell-pipe` | `shell` with a pipe but no `set -o pipefail` |
| `yaml[truthy]` | Use `true/false`, not `yes/no` |
| `no-free-form` | `module: key=value` strings → YAML dicts |
| `var-naming` | snake_case, role-prefixed variables |

Configure once in `.ansible-lint` (profile, skipped rules with reasons).

## 2. Molecule: test a role on a real (throwaway) system

```bash
pip install --user molecule molecule-plugins[podman]
cd roles/chrony && molecule init scenario --driver-name podman
```

```yaml
# roles/chrony/molecule/default/molecule.yml
driver: {name: podman}
platforms:
  - name: rhel9
    image: registry.access.redhat.com/ubi9/ubi-init     # systemd-capable image
    command: /usr/sbin/init
    privileged: true
provisioner: {name: ansible}
verifier: {name: ansible}
```

```yaml
# roles/chrony/molecule/default/verify.yml
- hosts: all
  tasks:
    - name: chrony.conf lists the servers
      ansible.builtin.command: grep -c '^server ' /etc/chrony.conf
      register: c
      changed_when: false
      failed_when: c.stdout | int < 1
```

```mermaid
flowchart LR
    C["create<br/>(container)"] --> V["converge<br/>(run role)"]
    V --> I["idempotence<br/>(run again: changed must be 0)"]
    I --> F["verify<br/>(checks)"]
    F --> D["destroy"]
```

```bash
molecule test        # full sequence
molecule converge    # just run it while developing
molecule login       # shell into the test container
```

The **idempotence** step is the most valuable: it fails the test if the second run reports any change.

## 3. CI

```yaml
  ansible:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: pip install ansible-core ansible-lint
      - run: ansible-galaxy collection install -r 02-ansible/collections/requirements.yml
      - run: ansible-lint 02-ansible/
      - run: ansible-playbook 02-ansible/site.yml --syntax-check -i 02-ansible/inventories/lab/hosts.yml
```

Add Molecule in CI when the role is stable (GitHub runners have podman/docker).

## 4. Try it yourself

**L1.** Run `ansible-lint` on everything from ANS-003 to ANS-008; fix all findings; note rules in `notes/GOTCHAS.md`.
**L2.** Add Molecule to the chrony role; run `molecule test`.
**L3.** Break idempotency on purpose (a `shell: echo x >> file`) and watch the idempotence step fail.
**L4.** Add a `verify.yml` check that chronyd is enabled.
**L5.** Add the lint job to CI.

## 5. Real production scenarios

**S1. A role "worked on my machine" but failed on RHEL 8 hosts** — add an RHEL 8 platform to Molecule.

**S2. Reviews keep catching the same style problems** — `ansible-lint` in CI with a shared profile.

**S3. A role changed something every night in AAP** — non-idempotent task; Molecule's idempotence check catches it before merge.

## 6. Interview questions

1. **How do you test Ansible roles?** Molecule: create, converge, idempotence, verify, destroy; plus ansible-lint.
2. **Why the idempotence step?** Proves a 2nd run changes nothing.
3. **What does ansible-lint check?** Best practices: FQCN, names, shell usage, YAML style, risky patterns.

## Done when

- [ ] chrony role passes `molecule test` and `ansible-lint --profile production`
