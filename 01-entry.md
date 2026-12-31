# Entry — what changes?

**Concept.** A request is put on a path by what it changes, not by how big it
looks. The path is said before anything is done, in one or two sentences, so the
person corrects a wrong one while it still costs nothing.

**Rules defined here:** `HRN-1` · `HRN-4` · `HRN-5` · `HRN-20` · `HRN-21` ·
`HRN-52` · `HRN-55` · `HRN-56` — the law is the *Invariants* table below.

## Invariants

| ID | Law | Class | Gate |
|---|---|---|---|
| HRN-52 | Every request takes one of three paths, by what it changes: the product, only the look or the words, or only the code. The first message says which one and why; the person corrects it. A request with more than one is split, each part on its own path. When a change on one of the last two turns out to change the product, it stops and moves to the first. | constitutional | `manual` |
| HRN-55 | On the path of the product, a new product or feature, or a change of medium or large reach, opens `turystack-product-discovery` before the docs, the contract and the screen; the size is decided there, by what the change reaches, and the task keeps it with the row the discovery wrote (`BRD-12`). A small one goes straight on, and the first message says so. | constitutional | `manual` |
| HRN-56 | A conversation about a feature starts with the mode, *building together* or *only talk*: the person picks it once, with the agent's recommendation and its reason, and it holds for every delivery of the feature. A small change has no mode. | constitutional | `manual` |
| HRN-1 | No implementation of the product starts before its docs answers what the task touches and its board exists. A project with neither has a step before the path, never an exception to it. | constitutional | `gate:bootstrap-complete` · `manual` |
| HRN-4 | What exists is read from the disk — the docs, the board, the contract, the code — never from what the conversation says exists. | constitutional | `manual` |
| HRN-5 | The person picks the work. With no request, the harness lists what is open and waits. | constitutional | `manual` |
| HRN-20 | An audit reports the difference between the ids the docs declares and the deliveries that claim them. It never edits the docs to match what was built. | constitutional | `manual` |
| HRN-21 | A defect is a difference from something decided: its test names the rule or the criterion it restores. When nothing was decided, it is not a defect yet — it is a decision, and it takes the path of the product. | constitutional | `manual` |

## The three paths

Ask it of the request, from the top, and stop at the first yes:

| Ask | Path | Starts at |
|---|---|---|
| Would a person using the product, or the docs, notice that it **does** something else? A rule, a limit, a state, a field, a permission, an e-mail, a new screen or action, an endpoint | **the product** | `turystack-product-discovery` when it is new or reaches far (`HRN-55`), in the mode the person picked (`HRN-56`), then `03-design.md` |
| Does it only change how something already there **looks or reads**? | **the look or the words** | the screen |
| Is it only **how the code does** what was already decided? | **the code** | the test that fails, or the measure |

```text
O produto muda, e mexe com dinheiro: cobrar pela segunda entrega é uma regra nova.
Como você quer participar?
1. Construindo junto: contrato e tela nascem aqui e você valida antes do backend.
2. Só conversa: decidimos os requisitos, você diz um sim, e vê a tela pronta no fim.
Recomendo a 1: a tela muda o que se cobra, e errar nela sai caro.

O produto muda, mas é pequeno: o limite de fotos passa de 5 para 10.
Começo pela documentação e pela tela; você valida na barra antes de eu fazer a API.

Só o visual: o botão passa para o azul do tema em Pedidos. Mudo direto na tela e
você confere na barra.

Só o código: a SALES-7 diz 5 pedidos no plano Grátis e o sistema aceita o sexto.
Escrevo o teste que falha, corrijo e mostro ele passando.
```

- **Which mode to recommend.** *Building together* when the screen is new to the
  product, or the rules are still being found by looking at it. *Only talk* when
  the project already has a screen like it, or there is no screen.
- **A word can be a rule.** "Cancelar" to "Encerrar" on one button is words;
  when the glossary changes with it, it is the product.
- **A look can be the theme.** A colour asked for one button that belongs to every
  button is a change of the theme, once.
- **A defect and a new rule together.** "It charged twice, and it should also give
  a discount": two lines in the first message, the fix on the path of the code and
  the discount on the product's. The fix never waits for the rule.
- **A defect with no rule.** "It should not let me" and the docs says nothing:
  ask, write the answer in the docs with its id, and only then fix (`HRN-21`).
- **No task on the board** for the last two paths. The test, the measure or the
  approved mark is the record.

## A step before the path

These arrive with the product half decided somewhere else. The path is the
product's, after one step: writing the docs that is missing (`02-docs.md`).

| What arrives | What the docs is written from |
|---|---|
| a new project | the conversation, led by Architect with `turystack-product-discovery` |
| a design, a briefing, documents | the file, opened, and the conversation for what it does not say |
| an approved prototype | the prototype: its screens are validated as they are, once their cases are answered on the bar |
| a system that already exists | its code, tables and screens — a person corrects what came out of them |

Only what is about to be touched has to be complete. A large system is not
documented whole before the first change.

## Marks on the bar

`@turystack/react-reviewer` puts a bar on every screen in development. A person
marks any part of a screen and writes what is wrong; the marks are a request
like any other. Read the closed rounds in `.review/` as the package's README
says, put **each mark** on its path, and say how they were split:

```text
12 marcas. 9 só visual ou texto: faço agora. 2 defeitos: corrijo com teste.
1 muda o produto (a nº 7 pede desconto por grupo): começo pela documentação dela.
```

A mark is `resolved` with a screenshot of each screen touched, and only the
person writes `approved`. With more than one person marking, the files are
versioned with the project; a conflict is resolved by the agent keeping both
sides' marks and answers, and asking when two people answered the same thing
differently.

## Asked for no path

- **Audit** — are these ids implemented? Compare the ids the docs declares with
  the deliveries that claim them, and answer per id: proved, proved on one
  entrance only, or not built. Code that does what the docs does not say is a
  question for a person (`HRN-20`). What is missing becomes a request.
- **Review** — Certifier, with `turystack-code-review`, on whatever the person names.
- **"What is open?"** — `turystack-proof next` lists it, with what holds each
  task. Show the list and wait (`HRN-5`).

## Never do

- Documenting or drawing a new feature exactly as it was asked, with its problem
  and its edge cases never questioned (`HRN-55`).
- Asking the mode again in the middle of the feature, or for a small change
  (`HRN-56`).
- Starting with no path said, or asking which path instead of saying one
  (`HRN-52`).
- Growing a visual change into a new behaviour on the way (`HRN-52`).
- Fixing a behaviour nobody decided by choosing it in the code (`HRN-21`).
- Sending a small change of the product down the code path because it is small
  (`HRN-52`).
- Editing the docs so an audit comes out green (`HRN-20`).
