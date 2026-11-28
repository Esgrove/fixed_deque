---
description: Code organization, module boundaries, and file structure for fixed_deque
trigger: glob
globs: src/**
paths:
  - "src/**"
alwaysApply: false
---

# Code organization

These rules apply to the Rust sources of fixed_deque.

## Crate layout

- The whole crate is `src/lib.rs`: the `Deque<T>` wrapper around `VecDeque<T>`, its trait implementations,
  the `Serialize` and `Deserialize` implementations behind the `serde` feature, and the test modules.
- `README.md` is the crate documentation through `#![doc = include_str!("../README.md")]`,
  so its examples run as doctests.
- The `include` list in `Cargo.toml` controls the files published to crates.io.

## Rust declaration order and modules

Keep `use` imports at the top of each file or module, never inside functions.
Place platform- or config-gated imports at file scope behind the same `#[cfg]` gate as the code that uses them.
Order items within a Rust file or module as follows:

1. Module-level constants and statics.
2. Structs (public before private).
3. Enums (public before private).
4. Trait implementations and inherent `impl` blocks, in the order their types are defined.
5. Public functions.
6. Private functions.
7. The `#[cfg(test)]` module.

Within an `impl` block, put constructors and factories first
(`new`, `default`, `from_*`, and builder-style `with_*` methods that return `Self`).
Order the remaining methods by visibility first, then by receiver:

1. Public instance methods.
2. Public associated functions (no `self` receiver).
3. Private instance methods.
4. Private associated functions.

Declaration sorting is subordinate to correctness and lifetime or initialization dependencies.

- Keep visibility as narrow as possible.
  A helper that only crosses into a sibling module of the same parent is `pub(super)`, not `pub`.
- Prefer small structs with descriptive named fields over tuples in struct fields, return types,
  parameters, and collections, unless the tuple is genuinely trivial or immediately obvious
  (such as a `(start, end)` range or a standard `(key, value)` pair).
- Use named constants instead of repeated or unexplained magic literals.
- Avoid shadowing variables in a way that hides meaning. Rename instead of suppressing the warning.

## Errors and lints

- Do not use `unwrap` in library code. `unwrap_used` is denied.
  Document any panic in a `# Panics` section.
- Keep the code clean under clippy `pedantic` and `nursery`. `unsafe_code` is forbidden.
- Give every `#[allow]` or `#[expect]` a `reason = "..."` and prefer `#[expect]` for intentional exceptions.
- Use checked or saturating arithmetic for lengths and capacities.

## Tests

- Keep unit tests next to the code they exercise.
- Never nest modules inside test modules.
  Every test module is a separate root-level `#[cfg(test)]` module, and none is wrapped in a parent `mod tests`.
- When several files share test helpers, put them in a `#[cfg(test)]` gated module such as `test_helpers.rs`
  declared from the parent module.

## File size and cohesion

- Keep substantial reusable types in cohesive files within their owning domain.
  Small related helper types and enums may remain together without mechanically demanding one type per file.
- Around 1000 lines of non-test code is a signal to inspect whether a file mixes separate concerns,
  not a hard limit or permission for arbitrary splits or tiny single-helper files.
  When splitting, split along the concerns the file has grown into, and give each new file its own module docs.
- Avoid very small files. Fold tiny helpers into the closest topic file in the same domain.
