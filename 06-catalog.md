# Catalog — which library answers a need

**Concept.** Most of what looks like missing plumbing already has a library that
does it. When a need appears, in the conversation or in the code, this section
says whether to use one, which, and whether to ask first.

**Rules defined here:** `HRN-53` · `HRN-54` — the law is the *Invariants* table
below. How each library is used in the code belongs to the pattern skills, and
its options to its own documentation.

## Invariants

| ID | Law | Class | Gate |
|---|---|---|---|
| HRN-53 | A need the catalogue answers is answered by its library, at the level its card says. `always` is used without asking. `when needed` is mandatory once the need is real and stays out while it is not: nothing the library does is written by hand or taken from another package. A need is real when somebody can point at its sign today. | constitutional | `gate:library-card` · `manual` |
| HRN-54 | What brings a new service, account or cost — Redis, OpenSearch or Elasticsearch, WhatsApp, push, realtime, automatic translation by an AI, publishing on AWS — waits for a person. The agent stops, shows what the project already has that answers it, and recommends; the yes is a decision of the project's docs (`turystack-blueprint` › `DOC-14`) that names the infrastructure. | constitutional | `gate:infrastructure-approved` |

## The three levels

| Level | What the agent does |
|---|---|
| **always** | uses it, and asks nothing |
| **when needed** | looks for the sign in *The need*. It is there: the library is mandatory, installed in the same change. It is not: the library stays out, and nothing is prepared for it |
| **with an ok** | asks, with the question below, and works on what does not depend on the answer |

A library can be `always` or `when needed` and have one part that asks: the
*Needs* column names it, *with an ok*. Everything else of the library is used at
its own level.

**The sign is a fact, not a forecast.** "The list takes 3 s with its index in
place", "the docs promises the receipt once", "the person sends a photo". Not
"it will grow", "it is safer", "in case we need it".

**Real, and not installed yet.** Installing it is part of the work:
`turystack add <audience|domain|dynamodb|redis|search-index>` brings the
infrastructure with it where there is a command, `redis` only after the ok. When it
cannot be done now, the risk is written as open in the answer and in the docs; it
is never covered by a home-made version. A request that runs twice, above all, is
never stopped by a key in a table (`ARC-IDM-6`).

## Asking for the ok

One question, in the round of the moment (`02-docs.md`): the sign, what the
project already has, what the new thing costs, the recommendation.

```markdown
1. **Placar com Redis?** O placar muda dez vezes por segundo e cada tela aberta
   lê de novo. O DynamoDB, que o projeto já tem, responde a tempo, mas cobra por
   leitura. O Redis cobra por mês e é mais um serviço para cuidar.
   → Recomendo: não. Guardar o placar na memória da API por 1 segundo resolve.
```

The yes goes to Decisões, with the line the gate reads. Several infrastructures
in one decision are separated by a comma:

```mdx
## D-7 — Redis para o placar ao vivo

O placar muda dez vezes por segundo, e pagar por leitura no DynamoDB sai mais
caro que manter um Redis.

**Status:** aceita.

**Infraestrutura:** Redis

**Alternativas:** memória da API por 1 segundo — descartada, os aparelhos
mostravam placares diferentes.
```

The names are `Redis`, `OpenSearch`, `Elasticsearch`, `WhatsApp`, `Push`,
`Realtime`, `AWS` and `AI translation`. A no is a decision too when somebody
would ask again.

## By need

Generated from the card each library carries in its `package.json`
(`turystack.catalog`), which is also in the copy the project installed. Every
name is `@turystack/<library>`.

<!-- catalog:start -->

### API and data

| The need | Library | Level | Not it, or start here | Needs |
|---|---|---|---|---|
| Every record with a rule of its own | `entity` — Keeps the rules and the changes of a record in the record itself | always | A table that only links two others | Nothing |
| Every refusal that reaches a person | `exceptions` — Errors with a stable code | always | An unexpected failure: let it rise | Nothing |
| Every field a person fills in | `fields` — The rules of a field, the same in the API and in the form: text, money, phone, date | always | What the API answers, and data no person types | Nothing |
| Every route behind a sign-in | `nestjs-access` — Session, roles and permissions of each route | always | A route declared public | The roles of the product, in Postgres |
| Every API and every worker | `nestjs-config` — Reads and checks the environment variables when the app starts | always | Reading `process.env` anywhere in the app | Nothing |
| Every API and every worker | `nestjs-context` — Carries who acts, for which organization and the request id through the whole operation | always | Passing the actor or the request id by hand from function to function | Nothing |
| All the data of the product: Postgres is the default | `nestjs-database` — Tables, queries, transactions, row and advisory locks, translated texts | always | DynamoDB as the database is for reads by key alone at a very high volume | Postgres. **AI translation, with an ok:** Automatic translation of the texts: an AI provider charges for every one |
| Every API | `nestjs-server` — Starts the API, publishes its contract and checks what comes in | always | A worker answers no request: it starts with nestjs-events | Nothing beyond the API itself |
| Every list a route answers | `query-dsl` — Filter, sort and page of a list, written the same way in the API and in the address of the screen | always | A short fixed list inside one record | Nothing |
| Code drops repeats, groups, sorts, sums, compares or copies part of an object, or waits before it runs a callback | `utils` — Small helpers for lists, objects, numbers and control | always | Text, dates, money and phones: units, fields and i18n own them. One native call (at, includes, flat) needs no helper | Nothing |
| The API is deployed with runtime serverless | `nestjs-serverless` — Runs the API as Lambda functions, one per audience and domain | when needed | An API on Fargate or on the host: nestjs-server alone | AWS Lambda and API Gateway, created by infra |
| One operation writes in two systems that share no transaction, and the first write can be undone | `saga` — Undoes the steps already done when a later one fails | when needed | Everything in the same database: a transaction | Nothing |
| A rule adds, splits or compares money, a duration, a calendar day, a distance or a file size | `units` — Exact math of money, time, distance and size, each unit named | when needed | Showing a number that is already computed | Nothing |

### Sign-in

| The need | Library | Level | Not it, or start here | Needs |
|---|---|---|---|---|
| A product people sign in to, with its own sign-in app | `nestjs-oauth` — The sign-in server: opens the session in a secure cookie | always | An internal service nobody signs in to | Postgres, so several API processes see the same sign-in. **Redis, with an ok:** Its Redis store, instead of the Postgres one |
| The docs names the provider people sign in with, or an iPhone app that offers one and owes Apple too | `nestjs-social-auth` — Sign in with Google, Apple, Facebook or Microsoft | when needed | E-mail with a code or a password | A developer account at each provider |

### Events, notices and routines

| The need | Library | Level | Not it, or start here | Needs |
|---|---|---|---|---|
| Another domain reacts, the effect is slow or retried, or work runs on a clock | `nestjs-events` — Tells other parts that something happened, runs routines and never handles one message twice | always | An effect in the same database: do it in the operation | EventBridge, SQS, Lambda and DynamoDB; on the machine, Docker with Floci |
| Everything that tells a person something; start with the app and e-mail | `nestjs-notifications` — Tells a person something: in the app, by e-mail, WhatsApp, push or in real time | always | An error on the screen the person is looking at | nestjs-events, Postgres and SES for the e-mail. **WhatsApp, with an ok:** The WhatsApp channel: an account at Meta and its approved templates. **Push, with an ok:** The push channel: accounts at Apple and Google. **Realtime, with an ok:** The realtime channel: AppSync Events |
| The project has realtime approved and runs it or tests it without AWS | `aws-appsync-events-emulator` — Runs the realtime of AWS on the machine | when needed | A project with no realtime | Docker |
| A team works on the same data, or the product moves money or permissions, and someone answers for who did it | `nestjs-audit` — The history of who changed what | when needed | The dates and the author every row already has | nestjs-events and a table that only grows |
| Repeating the request causes harm: a sale, a charge, something sent | `nestjs-idempotency` — Never runs the same request twice, and gives the repeat the same answer | when needed | A read, or a write that ends the same when repeated; a message is already handled by nestjs-events | DynamoDB, the default, with a table of its own. **Redis, with an ok:** The `redis` adapter, for keys written so often that the latency or the cost of DynamoDB was measured as the problem |

### State shared between processes

| The need | Library | Level | Not it, or start here | Needs |
|---|---|---|---|---|
| A read measured slow and repeated by several processes, with its index and its ready-made table already in place | `nestjs-cache` — Keeps an answer ready, shared by several processes | when needed | Start with the index; then a table a routine refreshes | DynamoDB, the default, with a table of its own. **Redis, with an ok:** The Redis adapter, for a value read so often that the latency or the cost of DynamoDB was measured as the problem |
| What two processes compete for is outside the database, such as an outside service or a file | `nestjs-lock` — Stops two processes from doing the same thing at the same time | when needed | In the database: the row lock or the advisory lock of nestjs-database | DynamoDB, the default, with a table of its own. **Redis, with an ok:** The `redis` adapter, for a lock taken so often that the latency or the cost of DynamoDB was measured as the problem |
| A route takes abuse per person, and the edge (proxy, API Gateway, WAF) cannot tell the people apart | `nestjs-rate-limit` — Limits calls per person across several API processes | when needed | Raw volume is limited at the edge; a limit of the business, such as codes per hour, is a rule of the domain | DynamoDB, the default, with a table of its own. **Redis, with an ok:** The `redis` adapter, for a limit counted so often that the latency or the cost of DynamoDB was measured as the problem |

### Files, search and outside services

| The need | Library | Level | Not it, or start here | Needs |
|---|---|---|---|---|
| Every HTTP call to a third party | `nestjs-http` — Calls outside services with a deadline, retries and a cut when they go down | always | A provider with an SDK of its own: nestjs-resilience around it | Nothing |
| A third party reached through its SDK, such as a payment provider | `nestjs-resilience` — The same care for a call that is not HTTP: deadline, retry, circuit breaker | always | Our own database and AWS: call them plainly | Nothing |
| The product writes, classifies or translates text with an AI | `nestjs-ai` — One call to a language model (Anthropic, OpenAI or Gemini), its answer typed by a schema, with an optional review | when needed | A chat, streaming, tools, images or embeddings: it does none of them | A key of the provider chosen; `local` answers with no provider. **AI translation, with an ok:** Any role a provider answers: every call is charged |
| A file has thousands of rows, or the person has to see which rows failed | `nestjs-file-transfer` — Imports and exports large files row by row, and resumes where it stopped | when needed | Exporting the short list on the screen | nestjs-http, and signed addresses for the file, from nestjs-storage |
| A form asks for an address with a postal code, on the web or in an app | `nestjs-postal-address` — Finds the street, the city and the state of a postal code | when needed | A form that asks only for the city | Nothing to create: ViaCEP is public and asks for no key |
| A person types free text to find one among many records, and expects typos forgiven or the best match first | `nestjs-search` — Search that forgives typos, ranks results and counts per filter | when needed | A list with filters and "contains": findPage of nestjs-database | Postgres with pg_trgm, nothing new. **OpenSearch, with an ok:** The OpenSearch adapter. **Elasticsearch, with an ok:** The Elasticsearch adapter |
| A person sends or downloads a photo, a document or an attachment | `nestjs-storage` — Sends and reads files, straight from the browser | when needed | A file that is part of the code | An S3 bucket in the account of the project |

### Running in production

| The need | Library | Level | Not it, or start here | Needs |
|---|---|---|---|---|
| Every API and every worker, on CloudWatch | `nestjs-logger` — Records what happened, in a format that can be searched, with secrets masked | always | `console.log` | CloudWatch, which comes with AWS. **Elasticsearch, with an ok:** The Elasticsearch transport |
| The product goes to production with an operation that moves money or was measured slow | `nestjs-observability` — Numbers and times: how many sales, how long each takes | when needed | Measuring everything: each measure costs and nobody looks at it | CloudWatch |

### Web

| The need | Library | Level | Not it, or start here | Needs |
|---|---|---|---|---|
| Before writing any generic hook | `react-hooks` — Ready pieces of logic: open and close, wait for the typing, the outcome of a read | always | A rule of the business | Nothing |
| Every web app | `react-i18n` — The words of the components and of the library errors, in six languages | always | The words of the product: they live in the app | use-intl and i18n |
| Every icon on the web | `react-icons` — The icons | always | A logo of the product or an illustration | Nothing |
| Every React app that calls our API | `react-query-sdk` — Generates from the contract the hooks, the cache and what each write refreshes | always | A script or another service: openapi-sdk | The generated contract of the API, and TanStack Query |
| Every web app, in development | `react-reviewer` — The bar a person uses to mark a screen and answer its test cases | always | Production: the bar never enters the build | Vite 8 or later, or Next.js 16 or later |
| Every web screen | `react-ui` — The components of a screen | always | What it lacks is solved with what it has; a primitive of the project only when the person asks | react-hooks, react-i18n, react-icons and Tailwind CSS |
| The screen compares values or shows how one changes over time | `react-charts` — Charts: line, area, bar and donut, and a tiny trend line | when needed | A single number is shown as the number; a few values, as a table | The styles of react-ui. It is heavy: load it only where it appears |

### iPhone and Android

| The need | Library | Level | Not it, or start here | Needs |
|---|---|---|---|---|
| Every native app, in development | `native-reviewer` — The bar a person uses to mark a screen of the app and answer its test cases | always | A web app: react-reviewer. Production: a release build has none of it | iOS 18 or Android 10, on a simulator, an emulator or an Android phone on the cable |
| The product has an app for iPhone or Android | `native-config` — Generates, checks, builds and runs the native apps from one config file | when needed | Scripts of the project's own for Xcode, icons and environments | native-molda and native-i18n; Xcode for iOS, the Android SDK for Android |
| The product has an app for iPhone or Android: it comes with native-ui | `native-i18n` — The words of the native components and of the library errors | when needed | Importing it by hand | Nothing |
| An iPhone or Android app calls our API | `native-molda` — Generates from the contract the client, the types and the rules of the app | when needed | An app that does not call our API | The generated contract of the API |
| The product has an app for iPhone or Android | `native-testing` — Tests of a screen, and end to end on the device | when needed | A web app: react-testing | A simulator or an emulator, and Maestro |
| The product has an app for iPhone or Android | `native-ui` — The components of a screen, in SwiftUI and Compose | when needed | A product with only web apps | A Mac with Xcode for the iPhone, the Android SDK for Android |

### Languages and other clients

| The need | Library | Level | Not it, or start here | Needs |
|---|---|---|---|---|
| It comes with react-i18n and nestjs-i18n; the test of the messages uses it | `i18n` — Picks the language and finds the missing translation | always | Translating: use-intl does that | Nothing |
| An e-mail or a notice leaves the API | `nestjs-i18n` — Translates the texts the API sends to a person | always | The text of a screen belongs to the app; an error leaves as its code | Nothing |
| A script, another service, a partner or the e2e tests of the API call it | `openapi-sdk` — A client of the API for whoever is not React | when needed | A React app: react-query-sdk; an iPhone or Android app: native-molda | The generated contract of the API |

### Tests

| The need | Library | Level | Not it, or start here | Needs |
|---|---|---|---|---|
| Every API | `nestjs-testing` — Tests of the API on a real database, the data of each run apart and cleaned after | always | A pure rule: a plain test is enough | Postgres in Docker |
| Every web app | `react-testing` — Tests of a screen, and end to end on the web | always | A package with no screen | Playwright for the end to end |

### Project, deploy and quality

| The need | Library | Level | Not it, or start here | Needs |
|---|---|---|---|---|
| Every API, worker and domain | `backend-config` — Format, lint, types and test setup of the API | always | A rule of the project over the shared ones | Nothing |
| Starting a project, or adding an app, a domain, a search index, DynamoDB or Redis | `cli` — Creates the project and adds its parts | always | Creating the folders by hand | Node 24, pnpm and Docker |
| Every web app | `frontend-config` — Format, lint, types and test setup of the web | always | A rule of the project over the shared ones | Nothing |
| Every project on GitHub | `pipeline` — Writes the checks and the deploy that run on GitHub | always | A workflow written by hand | GitHub Actions |
| Every project | `proof-mode-gates` — Checks the rules of Turystack in the code | always | A check of the project for a rule a gate already reads | Nothing |
| The project is ready to leave the machine; the file is there since the start, and the ok is for publishing | `infra` — Publishes the project on AWS from one file | with an ok | Another cloud, or resources made by hand in the AWS console | An AWS account, with its cost. **AWS, with an ok:** Publishing a stage: an AWS account and its monthly bill |

<!-- catalog:end -->

A need with no line here has no library: an outside provider goes behind a port
of the domain that needs it (`turystack-backend-pattern` › `ADP-L1`), and a piece
of the screen is solved with what `react-ui` has, telling the person what it
lacks (`HRN-27`).

## Never do

- A cache, a lock, an upload, a retry or a chart written by hand, or taken from
  another package, because the library was not installed yet (`HRN-53`).
- Installing a library for a need nobody can point at (`HRN-53`).
- Redis because the case has a name — cache, lock, limit: DynamoDB is the
  default of those libraries (`HRN-54`).
- Asking for the ok of a library that needs none (`HRN-53`).
- An ok that stayed in the conversation (`HRN-54`, `HRN-3`).
