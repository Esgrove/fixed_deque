---
name: all-checks
description: Run the complete applicable fixed_deque verification suite, fix issues, and report remaining coverage gaps.
argument-hint: "[check-only] [additional instructions]"
---

# Run all checks

Run the project's checks, not just a plan or a list of commands.
Arguments: $ARGUMENTS
Treat arguments or instructions appended to this command as the requested scope, mode, and constraints.
If the arguments line still shows a literal `$ARGUMENTS` placeholder, use the text the user wrote after the command.
Default to the whole repository, fixing issues found by the checks and rerunning affected validation.
`check-only` runs non-autofixing checks and reports issues
without editing tracked source, configuration, lockfiles, or test expectations.
Do not use autofixing commands in check-only mode.
State the selected mode before starting.

## Preparation

Read root `AGENTS.md`, `README.md`, `Cargo.toml`,
and the workflows in `.github/workflows/` before running commands.
The current CI workflows are authoritative if this checklist becomes stale.

1. Record `git status --short`, the host OS and architecture, and the available toolchain versions
   (`cargo`, `rustc`, `cargo-semver-checks`, and `prek`).
   Preserve existing work.
   Do not stage, commit, or run destructive Git commands.
   Do not clean build directories unless a check requires it.
   Do not silently install global tools, modify `.env` or local configuration, or alter toolchain defaults.
2. Make a checklist of every applicable tier below.
   Run independent checks separately so one failure does not hide later checks.
   Do not run competing builds in the same workspace concurrently.
   Preserve exit codes when capturing logs (use `set -o pipefail` when piping).
3. Use isolated test runners and dedicated test targets only.
   Never modify user data, user configuration, local databases, or personal devices from a test run.

## Formatting and shared tooling

Run from the repository root, scoped to the selected area:

- **Rust formatting**: `cargo fmt --check` (or `cargo fmt` when fixing).
- Do not use autofixing pre-commit hooks in `check-only` mode.
  In fix mode, run `prek run --all-files` as a final check and review any hook edits before finishing.
- Keep semantic line breaks in touched Markdown, and check `.agents/commands/` and `.agents/rules/` as well.

## Rust

1. `cargo fmt --check`.
2. `cargo clippy --all-targets --locked -- -Dwarnings`, and again with `--all-features` for the `serde` feature.
   When fixing, run `cargo clippy --fix --allow-dirty --all-targets --all-features` first.
3. `cargo test --locked --no-fail-fast` and `cargo test --locked --all-features --no-fail-fast`.
   These include the `README.md` examples, which are the crate docs and run as doctests.
4. `RUSTDOCFLAGS=-Dwarnings cargo doc --no-deps --all-features`.
5. `cargo semver-checks`, as CI does.
   Report it as blocked when `cargo-semver-checks` is not installed.

CI runs the build and tests on Linux, macOS, and Windows.
Report the platforms that were not checked locally as unavailable.

## Completion and reporting

Wait for every started check and record its exit status.
Keep passing, failing, blocked, skipped, and diagnostic-only outcomes distinct,
including exact commands and working directories.
Report a check that could not run because of a missing tool, service, or platform as blocked, not passed.
Do not claim validation for another OS or architecture than the one actually checked.

Unless `check-only` was requested, diagnose and fix issues found by the checks with minimal scoped changes.
Use applicable formatters where appropriate, and inspect every autofix carefully.
Rerun failed checks and validation affected by the changes until they pass or a concrete blocker remains.
In `check-only` mode, report findings and suggested fixes without applying them.
Never weaken tests, lints, tolerances, expectations, or security checks to obtain a pass.

Finish with a concise summary of failures first, diagnostic and coverage artifact paths,
validation gaps, the host OS and architecture actually checked,
and a final `git status --short` comparison identifying any unexpected modifications.
