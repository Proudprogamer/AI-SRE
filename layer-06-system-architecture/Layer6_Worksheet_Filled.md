# Building an AI SRE — Layer 6: System Architecture (filled worksheet)

**Central question:** What components do we need?
**Built from:** Artifacts 4 and 5
**Deliverable:** Artifact 6 — System Architecture Document (`Artifact_6_System_Architecture_Document.md`)
**Focus for this layer:** Derive the architecture from responsibilities. Parts A and B must be complete before any technology is named in Part C.
**Sources:**
- Solo answers to Q6.1–Q6.17 (`discussions/layer6_solo_answers_part1.txt`), Q6.18–Q6.22 (`…_part2.txt`) and Q6.23–Q6.39 (`…_part3.txt`)
- Claude review, round 1 (chat, 2026-12-10)
- Owner responses (`discussions/layer6_review_responses_part1.txt`, `discussions/layer6_review_responses_part2.txt`)
- Claude briefs on Q6.3, Q6.4, Q6.22, Q6.24, Q6.26 and Q6.32 (chat, 2026-12-10)

**Owner:** Siddharth PG (solo). **Date:** 2026-12-10.

> The dictation tool labelled the speaker "Divyasree Thalapula (You)". Every answer is Siddharth PG's; the saved transcripts carry his name.

Every question is recorded with these fields: Frame, Knowns, Unknowns, Assumptions, Decision. Each decision names where it sits in Artifact 6. Assumptions continue from P28, unknowns from U29 and decisions from D50. Like Layer 5, this layer designs version 2; what the MVP already builds is recorded as known.

**Knowns that apply to every question:** the MVP runs one codebase as an API process and a worker process, with PostgreSQL as both store and job queue; Artifact 5 defines the trust boundaries and who writes what (5.4); Artifact 2 keeps the platform a single application.

---

## Part 1 — Method record per question

### A. Decompose the system

**Q6.1 One function, a 10-minute investigation, a timed-out request.**
- **Frame:** How do we stop the HTTP request staying open for the whole lifecycle?
- **Knowns:** The lifecycle's stages (FR-01); a modular codebase (Artifact 1).
- **Unknowns:** How long each stage takes.
- **Assumptions:** None.
- **Decision (6.2, D50):** The API returns "accepted" with an **Incident** ID at once; a background worker runs the investigation. Each stage is its own function with its own timeout and retries, which helps tracing, but does not by itself fix the timeout. *(Review: the first answer split the code into functions only. Owner agreed.)*

**Q6.2 What is synchronous and what is asynchronous.**
- **Frame:** What must happen inside the request, and what can happen afterwards?
- **Knowns:** Every stage depends on the one before it.
- **Unknowns:** None.
- **Assumptions:** None.
- **Decision (6.2):** Inside the request: authenticate, validate, check duplicates, record, return the ID. Everything else in the background, in order. A human approval is a durable wait. The two **Hypothesis tests** run in parallel on separate **Fix branches**, and the next stage waits for both. *(Review: the first answer used "synchronous" to mean "depends on the previous step". Owner agreed.)*

**Q6.3 An API that receives, collects logs, calls models and executes patches.**
- **Frame:** How should these responsibilities be separated?
- **Knowns:** Components and their sequence.
- **Unknowns:** The kinds and durations of requests.
- **Assumptions:** None.
- **Decision (6.3, 6.6):** Split by responsibility: API (receive and record), workflow (order), adapters (reads), model gateway, sandbox runner, dispatcher (writes). Patches never run in the API: the worker's sandbox runner runs them in **Sandbox** containers. *(Review: the first answer split by outside system only. Owner agreed; Claude confirmed his follow-up was right.)*

**Q6.4 What background processing is responsible for.**
- **Frame:** What must the background component own while the API keeps accepting work?
- **Knowns:** Many **Organizations**; independent investigations; per-**Organization** queues; 2 active **Incidents** per **Organization** (QR-07).
- **Unknowns:** How many investigations, how long, of what kind.
- **Assumptions:** None.
- **Decision (6.6, D52):** A pool of workers that claims work, keeps leases and heartbeats, saves progress, enforces timeouts, pauses and cancels. **Priority** order within an **Organization**; first come, first served across **Organizations**, because one **Organization's** **Priority** means nothing to another. *(Review: Claude read "first come, first served" as applying to incidents, which conflicts with NFR-07. Owner clarified it applies across **Organizations** only; Claude agreed.)*

**Q6.5 A separately deployed service for every module.**
- **Frame:** What operational problems would that bring?
- **Knowns:** The lifecycle has many modules.
- **Unknowns:** How each would need to scale.
- **Assumptions:** None.
- **Decision (6.8):** Maintenance and health checks across services; communication, timeouts and rate limits between them; lost data when a call fails mid-way; shared context. *(Review added: data consistency across databases, coordinated deploys and versioned contracts, tracing, credentials and attack surface, local setup, ops cost for one builder. Owner agreed.)*

**Q6.6 Organizing a growing codebase without distributed complexity.**
- **Frame:** How do we keep code organized without splitting into services?
- **Knowns:** —
- **Unknowns:** The owner asked what "distributed service complexity" means.
- **Assumptions:** None.
- **Decision (ADR-00, D50):** A modular monolith: one package per responsibility with clear interfaces, one deployable. Distributed complexity means network calls between services, partial failures, separate deploys, versioned contracts, data spread across databases and tracing across services. *(Clarity given; owner agreed.)*

**Q6.7 Deploying quickly while keeping module boundaries.**
- **Frame:** Which architectural approach supports both?
- **Knowns:** —
- **Unknowns:** —
- **Assumptions:** None.
- **Decision (ADR-00):** The modular monolith, with shared code as internal libraries. *(Review: the first answer called this microservices, which are deployed separately. Owner agreed.)*

**Q6.8 API and workers as separate processes from one codebase.**
- **Frame:** How do two runtimes share domain logic and database contracts?
- **Knowns:** The MVP already does this (`aisre.api`, `aisre.worker`).
- **Unknowns:** The owner asked for the technical picture.
- **Assumptions:** None.
- **Decision (6.2, D51):** One package with two entry points, run as two processes, sharing the same modules and database models. *(Review: the first answer proposed microservices, which normally share neither database nor codebase. Owner agreed.)*

### B. Component identification

**Q6.9 Receiving and validating an incoming incident.**
- **Frame:** Which component receives and validates an alert?
- **Knowns:** Monitoring systems call a webhook (later, O3); FR-04's mandatory fields.
- **Unknowns:** Each monitoring system's payload (U15).
- **Assumptions:** None.
- **Decision (6.6, D59):** Intake, in the API: webhook signature, schema, mandatory fields, duplicates, record, return the ID. Confirming the failure is real is later, in investigation. *(Review: the first answer gave this to the investigator. Owner agreed.)*

**Q6.10 Persisting incident information across restarts.**
- **Frame:** Which component manages persistent **Incident records**?
- **Knowns:** Checkpoints exist; information is needed at every stage.
- **Unknowns:** —
- **Assumptions:** None.
- **Decision (6.6):** The Incident records module over PostgreSQL; what is stored is fixed by schemas in code. The agent's working context is a separate concern for Layer 10. *(Review: the first answer proposed an agent "memory" deciding what to store. Owner agreed.)*

**Q6.11 Durable progress after a worker crash.**
- **Frame:** Which component manages workflow progress?
- **Knowns:** Checkpoints; heartbeats; the lease (Artifact 5, C-22).
- **Unknowns:** —
- **Assumptions:** None.
- **Decision (6.6, D53):** The incident workflow on Temporal. A worker whose heartbeat stops is presumed dead and its work is reassigned; the platform cannot tell dead from slow, and the lease stops the old worker writing. Restarting processes is the process supervisor's job. *(Owner agreed.)*

**Q6.12 Owning model inference requests.**
- **Frame:** Which component owns every model call?
- **Knowns:** No models are hosted; providers are reached through their APIs. The MVP's `call_model`.
- **Unknowns:** The owner asked for clarity.
- **Assumptions:** None.
- **Decision (6.6):** The model gateway, built around `call_model`: one interface; provider adapters and keys; timeouts and retries; token accounting and budgets; schema checks; each stage's tool policy; a record of every call. "Inference requests" means every model call, hosted or not. *(Clarity given; owner agreed.)*

**Q6.13 Retrieving runbook knowledge.**
- **Frame:** Which component retrieves relevant knowledge?
- **Knowns:** The platform will have access to runbooks through authorization.
- **Unknowns:** What runbooks contain.
- **Assumptions:** P28.
- **Decision (6.6):** A separate knowledge retrieval component, called by the workflow, with per-document permissions and masking. Runbooks usually hold per-service steps to diagnose and mitigate known failures, alert meanings, dashboard links, commands, known issues, configuration notes and escalation contacts. Runbook text is untrusted (Artifact 5). Similar past incidents come from **Incident records**. *(Review: the first answer placed it inside evidence collection. Owner agreed.)*

**Q6.14 Coordinating evidence collection.**
- **Frame:** Which component collects logs and metrics from **Organizations'** applications?
- **Knowns:** **Organizations** grant keys to their monitoring and hosting.
- **Unknowns:** —
- **Assumptions:** None.
- **Decision (6.6):** The evidence collector, through read-only adapters, with each **Organization's** keys from a secrets store. *(Owner agreed.)*

**Q6.15 Generating diagnoses.**
- **Frame:** Which component turns evidence into likely causes?
- **Knowns:** FR-06, FR-07.
- **Unknowns:** —
- **Assumptions:** None.
- **Decision (6.6):** The hypotheses and diagnosis component. Proposing the **Priority** stays separate from diagnosis, and the diagnosis is the hypothesis confirmed by reproduction. *(The owner had used "diagnosis" for the fixing stage; agreed to the terms.)*

**Q6.16 Independent review of a diagnosis.**
- **Frame:** Which component evaluates a diagnosis before it becomes actionable?
- **Knowns:** Evals will be built later.
- **Unknowns:** —
- **Assumptions:** None.
- **Decision (6.6, D60):** A separate critic: it sees the evidence but not the analyzer's reasoning; deterministic checks such as evidence IDs come first; it flags the engineer when it rejects. Two models agreeing is not ground truth (Q9.36). *(Review: the first answer gave review to the **Priority** layer, with no context. Owner agreed.)*

**Q6.17 Running AI-generated code against a test suite.**
- **Frame:** Which component owns test execution?
- **Knowns:** Artifact 5, D37: a separate verifier; existing tests never modified.
- **Unknowns:** —
- **Assumptions:** None.
- **Decision (6.6):** Two components: the sandbox runner executes; the verifier decides what runs and judges results. The model writes the code; the **Sandbox** only runs it. *(Owner agreed.)*

**Q6.18 Managing approval.**
- **Frame:** Which component manages human authorization?
- **Knowns:** Checkpoint 2 after verification.
- **Unknowns:** —
- **Assumptions:** None.
- **Decision (6.6):** The approval service: decisions, SHA binding, voiding, single use, approver authorization. It is not part of the dashboard. *(Owner agreed.)*

**Q6.19 Executing an approved change to an outside system.**
- **Frame:** Which component performs outside writes?
- **Knowns:** After approval the platform pushes the **Fix branch** and opens the pull request (D42); notifications are sent.
- **Unknowns:** —
- **Assumptions:** P21 (Artifact 5).
- **Decision (6.6):** The trusted dispatcher, the only outside writer. Its allowlist and the token's scope set by the **Organization** limit it together. *(Review: the first answer said outside writes are out of scope. Owner agreed.)*

**Q6.20 Verifying recovery.**
- **Frame:** Which component independently confirms the repair worked?
- **Knowns:** FR-14; the MVP has the engineer mark recovery.
- **Unknowns:** U11.
- **Assumptions:** P19 (Artifact 4).
- **Decision (6.6):** The recovery verifier compares the **Fix** version's error rate with the pre-incident rate over the watch period; otherwise it reopens with the UC6 choice. *(Review: "error rate went down" sharpened. Owner agreed.)*

**Q6.21 Where large logs, diffs and test output go.**
- **Frame:** Where are artifacts too large for database rows stored?
- **Knowns:** Monitoring keeps logs for about 7 days (P2); unapproved **Fixes** never reach GitHub (D42); checkpoint 2 and the audit need test output (FR-25).
- **Unknowns:** Retention (Layer 12).
- **Assumptions:** None.
- **Decision (ADR-15, D58):** An artifact store, with references and hashes in the database. Unapproved diffs and test output are stored there; approved changes are read from GitHub. Rules in code decide what is stored. *(Review: the first answer stored only actionable lines and relied on GitHub and engineers' machines. Owner agreed.)*

**Q6.22 Exposing the platform's own health.**
- **Frame:** Which component collects and exposes platform telemetry?
- **Knowns:** —
- **Unknowns:** U30.
- **Assumptions:** None.
- **Decision (6.6):** Each process exposes metrics, liveness and readiness; OpenTelemetry traces; Prometheus scrapes; Grafana shows. Errors after retries are reported through metrics and traces, not by calling a coordinator. *(Review: the first answer proposed a coordinator for many services. Owner agreed; he considers Prometheus outside the platform, which Claude questioned, see U30.)*

### C. Technology selection

**Q6.23 HTTP framework.** **Decision (ADR-01):** FastAPI, for Pydantic validation, async support and OpenAPI docs; it replaces the MVP's Flask. *(Review: "it is trending" is not a reason. Owner agreed.)*

**Q6.24 Database.** **Decision (ADR-03):** PostgreSQL. SQLite is an embedded file, not a hosted service; it is rejected for one writer at a time and no row-lock claim. *(Owner agreed; the row-lock claim was explained.)*

**Q6.25 Schema changes.** **Decision (ADR-04, ADR-05):** SQLAlchemy and Alembic, with ordered, versioned migrations applied once, destructive ones reviewed with a backup. *(Review: the first answer said git tracks changes and proposed Prisma, mainly a TypeScript ORM. Owner agreed.)*

**Q6.26 Durable workflows.** **Decision (ADR-06, D53):** Temporal, because retries, crash replay, durable timers and approval signals are all required. *(The owner asked what workflow options exist; Claude listed a database queue, task queues, durable workflow engines and batch orchestrators. Owner chose Temporal.)*

**Q6.27 Model providers.** **Decision (ADR-07, D55):** The Claude Agent SDK by default, carried over from the MVP; a Tinker adapter behind the gateway, used once Artifact 2's custom-model triggers hold. *(Review: the first answer proposed OpenAI, Gemini and Claude at once, against Artifact 2 and his own Q6.33. Owner chose Claude and Tinker.)*

**Q6.28 Hiding provider differences.** **Decision (6.6):** Adapters behind the model gateway, so the agent calls one interface and switching providers doesn't rewrite it. *(The owner asked why; explained.)*

**Q6.29 Runbook retrieval.** **Decision (ADR-08, D57):** BM25 first. *(Review: hybrid search needs embedding infrastructure before evidence of misses. Owner agreed. RAG approaches were explained: BM25, dense vectors, hybrid, reranking, heading-aware chunking, metadata filters.)*

**Q6.30 Isolation.** **Decision (ADR-09):** Hardened Docker containers (Artifact 5, C-07); stronger isolation later (U27). *(Owner agreed.)*

**Q6.31 Observability.** **Decision (ADR-10–ADR-12):** Prometheus, Grafana and OpenTelemetry, with no sensitive data exported. *(Owner agreed.)*

**Q6.32 Local development.** **Decision (ADR-13):** Docker Compose. The worker starts **Sandbox** containers through Docker, so its Docker access is a security boundary (U29). *(Owner believes this is covered by the read-only mount from Layer 5; Claude disagrees, see U29.)*

**Q6.33 Technologies to avoid at first.** **Decision (6.8):** Kubernetes, Kafka, microservices, a vector database, Redis and extra providers, until measured triggers (Artifact 2, R7) justify them. *(Owner agreed and revised Q6.27 and Q6.29 to match.)*

**Candidate stack.** Every row accepted (Artifact 6, 6.4). *(The owner first named Prisma, then chose SQLAlchemy and Alembic; first wanted hybrid search, then chose BM25.)*

### D. Architecture views

**Q6.34 Showing the whole architecture.** **Decision (6.1–6.3):** The C4 model: context, then containers, then components, each zoomable into the next. *(Owner agreed.)*

**Q6.35 API, PostgreSQL and Temporal.** **Decision (6.2):** Temporal is its own component, a server with its own store. API → PostgreSQL with an outbox → Temporal → workers. *(Review: the first answer drew Temporal as the lines between boxes. Owner agreed.)*

**Q6.36 Model gateway to many providers.** **Decision (6.3):** One gateway box in the big picture, with its own view showing each provider adapter. *(Owner agreed.)*

**Q6.37 Sandbox, approval and dispatcher.** **Decision (6.3, 6.7):** Sequential; the **Sandbox** has no arrow to the dispatcher or outside; only the approval service connects to the dispatcher, with an action ID; the dispatcher reloads the approved action. *(Owner agreed.)*

**Q6.38 Modules versus processes.** **Decision (6.2):** Processes are outer boxes; modules sit inside them. *(Owner agreed.)*

**Q6.39 Components needing their own security boundary.** **Decision (6.7, D61):** A component runs untrusted code, reads untrusted content, holds credentials, writes outside the platform, or writes to the platform's database. *(Review: the first answer described colour, which is how to show it. Owner agreed and added database writes.)*

---

## Part 2 — Conversation log

| Questions | Agent | Conversation | Decision reached | Open unknowns and owner | Artifact section |
| --- | --- | --- | --- | --- | --- |
| Q6.1–Q6.39 (first pass) | Solo | `discussions/layer6_solo_answers_part1.txt`, `…_part2.txt`, `…_part3.txt` | First answers; clarity asked on Q6.6, Q6.8, Q6.12, Q6.13, Q6.26, Q6.28, Q6.29 | — | All |
| Q6.1–Q6.39 | C | Claude chat, 2026-12-10 (review round 1) | Disagreements on Q6.1–Q6.4, Q6.7–Q6.10, Q6.13, Q6.16, Q6.19, Q6.21–Q6.25, Q6.27, Q6.29, Q6.35, Q6.39; candidate table not covered | — | All |
| Q6.1–Q6.39, candidate stack | C | `discussions/layer6_review_responses_part1.txt`, `…_part2.txt` | Owner agreed to most points; candidate stack accepted; fairness clarified; Claude and Tinker chosen | U29, U30 (Siddharth PG) | All |
| Q6.3, Q6.4, Q6.22, Q6.24, Q6.26, Q6.32 | C | Claude chat, 2026-12-10 (briefs) | Explained | U29, U30 | 6.2, 6.6 |
| (all) | G | **Not used, by the owner's decision** | — | — | — |

## Part 3 — Where Claude and ChatGPT disagreed

ChatGPT was not consulted (the owner's decision). Disagreements between the owner and Claude that changed a decision:

| Question | Owner's first position | Claude's position | Resolution |
| --- | --- | --- | --- |
| Q6.1 | Separate functions fix the timeout | Return at once; work in the background | Owner agreed |
| Q6.2 | Synchronous means dependent | Synchronous means inside the request | Owner agreed |
| Q6.4 | First come, first served | Conflicts with NFR-07 | Owner clarified: across **Organizations** only; Claude agreed (D52) |
| Q6.7, Q6.8 | Microservices | Modular monolith, two entry points | Owner agreed (D50, D51) |
| Q6.9 | The investigator receives and validates | Intake does | Owner agreed (D59) |
| Q6.10 | An agent memory component decides what to store | A persistence module with schemas | Owner agreed |
| Q6.16 | The **Priority** layer reviews, with no context | A separate critic with the evidence | Owner agreed (D60) |
| Q6.19 | Outside writes are out of scope | Push and pull request go through a dispatcher | Owner agreed |
| Q6.21 | Store only actionable lines; diffs live in GitHub | An artifact store; unapproved diffs never reach GitHub | Owner agreed (D58) |
| Q6.25 | Git tracks schema changes; Prisma | Alembic applies them; SQLAlchemy | Owner agreed |
| Q6.27 | OpenAI, Gemini and Claude | One provider first | Owner chose Claude and Tinker (D55) |
| Q6.29 | Hybrid search | BM25 first | Owner agreed (D57) |
| Q6.35 | Temporal is the lines | Temporal is a server | Owner agreed |
| Q6.22 | Prometheus counts as outside the platform | It runs beside the platform | Open (U30) |
| Q6.32 | The Docker access is solved by Layer 5's read-only mount | The read-only mount protects the host from the **Sandbox**; the worker's Docker access is a separate risk | Open (U29) |

## Part 4 — Assumption register (all provisional; owner Siddharth PG)

| ID | Assumption | Validation condition |
| --- | --- | --- |
| P28 | **Organizations** keep runbooks the platform can be given read access to | Confirmed at onboarding |
| P29 | Temporal's operating cost is acceptable for a solo builder | Measured while running version 2 locally and in its first deployment |
| P30 | The Claude Agent SDK can run with an **Organization's** own API key in version 2 | Checked before the first outside **Organization** (O5) |

## Part 5 — Decision log

| # | Decision | Kind | Rationale | Validation evidence |
| --- | --- | --- | --- | --- |
| D50 | Modular monolith; no separately deployed services | Engineering | Solo builder; Artifact 2, 2.3 | Artifact 2, R7 triggers not met |
| D51 | One codebase, two entry points: API and worker | Engineering | Already working in the MVP | Both processes run from one package |
| D52 | **Priority** order within an **Organization**; first come, first served across **Organizations**; 2 active per **Organization** | Engineering | One **Organization's** **Priority** means nothing to another | Load test with two **Organizations** |
| D53 | Temporal replaces the MVP's database queue | Engineering | Retries, replay, timers and approval signals are all required | Workflow crash and approval tests (Layer 8) |
| D54 | Transactional outbox between PostgreSQL and Temporal | Engineering | The two systems cannot commit together | Layer 7 failure tests |
| D55 | The Claude Agent SDK by default; a Tinker adapter used once a custom-model trigger holds | Provisional | No MVP rework; Artifact 2, 2.4 | Artifact 2 custom-model triggers |
| D56 | FastAPI, Pydantic, SQLAlchemy, Alembic, Prometheus, Grafana, OpenTelemetry, Docker Compose and uv accepted (ADR-01–ADR-05, ADR-10–ADR-14) | Provisional | Each fits a named responsibility | Built in version 2 |
| D57 | BM25 for runbook retrieval | Provisional | Exact identifiers; no embedding infrastructure | Retrieval evaluation (Q10.51) |
| D58 | An artifact store for large logs, unapproved diffs and test output | Engineering | Audit, reproduction and D42 | Retention policy (Layer 12) |
| D59 | Intake, in the API, receives and validates incidents | Engineering | Validation is not investigation | Intake tests |
| D60 | A separate critic reviews hypotheses and the diagnosis | Engineering | Independent of the **Priority** proposal | Critic evaluation (Q9.52) |
| D61 | A component gets its own security boundary when it runs untrusted code, reads untrusted content, holds credentials, writes outside the platform or writes to the platform's database | Engineering | Artifact 5, 5.4 | Architecture review |

## Part 6 — Unresolved

| ID | Unknown | Owner | Condition that resolves it |
| --- | --- | --- | --- |
| U29 | How the worker starts **Sandbox** containers without its Docker access becoming root on the host (for example, a separate sandbox-runner process, rootless Docker, or a restricted Docker proxy) | Siddharth PG | Decided in Layer 11 |
| U30 | Where NFR-01's outside health check runs: Prometheus on the same host stops with it | Siddharth PG | Decided before version 2 is deployed |
| U31 | Each provider's exact capabilities behind the gateway | Siddharth PG | Layer 10, provider capability matrix |
| U32 | Where the artifact store lives (local disk or object storage) | Siddharth PG | Decided when version 2 is first deployed |
| U33 | Whether Temporal's history size or determinism limits fit long investigations | Siddharth PG | Layer 8 |
