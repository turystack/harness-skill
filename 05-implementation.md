# Implementation — two main agents, one review per delivery

**Concept.** What gets built here was already decided; what is left is making it
true. A delivery goes part by part, the contract first and alone, each on the
green gates of the one before, with one agent on the backend and one on the
screens. When every rung is
green on what the delivery changed, Certifier, who did not write it, reviews the delivery once.

**Rules defined here:** `HRN-18` · `HRN-19` · `HRN-27` · `HRN-29` · `HRN-30` ·
`HRN-33` · `HRN-34` · `HRN-43` · `HRN-51` · `HRN-58` · `HRN-59` — the law is the
*Invariants* table below.

## Invariants

| ID | Law | Class | Gate |
|---|---|---|---|
| HRN-59 | The contract is the first thing of every delivery that changes an operation: its routes, bodies, answers, errors, `can`, permission and mocks, with the OpenAPI and the SDK generated. An instruction names one part, so who writes the contract ends there and the backend is another instruction. With the contract `done`, the backend and the screens go at the same time, the screens on the mocks until the API exists. `dependsOn` never holds the contract nor the draft; it holds the frontend only until the contract of each dependency is `done`, or the whole of one that has no contract, and everything else until the whole of it is. Among the approved deliveries, every contract that may start is handed out before any other part. | constitutional | `gate:task-shape` · `manual` |
| HRN-29 | At most two main agents work at a time: Framer leads the contract and the backend, Finisher the frontend; Commissioner takes the screen E2E when both are done. A small change uses only the agent of its area. Each opens the skill of what it is about to write, always, gets a short instruction that starts with its name, ends when its part ends, and answers with the laws it applied and the evidence, never "done". Foreman, the session, hands out the work and writes no code. | constitutional | `manual` |
| HRN-58 | More subagents are offered once, with the mode, showing how the files would be split and the agent's recommendation. Without a yes, there are only the main ones. | constitutional | `manual` |
| HRN-18 | The parts open in the order of `04-board.md`, and inside the backend the phases run in one order: data, domain, routes, async, contract, e2e. Each is green before the next. On a screen, web or app, the whole code comes first, with its unit and component tests: a browser, a simulator or an emulator opens once, in part 5, after everything it validates is written. What fails there is fixed, and only that runs again. The Design the person looks at on the bar stays open to them (`HRN-38`). Which ones run comes from the impact, never chosen. | constitutional | `manual` |
| HRN-19 | A decision found missing goes to the person, returns to the docs with an id, and the task covers it. The agent never decides it in the code, and what does not depend on it goes on. In *only talk*, after the yes, the agent takes its own recommendation, writes it in the docs with its id, and lists it at the end. | constitutional | `manual` |
| HRN-27 | A project uses the Turystack libraries as they are: it never changes, copies, completes or proposes a change to one. What `@turystack/react-ui`, or any other, lacks is solved with what exists, and the agent tells the person what is missing, with a recommendation. A project primitive — the app's `src/ui/`, or `packages/web-ui` when several apps need it — is built only when the person asks for it, by Finisher. The components of a feature, made of react-ui pieces, are ordinary work. The theme is `packages/theme`. | constitutional | `manual` |
| HRN-30 | A failure goes to the agent that owns its cause, not to whoever saw it. After the third time on the same delivery the work stops, and a person decides with what was tried in front of them. | constitutional | `gate:run-consistent` · `manual` |
| HRN-34 | One delivery is one branch and one pull request, the Design and its API together. It is whole — never half an operation, never split by layer — and small enough to be read: a feature too big for that is cut into deliveries, by operation. Agents working at the same time write different files. | constitutional | `gate:run-consistent` · `manual` |
| HRN-51 | Every delivery, of any path, is reviewed once by Certifier, with `turystack-code-review`, after its gates are green and never by who built it. What it proves wrong goes to the owner of the part; then only the fix is read again. A task's delivery names the review, and it ends `clean`. | constitutional | `gate:delivery-reviewed` · `manual` |
| HRN-43 | What a delivery taught becomes a gate when a machine can see it, otherwise one short law in the skill that owns it. It is proposed once, at the end, and the person decides; it is never a note kept in a session. | constitutional | `manual` |
| HRN-33 | A run is recorded whenever work is handed to an agent, on any path, before the agent starts, with what it is doing. Its state is `run.json`, written by `turystack-proof run-event` alone, and `turystack-proof status` shows who works, on what, who finished and who waits. | constitutional | `gate:run-consistent` · `manual` |

## The agents

| Agent | Part | Skills it opens | Closes with |
|---|---|---|---|
| **Foreman** | the session: talks to the person, hands out the work, sends each failure to its owner, writes no code | this one | every part closed, the delivery reviewed |
| **Architect** | product: the conversation of both modes, the requirements and the open decisions, each question with its recommendation | `turystack-product-discovery`, `turystack-blueprint` | the docs written with their ids, nothing left to decide |
| **Framer** | leads parts 1 and 3, the contract and the backend; alone, it does the part of the four below too | `turystack-backend-pattern`, and the skill of each of the others when it does their part | the report of its part green |
| **Mason** | data: tables, entities, migrations | `turystack-modeling-pattern` | the migration and the entity tests green |
| **Plumber** | routes and events | `turystack-backend-pattern` | the routes and the handlers green in e2e |
| **Inspector** | security: who reaches what, across organizations and permissions | `turystack-architecture-pattern` | a report per route and handler, with file and line |
| **Surveyor** | contract and mocks in the Design; later, the real API equal to them | `turystack-architecture-pattern`, `turystack-backend-pattern` | the SDK generated, the real OpenAPI equal to the frozen contract |
| **Finisher** | leads parts 2 and 4, the screens | `turystack-ux-pattern`, `turystack-frontend-pattern`; `turystack-frontend-primitives-pattern` when the person asked for a primitive | the report of its part green |
| **Commissioner** | part 5, the screens on the real API | `turystack-backend-pattern` and `turystack-frontend-pattern`, their testing sections; for an app, `native-testing` | the report of its part green, and the proof of the delivery: a capture of each screen touched, in `evidence/T-n/` |
| **Certifier** | the closing review, never of what it built | `turystack-code-review` | the review saved, and `clean` |

Mason, Plumber, Inspector and Surveyor work apart only when the person accepted
more subagents (`HRN-58`). Without Inspector, Framer reads who reaches each route
and handler before it closes the backend, and Certifier reads it again. Where the
tool has no subagents, the session does each part under that agent's name, with
the same skill open.

The e2e setup compares the real OpenAPI with the frozen contract before any case
runs (`ARC-CTR-11`): that is what closes the contract.

### Offering more subagents

Once, in the same message as the mode, and only when the split is real:

```text
Trabalho com dois agentes: Framer no backend, Finisher na tela.
Posso pôr mais dois, cada um só nos arquivos dele:
  Mason      packages/database, domains/sales/src/entities
  Inspector  só lê: quem alcança cada rota
Recomendo ficar com dois: a entrega é pequena, e dividir custa mais do que ganha.
```

### What a library lacks

The screen is solved with what `@turystack/react-ui` has: another component, a
composition, a simpler arrangement. Finisher then says what is missing, and the
person decides:

```text
react-ui não tem um quadro com colunas para arrastar. Usei a Table com o filtro de
situação, e a tela está pronta. Recomendo ficar assim. Se quiser o quadro, eu crio
um do projeto em src/ui/.
```

### The instruction

Short, the name first, then the skill, and one part (`HRN-59`). Only what the
agent cannot find on its own. The contract:

```text
Framer · contract of cancel an order
Open turystack-backend-pattern before writing.
Part: 1, contract of T-12 "cancelar um pedido pago", and nothing after it.
Docs: blueprint/content/domains/sales/order.mdx › SALES-4, SALES-7, SALES-AC-3.
Write: route, body, answer, errors, can, permission, mocks; generate the OpenAPI
and the SDK.
Work by turystack-proof-mode: gates per slice, then run --task T-12 --part contract.
Answer: files, laws applied by id, what you could not decide.
```

The backend, once the contract is `done`, beside the screens:

```text
Framer · cancel an order
Open turystack-backend-pattern before writing.
Part: 3, backend of T-12 "cancelar um pedido pago".
Docs: blueprint/content/domains/sales/order.mdx › SALES-4, SALES-7, SALES-AC-3.
Already there: ReleaseStockUseCase. The contract is done; do not edit it.
Work by turystack-proof-mode: gates per slice, then run --task T-12 --part backend.
Answer: files, laws applied by id, each case beside its test, what you could not
decide.
```

The description given to the tool that starts the agent is that same first line,
`Framer · cancel an order`: it is what the person sees in the terminal.

A correction is a new agent with a small instruction, not the old one with
everything it already read.

## Which phases run

| Impact not empty | Phases |
|---|---|
| `data` | data |
| `operations` | domain · routes · contract |
| `effects` | domain · async |
| `screens` | contract · e2e |
| `scheduled` | async |
| a rule in `covers` | domain |

A phase the impact implies and that has nothing to do is `n/a`, with the reason
(`BRD-10`). `turystack-proof-mode` runs what is inside a phase.

## The three paths, built

| | The product | The look or the words | The code |
|---|---|---|---|
| Agents | Architect, then Framer and Finisher side by side, then Commissioner; a flat task, the one of the area | Finisher | the one of the area |
| Proof | the task's cases, the report | a capture before and after, the person's check on the bar | the test that failed and now passes, or the measure before and after |
| Record | the task on the board | the mark, `approved` | the test, naming the id it restores |
| Gates | those of each part, then every rung once, on what the delivery changed | format to test, on what was touched | format to coverage, and e2e when it touches a route or a handler, on what was touched |
| Review | Certifier, once | Certifier, once | Certifier, once |

## A need in the middle of the work

Before writing plumbing — a cache, a lock, a retry, an upload, a key that stops a
repeat — the agent opens `06-catalog.md`. The library is there and the need is
real: it is used, and installed in this same delivery (`HRN-53`). It brings a
service, an account or a cost: the work that depends on it stops and the question
goes to the person (`HRN-54`). The answer names each library that came in, and
the sign that brought it.

## When something is missing

In *only talk*, after the yes, this is `HRN-19`'s last sentence. Otherwise what
does not depend on the answer goes on. The question goes to the person with
its recommendation (`02-docs.md`), the answer goes to the docs with its id, the
task gains the id, and a case if it needs one. When the answer changes the
contract, it is `HRN-39`. A failure of the same kind for the third time means the
docs, the case or the cut is wrong; a fourth attempt does not find out which.

## Closing a delivery

1. **The gates**, every rung once, when every part is `done`, on what the
   delivery changed and what depends on it: `turystack-proof run --task T-12`. No
   agent runs the whole project, not even here: that is the pipeline's, at night
   (`turystack-proof-mode` › `DLV-6`).
2. **The review.** Certifier: a fresh agent with `turystack-code-review`, the branch and
   the docs pages. It decides how deep to go by size and risk. Its JSON is saved
   as `reports/T-12/review.json`, and the text is shown to the person.
3. **What it found.** Critical and high go to the owner of the part, starting from
   a test that fails. A defect no case covers comes with the case it lacks; the
   person answers it first.
4. **The screen.** In *only talk*, the person validates it now, on the bar; a mark
   is step 3 again. Its name, date and commit go to the task (`HRN-39`).
5. **The board.** The task gets its cases `passed` with their `test`, the result
   in `evidence`, `{ "at", "report", "review" }` in `deliveries`, and `done` in its
   history.
6. **What repeated.** At most a line or two: the gate or the law it asks for
   (`HRN-43`).

On the other two paths there is no board: steps 1, 2 and 3, and the answer to the
person. A release number, a stage or a migration run is asked for, never assumed.

## Who is working

Foreman records the work as it hands it out (`HRN-33`), so the person can always
see it:

```bash
turystack-proof run-start --task T-12 --branch <branch>
turystack-proof run-start --title 'the button is blue' --branch <branch>   # no task: prints W-1
turystack-proof run-event --task T-12 --agent framer --kind start --part backend --doing 'cancel an order'
turystack-proof run-event --task T-12 --agent framer --kind finish         # on the part's green report
turystack-proof status
```

Who leads no part, such as Certifier or the agent of a flat task, finishes on a
command it ran and a file it left; then Foreman closes:

```bash
turystack-proof run-event --task T-12 --agent certifier --kind start --doing 'the closing review'
turystack-proof run-event --task T-12 --agent certifier --kind rung --rung structure -- turystack-proof structure
turystack-proof run-event --task T-12 --agent certifier --kind evidence --evidence-kind report --ref .board/reports/T-12/review.json
turystack-proof run-event --task T-12 --agent certifier --kind finish
turystack-proof run-event --task T-12 --agent foreman --kind close --pr <url>
```

```text
━━━ 🏗  acme ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Deliveries  ████░░░░░░░░░░░░░░░░  2 of 13
  🔵 3 working   🟡 0 wait for you   🔴 0 failed   ✅ 2 done

🔵 T-12  Cancelar um pedido pago                   ██░░░░░░░░  1/5 · talk · Pedidos
   ├─ ✅ 1 contract                   🔨 Framer        done · took 20m
   ├─ 🔵 2 frontend without contract  🎨 Finisher      the cancel dialog · for 32m
   ├─ 🔵 3 backend                    🔨 Framer        cancel an order · for 12m
   ├─ ⚪ 4 frontend                   🎨 Finisher      after 2
   └─ ⚪ 5 screen E2E                 🧪 Commissioner  after 3 and 4

👷 Working now
   🎨 Finisher  W-1 the button is blue  painting the button · for 3m

📋 Next
   ⚪ T-13  Plano pela loja  contract ready to start · backend after T-12
```

🔵 at work · ✅ done · ⚪ open · 🟡 waits for the person, or blocked · 🔴 failed.

`--doing` is what the panel shows: a few words, in the person's terms. Starting a
part, and finishing it, moves it on the board. On a flat task a Framer that covers
more says it, `--covers mason plumber surveyor`. Who its impact gives no work is
`n/a` from `run-start`; who it calls for and has nothing to do is `na`, several at
once with one reason: `--agent inspector surveyor --kind na --reason <r>`.
Certifier always reviews. `turystack-proof --help` has the other events.

The status is in the terminal and nowhere else, always the output of `status`,
never written from memory. Foreman shows it when the person asks and, unasked,
when something changes: work started, a part ready, a failure, something that
waits for the person, the end. In long work, every ten minutes if it moved.

## Never do

- An agent writing before its skill is open, or answering with no law and no
  evidence (`HRN-29`).
- The contract and the backend in one instruction, or a contract waiting for
  another delivery's backend (`HRN-59`).
- A third main agent, or a subagent nobody accepted (`HRN-29`, `HRN-58`).
- The backend or the complete frontend on a contract whose gates are red
  (`HRN-18`).
- Building a primitive nobody asked for because react-ui lacks a component, or
  leaving out that it lacks one (`HRN-27`).
- An agent at work that `turystack-proof status` does not show (`HRN-33`).
- Deciding a missing rule because the task was nearly done (`HRN-19`).
- Writing by hand what a library of the catalogue does (`HRN-53`).
- Dropping a case because it was hard to prove, instead of asking who answered it
  (`BRD-6`).
- Certifier reviewing what it built, reviewing by phase, or reviewing twice what
  did not change (`HRN-51`).
- A mechanical mistake turned into a sentence instead of a gate (`HRN-43`).
