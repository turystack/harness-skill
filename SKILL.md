---
name: "turystack-harness"
description: "The session's entry point in a Turystack product — open it FIRST, before any other skill, on every request in a Turystack repository: 'implement', 'add', 'create a screen', 'fix', 'this button should be blue', 'there is a bug', 'cobrança', 'corrige', 'ajusta a tela', 'nova funcionalidade', a new project, an approved prototype, a Figma or a briefing, a system that already exists, marks left on the review bar, an audit, or a request for a review. It asks one question — what changes? — and the answer is the path: the product (for a feature the person picks once how to take part, building together or only talk, then turystack-product-discovery, one yes, and each delivery is built in up to five parts: contract, frontend without contract, backend, frontend, screen E2E), only the look or the words (straight on the screen, checked on the bar), or only the code (a defect or a technical change, straight, with the test or measure that proves it). It says which path it took and why in its first message, so the person can correct it. The session is Foreman and hands the work to at most two main agents at a time, Framer on the contract and the backend and Finisher on the screens, with Architect before them, Commissioner on the E2E and Certifier running turystack-code-review once after every delivery. It owns the board's laws (BRD): the shape of a delivery and its parts, its cases, its one approval, its statuses and what makes it done. turystack-proof-mode runs a task and proves it; the pattern skills say how the code is written; turystack-blueprint says how the docs is written."
---

# turystack-harness

Everything a session does starts here. It asks one question, **what changes?**,
and the answer is the path.

| What changes | Path | Ends when |
|---|---|---|
| **The product** — a rule, a screen, a field, who may do what | a feature: the person picks the mode, then `turystack-product-discovery` → one yes → the deliveries, part by part. A small change: docs, contract and screen → the person validates → one flat task | the tasks are delivered |
| **Only the look or the words** — a colour, a space, a label | straight on the screen | the person approves it on the bar |
| **Only the code** — a defect, a slow read, a refactor | straight, with the test or the measure that proves it | the proof is green |

Every path ends in the same two steps: the gates green, and one review by
Certifier, with `turystack-code-review`. Auditing and reviewing change nothing, so they take no
path. `01-entry.md` has the whole of it.

## The flow

`flow/harness.mmd` is the canonical diagram; `scripts/validate-skills.mjs` fails
when a copy differs. `flow/index.html` is the same flow on one page, for a
person: open it when someone asks how Turystack works.

```mermaid
flowchart TD
  S([Request, or marks on the bar]) --> Q{What changes?<br/>the first message says it<br/>and the person corrects}

  N[Prototype · documents<br/>· system that already exists] --> W[Write the docs that are missing<br/>the person corrects them]
  W --> Z

  Q -- the product --> Z{New project or feature,<br/>or reaches far?}
  Z -- no, it is small --> D
  Z -- yes --> M{How to take part?<br/>the agent recommends<br/>the person picks, once}
  Q -- only the look or the words --> V[Finisher changes it<br/>on the screen]
  Q -- only the code --> C[The agent of the area fixes it<br/>with the test or the measure that proves it]
  Q -. audit or review .-> A([Answer: what differs])

  M -- building together --> K1[Architect · discovery<br/>problem · cases · requirements<br/>three questions at a time]
  M -- only talk --> K2[Architect · discovery<br/>problem · cases · requirements<br/>three questions at a time]

  K1 --> D[Docs · contract · mocked screen<br/>change together in the conversation<br/>parts 1 and 2]
  D --> B{The person on the bar<br/>screen · test cases · deliveries<br/>one yes}
  B -- mark · wrong · missing --> D
  B -- right, a small change --> T[One flat task<br/>the agent of the area]
  K2 --> Y{One message<br/>requirements · test cases · deliveries<br/>one yes}

  subgraph X[One delivery · one task, up to five parts · two main agents]
    P1[1 Contract<br/>Framer]
    P2[2 Frontend without contract<br/>Finisher]
    P3[3 Backend and its API E2E<br/>Framer]
    P4[4 Frontend<br/>Finisher]
    P5[5 Screen E2E<br/>Commissioner]
    P1 --> P3
    P1 --> P4
    P2 --> P4
    P3 --> P5
    P4 --> P5
  end

  Y -- yes --> P1
  Y -- yes --> P2
  B -- right --> P3
  B -- right --> P4
  P5 --> G[Every rung, once<br/>only on what changed<br/>and what depends on it]
  T --> G

  V --> VB{The person checks<br/>on the bar}
  VB -- again --> V
  VB -- approved --> G
  C --> G

  G --> R[Certifier · code review<br/>once per delivery · clean context]
  R -- finding proved --> O[The agent of the part fixes it<br/>only the fix is read again]
  O --> R
  R -- clean --> E([Delivered])
  R -- clean, only talk --> U{The person validates<br/>the screen}
  U -- mark --> O
  U -- right --> E
  E -. a mistake a machine can see .-> L[A new gate<br/>otherwise a short law]

  classDef human stroke:#f59e0b,stroke-width:2px
  classDef design stroke:#3b82f6,stroke-width:2px
  classDef build stroke:#10b981,stroke-width:2px
  class Q,Z,M,B,Y,VB,U human
  class W,K1,K2,D design
  class P1,P2,P3,P4,P5,T,G,V,C,R,O build
```

## What to open

| Section | Open it |
|---|---|
| `01-entry.md` | on every request, before the first message |
| `02-docs.md` | when the docs does not answer what the request touches, or a decision has to be asked |
| `03-design.md` | when the product changes: the two modes, the contract, the screen |
| `04-board.md` | when a delivery or a task is written, or one changes status |
| `05-implementation.md` | when an agent is about to write code, on any path |
| `06-catalog.md` | when a need appears that a library may answer — a cache, a repeated request, a file, a chart, a call to an outside service — in the conversation or in the code |

## The agents

| Agent | Part |
|---|---|
| **Foreman** | the session: talks to the person, hands out the work, the contract first and alone (`HRN-59`), writes no code |
| **Architect** | product: the conversation, the requirements, the open decisions |
| **Mason** | data |
| **Framer** | leads the contract and the backend; domain |
| **Plumber** | routes and events |
| **Inspector** | security |
| **Surveyor** | contract |
| **Finisher** | leads the screens |
| **Commissioner** | the screen E2E |
| **Certifier** | the closing review |

Mason, Plumber, Inspector and Surveyor work apart only when the person accepted
more subagents; without them, Framer does their part. What each one opens, and what closes its part, is in `05-implementation.md`.
`turystack-proof status` shows who is working now, and on what.

## What a person does, and nothing else

1. Corrects the path, when the first message got it wrong.
2. Picks the mode of a feature, and whether to use more subagents, once.
3. Decides what nobody decided, asked in rounds with a recommendation.
4. Says one yes to the requirements, the test cases and the deliveries.
5. Uses the screen and marks it: before the backend in *building together*, at
   the end in *only talk*.
6. In *building together*, decides when the contract has to change after that.

A step that asks anything else of a person is out of the flow. What the project
already says — the docs, the contract, the code, git — is read, never asked and
never typed again.

## Ownership

| Belongs to | Not here |
|---|---|
| `turystack-proof-mode` | how a task is sliced, gated, evidenced and reported |
| `turystack-code-review` | how a delivery is reviewed, and what counts as a finding |
| `turystack-product-discovery` | whether it is the right thing to build, and the cases nobody raised |
| `turystack-blueprint` | how a docs page is written, and the grammar of its ids |
| `turystack-architecture-pattern` and the other pattern skills | which law applies, and how the code is written — with which API of a library, once `06-catalog.md` said which library |
| the project's `blueprint/` | what the product does, and the board's data |

When they disagree, the docs wins on what the product does, the constitution on
law, and this skill on what happens first.

`HRN-8` … `HRN-12`, `HRN-17`, `HRN-23` … `HRN-25`, `HRN-28`, `HRN-31`, `HRN-32`
and `HRN-48` … `HRN-50` are retired ids: never reused.
