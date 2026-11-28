# Agent instructions

## Project Overview

fixed_deque is a Rust library crate published on crates.io.
It provides `Deque<T>`, a fixed size wrapper around `std::collections::VecDeque`
that matches Python's `collections.deque` with a `maxlen`.
Once the deque is full, a push returns the element popped from the opposite end.
The optional `serde` feature adds serialization support.

## Layout

- `src/lib.rs`: the whole crate, including its root-level `#[cfg(test)]` modules.
- `README.md`: the crate documentation, included with `#![doc = include_str!("../README.md")]`,
  so its examples run as doctests.
- `.github/workflows/rust.yml`: build, tests with all features, and clippy on Linux, macOS, and Windows,
  plus `cargo fmt --check` and `cargo semver-checks`.
- `.github/workflows/publish.yml`: publishes to crates.io from a `vX.Y.Z` tag on `main`
  whose version matches `Cargo.toml`.

## Planning

When Plan Mode is active or when creating or adjusting an implementation plan,
read and follow `.agents/skills/plan-workflow/SKILL.md`.

## Build and Test Commands

After making code changes, always run:

```shell
cargo clippy --fix --allow-dirty --all-targets --all-features
cargo fmt
cargo clippy --all-targets -- -Dwarnings
cargo clippy --all-targets --all-features -- -Dwarnings
cargo test --all-features
```

Run the pre-commit hooks with `prek` for changed files.
They run the generic file checks, `cargo fmt`,
and `cargo clippy` both with the default features and with `--all-features`:

```shell
prek run --files <paths>
```

```shell
# Check the public API against the latest published version, as CI does
cargo semver-checks

# Build the docs
cargo doc --no-deps --all-features
```

## Code Style

- Rust 2024 with the default rustfmt settings.
- Clippy `pedantic` and `nursery` warn, `unwrap_used` and `enum_glob_use` are denied,
  and `unsafe_code` is forbidden.
- `#![deny(missing_docs)]` requires docs on every public item.
  Public methods have an `# Examples` doctest.
- Keep method names and behavior consistent with `VecDeque` and Python's deque.
- Add test cases for new functionality.
- Treat public API changes as semver changes and bump the version in `Cargo.toml` to match.
- Use semantic line breaks in Markdown, comments, and doc comments.

## Agent Commands and Rules

Reusable command prompts live in [`.agents/commands/`](.agents/commands/)
and scoped rules live in [`.agents/rules/`](.agents/rules/).
`.claude/commands`, `.cursor/commands`, and `.opencode/commands` link to `.agents/commands/`.
`.agents/skills/<name>/SKILL.md` links to `.agents/commands/<name>.md` for agents that discover slash commands as skills.
`.claude/rules` links to `.agents/rules/`,
the `.mdc` files in `.cursor/rules/` link to its files because Cursor reads only `.mdc` rules there,
and `opencode.json` loads them as opencode instructions.
`CLAUDE.md` is a symlink to `AGENTS.md`.
Edit only the canonical files in `.agents/` and `AGENTS.md`.

- `/all-checks [check-only]` runs the applicable verification suite
  and fixes found issues by default. Add `check-only` to report without applying fixes.
- `/code-review [changes|base=<ref>] [focus]` reviews current project code without editing.
- `/guidelines-review [changes|path] [check-only]` applies small,
  behavior-preserving organization and style fixes.
- `/plan-workflow [goal or plan to adjust]` creates or adjusts an implementation plan
  with commit, test, guideline, and verification steps.
- `/update-deps [dependency|all] [version] [check-only]` updates dependencies
  and adapts the code to their release notes.
- `/commit` splits completed work into logical commits using
  [`.agents/rules/commit-messages.md`](.agents/rules/commit-messages.md).
