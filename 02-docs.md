# Docs — what the product does, decided by a person

**Concept.** What the product does lives in `blueprint/content`, and everything
after it is read from there: the contract, the cases, the tasks, the tests, the
review. This section is how it gets written — from what already exists, and from
questions a person can answer with one word. `turystack-blueprint` owns how each
page is written.

**Rules defined here:** `HRN-2` · `HRN-3` · `HRN-7` · `HRN-13` · `HRN-14` ·
`HRN-15` · `HRN-26` · `HRN-45` · `HRN-47` — the law is the *Invariants* table
below.

## Invariants

| ID | Law | Class | Gate |
|---|---|---|---|
| HRN-2 | Everything written into the docs or the board comes from a source someone can open or a person who answered. An inference is said to be one, and confirmed before it becomes a rule. | constitutional | `manual` |
| HRN-3 | A decision lands in the docs in the turn it is made. One that stays in the conversation was never made. | constitutional | `manual` |
| HRN-7 | A source is something openable — a file in the repository, a design reached through a connection, the code. It is where the docs starts, never what overrules it: once a person reviewed the docs or validated a screen, a source is read again only on request, and what comes back is a list of differences to accept or reject. | constitutional | `manual` |
| HRN-13 | The harness proposes and a person decides. What a source only implies is a proposal with its evidence; silence accepts nothing. | constitutional | `manual` |
| HRN-14 | Who signs in, where, and who may do what is decided here, per action, never discovered endpoint by endpoint. | constitutional | `manual` |
| HRN-15 | Every rule and every criterion leaves the conversation with its id, the one that came as an afterthought included. | constitutional | `manual` |
| HRN-26 | The docs is complete for what is about to be built: its entities and states, rules, validations, criteria, permissions, tables, events, routines and flows. What nobody decided keeps the unfilled marker, never a plausible answer. | constitutional | `manual` |
| HRN-45 | Questions go in rounds: every decision that can be taken now, in one message, numbered, each with its recommended answer worded so that "sim" accepts it. One that depends on another still open waits for the next round. What the disk, the code or a source answers is looked up, never asked. A round of the discovery is shorter: at most three (`turystack-product-discovery` › `DSC-11`). | constitutional | `manual` |
| HRN-47 | A question lives only in the session. The docs carries the marker alone and the board never waits on a decision: a task is `blocked` only by a fact outside the project, such as a provider down or an access not granted. | constitutional | `manual` |

## The order

Each answer is what the next one is built on. For a new project it runs once;
for a feature, only the lines it touches:

```text
words        the glossary: six to ten, with the words each one replaces
who          the actors, the audiences, where each signs in, what each may do
domains      each with its id prefix            pnpm docs:new-domain <d> <PREFIX>
per entity   states and how they change → actions per audience → rules and
             validations with their codes → criteria, the unhappy ones included
             → its tables → its events
what nobody  the events, the routines on a clock and the webhooks: no screen shows
sees         them, so ask for each by name
crossings    a flow only when it crosses entities or audiences
```

A rule where two domains meet is declared once, by the domain whose operation
enforces it, on the flow page that crosses them; the other domain cites the id
(`turystack-blueprint` › `DOC-6`).

A domain that becomes a package is created with `turystack add domain <d>
--entity <first-entity> --prefix <PREFIX>`, which also writes its docs. A domain
Turystack already ships — IAM, billing, notification, storage, data transfer,
audit — points at its model in `turystack-modeling-pattern` and records only what
this product adds.

**From a system that already exists**, read the code, the tables and the screens,
and write the pages as what it does today. What comes back to the person is
short: the rules found, each with its `file:line`, and the doubts — two places
that disagree, a state nothing reaches, a limit with no reason. A rule the code
has and nobody meant is the most useful line of it.

## A round

```markdown
Rodada 2 — cancelar pedido. Responda "sim" para aceitar, ou corrija.

1. **Cancela-se só até `paid`?** O botão aparece em dois dos quatro estados.
   → Recomendo: sim; depois disso é devolução.
2. **Só o operador cancela?** O app do comprador não mostra a ação.
   → Recomendo: sim.
3. **O e-mail ao comprador sai sozinho?** A `D-4` diz que toda mudança de status
   avisa o comprador. → Recomendo: sim.
```

- The evidence is on the question. A question with no recommendation hands the
  person the research.
- A word that contradicts the glossary is contested the moment it appears, and
  the glossary changes in the same turn (`turystack-blueprint` › `DOC-13`).
- A choice hard to reverse, surprising later and made between real alternatives
  goes to Decisões (`turystack-blueprint` › `DOC-14`).
- The conversation ends when nothing can be asked. A branch the person leaves
  open keeps its marker, and only what depends on it waits.

## Checking it

```bash
pnpm --dir blueprint docs:check-unfilled && pnpm --dir blueprint build
npx --package @turystack/proof-mode-gates@^3.0.0 turystack-proof structure \
  --only docs-ids,docs-unfilled,docs-glossary
```

In any session that touched the docs, before calling it closed. A change that
touched the board runs its checks too (`04-board.md`).

## Never do

- One question per message, or a question the disk answers (`HRN-45`).
- Writing a question, or its options, on a page or into a task (`HRN-47`).
- Filling a gap with the most plausible answer (`HRN-26`).
- Overwriting the docs or a validated screen with a newer briefing (`HRN-7`).
- An id of its own for an event or a routine, instead of the rule that promises
  its outcome (`HRN-15`).
- Asking whether the product still works when our own infrastructure is down:
  it is no case of the product (`ARC-RES-9`).
