<div align="center">
  <a href="https://tury.dev"><img src="https://tury.dev/logo.svg" alt="Turystack" width="88" height="88" /></a>
  <h1>@turystack/harness</h1>
  <p>An agent skill that opens every session in a Turystack product and decides which path a change takes.</p>
  <p>
    <a href="https://www.npmjs.com/package/@turystack/harness"><img src="https://img.shields.io/npm/v/@turystack/harness" alt="npm version" /></a>
    <a href="https://github.com/turystack/harness-skill/actions/workflows/validate.yml"><img src="https://github.com/turystack/harness-skill/actions/workflows/validate.yml/badge.svg?branch=main" alt="Validate" /></a>
    <a href="https://github.com/turystack/harness-skill/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT license" /></a>
  </p>
  <p>
    <a href="https://tury.dev/libs/harness">Documentation</a> ·
    <a href="https://www.npmjs.com/package/@turystack/harness">npm</a> ·
    <a href="https://github.com/turystack/harness-skill/issues">Issues</a>
  </p>
</div>

## What it solves

Harness skill — the session's entry point in a Turystack product. It asks one question, **what changes?**, and the answer is the path: the product (the person picks how to take part, says one yes, and the whole scope is built as one task: contract, implementation, E2E), only the look or the words (straight on the screen), or only the code (straight, with the test or the measure that proves it). The session, Foreman, hands the work to at most two main agents, each with the skill of its part open, and Certifier reviews every delivery once. It also owns the board's laws (`BRD`). Installed into `.claude/skills` and/or `.codex/skills` via the turystack CLI.

- **One question first:** what changes, the product, only the look or the words, or only the code.
- **The problem before the solution:** a new feature goes through `turystack-product-discovery` first.
- **Two ways to take part**, picked once per feature: *building together*, or *only talk* and see the screen at the end.
- **A delivery in up to five parts:** contract, frontend without contract, backend, frontend and screen E2E, each opened by the green gates of the one before. The contract comes first and alone, so the backend and the screens go at the same time.
- **Two main agents:** Framer on the backend, Finisher on the screens. More only when the person accepts.
- **One review per delivery**, by Certifier, through `turystack-code-review`.
- **Who is working, and on what**, in the terminal: `turystack-proof status`.
- **The laws of the board** the tasks are taken from.

## Installation

```bash
pnpm add -D @turystack/harness
turystack skills --claude --skills harness
```

## Usage

The Turystack CLI copies the skill into the project, where the agent finds it:

```bash
npx @turystack/cli skills --skills harness --claude --yes   # .claude/skills
npx @turystack/cli skills --skills harness --codex --yes    # .codex/skills
```

It lands as `turystack-harness` and is rewritten on every install: a project reads it and never edits it. `turystack create` installs it into `.claude/skills` by itself.

## Contents

- [Entry — what changes?](01-entry.md)
- [Docs — what the product does, decided by a person](02-docs.md)
- [Design — docs, contract and screen, in the mode the person picked](03-design.md)
- [Board — the deliveries, and the parts of each](04-board.md)
- [Implementation — one scope, three phases, one review](05-implementation.md)
- [Catalog — which library answers a need](06-catalog.md)
- [Skill manifest](SKILL.md)

The tables of `06-catalog.md` are generated from the card each library carries in its `package.json` (`turystack.catalog`): change the card, then run `scripts/library-catalog.mjs` of the Turystack repository.

`flow/harness.mmd` is the canonical diagram. `flow/index.html` is the same flow on one page, for a person; it installs with the skill.

## Where it sits

```text
turystack-harness                   which path, what is decided, who does which part
├── turystack-product-discovery     the problem, its cause and the missing cases, first
├── turystack-blueprint             how the docs is written
├── turystack-proof-mode            runs a task and proves it
├── turystack-*-pattern             how each part's code is written
└── turystack-code-review           reads the finished delivery, once
```

`@turystack/react-reviewer` is the bar a person validates on; `@turystack/proof-mode-gates` runs the checks these laws name.

## Documentation

**https://tury.dev/libs/harness**

## Development

```bash
npx @turystack/proof-mode-gates skill .
```

## License

[MIT](https://github.com/turystack/harness-skill/blob/main/LICENSE) © Turystack
