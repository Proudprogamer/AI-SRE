# Building an AI SRE — Layer 3: SRE Fundamentals (filled worksheet)

**Central question:** How does an incident actually happen?
**Built from:** Artifact 1 (Product Requirements Document), Artifact 2 (Scope and Constraints Document)
**Deliverable:** Artifact 3 — Incident and Evidence Catalog (`Artifact_3_Incident_and_Evidence_Catalog.md`)
**Focus for this layer:** Understand the domain before designing the automation. Describe how software fails and how engineers investigate it; do not design the platform in this layer.
**Sources:**
- Solo answers to Q3.1–Q3.37 (`discussions/layer3_solo_answers.txt`)
- Claude review, round 1 (chat, 2026-12-02)
- Owner responses to the review (`discussions/layer3_review_responses.txt`, plus the chat)
- Claude clarifications on Q3.4, Q3.8, Q3.26 and the final position on Q3.11 (chat, 2026-12-02)

**Owner:** Siddharth PG (solo). **Date:** 2026-12-02.

> The transcripts carry the speaker label "Siddharth Pg (You)". That label comes from the dictation account used to record them; every answer is Siddharth PG's.

Every question is recorded with these fields: Frame, Knowns, Unknowns, Assumptions, Decision. Where the review changed the first answer, the decision says so. Assumptions are numbered P9 onwards and unknowns U8 onwards, continuing from Layer 2.

---

## Part 1 — Method record per question

### A. Software systems

**Q3.1 Blank screen: trace the request.**
- **Frame:** Where can a request fail on its way from the user's screen to the database and back, and what trace does each failure leave?
- **Knowns:** The reference application is a Python web application.
- **Unknowns:** Whether the application renders pages on the server or in the browser.
- **Assumptions:** P9.
- **Decision:** The journey is: DNS lookup → TLS connection → CDN for static files → load balancer or gateway → app server (routing, middleware, authentication, validation, business logic) → database through a connection pool → response → the browser renders the page and runs its scripts. A blank screen can fail at any hop. A client-side cause, such as a script error or a static file that failed to load, also gives a blank screen. When the app's logs show nothing, the request never reached the app, so the failure lies *before* the app; that does not by itself mean it lies in the client. *(Review: the first answer covered only server-side rendering.)*

**Q3.2 Thousands of simultaneous requests.**
- **Frame:** What must the components do so that every request gets a correct response under heavy load?
- **Knowns:** Requests arrive concurrently.
- **Unknowns:** None raised.
- **Assumptions:** None.
- **Decision:** The components:
  - accept connections; route, authenticate and validate each request
  - run the business logic
  - reach the database through a connection pool, so the database is not overwhelmed
  - handle concurrency with workers or threads; queue the excess
  - set timeouts, push back on excess load and limit request rates
  - retry only safe (idempotent) operations, with backoff, to avoid retry storms
  - return the response and record logs and metrics

  Scaling the number of instances is an operations responsibility around the components. *(Review: retries narrowed; scaling and logging moved to operations.)*

**Q3.3 An HTTP request returns an error.**
- **Frame:** What happens between receiving a request and returning an error response?
- **Knowns:** In the reference scenario the application returns HTTP 500.
- **Unknowns:** None raised.
- **Assumptions:** None.
- **Decision:** In order: routing → middleware → authentication (401 if not authenticated, 403 if not allowed) → validation (400 or 422 for bad input, such as a malformed email) → business logic and calls to the database or external services → response. An unhandled exception is caught by the exception handler, which logs the stack trace and returns 500. 4xx means the client sent something wrong; 5xx means the server failed. A wrong or missing config value raises an exception at runtime and becomes a 500, which is Incident A. The application does not check beforehand that the database is up: the query fails with a connection error or a timeout, usually surfacing as 500 or 503. *(Review: order fixed, and routing, exception handler and the 4xx/5xx split added.)*

**Q3.4 Which component exposes the interface to external clients?**
- **Frame:** Where does the outside world meet the application?
- **Knowns:** External clients send HTTP requests.
- **Unknowns:** None raised.
- **Assumptions:** None.
- **Decision:** The application's **API layer** (its route handlers) *defines* the interface: which requests it accepts and what it returns. A **gateway, reverse proxy or load balancer** in front of it *exposes* that interface to outside clients. This front component terminates TLS (decrypts `https://` traffic, so app servers receive plain requests) and routes each request to the right backend or to a healthy instance. *(Review: the first answer named only the proxy; clarity given in chat.)*

**Q3.5 Persist customer information across restarts.**
- **Frame:** Which component keeps data that must survive a restart?
- **Knowns:** Anything held only in the application's memory is lost on restart.
- **Unknowns:** None raised.
- **Assumptions:** None.
- **Decision:** The **database** (the durable data layer) manages customer information, and the application reads it back after a restart. Non-sensitive, non-personal preferences such as a dark or light theme may be kept in a browser cookie. A cookie lives in one browser on one device, so a preference that should follow the user also belongs in the database. A cache is never the source of truth. *(Review: Claude conceded that the first answer already separated preferences from durable data; the cross-device refinement was added.)*

**Q3.6 Deploying a new version.**
- **Frame:** What happens, in order, when a new version is deployed?
- **Knowns:** In the reference scenario a deployment changes a configuration value.
- **Unknowns:** The deployment strategy each **Organization** uses.
- **Assumptions:** P10.
- **Decision:**
  1. build a versioned artifact
  2. run the tests
  3. store the artifact
  4. deploy to staging
  5. inject config and secrets at deploy time
  6. run database migrations
  7. roll out with a strategy: rolling, blue/green or canary
  8. pass health and readiness checks
  9. shift traffic to the new instances and drain the old ones
  10. monitor after the deploy and write a deployment record

  Deployments target environments (staging, production), not branches. *(Review: the first answer mixed branches with environments.)*

**Q3.7 Configuration versus code.**
- **Frame:** When behaviour changes but the code didn't, how do we prove whether config or code caused it?
- **Knowns:** The source code is identical; an environment variable changed.
- **Unknowns:** None raised.
- **Assumptions:** P10.
- **Decision:** Change one variable at a time:
  - Confirm that the same artifact (same commit or image) runs before and after.
  - Compare the config of the last good deployment with the current one.
  - Revert only the config on the same artifact. If the failure stops, config caused it.

  Error messages give hints but cannot settle it. Config errors go beyond API keys and URLs: feature flags, timeouts and pool sizes count too. Many config errors look like code errors, such as a `KeyError` or a `NoneType` error. Unit tests rarely run against production config, so they are weak evidence. *(Review: the method replaced the error-type heuristic.)*

**Q3.8 Isolate the change behind a regression.**
- **Frame:** Previously working functionality fails after a deploy; how do we find the responsible change?
- **Knowns:** A deployment happened; the functionality worked before it.
- **Unknowns:** None raised.
- **Assumptions:** None.
- **Decision:**
  1. Find the last good version and the first bad one.
  2. Compare everything between them: code, config, dependency versions, database schema and infrastructure.
  3. Bisect the changes: test the middle version and halve the range each time.
  4. Reproduce the failure in a test.
  5. In operations, mitigate first (roll back), then isolate.

  Kept from the first answer: when the new code works on its own and the old functionality was not changed, look at where the new code meets the old code. *(Review: steps 1–5 added.)*

### B. Incident management

**Q3.9 When is it declared an incident?**
- **Frame:** What makes a team declare and track a situation as an incident?
- **Knowns:** The application stopped responding to users.
- **Unknowns:** Each **Organization's** own reliability targets and declaration criteria (U8).
- **Assumptions:** None.
- **Decision:** An incident is declared on **user impact**, not on whether the cause is internal. Conditions:
  - a breach of a reliability target
  - a share of users affected
  - a critical path such as login or checkout failing
  - the problem lasting beyond a threshold
  - coordination across people being needed

  A failing external service is still an incident. Whether it is given a **Priority** is the **On-call engineer's** decision. *(Review: the first answer called external failures "downtime, not an incident"; the owner agreed to the change.)*

**Q3.10 40% failing versus a complete outage.**
- **Frame:** How do we tell a partial failure from a total one?
- **Knowns:** 40% of requests fail; the application is running.
- **Unknowns:** None raised.
- **Assumptions:** None.
- **Decision:** A complete outage means every request fails. A **partial outage** means a fraction fails. Partial failures usually follow a pattern, and finding it is the investigation: slice the failures by endpoint, region, instance, version and user group. For example, 2 bad instances out of 5 give a 40% error rate. A partial outage can still be high **Priority**.

**Q3.11 Response time from 100 ms to 8 s.**
- **Frame:** How should a large slowdown be characterized?
- **Knowns:** The application is available; it is 80 times slower.
- **Unknowns:** The **Organization's** response-time target (U8).
- **Assumptions:** None.
- **Decision (D13):** It is an **incident** of the kind *performance degradation*. Reasons:
  - Reliability targets cover response time as well as errors.
  - At 8 s many clients give up, so users see errors.
  - The cause is unknown until investigated and may be a code regression.

  The platform proposes a **Priority** and the **On-call engineer** decides it, as with every incident (Artifact 1, 1.3). "Traffic" and "connectivity" are hypotheses about the cause, not ways to characterize the situation. *(Review: the owner first held that it was "not an incident" from the SRE's point of view; resolved as option (a).)*

**Q3.12 Evidence collected, cause not yet found.**
- **Frame:** What process turns collected evidence into a cause?
- **Knowns:** Logs, traces and deployment information are in hand.
- **Unknowns:** None raised.
- **Assumptions:** None.
- **Decision:**
  1. Build a timeline and define how far the damage reaches.
  2. Check whether past incidents match. A past fix is reused only after this incident is verified to have the same cause.
  3. Form several hypotheses, starting from the latest deployment's changes.
  4. Look for evidence that would *disprove* each hypothesis.
  5. Compare healthy with unhealthy instances, and before with after.
  6. Isolate the code or config; check where new code meets old.
  7. Mitigate in parallel.

  *(Review: "apply the past fix directly" changed to "verify first".)*

**Q3.13 Cause known; restore service.**
- **Frame:** What actions bring service back?
- **Knowns:** The cause is identified.
- **Unknowns:** None raised.
- **Assumptions:** None.
- **Decision:** Mitigation first:
  - roll back, or revert the config
  - turn off a feature flag
  - restart, scale up, fail over or shed load

  Then the permanent fix: build it on a separate branch, check what else it affects, test it, merge and deploy it. Mitigation is the engineers' domain; the platform never rolls back (Artifact 1, 1.5 and 1.7). *(Review: mitigation added.)*

**Q3.14 Return to a previously working version.**
- **Frame:** How does a team go back to the last good version?
- **Knowns:** A new deployment broke the application.
- **Unknowns:** None raised.
- **Assumptions:** P10.
- **Decision:** There are four ways:
  - redeploy the previous artifact
  - revert the commit and redeploy
  - abort a canary
  - switch traffic back from blue to green

  Two catches. Database migrations may not be backward compatible. If config is stored apart from the code, rolling back the code may not roll back the config, which matters for Incident A. *(Review: methods and catches added.)*

**Q3.15 Incident lifecycle.**
- **Frame:** What stages does an incident pass through, and how are they tracked?
- **Knowns:** An incident runs from detection to closure.
- **Unknowns:** None raised.
- **Assumptions:** None.
- **Decision:** The stages are: detect → triage and declare → assign an incident commander → investigate → mitigate → resolve → monitor recovery → close → postmortem and action items. Track:
  - a timestamp for each transition, which gives the time to detect, acknowledge, mitigate and resolve
  - the current owner
  - **Priority** changes

  For every change, keep the evidence that led to it, the fix, who approved it, and the health after it. These map to the platform's states **Paused** and **Recovered**. *(Review: stages added; the first answer's traceability is kept.)*

**Q3.16 Handing an incident to another engineer or team.**
- **Frame:** How does responsibility move when the first engineer can't resolve an incident?
- **Knowns:** Artifact 1 names the **On-call engineer** and the manager as accountable fallback.
- **Unknowns:** Each **Organization's** escalation policy (U9).
- **Assumptions:** None.
- **Decision:** Escalation runs on explicit criteria:
  - a time limit
  - the **Priority**
  - a skill or ownership the engineer lacks

  It follows a defined path: a peer, then a senior engineer or manager, and another **Team** when the cause sits in a service that **Team** owns. One owner holds the incident at all times. The new owner acknowledges the handoff, which carries a summary, what was tried and the current hypotheses. *(Review: criteria and handoff content added.)*

### C. Observability

**Q3.17 What to record about each event.**
- **Frame:** What does a log event need so engineers can reconstruct what happened?
- **Decision:** A structured log event records:
  - timestamp and severity level
  - service, version and environment
  - trace or request ID
  - endpoint, status and response time
  - error type, message and stack trace
  - host or instance

  Never log secrets or personal data. Metrics and traces are covered in Q3.18 and Q3.19. *(Review: narrowed to log events.)*

**Q3.18 Failed requests in the last hour.**
- **Frame:** What numbers answer "how many requests failed"?
- **Assumptions:** P13.
- **Decision:** Request counters labelled by status code, endpoint and version. Error rate = failed requests ÷ total requests over the window. "Failed" is defined, usually as 5xx. *(Review: accuracy and recall removed.)*

**Q3.19 Rebuild a request's journey across five services.**
- **Frame:** How do engineers see every hop a failed request took?
- **Assumptions:** P11.
- **Decision:** Distributed tracing. A trace ID is passed in request headers to every service, and each service records a span linked to its parent. The same ID appears in every log line, so the journey can be rebuilt after the fact. An earlier service may have sent output that the final service could not accept. *(Review: replaying the request rejected, because intermittent and state-dependent failures may not recur.)*

**Q3.20 Why logs alone can't give failure frequency.**
- **Decision:** Logs are individual events, not totals. Counting from them is slow and costly; sampling, dropped lines and retention gaps make the counts unreliable; and they mix requests with health checks and other noise. Metrics give rates over time cheaply.

**Q3.21 Measuring slowness.**
- **Decision:** Request duration, from request received to response sent, recorded as a histogram per endpoint and reported as p50, p95 and p99 rather than the average. Also record the time each dependency call takes, to see where the time went.

**Q3.22 Severity of a 30% error rate.**
- **Decision:** Measure:
  - error rate as failures ÷ total requests
  - the absolute number of users affected
  - which endpoints fail
  - how long it has lasted, and whether it is still rising
  - how fast the error budget is being used up

  A sustained 30% is severe whatever the window. *(Review: the example of two months being mild was withdrawn; the owner meant the window as an illustration.)*

**Q3.23 CPU saturation.**
- **Decision:** Use the USE method (Utilization, Saturation, Errors). Measure:
  - CPU utilization per instance
  - CPU throttling against container limits
  - load average and run-queue length
  - how full the thread and worker pools are
  - response time rising alongside

  Lock contention is a separate condition. *(Review: direct measurements added.)*

**Q3.24 Growing memory.**
- **Decision:** Track heap and resident memory over time: steady growth suggests a leak, a sawtooth is normal. Also track garbage collection activity, out-of-memory kill events, restart counts, memory used against the limit, and heap dumps and profiles. Measuring memory per request is not practical. *(Review: replaced per-request logging.)*

**Q3.25 Background job accumulation.**
- **Decision:** Measure:
  - queue depth
  - the rate jobs arrive against the rate they finish (the backlog grows whenever arrivals are higher)
  - the age of the oldest job
  - job duration
  - failure and retry counts, and the dead-letter queue
  - worker utilization

  Set alert thresholds on these.

**Q3.26 Deployment information for correlation.**
- **Assumptions:** P12.
- **Decision:** For each deployment:
  - version and commit SHA, who deployed, start and end times
  - the code diff, config changes and dependency changes
  - infrastructure changes and migrations run
  - feature flags toggled
  - rollout progress: the share of instances on the new version

  Telemetry carries a version label, so errors can be split by version. That label connects deployments to incidents.

**Q3.27 Why timing alone doesn't prove the deployment.**
- **Decision:** Correlation is not causation. Other events can coincide: a traffic spike, a dependency outage, an expiring certificate, a scheduled job, or another **Team's** deployment. What proves cause:
  - errors only on new-version instances
  - the errors stop when the change is reverted
  - stack traces land in the changed code or config
  - a mechanism that explains the failure

### D. Operational tooling

**Q3.28 Metrics collection system responsibilities.**
- **Decision:**
  - collect measurements, by pulling or receiving them
  - store them as labelled time series
  - aggregate them, and reduce detail as data ages
  - answer queries
  - evaluate alert rules
  - keep the number of label combinations under control
  - stay reliable, since it is most needed during incidents

  *(Review: log handling and similarity search removed.)*

**Q3.29 Monitoring dashboard capabilities.**
- **Decision:**
  - the four golden signals per service: latency, traffic, errors and saturation
  - health of every dependency (external services, databases)
  - time-range selection and period comparison
  - drill-down by service, endpoint and instance
  - deployment markers on the graphs
  - links from a graph to its logs and traces
  - alert status

  Request bodies stay off dashboards, because of privacy and data volume.

**Q3.30 Standards for request journeys.**
- **Decision:** **OpenTelemetry** for instrumentation and data formats, and **W3C Trace Context** (the `traceparent` header) to carry the trace ID between services. *(Review: the question was missed in the first pass.)*

**Q3.31 Consuming an external error-tracking platform.**
- **Decision:**
  - read through the tracker's own interface, with a read-only, limited token
  - receive webhooks for new issues
  - remove duplicate issues and link them to the **Incident**
  - stay within its rate limits

  The tracker's data remains **Raw signals** the platform reads and does not own (Artifact 2).

**Q3.32 Integration without depending on tools' internals.**
- **Decision:** One adapter per tool, behind a common internal interface (for example, "get error events for service X in time window Y"). Each adapter converts data into one shared model, so a change in a tool touches only its adapter. Read-only access is a separate, permissions decision. This matches Artifact 2's modular approach to cloud providers. *(Review: the first answer described permissions, not decoupling.)*

### E. Practical scenarios

**Q3.33 Information to collect before a diagnosis, per incident.**
- **Decision:**
  - **Incident A:** the config diff between versions, with secret values masked; the stack trace at the point where config is read; errors on every instance running the new config; dependency health.
  - **Incident B:** the code and dependency diff; failures limited to the affected functionality; a stack trace into the changed code; the result of tests run in a **Sandbox**.
  - **Incident C:** first collect what exists, list what is missing, and try the other sources. Only then stop and hand over (Artifact 1, UC5).

  *(Review: A and B separated.)*

**Q3.34 Observations that strengthen the deployment hypothesis.**
- **Decision:**
  - errors start at the deployment and only on new-version instances, rising with rollout progress
  - the old version is unaffected
  - the errors trace to the newest change
  - reverting the change in a **Sandbox** stops the failure
  - no other change happened at the same time, and dependencies are healthy

  Timing alone is insufficient (Q3.27).

**Q3.35 An unrelated-looking database connection failure.**
- **Decision:** The database failure does not automatically contradict the deployment hypothesis: the config change may have broken the connection (a wrong URL, pool size or timeout). It contradicts the hypothesis only if:
  - it also occurs on old-version instances, or
  - it started before the deployment, or
  - services that were not deployed fail the same way, or
  - the database's own metrics show it down independently.

  Database failures also surface as 500s, so the status code alone doesn't separate the cases. *(Review: the owner agreed.)*

**Q3.36 Monitoring provider unavailable mid-investigation.**
- **Decision:** Keep the evidence already collected and retry with backoff. Continue with the sources still available: deployment history, the repository and the error tracker. Mark the evidence as incomplete and notify the **On-call engineer**. If what remains cannot support a trustworthy **Fix**, this is an **Architecture break** (P1, Artifact 2), reported honestly with what was gathered. *(Review: wording aligned with the owner's intent.)*

**Q3.37 Evidence exhausted, no root cause.**
- **Decision (D14):** Stop and escalate when:
  - every hypothesis has been contradicted, or
  - the evidence ran out before any hypothesis could be supported or ruled out, or
  - the **Investigation limit** is reached (Artifact 2, Q2.18; the engineer decides whether to continue), or
  - **Fix** attempts loop without progress.

  The escalation carries what was checked, what was ruled out and what is still missing. A model provider outage is different: it **Pauses** the **Incident** and notifies the **On-call engineer** (Artifact 2, P3). How long a pause may last before it becomes an escalation is open (U10). *(Review: the owner first said there was no Investigation limit yet; Artifact 2 already defines one. Notify, pause and escalate were separated.)*

---

## Part 2 — Conversation log

| Questions | Agent | Conversation | Decision reached | Open unknowns and owner | Artifact section |
| --- | --- | --- | --- | --- | --- |
| Q3.1–Q3.37 (first pass) | Solo | `discussions/layer3_solo_answers.txt` | First answers; Q3.30 missed | — | All |
| Q3.1–Q3.37 | C | Claude chat, 2026-12-02 (review round 1) | Disagreements on Q3.5, Q3.9, Q3.11, Q3.18, Q3.19, Q3.22, Q3.28, Q3.30, Q3.32, Q3.35; suggestions on the rest | — | All |
| Q3.5, Q3.9, Q3.11, Q3.18, Q3.19, Q3.22, Q3.28, Q3.30, Q3.32, Q3.35, Q3.36, Q3.37 | C | `discussions/layer3_review_responses.txt`; Claude chat | Owner agreed on all except Q3.5 (Claude conceded) and Q3.11 (held open) | U10 (Siddharth PG) | 3.1, 3.2, 3.4, 3.5, 3.9, 3.10 |
| Q3.4, Q3.8, Q3.26, Q3.11, Q3.37 | C | Claude chat, 2026-12-02 | 3.4 and 3.8 clarified; Q3.11 resolved as an incident (D13); notify, pause and escalate defined (D14) | U8, U9 (Siddharth PG) | 3.1, 3.2, 3.6, 3.10 |
| (all) | G | **Not used, by the owner's decision** | — | — | — |

## Part 3 — Where Claude and ChatGPT disagreed

ChatGPT was not consulted (the owner's decision, as in Layer 2), so there are no such disagreements. Disagreements between the owner and Claude that changed a decision:

| Question | Owner's first position | Claude's position | Resolution |
| --- | --- | --- | --- |
| Q3.11 | A slowdown is not an incident from the SRE's view; it's an optimization problem | A performance degradation is a kind of incident; calling it "not an incident" skips the engineer's **Priority** decision | Owner chose Claude's option (a): an incident, with **Priority** set by the **On-call engineer** (D13) |
| Q3.9 | An external service failure is downtime, not an incident | Declaration follows user impact | Owner agreed |
| Q3.5 | Cookies for preferences, database for durable data | Cookies aren't persistence | Claude conceded; cross-device refinement added |
| Q3.35 | A database failure means it's not a deployment error | The config change may be what broke the database connection | Owner agreed |
| Q3.37 | No Investigation limit exists yet | Artifact 2 defines one | Corrected against Artifact 2 (D14) |
| Q3.36 | Platform stops and notifies | Continue with remaining sources, then notify | Owner confirmed this was the intent |

## Part 4 — Assumption register (all provisional; owner Siddharth PG)

| ID | Assumption | Validation condition |
| --- | --- | --- |
| P9 | The reference application runs several instances behind a load balancer | Service context confirmed with each **Organization** at onboarding |
| P10 | Config is injected at deploy time and recorded with each deployment, separately from the code | Confirmed with each **Organization** at onboarding |
| P11 | **Organizations'** services pass a trace ID between them (W3C Trace Context or equivalent) | Confirmed at onboarding; observed in **Raw signals** |
| P12 | Telemetry carries a version label, and deployment records include version, time, diff and rollout progress | Confirmed at onboarding |
| P13 | "Failed request" means a 5xx response | Agreed with each **Organization** |
| P14 | Failures in the application leave stack traces in the logs | Observed per **Incident** type |

## Part 5 — Decision log

| # | Decision | Kind | Rationale | Validation evidence |
| --- | --- | --- | --- | --- |
| D13 | A performance degradation, such as 100 ms → 8 s, is an **Incident**; the **On-call engineer** sets its **Priority** | Engineering | Reliability targets cover response time; keeps the **Priority** checkpoint of Artifact 1 | Engineers' **Priority** decisions on such **Incidents** |
| D14 | Notify, pause and escalate are distinct: model outage → **Paused** + notify; contradicted or missing evidence, **Investigation limit** or **Fix** attempts looping without progress → escalate with what was checked, ruled out and missing | Engineering | Consistent with Artifact 1 UC5 and Artifact 2 P3 and Q2.18 | Escalations that engineers can act on without re-investigating |
| D15 | Incidents are declared on user impact, including external failures | Engineering | Artifact 2 R10: every **Incident** is investigated | — |

## Part 6 — Unresolved

| ID | Unknown | Owner | Condition that resolves it |
| --- | --- | --- | --- |
| U8 | Each **Organization's** reliability targets (errors and response time) and declaration criteria | Siddharth PG | Gathered at onboarding |
| U9 | Each **Organization's** escalation policy beyond the **On-call engineer** | Siddharth PG | Gathered at onboarding |
| U10 | How long a model outage may last before a **Paused** **Incident** is escalated | Siddharth PG | Decided in a later layer, from observed provider outages |
