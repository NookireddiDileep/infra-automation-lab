# ANS-010 — RHEL patching at scale: pre-check → update → reboot → post-check → report

> **In one sentence:** this is my day job turned into a role: check every host is safe to patch, update in controlled batches, reboot only when needed, prove the host is healthy afterwards, and produce a report for the change record, with the same result whether it's 4 hosts or 400.

**Level:** L3 · Production capstone. **Builds on:** [ANS-006](ANS-006-roles-collections-galaxy.md)–[ANS-009](ANS-009-ansible-lint-molecule-ci.md). **Bash version:** [BASH-014](../../01-bash/track/BASH-014-fleet-operations.md) section 5.

---

## 1. The flow

```mermaid
flowchart TB
    P["pre_check<br/>disk /var /boot, repos, no running dnf,<br/>services OK, snapshot/backup hook"] -->|pass| M["maintenance on<br/>(monitoring silence, LB drain)"]
    P -->|fail| R1["skip host, report reason"]
    M --> U["update<br/>dnf security / full / pinned errata"]
    U --> N{"needs-restarting -r?"}
    N -- reboot needed --> RB["reboot (timeout 15 min)"]
    N -- no --> PC
    RB --> PC["post_check<br/>kernel, failed units, app health, time sync"]
    PC --> M2["maintenance off"]
    M2 --> RP["report: CSV/Markdown per host"]
```

## 2. Role layout

```text
roles/rhel_patching/
├── defaults/main.yml
├── tasks/{main.yml, pre_check.yml, update.yml, reboot.yml, post_check.yml, report.yml}
├── templates/report.md.j2
└── molecule/default/
```

```yaml
# defaults/main.yml
patching_mode: security          # security | all | errata
patching_errata: []              # e.g. ["RHSA-2026:1234"] when mode=errata
patching_min_free_var_mb: 2048
patching_min_free_boot_mb: 300
patching_reboot: auto            # auto | always | never
patching_reboot_timeout: 900
patching_services_must_run: []   # e.g. [httpd, chronyd]
patching_health_url: ""          # optional HTTP health check after
patching_report_dir: "./reports"
```

## 3. The key tasks

```yaml
# pre_check.yml
- name: Free space on /var and /boot is enough
  ansible.builtin.assert:
    that:
      - (ansible_facts.mounts | selectattr('mount','equalto','/var') | map(attribute='size_available') | first | default(10**12)) > patching_min_free_var_mb * 1024 * 1024
      - (ansible_facts.mounts | selectattr('mount','equalto','/boot') | map(attribute='size_available') | first | default(10**12)) > patching_min_free_boot_mb * 1024 * 1024
    fail_msg: "Not enough free space for patching"

- name: Repos respond
  ansible.builtin.command: dnf -q makecache --timer
  changed_when: false

- name: Required services are running before we start
  ansible.builtin.service_facts:
- ansible.builtin.assert:
    that: "ansible_facts.services[item + '.service'].state == 'running'"
  loop: "{{ patching_services_must_run }}"
```

```yaml
# update.yml
- name: Security updates
  ansible.builtin.dnf: {name: "*", state: latest, security: true}
  when: patching_mode == 'security'
  register: patch_result

- name: All updates
  ansible.builtin.dnf: {name: "*", state: latest}
  when: patching_mode == 'all'
  register: patch_result_all
```

```yaml
# reboot.yml
- name: Does the host need a reboot?
  ansible.builtin.command: needs-restarting -r
  register: nr
  changed_when: false
  failed_when: nr.rc not in [0, 1]        # 0 = no reboot, 1 = reboot needed

- name: Reboot
  ansible.builtin.reboot: {reboot_timeout: "{{ patching_reboot_timeout }}"}
  when: patching_reboot == 'always' or (patching_reboot == 'auto' and nr.rc == 1)
```

```yaml
# post_check.yml
- name: Refresh facts (new kernel)
  ansible.builtin.setup: {filter: ansible_kernel}
- name: No failed units
  ansible.builtin.command: systemctl --failed --no-legend
  register: failed_units
  changed_when: false
  failed_when: failed_units.stdout | length > 0
```

The playbook wraps the role with `serial`, `max_fail_percentage` and block/rescue/always from ANS-008:

```yaml
- name: Monthly RHEL patching
  hosts: "{{ target | default('patch_wave1') }}"
  become: true
  serial: [1, "20%", "50%"]
  max_fail_percentage: 10
  roles: [rhel_patching]
```

`needs-restarting` comes from `dnf-utils` / `yum-utils` (RHEL 8/9).

## 4. Try it yourself

**L1.** Build the role skeleton and `pre_check.yml`; run it alone (`--tags pre_check`) on 2–3 VMs.
**L2.** Make `/var` look full (`fallocate -l` a big file on a small VM disk) and watch the assert stop that host only.
**L3.** Run the update with `--check`, then for real on lab VMs; check `needs-restarting -r` results.
**L4.** Write `report.yml` that templates one Markdown table row per host (host, kernel before/after, updates count, rebooted, result) using `delegate_to: localhost` and `run_once` to assemble the file.
**L5.** Add Molecule with a UBI9 container (reboot can't be tested in a container: skip it with a variable).

## 5. Real production scenarios

**S1. Patching filled `/boot` and the host didn't boot** — the pre-check on `/boot` free space (and `installonly_limit` in `dnf.conf`).

**S2. Half the fleet rebooted although nothing needed it** — reboot unconditionally. Use `needs-restarting -r`.

**S3. The change record needed proof of what changed** — the report task produces it automatically.

**S4. A host came back from reboot with a failed service** — post-check `systemctl --failed` and app health, inside block/rescue so the host is flagged.

## 6. Interview questions

1. **Describe automated patching of N hosts.** Pre-checks, batches with canary and failure threshold, update, conditional reboot, post-checks, report.
2. **How do you decide whether to reboot?** `needs-restarting -r` (exit 1 = reboot needed).
3. **How do you avoid patching everything at once?** `serial` with growing batches and `max_fail_percentage`.

## Done when

- [ ] The role patches lab VMs end to end and produces a report
- [ ] Capstone write-up in `capstones/` using the project template: "Automated monthly RHEL patching for N hosts"
