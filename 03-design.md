# Design — docs, contract and screen, in the mode the person picked

**Concept.** What gets built is decided before it is built, and a person says yes
to it once. In *building together* the docs, the contract, its mocks and the
screens move in the conversation, and the person validates by using them. In
*only talk* the conversation decides the requirements, the yes is to them, and
the person validates the screen when it is ready.

**Rules defined here:** `HRN-6` · `HRN-22` · `HRN-35` … `HRN-42` · `HRN-44` ·
`HRN-46` · `HRN-57` — the law is the *Invariants* table below. How a contract is
built is `turystack-architecture-pattern` › `ARC-CTR-9`; how a screen is composed,
`turystack-ux-pattern` and `turystack-frontend-pattern`.

## Invariants

| ID | Law | Class | Gate |
|---|---|---|---|
| HRN-6 | *Building together*, and a small change: docs, contract and mocked screen in the conversation, the person's validation, the frozen contract, the rest. *Only talk*: docs in the conversation, the one yes, every part, the person's validation. Nothing of a later step is written to get ahead. | constitutional | `manual` |
| HRN-36 | What the feature has decides how much of this applies: with a screen, all of it; an endpoint and no screen, docs and contract; a worker or an internal rule, docs alone, and the entity schema it needs is ordinary work. | constitutional | `manual` |
| HRN-37 | The docs, the contract, the mocks and the screens change in the same turn. Views that disagree validate nothing. | constitutional | `manual` |
| HRN-57 | In *only talk* the conversation ends in one message: the requirements, the test cases and the deliveries, for one yes; a question still open sits on the case it changes, with both results. After it nothing is asked: the agent designs by `turystack-ux-pattern`, opens the skills of each part, repeats the patterns the project already has, and lists at the end what it decided. | constitutional | `manual` |
| HRN-46 | Every action the feature brings is walked through its anatomy — permission, states, provider, event, consumers, impact, screen — each item proposed with the standard as its answer. The person refuses what they do not want; nobody has to remember one. | constitutional | `manual` |
| HRN-22 | The test cases are written before any backend: one situation and one result each, from the docs, never from the code. *Building together*: in `.review/cases/<feature>.json`, when the screen exists; one with a choice in it is a `decision`, and what every screen does is a `default`, read and not asked. *Only talk*: on the task, by their text, and the one yes answers them. | constitutional | `manual` |
| HRN-38 | A person validates by using the running screen, on the bar: they mark what is wrong and, in *building together*, answer every `decision` right or wrong, or add the one that is missing. A capture, a description or an agent's word is not a validation, and no agent writes `right`. | constitutional | `manual` |
| HRN-35 | The validation is owed before the backend and the complete frontend, with no case pending or wrong; a screen with no operation is owed it before its E2E; in *only talk*, before the delivery is `done`. | constitutional | `gate:plan-approved` · `gate:cases-approved` |
| HRN-39 | The contract freezes at the validation, at the commit the person saw, recorded on each task as `designValidatedBy`, `designValidatedAt` and `designValidatedCommit`. After it, a change of the contract is the person's to decide: the work that depends on it stops, the four move together, and `contractChangeApprovedBy` and `contractChangeApprovedAt` record the yes. In *only talk* nobody froze it: Framer reopens part 1, and what was built on it opens again after its gates. | constitutional | `gate:contract-frozen` · `gate:run-consistent` |
| HRN-40 | The Design is local: `pnpm design` runs on the developer's machine, and the Design page answers 404 outside development. | constitutional | `manual` |
| HRN-41 | Nothing of the Design reaches `main` before the API that makes it true: they are one branch and one pull request. | constitutional | `manual` |
| HRN-42 | The contract is permanent: every endpoint keeps its mock after it ships, so the app runs with no real API and the next feature starts the same way. The mock runtime keeps no real sort or filter; the use-case's database cases prove those. | constitutional | `manual` |
| HRN-44 | Every scenario of the contract is proved at the cheapest level that can be wrong. A `default` runs against the real API, in an e2e test whose title carries `@<audience>.<operationId>:default`. A refusal of the business is proved where it is decided, by a test of the use-case or the entity that asserts its code. A refusal of access is proved by one sweep per audience, over every operation. A `default` the API cannot produce is declared with its reason in `apps/api/e2e/scenarios.exempt.ts`. | constitutional | `gate:scenario-coverage` |

## The conversation

Architect holds it, with `turystack-product-discovery` (`HRN-55`): the problem,
the cases decided, and the flow the screens start from. None of it is asked
again; what is left are the decisions of the pages and of each action. In
*building together*, each answer moves the four at once:

```text
person     "o operador precisa dizer por que cancelou"

docs       domains/sales/order.mdx: the rule with its id, the criterion for the
           empty reason
contract   the cancel body gains `reason`, with its error code
mocks      `default` answers it; `invalid_reason` answers the error
screen     the confirmation gains the field and its error state
```

Decisions nobody took are asked in rounds (`02-docs.md`). Two agents work here,
on parts 1 and 2 of the delivery (`04-board.md`): Framer writes the contract and
the mocks, and Finisher the screen, first with no contract and then on the SDK
generated from it.
When `@turystack/react-ui` lacks a piece, the screen is solved with what exists
and the person is told what is missing (`HRN-27`).

**A need of a library shows up here.** A chart, a file, a search, a repeated
sale, a notice on the phone: open `06-catalog.md` in the same turn (`HRN-53`).
What is `always` or `when needed` with the need in sight is said, not asked. What
brings a service, an account or a cost goes in the round of questions, before the
screen promises it (`HRN-54`).

### The anatomy of an action

An action is every `:verb` on an entity and every delete. Walk it before the
round goes out; each line is a question with the answer already recommended, and a
project decision (`D-n`) that settles it is cited instead of asked:

| Item | The standard, recommended |
|---|---|
| Permission | its own, `<audience>:<resource>.<action>`, never update's (`turystack-backend-pattern` › `CTL-14`) |
| States | from which, to which: read from the entity's lifecycle |
| Repeated | the same request twice runs once when repeating it causes harm: `nestjs-idempotency`, never a key in the table (`06-catalog.md`) |
| Provider | when the entity is mirrored at one, it answers before the write; pending plus a consumer only when it is slow or confirms by webhook (`turystack-backend-pattern` › `UC-12`) |
| Event | its own, after the commit (`turystack-backend-pattern` › `EVT-3`) |
| Consumers | an e-mail to whom it affects, an audit row, the index refreshed: each a consumer, never a call in the use-case (`turystack-backend-pattern` › `EVT-4`) |
| Impact | `read` when it reaches more than the record or cannot be undone, `none` otherwise (`turystack-backend-pattern` › `CTL-9`) |
| Blocked by | `guarded` when a rule can refuse it, `none` when only permission can (`turystack-backend-pattern` › `ENT-9`) |
| Screen | where it is offered, what the confirmation shows, the reason when it is blocked |

**A lock over many actions** — the company is suspended, the terms were not
accepted — is not an item of each. It is one rule, of the domain that owns the fact,
written on that domain's page and enforced once: in the access guard when it holds
for a whole audience (`turystack-backend-pattern` › `CTL-18`). In *Blocked by*, each
action only cites its id, and the exceptions are listed on the rule.

A refused item is a decision too: "sem e-mail" goes to the action's *Efeitos*,
with the reason (`turystack-blueprint` › `DOC-15`).

## Only talk: the one message

```text
Cancelar pedido. É isto que eu vou fazer:

Requisitos
  SALES-4  um pedido enviado não é cancelado
  SALES-7  o valor volta inteiro até 24 horas; depois, menos a taxa
Casos de teste
  1. pedido pago, cancelo → fica cancelado e o estoque volta
  2. pedido enviado, cancelo → recusa e diz por quê
  3. dois cancelamentos ao mesmo tempo → um passa, o outro recusa
Entregas, nesta ordem
  T-12  Cancelar um pedido pago   contrato, tela, backend, E2E
  T-13  Estornar o valor pago     contrato, backend

Falta uma resposta sua, e ela muda o caso 4
  4. pedido pago com cupom, cancelo → o cupom volta a valer
     Se não: o cupom fica usado, e a SALES-8 (nova) diz isso.
     → Recomendo que volte: quem cancelou não usou o desconto.

Recomendo começar pela T-12: o estorno depende dela. Posso ir até o fim?
"Sim" aceita também o caso 4 como está.
```

The case with the question is written by the recommendation, so the yes covers it;
the other answer changes that case, its requirement and nothing else, and only those
come back. A question that would change the deliveries is not left for here: it
is asked in a round before. When each id is written on its page:
`turystack-product-discovery` › `DSC-13`.

The yes goes to `approvedBy` and `approvedAt` of every delivery in it. A
correction changes the message, not the mode. At the end the person gets the
screen, running, and what the agent decided on the way, a line each.

## What runs

```bash
pnpm design      # the frontends, the blueprint and the mock, with no real API
```

The person uses the app at its own address, where the bar is; `/design`, in the
blueprint, chooses which scenario each operation answers and resets the mock.

## The test cases, on the bar

In *building together*. The format and who writes which field are in the README of
`@turystack/react-reviewer`. What this flow asks of them:

- **Written from the docs**: each names in `covers` the rule or the criterion it
  comes from. One that comes from nothing is a decision nobody took: ask it.
- **In the person's words**, the ones on the screen, one short sentence.
- **Few.** What every screen does is `default`. A list nobody reads to the end
  was not answered.

| The person answers | The agent |
|---|---|
| **right** | nothing: it is work to be done now |
| **wrong** | fixes the screen, the docs or the case, whichever was wrong; it asks again |
| **a missing one** | writes it as a case, and the docs line it was missing |

A feature with no screen has no bar: the cases go with the docs, in the
conversation, and are written on the task (`04-board.md`).

## The yes

When no mark is open and every decision is right, the screen is validated. In
*building together* the list of deliveries goes in the same message, for the same
yes (`04-board.md`). The agent commits the state the person saw, when they let it commit, and records name,
date and commit. From there the contract — the entity schemas, each
`*.controller.contract.ts`, the API's `contract.ts` and `openapi/` — and the
screens are what gets built, not what gets discussed.

Finding later that the contract is wrong is normal, and it is never fixed in
place: what depends on it stops, the question goes to the person with what the
screen would have to change, and the four move together again.

## Never do

- In *building together*, a rule, a table or a use-case written while the screen
  is still open (`HRN-6`, `HRN-35`).
- In *only talk*, a question after the yes, or a new pattern where the project
  already has one (`HRN-57`).
- Changing a screen and leaving the docs or the mock for later (`HRN-37`).
- Taking a capture, or silence, for a validation (`HRN-38`).
- Writing the cases after the code, so they can only agree with it (`HRN-22`).
- Editing the contract to make a test pass (`HRN-39`).
- An action whose permission, event or e-mail nobody was asked about
  (`HRN-46`).
- Deleting a mock because its endpoint shipped (`HRN-42`).
