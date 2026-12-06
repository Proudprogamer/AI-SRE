---
type: research-questions
repos:
  - identifier: Proudprogamer/AI-SRE
    sha: 95b7090b8d55539cace75243d600ba7069ea16e7
flow: tdd
---

# Research Questions: AI SRE MVP (Layers 1–4)

## Key Context Pointers

- The repository holds documents only, no code yet. "Current state" means what Artifacts 1–4 decided, plus how SRE teams and existing tools work today.
- Scope: requirements tagged **M1** in Artifact 4, for one Organization, Python only, on one cloud provider. The platform's work ends at approval (Artifact 1, 1.5); FR-14 and the pull request step in FR-13 are out of scope.
- `GLOSSARY.md` — the shared terms (Priority, Fix, Fix branch, Sandbox, Paused, Cancelled, Recovered)
- `layer-01-problem-discovery/Artifact_1_Product_Requirements_Document.md` — sections 1.3 (journey), 1.5 (boundaries), 1.6 (success)
- `layer-02-scope-and-constraints/Artifact_2_Scope_and_Constraints_Document.md` — 2.1 (access table), 2.3 (Fix branch, Sandbox, concurrency), 2.5 (P1–P6)
- `layer-03-sre-fundamentals/Artifact_3_Incident_and_Evidence_Catalog.md` — Incidents A, B, C
- `layer-04-requirements/Artifact_4_Requirements_Specification.md` — FR-01–FR-16, NFR-01–NFR-12, QR-01–QR-07
- `layer-04-requirements/Layer4_Worksheet_Filled.md` — P15–P20, D16–D28, U11–U20
- `layer-0N-*/discussions/` — transcripts behind each decision
- Worksheet PDF: `AI_SRE_Engineering_Worksheet_1.pdf`

## Questions

### How SREs work

1. In Artifact 3 (sections 3.1, 3.7, 3.10), what steps does an on-call engineer take for Incidents A, B and C, from alert to handover? Which of those steps map to a stage in FR-01, and which have no matching requirement?
2. How do published incident practices (Google SRE book and workbook, PagerDuty and Atlassian incident response guides) declare, triage, investigate and hand over an incident? Where do they place human decisions, compared with the two checkpoints in Artifact 1, section 1.3?

### Incident priority

3. What do Artifact 1 (1.3), Artifact 2 (R10, 2.3 queue), Artifact 3 (3.1, Q3.22), NFR-07 and QR-07 say about how a Priority is proposed from what an Incident shows, verified by the On-call engineer and used to order the queue? Which inputs are named, and how would Incidents A, B and C each score against them?
4. How do incident tools and published practices assign a priority or severity level from the incident itself? Which signals set the level (error rate, users affected, critical path such as login or checkout, duration and trend, complete vs partial outage vs slowness), what levels and definitions do they use, and how do AI incident tools propose a level automatically?

### Evidence and diagnosis

5. For Incident A, which Raw signals does Artifact 3 (3.3–3.6) expect, and which read access and assumptions back them (Artifact 2 access table; P1, P2, P12, P17, P19)? What does a Python web application need to emit (version label on metrics, trace ID in logs, deployment record with config diff) for that evidence to exist?
6. What do FR-05 to FR-09 specify for evidence items, hypotheses, deciding checks, diagnosis and the inconclusive outcome? How do these fields line up with the supporting and contradicting evidence in Artifact 3, sections 3.8 and 3.9?

### How the agent fixes code

7. What do Artifact 2 (2.3), FR-10 and FR-11 specify about the Fix path for a Python codebase: the Fix branch, failing test first, the Sandbox built around the existing codebase rather than a copy, and the three test gates? What stays open (P6, U13)?
8. How do existing open-source coding agents (SWE-agent, OpenHands, Aider) and published AI SRE tools reproduce a failure, edit code, run tests in an isolated environment and hand the change to a human? What loop do they run, and what stops them?

### Human approval

9. What do Artifact 1 (1.2, 1.3, 1.5), FR-12, QR-05, D28, P4, P5 and U18 specify about who may approve, what the reviewer sees, what voids an approval, and how reminders and expiry work? Which messaging app and code host are named, if any?
10. How do common messaging apps and code hosts support an approval tied to one commit (interactive messages, pull request reviews, dismissing a stale review when new commits arrive)?

### Tests for the platform

11. Which M1 requirements in Artifact 4 have a validation method, and which of those methods depend on the builder's production test deployment (P20) because Artifact 2 (2.2) rules out synthetic fixtures? List each fault run named: killed worker, stopped database, planted fake credentials, slowed monitoring adapter, malformed model output, deliberately wrong patch.
12. How do teams test software whose core step is a non-deterministic model call: recorded model responses, live calls, or both? How do they keep such tests repeatable?

### Observability and evaluation

13. What must the platform record and expose about itself for M1 (FR-16 timeline, NFR-04, NFR-11, QR-01 to QR-07), and which of those values are still unmeasured (U11–U20)?
14. How does Artifact 1 (1.6) define success (time to resolve against the Human baseline, Fixes approved without rework, correct restraint), and what count does each rate divide by? How do public evaluations of AI diagnosis and code repair (for example SWE-bench and published AI SRE evaluations) measure diagnosis accuracy, fix success and correct escalation?

### Scope across artifacts

15. Which Artifact 4 requirements are tagged M1, and which of those depend on more than one Organization, on Java or C, on more than one cloud provider, or on work after approval (FR-13's pull request, FR-14)?
