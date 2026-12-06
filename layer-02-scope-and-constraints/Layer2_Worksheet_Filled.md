# Building an AI SRE — Layer 2: Scope and Constraints (filled worksheet)

**Central question:** What are we allowed to build?
**Built from:** Artifact 1 (Product Requirements Document)
**Deliverable:** Artifact 2 — Scope and Constraints Document (`Artifact_2_Scope_and_Constraints_Document.md`)
**Focus for this layer:** Architecture starts with constraints, not technology selection.
**Sources:**
- Solo discussion (`discussions/layer2_solo_discussion.txt`)
- Clarity sessions on Q2.12, Q2.16, G12 and G13
- Grilling rounds 1 and 2 (`discussions/layer2_grilling_round1_answers.txt`, with the round 2 answers in the chat with Claude)

**Owner:** Siddharth PG (solo). **Date:** 2026-12-01.

Every question is recorded with these fields: Frame, Knowns, Unknowns, Assumptions, Decision. Grilling references are given as G1–G15 (round 1) and R1–R14 (round 2).

---

## Part 1 — Method record per question

### A. Environment

**Q2.1 One organization or many?**
- **Frame:** Who does the first version serve?
- **Knowns:**
  - A company has many teams, each owning a part of the product.
  - A production failure can come from any service.
- **Unknowns:** How many **Organizations** there will be.
- **Assumptions:** None.
- **Decision (G1, R2):** An **Organization** is a company. The first version serves several **Organizations**, and covers each one's whole product.

**Q2.2 Which languages?**
- **Frame:** Which codebases can the first version work on?
- **Knowns:** **Organizations** use several languages.
- **Unknowns:** Which languages actual **Organizations** use.
- **Assumptions:** None. This is a choice, not a belief.
- **Decision (G3):** Java, C and Python. A provisional decision based on what the builder can write and test. There is no evidence about **Organizations** behind it.

**Q2.3 Which infrastructure?**
- **Frame:** Which environments must the platform run against?
- **Knowns:**
  - Cloud providers are known and testable by the builder.
  - **Organizations'** private infrastructure is unknown.
- **Unknowns:** What private infrastructure **Organizations** run.
- **Assumptions:** **Organizations** will use widely used cloud providers.
- **Decision (G4, R11):** Cloud infrastructure only, for a builder-side reason: it can be tested before any **Organization** exists. Support for different providers must be modular. An engineering decision, so that an **Organization** on any widely used provider can be served.

**Q2.4 Integration with existing monitoring?**
- **Frame:** Where does the platform get its evidence?
- **Knowns:** **Organizations** already run monitoring systems.
- **Unknowns:**
  - What data each monitoring system captures.
  - Whether it permits reading.
- **Assumptions:** P1 and P2 (see Part 3).
- **Decision:** The platform reads logs, health data and error data from the existing monitoring systems. It does not collect its own.

**Q2.5 Data access and permissions?**
- **Frame:** What must an **Organization** grant?
- **Knowns:** Logs, metrics and traces exist.
- **Unknowns:** What permissions each **Organization** will allow.
- **Assumptions:** **Organizations** will grant the access listed below.
- **Decision (G5, R4):**
  - read access to monitoring data, deployment history and repositories
  - write access to repository files, including code, dependencies and schemas, with the right to delete lines and files
  - access to notify the **On-call engineer**, request approvals and converse through the messaging app
- **Resolved (U3):** the platform writes only to a new, unmerged **Fix branch** in the **Organization's** codebase. The **On-call engineer** approves the **Fix**; engineers merge it.

**Q2.6 Deployment history and source repositories?**
- **Frame:** How does the platform tell whether a recent deployment caused the failure?
- **Knowns:** Deployment history, repositories, logs, metrics and traces all exist.
- **Unknowns:** None raised.
- **Decision:** Deployment history comes from the cloud infrastructure and the monitoring systems. Repositories are reached through the access granted at onboarding. The platform shows the engineer the evidence trail from both.

**Q2.7 Real incidents or synthetic fixtures?**
- **Frame:** What does the platform work and test on?
- **Knowns:** Production incidents contain sensitive information.
- **Unknowns:** None raised.
- **Assumptions:** The platform will have access to production incidents.
- **Decision (G2, R3):** **Real incidents** only. A **Real incident** is a failure that occurred in production, including the builder's own production test deployments. Sensitive data in them is covered by the accepted risk (G8).

### B. Scope

**Q2.8 Command line and HTTP API only?**
- **Decision (G6, R5):** Yes, plus notifications through the **Organization's** messaging app.
  - Notification must work without the model.
  - A dashboard can be added on top later.
  - **Changed 2026-12-06 (D29):** the first version adds a basic **Engineer dashboard** for the **On-call engineer**, with notifications inside it; messaging-app notifications come later.

**Q2.9 Container orchestration now?**
- **Frame:** What operational problem would it solve, and is that problem present in this system?
- **Knowns:** The workload is small at the start.
- **Unknowns:** How the workload will grow.
- **Decision (G7, R7):** Not in the first version. The problem exists in the world but has no evidence in this system yet. The trigger conditions are in Artifact 2, section 2.4.

**Q2.10 Independent services?**
- **Decision:** No. The first version is a single application, because the first workload doesn't justify independent services and the communication between components is not yet understood. It can be split later.

**Q2.11 Train a custom model?**
- **Decision (Q2.11, R1):** No. The first version uses an existing general model, because there is no historic data to train on. A custom model becomes justified by any of these:
  - lower total cost
  - an **Organization** requiring its data to stay inside
  - adapting to an **Organization's** style

**Q2.12 Own GPU infrastructure?**
- **Clarity used:** utilization, fixed versus per-use cost, the break-even point, and control.
- **Decision:** No. Owning hardware is justified by continuous, high workload above the break-even point, which is unknown today. Data control is a requirement about where data stays, not about owning GPUs. A custom model doesn't by itself need owned hardware.

**Q2.13 Multi-tenant requirements?**
- **Decision (R2):** These are first-version scope, because several **Organizations** are served from day one:
  - isolation of each **Organization's** data, context and **Incident records**
  - no influence across **Organizations**
  - traceability per **Organization**
  - capacity managed per **Organization**
  - each **Organization's** security rules followed

**Q2.14 Restrict execution to a disposable environment?**
- **Decision (R14, U3):**
  1. Isolate the affected component.
  2. Build a **Sandbox** around the **Organization's** existing codebase, without copying it. The **Sandbox** recreates what is needed to reproduce the failure, such as a failing external service or dependency.
  3. Reproduce the failure, then build and test the **Fix** there.
  4. The **Fix** lives on an unmerged **Fix branch**, so other engineers do not pick it up. After the **On-call engineer** approves, engineers merge the branch, and the **Sandbox** is thrown away.

  "**Sandbox**" and "disposable environment" are the same thing; **Sandbox** is the term used.

### C. Constraints

**Q2.15 Bounding infrastructure spending?**
- **Decision (R7):** Spend on the first-version baseline only. Extend only on evidence from the platform's own operation. The trigger conditions are in Artifact 2, section 2.4.

**Q2.16 Acceptable model spending per incident?**
- **Clarity used:** the cost drivers, the three possible yardsticks from Layer 1, and the difference between an average and a ceiling.
- **Decision (R12):** Unknown, and provisional. Siddharth PG owns it. It will be set in a later layer, together with each **Organization's** allocation (U1).

**Q2.17 Concurrent incidents?**
- **Decision (G9, R2, R8):** Two per **Organization**, provisional. Further **Incidents** queue, ordered by the platform's proposed **Priority** until the **On-call engineer** verifies it.

**Q2.18 How long may an investigation run?**
- **Decision (G10, R9):**
  - The **Investigation limit** equals the **Human baseline**.
  - The clock stops while the **Incident** waits for a human.
  - An **Incident** with no comparable past uses the general **Human baseline**.
  - At the limit, the **On-call engineer** chooses to continue or stop.

**Q2.19 Model provider unavailable?**
- **Decision (G11):**
  - **Down from the start:** notify the **On-call engineer** immediately.
  - **Down during an Incident:** report honestly that the platform is waiting. At the **Investigation limit**, notify the **On-call engineer** and pause the **Fix** work.
  - Never report progress that isn't happening.

**Q2.20 Fixed requirements versus assumptions?**
- **Decision (G12, the owner's test):** First ask whether something was chosen as a provisional decision.
  - **If yes:** it is provisional and expected to change.
  - **If no:** it is an engineering decision, so ask what assumption it rests on.

  Every engineering decision has an assumption below it. An assumption is about something outside the platform's own design, which the world can prove false.

  Worked examples:

  | Case | Classified as | Rests on |
  | --- | --- | --- |
  | The platform never deploys | Engineering decision | Assumption: the **On-call engineer** verifies the **Fix** |
  | Logs always exist | Assumption (revised after review) | It depends on the **Organization's** monitoring systems, which are outside the platform's design (P1) |
  | Java, C and Python | Provisional decision | — |
  | Two concurrent incidents | Provisional decision | — |

### D. Decisions and assumptions

**Q2.21 Separating a database decision from its assumption?**
- **Decision (G13):**
  - **Data ownership.** The platform owns its **Incident records**. It only reads raw signals from the monitoring systems.
  - **Similar-incident search.** It runs over the **Incident records**, not over raw logs.
  - **Storage choice.** Any storage choice is a decision resting on assumptions about data volume and about search and lookup needs. It must be backed by evidence of those needs before it is made (U2).

**Q2.22 Assumptions that could invalidate the architecture?**
- **Decision (G14, R10):**
  - **Pause an Incident:** a missing or slow human (P4), and an unavailable model (P3).
  - **Break the architecture:** missing logs (P1), and being unable to reproduce the failure in a **Sandbox** (P6).
  - "Breaks the architecture" means the flow can no longer produce a trustworthy **Fix**.
  - The platform investigates every **Incident** first, including external-service failures. It proposes a **Priority** list based on the evidence and the impact of each error, and the **On-call engineer** verifies or changes it.
  - External-service failures don't reach the **Fix** work: the **On-call engineer** gives them no **Priority**, because the platform can't fix them.

**Q2.23 Recording unresolved decisions?**
- **Decision (G15, R13):** Every decision is logged with its rationale, its owner (Siddharth PG) and its validation evidence, which is a measured outcome rather than an opinion. Claude reviews. ChatGPT is not used.

---

## Part 2 — Conversation log

| Questions | Agent | Conversation | Decision reached | Open unknowns and owner | Artifact section |
| --- | --- | --- | --- | --- | --- |
| Q2.1–Q2.23 (first pass) | Solo | `discussions/layer2_solo_discussion.txt` | First answers; Q2.12 and Q2.16 flagged as needing clarity | — | All |
| Q2.12, Q2.16 | C | Claude chat, 2026-12-01 | Clarity given; owner answered | U1 (Siddharth PG) | 2.4 |
| G1–G15 → Q2.1–Q2.23 | C | Claude chat; `discussions/layer2_grilling_round1_answers.txt` | Organization defined; cloud for builder reasons; accepted data risk; queue; investigation limit | — | All |
| G12, G13 | C | Claude chat | Decision-versus-assumption test; platform owns Incident records and reads raw signals | U2 (Siddharth PG) | 2.7 |
| R1–R14 | C | Claude chat, 2026-12-01 | Data control is for later; multi-tenant from day one; writes to the Organization's codebase; Sandbox term; clock pauses | U4 (Siddharth PG) | All |
| Review of G12, R10 and U3 | C | Claude chat, 2026-12-01 | "Logs always exist" is an assumption; every Incident is investigated before Priority; the platform writes only to an unmerged Fix branch, engineers merge after approval, and the Sandbox is built around the existing codebase | — | 2.3, 2.5, 2.7 |
| (all) | G | **Not used, by the owner's decision** | — | — | — |

## Part 3 — Where Claude and ChatGPT disagreed

**Not applicable.** By the owner's decision, Layer 2 was worked with Claude only. This is a deliberate deviation from the worksheet method, recorded here so it is visible to any reviewer.

## Part 4 — Assumption register (all provisional; owner Siddharth PG)

| ID | Assumption | Validation condition |
| --- | --- | --- |
| P1 | Logs always exist: monitoring systems are healthy around the clock and capture all logs, metrics and traces | Confirmed with each **Organization** at onboarding |
| P2 | Raw logs are still within retention when the platform reads them | Retention period confirmed with each **Organization** |
| P3 | The model provider is available | Availability observed in use |
| P4 | An **On-call engineer** is reachable for both checkpoints | Response times observed in use |
| P5 | The messaging app is available for notification | Confirmed with each **Organization** at onboarding |
| P6 | Failures can be reproduced in a **Sandbox** | Observed per **Incident** type |
| P7 | **Organizations** will grant the access listed in Q2.5 | Confirmed with each **Organization** at onboarding |
| P8 | **Organizations** use widely used cloud providers | Observed across actual **Organizations** |
| P5a | In the first version, the **On-call engineer** keeps the **Engineer dashboard** open and watches it (added 2026-12-06, D29) | Observed time from a checkpoint appearing to the engineer acting |

## Part 5 — Decision log

| # | Decision | Kind | Rationale | Validation evidence |
| --- | --- | --- | --- | --- |
| D1 | Serve several **Organizations** from day one | Engineering | The product's coverage | Isolation holds across **Organizations** |
| D2 | Java, C and Python | Provisional | The builder can test them | Languages of actual **Organizations** |
| D3 | Cloud only, modular across providers | Engineering | Testable before any **Organization** exists | **Organizations** on more than one provider served |
| D4 | Read-only from monitoring | Engineering | Monitoring already exists | — |
| D4a | Write only to an unmerged **Fix branch**; engineers merge after approval; **Sandbox** built around the existing codebase, not a copy | Engineering | Copying a large codebase takes too long; Artifact 1 requires approval before merge; other engineers must not pick up unapproved **Fixes** | No platform write outside a **Fix branch**; every merge traced to an approval |
| D5 | **Real incidents** only | Engineering | A **Fix** must work in production | — |
| D6 | Command line, HTTP API and notifications | Engineering | Limited time | Stakeholder need for a dashboard |
| D7 | Single application, no orchestration | Provisional | Small first workload | R7 triggers |
| D8 | General model, no custom training, no own GPUs | Provisional | No data to train on; workload unknown | Cost, data-control and workload triggers |
| D9 | Accept external model handling incident data | Accepted risk | Custom models need evidence first | An **Organization** requires data to stay inside |
| D10 | Two concurrent **Incidents** per **Organization** | Provisional | Starting point | Observed load |
| D11 | **Investigation limit** equals the **Human baseline**; clock pauses for humans; the engineer may extend | Engineering | Layer 1 success measure | Time to resolve versus baseline |
| D12 | Model spending per **Incident** | Unresolved | — | Set in a later layer |
| D31 | (2026-12-06) "No synthetic fixtures" covers **Incidents**, not model responses. Offline tests may use a fake model; **Real incidents** always use the real model | Engineering | Model failures (QR-03, QR-04) cannot be produced on demand; live calls vary and use up the plan's limits | Offline suite covers QR-03 and QR-04; Incidents A–C run live on the test application |
| D29 | (2026-12-06, replaces part of D6) First version adds a basic **Engineer dashboard**; notifications appear in it; messaging-app notifications come later and extend it | Engineering | A raw HTTP API or command line is hard to read for **Priority** and approval decisions; a dashboard can show the commit and evidence clearly | Engineers complete both checkpoints from the dashboard on the reference scenario |
