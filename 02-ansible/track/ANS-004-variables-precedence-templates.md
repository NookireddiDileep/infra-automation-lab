# ANS-004 — Variables, precedence and Jinja2 templates

> **In one sentence:** the same variable can be set in a dozen places and **the most specific wins** (command line beats everything; role defaults lose to everything), and templates turn those variables into per-host config files, so one playbook can configure lab and production correctly.

**Level:** L1. **Builds on:** [ANS-003](ANS-003-playbooks-modules-facts-check.md). **Next:** ANS-005 — loops, conditions, handlers, tags.

---

## 1. The idea in plain words

Think of **company policy, department policy and your manager's instruction**: the more specific one wins. Ansible works the same way: a value for one host beats a value for its group, which beats a default.

## 2. Where variables come from (low → high, simplified)

```mermaid
flowchart BT
    A["role defaults (roles/x/defaults/main.yml)"] --> B["inventory group_vars/all"]
    B --> C["inventory group_vars/<group>"]
    C --> D["inventory host_vars/<host>"]
    D --> E["facts (ansible_facts)"]
    E --> F["play vars / vars_files"]
    F --> G["role vars (roles/x/vars/main.yml)"]
    G --> H["block / task vars"]
    H --> I["set_fact / register"]
    I --> J["extra vars: -e (always win)"]
```

The official list has more levels; these are the ones that matter in practice. Rules of thumb:

| Put it in | When |
| --- | --- |
| `roles/x/defaults/main.yml` | A sensible default anyone may override |
| `group_vars/<group>.yml` | Differs by environment or server type |
| `host_vars/<host>.yml` | Truly one host's value |
| `roles/x/vars/main.yml` | Internal constants the role needs (hard to override on purpose) |
| `-e` | One-off runs and CI pipelines |

Debug any value: `ansible -m debug -a 'var=ntp_servers' web-01`.

## 3. Jinja2 in a few lines

```jinja
{{ variable }}                         print
{{ list | join(', ') }}                filter
{{ value | default('fallback') }}      default if undefined
{% if env == 'prod' %}…{% endif %}     condition
{% for s in ntp_servers %}…{% endfor %} loop
{# comment #}
```

Useful filters: `default`, `bool`, `int`, `upper`, `join`, `selectattr`, `map(attribute=…)`, `to_nice_yaml`, `to_json`, `regex_replace`, `ipaddr` (ansible.utils), `password_hash`.

## 4. Templates

```jinja
{# templates/chrony.conf.j2 #}
# Managed by Ansible — do not edit by hand
{% for s in ntp_servers %}
server {{ s }} iburst
{% endfor %}
driftfile /var/lib/chrony/drift
makestep 1.0 3
{% if chrony_allow_subnet is defined %}
allow {{ chrony_allow_subnet }}
{% endif %}
```

```yaml
- name: chrony.conf from template
  ansible.builtin.template:
    src: chrony.conf.j2
    dest: /etc/chrony.conf
    owner: root
    group: root
    mode: "0644"
    backup: true
  notify: Restart chronyd
```

```yaml
# group_vars/lab.yml
ntp_servers: [ntp-lab.example.com]
# group_vars/prod.yml
ntp_servers: [ntp1.example.com, ntp2.example.com]
chrony_allow_subnet: 10.20.0.0/16
```

Quote YAML values that start with `{{`: `path: "{{ base }}/app"`.

## 5. Try it yourself

**L1.** Set `env_name` in role defaults, group_vars, host_vars and with `-e`; print it after each change to see who wins.
**L2.** Build the chrony template with lab and prod group_vars; run `--check --diff` against one host of each group.
**L3.** Use `default()` for an optional variable and `mandatory` (`{{ x | mandatory }}`) for a required one; run with it missing.
**L4.** Generate `/etc/motd` with hostname, IP, OS, environment and "managed by Ansible" from facts.
**L5.** From a list of users with `name`, `groups`, `state`, use `selectattr('state','equalto','present') | map(attribute='name') | list` to print the active ones.

## 6. Real production scenarios

**S1. "I changed group_vars but nothing changed"** — a higher level (role vars, host_vars or `-e` in the pipeline) overrode it. Debug the variable for that host.

**S2. Hand edits on servers keep getting wiped** — templated files are owned by Ansible; put a "managed by Ansible" header and route changes through Git.

**S3. A YAML value `yes` became `True`, a version `4.10` became `4.1`** — YAML types. Quote strings: `"yes"`, `"4.10"`.

## 7. Interview questions

1. **Name the precedence of the main variable places.** Role defaults < inventory group/host vars < play vars < role vars < task vars < set_fact < extra vars.
2. **Role defaults vs role vars?** Overridable defaults vs internal constants.
3. **How do you make one playbook work for lab and prod?** group_vars per environment, templates, separate inventories.
4. **Why quote `{{ }}` at the start of a YAML value?** YAML would read `{` as a dictionary.

## Done when

- [ ] I can predict which value wins in L1 before running
- [ ] chrony template works for two environments
