# ANS-012 — Ansible Automation Platform (AAP) and Event-Driven Ansible

> **In one sentence:** AAP turns playbooks from "something an engineer runs from a laptop" into a **company service**: central credentials, RBAC, schedules, approvals, audit logs and a web/API front door, and Event-Driven Ansible adds **"when this alert fires, run that playbook"**.

**Level:** L4 · Platform. **Builds on:** the whole track. **Next:** ANS-013 — performance and design at scale.

---

## 1. The idea in plain words

Your playbooks are **power tools**. Running them from your laptop is like keeping power tools in your car: it works, but nobody else can use them safely, there's no record of who used what, and the keys (passwords) are in your glovebox. AAP is the **workshop**: tools on the wall, a sign-out sheet, keys in a locked cabinet, and rules about who may use which tool.

## 2. The pieces (AAP 2.x)

| Component | What it does |
| --- | --- |
| **Automation controller** (formerly Ansible Tower) | Web UI + REST API: runs job templates, schedules, RBAC, logs |
| **Automation hub / private hub** | Certified and your own collections and execution environments |
| **Execution environment (EE)** | A container image with ansible-core, Python and collections: the same runtime everywhere |
| **Event-Driven Ansible (EDA) controller** | Listens to event sources and runs actions from **rulebooks** |
| **Platform gateway** (2.5+) | One login and UI for all components |

### Controller objects

```mermaid
flowchart LR
    PR["Project<br/>(Git repo)"] --> JT["Job template<br/>playbook + inventory + credentials + EE + vars"]
    INV["Inventory<br/>(static or dynamic source)"] --> JT
    CR["Credentials<br/>(SSH key, vault pw, OpenShift token)"] --> JT
    JT --> WF["Workflow template<br/>(pre-check → approval → patch → report)"]
    S["Schedule / API call / EDA"] --> WF
    RB["RBAC: who can execute / edit"] -.-> JT
```

| Object | Purpose |
| --- | --- |
| **Project** | Git repo with playbooks; synced on each run |
| **Inventory** | Hosts; sources can be VMware, Satellite, cloud, OpenShift |
| **Credential** | Secrets injected at run time; users can *use* them without *seeing* them |
| **Job template** | A runnable button: playbook + inventory + credentials + EE + extra vars + survey |
| **Survey** | A small form asking for variables (which host group, which errata) |
| **Workflow** | Chain templates with success/failure paths and **approval nodes** |
| **Schedule** | Run on a calendar |
| **Notification** | Email, Slack, webhook on start, success, failure |

## 3. Execution environments

```yaml
# execution-environment.yml (ansible-builder)
version: 3
images:
  base_image: {name: registry.redhat.io/ansible-automation-platform-25/ee-minimal-rhel9:latest}
dependencies:
  galaxy: requirements.yml
  python: requirements.txt      # e.g. kubernetes
  system: bindep.txt
```

```bash
ansible-builder build -t quay.io/<org>/ee-ocp:1.0
ansible-navigator run site.yml --eei quay.io/<org>/ee-ocp:1.0    # run locally exactly as AAP will
```

EEs end "works on my laptop": the controller runs your playbook in the same image you tested.

## 4. Event-Driven Ansible

```yaml
# rulebooks/disk-full.yml
- name: React to disk alerts
  hosts: all
  sources:
    - ansible.eda.alertmanager:
        host: 0.0.0.0
        port: 5000
  rules:
    - name: Clean journal when /var is above 90%
      condition: event.alert.labels.alertname == "NodeFilesystemAlmostFull" and event.alert.labels.mountpoint == "/var"
      action:
        run_job_template:
          name: "var-cleanup"
          organization: "Ops"
          job_args:
            extra_vars: {target: "{{ event.alert.labels.instance }}"}
```

Sources include Alertmanager, webhooks, Kafka and others. Start with **safe, reversible** actions (collect diagnostics, open a ticket, clean caches); keep risky ones behind an approval.

## 5. Try it yourself

AAP needs a subscription; use a Red Hat Developer subscription, a trial, or the upstream **AWX** on a small Kubernetes cluster for practice.

**L1.** Install `ansible-navigator` and `ansible-builder`; run your chrony playbook inside a supported EE locally.
**L2.** Build an EE with `kubernetes.core` + the Python `kubernetes` client; run the ANS-011 onboarding play with it.
**L3.** In AWX/AAP: project from your Git repo, inventory, machine credential, job template with a survey for `target`.
**L4.** Build a workflow: pre-check → approval → patch → report (ANS-010).
**L5.** Run `ansible-rulebook` locally with the webhook source and a rule that prints the event; `curl` a test event at it.

## 6. Real production scenarios

**S1. Root passwords shared in a team spreadsheet for patching** — AAP credentials: engineers launch jobs without seeing the secrets.

**S2. "Who ran this against prod last night?"** — controller job history with user, inventory, vars and full output.

**S3. A playbook failed in AAP but worked locally** — different collections or Python libs. Build and test with the same EE via `ansible-navigator`.

**S4. Night-shift engineer cleans `/var` on the same nodes every week** — EDA rule from the Alertmanager alert to a cleanup job template, with a ticket opened automatically.

## 7. Interview questions

1. **What does AAP add over ansible-core?** Central RBAC, credentials, scheduling, workflows with approvals, audit, API, EEs.
2. **What's an execution environment?** A container image with the exact Ansible runtime and collections.
3. **Job template vs workflow?** One playbook run vs a chain of templates with branches and approvals.
4. **What is Event-Driven Ansible?** Rulebooks that react to events (alerts, webhooks) by running actions.

## Done when

- [ ] L1–L2 done; L3–L5 in AWX or AAP if available
- [ ] I can draw the controller objects from memory
