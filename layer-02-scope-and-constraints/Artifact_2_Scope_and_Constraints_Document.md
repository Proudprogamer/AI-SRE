# Artifact 2 — Scope and Constraints Document

**Layer:** 2 — Scope and Constraints
**Built from:** Artifact 1 (Product Requirements Document)
**Supporting record:** `Layer2_Worksheet_Filled.md` (method record, grilling rounds, assumption register, decision log)
**Owner of every decision and assumption:** Siddharth PG (solo from Layer 2)
**Status:** Draft. The conflict with Artifact 1 is resolved (see "Consistency with Artifact 1").

| Section | Questions this section answers | Done |
| --- | --- | --- |
| 2.1 Supported environments | Q2.1, Q2.3, Q2.4, Q2.5, Q2.6, Q2.13 | ☑ |
| 2.2 Supported application types | Q2.2, Q2.7 | ☑ |
| 2.3 Deployment boundaries | Q2.8, Q2.9, Q2.10, Q2.14, Q2.17, Q2.18 | ☑ |
| 2.4 Budget constraints | Q2.11, Q2.12, Q2.15, Q2.16 | ☑ (budget figure unknown) |
| 2.5 Provider assumptions | Q2.4, Q2.11, Q2.19, Q2.22 | ☑ |
| 2.6 Explicit non-goals | Q2.3, Q2.9, Q2.10, Q2.11, Q2.12 | ☑ |
| 2.7 Unresolved dependencies | Q2.16, Q2.20, Q2.21, Q2.22, Q2.23 | ☑ |

Terms in **bold** are defined in `GLOSSARY.md`.

---

## 2.1 Supported environments

**Who the first version serves.** The first version serves several **Organizations** from day one. An **Organization** is a company, made up of many **Teams**, and the platform covers the whole product of each **Organization** it serves, not one **Team**. *(Q2.1)*

**Isolation between Organizations, in scope for the first version** *(Q2.13)*:

- Each **Organization's** data, context and past **Incident records** are kept separate.
- The platform never uses one **Organization's** incidents to inform its work on another's.
- Each **Organization** gets its own traceability: evidence and actions can be traced within that **Organization** alone.
- Capacity is managed per **Organization**, so one **Organization's** heavy incident load does not starve another.
- The platform follows each **Organization's** own security rules.

**Infrastructure.** The first version supports **Organizations** that run on cloud infrastructure. This is a builder-side reason: cloud environments can be set up and tested before any **Organization** uses the platform, while private infrastructure can't be tested until a real **Organization** brings one. Support for different cloud providers must be modular, so that an **Organization** on any widely used cloud provider can be served, and so that an **Organization** that changes provider is not cut off. *(Q2.3, R11)*

**Data access.** The platform reads from the monitoring systems each **Organization** already runs. It does not collect its own logs, metrics or traces. *(Q2.4)*

**Access the Organization grants** *(Q2.5, Q2.6, G5, R4)*:

| Access | Kind | Where |
| --- | --- | --- |
| Logs, metrics and traces | Read | The **Organization's** monitoring systems |
| Deployment history | Read | The **Organization's** cloud infrastructure and monitoring systems |
| Source repositories | Read | The **Organization's** repositories |
| Code, dependency, database-schema and other repository files | Write, including deleting lines and files | A **Fix branch** in the **Organization's** codebase only; never the main line |
| Notifying the **On-call engineer**, requesting approval, and conversation | Send and receive | The **Engineer dashboard** in the first version; the **Organization's** messaging app later (D29) |

## 2.2 Supported application types

**Languages.** The first version supports codebases written in Java, C and Python. This is a provisional choice: the languages the builder can write and test with personally. It is not based on evidence about **Organizations**. The reference scenario, a Python web application, falls inside it. *(Q2.2, G3)*

**Incidents.** The platform works only on **Real incidents**, meaning failures that occurred in a production environment. That includes production deployments the builder runs for testing. Sanitised or synthetic fixtures are not used. *(Q2.7, R3)*

**What "no synthetic fixtures" covers (clarified 2026-12-06, D31).** The rule applies to **Incidents**: every **Incident** the platform is tested on is a **Real incident**. It does not apply to model responses. Offline tests of the platform's own behavior may use a fake model with scripted responses, or responses recorded from earlier runs on **Real incidents**. Whenever the platform works on a **Real incident**, it uses the real model.

## 2.3 Deployment boundaries

**Interfaces.** The first version runs as an HTTP API, a command line, and a basic **Engineer dashboard**: a web interface for the **On-call engineer**. *(Q2.8, G6, R5; changed 2026-12-06, D29)*

- The **Engineer dashboard** is where the engineer sees **Incidents** and their evidence, verifies the **Priority**, reviews the **Fix** and its commit, and approves or rejects it. A raw HTTP API or command line is hard to read for these decisions.
- In the first version, notifications appear in the **Engineer dashboard**, and the engineer is assumed to be watching it (P5a). Notification must still work when the model is unavailable.
- Notifications through the **Organization's** messaging app come later. When added, they extend the **Engineer dashboard** and do not replace it.
- The **Engineer dashboard** starts basic and gains functionality as later layers are built. A dashboard for stakeholders is separate and remains a non-goal (2.6).

**Shape of the platform.** The first version is a single application. It is not split into independent services, and container orchestration is not used. *(Q2.9, Q2.10)*

**Where fixes are executed.** All fix execution and testing happen in a **Sandbox**. A **Sandbox** is built around the **Organization's** existing codebase; it is not a copy of the codebase. It recreates what is needed to reproduce the failure, such as a failing external service or a failing dependency, and the **Fix** is tested there. The **Sandbox** is thrown away after the **Fix** is approved. *(Q2.14, R14, U3)*

**Concurrency.** Each **Organization** may have at most two **Incidents** under active investigation at once. This number is provisional. Further **Incidents** wait in a queue, ordered by the platform's proposed **Priority** until the **On-call engineer** verifies it. *(Q2.17, G9, R2, R8)*

**Investigation limit.** The **Investigation limit** is set at the **Human baseline**. The clock stops while the **Incident** is **Paused** waiting for a human. When an **Incident** has no comparable past, the **Human baseline** of past **Incidents** in general is used. When the limit is reached, the **On-call engineer** chooses whether the platform continues or stops. *(Q2.18, G10, R9)*

**Consistency with Artifact 1 — decided 2026-12-01.** The platform writes to the **Organization's** codebase, but only on a **Fix branch**.

- **Before approval:**
  - The platform creates a new **Fix branch** in the **Organization's** codebase and writes the **Fix** there.
  - The **Fix** is tested in a **Sandbox** built around that codebase. The codebase is not copied, because copying a large codebase takes too long.
  - The **Fix branch** is not merged, so other engineers do not pick up the unapproved **Fix**.
  - *(Changed 2026-12-09, Layer 5, D42.)* Before approval the **Fix** is built and committed only in the platform's local worktree. The **Fix branch** is pushed to the **Organization's** codebase only after the **On-call engineer** approves, so nothing unreviewed leaves the platform.
- **Production:** the development codebase is not production, so building and testing a **Fix** never touches production.
- **Approval and merge:** the **On-call engineer** approves the **Fix**. Engineers, not the platform, merge the **Fix branch**. Deployment remains a human action.

This matches Artifact 1's rules: the platform never deploys, and no **Fix** is merged without approval.

## 2.4 Budget constraints

**Infrastructure spending.** Spending is bounded to the baseline the first version needs. Capacity is extended only when evidence in the platform's own operation shows a need. *(Q2.15)* The trigger conditions you named:

- **Incidents** rise sharply across **Organizations**
- the number of **Organizations** grows
- context or resource management starts to fail
- fix quality drops, with more rejected **Fixes** or more hallucinated answers

*(R7)*

**Model choice.** The first version uses an existing general model from a provider, not a custom-trained model. A custom model becomes justified if one of these conditions holds *(Q2.11)*:

- it would cost less, including training and use
- an **Organization** requires its data to stay inside
- adapting to an **Organization's** own code style and error patterns is needed

There is no historic data at the start to train on.

**GPU infrastructure.** The first version does not run its own GPUs. Owning hardware becomes justified when workload is continuous and high enough to pass the break-even point against paying per use. Today that point is unknown. Data control is a requirement about where data stays, not about owning GPUs. *(Q2.12)*

**Model spending per Incident.** Unknown, and provisional. It will be set in a later layer, together with what each **Organization** chooses to allocate. *(Q2.16, R12)*

## 2.5 Provider assumptions

All assumptions are provisional, owned by Siddharth PG.

| ID | Assumption | If false | Validation condition |
| --- | --- | --- | --- |
| P1 | Logs always exist: the **Organization's** monitoring systems are healthy around the clock and capture all logs, metrics and traces | Breaks the architecture: no trustworthy starting point for investigation | Confirmed with each **Organization** at onboarding |
| P2 | Raw logs for an **Incident** are still within the monitoring system's retention period when the platform reads them | Evidence is missing for that **Incident** | Retention period confirmed with each **Organization** |
| P3 | The model provider is available | Pauses the **Incident**; see the behaviour below | Provider availability observed in use |
| P4 | An **On-call engineer** is reachable for both checkpoints | Pauses the **Incident** | **On-call engineer** response times observed in use |
| P5 | The **Organization's** messaging app is available for notification *(applies once messaging-app notifications are added; D29)* | The **On-call engineer** is not reached | Confirmed with each **Organization** at onboarding |
| P5a | In the first version, the **On-call engineer** keeps the **Engineer dashboard** open and watches it for new **Incidents** and checkpoints | The **On-call engineer** is not reached; the **Incident** waits | Observed time from a checkpoint appearing to the engineer acting on it |
| P6 | The failure can be reproduced in a **Sandbox** | Breaks the architecture: no **Fix** can be proven | Observed per **Incident** type |

**When the model provider is unavailable** *(Q2.19, G11)*:

- **Down at the start of an Incident:** the platform notifies the **On-call engineer** immediately, and the engineer takes over.
- **Down during an Incident:**
  - The platform reports honestly that it is waiting for the provider. It never reports progress it isn't making.
  - If the **Investigation limit** is reached while it waits, the platform notifies the **On-call engineer** and pauses the **Fix** work.

**Pause or break** *(Q2.22, G14, R10)*:

| Effect | Covers | Meaning |
| --- | --- | --- |
| Pauses an **Incident** | P3, P4 | The flow waits and resumes |
| Breaks the architecture | P1, P6 | The flow can no longer produce a trustworthy **Fix** |

**Every Incident is investigated first** *(R10)*. The platform investigates every **Incident**, including failures in external services. It proposes a **Priority** list based on the evidence it gathered and the impact of each error. The **On-call engineer** verifies or changes that list. Failures the platform cannot fix, such as an external service being down, are given no **Priority** by the **On-call engineer**, so they never reach the **Fix** work.

**Accepted risk (G8, R1).** In the first version, **Real incident** data is sent to an external model provider. Siddharth PG owns this risk. "Data stays inside the **Organization**" is a later requirement. It starts to apply when an **Organization** requires it.

## 2.6 Explicit non-goals

- Private or on-premises infrastructure, in the first version.
- Container orchestration, or splitting the platform into independent services, in the first version.
- Training a custom model, in the first version.
- Running the platform's own GPUs, in the first version.
- Keeping **Organization** data away from external model providers, in the first version (accepted risk).
- Languages other than Java, C and Python, in the first version.
- A stakeholder dashboard, in the first version. *(The **Engineer dashboard** is in the first version; D29.)*
- Notifications through the **Organization's** messaging app, in the first version (D29).
- Sanitised or synthetic incident fixtures.

## 2.7 Unresolved dependencies

| ID | Dependency | Owner | Condition that resolves it |
| --- | --- | --- | --- |
| U1 | Model spending per **Incident** | Siddharth PG | Set in a later layer, together with each **Organization's** allocation |
| U2 | Storage choice for the platform's **Incident records** | Siddharth PG | Decided only with evidence of the data's volume and its search and lookup needs (Q2.21) |
| U3 | ~~Write-access boundary versus Artifact 1 approval~~ **Resolved 2026-12-01:** the platform writes only to an unmerged **Fix branch**; engineers merge after approval (see 2.3) | Siddharth PG | — |
| U4 | When "data stays inside" becomes a requirement | Siddharth PG | An **Organization** requires it |
| U5 | When to move beyond a single application, or add orchestration or owned GPUs | Siddharth PG | The R7 trigger conditions are observed |
| U6 | Concurrency limit of two per **Organization** | Siddharth PG | Observed incident load per **Organization** |
| U7 | Supported languages | Siddharth PG | The languages used by actual **Organizations** |

**How decisions are told apart from assumptions (Q2.20, G12).** A decision is either:

- an **engineering decision**, made by design (for example: the platform never deploys), which always rests on at least one assumption that has to be named; or
- a **provisional decision**, chosen for now and expected to change (for example: three languages, or two concurrent incidents).

An assumption is a belief about something outside the platform's own design that a decision rests on, which the world can prove false (for example: logs always exist, because the **Organization's** monitoring systems are healthy and capture everything).

**How decisions are recorded (Q2.23).** Every decision is recorded with:

- its rationale
- its owner, Siddharth PG
- the evidence that would validate it, as a measured outcome rather than an opinion

The log is in `Layer2_Worksheet_Filled.md`.

---

## Acceptance checks

- [x] Every required section is present and complete.
- [x] Every section lists the questions it answers, and every question in this layer is answered by at least one section.
- [x] Every assumption is marked provisional and has a named owner and a validation condition.
- [ ] Every disagreement between Claude and ChatGPT that affected a decision is recorded. *(By the owner's decision, Layer 2 used Claude only. ChatGPT was not consulted, so there are no disagreements to record. This is a deviation from the worksheet method.)*
- [x] The artifact is consistent with Artifact 1; any conflict is recorded as an explicit decision. *(U3 decided 2026-12-01; see 2.3.)*
- [x] The artifact was produced with a coding agent and saved in the project repository.

Reviewed by: Claude (AI reviewer, at the owner's choice) Date: 2026-12-01
