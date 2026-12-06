---
type: design-tdd
repos:
  - identifier: "Proudprogamer/AI-SRE"
    sha: 95b7090b8d55539cace75243d600ba7069ea16e7
flow: tdd
system_design_approved: 2026-12-06 (Siddharth PG)
program_design: skipped; Genesis planning replaces it
---

# AI SRE MVP — Technical Design

Inputs: `01-request-ai-sre-mvp.md` (MVP scope, open point O1) and `03-research-ai-sre-mvp.md` (findings and open questions 1–5). Technology choices made here are **provisional for the MVP** and can change as the project grows.

## System Design

### The whole system at a glance

The same flowchart, larger, is in [diagram-system-design.html](diagram-system-design.html); open it in a browser. Solid arrows are the main flow; dotted arrows show which component a stage uses or where it appears. Diamonds are the two human checkpoints.

```mermaid
flowchart TB
  subgraph CLIENT["Stand-in client - deployed by hand, not part of the AI SRE"]
    GH[("GitHub repo: Flask test app")]
    RENDER["Render free web service: Flask test app"]
    GH -->|"builder pushes or merges, Render deploys"| RENDER
  end
  ENG(["On-call engineer"])
  subgraph PLATFORM["AI SRE - runs locally"]
    DASH["React Engineer dashboard: incidents, evidence, notifications"]
    API["Python API: validate, record, queue"]
    DB[("PostgreSQL: incidents, jobs, checkpoints, timeline")]
    subgraph WORKER["Python worker - claims a job, checkpoints after every stage"]
      EV["Gather evidence: read-only adapters, mask, store"]
      HYP["Hypotheses + proposed Priority: model, no tools"]
      CP1{"Checkpoint 1: engineer verifies Priority"}
      LOOP["Hypothesis loop, up to 2 in parallel: failing test, Fix, 3 gates, max 3 attempts each"]
      INC["Inconclusive: escalate, no Fix branch"]
      CP2{"Checkpoint 2: approve, reject, request changes"}
    end
    MODEL["call_model: Claude Agent SDK on Pro plan; token cap, timeouts, retries, schema check"]
    SANDBOX["Docker Sandbox per Hypothesis test: git worktree, no network, CPU and memory caps"]
  end
  ENG -->|"sees errors, raises Incident"| DASH
  DASH -->|"HTTP"| API
  API -->|"record + enqueue"| DB
  DB -->|"worker claims job"| EV
  EV -->|"read logs, deploys, metrics"| RENDER
  EV -->|"read diff"| GH
  EV --> HYP
  HYP --> CP1
  CP1 -->|"noise or not fixable"| STOP1(["Stopped"])
  CP1 -->|"accepted or changed"| LOOP
  LOOP -->|"no hypothesis confirmed"| INC
  LOOP -->|"Fix passes all 3 gates"| CP2
  CP2 -->|"request changes"| LOOP
  CP2 -->|"approve"| APP(["Fix approved, Sandbox thrown away"])
  CP2 -->|"reject"| REJ(["Fix rejected, engineer takes over"])
  APP -->|"engineer merges and deploys, then clicks"| REC(["Mark recovered: Recovered"])
  REJ -->|"engineer fixes by hand, then clicks"| REC
  HYP -.-> MODEL
  LOOP -.-> MODEL
  LOOP -->|"run tests"| SANDBOX
  LOOP -->|"write Fix branch only"| GH
  CP1 -.->|"shown in"| DASH
  CP2 -.->|"shown in"| DASH
  INC -.->|"shown in"| DASH
```

Paused (waiting on the engineer, the model or capacity) and Cancelled (FR-15) can happen at any stage and are left out of the chart for readability.


### One codebase runs as two processes: an API that records and queues, and a worker that investigates (decided 2026-12-06)

The API validates an alert or manual submission, records the Incident, queues a job and returns within QR-01's bound. The worker claims queued jobs and runs FR-01's stages, saving a checkpoint after each stage. The database is both the store and the queue. It is one application and one deployable (A2 2.3), with no extra infrastructure.

```mermaid
flowchart LR
  Alert[Alert webhook / CLI / HTTP submit] --> API[API process]
  API -->|record Incident + enqueue job| DB[(Database: incidents, jobs, checkpoints, timeline)]
  Worker[Worker process] -->|claim job, heartbeat, checkpoint per stage| DB
  Worker --> Ext[Monitoring / repo / Sandbox / model / messaging]
```

The platform's own code provides crash recovery (NFR-02):

```text
claim       one transaction: take the oldest queued job no one holds; mark it held, heartbeat = now
heartbeat   every ~10 s while working; a sweeper requeues held jobs whose heartbeat is older than ~60 s
checkpoint  after each stage, save {incident, stage, result}; on resume, skip checkpointed stages
```

The timings are provisional; U19 measures the resume time. When the database is unavailable, the worker cannot checkpoint, so it stops before any step with side effects (NFR-03).

Rejected:
- **One process** (intake would fail together with investigations).
- **A durable workflow engine** (extra infrastructure that A2 2.4 says to add only when the platform's own operation shows a need).

### PostgreSQL holds the Incident records, the job queue, the checkpoints and the timeline (decided 2026-12-06)

PostgreSQL runs in Docker locally and as one instance on the chosen cloud. It is chosen for its features, not for volume (the MVP has one Organization and few Incidents; U2 stays provisional):

| Need | How PostgreSQL meets it |
| --- | --- |
| API and worker write at the same time (decision 1) | Concurrent writers |
| Job claim without clashes (NFR-02) | `SELECT … FOR UPDATE SKIP LOCKED` on the jobs table |
| Evidence of varied shape (FR-05) | JSON columns beside fixed columns for source, query, time and link |
| Append-only timeline (FR-16) | Insert-only table; updates and deletes refused |
| Stop and resume test (NFR-03) | The container can be stopped mid-investigation |

Rejected:
- **SQLite** (one writer at a time; no row-lock claim; NFR-03 does not map onto a file).
- **PostgreSQL plus Redis** (two stores to keep in step; not needed at this volume).

### The On-call engineer works in a basic Engineer dashboard, which also carries notifications (decided 2026-12-06)

Artifact 2 was updated (2.3, 2.5, 2.6; D29; assumption P5a).

- **What the dashboard does.** The engineer sees each Incident with its evidence, hypotheses and timeline. They verify or change the Priority (checkpoint 1). They review the Fix, the commit it was tested on, the diff and the test results, then approve, reject or request changes (checkpoint 2).
- **Notifications.** For the MVP, notifications are shown in the dashboard. The engineer is assumed to be watching it (P5a). Messaging-app notifications are open point O2; when added, they extend the dashboard.
- **Approval binding.** The approval sends the commit ID the engineer saw. The API accepts it only if it matches the tested commit (FR-12).
- **Rejected:**
  - **Slack as the main interface** (less control over the approval and Priority screens, and Slack carries no commit).
  - **Teams** (needs a registered cloud bot before the first message).
  - **Command line and HTTP API only** (hard to read for these decisions).

### The platform is Python (API and worker); the Engineer dashboard is a React app that calls the API (decided 2026-12-06)

```mermaid
flowchart LR
  Dash[React Engineer dashboard] -->|HTTP, on engineer action| API[Python API]
  API --> DB[(PostgreSQL)]
  Worker[Python worker] --> DB
```

- **Why Python.** The platform shares a language with the code it fixes: it reads Python stack traces, writes Python Fixes and runs Python test suites in the Sandbox (FR-10, FR-11).
- **One codebase.** The API and worker share it, as decision 1 requires.
- **The dashboard.** It is a plain React app with no server of its own; it calls the API whenever the engineer acts.
- **Rejected:**
  - **Next.js for everything** (the worker would drive Python tools from TypeScript and still need its own process).
  - **Python with a Next.js dashboard** (a second server whose features go unused).

### A Flask test application on Render stands in for a client's production service (decided 2026-12-06)

The test application is **not part of the AI SRE**. It plays the role of an Organization's production service, so the AI SRE has something real to investigate.

```mermaid
flowchart LR
  subgraph Client["Stand-in client (deployed by hand)"]
    Repo[GitHub repo: Flask test app] -->|builder pushes or merges| Render[Render free web service]
  end
  subgraph Platform["AI SRE (runs locally)"]
    Dash[Engineer dashboard] --> API[Python API]
    Worker[Python worker]
  end
  Worker -->|read: logs, deploys, metrics| Render
  Worker -->|read code; write Fix branch only| Repo
```

- **Who deploys.** The builder deploys and breaks the test application by hand. To recreate Incident A, change an environment variable and redeploy; the app starts returning 500s. Merging an approved Fix branch makes Render deploy it, which is a human action, as for a real client.
- **How the AI SRE connects.** It holds a Render API key and a GitHub token, and treats them like a real client's access (A2 access table):
  - On Render it only reads logs, deploys and metrics. It never triggers deploys or changes settings, even though the key could (A1 1.5).
  - On GitHub it reads code and writes only to the Fix branch.
- **Single cloud.** Render is the MVP's one cloud provider. The AI SRE itself runs locally.
- **Real incident.** The test application is a real production deployment run by the builder, so its failures count as Real incidents (A2 2.2; P20).
- **To verify first.** Log and metric access through Render's API or MCP on a free Hobby workspace. If it is blocked, fall back to running the test app locally and record a Real-incident exception.
- **Free-tier limits.** The app sleeps after 15 minutes idle and takes about a minute to wake. Logs are kept for 7 days (covers P2).
- **Rejected:**
  - **Local only** (no real deployment; Incident A's config change would have to be imitated).
  - **Local and Render** (two adapters; more than the MVP needs).

### Evidence is gathered by a fixed step through read-only adapters, masked and stored before the model sees it (decided 2026-12-06)

```text
gather_evidence(incident)
  in parallel, each with a timeout, retries and a circuit breaker (NFR-12):
    render.logs(service, since = last deploy − margin)
    render.deploys(service)              # each with commit and time
    render.metrics(service)              # if the free tier allows
    github.diff(last_good_commit, failing_commit)
  mask credentials and personal data (NFR-08)
  store each EvidenceItem {source, query, time, link, body} (FR-05)
  record missing sources (FR-05)
the model receives only stored, masked evidence
```

- **Two adapters.** One for Render's API and one for GitHub's API, behind one evidence interface (A3 3.2). The adapters contain read calls only, so the AI SRE is read-only by construction (decision 5).
- **Deciding checks.** FR-08's deciding checks, such as "errors on the old version?", are predefined queries in this step.
- **Rejected:**
  - **The model fetching through MCP tools** (raw output reaches the model before masking, which breaks NFR-08; read-only would depend on the model; FR-05 fields not guaranteed).
  - **The fixed step plus model-callable read tools** (more to build). It can be added later on the same adapters if the fixed list proves too narrow.
- **Open point O4.** How a configuration change becomes visible to the AI SRE. Environment values are not in git, so this is decided while testing the MVP's incidents (see decision 8 for the direction).

### Checkpoint 2 ends the platform's work; the engineer later marks the Incident recovered (decided 2026-12-06)

```text
approve(incident, commit_seen)
  check commit_seen == tested commit; approval not expired or voided   (FR-12, QR-05)
  record approver and time in the timeline                              (FR-13, FR-16)
  throw away the Sandbox                                                (FR-13)
  state → Fix approved; the dashboard shows the Fix branch and commit to merge and deploy

reject(incident, reason)
  record who rejected and why
  throw away the Sandbox; ask whether to keep or delete the Fix branch  (as FR-15)
  state → Fix rejected; the engineer takes over

request_changes(incident, comment)
  rework → retest → checkpoint 2 again                                  (FR-01 stage 11)

mark_recovered(incident)            # available after Fix approved or Fix rejected
  record who and when; state → Recovered
  the platform does not verify recovery (FR-14 deferred, O1)
```

```mermaid
stateDiagram-v2
  AwaitingApproval --> Rework: request changes
  Rework --> AwaitingApproval: retested
  AwaitingApproval --> FixApproved: approve (commit matches)
  AwaitingApproval --> FixRejected: reject
  FixApproved --> Recovered: engineer clicks Mark recovered
  FixRejected --> Recovered: engineer clicks Mark recovered
```

- **New states.** Fix approved, Fix rejected and Mark recovered are added to the glossary.
- **Time to resolve.** The engineer-reported Recovered time gives each Incident an end time, so time to resolve (A1 1.6) can be measured.
- **Rejected options:**
  - **End at approval with no recovery mark** (no end time to measure).
  - **Reject sends the Incident back to the hypotheses** (the hypothesis loop already ran before the Fix was proposed).

### Each Hypothesis test runs in its own Docker container on a git worktree (decided 2026-12-06)

```text
setup, once per Organization:  git clone test-app → the platform's local repo
per Hypothesis test (up to 2 in parallel, QR-07):
  git worktree add <dir> -b fix/<incident>-<n>      # shares one clone; no full copy (A2 2.3)
  docker run --cpus=1 --memory=1g --network=none -v <dir>:/app python:3.x
    install dependencies, then:
    reproduce:  the failing test hits the endpoint and gets the production error (FR-01 stage 8, FR-10)
    after the fix:  failing test passes, existing suite passes, build passes (FR-11)
  collect the three results with the commit they ran on
at checkpoint 2 or cancel:  stop the container; git worktree remove
```

- **The three gates (FR-11).** All three must pass on the same commit, in the Fix's own Sandbox:
  1. The failing test written before the Fix fails without it and passes with it.
  2. The existing test suite passes.
  3. The build passes: dependencies install, the code compiles, and the app imports and starts.

  A failed gate counts as one Fix attempt (decision 10).
- **Who creates what.** The platform creates the worktree on the host and mounts it into the container; Docker does not clone anything.
- **How the error is reproduced.** Through the Flask test client inside pytest, which also becomes FR-10's permanent failing test. Starting the app inside the container and calling it is also possible.
- **Limits.** Docker enforces NFR-05's CPU, memory and time caps. The numbers above are placeholders until U13 is set.
- **Rejected:**
  - **A virtual environment on the host** (no caps; model-written code runs with the user's access; parallel runs clash).
  - **A hosted sandbox service** (another account; the code has to be uploaded, which is a copy).
- **Direction for O4 (configuration regressions), confirmed while testing:**
  - The platform never sees production config values, and engineers use different values for development.
  - The Sandbox runs the app with development values and varies them until it reproduces the same error signature as production (exception, line, endpoint). That localizes the key.
  - The production stack trace and `.env.example` (key names and types) narrow the search.
- **To resolve under O4.** For a pure config regression the real fix is a production environment value, which is outside git and outside the platform's reach. The Fix branch may then hold only a test or a code guard, with the config change given to the engineer as a note.

### The model proposes a Priority on a four-level scale, citing evidence for each input; the engineer decides (decided 2026-12-06)

| Level | Meaning |
| --- | --- |
| P1 | Complete outage, or a critical path (such as login or checkout) failing for most users |
| P2 | Partial outage (some endpoints or a share of users failing), or severe slowness |
| P3 | Minor: a limited endpoint, a workaround exists, or mild slowness |
| P4 | Cosmetic, or no user impact |

At checkpoint 1 the engineer can also choose:
- **Noise:** the Incident stops.
- **Not fixable:** for example an external service is down. The Incident gets no Priority and never reaches Fix work (A2 R10).

```text
proposal = {level, reason,
            inputs: {kind, error_rate, endpoints, critical_path, trend},   # A3 3.1
            evidence_ids}
engineer at checkpoint 1: accept | change level | noise | not fixable
```

- **Queue order.** Waiting Incidents are ordered by the proposed level, then by the verified level once checkpoint 1 is done (A2 2.3, NFR-07).
- **Editable wording.** The scale's wording lives in configuration, so it can be adjusted after the first Incidents.
- **Rejected:**
  - **A calculated Impact × Urgency rule** (needs thresholds that U8 says are unknown).
  - **No scale** (breaks A1 1.3: the platform proposes a Priority).

### Every model call goes through the platform's own thin client, which wraps the Claude Agent SDK and enforces Layer 4's limits (decided 2026-12-06)

```text
call_model(stage, prompt, schema, incident, tools)
  check token cap for the Incident and per stage (QR-06; replaces NFR-06's money budget)
      → at 80%: warn in the dashboard; at the cap: Pause and ask the engineer
  run Claude Agent SDK query with the stage's allowed tools, with a timeout (QR-03: ≤60 s short, ≤5 min long)
      → provider error or usage limit reached: retry up to 3 times, then Pause and notify (QR-04, A2 P3)
  validate output against the stage's schema
      → malformed: retry once with the error, then escalate (QR-04)
  record tokens, duration and outcome in the timeline (FR-16, NFR-11)
```

| Stage | SDK tools allowed |
| --- | --- |
| 6 hypotheses and proposed Priority; 8 deciding checks | None (structured output only; the model sees stored, masked evidence) |
| 9–10 failing test and Fix | Read and Edit, limited to that Hypothesis test's worktree |
| All stages | Never Bash or web. Tests run only in the Docker Sandbox, started by the platform, which passes results back |

- **Loop limit.** At most 3 Fix attempts per hypothesis (provisional; measured on the demo Incidents). Past that, the hypothesis counts as looping without progress, so it is refuted or escalated (A3 3.10).
- **Authentication.** The SDK is signed in with the builder's Claude Pro plan; calls draw from the plan's usage limits. How the platform reaches a model in production is undecided (open point O5); the thin client keeps that change in one place.
- **Rejected:**
  - **An agent framework running the loop** (competes with the lifecycle's own stages and checkpoints).
  - **A multi-provider router** (one provider in the MVP).

### Offline tests use a fake model to test the platform's behavior; Real incidents always use the real model (decided 2026-12-06)

```text
tier 1  offline: every change; free and repeatable
  FakeModel replaces call_model and returns:
    - scripted good outputs per stage
    - outputs recorded from earlier live runs on Real incidents
    - scripted failures: timeout, provider error, usage limit, malformed output  (QR-03, QR-04)
  checks the lifecycle, checkpoints, limits, masking and timeline, not the model's judgment

tier 2  live: before a demo or milestone; uses the Pro plan
  break the Flask test app on Render → raise the Incident from the dashboard → full run with the real model
  = A4's validation runs for Incidents A, B and C
```

- **Where the fake plugs in.** At `call_model`, because the Agent SDK runs the Claude Code program rather than making HTTP calls from Python, so HTTP record-and-replay tools cannot capture it.
- **Artifact 2 clarified.** Section 2.2 now says the synthetic-fixture ban covers Incidents, not model responses (D31).
- **Rejected:**
  - **Live only** (uses up the plan's limits; varies between runs; QR-03 and QR-04 cannot be produced on demand).
  - **Offline only** (never shows whether the model diagnoses real Incidents).

### The MVP passes when each demo Incident ends as Artifact 3 expects; nothing is quantified (decided 2026-12-06)

| Incident | Pass when |
| --- | --- |
| A, config regression | Config cause found and cited; Fix approved; engineer marks it recovered |
| B, code regression | Code cause found; failing test turns passing in the Sandbox; Fix approved; engineer marks it recovered |
| C, insufficient evidence | Outcome is inconclusive; zero Fix branches; escalated with the missing evidence listed |

- **Limitation (D32).** No baselines, rates or latency targets are measured in the MVP. Layers 1–4's quantified decisions still stand and are measured in the next version.
- **No Investigation limit.** There is no Human baseline, so the MVP has no Investigation limit. The hard ceilings (step timeouts, Sandbox caps, 3 Fix attempts per hypothesis, token cap) and cancellation still apply.
- **Rejected:**
  - **Counted measures with a builder-timed baseline** (no numbers yet).
  - **Both together** (more than the MVP needs).

## Program Design

<Starts after System Design is approved.>

## Patterns to Follow

No code exists yet. Patterns will come from the decisions above and from the research (section 8: act–observe loop with step and cost limits; read-only trusted tests).

## Scope

One Organization, Python only, one cloud provider, requirements tagged M1; the platform's work ends at approval (A1 1.5). FR-14 and FR-13's pull request step are deferred (O1).
