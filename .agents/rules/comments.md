---
description: Commenting and documentation conventions for fixed_deque sources, scripts, and docs
trigger: glob
globs: src/**, *.md
paths:
  - "src/**"
  - "*.md"
alwaysApply: false
---

# Commenting conventions

## Comment formatting

Comments in code and files that a change touches, and the documentation related to them, may be reformatted.
Leave comments in files the change does not touch as they are, unless asked to reformat them.

Use [Semantic Line Breaks](https://sembr.org/) in Markdown, comments, and doc comments.
Start a new line at sentence boundaries or natural clause boundaries.
Target about 100 characters per line in Rust (the rustfmt default) and 120 in Markdown,
but prefer a clean sentence break over a strict width.
Do not wrap prose by splitting a sentence at an arbitrary point in the middle.

- Avoid dashes and semicolons in prose. Use commas and periods to separate ideas.
- Quote literal user input values, for example "y", "yes", "n", and "no".
- Avoid trailing end-of-line comments. Put a comment on its own line above the code.
- Avoid banner comments. Use a doc comment or a focused module to explain a group of related items.

## Comments describe the current state, not change history

Comments, including doc, block, and line comments and those in YAML and TOML,
must document what the code currently does and why.
Do not narrate the change that introduced the code,
the previous state of the PR, or what something "used to" do.

Avoid phrases like:

- "Before this PR / change / refactor..."
- "Previously..." / "Formerly..." / "Earlier..."
- "Used to..." / "No longer..." / "Now both/have/holds..."
- "As of the X split / migration / refactor..."
- "This PR / commit / branch..."

A reader of the merged file should be able to understand the comment
without any knowledge of the diff that produced it.

## Item documentation

- `README.md` is the crate-level documentation, so keep its examples current and compiling.
- Document every public item and every struct, including non-obvious behavior, invariants, and side effects.
  Give functions a docstring unless the name and signature say everything.
- Add an `# Errors` section to every fallible public Rust function, and `# Panics` where a public function can panic.
- Put documentation on the definition, not on a re-export or forward declaration.
- Give every public method an `# Examples` section with a doctest, as the existing methods have.

## Struct field and enum variant docstrings

- When one or more fields of a struct or record have a doc comment, give every field one.
  This applies to configuration, options, and API structs in particular.
- Document either every variant in an enum or none of them, rather than documenting just one value.
  For private enums with self-explanatory variant names, prefer no individual docstrings
  and put shared context in the enum's top-level docstring instead.
