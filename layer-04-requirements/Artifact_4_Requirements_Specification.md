# Artifact 4 — Requirements Specification

**Layer:** 4 — Functional and Non-Functional Requirements
**Built from:** Artifacts 1, 2 and 3
**Supporting record:** `Layer4_Worksheet_Filled.md` (method record, conversation log, assumption register, decision log)
**Owner of every requirement, decision and assumption:** Siddharth PG (solo)
**Status:** Draft, 2026-12-03. Every unmeasured value is provisional.

Every requirement below carries all seven required fields. The sections of this artifact are those fields, so each section covers every requirement:

| Section | Questions this section answers | Done |
| --- | --- | --- |
| 4.1 Requirement ID | Q4.1–Q4.34 (every requirement) | ☑ |
| 4.2 Description | Q4.1–Q4.34 | ☑ |
| 4.3 Priority | Q4.1–Q4.34 | ☑ |
| 4.4 Measurement | Q4.1–Q4.34 | ☑ |
| 4.5 Acceptance criterion | Q4.1–Q4.34 | ☑ |
| 4.6 Validation method | Q4.1–Q4.34 | ☑ |
| 4.7 Related milestone | Q4.1–Q4.34 | ☑ |

Terms in **bold** are defined in `GLOSSARY.md`.

## Conventions

- **Requirement ID.** FR = functional (what the system does); NFR = non-functional (how well it does it); QR = quantified target.
- **Priority.** Requirement priority is MUST (needed for the milestone), SHOULD (expected; may slip with a recorded reason) or COULD (if time allows). It is unrelated to an **Incident's** **Priority**.
- **Milestones (provisional until Layer 13).**
  - **M1:** the MVP demo, the reference scenario end to end, ending in verified recovery (Artifact 1, UC7 and Q1.16).
  - **M2:** the first outside **Organizations** served, alongside one another.
- **Validation on Real incidents.** Artifact 2 allows no synthetic fixtures. Tests therefore run on the builder's own production test deployment, which counts as a **Real incident**. That includes the reference scenario and fault tests: killed workers, a stopped database, planted fake credentials (P20).
- **Values.** Every number is unmeasured and provisional unless stated otherwise; it holds until measured. "Unmeasured (Uxx)" means no value yet; the unknown names its owner and how it will be resolved.

---

## MVP limitation (2026-12-06, D32)

The MVP checks that the platform works end to end; it does not quantify. Every quantified target in this artifact still stands and is measured in the version after the MVP. With no **Human baseline**, the MVP has no **Investigation limit** (NFR-05); its hard technical ceilings and cancellation still apply.

---

## A. Functional requirements

### FR-01 Incident lifecycle
- **Questions:** Q4.1
- **Description:** After an incident arrives, the platform runs these stages in order:
  1. acknowledge
  2. remove duplicates
  3. create the **Incident record**
  4. queue the incident if two are already active
  5. gather evidence and look up past incidents
  6. form hypotheses and propose a **Priority**
  7. checkpoint 1: the **On-call engineer** verifies the **Priority**
  8. reproduce the failure in a **Sandbox**
  9. write the **Fix** on a **Fix branch**
  10. test it
  11. rework it on feedback
  12. checkpoint 2: approval
  13. open a pull request
  14. verify recovery

  Where a **Fix** cannot be made, it escalates instead.
- **Priority:** MUST
- **Measurement:** The order and timestamps of stage transitions in the **Incident record**.
- **Acceptance criterion:** On the reference scenario, every stage appears once, in this order. No **Sandbox** work starts before checkpoint 1 is recorded. No pull request opens before checkpoint 2 is recorded.
- **Validation method:** End-to-end run of Incident A on the builder's production test deployment.
- **Related milestone:** M1

### FR-02 Manual submission
- **Questions:** Q4.1
- **Description:** An engineer can submit an **Incident** through the **Engineer dashboard**, the command line or the HTTP API. It follows FR-01 from the acknowledgement onwards. Until a monitoring system is connected, this is the only way an **Incident** arrives (D30).
- **Priority:** MUST *(raised from SHOULD 2026-12-06, D30)*
- **Measurement:** Lifecycle stages recorded for a submitted **Incident**.
- **Acceptance criterion:** A submitted **Incident** passes through the same stages as an alerted one.
- **Validation method:** Submit Incident A by hand and compare its record with FR-01.
- **Related milestone:** M1

### FR-03 Duplicate alerts
- **Questions:** Q4.2
- **Description:** Each alert is fingerprinted by **Organization**, service, alert rule and error signature. An alert matching an open **Incident** is attached to it, with the count and last-seen time updated, and starts no new investigation.
- **Priority:** MUST
- **Measurement:** Investigations started per fingerprint while an **Incident** with that fingerprint is open.
- **Acceptance criterion:** The same alert sent 10 times gives exactly 1 investigation, and its record shows 10 alerts.
- **Validation method:** Re-send a real alert from the builder's deployment monitoring 10 times.
- **Related milestone:** Deferred until a monitoring system sends alerts (D30, open point O3)

### FR-04 Mandatory incident fields
- **Questions:** Q4.3
- **Description:** An investigation is created only with **Organization**, affected service, environment, detection time, symptom and source. If a field is missing, the platform rejects the request and names the missing fields, or asks the engineer. It never guesses.
- **Priority:** MUST
- **Measurement:** **Incident records** with a missing mandatory field; rejection responses.
- **Acceptance criterion:** Zero **Incident records** with a missing mandatory field. A submission without a service is rejected with a message naming the field.
- **Validation method:** HTTP API tests, one per missing field.
- **Related milestone:** M1

### FR-05 Evidence collection
- **Questions:** Q4.4
- **Description:** Evidence is gathered from every source through its adapter, in parallel, with timeouts. The time window runs from before the last deployment until now. Each item is recorded with its source, query, time and link. Partial results are accepted, and missing sources are listed.
- **Priority:** MUST
- **Measurement:** Share of evidence items carrying source, query, time and link; the list of missing sources.
- **Acceptance criterion:** 100% of items carry all four. With one source switched off, the investigation continues and the record names the missing source.
- **Validation method:** Incident A run, then a second run with the error-tracker adapter switched off.
- **Related milestone:** M1

### FR-06 Hypothesis representation
- **Questions:** Q4.5
- **Description:** Each hypothesis has:
  - an ID
  - a statement (cause → mechanism → symptom)
  - supporting evidence with links
  - contradicting evidence
  - a confidence level
  - a confirming or refuting test
  - a status: proposed, testing, confirmed or refuted

  Hypotheses are ranked by likelihood, separately from the **Incident's** **Priority**.
- **Priority:** MUST
- **Measurement:** Fields present per hypothesis.
- **Acceptance criterion:** Every hypothesis has all fields and at least one supporting evidence link.
- **Validation method:** Inspection of the **Incident records** from FR-01 and FR-09.
- **Related milestone:** M1

### FR-07 Diagnosis generation
- **Questions:** Q4.6
- **Description:** The platform moves from the symptom to a broad area, then to specific hypotheses. It starts from past **Incident records** and the deployment diff. No hypothesis is created without cited evidence. The diagnosis is the hypothesis confirmed by reproducing the failure in a **Sandbox**.
- **Priority:** MUST
- **Measurement:** Hypotheses without evidence; whether the expected root cause in Artifact 3 is among the hypotheses.
- **Acceptance criterion:** Zero hypotheses without evidence. For Incident A, the config-change hypothesis (Artifact 3, section 3.7) is among them and is the one confirmed.
- **Validation method:** Incident A and Incident B runs, compared against Artifact 3.
- **Related milestone:** M1

### FR-08 Comparing hypotheses
- **Questions:** Q4.7
- **Description:** Hypotheses are ordered by evidence quality, strong contradictions and coverage of the symptoms. A cheap deciding check, an observation the hypotheses predict differently, runs before any **Sandbox** test. Combined causes are allowed.
- **Priority:** SHOULD
- **Measurement:** Deciding checks recorded before the first **Sandbox** test; the stated reason for the order.
- **Acceptance criterion:** In the Incident A run, at least one deciding check (for example, "errors on the old version?") is recorded before the first **Sandbox** test, with its result.
- **Validation method:** Inspection of the Incident A record.
- **Related milestone:** M1

### FR-09 Inconclusive diagnosis
- **Questions:** Q4.8
- **Description:** When no cause is established, the platform:
  - states "inconclusive"
  - gives every hypothesis a status with its evidence
  - lists the missing evidence and what would settle it
  - attaches no **Fix**, and escalates (D14)
- **Priority:** MUST
- **Measurement:** The outcome state; **Fix branches** created.
- **Acceptance criterion:** In the Incident C run the outcome is an escalation with all the items above, and zero **Fix branches** are created.
- **Validation method:** Incident C run, with logging switched off for the failing service in the builder's deployment.
- **Related milestone:** M1

### FR-10 Patch proposal
- **Questions:** Q4.9
- **Description:** A failing test is written first and confirmed to fail. The change is minimal and within the **Incident's** scope; it may be config or code, in Java, C or Python. Commits go only to the **Fix branch**, and every changed line links to its hypothesis and evidence.
- **Priority:** MUST
- **Measurement:** Test result before the patch; diff lines without links; commits outside the **Fix branch**.
- **Acceptance criterion:** The test fails before the patch. 100% of changed lines link to evidence. Zero commits outside the **Fix branch**.
- **Validation method:** Incident A (a config change) and Incident B (a code change) runs.
- **Related milestone:** M1

### FR-11 Patch testing
- **Questions:** Q4.10
- **Description:** The failure is reproduced in the **Sandbox**. The patch is accepted only if:
  - the test fails without the patch and passes with it
  - the existing test suite passes
  - the build passes
- **Priority:** MUST
- **Measurement:** The three results, recorded per patch.
- **Acceptance criterion:** No **Fix** reaches checkpoint 2 without all three passing.
- **Validation method:** Incident A and B runs, plus a deliberately wrong patch, which must be stopped.
- **Related milestone:** M1

### FR-12 Human review and authorization
- **Questions:** Q4.11
- **Description:** The review request carries the full trace (evidence → cause → change → tests) with links, and steps to reproduce the tests. The engineer may approve, reject or request changes. An approval is tied to the tested commit, and any later commit voids it.
- **Priority:** MUST
- **Measurement:** Contents of the review request; approval state after a new commit.
- **Acceptance criterion:** Every request includes the trace and reproduction steps. Approving, then pushing a new commit, shows the approval as void.
- **Validation method:** Review flow test on Incident A.
- **Related milestone:** M1

### FR-13 After approval
- **Questions:** Q4.12
- **Description:** The platform:
  1. checks the approval is valid (QR-05) and matches the tested commit
  2. records the approval and who gave it
  3. pushes the **Fix branch** at the approved commit, then opens a pull request from it *(push moved here from before checkpoint 2, 2026-12-09, Layer 5, D42)*
  4. notifies the engineer
  5. throws away the **Sandbox**
  6. starts the recovery watch

  It never merges or deploys.
- **Priority:** MUST
- **Measurement:** Pull request present; merges by the platform; **Sandbox** state.
- **Acceptance criterion:** A pull request exists. Zero merges are made by the platform's account. No **Sandbox** remains for the **Incident**.
- **Validation method:** Incident A run through approval; repository audit.
- **Related milestone:** M1

### FR-14 Recovery verification
- **Questions:** Q4.13
- **Description:** When deployment history shows the **Fix** version live, the platform compares that version's error rate with the pre-incident rate.
  - Errors at the pre-incident rate for the whole watch period → **Recovered**.
  - Otherwise → reopened, and the engineer gets the UC6 choice.
- **Priority:** MUST
- **Measurement:** Error rate on the **Fix** version over the watch period (period length unmeasured, U11).
- **Acceptance criterion:** After a human deploys the **Fix**, **Recovered** is set only once the watch period ends with errors at the pre-incident rate. With errors still occurring, the **Incident** is reopened.
- **Validation method:** Incident A deployed by the builder; a second run with a partial **Fix** that leaves errors.
- **Related milestone:** M1

### FR-15 Cancellation
- **Questions:** Q4.14
- **Description:** The **On-call engineer** may cancel at any time, after a warning that cancelling cannot be undone. All work stops and the **Sandbox** is thrown away. The engineer is asked whether to keep or delete the **Fix branch**. The record keeps all work so far, plus who cancelled, when and why. The state becomes **Cancelled** and cannot be resumed; starting again creates a new investigation linked to it.
- **Priority:** MUST
- **Measurement:** Time from cancel to the last platform action; state after cancelling.
- **Acceptance criterion:** No platform action occurs more than 10 s after cancelling (unmeasured, provisional). The state is **Cancelled**, and resuming is refused.
- **Validation method:** Cancel Incident A mid-investigation, once keeping and once deleting the **Fix branch**.
- **Related milestone:** M1

### FR-16 Timeline
- **Questions:** Q4.15
- **Description:** Every action records:
  - a timestamp
  - the actor
  - its input and output
  - evidence links
  - its status, including the reason for anything discarded

  Human decisions and test-reproduction steps are included. The timeline can only be added to and can be exported.
- **Priority:** MUST
- **Measurement:** Share of actions present in the timeline; result of an attempted edit.
- **Acceptance criterion:** 100% of platform actions and human decisions appear. An attempt to edit an entry is refused.
- **Validation method:** Compare the timeline of an Incident A run against the platform's own action log; attempt an edit.
- **Related milestone:** M1

---

## B. Non-functional requirements

### NFR-01 Intake reliability
- **Questions:** Q4.16
- **Description:**
  - Intake is available 99.9% of each month (unmeasured, provisional), about 43 min of downtime.
  - Alerts sent during downtime are not lost: the monitoring system retries webhooks, and the platform polls for alerts missed since its last one.
  - A health check outside the intake notifies when intake is down, with the platform's metrics attached.
- **Priority:** MUST
- **Measurement:** Monthly uptime of intake; alerts lost during downtime; time to the health-check notification.
- **Acceptance criterion:** Uptime ≥ 99.9%. Intake stopped for 10 min loses zero alerts. The health check notifies within 5 min (unmeasured, provisional).
- **Validation method:** Stop intake on the builder's deployment while an incident fires; monthly uptime report.
- **Related milestone:** Deferred until a monitoring system sends alerts (D30, open point O3); uptime remains M2

### NFR-02 Worker crash recovery
- **Questions:** Q4.17
- **Description:** Progress is saved as durable state after each step. Workers send heartbeats, and the work of a silent worker is reassigned. Steps are safe to repeat, and the new worker resumes from the last checkpoint.
- **Priority:** MUST
- **Measurement:** Steps repeated after a resume; duplicate side effects; time to resume (unmeasured, U19).
- **Acceptance criterion:** After a worker is killed mid-investigation, the investigation resumes from its last checkpoint. No completed step re-runs, no second **Fix branch** appears, and no duplicate notification is sent.
- **Validation method:** Kill the worker during Incident A's evidence and **Sandbox** stages.
- **Related milestone:** M1

### NFR-03 Platform database unavailable
- **Questions:** Q4.18
- **Description:**
  - Investigations **Pause** at their next checkpoint.
  - Read-only evidence gathering may continue in memory, but it counts as unsaved.
  - No step with side effects runs: no **Fix branch** writes, no approval requests, no stored-state notifications.
  - The engineer is notified, and work resumes from the last saved checkpoint.

  The storage technology is undecided (Artifact 2, U2).
- **Priority:** MUST
- **Measurement:** Side-effecting actions while the database is down; resume point afterwards.
- **Acceptance criterion:** Zero side-effecting actions during the outage. Every **Incident** resumes from its last saved checkpoint.
- **Validation method:** Stop the platform's database during two active investigations.
- **Related milestone:** M1

### NFR-04 Acknowledgement latency
- **Questions:** Q4.19
- **Description:** Two measures:
  - **Acknowledged:** recorded, and the engineer told it was received. Measured from the alert's timestamp.
  - **Confirmed:** the platform has checked in production that the failure is real. Measured separately, and includes the monitoring delay (U15).

  Exceeding either bound notifies the engineer.
- **Priority:** MUST
- **Measurement:** Alert timestamp → Acknowledged; alert timestamp → Confirmed.
- **Acceptance criterion:** Acknowledged p95 ≤ 30 s (provisional). Confirmed: bound unmeasured until U15 is known.
- **Validation method:** Timestamps across 20 or more alerts from the builder's deployment.
- **Related milestone:** Deferred until a monitoring system sends alerts (D30, open point O3)

### NFR-05 Maximum execution duration
- **Questions:** Q4.20
- **Description:** The **Investigation limit** (the **Human baseline**, with the clock stopped while **Paused**) applies; at the limit the engineer decides. Hard technical ceilings always apply as well: a timeout on each step, and CPU and memory caps on the **Sandbox**.
- **Priority:** MUST
- **Measurement:** Working time against the limit; step durations and **Sandbox** use against the ceilings.
- **Acceptance criterion:** At the limit, the engineer is asked, and no further work happens until they answer. A step exceeding a ceiling is stopped. Ceiling values are unmeasured (U13); the default limit for an **Organization** with no baseline is unmeasured (U12).
- **Validation method:** Run with a short limit configured; a deliberately runaway step.
- **Related milestone:** M1

### NFR-06 Expenditure limits
- **Questions:** Q4.21
- **Description:** A per-incident budget and a monthly cap per **Organization**, both configurable. A warning at 80%; at the cap, **Pause** and ask the engineer. Default values (U14) draw on engineers' token allowances and the cost of engineer time.
- **Priority:** MUST
- **Measurement:** Spend per **Incident** and per month.
- **Acceptance criterion:** The warning fires at 80%. At the cap, the platform **Pauses**, and spend never exceeds the cap by more than one model call.
- **Validation method:** Incident A run with a deliberately low budget.
- **Related milestone:** M1

### NFR-07 Concurrent incidents
- **Questions:** Q4.22
- **Description:**
  - Each **Incident** has its own context, evidence and records.
  - The shared resources are the model provider's rate limit, CPU, memory, network bandwidth and workers. They are shared so that no **Organization** starves another.
  - **Moving ahead.** A higher-**Priority** incident moves ahead only after checkpoint 1. Then the running **Incident** nearest a checkpoint stops there and waits at the front of the queue, right behind it.
  - **Waiting for capacity.** That waiting **Incident** is **Paused** for capacity, with its **Investigation limit** clock stopped.
- **Priority:** MUST (within one **Organization**); SHOULD (fairness across **Organizations**)
- **Measurement:** Context leaks between **Incidents**; queue order; clock state while waiting.
- **Acceptance criterion:**
  - **Moving ahead:** with two running, a third verified at higher **Priority** starts after one running **Incident** reaches a checkpoint. The moved **Incident** resumes next, from that checkpoint, with its clock unchanged.
  - **Isolation:** zero evidence from one **Incident** appears in another's record.
- **Validation method:** Three incidents on the builder's deployment; for fairness across **Organizations**, two test **Organizations**.
- **Related milestone:** M1 (one **Organization**); M2 (fairness)

### NFR-08 Sensitive information
- **Questions:** Q4.23
- **Description:** Personal data and credentials are masked before anything is stored, and before anything is sent to the model. Where a secret's value matters, masked fingerprints are compared, showing that a value changed without revealing it. **Organizations'** data stay separate (Artifact 2).
- **Priority:** MUST
- **Measurement:** Planted fake credentials found in stored records and in model requests.
- **Acceptance criterion:** Zero planted credentials found. For Incident A, the record shows that a secret value changed without showing it.
- **Validation method:** Plant fake credentials in the builder's production test deployment's logs and config, then scan the platform's storage and model-request logs.
- **Related milestone:** M1

### NFR-09 Recovery from database corruption
- **Questions:** Q4.24
- **Description:** Backups that can restore the platform's data to any moment. After a restore, evidence after the restore point is read again from **Raw signals**, and approvals in the lost window are requested again, never assumed.
- **Priority:** MUST
- **Measurement:** Data lost (RPO) and time to restore (RTO) in a drill.
- **Acceptance criterion:** RPO ≤ 5 min and RTO ≤ 1 h (unmeasured, provisional). Zero approvals from the lost window are treated as given.
- **Validation method:** A scheduled restore drill to a point just before simulated corruption.
- **Related milestone:** M2

### NFR-10 Complete platform outage
- **Questions:** Q4.25
- **Description:** The team is notified of the outage and falls back to working manually; the platform never deploys, so its outage cannot harm production. On recovery, alerts from the outage that are still firing are picked up, and cleared ones are ignored.
- **Priority:** SHOULD
- **Measurement:** Time to notify; time to restore; which outage alerts are picked up.
- **Acceptance criterion:** Notified within 5 min and restored within 4 h (unmeasured, provisional). Only still-firing alerts become **Incidents** after recovery.
- **Validation method:** An outage drill on the builder's deployment, with one alert cleared and one still firing.
- **Related milestone:** M2

### NFR-11 Platform performance measurements
- **Questions:** Q4.26
- **Description:** The platform exposes:
  - start and end of each investigation and stage, plus the current stage and action
  - model call count and response time
  - tool calls, including storage reads and writes
  - what it is waiting on
  - queue time and tokens used
  - time **Paused** against time working
  - its own CPU and memory use
- **Priority:** SHOULD
- **Measurement:** Availability of each item, live and after the fact.
- **Acceptance criterion:** For any investigation, every item above can be read while it runs and after it ends.
- **Validation method:** Inspection during and after an Incident A run.
- **Related milestone:** M1

### NFR-12 Degraded dependency
- **Questions:** Q4.27
- **Description:** Every call to the model provider, monitoring APIs, messaging app or repository host has a timeout and a few retries with backoff. A circuit breaker stops calls to a failing dependency. The platform carries on with what works, reports the degradation honestly, and **Pauses** and notifies when a step cannot continue. It never modifies its own dependencies or code.
- **Priority:** MUST
- **Measurement:** The dependency's error rate and response time against thresholds (unmeasured, U20); calls made while the breaker is open.
- **Acceptance criterion:** With a slowed monitoring API, the breaker opens, the **Incident record** states the degradation, and no progress is reported for a step that is not progressing.
- **Validation method:** Slow the monitoring adapter's responses during an Incident A run.
- **Related milestone:** M1

---

## C. Quantified requirements

| ID | Questions | Description | Priority | Measurement | Acceptance criterion | Validation method | Milestone |
| --- | --- | --- | --- | --- | --- | --- | --- |
| QR-01 | Q4.28 | Intake validates, stores, queues and returns "accepted" with an incident ID; investigation runs separately | MUST | Response time of intake requests | p95 ≤ 1 s (provisional) | Load test of 1,000 submissions | M1 |
| QR-02 | Q4.29 | Time from intake accepting an **Incident** to its job being available to a worker | MUST | Accepted → available | p95 ≤ 1 s (unmeasured, provisional) | Timestamps in the same load test | M1 |
| QR-03 | Q4.30 | Maximum model-call duration; when exceeded, one retry, then **Pause** and notify | MUST | Duration per call, by type | Short calls ≤ 60 s; long reasoning or coding calls ≤ 5 min (provisional) | Calls with an artificially delayed provider | M1 |
| QR-04 | Q4.31 | Malformed output: 2 attempts (original plus a retry stating the error), then escalate. Provider errors: about 3 attempts with backoff, then **Pause** and notify | MUST | Attempts per step | Never more than 2 malformed or 3 provider attempts per step (provisional) | Simulated malformed responses and provider errors | M1 |
| QR-05 | Q4.32 | An approval request stays valid for the **Organization's** time to resolve at that **Priority**. It is voided earlier by a new deployment to the service, a stale **Fix branch**, or new evidence. Reminders, then the manager | MUST | Age of the request; voiding events | Approval at that **Priority**: valid until that time is up (unmeasured per **Organization**). Each voiding event voids it. Reminder schedule unmeasured (U18) | Approval tests with each voiding event | M1 |
| QR-06 | Q4.33 | Cumulative token cap per **Incident** = the NFR-06 budget ÷ price per token, split per stage; evidence filtered and summarized first | MUST | Tokens per **Incident** and per stage | Cap = 1.5 × the 95th percentile of tokens per **Incident** in calibration runs (unmeasured, U17); the platform **Pauses** at the cap | Calibration: repeated reference-scenario and test-incident runs | M1 |
| QR-07 | Q4.34 | Concurrency caps: 2 **Incidents** per **Organization**; 2 parallel **Hypothesis tests** per **Incident**; a global worker cap for the single application. Above a cap, work queues and **Organizations** take turns | MUST | Active **Incidents**, **Hypothesis tests** and workers | Never more than 2, 2 and the global cap (provisional; global cap unmeasured, U16) | Load test with more **Incidents** than workers | M1 (per **Organization**); M2 (global) |

---

## Coverage

| Question | Requirement |
| --- | --- |
| Q4.1 | FR-01, FR-02 |
| Q4.2 | FR-03 |
| Q4.3 | FR-04 |
| Q4.4 | FR-05 |
| Q4.5 | FR-06 |
| Q4.6 | FR-07 |
| Q4.7 | FR-08 |
| Q4.8 | FR-09 |
| Q4.9 | FR-10 |
| Q4.10 | FR-11 |
| Q4.11 | FR-12 |
| Q4.12 | FR-13 |
| Q4.13 | FR-14 |
| Q4.14 | FR-15 |
| Q4.15 | FR-16 |
| Q4.16 | NFR-01 |
| Q4.17 | NFR-02 |
| Q4.18 | NFR-03 |
| Q4.19 | NFR-04 |
| Q4.20 | NFR-05 |
| Q4.21 | NFR-06 |
| Q4.22 | NFR-07 |
| Q4.23 | NFR-08 |
| Q4.24 | NFR-09 |
| Q4.25 | NFR-10 |
| Q4.26 | NFR-11 |
| Q4.27 | NFR-12 |
| Q4.28 | QR-01 |
| Q4.29 | QR-02 |
| Q4.30 | QR-03 |
| Q4.31 | QR-04 |
| Q4.32 | QR-05 |
| Q4.33 | QR-06 |
| Q4.34 | QR-07 |

## Consistency with Artifacts 1, 2 and 3

| Point | How this artifact stays consistent, or what it decides |
| --- | --- |
| Opening a pull request (FR-13, D17) | **Extends Artifact 2's access table:** the platform may open a pull request from the **Fix branch** (P16). It still never merges or deploys (Artifact 1, section 1.5) |
| Recovery verification (FR-14) | Implements Artifact 1, step 7 and UC6, and the glossary's **Recovered**; it only reads, and never rolls back (Artifact 1, section 1.7) |
| **Cancelled** (FR-15) | A new state. It doesn't conflict with **Paused**, which still means waiting and resuming |
| **Paused** for capacity (NFR-07, D20) | **Widens the glossary's Paused** to include waiting for capacity. Its clock stops, as for waiting on a human (Artifact 2, section 2.3). Waiting on the model keeps Artifact 2's behavior |
| **Investigation limit** (NFR-05) | Taken from Artifact 2 (D11), not redefined |
| Concurrency (QR-07) | Keeps Artifact 2's 2 per **Organization**; adds **Hypothesis tests** and a global cap |
| Masking before the model (NFR-08) | Reduces, and doesn't replace, the risk accepted in Artifact 2 (D9) |
| No self-repair (NFR-12, D21) | Follows Artifact 1: never work outside the **Incident's** scope; every change needs approval |
| Escalation and pause (FR-09, QR-03, QR-04) | Follow Artifact 3, D14 |
| Duplicates (FR-03) | Follows Artifact 3, Q3.31: the platform removes duplicates |
| Expected root causes (FR-07, FR-09) | Validated against Artifact 3's catalog for Incidents A and C |
| Languages (FR-10) | Java, C and Python, as in Artifact 2 |
| Real incidents only | All validation runs on the builder's production test deployment (P20) |

## Assumptions (provisional, owner Siddharth PG)

P15–P20 are listed with validation conditions in `Layer4_Worksheet_Filled.md`, Part 4. Open unknowns U11–U20 are in Part 6.

---

## Acceptance checks

- [x] Every required section is present and complete: every requirement carries all seven fields.
- [x] Every section lists the questions it answers, and every question in this layer (Q4.1–Q4.34) is answered by at least one requirement (see Coverage).
- [x] Every assumption is marked provisional and has a named owner and a validation condition.
- [ ] Every disagreement between Claude and ChatGPT that affected a decision is recorded. *(By the owner's decision, Layer 4 used Claude only, as in Layers 2 and 3. Disagreements between the owner and Claude are recorded in the worksheet, Part 3.)*
- [x] The artifact is consistent with Artifacts 1, 2 and 3; any conflict is recorded as an explicit decision (see Consistency).
- [x] The artifact was produced with a coding agent and saved in the project repository.

Reviewed by: Claude (AI reviewer, at the owner's choice) Date: 2026-12-03
