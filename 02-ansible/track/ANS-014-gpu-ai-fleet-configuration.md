# ANS-014 — GPU / AI fleet configuration: node prep, drivers and validation

> **In one sentence:** for GPU **servers** (bare-metal RHEL, HPC/Slurm nodes, or OpenShift nodes before the GPU Operator takes over), Ansible prepares the OS consistently: kernel and repos pinned, driver and toolkit installed, persistence and monitoring on, and a validation step that proves every GPU works before the node goes into service.

**Level:** L5 · layer 6 of my stack (AI infrastructure). **Builds on:** [ANS-010](ANS-010-rhel-patching-at-scale.md), [ANS-013](ANS-013-performance-design-at-scale.md). **Bash checks:** [BASH-016](../../01-bash/track/BASH-016-gpu-ai-node-scripting.md).
**Theory:** NVIDIA GPU Operator in core-engineering CE-008 ([openshift-lab-records](https://github.com/NookireddiDileep/openshift-lab-records/blob/main/core-engineering/CE-008-operators-from-scratch.md)).

---

## 1. Which tool owns the GPU stack?

| Where the GPU node lives | Who installs driver + toolkit | Ansible's job |
| --- | --- | --- |
| **OpenShift / Kubernetes** | The **NVIDIA GPU Operator** (driver containers, device plugin) | Day-0/1 only: BIOS/firmware checks, NFD/GPU Operator install via `kubernetes.core` (ANS-011), validation |
| **Bare-metal RHEL** (inference servers, workstations) | Ansible, from NVIDIA's repos | Everything: repos, driver, toolkit, persistence, DCGM, validation |
| **HPC cluster (Slurm)** | Ansible (or the cluster manager, e.g. NVIDIA Base Command Manager) | Node images/config, Slurm `gres.conf`, validation |

Never manage the driver **both** ways on the same node.

## 2. Bare-metal RHEL GPU node: the flow

```mermaid
flowchart TB
    PRE["pre-check: lspci shows NVIDIA,<br/>Secure Boot state, kernel version pinned"] --> REPO["repos: CUDA repo for RHEL 9,<br/>EPEL if needed"]
    REPO --> KD["kernel-devel/headers = running kernel<br/>(versionlock kernel)"]
    KD --> DRV["driver (module stream / packages)"]
    DRV --> RB["reboot if the driver was installed or updated"]
    RB --> SVC["nvidia-persistenced on,<br/>DCGM + exporter on"]
    SVC --> TK["nvidia-container-toolkit<br/>(if containers run here)"]
    TK --> VAL["validate: nvidia-smi count = expected,<br/>no ECC errors, test container"]
    VAL --> TAG["report / mark node ready"]
```

Key tasks (illustrative; follow NVIDIA's current install guide for exact repo URLs and package names for your RHEL and driver versions):

```yaml
- name: GPUs are visible on the PCI bus
  ansible.builtin.shell: set -o pipefail && lspci -nn | grep -c '\[10de:'
  register: pci_gpus
  changed_when: false
  failed_when: pci_gpus.stdout | int < gpu_expected_count

- name: Kernel packages are locked to the tested version
  community.general.yum_versionlock:
    state: present
    name: [kernel, kernel-core, kernel-modules, kernel-devel]

- name: Headers match the running kernel
  ansible.builtin.dnf:
    name: "kernel-devel-{{ ansible_facts['kernel'] }}"
    state: present

- name: NVIDIA driver installed
  ansible.builtin.dnf:
    name: "{{ nvidia_driver_packages }}"
    state: present
  register: drv
  notify: Reboot for driver

- name: Persistence daemon running
  ansible.builtin.service: {name: nvidia-persistenced, state: started, enabled: true}

- name: Validate GPU count and health
  ansible.builtin.command: nvidia-smi --query-gpu=index,ecc.errors.uncorrected.volatile.total --format=csv,noheader,nounits
  register: smi
  changed_when: false
  failed_when: >
    smi.rc != 0 or
    (smi.stdout_lines | length) != gpu_expected_count
```

Variables (`nvidia_driver_packages`, `gpu_expected_count`) live in `group_vars/gpu_<model>.yml`, so an A100 group and an L40S group differ only in data.

## 3. OpenShift GPU nodes with Ansible

```yaml
- name: NFD and GPU Operator subscriptions
  kubernetes.core.k8s:
    state: present
    src: "{{ item }}"
  loop: [nfd-namespace-og-sub.yml, gpu-operator-namespace-og-sub.yml]

- name: Wait for the GPU Operator CSV to succeed
  kubernetes.core.k8s_info:
    kind: ClusterServiceVersion
    namespace: nvidia-gpu-operator
  register: csvs
  until: csvs.resources | selectattr('status.phase','defined') | selectattr('status.phase','equalto','Succeeded') | list | length > 0
  retries: 30
  delay: 20

- name: ClusterPolicy
  kubernetes.core.k8s: {state: present, src: clusterpolicy.yml}

- name: Every GPU node advertises its GPUs
  kubernetes.core.k8s_info:
    kind: Node
    label_selectors: ["feature.node.kubernetes.io/pci-10de.present=true"]
  register: gpu_nodes
  until: gpu_nodes.resources | rejectattr('status.allocatable', 'contains', 'nvidia.com/gpu') | list | length == 0
  retries: 30
  delay: 30
```

The subscription files follow the OLM pattern from CE-008 (OperatorGroup + Subscription).

## 4. Try it yourself

No GPU needed for L1–L3; a cloud GPU VM for an hour covers L4.

**L1.** Write the role structure `gpu_node` with `pre_check`, `driver`, `services`, `validate` task files and group_vars for two GPU models.
**L2.** Make `validate.yml` parse a **saved** `nvidia-smi` CSV (use `slurp`/`lookup('file')`) so you can test it anywhere; fail on wrong count or ECC errors.
**L3.** Write the OpenShift part as a playbook with `--check`; read the OLM objects it would create.
**L4.** On a GPU VM: run the bare-metal role end to end; record driver version, `nvidia-smi` output and timings.

## 5. Real production scenarios

**S1. After a kernel update, GPUs disappeared on half the nodes** — driver built for the old kernel. Version-lock the kernel; update kernel + driver together in a tested change (ANS-010 flow).

**S2. Nodes went into service with one dead GPU** — no validation gate. Fail the run when the GPU count or health check doesn't match.

**S3. Driver installed by Ansible on an OpenShift node fought with the GPU Operator** — one owner per node: on OpenShift, the operator.

## 6. Interview questions

1. **How do you prepare GPU nodes consistently?** Pinned kernel, matching headers, driver/toolkit, persistence + DCGM, validation gate, all in a role with per-model group_vars.
2. **Who manages GPU drivers on OpenShift?** The NVIDIA GPU Operator; Ansible installs and validates it.
3. **What breaks GPUs after patching?** Kernel/driver mismatch; lock and update together.

## Done when

- [ ] Role skeleton + offline validation (L1–L2) done
- [ ] L4 on a GPU VM, results recorded
