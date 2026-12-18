# BASH-012 — Quality: shellcheck, bats tests and CI

> **In one sentence:** `shellcheck` catches the quoting and logic bugs of BASH-003 to BASH-009 **before** they run, `bats` proves the script still behaves after every change, and CI runs both on every push, which is what separates a script from a tool a team can rely on.

**Level:** L3 · Production. **Builds on:** BASH-003 to BASH-011. **Next:** BASH-013 — Bash for OpenShift.

---

## 1. The idea in plain words

- **shellcheck** = a **spell-checker for Bash**: it reads the script and flags known mistakes with a code (`SC2086`) and an explanation.
- **bats** = a **driving test** for the script: given this input, it must give this output and this exit code.
- **CI** = the **examiner who checks every change automatically**, so nobody merges a broken script.

## 2. shellcheck

```bash
sudo dnf install -y ShellCheck      # EPEL on RHEL; or: pip install shellcheck-py
shellcheck myscript.sh
shellcheck -x myscript.sh           # follow `source`d files
shellcheck -S warning *.sh          # only warnings and errors
```

| Code | Means | Fix |
| --- | --- | --- |
| SC2086 | Unquoted variable: splitting/globbing | `"$var"` |
| SC2046 | Unquoted `$(…)` | Quote it or use `mapfile` |
| SC2155 | `local x=$(cmd)` hides the exit code | `local x; x=$(cmd)` (BASH-009 hole) |
| SC2164 | `cd` without a failure check | `cd dir \|\| exit` |
| SC2002 | Useless `cat` | `cmd < file` |
| SC2034 | Variable set but never used | Remove or `export` |
| SC1090/SC1091 | Can't follow `source` | `# shellcheck source=path` |

Silence a check only with a reason, on the line:

```bash
# shellcheck disable=SC2086  # word splitting wanted: $OPTS holds several flags
oc get pods $OPTS
```

## 3. bats: tests for shell scripts

```bash
sudo dnf install -y bats   # or: git clone https://github.com/bats-core/bats-core && ./bats-core/install.sh ~/.local
```

```bash
# test/sys-health.bats
setup() { SCRIPT="$BATS_TEST_DIRNAME/../sys-health.sh"; }

@test "prints usage with -h and exits 0" {
  run "$SCRIPT" -h
  [ "$status" -eq 0 ]
  [[ "$output" == *"Usage:"* ]]
}

@test "rejects a non-numeric threshold with exit 2" {
  run "$SCRIPT" -t abc
  [ "$status" -eq 2 ]
}

@test "flags a disk over the threshold" {
  df() { printf 'Use%% Mounted\n 91%% /data\n'; }      # fake df
  export -f df
  run "$SCRIPT" -t 80
  [ "$status" -eq 1 ]
  [[ "$output" == *"/data"* ]]
}
```

```bash
bats test/
```

**Make scripts testable:** put logic in functions, keep `main "$@"` at the bottom and guard it:

```bash
[[ ${BASH_SOURCE[0]} == "$0" ]] && main "$@"   # run main only when executed, not when sourced by a test
```

Then a test can `source` the script and call one function directly. Fake external commands (`df`, `oc`) with functions or a `PATH` folder of stub scripts.

## 4. CI on GitHub Actions

This repo already runs shellcheck on every push ([.github/workflows/lint.yml](../../.github/workflows/lint.yml)). Add bats:

```yaml
  bats:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: sudo apt-get update && sudo apt-get install -y bats
      - run: bats -r 01-bash/
```

```mermaid
flowchart LR
    C["git push"] --> L["shellcheck all *.sh"]
    C --> T["bats tests"]
    L --> G{"both green?"}
    T --> G
    G -- yes --> M["merge / deploy"]
    G -- no --> F["fix first"]
```

Also worth adding: `shfmt -d` (consistent formatting) and `bash -n` (syntax only).

## 5. Try it yourself

**L1.** Run shellcheck on every script you've written so far; fix all warnings; note each code in `notes/GOTCHAS.md`.
**L2.** Write 3 bats tests for `sys-health.sh` (usage, bad input, one failing check with a faked command).
**L3.** Add the `BASH_SOURCE` guard, then `source` the script in a test and call one function.
**L4.** Add the bats job to CI; push a deliberately failing test and watch CI go red.

## 6. Real production scenarios

**S1. A one-character change broke a script used by 3 teams** — no tests. A bats test for the main paths takes 15 minutes and prevents this.

**S2. Review comments always about quoting** — make shellcheck a CI gate; reviews can then focus on logic.

**S3. Tests need a cluster** — stub `oc` with a function or a fake `oc` script on PATH that prints saved JSON (the same trick as the daily labs' sample files).

## 7. Interview questions

1. **How do you test a Bash script?** bats (or shunit2), with external commands stubbed; logic in functions; CI.
2. **What does SC2086 mean?** An unquoted expansion.
3. **How do you test a script that calls `oc`?** Stub `oc` with saved JSON outputs.
4. **Why the `BASH_SOURCE[0] == $0` guard?** Lets a test `source` the script without running `main`.

## Done when

- [ ] All my scripts are shellcheck-clean
- [ ] `sys-health.sh` has bats tests running in CI
