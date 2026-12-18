# ANS-011 — OpenShift day-2 with `kubernetes.core` and `redhat.openshift`

> **In one sentence:** the same Ansible that configures RHEL can apply OpenShift objects through the **API** (not `oc` in a shell), idempotently, from templates and variables, so "onboard a new team" becomes one vars file and one playbook run instead of twenty `oc` commands.

**Level:** L4 · Platform. **Builds on:** [ANS-004](ANS-004-variables-precedence-templates.md), [ANS-006](ANS-006-roles-collections-galaxy.md). **Bash version:** [BASH-013](../../01-bash/track/BASH-013-bash-for-openshift.md). **Related:** [daily lab day-005 namespace onboarding check](../../daily-labs/day-005-namespace-onboarding-check/README.md).

---

## 1. The idea in plain words

`oc apply -f` sends YAML to the API server. The `kubernetes.core.k8s` module does the same thing from Ansible, with **check mode, diff, loops, templates and vault** on top, and reports `changed` only when the object really changed.

```mermaid
flowchart LR
    V["team vars file<br/>(name, quota, admins)"] --> P["playbook + role ocp_onboarding"]
    P --> T["Jinja2 templates → object YAML"]
    T --> K["kubernetes.core.k8s<br/>(Python kubernetes client)"]
    K -- "HTTPS + token" --> API["OpenShift API server"]
    API --> O["Project, ResourceQuota, LimitRange,<br/>RoleBindings, NetworkPolicies"]
```

## 2. Setup

```bash
pip install --user kubernetes          # Python client the modules use, on the control node
ansible-galaxy collection install kubernetes.core redhat.openshift
oc login …                              # or a ServiceAccount token in a kubeconfig file
```

Tasks run on **localhost** (the control node talks to the API); no SSH to cluster nodes.

```yaml
- hosts: localhost
  gather_facts: false
  module_defaults:
    group/kubernetes.core.k8s:
      kubeconfig: "{{ lookup('env','KUBECONFIG') | default(omit, true) }}"
```

## 3. The modules

| Module | Use |
| --- | --- |
| `kubernetes.core.k8s` | Create/update/delete any object (inline `definition`, `src` file or `template`) |
| `kubernetes.core.k8s_info` | Read objects (like `oc get -o json`) |
| `kubernetes.core.k8s_json_patch` | Precise JSON patches |
| `kubernetes.core.k8s_drain` | Cordon, drain, uncordon a node |
| `kubernetes.core.helm` | Install/upgrade Helm releases |
| `redhat.openshift.openshift_auth` | Log in with username/password, get a token |
| `redhat.openshift.openshift_route` | Create Routes from Services |

## 4. Namespace onboarding as code

```yaml
# teams/payments.yml
team: payments
project: payments-dev
quota: {cpu: "8", memory: 32Gi, pods: "50"}
limits: {default_cpu: 500m, default_memory: 512Mi}
admins: [alice, bob]
viewers_group: payments-readonly
```

```yaml
# roles/ocp_onboarding/tasks/main.yml
- name: Does the project exist?
  kubernetes.core.k8s_info:
    api_version: v1
    kind: Namespace
    name: "{{ project }}"
  register: ns

- name: Create the project (applies the cluster's project template)
  ansible.builtin.command: oc new-project {{ project }} --skip-config-write
  when: ns.resources | length == 0
  changed_when: true

- name: Quota, limits, RBAC and default-deny network policy
  kubernetes.core.k8s:
    state: present
    namespace: "{{ project }}"
    template: "{{ item }}"
  loop:
    - resourcequota.yml.j2
    - limitrange.yml.j2
    - rolebindings.yml.j2
    - networkpolicy-default-deny.yml.j2

- name: Verify the quota is in place
  kubernetes.core.k8s_info:
    kind: ResourceQuota
    namespace: "{{ project }}"
  register: rq
  failed_when: rq.resources | length == 0
```

```jinja
{# templates/resourcequota.yml.j2 #}
apiVersion: v1
kind: ResourceQuota
metadata:
  name: {{ team }}-quota
spec:
  hard:
    requests.cpu: "{{ quota.cpu }}"
    requests.memory: "{{ quota.memory }}"
    pods: "{{ quota.pods }}"
```

```bash
ansible-playbook onboard.yml -e @teams/payments.yml --check --diff
ansible-playbook onboard.yml -e @teams/payments.yml
```

Projects are the one step here that uses `oc`: a new project goes through a *project request*, which applies the cluster's project template, so the play checks first and only then runs `oc new-project`. Everything else goes through the API modules. On plain Kubernetes, create a `Namespace` with `k8s` instead.

### Day-2: drain a node with Ansible

```yaml
- kubernetes.core.k8s_drain:
    name: worker-03
    state: drain
    delete_options: {ignore_daemonsets: true, delete_emptydir_data: true, wait_timeout: 300}
```

## 5. Try it yourself

On your own project of the training cluster (needs rights to create projects/RBAC in it):

**L1.** Install the collections and the Python client; read your project with `k8s_info`.
**L2.** Create a ConfigMap with `k8s`; run twice (`changed` then `ok`); change one value with `--check --diff`.
**L3.** Build the onboarding role for one team file; run it twice; delete the quota by hand and run again (drift fixed?).
**L4.** Add a second team file; onboard both with a loop over files.
**L5.** Write a read-only "health" play with `k8s_info`: ClusterOperators with `Degraded=True`, nodes not Ready (compare with BASH-013).

## 6. Real production scenarios

**S1. Every team's project set up slightly differently** — one role + one vars file per team, in Git; GitOps or AAP runs it.

**S2. `shell: oc apply` always reports changed** — use `kubernetes.core.k8s`: real change detection, check mode, diff.

**S3. Playbook ran with a personal admin token from someone's laptop** — run from AAP or CI with a dedicated ServiceAccount whose RBAC covers only onboarding.

**S4. Ansible or Argo CD?** Argo CD keeps cluster state in sync continuously from Git; Ansible is great for **orchestration** (ordered steps across cluster + VMs + external systems like DNS, LB, ticketing). Many teams use both.

## 7. Interview questions

1. **How do you manage OpenShift objects from Ansible?** `kubernetes.core.k8s` / `k8s_info` against the API from localhost.
2. **Why not `shell: oc apply`?** No idempotency signal, no check/diff.
3. **Ansible vs GitOps for OpenShift config?** Continuous reconciliation vs ordered orchestration; often combined.
4. **Where does authentication come from?** kubeconfig or a token; in production a ServiceAccount via AAP credentials.

## Done when

- [ ] Onboarding role works for 2 teams, idempotent, with check/diff
- [ ] Read-only health play matches BASH-013's output
