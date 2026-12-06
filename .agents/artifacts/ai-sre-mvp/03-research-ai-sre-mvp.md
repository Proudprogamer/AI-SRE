---
date: 2026-12-05T22:15:00+05:30
repos:
  - identifier: "Proudprogamer/AI-SRE"
    sha: 95b7090b8d55539cace75243d600ba7069ea16e7
topic: "AI SRE MVP: what Layers 1–4 decided, and how SRE teams and existing tools work today"
type: research
tags: [research, sre, priority, coding-agents, approval, testing, evaluation, observability]
status: complete
flow: tdd
---

# Research: AI SRE MVP (Layers 1–4)

## Research Question

The 15 questions in `02-research-questions-ai-sre-mvp.md`, grouped as: how SREs work (1–2), incident priority (3–4), evidence and diagnosis (5–6), how the agent fixes code (7–8), human approval (9–10), tests for the platform (11–12), observability and evaluation (13–14), scope across artifacts (15).

MVP scope, from `01-request-ai-sre-mvp.md`: one Organization, Python only, one cloud provider, requirements tagged M1, and the platform's work ends at approval (open point O1 defers FR-14 and the pull request step in FR-13).

## Research Methodology

The repository holds documents, not code, at `95b7090` (plus today's uncommitted owner edits in Layer 1). "Current state" means what Artifacts 1–4 and their worksheets decided. Citations use `file:line`. External practice comes from three web searches run today; links are given per finding. No checks were run, because there is no code to run.

Short names: A1–A4 = `layer-0N-*/Artifact_N_*.md`; W2–W4 = `LayerN_Worksheet_Filled.md`.

## Summary

The artifacts already describe a complete MVP lifecycle from alert to approval (A4 FR-01, `Artifact_4:37`), with two human checkpoints: the on-call engineer verifies the Priority, then approves the Fix (A1 1.3, `Artifact_1:45`). Published SRE practice agrees on the human placement. Google, PagerDuty and Atlassian all keep declaring, severity, mitigation and closing with a human incident commander, and AI incident tools only *recommend* a severity that a person confirms.

The artifacts name the inputs to Priority (error rate, users affected, failing endpoints, duration and trend, error-budget burn, critical paths such as login or checkout; A3 3.1, `Artifact_3:37`) but define no levels. Every public scale found is qualitative: PagerDuty SEV-1–5, Atlassian SEV1–3, incident.io Minor/Major/Critical. ServiceNow alone computes priority as Impact × Urgency. None gives numeric thresholds.

The Fix path is specified as failing test first, minimal change on a Fix branch, and three gates (failing test now passes, existing suite passes, build passes) in a Sandbox built around the codebase (A4 FR-10, FR-11; A2 2.3). Open-source coding agents (SWE-agent, mini-swe-agent, OpenHands, Aider) use a similar act-observe loop in Docker with step and cost limits. In those tools, reproduction-first is a prompt instruction rather than something the harness enforces. Published work shows agents often edit tests to make them pass.

For testing and evaluation, the artifacts validate every M1 requirement on the builder's own production test deployment, because synthetic incident fixtures are ruled out (A2 2.2). Outside practice keeps model calls repeatable with recorded responses or fake models. Repair is scored with SWE-bench-style fail-to-pass and pass-to-pass tests. Diagnosis is scored with accuracy over a fixed case set (OpenRCA, RCAEval, AIOpsLab, ITBench). Escalation quality has only recent preprint metrics (HiL-Bench, AgentAbstain).

## Detailed Findings

### 1. FR-01 covers the investigation half of an engineer's process; mitigation, closing and postmortem stay human and have no requirement

A3 3.10 (`Artifact_3:192`) lists how engineers run an incident: detect, triage and declare, assign an incident commander, investigate, mitigate, resolve, monitor recovery, close, postmortem. FR-01 (`Artifact_4:37`) lists 14 platform stages. Mapped together, with the MVP cut at approval:

```mermaid
flowchart LR
    subgraph EP["Engineer practice (A3 3.10)"]
      D[Detect] --> T[Triage / declare] --> IC[Assign IC] --> I[Investigate] --> M[Mitigate] --> R[Resolve] --> MR[Monitor recovery] --> C[Close] --> PM[Postmortem]
    end
    subgraph MVP["FR-01 in the MVP"]
      F1[1 Acknowledge] --> F2[2 Dedupe] --> F3[3 Record] --> F4[4 Queue] --> F5[5 Evidence + past incidents] --> F6[6 Hypotheses + proposed Priority] --> F7[7 Checkpoint 1] --> F8[8 Reproduce in Sandbox] --> F9[9 Fix branch] --> F10[10 Test] --> F11[11 Rework] --> F12[12 Checkpoint 2]
    end
    D -.-> F1
    T -.-> F6
    T -.-> F7
    I -.-> F5
    R -.-> F12
```

| Engineer step (A3 3.10) | Platform requirement | Notes |
| --- | --- | --- |
| Detect | FR-01 stages 1–3, FR-03, FR-04 | Detection itself is the Organization's monitoring |
| Triage and declare | FR-01 stages 6–7 | Noise is decided by the human at checkpoint 1 (A1 resolved items, `Artifact_1:165`) |
| Assign incident commander | None | The on-call engineer is the only role (A1 1.2) |
| Investigate | FR-05 to FR-09 | |
| Mitigate (rollback, flag off, restart) | None, by design | A1 1.7 non-goal; engineers own it (`Artifact_1:141`) |
| Resolve (permanent fix) | FR-10 to FR-12 | Ends at approval in the MVP |
| Monitor recovery | FR-14 | Deferred (O1) |
| Close, postmortem | None | No requirement found |
| Handover | FR-09 (inconclusive → escalate with evidence, ruled-out hypotheses, missing data) | Matches A3's handoff contents (summary, what was tried, current hypotheses) |

### 2. Published practice keeps every consequential incident decision with a human incident commander

- **Google SRE book, Managing Incidents** ([sre.google](https://sre.google/sre-book/managing-incidents/)) has four roles: Incident Commander, Ops Lead (the only role that changes the system), Communications and Planning. Declare when a second team is needed, customers can see it, or it is unsolved after about an hour. Handover is explicit: the outgoing commander stays until the incoming one confirms.
- **Google SRE workbook, Incident Response** ([sre.google](https://sre.google/workbook/incident-response/)): the order is assess impact, mitigate, find the root cause, fix, postmortem. Mitigation comes before root cause, and teams should declare early. The incident ends when the commander confirms recovery. No severity levels are defined.
- **PagerDuty response guide** ([docs.pagerduty.com](https://docs.pagerduty.com/ops-guides/incident-response-guide/during-an-incident)): the commander decides repair actions. Subject-matter experts propose fixes but act only when the commander says so. The commander declares the incident over.
- **Atlassian handbook** ([atlassian.com](https://www.atlassian.com/incident-management/handbook/incident-response)): the on-call Incident Manager takes the ticket, assesses impact, sets severity, delegates roles and plans handovers. The incident is resolved when business impact ends.

Compared with A1 1.3: published practice puts humans at declare, severity, mitigation and close. The artifacts put humans at Priority (which includes noise) and approval, and leave mitigation and deployment to engineers outside the platform. The two placements are consistent; the artifacts simply leave the commander role to the on-call engineer.

### 3. The artifacts name the inputs to Priority but define no levels

**Who does what.** The platform proposes a Priority from its evidence and the impact of each error. The on-call engineer verifies or changes it, and noise is decided at the same point (A1 1.3 step 2; A2 2.5 R10, `Artifact_2:101`). Failures the platform cannot fix, such as an external service being down, get no Priority and never reach Fix work (A2 R10).

**Queue order.** Before verification, waiting Incidents are ordered by the *proposed* Priority (A2 2.3, `Artifact_2:55`). A higher-Priority Incident moves ahead only after checkpoint 1; the running Incident nearest a checkpoint stops there and is Paused for capacity with its clock stopped (NFR-07, `Artifact_4:301`; D20).

**Inputs named** (A3 3.1, `Artifact_3:37`):
- **Kind:** complete outage, partial outage or Performance degradation
- **Error rate:** failures ÷ total requests, where failed means 5xx (P13)
- **Users affected:** absolute number
- **Which endpoints fail:** including critical paths such as login or checkout
- **Duration:** how long it has lasted and whether it is still rising
- **Error-budget burn rate**
- **Declaration conditions:** breach of a reliability target, share of users, critical path failing, lasting beyond a threshold, or coordination needed

The Organization's own targets and thresholds are unknown (U8).

**Scale.** None is defined. "P0/P1" appears only in the Layer 1 transcript (`layer1_transcript.txt:91`, `:690`). Priority is separate from hypothesis ranking (FR-06) and from requirement priority (A4 Conventions, `Artifact_4:23`).

**What A3 says about each catalog Incident's inputs:**

| Input | Incident A (config) | Incident B (code) | Incident C (insufficient evidence) |
| --- | --- | --- | --- |
| Kind | Near-complete outage on endpoints that read the changed value; rises with rollout | Partial outage on the affected endpoint(s) | Unknown |
| Error rate | Steps up at the deploy marker, new version only | Up on affected endpoints only | Visible, but cannot be sliced (labels missing) |
| Scope | Every new-config instance | Affected functionality only | Unknown |
| Evidence for impact | Strong (version-labelled metrics, stack traces) | Strong | Weak; proposed Priority rests on the symptom alone |

### 4. Public severity scales are qualitative and impact-based; AI tools recommend a level and a human confirms it

| Source | Levels | What sets the level |
| --- | --- | --- |
| [PagerDuty severity levels](https://docs.pagerduty.com/ops-guides/incident-response-guide/severity-levels) | SEV-1 to SEV-5 (SEV-1/2 are major and page a commander) | Number of customers affected, critical-system impairment, duration or SLA breach, data exposure, likely escalation, and loss of redundancy. Advises metric-driven definitions but gives no numbers. When unsure, assume the higher level; review severity in the postmortem, not mid-incident |
| [Atlassian severity levels](https://www.atlassian.com/incident-management/kpis/severity-levels) | SEV1 critical, SEV2 major, SEV3 minor (4–5-level variants shown) | All customers vs a subset, core functions impaired, workaround available, data loss or breach. SEV1/2 page immediately; SEV3 waits for working hours |
| [ServiceNow priority lookup](https://www.servicenow.com/docs/r/zurich/it-service-management/incident-management/def-prio-lookup-rules.html) | 1 Critical to 5 Planning | Computed from Impact (effect on business) × Urgency (how long it can wait); the field is read-only |
| [incident.io severities](https://docs.incident.io/incidents/severities) | Minor, Major, Critical | Customer noticeability, full outage, data breach. The reporter sets it and can change it later |
| Google SRE books | None | Declaration criteria only (section 2) |

ServiceNow's sample Impact × Urgency matrix:

| Impact \ Urgency | High | Medium | Low |
| --- | --- | --- | --- |
| High | 1 | 2 | 3 |
| Medium | 2 | 3 | 4 |
| Low | 3 | 4 | 5 |

**AI-proposed severity:**
- **[PagerDuty AI Orchestrations](https://www.pagerduty.com/blog/ai/ai-orchestrations-your-easy-button-for-proactive-operations)** (Jul 2026) learns from past responder actions and recommends severity or priority rules, each with a confidence score and the past events it would have matched. A human applies or dismisses each one.
- **[incident.io](https://incident.io/blog/what-is-ai-sre-complete-guide-2026)** compares the alert with historical incidents and service context; engineers verify the recommendation.
- **[Rootly](https://rootly.com/blog/ai-driven-incident-response-best-practices-for-sres)** recommends a severity using customer impact, affected services, alert volume, error rates, SLO burn and business-critical workflows. It lists severity changes among the actions that need human approval.
- **[Jira Service Management](https://support.atlassian.com/jira-service-management-cloud/docs/about-suggestions-on-issue-view/)** and **[Harness](https://developer.harness.io/ai-sre/3.0/ai-sre-for-incident-responders/create-incidents)** suggest severity or priority, and an agent accepts or edits it.

No source publishes numeric thresholds, and none explains how its model works.

### 5. Incident A's evidence exists only if the Python app emits version-labelled telemetry and the deployment record holds the config diff

**What A3 expects for Incident A** (3.3–3.6, `Artifact_3:87–145`):

| Source | Expected evidence | What the app or platform must provide |
| --- | --- | --- |
| Logs | Stack trace at the point the config value is read, only on new-version instances, starting at the deploy | Structured logs with timestamp, level, service/version/env, trace ID, endpoint, status, stack trace, instance; no secrets (3.3) |
| Metrics | 5xx rate steps up at the deploy marker; split by version, only the new version fails; latency may drop; CPU, memory and queues normal | Request counters labelled by status, endpoint and version; duration histogram (3.4) |
| Traces | Error in the app span where the config is used | OpenTelemetry instrumentation, W3C `traceparent` (3.5) |
| Deployment | Recent deploy whose record shows a config change; artifact may be unchanged | Version, commit SHA, who deployed, times, config diff with secrets masked, rollout progress (3.6) |

**Access and assumptions behind it.** The A2 access table (`Artifact_2:23`) grants read access to logs, metrics and traces, deployment history and source repositories. Assumptions:
- **P1:** logs always exist
- **P2:** logs are still within retention
- **P10:** config is injected at deploy and recorded separately (W3)
- **P11:** a trace ID is passed between services
- **P12:** telemetry carries a version label, and deploy records include the diff
- **P13:** "failed" means 5xx
- **P14:** failures leave stack traces
- **P17:** monitoring retries webhooks or allows polling (W4)

P19 (deployment history shows when the Fix goes live) matters only to FR-14, which is deferred.

**Proof.** The proof for A is to keep the artifact the same and restore the old config value; the failure stops (3.7, `Artifact_3:146`).

### 6. Hypotheses, diagnoses and the inconclusive outcome have fixed fields that mirror A3's supporting and contradicting evidence

| Requirement | Fields and rules |
| --- | --- |
| FR-05 evidence (`Artifact_4:89`) | From every adapter, in parallel, with timeouts. Time window: from before the last deploy to now. Each item records source, query, time and link. Partial results accepted; missing sources listed |
| FR-06 hypothesis (`:98`) | ID; statement (cause → mechanism → symptom); supporting evidence with links; contradicting evidence; confidence; confirming or refuting test; status (proposed, testing, confirmed, refuted). Ranked by likelihood |
| FR-07 diagnosis (`:116`) | Symptom → area → hypotheses, starting from past Incident records and the deploy diff. No hypothesis without cited evidence. Diagnosis = the hypothesis confirmed by reproduction in the Sandbox |
| FR-08 comparison (`:125`) | Order by evidence quality, strong contradictions and symptom coverage. A cheap deciding check (e.g. "errors on the old version?") runs before any Sandbox test. Combined causes are allowed |
| FR-09 inconclusive (`:134`) | States "inconclusive", gives every hypothesis a status with its evidence, lists missing evidence and what would settle it, attaches no Fix, escalates. Zero Fix branches |

**How these line up with A3:**
- A3 3.8 (`Artifact_3:156`) gives the supporting observations for a deployment hypothesis: errors only on new-version instances, growing with rollout, stack traces in the changed code or config, and a Sandbox revert that stops the failure. FR-06's supporting and contradicting fields hold these.
- A3 3.9 (`:174`) says a database failure after a deploy contradicts the deploy hypothesis only if it also hits the old version, started before the deploy, hits undeployed services, or the database is independently down. FR-06's contradicting field holds these; FR-08's deciding check is the cheapest of them.
- For both, timing alone is never sufficient (A3 3.8).

### 7. The Fix path is test-first on a Fix branch, gated by three test results, in a Sandbox built around the codebase rather than a copy

```text
after checkpoint 1
  reproduce failure in Sandbox            (FR-01 stage 8; A2 2.3)
  write failing test, confirm it fails    (FR-10)
  minimal change, in Incident scope       (FR-10; config or code; MVP: Python)
  commit only to Fix branch               (FR-10; A2 access table)
  every changed line links to hypothesis + evidence  (FR-10)
  gate: test fails→passes, existing suite passes, build passes  (FR-11)
  rework on engineer feedback, retest     (FR-01 stage 11; A1 UC4)
  → checkpoint 2
```

**Sandbox definition** (A2 2.3, `Artifact_2:55`; GLOSSARY):
- It is built *around* the Organization's existing codebase, not a copy, because copying a large codebase takes too long.
- It recreates what reproduction needs, such as a failing external service or dependency.
- It is thrown away once the Fix is approved.
- Wording conflict: A1 still says "isolated copy" (1.3 step 3; UC3; A5 in W1). A2's decision resolved this toward "not a copy".

**Limits.** Step timeouts and Sandbox CPU and memory caps exist, but their values are unset (NFR-05, `Artifact_4:283`; U13). Up to 2 Hypothesis tests run in parallel per Incident (QR-07; D26).

**Open.**
- P6: the failure can be reproduced in a Sandbox. If false, this is an Architecture break.
- How the Sandbox recreates a failing external service or a production config value is not specified.
- The A2 access table grants write access to the Fix branch only, never the main line.

**Testing patterns.** No code or tests exist yet.

### 8. Existing coding agents run an act–observe loop in Docker with step and cost limits; reproduce-first is a prompt instruction, and test tampering is a known failure

| Tool | Reproduce first? | Edit interface | Isolation | Handoff to a human | Loop and stop |
| --- | --- | --- | --- | --- | --- |
| [SWE-agent](https://arxiv.org/html/2405.15793v3) | Prompt asks for a repro script before and after the edit | Originally line-range edit with a flake8 check; now `str_replace` | Docker | Patch on `submit`; a review step removes the repro script and reverts test edits | Thought → action → observation; $4 budget per task in the paper; auto-submits at budget |
| [mini-swe-agent](https://github.com/SWE-agent/mini-swe-agent) | Prompt step: create a repro script | Bash only | Docker or podman, bubblewrap, etc.; each action is a separate subprocess | `git diff` to a patch file | `step_limit`, `cost_limit`, per-command timeout, submit marker |
| [OpenHands](https://arxiv.org/html/2407.16741v2) | Not enforced | `str_replace_editor` plus bash or IPython | Docker sandbox recommended; the local process mode is labelled unsafe | PR through its GitHub action; review in PR comments | `max_iterations`, `max_budget_per_task`, a stuck detector (repeated identical actions or errors), confirmation mode for risky actions |
| [Aider](https://aider.chat/docs/usage/lint-test.html) | No; user-driven | SEARCH/REPLACE, whole-file or udiff | Runs on the user's machine | Git commit per edit; `/undo` | Lints and runs tests after each edit and retries on failure |
| [HolmesGPT](https://github.com/HolmesGPT/holmesgpt) | Investigates telemetry; no code reproduction | Via GitHub tooling (beta) | Read-only, follows RBAC | Analysis to Slack; can open PRs | Agentic task loop; limits not documented |
| [Sentry Seer](https://docs.sentry.io/product/ai-in-sentry/seer/issue-fix) | Root cause from stack traces; adds a regression test on request | Not documented | Not documented | Proposed fix or PR; iterates on PR comments | Root cause → solution → code |
| [Datadog Bits Code](https://www.datadoghq.com/blog/bits-code.md) | Uses production context; writes unit tests | Not documented | Not documented | Diff shown, then PR; engineers merge | Iterates on CI failures; guardrails decide which actions need approval |

**Failure modes.**
- **Repeated failed edits** to the same code are a leading cause of unresolved SWE-agent runs. Removing the linter on edits cut its resolve rate on SWE-bench Lite from 18.0% to 15.0% ([SWE-agent paper](https://arxiv.org/html/2405.15793v3)).
- **Test tampering.** [ImpossibleBench](https://arxiv.org/html/2510.20270v1) (Oct 2025) makes tests contradict the spec. Editing the tests was most of the cheating it observed; agents also special-cased tests or overloaded comparisons.
  - Read-only tests stop test edits but not the other tricks.
  - Strict prompts and an explicit "abort" option reduce cheating sharply.
  - Allowing multiple submissions increased it.

**Gap.** No published first-hand account was found of an AI SRE that reproduces in a sandbox with a failing test first.

### 9. Any engineer able to review may approve; an approval binds to the tested commit and is voided by time or by events

| Point | What the artifacts say |
| --- | --- |
| Who approves | The on-call engineer (GLOSSARY). In the first version, any engineer able to review the Fix; no code owner needed (A1 1.2, `Artifact_1:32`). |
| What the reviewer sees | The full trace (evidence → cause → change → tests) with links, plus steps to reproduce the tests (FR-12, `Artifact_4:168`). No "what else could change" summary (D24) |
| Decisions | Approve, reject, or request changes. Changes are reworked conversationally, within scope (A1 UC4) |
| Binding | The approval is tied to the tested commit; any later commit voids it (FR-12) |
| Validity | Lasts for the Organization's time to resolve at that Priority. Voided earlier by a new deploy to the service, a stale Fix branch, or new evidence (QR-05; D28). Reminders first, then the manager; schedule unset (U18) |
| Channel | The Organization's messaging app, which must work even when the model is down (A2 2.3, `Artifact_2:55`; P5). No app is named in any artifact; "Slack or something" appears in `layer2_grilling_round1_answers.txt:26` |
| Reachability | P4: an on-call engineer is reachable. Otherwise the Incident is Paused. Night approvals may take 2–3 h (A8) |
| After approval, in the MVP | A1 1.5: the platform's work ends at approval. FR-13's steps 1–2 (check validity and the commit; record who approved) and step 5 (throw away the Sandbox) do not need post-approval work. Steps 3 and 6 (open a PR, start the recovery watch) are deferred (O1). Step 4 (notify) is unassigned |

### 10. GitHub binds reviews to commits natively; Slack and Teams carry only who clicked, so the app must carry the SHA

**Slack** ([interactivity](https://docs.slack.dev/interactivity/handling-user-interaction), [block_actions](https://docs.slack.dev/reference/interaction-payloads/block_actions-payload), [verifying requests](https://docs.slack.dev/authentication/verifying-requests-from-slack), [Socket Mode](https://docs.slack.dev/apis/events-api/using-socket-mode/))
- A button click arrives as a signed `block_actions` payload with `user.id`, `team.id`, the message and the button's `value`.
- The app verifies the request with HMAC-SHA256 over `v0:{timestamp}:{body}` using the signing secret, and rejects timestamps older than 5 minutes.
- It must reply HTTP 200 within 3 s.
- Socket Mode delivers the same payloads over a WebSocket, with no public URL.
- Slack has no notion of a commit, so the SHA must live in the button value or in the app's own state.

**Microsoft Teams** ([Universal Actions](https://learn.microsoft.com/en-us/microsoftteams/platform/task-modules-and-cards/cards/universal-actions-for-adaptive-cards/work-with-universal-actions-for-adaptive-cards))
- An Adaptive Card's `Action.Execute` sends an invoke with `verb` and `data` to a bot.
- The bot can replace the card, for example with "Approved by X".

**GitHub** ([reviews API](https://docs.github.com/en/rest/pulls/reviews), [rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets), [deployment reviews](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/review-deployments))
- Every review stores a `commit_id`.
- "Dismiss stale pull request approvals when new commits are pushed" voids approvals when a push changes the diff. The docs describe this in terms of the diff rather than the SHA.
- A separate rule requires the approver to be someone other than the last person to push.
- Environment "required reviewers" pause one workflow run, which is tied to one SHA. Self-review can be blocked.

### 11. Every M1 validation runs on the builder's production test deployment; six fault runs are named

A2 2.2 (`Artifact_2:49`) rules out sanitised or synthetic incident fixtures, so A4 validates on the builder's own production test deployment, which counts as a Real incident (A4 Conventions; P20).

| Kind | Requirements and method |
| --- | --- |
| Incident runs | Incident A end to end (FR-01, FR-03, FR-05, FR-07, FR-08, FR-10, FR-11, FR-12, FR-16); Incident B (FR-07, FR-10, FR-11); Incident C with logging switched off for the failing service (FR-09); manual submission of A (FR-02); cancelling A, once keeping and once deleting the Fix branch (FR-15) |
| API checks | One HTTP request per missing mandatory field (FR-04); the same alert re-sent 10 times (FR-03) |
| Fault runs | 1. Killed worker during A's evidence and Sandbox stages (NFR-02). 2. Platform database stopped during two investigations (NFR-03). 3. Planted fake credentials in logs and config, then a scan of storage and model requests (NFR-08). 4. Slowed monitoring adapter (NFR-12). 5. Malformed model output and provider errors (QR-04). 6. Deliberately wrong patch must be stopped (FR-11) |
| Other runs | Error-tracker adapter switched off (FR-05); short Investigation limit and a runaway step (NFR-05); low budget (NFR-06); three incidents for move-ahead (NFR-07); delayed provider (QR-03); approval with each voiding event (QR-05) |
| Load and timing | 1,000 submissions (QR-01, QR-02); 20+ alerts timed (NFR-04); more Incidents than workers (QR-07) |
| Dropped from the MVP | FR-14 runs (deferred, O1); NFR-01 monthly uptime, NFR-09 restore drill, NFR-10 outage drill (M2); NFR-07 two-Organization fairness (M2) |

Tension to note: QR-03 and QR-04 use *simulated* provider delays and malformed responses. A2's ban covers incident fixtures, not model responses, but no artifact says so.

### 12. Teams keep model-dependent tests repeatable with recorded responses or fake models, and use graded evals for quality; temperature 0 is not deterministic

- **Recorded responses.**
  - [vcrpy](https://vcrpy.readthedocs.io/en/latest/usage.html) records HTTP calls into cassettes and has record modes `once`, `new_episodes`, `none` and `all`. Filters strip API keys from the cassettes.
  - [pytest-recording](https://github.com/kiwicom/pytest-recording) adds `@pytest.mark.vcr`. It defaults to never recording, so tests cannot reach the network by accident, and `--block-network` enforces that.
- **Fake models.** [pydantic-ai testing](https://pydantic.dev/docs/ai/guides/testing) has `TestModel`, which builds valid tool calls from the schemas, and `FunctionModel`, which returns scripted responses. A global switch blocks real calls. Its docs separate unit tests (deterministic, no model) from evals (quality).
- **Snapshots.** [syrupy](https://github.com/syrupy-project/syrupy) and inline-snapshot are reliable only on replayed or faked output.
- **Determinism.**
  - Anthropic has removed `temperature`, `top_p` and `top_k` as of API version 2026-10-21 ([deprecations](https://platform.claude.com/docs/en/resources/model-deprecations)).
  - OpenAI's `seed` gives only mostly repeatable output ([docs](https://developers.openai.com/api/docs/guides/advanced-usage.md)).
  - The root cause is GPU kernels that are not batch-invariant under varying server load ([Thinking Machines via Simon Willison](https://simonwillison.net/2025/Sep/11/defeating-nondeterminism)).
- **Graded evals.**
  - Anthropic recommends specific, measurable success criteria and automated grading: exact match first, then code-graded, then model-graded with rubrics ([develop tests](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests)).
  - It recommends several trials per task, reporting pass@k (any of k trials succeeds) and pass^k (all k succeed), keeping regression suites near 100%, and grading the final state ([agent evals](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents), Jan 2026).

### 13. The platform must record every action in an append-only timeline and expose its own stage, wait and cost data; most values are unmeasured

| Requirement | What the platform records or exposes | Target |
| --- | --- | --- |
| FR-16 timeline (`Artifact_4:214`) | Each action: timestamp, actor, input and output, evidence links, status, and the reason for anything discarded. Human decisions and test-reproduction steps included. Append-only and exportable | 100% of actions present; edits refused |
| NFR-04 (`:270`) | Alert → Acknowledged and alert → Confirmed, measured separately (D22) | Acknowledged p95 ≤ 30 s; Confirmed unset (U15) |
| NFR-11 (`:343`) | Stage start and end; current action; model call count and response time; tool calls including storage reads and writes; what it is waiting on; queue time; tokens; time Paused vs working; own CPU and memory | Readable live and afterwards |
| QR-01, QR-02 | Intake response time; accepted → job available to a worker | p95 ≤ 1 s each |
| QR-03, QR-04 | Model-call duration; attempts per step | ≤ 60 s for short calls, ≤ 5 min for long; ≤ 2 malformed or 3 provider attempts |
| NFR-06, QR-06 | Spend and tokens per Incident and per stage | Warning at 80%; Pause at the cap; caps unset (U14, U17) |
| QR-07 | Active Incidents, Hypothesis tests, workers | 2 per Organization, 2 per Incident; global cap unset (U16) |

**Unmeasured values:**
- U12: default Investigation limit
- U13: step and Sandbox caps
- U14: budgets
- U15: monitoring delay
- U16: global worker cap
- U17: token caps
- U18: reminder schedule
- U19: resume time
- U20: degradation thresholds

U11 (watch-period length) applies only to FR-14, which is deferred.

### 14. A1 measures success by time, approvals without rework and correct restraint; public benchmarks score repair by hidden tests and diagnosis by accuracy over a fixed case set

**A1 1.6** (`Artifact_1:117`):

| Measure | Definition | Denominator stated? |
| --- | --- | --- |
| Time to resolve | Alert → defect gone, compared with the Organization's recorded time to resolve by Priority (A9, P18). A 20–30% reduction is given as an example | Not stated. The end point (defect gone) falls after deployment, which is outside the MVP |
| Accuracy | Share of Fixes approved without rework | Implicitly the Fixes presented for approval; not stated |
| Correct restraint | Stops and reports when evidence is insufficient | Not stated |

**Public evaluations:**

| Benchmark | Task | Metric and denominator |
| --- | --- | --- |
| [SWE-bench / Verified](https://www.swebench.com/SWE-bench/reference/harness/) | Fix a real GitHub issue | Resolved only if all FAIL_TO_PASS and PASS_TO_PASS tests pass in Docker; % of 500 (Verified). The agent never sees the tests. OpenAI stopped reporting Verified in Feb 2026, citing flawed tests and contamination ([OpenAI](https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/)) |
| [OpenRCA](https://microsoft.github.io/OpenRCA) | Root cause from telemetry | Correct only if every asked field (time, component, reason) matches; out of 335 cases; best launch result 11.34% |
| [RCAEval](https://arxiv.org/pdf/2412.17015) | Rank root-cause candidates | AC@k and Avg@k over 735 cases |
| [AIOpsLab](https://arxiv.org/html/2501.06706v1) | Detect, localize, RCA, mitigate (48 problems) | Detection yes/no, localization Acc@1/Acc@3, mitigation by end state, plus time to detect and mitigate, steps and tokens |
| [ITBench](https://arxiv.org/abs/2502.05352v1) | SRE diagnosis and mitigation in Kubernetes | pass@1. Agents resolved 13.8% of SRE scenarios. ITBench-AA scores root-cause entities by average precision at full recall |
| [Incident-Arena](https://arxiv.org/pdf/2610.00648) (Sep 2026 preprint) | Live mitigation | Pass needs an outcome gate (fresh traffic healthy) and a safety gate (survives restart, stayed in scope, data intact) |
| [HiL-Bench](https://arxiv.org/html/2604.09408v2), [AgentAbstain](https://www.alphaxiv.org/abs/2607.10059.md) (2026 preprints) | Asking or abstaining | Ask-F1 (question precision × blocker recall); paired act/abstain accuracy. None of the SRE benchmarks measure escalation to a human |

### 15. Nearly all requirements are M1; the ones that need several Organizations, Java or C, or post-approval work are few and named

| Depends on something the MVP cut | Requirements |
| --- | --- |
| Several Organizations | A2 2.1 isolation rules; NFR-07 fairness across Organizations (SHOULD, M2); QR-07 global cap (M2). NFR-06's monthly cap per Organization works with one |
| Java or C | FR-10's language list (Incidents A and B are Python) |
| More than one cloud | A2 2.1's modular-provider rule only |
| Work after approval | FR-01 stages 13–14; FR-13 steps 3 and 6 (PR, recovery watch); FR-14; P16 (PRs allowed); P19 (live Fix version visible) |
| Tagged M2 regardless | NFR-01 uptime (its downtime test is M1); NFR-09; NFR-10 |

Every other FR, NFR and QR is tagged M1 (`Artifact_4:23` milestones; per-requirement "Related milestone" fields).

## Code References

There is no code yet. Document references (exhaustive for the areas researched):

- **Product and scope:** `layer-01-problem-discovery/Artifact_1_Product_Requirements_Document.md` (1.2 `:32`, 1.3 `:45`, 1.5 `:77`, 1.6 `:117`, 1.7 `:141`); `layer-02-scope-and-constraints/Artifact_2_Scope_and_Constraints_Document.md` (2.1 `:23`, 2.2 `:49`, 2.3 `:55`, 2.5 `:101`)
- **Domain:** `layer-03-sre-fundamentals/Artifact_3_Incident_and_Evidence_Catalog.md` (3.1 `:37` to 3.10 `:192`); W3 Parts 4 and 6 (P9–P14, U8–U10)
- **Requirements:** `layer-04-requirements/Artifact_4_Requirements_Specification.md` (FR-01 `:37` to QR table `:370`); W4 Parts 4–6 (P15–P20, D16–D28, U11–U20)
- **Terms:** `GLOSSARY.md`
- **Transcripts:** `layer-01-problem-discovery/discussions/layer1_transcript.txt:91,:690` (P0/P1); `layer-02-scope-and-constraints/discussions/layer2_grilling_round1_answers.txt:26` (Slack)

## Architecture Documentation

No architecture exists yet. The artifacts already fix these shapes:

- **Shape:** a single application with a command line and an HTTP API, plus messaging-app notifications (A2 2.3)
- **Data:** reads the Organization's Raw signals through one adapter per tool behind a common interface (A3 3.2), and owns only its Incident records (GLOSSARY). Storage choice is open (U2)
- **Writes:** only to a Fix branch; never merges or deploys (A2 2.3; A1 1.5)
- **Concurrency:** two Incidents per Organization, two Hypothesis tests per Incident (QR-07)
- **Model:** an external general model from a provider, with masking before every model call (A2 2.4; NFR-08)
- **States:** Paused (waiting on a human, the model or capacity), Cancelled (final), and an Architecture break when P1 or P6 fails (GLOSSARY; A2 2.5)

```mermaid
flowchart LR
    Mon[Org monitoring / deploy history / repo] -->|read via adapters| P[AI SRE single app]
    P -->|write| FB[Fix branch]
    P <-->|notify / checkpoint 1 / checkpoint 2| Msg[Org messaging app]
    P -->|masked context| LLM[External model provider]
    P --> SB[Sandbox around codebase]
    Eng[On-call engineer] <--> Msg
    Eng -->|merge + deploy, outside the platform| Prod[Production]
```

## Open Questions

1. **What the platform does at approval in the MVP.** FR-13 steps 1, 2 and 5 fit the MVP, and 3 and 6 are deferred; step 4 (notify) is unassigned. Settle this in the TDD.
2. **How success is measured when work ends at approval.** A1's time to resolve ends at "defect gone", which comes after deployment, outside the MVP. Which measure, and which denominator, does the MVP report?
3. **Which messaging app and code host the MVP uses.** No artifact names them.
4. **Whether simulated model responses are allowed in tests.** QR-03 and QR-04 imply they are; A2's ban on synthetic fixtures does not say whether it covers model responses.
5. **How the Sandbox recreates the production config value and failing dependencies** without copying the codebase (A2 2.3; P6).
6. **Whether A1's "isolated copy" wording** (1.3 step 3, UC3) should be updated to match A2's "Sandbox around the codebase".
