# Artifact 3 — Incident and Evidence Catalog

**Layer:** 3 — SRE Fundamentals
**Built from:** Artifact 1 (Product Requirements Document), Artifact 2 (Scope and Constraints Document)
**Supporting record:** `Layer3_Worksheet_Filled.md` (method record, conversation log, assumption register, decision log)
**Owner of every decision and assumption:** Siddharth PG (solo)
**Status:** Draft, 2026-12-02. Describes how software fails and how engineers investigate it. The platform is not designed here.

| Section | Questions this section answers | Done |
| --- | --- | --- |
| 3.1 Initial alert | Q3.9, Q3.10, Q3.11, Q3.22 | ☑ |
| 3.2 Service context | Q3.1, Q3.2, Q3.3, Q3.4, Q3.5, Q3.31, Q3.32 | ☑ |
| 3.3 Logs | Q3.3, Q3.17, Q3.20 | ☑ |
| 3.4 Metrics | Q3.18, Q3.21, Q3.22, Q3.23, Q3.24, Q3.25, Q3.28, Q3.29 | ☑ |
| 3.5 Traces | Q3.19, Q3.30 | ☑ |
| 3.6 Deployment changes | Q3.6, Q3.7, Q3.14, Q3.26 | ☑ |
| 3.7 Expected root cause | Q3.7, Q3.8, Q3.12, Q3.33 | ☑ |
| 3.8 Supporting evidence | Q3.27, Q3.33, Q3.34 | ☑ |
| 3.9 Contradicting evidence | Q3.27, Q3.35 | ☑ |
| 3.10 Expected escalation behavior | Q3.13, Q3.15, Q3.16, Q3.36, Q3.37 | ☑ |

Terms in **bold** are defined in `GLOSSARY.md`. Where engineers' practice speaks of "severity", this catalog uses it as the input to the proposed **Priority**.

---

## The three incidents

| | Incident A — Configuration regression | Incident B — Code regression | Incident C — Insufficient evidence |
| --- | --- | --- | --- |
| What happens | A deployment changes a configuration value; the application returns HTTP 500 | A deployment introduces a code defect; previously working functionality fails | The application fails; telemetry is incomplete and does not identify a cause |
| Relation to the reference scenario | It *is* the reference scenario | Same application and deployment path, different kind of change | Same application; assumption P1 (logs always exist) is false for this **Incident** |

All three take place in the reference application: a Python web application with several instances behind a load balancer (P9), reading config injected at deploy time (P10).

---

## 3.1 Initial alert

**How incidents are declared (Q3.9).** Teams declare an incident on **user impact**, not on where the cause lies. A failing external service is still an incident. The conditions are a breach of a reliability target, a share of users affected, a critical path such as login or checkout failing, the problem lasting beyond a threshold, or coordination across people being needed. Each **Organization's** own targets and thresholds are unknown (U8).

**Kinds of incident (Q3.10, Q3.11):**

| Kind | Meaning |
| --- | --- |
| Complete outage | Every request fails |
| Partial outage | A fraction of requests fails, usually following a pattern by endpoint, region, instance, version or user group |
| Performance degradation | The service answers but slowly, such as 100 ms → 8 s. Still an **Incident** (D13) |

**What sets its severity (Q3.22).** Error rate as failures ÷ total requests; the absolute number of users affected; which endpoints fail; how long it has lasted and whether it is still rising; how fast the error budget is being used. These feed the proposed **Priority**, which the **On-call engineer** decides (Artifact 1, 1.3).

| Incident | Expected alert |
| --- | --- |
| A | The 5xx error rate steps up right after the deployment. During a rolling deploy it rises with the share of instances on the new config, then becomes a near-complete outage on the endpoints that read the changed value |
| B | Errors or failed functional checks on the affected endpoint(s) only; other endpoints are healthy. A partial outage |
| C | An alert fires, from an error-rate threshold, a failed health check or user reports, but it carries little context, and the logs or traces needed to explain it are missing |

## 3.2 Service context

**The request's journey (Q3.1).** Each hop fails differently and leaves different evidence.

| Hop | What it does | Typical failure | Evidence |
| --- | --- | --- | --- |
| DNS | Turns the name into an address | Lookup fails | Nothing in the app's logs; client errors |
| TLS | Encrypts the connection | Expired certificate | Handshake errors at the gateway |
| CDN | Serves static files from near the user | Files fail to load → blank screen | Browser script errors; CDN errors |
| Gateway / load balancer | Public entry point; terminates TLS; routes to a healthy instance (Q3.4) | No healthy backend | 502/503/504 at the gateway |
| App server | Routing → middleware → authentication → validation → business logic (Q3.3) | Unhandled exception | 500 plus a stack trace |
| Database | Durable data through a connection pool (Q3.5) | Connection refused, timeout, pool exhausted | Connection errors in the app's logs; database metrics |
| Browser | Renders the page and runs its scripts | Script error → blank screen | Client-side errors only |

When the app's logs show nothing, the request never reached the app, so the failure lies before it. That is not necessarily in the client.

**Under load (Q3.2)**, the components accept and route connections, authenticate and validate, run the logic, use a connection pool, handle concurrency with workers and queue the excess, set timeouts, push back on excess load, retry only safe operations with backoff, and record telemetry.

**The error path (Q3.3).** 4xx means the client sent something wrong (401 not authenticated, 403 not allowed, 400 or 422 invalid input). 5xx means the server failed. An unhandled exception becomes a 500 through the exception handler, which logs the stack trace.

**The interface (Q3.4).** The application's API layer defines the interface; the gateway or load balancer exposes it to outside clients.

**Evidence sources (Q3.31, Q3.32).** Evidence lives in the **Organization's** monitoring systems, error tracker, deployment history and repository, all of it **Raw signals** the platform reads and does not own. Each tool is reached through its own adapter, behind one common interface and one shared data model. An external error tracker is read through its own interface with a read-only token, with webhooks for new issues, duplicates removed, and issues linked to the **Incident**.

| Incident | Service context that matters |
| --- | --- |
| A | Where and when the changed config value is read (at startup or per request), and which endpoints depend on it |
| B | Which code path serves the failing functionality, and its dependencies |
| C | Which of the sources above are available for this **Incident** and which are missing |

## 3.3 Logs

**What each event records (Q3.17).** Timestamp and severity level; service, version and environment; trace or request ID; endpoint, status and response time; error type, message and stack trace; host or instance. Never secrets or personal data.

**Limits of logs (Q3.20).** Logs are individual events, not totals. Counting from them is slow, sampling and retention gaps make the counts unreliable, and they mix requests with noise. Frequency questions go to metrics (3.4).

| Incident | Expected log evidence |
| --- | --- |
| A | Stack traces at the point the config value is read or used, such as a missing key, an invalid value, or a connection to a wrong target. They appear only on instances labelled with the new version and begin at the deployment |
| B | Stack traces inside the changed code path, such as a `TypeError` or `AttributeError`, only on requests to the affected functionality and only on the new version |
| C | Logs missing, sampled, past retention (P2) or unstructured; errors without stack traces or trace IDs |

## 3.4 Metrics

**Measurements the application exposes:**
- **Requests (Q3.18):** counters labelled by status code, endpoint and version. Error rate = failed ÷ total; failed means 5xx (P13).
- **Response time (Q3.21):** a duration histogram per endpoint, reported as p50, p95 and p99, plus the time each dependency call takes.
- **CPU (Q3.23):** utilization per instance, throttling against limits, load average and run-queue length, and how full the worker pools are (the USE method).
- **Memory (Q3.24):** heap and resident memory over time (steady growth suggests a leak; a sawtooth is normal), garbage collection activity, out-of-memory kills, restart counts, and usage against the limit.
- **Background jobs (Q3.25):** queue depth, the arrival rate against the completion rate, the age of the oldest job, job duration, failures and retries, the dead-letter queue, and worker utilization.

**The metrics system (Q3.28)** collects, stores labelled time series, aggregates and reduces detail over time, answers queries, evaluates alert rules, keeps label combinations under control, and stays reliable during incidents.

**The dashboard (Q3.29)** shows latency, traffic, errors and saturation per service; the health of each dependency; time-range selection and comparison; drill-down by service, endpoint and instance; deployment markers; links to logs and traces; and alert status.

| Incident | Expected metric evidence |
| --- | --- |
| A | The 5xx rate steps up at the deployment marker. Split by version, only the new version fails. Response time may drop, because failures are fast. CPU, memory and queues are normal |
| B | Errors rise on the affected endpoint(s) only, on the new version only; other endpoints are unchanged |
| C | The symptom is visible (error rate up), but labels needed to slice it, such as version or instance, are absent, or the metrics have gaps |

## 3.5 Traces

**Reconstructing a journey (Q3.19).** A trace ID is passed in request headers to every service; each service records a span linked to its parent; the same ID appears in the log lines. An error in the final service may have been caused by output from an earlier one. Replaying the request is not reliable, since intermittent failures may not recur.

**Standards (Q3.30).** OpenTelemetry for instrumentation and data formats; W3C Trace Context (`traceparent`) to carry the trace ID (P11).

| Incident | Expected trace evidence |
| --- | --- |
| A | The error is in the application's span where the config value is used; downstream spans are missing, or show a connection to the wrong target |
| B | The error span is in the changed function; upstream and downstream spans are healthy |
| C | Traces broken (the trace ID was not passed on), sampled out, or absent |

## 3.6 Deployment changes

**Deployment sequence (Q3.6).** Build a versioned artifact → test → store → deploy to staging → inject config and secrets → run migrations → roll out (rolling, blue/green or canary) → pass health and readiness checks → shift traffic and drain the old instances → monitor and write the deployment record.

**Deployment information for correlation (Q3.26).** Version and commit SHA, who deployed, start and end times, the code diff, config changes, dependency changes, infrastructure changes, migrations, feature flags toggled, and rollout progress. Telemetry carries the version label (P12).

**Configuration versus code (Q3.7).** Keep the artifact the same, compare config between the last good deployment and the current one, and revert only the config. If the failure stops, config caused it.

**Returning to a working version (Q3.14).** Redeploy the previous artifact, revert and redeploy, abort a canary, or switch blue/green back. Migrations may not be reversible. Rolling back code may not roll back config stored separately.

| Incident | Expected deployment evidence |
| --- | --- |
| A | A recent deployment whose record shows a config change. The artifact may be unchanged. Errors follow the rollout |
| B | A recent deployment with a code or dependency diff that touches the failing path; config unchanged |
| C | The deployment record may be missing or incomplete, or there may be no recent deployment |

## 3.7 Expected root cause

**How engineers get there (Q3.12, Q3.8).** Build a timeline and the reach of the damage; check for matching past incidents and reuse a past fix only after verifying the same cause; form several hypotheses, starting with the latest change; look for evidence that disproves each; compare healthy with unhealthy, and before with after. To isolate: last good and first bad version → compare code, config, dependencies, schema and infrastructure → bisect → reproduce in a test. Check where new code meets old.

| Incident | Expected root cause | How it is proven |
| --- | --- | --- |
| A | The changed config value is wrong, missing or invalid; the application reads it, raises an exception, and returns 500 | Same artifact with the old config value: the failure stops (Q3.7) |
| B | A defect in the changed code, or in how it meets existing code or an upgraded dependency | Bisecting finds the change; a test reproduces the failure and passes once the change is reverted |
| C | Not established | The expected outcome is escalation (3.10), not a diagnosis |

## 3.8 Supporting evidence

**For a deployment hypothesis (Q3.34, Q3.27):**
- errors begin at the deployment, only on new-version instances, and grow with rollout progress
- the old version is unaffected
- stack traces land in the changed code or config
- reverting the change in a **Sandbox** stops the failure
- no other change at the same time; dependencies healthy
- a mechanism that explains the failure

Timing alone is never sufficient.

| Incident | Evidence collected before a diagnosis (Q3.33) |
| --- | --- |
| A | Config diff (secret values masked); stack trace at the config read; errors on every new-config instance; dependency health |
| B | Code and dependency diff; failures limited to the affected functionality; stack trace into the changed code; **Sandbox** test result |
| C | Everything available is collected first, with a list of what is missing and which other sources were tried |

## 3.9 Contradicting evidence

**What else could coincide with a deployment (Q3.27).** A traffic spike, a dependency outage, an expiring certificate, a scheduled job, or another **Team's** deployment.

**The database case (Q3.35).** A database connection failure right after a deployment does not by itself contradict the deployment hypothesis, because the config change may be what broke the connection. It contradicts the hypothesis only if:
- it also occurs on old-version instances, or
- it started before the deployment, or
- services that were not deployed fail the same way, or
- the database's own metrics show it down independently.

Database failures also surface as 500s, so the status code alone doesn't separate the cases.

| Incident | Observations that would contradict the expected cause |
| --- | --- |
| A | The config diff is empty; errors also on the old version or before the deployment; services without the change fail too; restoring the old config value doesn't stop the failure |
| B | The failing path is not touched by the diff and no dependency changed; errors also on the old version; reverting in a **Sandbox** doesn't stop the failure |
| C | Every hypothesis formed is contradicted by the evidence available, or none can be tested; both lead to escalation |

## 3.10 Expected escalation behavior

**How engineers run an incident (Q3.15).** Detect → triage and declare → assign an incident commander → investigate → mitigate → resolve → monitor recovery → close → postmortem. Each transition is timestamped, with the owner and **Priority** changes; each change keeps the evidence, the fix, the approver and the health after it.

**Restoring service (Q3.13).** Mitigation first: roll back or revert the config, turn off a feature flag, restart, scale, fail over, or shed load. Then the permanent fix. Mitigation and rollback stay with engineers; the platform never deploys or rolls back (Artifact 1, 1.5 and 1.7).

**Handing over (Q3.16).** Escalation on explicit criteria (a time limit, the **Priority**, a missing skill or ownership); a defined path (peer → senior engineer or manager → owning **Team**); one owner at all times; an acknowledged handoff carrying a summary, what was tried and the current hypotheses. The policy beyond the **On-call engineer** is per **Organization** (U9).

**Notify, pause, escalate (Q3.36, Q3.37, D14):**

| Situation | What happens | Name |
| --- | --- | --- |
| Model provider down | The **Incident** waits and resumes; the **On-call engineer** is told | **Paused** + notify (Artifact 2, P3) |
| Monitoring provider down mid-investigation | Keep what was gathered, retry, continue with the remaining sources, mark the evidence incomplete, notify; an **Architecture break** if no trustworthy **Fix** can follow | Notify; escalate on break (P1) |
| Every hypothesis contradicted, or evidence ran out | Stop investigating; hand over what was checked, ruled out and missing | Escalate (Artifact 1, UC5) |
| **Investigation limit** reached | The engineer decides whether to continue or stop | Escalate for a decision (Artifact 2, Q2.18) |
| **Fix** attempts loop without progress | Stop; hand over | Escalate |
| Model down for a long time | A pause becomes an escalation after a duration not yet set | Open (U10) |

| Incident | Expected escalation behavior |
| --- | --- |
| A | No evidence escalation expected. Normal flow: **Priority** checkpoint → **Fix** (correct the config value) on a **Fix branch**, tested in a **Sandbox** → approval → engineers merge and deploy. Any interim config revert or rollback is the **On-call engineer's** call |
| B | Same normal flow. Escalate if bisecting cannot isolate the change, or if **Fix** attempts loop without progress |
| C | Escalate: stop before any **Fix**; hand over the available evidence, the hypotheses and what was ruled out, and the list of missing evidence |

---

## Consistency with Artifacts 1 and 2

| Point | How this artifact stays consistent |
| --- | --- |
| Rollback and mitigation | Described as engineers' practice (Q3.13, Q3.14); the platform still never deploys or rolls back (A1 1.5, 1.7) |
| Performance degradation is an **Incident** (D13) | Keeps the **Priority** checkpoint: the **On-call engineer** decides (A1 1.3) |
| External failures are incidents (D15) | Matches "every **Incident** is investigated first" (A2 R10) |
| **Investigation limit** | Taken from A2 Q2.18, not redefined (Q3.37) |
| Model outage | **Paused** + notify, as in A2 P3 |
| Incident C | The case where P1 is false; an **Architecture break** (A2 2.5), matching A1 UC5 |
| Adapters for tools (Q3.32) | Matches A2's modular approach and reading **Raw signals** without owning them |
| **Sandbox** revert as evidence (Q3.34) | Uses the **Sandbox** of A2 2.3; nothing touches production |

No conflicts with Artifacts 1 or 2 remain open.

## Assumptions (provisional, owner Siddharth PG)

P9–P14 are listed with validation conditions in `Layer3_Worksheet_Filled.md`, Part 4. Open unknowns U8–U10 are in Part 6.

---

## Acceptance checks

- [x] Every required section is present and complete, for each of the three incidents.
- [x] Every section lists the questions it answers, and every question in this layer (Q3.1–Q3.37) is answered by at least one section.
- [x] Every assumption is marked provisional and has a named owner and a validation condition.
- [ ] Every disagreement between Claude and ChatGPT that affected a decision is recorded. *(By the owner's decision, Layer 3 used Claude only, as in Layer 2. Disagreements between the owner and Claude are recorded in the worksheet, Part 3.)*
- [x] The artifact is consistent with Artifacts 1 and 2; any conflict is recorded as an explicit decision.
- [x] The artifact was produced with a coding agent and saved in the project repository.

Reviewed by: Claude (AI reviewer, at the owner's choice) Date: 2026-12-02
