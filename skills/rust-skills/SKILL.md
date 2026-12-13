---
name: rust-skills
description: >
  Rust engineering workflow and 265 categorized reference rules across 26 domains.
  Consult for unsafe code, concurrency/async patterns, performance/memory tuning,
  API/error architecture, or Rust code reviews. Skip for routine edits where standard
  Rust idioms and compiler/Clippy checks suffice.
license: MIT
metadata:
  author: leonardomso
  version: "1.5.1"
  sources:
    - Rust API Guidelines
    - Rust Performance Book
    - Rust 2024 Edition Guide
    - The Rustonomicon
    - ripgrep, tokio, serde, polars, axum, cargo codebases
---

# Rust Best Practices

Project-aligned Rust workflow plus an on-demand reference library of 265 rules across 26
categories. Use the edition, toolchain, and supported targets declared by the project.

## Project policy and compiler workflow

Project invariants, existing typed domain errors, and the project's unsafe-code policy
take precedence over generic rules. Do not add optimization crates or change ownership
merely because a rule lists them; profile the workload first.

- Use each manifest's edition and the pinned toolchain (a pinned compiler does not imply an MSRV).
- Return recoverable failures through `Result`; reserve production `expect` for documented
  internal invariants. Test assertions may use `unwrap` or `expect`.
- Preserve underlying errors through `Error::source()` and expose safe messages at public
  boundaries. Document public APIs and error conditions with rustdoc, and explain scoped
  lint allowances where they occur.

After a coherent batch of edits, run `cargo check --locked` for affected workspaces. Before
handoff, run formatting, all-target Clippy with warnings denied, and relevant behavioral
tests:

```sh
cargo fmt --all --check
cargo clippy --locked --workspace --all-targets -- -D warnings
cargo test --locked --workspace
```

Adapt scope and feature/target flags to the repo. Root commands do not cover independent
workspaces; use their manifest paths and lockfiles (including native shells when separate).
Report blocked checks explicitly. Compiler and lint success do not certify behavior or
platform support.

## When to consult the rule library

Open [the full rule index](references/index.md) and read only the specific `rules/<id>.md`
files relevant to the task—avoid loading the whole catalog for routine Rust edits. Most
useful when:

- Auditing or writing `unsafe` code, FFI, or `Send`/`Sync` invariants
- Debugging async cancellation, locks across `.await`, or concurrency hazards
- Profiling allocations, memory layout, or hot-path compiler optimizations
- Designing public library APIs, traits, macros, or error hierarchies
- Performing focused Rust code reviews

## Rule categories

| Priority | Category | Impact | Prefix | Rules |
| --- | --- | --- | --- | --- |
| 1 | Ownership & Borrowing | critical | `own-` | 12 |
| 2 | Error Handling | critical | `err-` | 12 |
| 3 | Memory Optimization | critical | `mem-` | 17 |
| 4 | Unsafe Code | critical | `unsafe-` | 7 |
| 5 | API Design | high | `api-` | 17 |
| 6 | Async/Await | high | `async-` | 18 |
| 7 | Concurrency | high | `conc-` | 4 |
| 8 | Compiler Optimization | high | `opt-` | 12 |
| 9 | Numeric & Arithmetic Safety | high | `num-` | 5 |
| 10 | Type Safety | medium | `type-` | 13 |
| 11 | Trait & Generics Design | medium | `trait-` | 6 |
| 12 | Conversions | medium | `conv-` | 3 |
| 13 | Const & Compile-Time | medium | `const-` | 4 |
| 14 | Serde | medium | `serde-` | 8 |
| 15 | Pattern Matching | medium | `pat-` | 5 |
| 16 | Macros | medium | `macro-` | 8 |
| 17 | Closures | medium | `closure-` | 5 |
| 18 | Collections | medium | `coll-` | 4 |
| 19 | Naming Conventions | medium | `name-` | 16 |
| 20 | Testing | medium | `test-` | 15 |
| 21 | Documentation | medium | `doc-` | 12 |
| 22 | Observability | medium | `obs-` | 7 |
| 23 | Performance Patterns | medium | `perf-` | 13 |
| 24 | Project Structure | low | `proj-` | 14 |
| 25 | Clippy & Linting | low | `lint-` | 13 |
| 26 | Anti-patterns | reference | `anti-` | 15 |

Browse exact rule IDs and links in [references/index.md](references/index.md).
