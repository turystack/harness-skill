# Board — one main task per scope, and its subtasks

**Concept.** The board exists for planning. Its tasks come out of what is already
decided — the docs, the cases, the conversation — each with the ids it satisfies
and the cases that prove it. An approved scope is one main task, divided into subtasks: the contract, the
pieces, the proof; a small
change is one flat task. The agent writes them; the person orders the list and
approves it once. What the project already says is pointed at, never copied.

**Rules defined here:** `HRN-16` · `HRN-60` · `BRD-1` … `BRD-12` — the law is the
*Invariants* table below.

## Invariants

| ID | Law | Class | Gate |
|---|---|---|---|
| HRN-16 | The tasks are derived in one pass from the docs' ids and the cases, and from the validated screen when there is one, and derived again when one of them changes, showing the difference first. No task is improvised. | constitutional | `manual` |
| HRN-60 | The pictures of a proof are versioned with their task, in `.board/evidence/T-n/`: whoever opens the board after the merge sees them. No `evidence/` at the root is versioned: no task shows it. A working list — `COVERAGE.md`, `COBERTURA.md`, `FORA.md` — is not versioned either; what has to last goes to the docs or the board. | constitutional | `gate:proof-not-versioned` |
| BRD-1 | The board is `.board`, at the root of the repository and in git, its captures included (`HRN-60`): `board.json`, whose `project` is the root `package.json`'s `name`, and one `tasks/T-n.json` per task, named after its id. It changes only through the harness, never by hand. The Board page reads it and stores nothing. | constitutional | `gate:task-shape` |
| BRD-2 | Every task covers rule and criterion ids the docs declares, and every id the docs declares is covered by a task that is not superseded. | constitutional | `gate:board-covers-spec` · `gate:task-shape` |
| BRD-3 | A task is `done` when it has a delivery whose report exists under `reports/T-n/` and is its own. Only a `done` task has deliveries, none dated before the work started. | constitutional | `gate:board-report-linked` |
| BRD-4 | Every id a task covers is in its delivery report, beside the test that proved it. | constitutional | `gate:rule-id-coverage` |
| BRD-5 | A task has its cases before any code. Each has a `TC-n` id unique on the board and the level it is proved at, its state, and says what it proves: a case of a screen by naming it on the bar (`from`), any other by its text and the id it proves. | constitutional | `gate:task-cases` · `gate:task-shape` |
| BRD-6 | Only a case a person answered right, or a default, is in a task. The answer is read from the bar's file; pending, wrong or reworded since, it holds the task. In *only talk* the case is written on the task and the yes to the list answers it. | constitutional | `gate:cases-approved` |
| BRD-7 | A task has a title; an intent, in one sentence; an owner, by git name and never an e-mail; what it touches, by name; an impact in the product's words, as lists of data, operations, effects, screens and scheduled; its evidence in `evidence/T-n/`; `dependsOn` naming live tasks with no cycle, `done` before what they hold starts (`HRN-59`); and `blockedBy` when it is `blocked`. It never says which class or path implements it. | constitutional | `gate:task-shape` · `manual` |
| BRD-8 | A person orders the list and approves it once: `approvedBy` and `approvedAt` on each, before any task on it starts. In *building together* parts 1 and 2 are the conversation, or part 4 when the delivery has no operation, and the approval comes before the others. A task added or changed later is approved again, alone; in *only talk* it is listed at the end instead. | constitutional | `gate:plan-approved` |
| BRD-9 | Nothing is deleted. A task that no longer makes sense becomes `superseded` and names its successor; `done` is final, and a change to it is a new task; the history only grows. | constitutional | `gate:board-continuous` |
| BRD-10 | A delivered task's report shows, for every phase its impact implies, evidence or `n/a` with the reason. | constitutional | `gate:phase-evidence` |
| BRD-11 | A main task is one approved scope, whole (`HRN-61`), and its `subtasks` are: one `contract`, the pieces of the implementation (`backend` and `frontend`, as many as the work has), one `e2e`, the last. A subtask has an `id`, `T-12.3`, a `title` in the product's words, and a piece has its `places`, the folders only it writes while others work. A piece starts after the contract is `done`; the proof, after every piece is. One is `done` only with a green report of its own gates, newer than its last start, and one that starts again opens the ones built on it. | constitutional | `gate:delivery-parts` |
| BRD-12 | A delivery has the `mode` the person picked and the `size` the discovery gave it. A medium or large task, with parts or not, names in `discovery` the row of *Por que existe* the discovery wrote (`turystack-blueprint` › `DOC-21`). | constitutional | `gate:delivery-parts` |

## Where it lives

```text
.board/
├── board.json         { "schema": "turystack.board/3", "project": "<name>" }
├── tasks/T-<n>.json   one task per file, named after its id
├── evidence/T-<n>/    screenshots, videos and gifs of the result, in git (HRN-60)
└── reports/T-<n>/     the delivery's report, and <part>.json for each part
```

One file per task, so two people never write to the same one. In a merge:

- The same file on both sides is one number given to two tasks: the one not on
  the default branch yet takes the next free number, its cases too.
- The same task changed on both sides: `history`, `deliveries` and `evidence`
  keep the entries of both, by date. `owner`, or a text with two versions: ask.
- A file with a conflict stays out of the Board page, which names it.

## Cutting the work

**What the person approved in one conversation is one main task** (`HRN-61`), with
every operation, rule, screen and effect in it. A big scope means more pieces
side by side, not more main tasks. A piece is cut by place, a domain, an app, a
platform, small enough for one short agent, and never holds an E2E.

| What there is | Task |
|---|---|
| everything the person approved, one operation or fifty | one main task, with its subtasks |
| a small change, or a rule alone | one flat task, with no `subtasks` |
| an event, a routine | none: it goes in the impact of what needs it |
| an operation made of others | none: the same main task, in the same contract |
| something the person asks for later | a new scope, so a new task; `dependsOn` when it needs this one |

## The parts of a delivery

| # | `part` | Exists when the impact has | After | Leads | Its gates |
|---|---|---|---|---|---|
| 1 | `contract` | operations | — | Framer | typecheck, structure |
| 2 | `frontend-draft`, the frontend without contract | screens and operations, in *building together* | — | Finisher | typecheck, structure |
| 3 | `backend`, one or more pieces | data, operations, effects or a schedule | 1 | Framer | typecheck, structure, tests |
| 4 | `frontend`, one or more pieces | screens | 1, 2 | Finisher | typecheck, structure, tests |
| 5 | `e2e`, of the API and of the screens, with the proofs | operations, effects, a schedule or screens | 3, 4 | Commissioner | E2E |

*After* is the order inside the delivery. What another one holds, by `dependsOn`,
is `HRN-59` (`05-implementation.md`): never parts 1 and 2.

```bash
turystack-proof run --task T-12 --part T-12.2   # one piece, only its places: writes reports/T-12/2.json
```

Parts 3 and 4 are code only, and run at the same time: a typecheck or a build, the
structure and the tests of what changed. Every E2E, the browser, the simulator
and the emulator belong to part 5, opened once, when all the code of the scope is
written (`HRN-18`).

It reads only the places of the piece, so the code another agent is writing does
not hold it. On the finished delivery every rung runs once, on what
the delivery changed and what depends on it (`turystack-proof-mode` › `DLV-6`).

A task covers as many ids as it proves, written one by one or as a range,
`"SALES-1..SALES-24"`. A system built before its board, or a module delivered
whole, is **one task for all of it**:

```bash
turystack-proof board-cover --task T-1 --write
```

It puts on the task every id the docs declare and no other task covers. A range
holds what existed when it was written: an id declared later asks for a task of
its own. New work is never cut this way.

One task per screen hides the rules; one per endpoint is a board only an engineer
reads. Put first what is most likely to be wrong.

## A task

```json
{
  "id": "T-12",
  "title": "Cancelar um pedido pago",
  "owner": "Ana Lopes",
  "status": "doing",
  "mode": "talk", "size": "medium", "milestone": "Pedidos",
  "discovery": "blueprint/content/domains/sales/index.mdx#Cancelar um pedido",
  "subtasks": [
    { "id": "T-12.1", "part": "contract", "title": "O contrato", "status": "done",
      "startedAt": "2026-10-20T13:00:00.000Z", "doneAt": "2026-10-20T13:20:00.000Z" },
    { "id": "T-12.2", "part": "backend", "title": "Cancelar o pedido", "places": ["domains/sales", "apps/api/src"],
      "status": "doing", "startedAt": "2026-10-20T13:21:00.000Z" },
    { "id": "T-12.3", "part": "frontend", "title": "O pedido no console", "places": ["apps/console"],
      "status": "doing", "startedAt": "2026-10-20T13:21:00.000Z" },
    { "id": "T-12.4", "part": "frontend", "title": "O pedido no celular", "places": ["apps/store/ios"], "status": "open" },
    { "id": "T-12.5", "part": "e2e", "title": "E2E e provas", "status": "open" }
  ],
  "intent": "O operador cancela um pedido pago e os itens voltam ao estoque.",
  "touches": {
    "apps": ["console"], "apis": ["console"], "domains": ["sales"],
    "consumers": ["return-stock"], "schedules": [], "events": ["order_cancelled"]
  },
  "covers": ["SALES-4", "SALES-AC-3"],
  "impact": {
    "data": ["o pedido guarda quando foi cancelado"],
    "operations": ["cancelar um pedido, com a permissão de cancelar"],
    "effects": ["order_cancelled devolve os itens ao estoque"],
    "screens": ["detalhe do pedido: a ação Cancelar"],
    "scheduled": []
  },
  "cases": [
    { "id": "TC-31", "text": "um pedido pago é cancelado e o estoque volta",
      "proves": "SALES-AC-3", "level": "unit",
      "state": "passed", "test": "domains/sales/src/cancel-order.test.ts" },
    { "id": "TC-32", "text": "dois cancelamentos ao mesmo tempo: um passa, o outro recusa",
      "proves": "SALES-4", "level": "database", "state": "planned" }
  ],
  "evidence": [
    { "kind": "image", "file": "evidence/T-12/cancel.webp", "caption": "pedido cancelado" }
  ],
  "designValidatedBy": null, "designValidatedAt": null, "designValidatedCommit": null,
  "approvedBy": "Ana Lopes", "approvedAt": "2026-10-20",
  "dependsOn": [], "blockedBy": null, "supersededBy": null,
  "history": [
    { "at": "2026-10-20", "by": "harness", "status": "open" },
    { "at": "2026-10-20", "by": "harness", "status": "doing" }
  ],
  "deliveries": []
}
```

- `id`, `title` and `places` are owed when a part has several items. A new piece
  goes after the others, before the proof: in the middle it would change their ids.
- `mode` is `together` or `talk`; `size` is `small`, `medium` or `large`. A flat
  task has no `mode`, and no `size` when it is small.
- `run-event` moves the parts and their task to `doing` (`05-implementation.md`);
  nobody types a part's status. A flat task the agent moves, once approved.
- In *building together*, a case of the screen is only its link:
  `"from": ".review/cases/orders.json#cancel-paid"`. Its text, its answer and its
  ids are read from the bar's file.
- Any other case — a race, a redelivery, or all of them in *only talk* — is
  written on the task, and the person reads it with the list.
- `owner` is the `git config user.name` of who answers for the task, never an
  e-mail. The Board filters by it.
- `touches` names where the work lands: the apps, the APIs by audience, the
  domains, and each consumer, schedule and event. All six lists, empty when none.
- A case is `planned`, `passed` or `failed`, and `test` is the file that proves
  it. A task is delivered with every case `passed`.
- `evidence` shows the result: `kind` is `image`, `video` or `gif`, `file` is in
  `evidence/T-n/`, `caption` is a few words. A video or a gif has a `poster`, the
  still for who asks for less motion. Keep each file under 1 MB. The files go in
  the same pull request as the task (`HRN-60`).
- `level` is `unit`, `database`, `component` or `e2e`: the cheapest that proves it
  (`turystack-architecture-pattern` › `ARC-TST-9`). A refusal by a rule is `unit`, a race or
  a filter is `database`, a state of the screen is `component`; `e2e` is left for
  the path from end to end.
- The impact decides which parts and which phases there are (`05-implementation.md`). Its rules are the
  ones in `covers`; listing them again is not needed.

## The list, in front of the person

One message: the whole scope as one task, a line for each thing it delivers, with
what the person has not read yet and a recommendation. In *only talk* it is the one message
of `03-design.md`. In *building together* it comes with the validated screen:

```text
T-12  Cancelar e estornar um pedido pago. Os casos da tela você já respondeu.

- Cancelar um pedido pago   SALES-4, SALES-AC-3
  + sem tela: dois cancelamentos ao mesmo tempo, um passa e o outro recusa
- Estornar o valor pago     SALES-7

T-12.1 contrato · T-12.2 pedidos e estorno · T-12.3 console · T-12.4 E2E e provas

Com o seu sim eu começo.
```

The yes goes to `approvedBy` and `approvedAt` of the task.

## Changing it

```text
open → doing · blocked · superseded          blocked → open · doing · superseded
doing → blocked · done · superseded          done, superseded: final
```

When the docs, the screen or an answer changes, derive again and show the
difference: `+` a new task, `~` one that covers something else, `⊘` one
superseded. Then:

```bash
npx --package @turystack/proof-mode-gates@^3.0.0 turystack-proof structure \
  --only task-shape,board-covers-spec,board-continuous,task-cases,cases-approved,plan-approved,delivery-parts
```

## Never do

- Tasks from the look of the screens instead of the ids of the docs (`HRN-16`).
- Copying a case of the bar, or its answer, into the task (`BRD-5`, `BRD-6`).
- A pending or wrong case in a task (`BRD-6`).
- A scope cut into several main tasks: by layer, by operation, by release or by
  size (`HRN-61`).
- A second contract, a second proof, or an E2E inside a piece (`BRD-11`).
- Asking for an approval per task, or for the plan and the cases apart
  (`BRD-8`).
- Naming a class, a path or a hook in a task (`BRD-7`).
- Deleting a task, or reopening a delivered one (`BRD-9`).
