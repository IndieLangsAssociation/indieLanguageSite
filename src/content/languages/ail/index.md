---
# yaml-language-server: $schema=../../language.schema.json
name: AIL
tagline: "An agent-first compiled language with 25-token diagnostics and built-in MCP + LSP"
description: >-
  AIL is a compiled, statically typed language designed for AI coding agents
  as first-class authors. Its single zero-dependency Rust compiler (ailc-rs)
  checks programs in a median of 5 ms in the project's agent benchmark, emits
  compact 25-token JSON diagnostics with machine-applicable fixes, and
  enforces checked effect annotations (@fs/@net/@proc/@env/@unsafe) plus
  @pre/@post contracts and @prop property tests. It compiles to ISO C11 and
  ships stdio MCP and LSP 3.17 servers in the same binary. Dual-licensed
  MIT OR Apache-2.0; current release v2.0.1.
tags: [compiled, systems, experimental]
by:
  name: Parsa Shabani
  github: ParsaESC
links:
  github: https://github.com/ParsaESC/ail-lang
highlight: clike
logoFit: fill
sample: |
  @pre(v >= 0) @post(result <= hi)
  fn bound(v: i64, hi: i64) -> i64 = clamp(v, 0, hi);
---

## Install

```bash
git clone https://github.com/ParsaESC/ail-lang
cd ail-lang
./scripts/install.sh --from-source
```

The compiler, `ailc-rs`, is a single zero-dependency Rust binary: no external
crates and no Python anywhere in the toolchain. The same binary provides the
formatter, linter, test runner, package manager, a stdio MCP server for AI
coding agents (`ailc-rs mcp`), and an LSP 3.17 server for editors
(`ailc-rs lsp`).

## Honest limitations

Effects are checked transitively for named functions, but not yet through
function values (closure handles carry no effect row). `spawn` runs on real
threads; `async`/`await` still run synchronously with a warning. There is no
central package registry yet. The repository's `GAPS.md` keeps the full ledger
of verified capabilities versus known limitations, and its 20-task benchmark
reports where AIL loses as well as where it wins.
