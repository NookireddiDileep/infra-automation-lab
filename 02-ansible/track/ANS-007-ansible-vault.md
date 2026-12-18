# ANS-007 — Secrets with `ansible-vault`

> **In one sentence:** `ansible-vault` encrypts files or single values with AES-256 so passwords and tokens can live in Git next to the playbooks, while the **vault password** itself stays outside Git (a prompt, a protected file or a secrets manager).

**Level:** L2. **Builds on:** [ANS-004](ANS-004-variables-precedence-templates.md). **Next:** ANS-008 — error handling and rolling changes.

---

## 1. The idea in plain words

A vault file is a **locked box in a shared cupboard**: everyone can see the box (it's in Git), only people with the key can open it. The key never goes in the cupboard.

## 2. Commands

```bash
ansible-vault create group_vars/prod/vault.yml      # new encrypted file (opens $EDITOR)
ansible-vault edit   group_vars/prod/vault.yml
ansible-vault view   group_vars/prod/vault.yml
ansible-vault encrypt existing.yml                  # encrypt in place
ansible-vault decrypt existing.yml                  # avoid: leaves plaintext on disk
ansible-vault rekey  group_vars/prod/vault.yml      # change the password
ansible-vault encrypt_string 'S3cr3t!' --name 'db_password'   # one value, paste into any vars file
```

Running:

```bash
ansible-playbook site.yml --ask-vault-pass
ansible-playbook site.yml --vault-password-file ~/.vault_pass     # file mode 600, outside the repo, in .gitignore
ansible-playbook site.yml --vault-id lab@prompt --vault-id prod@~/.vault_prod   # different passwords per environment
```

## 3. The pattern that keeps secrets findable

```text
group_vars/prod/
├── vars.yml      # plain:     db_password: "{{ vault_db_password }}"
└── vault.yml     # encrypted: vault_db_password: S3cr3t!
```

`grep db_password` still finds where it's used; only the value is hidden. Prefix vaulted names with `vault_`.

## 4. Don't leak what you protected

| Leak | Fix |
| --- | --- |
| Value printed in task output | `no_log: true` on tasks handling secrets |
| Value printed by `loop` items | `loop_control.label` (ANS-005) + `no_log` |
| Plaintext left after `decrypt` | Use `edit`/`view`; never commit decrypted files (pre-commit hook) |
| Vault password in the repo or shell history | `.gitignore`, file mode 600, or a script that reads it from a secrets manager |
| Secret on the target in a world-readable file | `mode: "0600"` and correct owner in `template`/`copy` |

**Beyond vault:** AAP stores credentials centrally and injects them at run time; lookup plugins can read from HashiCorp Vault (`community.hashi_vault`) or CyberArk. Use those when many teams share secrets.

## 5. Try it yourself

**L1.** Create `group_vars/lab/vault.yml` with `vault_app_password`; reference it from `vars.yml`; print its length (not value) with `debug`.
**L2.** Run once with `--ask-vault-pass`, once with a password file.
**L3.** Use `encrypt_string` for one value inside a normal vars file.
**L4.** Write a task that templates a config with the password; run with `-v` with and without `no_log: true`.
**L5.** Add a pre-commit check that fails if any file under `group_vars/*/vault.yml` doesn't start with `$ANSIBLE_VAULT`.

## 6. Real production scenarios

**S1. A database password appeared in AAP job output** — missing `no_log`.

**S2. Someone committed a decrypted vault file** — rotate the secret (Git history keeps it), then add a pre-commit check.

**S3. One vault password for lab and prod** — anyone with lab access can read prod secrets. Separate vault IDs per environment.

## 7. Interview questions

1. **How do you keep secrets in Ansible?** ansible-vault (files or strings), vault password outside Git, `no_log`; or AAP credentials / external secret managers.
2. **Why the `vault_` prefix pattern?** Keeps variables searchable while values stay encrypted.
3. **Several vault passwords in one run?** `--vault-id label@source`.

## Done when

- [ ] L1–L5 done
- [ ] No secret appears in any of my playbook outputs
