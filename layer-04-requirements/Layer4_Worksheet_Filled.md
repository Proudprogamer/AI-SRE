# Building an AI SRE — Layer 4: Functional and Non-Functional Requirements (filled worksheet)

**Central question:** What must the system do, and how well must it do it?
**Built from:** Artifacts 1, 2 and 3
**Deliverable:** Artifact 4 — Requirements Specification (`Artifact_4_Requirements_Specification.md`)
**Focus for this layer:** Distinguish what the system does from how well it must do it. Every requirement must be measurable; a requirement that cannot be tested is not yet a requirement.
**Sources:**
- Solo answers to Q4.1–Q4.34 (`discussions/layer4_solo_answers.txt`)
- Claude review, round 1 (chat, 2026-12-03)
- Owner responses to the review (`discussions/layer4_review_responses_part1.txt`, `discussions/layer4_review_responses_part2.txt`, plus the chat)
- Claude clarifications on Q4.33 and Q4.34, and the owner's final calls on Q4.19, Q4.22 and Q4.27 (chat, 2026-12-03)

**Owner:** Siddharth PG (solo). **Date:** 2026-12-03.

> The transcripts carry several speaker labels ("Speaker 1" to "Speaker 8"). They come from the dictation tool; every answer is Siddharth PG's.

Every question is recorded with these fields: Frame, Knowns, Unknowns, Assumptions, Decision. Each decision names the requirement it became in Artifact 4. Assumptions continue from P15, unknowns from U11 and decisions from D16.

**Values first proposed by Claude in the review** (intake availability, the health-check notification time, RPO and RTO, the platform-outage notify and restore times, event publication p95 and the cancellation stop time) were confirmed by the owner on 2026-12-03 and are recorded as unmeasured and provisional, like every other value in this layer.

---

## Part 1 — Method record per question

### A. Functional requirements

**Q4.1 Sequence after an incident arrives.**
- **Frame:** Once an incident reaches the platform, what does the platform do, in what order?
- **Knowns:**
  - Artifact 1's journey (steps 1–9) and its two human checkpoints.
  - At most two **Incidents** per **Organization** are investigated at once; the rest queue (Artifact 2).
  - The **Investigation limit** (Artifact 2).
  - Looking up past incidents (UC2).
  - The telemetry, deployment version and affected endpoints are available from monitoring.
- **Unknowns:** The root cause; whether the failure can be fixed.
- **Assumptions:** None new.
- **Decision (FR-01, FR-02, D16):** In order:
  1. acknowledge
  2. remove duplicates
  3. create the **Incident record**
  4. queue the incident if two are already active
  5. gather evidence and look up past incidents
  6. form hypotheses and propose a **Priority**
  7. checkpoint 1: the **On-call engineer** verifies the **Priority**
  8. reproduce the failure in a **Sandbox**
  9. write the **Fix** on a **Fix branch**
  10. test it, including for regressions
  11. rework it on the engineer's feedback
  12. checkpoint 2: approval
  13. open a pull request
  14. verify recovery after the release

  If the **Fix** cannot be made, the platform escalates (D14). An engineer may also submit an incident by hand through the command line or HTTP API (D16). *(Review: the acknowledge, queue, reproduce, regression, rework and recovery steps were added.)*

**Q4.2 Duplicate alerts.**
- **Frame:** How does a repeated alert avoid starting a second investigation?
- **Knowns:** The platform, not the monitoring system, removes duplicates (Layer 3, Q3.31). Alerts carry service, rule, time and error details.
- **Unknowns:** How each monitoring system repeats alerts.
- **Assumptions:** None.
- **Decision (FR-03):** Each alert gets a fingerprint: **Organization**, service, alert rule and error signature. An alert whose fingerprint matches an open **Incident** is attached to that **Incident**, with the count and last-seen time updated; no new investigation starts. *(Review: the first answer placed this on the monitoring system and mixed duplicate alerts with duplicate hypotheses.)*

**Q4.3 Mandatory information.**
- **Frame:** What must an incident contain before an investigation may be created?
- **Knowns:** Without the affected application, evidence cannot be scoped.
- **Unknowns:** None.
- **Assumptions:** None.
- **Decision (FR-04):** The mandatory fields are **Organization**, affected service, environment, detection time, symptom (the alert or error signal) and source. Telemetry, code, config and migrations are collected afterwards, not required at creation. If a field is missing, the platform rejects the request with the missing fields named, or asks the engineer; it never guesses. *(Review: the first answer listed everything collected later.)*

**Q4.4 Evidence collection.**
- **Frame:** How does the platform gather evidence from several systems?
- **Knowns:** Evidence comes from the **Organization's** monitoring, error tracker, deployment history and repository, through adapters (Q3.32).
- **Unknowns:**
  - the tools each **Organization** uses
  - their rate limits
  - how long they keep data (P2)
  - how long new data takes to appear: some cloud logs lag by 30 s to 20 min (U15)
  - partial failures of a source
- **Assumptions:** P1 (logs always exist), with the unknowns above still standing. An assumption does not remove unknowns.
- **Decision (FR-05):**
  - query every source through its adapter, in parallel, with timeouts
  - use a time window from before the last deployment until now
  - record each evidence item with its source, query, time and link
  - accept partial results and list the missing sources

  *(Review: the first answer said there were no unknowns and no real process.)*

**Q4.5 Representing competing hypotheses.**
- **Frame:** How are three possible causes shown?
- **Knowns:** Artifact 1: the engineer receives two or three hypotheses with their evidence. **Priority** is an **Incident's** urgency, decided by the engineer.
- **Unknowns:** Which hypothesis is true.
- **Assumptions:** None.
- **Decision (FR-06):** Each hypothesis carries:
  - an ID
  - a statement (cause → mechanism → symptom)
  - supporting evidence with links
  - contradicting evidence
  - a confidence level
  - the test that would confirm or refute it
  - a status: proposed, testing, confirmed or refuted

  Hypotheses are ranked by likelihood on the evidence, which is separate from the **Incident's** **Priority**. *(Review: the first answer ranked hypotheses by user impact.)*

**Q4.6 Generating a diagnosis.**
- **Frame:** How does evidence become a most-likely root cause?
- **Knowns:** Past **Incident records**; the deployment diff (Q3.12); Artifact 1: the platform never invents evidence.
- **Unknowns:** The kind of root cause; whether it is fixable.
- **Assumptions:** None.
- **Decision (FR-07):** Move from the symptom to a broad area (for example, the database), then to specific hypotheses within it: the database itself, config, the code handling the connection, or the connection pool. Start from past **Incident records** and the deployment diff. A hypothesis without cited evidence is not created. The diagnosis is the hypothesis confirmed by reproducing the failure in a **Sandbox**.

**Q4.7 Comparing hypotheses with conflicting evidence.**
- **Frame:** How do two partly supported hypotheses get compared?
- **Knowns:** Every **Sandbox** test costs time and model spend, and both count against the **Investigation limit**. Some hypotheses, such as an external service being down, cannot be tested in a **Sandbox**.
- **Unknowns:** None new.
- **Assumptions:** None.
- **Decision (FR-08):** Compare on:
  - evidence quality: direct evidence beats timing (Q3.27)
  - strong contradictions: one can refute a hypothesis (Q3.35)
  - coverage: does it explain every symptom?

  Run a cheap deciding check, an observation the two hypotheses predict differently, before any **Sandbox** test. Allow for two causes combining. *(Review: the first answer said no comparison was needed because all hypotheses get tested.)*

**Q4.8 Inconclusive diagnosis.**
- **Frame:** How does the platform report that it could not find the cause?
- **Knowns:** D14; Artifact 1, UC5 and section 1.7.
- **Decision (FR-09):** State "inconclusive". Give every hypothesis a status (refuted, untested or partly supported) with its evidence. List the missing evidence and what would settle it. Attach no **Fix**, and escalate with the full trace.

**Q4.9 From diagnosis to patch.**
- **Frame:** How does a diagnosis become a proposed change?
- **Knowns:**
  - In Incident A the change may be config, not code.
  - Supported languages: Java, C and Python (Artifact 2). The owner's notes said "Java and Python"; Artifact 2 stands.
  - The **Fix branch** rule (Artifact 2).
  - Artifact 1 never: removing features or making architectural changes.
- **Unknowns:** Whether the change is right and sufficient.
- **Decision (FR-10):** Write a failing test first and confirm it fails. Keep the change small and within the **Incident's** scope. Commit only to the **Fix branch**. Link every changed line to its hypothesis and evidence.

**Q4.10 Testing the patch.**
- **Frame:** How is a patch shown to be correct?
- **Decision (FR-11):** Reproduce the failure in the **Sandbox**. Acceptance needs three things:
  - the test fails without the patch and passes with it
  - the existing test suite passes (regressions, UC3)
  - the build passes

  "The error no longer occurs" is not enough unless the test reproduced the error first.

**Q4.11 Human review and authorization.**
- **Frame:** How does a human review a patch that passed automated tests?
- **Knowns:** Artifact 1's trust conditions and the second checkpoint.
- **Decision (FR-12):**
  - The request carries the full trace (evidence → cause → change → test results) with links, and steps to reproduce the tests.
  - The engineer may approve, reject or request changes (UC4).
  - The approval is tied to the exact tested commit; any later change voids it.
  - The engineer may add manual and integration testing of their own.

  A summary of what else the change could affect was proposed and dropped by the owner as overengineering (D24).

**Q4.12 After approval.**
- **Frame:** What does the platform do once a patch is approved?
- **Knowns:** Engineers, not the platform, merge and deploy (Artifact 2).
- **Assumptions:** P16.
- **Decision (FR-13, D17):**
  1. check that the approval is still valid (QR-05) and applies to the tested commit
  2. record the approval and who gave it
  3. open a pull request from the **Fix branch**, and never merge it
  4. notify the engineer that it is ready to merge
  5. throw away the **Sandbox**
  6. start the recovery watch (FR-14)

  *(Review: the first answer said the platform does nothing after approval.)*

**Q4.13 Verifying recovery.**
- **Frame:** How does the platform know the service recovered after the repair?
- **Knowns:**
  - Glossary: **Recovered** means the services are back up and report no errors.
  - Artifact 1: journey step 7 and UC6.
  - The platform reads deployment history and monitoring.
- **Unknowns:** How long the watch period should be (U11).
- **Assumptions:** P19.
- **Decision (FR-14, D18):** When the **Fix** version goes live, the platform compares the error rate on that version with the rate before the **Incident**.
  - If the errors stay at the pre-incident rate for the watch period, the **Incident** is marked **Recovered**.
  - Otherwise it is reopened, and the engineer gets the UC6 choice.

  Approval is not recovery. *(Review: the first answer treated approval and "no new incident" as recovery.)*

**Q4.14 Cancellation.**
- **Frame:** How does an engineer stop an ongoing investigation?
- **Decision (FR-15, D19):**
  - The **On-call engineer** may cancel at any time, without obstruction.
  - All work stops, and the **Sandbox** is thrown away.
  - The engineer is asked whether to keep or delete the **Fix branch**.
  - The **Incident record** keeps everything done so far, plus who cancelled, when and why.
  - The new state is **Cancelled**, separate from **Paused**. A cancelled investigation cannot be resumed, and the engineer is warned of this before confirming. Starting again means a new investigation from evidence gathering, linked to the cancelled record.

**Q4.15 Exposing the timeline.**
- **Frame:** How can an engineer see every action taken?
- **Decision (FR-16):** Every action records:
  - a timestamp
  - the actor (the platform, or the named human)
  - its input and output
  - links to the evidence behind it
  - its status, including "discarded, because…"

  Human decisions and the steps to reproduce tests are included. The timeline can only be added to, never edited, and it can be exported.

### B. Non-functional requirements

**Q4.16 Intake reliability.**
- **Frame:** How reliable must incident intake be?
- **Knowns:** Missing an alert defeats the platform's purpose.
- **Unknowns:** When and why intake fails.
- **Assumptions:** P17.
- **Decision (NFR-01):**
  - availability of 99.9% a month (unmeasured, provisional)
  - alerts sent during intake downtime are not lost: the monitoring system retries webhooks, and the platform polls for alerts missed since its last one
  - an outside health check, not the intake itself, notifies when intake is down, with the platform's own metrics attached

  *(Review: "always available 24/7" replaced with a measurable target.)*

**Q4.17 Worker crash.**
- **Frame:** How does an investigation survive a worker crashing halfway?
- **Unknowns:** How long resuming takes (U19).
- **Decision (NFR-02):**
  - progress is saved as durable state after each step; log lines are for humans and are not the saved progress
  - workers send heartbeats, and a silent worker's work is reassigned
  - steps are safe to repeat, so a restart never creates a second **Fix branch** or sends a duplicate notification
  - the new worker resumes from the last checkpoint

**Q4.18 Platform database unavailable.**
- **Frame:** What happens to active investigations if the platform's database goes down?
- **Knowns:**
  - Layer 3, Q3.5: a cache is never the source of truth.
  - The worksheet names PostgreSQL as its example; the storage choice stays open (U2, owner Siddharth PG).
- **Decision (NFR-03):**
  - investigations **Pause** at their next checkpoint
  - read-only evidence gathering may continue in memory, but it counts as unsaved
  - no step with side effects runs: no **Fix branch** writes, no approval requests, no stored-state notifications
  - the engineer is notified, and work resumes from the last saved checkpoint

  *(Review: the first answer buffered state in a cache.)*

**Q4.19 Acknowledgement latency.**
- **Frame:** How is the delay between detection and acknowledgement measured and bounded?
- **Unknowns:** The monitoring system's delay before data appears (U15).
- **Decision (NFR-04, D22):** Acknowledgement is split in two:
  - **Acknowledged:** the incident is recorded and the engineer is told it was received. Measured from the alert's timestamp; p95 ≤ 30 s (provisional).
  - **Confirmed:** the platform has checked in production that the failure is real. Measured separately; it includes the monitoring delay.

  Exceeding either bound notifies the engineer.

**Q4.20 Maximum execution duration.**
- **Frame:** What stops an investigation from consuming resources forever?
- **Knowns:** The **Investigation limit** is the **Human baseline**, with the clock paused for humans; the engineer decides at the limit (Artifact 2, D11).
- **Unknowns:**
  - the default for an **Organization** with no recorded baseline (U12)
  - the values of the technical ceilings (U13)
- **Decision (NFR-05):** The **Investigation limit** applies. In addition, hard technical ceilings always apply: a timeout on each step, and CPU and memory caps on the **Sandbox**. Their values are unmeasured and will be set at implementation.

**Q4.21 Expenditure limits.**
- **Frame:** What caps model spending?
- **Knowns:** Spending per **Incident** is unresolved (U1); it is configurable per **Organization**.
- **Unknowns:** Default values (U14).
- **Decision (NFR-06):**
  - a per-incident budget and a monthly cap per **Organization**, both configurable
  - a warning at 80%
  - at the cap, **Pause** and ask the engineer

  Two baselines inform the defaults: the AI token allowance engineers are given, and the cost of engineer time.

**Q4.22 Concurrent incidents.**
- **Frame:** How are several simultaneous incidents handled?
- **Knowns:**
  - Two per **Organization** (Artifact 2).
  - The queue is ordered by proposed **Priority** until it is verified.
  - Capacity is managed per **Organization**, so none starves another.
- **Decision (NFR-07, D20):**
  - Each **Incident** has its own context, evidence and records.
  - The shared resources are the model provider's rate limit, CPU, memory, network bandwidth and workers.
  - **Moving ahead.** A higher-**Priority** incident moves ahead only after the engineer verifies its **Priority** at checkpoint 1. Then whichever running **Incident** is nearest a checkpoint stops there and waits at the front of the queue, right behind the higher-**Priority** one.
  - **Waiting for capacity.** That waiting **Incident** is **Paused**: the definition now covers waiting for capacity, not just for a human or the model. Its **Investigation limit** clock stops while it waits.

**Q4.23 Sensitive information.**
- **Frame:** How does the platform protect customer data and credentials found in logs?
- **Knowns:** Artifact 2 accepts the risk of sending incident data to the model provider (D9).
- **Assumptions:** P20.
- **Decision (NFR-08):**
  - mask personal data and credentials before storing anything, and before sending anything to the model
  - where a secret's value matters (Incident A), compare masked fingerprints, which show that a value changed without revealing it
  - test by planting fake credentials in the builder's own production test deployment and scanning for them

**Q4.24 Database corruption.**
- **Frame:** What recovery guarantees protect the platform's data?
- **Knowns:** The **Incident record** is the audit trail. **Raw signals** live in the **Organization's** monitoring and can be read again.
- **Decision (NFR-09):**
  - backups that can restore to any moment, with RPO ≤ 5 min and RTO ≤ 1 h (unmeasured, provisional)
  - restore drills on a schedule
  - after a restore, evidence after the restore point is read again
  - human approvals in the lost window are requested again, never assumed

  *(The owner asked for clarity on this question. RPO and RTO were explained in the review.)*

**Q4.25 Tolerating a complete platform outage.**
- **Frame:** How long may the platform be down?
- **Knowns:** Teams fall back to working manually. The platform never deploys, so its failure cannot harm production.
- **Assumptions:** P15.
- **Decision (NFR-10, D23):**
  - the team is notified within 5 min and the platform is restored within 4 h (unmeasured, provisional)
  - incidents are not picked up from history, and the platform takes no accountability for what engineers fixed meanwhile
  - on recovery, alerts from the outage that are still firing are picked up; cleared ones are ignored. This keeps NFR-01's polling consistent with this decision.

**Q4.26 Performance measurements.**
- **Frame:** What must the platform expose so slow investigations can be explained?
- **Decision (NFR-11):**
  - start and end of each investigation and each stage, plus the current stage and action
  - the number and response time of model calls
  - tool calls, including reads and writes to storage
  - what it is waiting on (for example, "request sent to the monitoring API, no response yet")
  - time in the queue and tokens used
  - time **Paused** against time working
  - the platform's own CPU and memory use

  *(Review: Claude first read the CPU and memory as the **Organization's**; the owner meant the platform's.)*

**Q4.27 A degraded external dependency.**
- **Frame:** How does the platform respond when a service it calls is slow or partly failing?
- **Knowns:** The platform's dependencies are the model provider, the monitoring APIs, the messaging app and the repository host. All of them belong to other companies.
- **Unknowns:** Detection thresholds (U20).
- **Decision (NFR-12, D21):**
  - timeouts on every call, and a few retries with backoff
  - a circuit breaker, so a failing dependency is not hammered
  - carry on with what still works, and report the degradation honestly
  - **Pause** and notify when a step cannot continue

  The platform never modifies its own dependencies or its own code to keep running; the builder fixes the platform. *(Review: the first answer read this as a degraded library version and proposed installing alternatives; the owner then also proposed self-repair and agreed to drop it.)*

### C. Quantifying requirements

**Q4.28 API intake p95.**
- **Decision (QR-01):** p95 ≤ 1 s (provisional); 300–500 ms is achievable. Intake validates the request, stores it, queues it and returns "accepted" with an incident ID. Investigation runs separately, afterwards.
- **Rationale:** Acknowledging the request doesn't require reading logs.

**Q4.29 Event publication p95.**
- **Decision (QR-02):** p95 ≤ 1 s (unmeasured, provisional), from intake accepting an incident to the job being available to a worker.
- **Rationale:** An internal queue hand-off is fast. The monitoring delay the owner researched belongs to evidence collection (U15), not to this measure. *(Review: the first answer measured the monitoring delay.)*

**Q4.30 Maximum model-call duration.**
- **Decision (QR-03):** 60 s for short calls and 5 min for long reasoning or coding calls (provisional). When exceeded, retry once, then **Pause** and notify (P3).
- **Rationale:** The owner's benchmark reading gave 1–5 s for typical calls, while reasoning models can take minutes. The benchmark sources were not recorded.

**Q4.31 Model attempts.**
- **Decision (QR-04, D27):**
  - **Malformed output:** 2 attempts in total, the original plus one retry that tells the model what was wrong. If both fail, the step escalates.
  - **Provider errors:** about 3 attempts with backoff, then **Pause** and notify.

  All values provisional.

**Q4.32 Approval validity.**
- **Decision (QR-05, D28):**
  - An approval request stays valid for the **Organization's** recorded time to resolve at that **Priority** (A9); the value is unmeasured per **Organization**.
  - It is voided earlier by a new deployment to the same service, by the main branch moving so the **Fix branch** is stale, or by new evidence.
  - An unanswered request sends reminders, then goes to the manager (Artifact 1, section 1.2). Night-time approvals of 2–3 h are accepted (A8).
  - The reminder schedule is unknown (U18).

**Q4.33 Cumulative token limits.**
- **Decision (QR-06):**
  - The cap per **Incident** is the NFR-06 budget ÷ the price per token, split into budgets per stage.
  - Evidence is filtered and summarized before it is sent to the model.
  - **Value:** unmeasured (U17).
  - **Method:** run the reference scenario and the builder's test incidents many times, take the 95th percentile of tokens per **Incident**, and set the cap at 1.5 times that.

**Q4.34 Maximum concurrent investigations.**
- **Decision (QR-07, D25, D26):**
  - 2 **Incidents** per **Organization** (Artifact 2, provisional)
  - 2 parallel **Hypothesis tests** per **Incident** (provisional; a new term)
  - a global worker cap set by the capacity of the single application (unmeasured, U16)

  Beyond the caps, work queues and **Organizations** take turns. A global cap is needed because separate queues decide whose work goes next, but the compute and the model provider's rate limit are shared.

---

## Part 2 — Conversation log

| Questions | Agent | Conversation | Decision reached | Open unknowns and owner | Artifact section |
| --- | --- | --- | --- | --- | --- |
| Q4.1–Q4.34 (first pass) | Solo | `discussions/layer4_solo_answers.txt` | First answers; clarity asked on Q4.24 and p95 | — | All |
| Q4.1–Q4.34 | C | Claude chat, 2026-12-03 (review round 1) | Disagreements on Q4.7, Q4.12, Q4.13, Q4.18, Q4.27; gaps in measurability throughout; RPO/RTO and p95 explained | — | All |
| Q4.1–Q4.34 | C | `discussions/layer4_review_responses_part1.txt`, `…_part2.txt`; Claude chat | Owner agreed to the disagreements; decided PR, cancellation, moving ahead, outage pick-up; dropped the impact summary; corrected Claude on Q4.26 | U11–U20 (Siddharth PG) | All |
| Q4.19, Q4.22, Q4.27, Q4.33, Q4.34 | C | Claude chat, 2026-12-03 | Acknowledged and Confirmed split; **Paused** widened; no self-repair; calibration method; global worker cap | U16, U17 (Siddharth PG) | All |
| (all) | G | **Not used, by the owner's decision** | — | — | — |

## Part 3 — Where Claude and ChatGPT disagreed

ChatGPT was not consulted (the owner's decision, as in Layers 2 and 3). Disagreements between the owner and Claude that changed a decision:

| Question | Owner's first position | Claude's position | Resolution |
| --- | --- | --- | --- |
| Q4.13 | Approval, and no new incident, means recovery | Recovery is verified on the deployed **Fix** version | Owner agreed (D18) |
| Q4.12 | Nothing to execute after approval | Validate, record, notify, discard **Sandbox**, watch recovery | Owner agreed and added: the platform opens a PR (D17) |
| Q4.18 | Buffer state in a cache until the database returns | Pause at a checkpoint; no side effects | Owner agreed |
| Q4.27 | Degraded library: find and install an alternative; later, the platform could fix its own dependency | Degraded service: timeouts, retries, circuit breaker, honest reporting; no self-repair | Owner agreed (D21) |
| Q4.7 | No comparison needed, since all hypotheses get tested | Order matters for time and cost; run deciding checks first | Owner agreed |
| Q4.2 | Monitoring removes duplicates | The platform does (Q3.31) | Owner agreed |
| Q4.11 | — | Add a summary of what else the change could affect | Owner rejected as overengineering; Claude accepted (D24) |
| Q4.26 | Platform CPU and memory | Claude misread these as the **Organization's** | Claude corrected; owner's position stands |
| Q4.34 | No global cap needed, since each **Organization** has its own queues | Compute and the rate limit are shared in a single application | Owner agreed (D25) |

## Part 4 — Assumption register (all provisional; owner Siddharth PG)

| ID | Assumption | Validation condition |
| --- | --- | --- |
| P15 | Each **Organization's** own alerting still reaches its engineers when the platform is down | Confirmed with each **Organization** at onboarding |
| P16 | **Organizations** allow the platform to open pull requests from a **Fix branch** | Confirmed at onboarding (extends Artifact 2's access table) |
| P17 | Monitoring systems retry webhooks, or allow polling for recent alerts | Confirmed per monitoring system at onboarding |
| P18 | **Organizations** record time to resolve by **Priority** | Confirmed at onboarding (same evidence as A9) |
| P19 | Deployment history shows when the **Fix** version goes live | Confirmed at onboarding; observed on the reference scenario |
| P20 | The builder's production test deployment can host fault tests (killed workers, a stopped database, planted fake credentials) as **Real incidents** | Observed when the tests are run |

## Part 5 — Decision log

| # | Decision | Kind | Rationale | Validation evidence |
| --- | --- | --- | --- | --- |
| D16 | Engineers may submit **Incidents** by hand; same lifecycle | Engineering | The HTTP API and command line exist (Artifact 2) | FR-02 test |
| D17 | The platform opens a pull request from the **Fix branch**, never merges | Engineering | Speeds the merge; merging stays human | FR-13 test; no merges by the platform |
| D18 | The platform verifies recovery on the deployed **Fix** version | Engineering | Artifact 1, step 7 and UC6; the glossary's **Recovered** | FR-14 test |
| D19 | **Cancelled** is a final state; the engineer chooses whether to keep the **Fix branch**; no resuming | Engineering | Cancelling means the engineer takes over | FR-15 test |
| D20 | A higher-**Priority** incident moves ahead after checkpoint 1; the moved incident is **Paused** for capacity with its clock stopped | Engineering | **Priority** stays a human decision | NFR-07 test |
| D21 | The platform never modifies its own dependencies or code | Engineering | Out of any **Incident's** scope; no change without approval | Inspection |
| D22 | Acknowledged and Confirmed are separate, separately measured | Engineering | Confirmation depends on the monitoring delay | NFR-04 measurement |
| D23 | After an outage, only still-firing alerts are picked up | Engineering | Engineers handled the rest | NFR-10 test |
| D24 | No "what else could change" summary in review requests | Provisional | Overengineering for the first version | Engineers' review feedback |
| D25 | A global worker cap exists in addition to per-**Organization** limits | Engineering | A single application shares its compute and the rate limit | QR-07 load test |
| D26 | Up to 2 parallel **Hypothesis tests** per **Incident** | Provisional | Speed without losing step-by-step reasoning | Time to resolve on the reference scenario |
| D27 | Malformed output escalates after 2 attempts; provider errors **Pause** after about 3 | Engineering | Malformed output is a step failure, not an outage | QR-04 tests |
| D28 | Approvals are voided by events as well as time | Engineering | A **Fix** tested on old code is no longer the **Fix** that was approved | QR-05 tests |
| D32 | (2026-12-06) The MVP checks that the platform works; it does not quantify. Artifact 4's quantified targets (QR-01 to QR-07, NFR latencies) and Artifact 1's success measures (time to resolve against the **Human baseline**, accuracy, correct restraint) still stand, and are measured in the version after the MVP. With no **Human baseline**, the MVP has no **Investigation limit**; the hard ceilings (step timeouts, **Sandbox** caps, 3 **Fix** attempts per hypothesis, token cap) and cancellation (FR-15) still apply | Provisional | No baselines or numbers exist yet; the MVP's aim is to show the platform working end to end | MVP demo passes the per-Incident checklist (Incidents A, B, C) |
| D30 | (2026-12-06) Until a monitoring system is connected, **Incidents** arrive only by an engineer raising them (FR-02, now MUST). FR-03, NFR-01 and NFR-04 are deferred until alerts exist | Provisional | The MVP has no monitoring system; a Flask test application on Render stands in for a client | FR-03, NFR-01 and NFR-04 tests pass once a monitoring system sends alerts |

## Part 6 — Unresolved

| ID | Unknown | Owner | Condition that resolves it |
| --- | --- | --- | --- |
| U11 | Length of the recovery watch period | Siddharth PG | Measured on the reference scenario |
| U12 | Default **Investigation limit** for an **Organization** with no **Human baseline** | Siddharth PG | Decided before the first **Organization** is onboarded |
| U13 | Values of the per-step timeout and the **Sandbox** CPU and memory caps | Siddharth PG | Set at implementation (Layer 11 or 13) |
| U14 | Default per-incident budget and monthly cap (carries U1) | Siddharth PG | Set with each **Organization's** allocation |
| U15 | Each monitoring system's delay before new data appears | Siddharth PG | Measured per **Organization** |
| U16 | Value of the global worker cap | Siddharth PG | Load test of the single application |
| U17 | Token cap values | Siddharth PG | Calibration on the reference scenario (QR-06 method) |
| U18 | Reminder schedule, and the time before an approval request goes to the manager | Siddharth PG | Agreed with each **Organization** |
| U19 | Time to resume after a worker crash | Siddharth PG | Measured in the NFR-02 test |
| U20 | Thresholds for detecting a degraded dependency | Siddharth PG | Set from observed dependency behavior |
