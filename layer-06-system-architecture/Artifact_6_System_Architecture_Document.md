# Artifact 6 — System Architecture Document

**Layer:** 6 — System Architecture
**Built from:** Artifact 4 (Requirements Specification), Artifact 5 (Threat Model)
**Supporting record:** `Layer6_Worksheet_Filled.md` (method record, conversation log, assumption register, decision log)
**Owner of every decision and assumption:** Siddharth PG (solo)
**Status:** Draft, 2026-12-10. Architecture of version 2. The MVP (`ai-sre-mvp`) already has the same basic shape; where version 2 differs, it says so.

| Section | Questions this section answers | Done |
| --- | --- | --- |
| 6.1 Context diagram | Q6.9, Q6.14, Q6.19, Q6.34 | ☑ |
| 6.2 Container/process diagram | Q6.1–Q6.8, Q6.32, Q6.35, Q6.38 | ☑ |
| 6.3 Component diagram | Q6.9–Q6.22, Q6.36, Q6.37 | ☑ |
| 6.4 Technology selection | Q6.23–Q6.32 | ☑ |
| 6.5 Architecture Decision Records (ADRs) | Q6.5–Q6.8, Q6.21, Q6.23–Q6.33 | ☑ |
| 6.6 Component ownership | Q6.9–Q6.22 | ☑ |
| 6.7 Trust boundaries | Q6.37, Q6.39 | ☑ |
| 6.8 Alternatives and trade-offs | Q6.5, Q6.7, Q6.26, Q6.27, Q6.29, Q6.33 | ☑ |

Terms in **bold** are defined in `GLOSSARY.md`. Decisions D50–D61, assumptions P28–P30 and unknowns U29–U33 are in the worksheet.

## The shape in one paragraph

The platform is a **modular monolith**: one Python codebase, organized as one package per responsibility, each with a clear interface. It runs as a small number of processes: an API that only receives, validates, records and returns; a pool of workers that run every **Incident's** stages as durable Temporal workflows; and the supporting services they need (PostgreSQL, the Temporal server, an artifact store, the **Sandbox** containers and the observability stack). Nothing is split into separately deployed services (D50; Artifact 2, 2.3).

---

## 6.1 Context diagram

What is inside the platform, and who and what it talks to (C4 level 1).

```mermaid
flowchart LR
  ENG([On-call engineer]) -->|raise, review, decide| AISRE[AI SRE platform]
  MON[Organization's monitoring system] -->|alert webhooks, later O3| AISRE
  AISRE -->|read logs, deploys, metrics| HOST[Organization's hosting: Render]
  AISRE -->|read code; push Fix branch after approval; open PR| GH[Organization's repository: GitHub]
  AISRE -->|masked prompts| LLM[Model providers: Claude Agent SDK; Tinker]
  AISRE -->|read| RB[Organization's runbooks]
  ENG -->|merge and deploy, outside the platform| GH
  GH -->|deploys| HOST
```

- **Reads** from monitoring, hosting, the repository and runbooks go through read-only adapters, with each **Organization's** keys (Q6.14).
- **Writes** go only to the repository, only after approval, and only through the trusted dispatcher (Q6.19; Artifact 5, D42).
- Production is changed only by humans (Artifact 1, 1.5).

## 6.2 Container/process diagram

Deployable processes are the outer boxes; logical modules sit inside them (C4 level 2; Q6.38).

```mermaid
flowchart TB
  subgraph UI["Dashboard (React, static)"]
    DASH[Engineer dashboard]
  end
  subgraph APIP["API process (FastAPI)"]
    INTAKE[Intake] --- APPROVAL[Approval service] --- AUTH[Auth]
  end
  subgraph WK["Worker process pool (Temporal workers)"]
    WF[Incident workflow] --- EVC[Evidence collector] --- KR[Knowledge retrieval]
    WF --- GW[Model gateway] --- DIAG[Hypotheses and diagnosis] --- CRIT[Critic]
    WF --- FIXW[Fix writer] --- SBR[Sandbox runner] --- VER[Verifier]
    WF --- DISP[Trusted dispatcher] --- RECV[Recovery verifier] --- NOTIF[Notifications]
  end
  PG[(PostgreSQL: Incident records, approvals, timeline, outbox)]
  TS[(Temporal server + its own store)]
  ART[(Artifact store: large logs, diffs, test output)]
  SBX[["Sandbox containers, one per Hypothesis test"]]
  OBS[Prometheus, Grafana, OpenTelemetry collector]
  DASH -->|HTTP| APIP
  APIP --> PG
  PG -->|outbox relay starts workflows| TS
  TS <-->|task queues| WK
  WK --> PG
  WK --> ART
  SBR -->|start, run, remove| SBX
  APIP -.->|metrics, traces| OBS
  WK -.->|metrics, traces| OBS
```

**What happens inside a request, and what happens after it (Q6.1, Q6.2):**

| Done inside the HTTP request | Done in the background |
| --- | --- |
| Authenticate, validate the schema and mandatory fields, check for duplicates, record the **Incident** and an outbox entry in one transaction, return "accepted" with the **Incident** ID | Every stage of FR-01: evidence, hypotheses, checkpoint waits, **Sandbox** work, verification, dispatch, recovery |

Stages still run **in order**; running in the background does not mean running in parallel. Waiting for a human is a **durable wait**: the workflow is saved and no process is held. The two **Hypothesis tests** of one **Incident** run in parallel, each on its own **Fix branch** and **Sandbox**, and the next stage waits for both (Q6.2).

**One codebase, two entry points (Q6.8).** `python -m aisre.api` and `python -m aisre.worker` start the same package with the same domain code and database models. This is the MVP's shape too (D51).

**Local development (Q6.32).** Docker Compose starts PostgreSQL, the Temporal server, the artifact store, the API, a worker and the observability stack together. The worker starts **Sandbox** containers through Docker (see U29).

## 6.3 Component diagram

Every component is named by its responsibility (C4 level 3). The incident workflow calls them in FR-01's order.

```mermaid
flowchart LR
  INTAKE[Intake] --> WF[Incident workflow]
  WF --> EVC[Evidence collector] --> AD[Read-only adapters]
  WF --> KR[Knowledge retrieval]
  WF --> DIAG[Hypotheses and diagnosis] --> GW[Model gateway]
  GW --> CL[Claude adapter]
  GW --> TK[Tinker adapter]
  DIAG --> CRIT[Critic] --> GW
  WF --> CP1{{Checkpoint 1}}
  WF --> FIXW[Fix writer] --> GW
  FIXW --> SBR[Sandbox runner] --> SBX[[Sandbox]]
  SBR --> VER[Verifier]
  VER --> APPR[Approval service]
  APPR --> CP2{{Checkpoint 2}}
  CP2 -->|approved action ID only| DISP[Trusted dispatcher]
  DISP -->|reloads approved action| PG[(Incident records)]
  DISP --> GH[(GitHub)]
  WF --> RECV[Recovery verifier] --> AD
  WF --> NOTIF[Notifications]
```

The **Sandbox** has no arrow to the dispatcher or to any outside system. The approval service passes the dispatcher only an action ID; the dispatcher reloads the approved action from trusted storage (Q6.37; Q11.68).

## 6.4 Technology selection

Each technology is chosen against a responsibility named in 6.3. Every row is an ADR in 6.5.

| Responsibility | Candidate | Decision | ADR |
| --- | --- | --- | --- |
| Backend API | FastAPI | Accept (replaces the MVP's Flask) | ADR-01 |
| Validation | Pydantic | Accept | ADR-02 |
| Database | PostgreSQL | Accept | ADR-03 |
| ORM | SQLAlchemy | Accept | ADR-04 |
| Migrations | Alembic | Accept | ADR-05 |
| Workflow engine | Temporal | Accept (replaces the MVP's database queue) | ADR-06 |
| Model providers | Claude and Tinker | Accept: the Claude Agent SDK by default; Tinker behind the gateway | ADR-07 |
| Retrieval | BM25 | Accept | ADR-08 |
| Execution | Restricted sandbox | Accept: hardened Docker containers | ADR-09 |
| Metrics | Prometheus | Accept | ADR-10 |
| Dashboard | Grafana | Accept | ADR-11 |
| Tracing | OpenTelemetry | Accept | ADR-12 |
| Development environment | Docker Compose | Accept | ADR-13 |
| Dependency management | uv | Accept | ADR-14 |

## 6.5 Architecture Decision Records (ADRs)

Each ADR records the decision, why, and the evidence that would make it change. All are provisional (owner Siddharth PG).

| ADR | Decision | Why | Revisit when |
| --- | --- | --- | --- |
| ADR-00 | Modular monolith in two kinds of process, API and worker, from one codebase (D50, D51) | A solo builder; Artifact 2 rules out splitting into services; clear module boundaries keep a later split possible | Artifact 2, R7 triggers: incident volume, number of **Organizations**, or one module needing to scale apart |
| ADR-01 | FastAPI for HTTP | Request validation through Pydantic, async support for webhooks and many open requests, generated OpenAPI docs for integrations | — |
| ADR-02 | Pydantic for every contract: API bodies, events, model output schemas | One validation library across API, workflow and model gateway | — |
| ADR-03 | PostgreSQL for **Incident records**, approvals, the timeline and the outbox | Concurrent writers, transactions, JSON columns beside fixed columns, insert-only tables; SQLite allows one writer and no row-lock claim | Data volume or search needs outgrow it (U2) |
| ADR-04 | SQLAlchemy as the ORM | The common Python ORM; works with Alembic | — |
| ADR-05 | Alembic for migrations: versioned, ordered, applied once, reviewed when destructive, with a backup first | Git tracks migration files but does not apply them; the MVP has no migration tooling | — |
| ADR-06 | Temporal for durable workflows (D53) | Crash recovery by replaying history, declared retry and timeout policies, durable timers, and signals for human approvals; the platform needs all four (Artifact 4, NFR-02, QR-03–QR-05) | Its operating cost outweighs its benefit at observed load |
| ADR-07 | The Claude Agent SDK is the default provider, carried over from the MVP; a Tinker adapter sits behind the model gateway (D55) | No rework of the MVP's working path; Tinker fine-tunes models, so its use waits for Artifact 2's custom-model triggers | A custom-model trigger holds (Artifact 2, 2.4) |
| ADR-08 | BM25 keyword search over runbooks (D57) | Runbooks are heavy on exact error codes, function names and configuration keys; no embedding infrastructure | Measured retrieval misses on paraphrased queries (Q10.51) |
| ADR-09 | Hardened Docker containers for every **Hypothesis test** (Artifact 5, C-07) | Cheap to create and throw away; already hardened in the MVP | Container escape becomes a measured risk (U27) |
| ADR-10 | Prometheus for platform metrics | Pull-based scraping of each process's metrics endpoint | — |
| ADR-11 | Grafana for platform dashboards | Reads Prometheus; incidents, model cost, workflow failures | — |
| ADR-12 | OpenTelemetry for traces across API → Temporal → workers → model gateway → dispatcher | One standard; carries the trace ID (Artifact 3, P11) | — |
| ADR-13 | Docker Compose for local development | Runs the whole platform without deploying each part | — |
| ADR-14 | uv for Python dependencies, with a lockfile | Reproducible installs across machines | — |
| ADR-15 | An artifact store for large logs, diffs and test output; the database keeps references and hashes (D58) | Monitoring keeps logs for about 7 days (P2); unapproved **Fixes** never reach GitHub (D42); checkpoint 2 and the audit need test output | Storage cost, or a retention policy (Layer 12) |
| ADR-16 | The transactional outbox: the API records the **Incident** and an outbox entry in one transaction; a relay starts the workflow with a stable ID (D54) | PostgreSQL and Temporal cannot commit together (Q7.54–Q7.59) | — |

## 6.6 Component ownership

Every component is owned by Siddharth PG. The table records what each one is responsible for, so that no two components own the same thing.

| Component | Responsible for | Never does | Questions |
| --- | --- | --- | --- |
| Intake (API) | Receive manual submissions and, later, alert webhooks; check the webhook's signature; validate the schema and mandatory fields; remove duplicates; record the **Incident** and the outbox entry; return the ID | Investigate; call the model; run code | Q6.9 |
| Incident records (persistence module) | **Incident records**, evidence, hypotheses, attempts, decisions and the timeline in PostgreSQL. What is stored is fixed by schemas in code | Decide by itself what to store | Q6.10 |
| Incident workflow (Temporal) | Durable progress: stage order, checkpoints, waits for humans, retries and timeouts, pause, cancel | Talk to outside systems directly (activities do) | Q6.11 |
| Worker pool | Run workflow and activity tasks. Priority order within an **Organization**; first come, first served across **Organizations**; 2 active **Incidents** per **Organization** (D52) | — | Q6.4 |
| Evidence collector + read-only adapters | Fixed reads from monitoring, hosting and the repository, with each **Organization's** keys from a secrets store; masking before storing | Write anywhere outside the platform | Q6.14 |
| Knowledge retrieval | Ingest, index and search runbooks (BM25), enforcing per-document permissions; mask secrets in runbook text | Treat runbook text as instructions | Q6.13 |
| Model gateway (built from the MVP's `call_model`) | One internal interface to every provider: provider adapters and keys, timeouts, retries, token accounting and budgets, schema validation, each stage's tool policy, a record of every call | Expose provider-specific formats to the agent | Q6.12, Q6.28 |
| Hypotheses and diagnosis | Hypotheses with cited evidence; the proposed **Priority**; the diagnosis is the hypothesis confirmed by reproduction (FR-07) | — | Q6.15 |
| Critic | Independent review of hypotheses and the diagnosis: sees the evidence, not the analyzer's reasoning; deterministic checks come first, such as evidence IDs (Layer 9) | Propose the **Priority** | Q6.16 |
| Fix writer | Uses the model to write the reproduction test and the **Fix** in the worktree, within the **Incident's** scope | Run tests; push | Q6.17 |
| Sandbox runner | Create the worktree and container, run what the verifier asks, remove both | Judge the results | Q6.17 |
| Verifier | Decide which tests run (existing tests from the original commit, the locked reproduction test), check they are unmodified, judge the results from outside (Artifact 5, D37) | Write code | Q6.17, Q6.19 (verification), Q6.20 (pre-merge) |
| Approval service | Checkpoint decisions, binding to the commit SHA, voiding, single use, authorization of the approver (Artifact 5, C-19) | Pass the dispatcher a payload | Q6.18 |
| Trusted dispatcher | The only outside writer: push the **Fix branch** at the approved SHA, then open the pull request (D42); allowlisted operations only; reloads the approved action from trusted storage; checks the lease before writing | Write anything the approval does not name | Q6.19 |
| Recovery verifier | When deployment history shows the **Fix** version live, compare its error rate with the pre-incident rate over the watch period (FR-14, U11); **Recovered** or reopen with the UC6 choice | Roll back or deploy | Q6.20 |
| Notifications | Dashboard notifications; messaging apps later (O2) | — | — |
| Artifact store | Large logs, unapproved diffs and test output, by reference and hash; approved changes are read from GitHub | — | Q6.21 |
| Platform telemetry | Each process exposes metrics, liveness and readiness; OpenTelemetry traces; Prometheus scrapes, Grafana shows. The external health check of NFR-01 is separate (U30) | Export sensitive data (Q12.19) | Q6.22 |

## 6.7 Trust boundaries

A component gets its own security boundary when it does any of these (Q6.39, D61):

| Criterion | Components |
| --- | --- |
| Runs untrusted code | **Sandbox** containers |
| Reads untrusted content | Evidence collector, knowledge retrieval, model gateway, hypotheses and diagnosis, critic, fix writer |
| Holds credentials | Read-only adapters (Render, GitHub read), trusted dispatcher (GitHub write), model gateway (model keys), sandbox runner (Docker access, U29) |
| Writes outside the platform | Trusted dispatcher |
| Writes to the platform's database | Incident records module, approval service |

How the diagrams show it (Q6.37, Q6.39):
- Each boundary is drawn as its own box; components holding credentials or running untrusted code are marked.
- The **Sandbox** box has no arrow to the dispatcher or to any outside system.
- Only the approval service connects to the dispatcher, and only with an action ID.
- Trust levels follow Artifact 5, 5.4: platform code trusted; model and **Sandbox** untrusted; the API is the boundary where outside input enters.

## 6.8 Alternatives and trade-offs

| Alternative | Rejected because | Would become right when |
| --- | --- | --- |
| A separately deployed service per module (Q6.5) | Network calls and partial failures between services, data spread across databases, coordinated deploys and versioned contracts, tracing across services, more credentials and attack surface, local setup cost, and the ops load for a solo builder | Artifact 2, R7 triggers |
| One process for API and investigation (Q6.1) | Long investigations hold the HTTP request; intake fails with investigations | — |
| The MVP's database queue with hand-written leases, sweeper and checkpoints (Q6.26) | Retries, durable timers, human-approval waits and crash replay all have to be written and tested by hand | Temporal's cost outweighs its benefit |
| Task queues such as Celery or RQ (Q6.26) | Retries, but no durable long waits or replay | — |
| Batch orchestrators such as Airflow or Prefect (Q6.26) | Built for scheduled pipelines, not waits for humans | — |
| Three providers at the start: OpenAI, Gemini, Claude (Q6.27) | Each provider adds formats, evaluations and failure modes (Q6.33); Artifact 2 starts with one | A measured need, for example a provider's outage or cost |
| Hybrid keyword and vector search (Q6.29) | Needs embedding infrastructure before any evidence of misses | Measured misses on paraphrased queries |
| Prisma as the ORM (Q6.25) | Mainly a TypeScript ORM | — |
| Kubernetes, Kafka, Redis, a vector database (Q6.33) | Overhead without a measured need | Artifact 2, R7 triggers |

---

## Consistency with Artifacts 4 and 5

| Point | How this artifact stays consistent, or what it decides |
| --- | --- |
| Temporal (ADR-06) | **Replaces** the MVP's database queue. Artifact 4, NFR-02's guarantees (resume from the last checkpoint, no duplicate side effects) now come from Temporal plus idempotent activities |
| FastAPI (ADR-01) | **Replaces** the MVP's Flask; no change to any requirement |
| The model gateway (ADR-07) | Keeps Artifact 5, D39 (the Claude Agent SDK). Tinker's use waits for Artifact 2, 2.4's custom-model triggers, so the non-goal "training a custom model in the first version" still holds |
| The dispatcher (6.6) | Implements Artifact 5, D42 (push after approval, then the pull request) and C-22 (lease before outside writes) |
| The verifier (6.6) | Implements Artifact 5, D37 |
| The artifact store (ADR-15) | Supports Artifact 4, FR-16 and FR-25, and D42 (unapproved **Fixes** never reach GitHub) |
| Fairness (D52) | Refines Artifact 4, NFR-07 and QR-07: **Priority** order within an **Organization**, first come, first served across them |
| Trust boundaries (6.7) | Follow Artifact 5, 5.4 |
| Single application (ADR-00) | Keeps Artifact 2, 2.3 |

## Assumptions (provisional, owner Siddharth PG)

P28–P30 are listed with validation conditions in `Layer6_Worksheet_Filled.md`, Part 4. Open unknowns U29–U33 are in Part 6.

---

## Acceptance checks

- [x] Every required section is present and complete.
- [x] Every section lists the questions it answers, and every question in this layer (Q6.1–Q6.39) is answered by at least one section.
- [x] Every assumption is marked provisional and has a named owner and a validation condition.
- [ ] Every disagreement between Claude and ChatGPT that affected a decision is recorded. *(By the owner's decision, Layer 6 used Claude only, as in Layers 2–5. Disagreements between the owner and Claude are recorded in the worksheet, Part 3.)*
- [x] The artifact is consistent with Artifacts 4 and 5; any conflict is recorded as an explicit decision.
- [x] The artifact was produced with a coding agent and saved in the project repository.

Reviewed by: Claude (AI reviewer, at the owner's choice) Date: 2026-12-10
