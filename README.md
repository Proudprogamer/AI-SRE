# AI SRE

An AI-assisted engineering platform that takes a production incident from the first alert to a verified fix, with a human approving every change before it reaches production.

This repository follows the **Building an AI SRE** engineering worksheet: 13 layers, each answering one central question and producing one written artifact. A layer is started only after the artifacts it is built from exist.

## Progress

| Layer | Central question | Artifact | Built from | Status |
| --- | --- | --- | --- | --- |
| 1 | Problem Discovery — What problem are we actually solving? | [Artifact 1: Product Requirements Document](layer-01-problem-discovery/Artifact_1_Product_Requirements_Document.md) | — | Draft complete (team) |
| 2 | Scope and Constraints — What are we allowed to build? | [Artifact 2: Scope and Constraints Document](layer-02-scope-and-constraints/Artifact_2_Scope_and_Constraints_Document.md) | A1 | Draft complete (solo) |
| 3 | SRE Fundamentals — How does an incident actually happen? | [Artifact 3: Incident and Evidence Catalog](layer-03-sre-fundamentals/Artifact_3_Incident_and_Evidence_Catalog.md) | A1, A2 | Draft complete (solo) |
| 4 | Functional and Non-Functional Requirements | [Artifact 4: Requirements Specification](layer-04-requirements/Artifact_4_Requirements_Specification.md) | A1, A2, A3 | Draft complete (solo) |
| 5 | Threat Modeling — What can go wrong? | [Artifact 5: Threat Model](layer-05-threat-modeling/Artifact_5_Threat_Model.md) | A3, A4 | Draft complete (solo) |
| 6 | System Architecture — What components do we need? | [Artifact 6: System Architecture Document](layer-06-system-architecture/Artifact_6_System_Architecture_Document.md) | A4, A5 | Draft complete (solo) |
| 7 | Data, APIs and Events | Artifact 7: Data and Interface Specification | A4, A6 | Next |
| 8 | Distributed Workflows and State Machines | Artifact 8: Workflow Specification | A6, A7 | Not started |
| 9 | Agent Architecture and Engineering Reasoning | Artifact 9: Agent Design Specification | A3, A7, A8 | Not started |
| 10 | Inference Engineering and Knowledge Retrieval | Artifact 10: Inference and Retrieval Specification | A2, A9 | Not started |
| 11 | Patch Generation, Sandboxing, Approval and Execution | Artifact 11: Safe Remediation Specification | A5, A8, A9 | Not started |
| 12 | Reliability, Observability and Evaluation | Artifact 12: Reliability and Evaluation Specification | A3, A4, A10, A11 | Not started |
| 13 | Implementation Planning and Delivery | Artifact 13: Complete Implementation Plan | A1–A12 | Not started |

Layer 1 was worked as a team. From Layer 2 onwards the project continues solo.

## MVP design (built from Layers 1–4)

The MVP design is complete and lives in `.agents/artifacts/ai-sre-mvp/`. It was produced with HumanLayer's RPI skill:

| File | Contents |
| --- | --- |
| `01-request-ai-sre-mvp.md` | MVP scope decisions and open points O1–O5 |
| `02-research-questions-ai-sre-mvp.md` | Research questions |
| `03-research-ai-sre-mvp.md` | Research findings |
| `04-tdd-ai-sre-mvp.md` | System design, decisions 1–12 (approved 2026-12-06) |
| `diagram-system-design.html` | Flowchart of the system design |

The code is built in a separate repository, `ai-sre-mvp`, using Genesis.

Decisions in Layers 1–4 changed or added during the MVP design (2026-12-06):

| ID | Change | Where |
| --- | --- | --- |
| D29 | First version adds a basic **Engineer dashboard**, with notifications inside it; messaging-app notifications come later (new assumption P5a) | Artifact 2 (2.3, 2.5, 2.6), Layer 2 worksheet |
| D30 | Until a monitoring system is connected, the engineer raises **Incidents** (FR-02 now MUST); FR-03, NFR-01 and NFR-04 deferred | Artifact 4, Layer 4 worksheet |
| D31 | "No synthetic fixtures" covers **Incidents**, not model responses; offline tests may use a fake model | Artifact 2 (2.2), Layer 2 worksheet |
| D32 | The MVP checks that the platform works and does not quantify; quantified targets stand for the next version; no **Investigation limit** in the MVP | Artifact 4, Layer 4 worksheet |
| — | Layer 1 assumption owners named (Siddharth PG); "isolated copy" reworded to **Sandbox** | Artifact 1, Layer 1 worksheet |
| — | New terms: **Engineer dashboard**, **Fix approved**, **Fix rejected**, **Mark recovered** | `GLOSSARY.md` |

## Version 2 (from Layer 5)

From Layer 5 the layers design version 2 of the platform. The MVP (`ai-sre-mvp`) is not a constraint; what it already builds is recorded as known. Decisions in earlier layers changed by Layer 5 (2026-12-09):

| ID | Change | Where |
| --- | --- | --- |
| D42 | The **Fix branch** is pushed to the **Organization's** repository only after approval; the platform then opens the pull request | Artifact 2 (2.3), Artifact 4 (FR-13) |
| D53 | Temporal replaces the MVP's database queue for durable workflows; Artifact 4, NFR-02's guarantees now come from Temporal plus idempotent activities | Artifact 6 (ADR-06) |
| ADR-01 | FastAPI replaces the MVP's Flask | Artifact 6 |

## Reference scenario

Every artifact must stay consistent with this scenario:

- An organization operates a Python web application.
- An engineer deploys a new version.
- The deployment changes a configuration value.
- The application starts returning HTTP 500 errors.
- The monitoring system detects the incident.

## Repository layout

```
layer-01-problem-discovery/
  Artifact_1_Product_Requirements_Document.md   the Layer 1 artifact
  Layer1_Worksheet_Filled.md                    method record, conversation log, assumption register
  discussions/                                  source discussions the decisions came from
layer-02-scope-and-constraints/
  Artifact_2_Scope_and_Constraints_Document.md  the Layer 2 artifact
  Layer2_Worksheet_Filled.md                    method record, conversation log, assumption register, decision log
  discussions/                                  solo discussion and grilling answers
layer-03-sre-fundamentals/
  Artifact_3_Incident_and_Evidence_Catalog.md   the Layer 3 artifact
  Layer3_Worksheet_Filled.md                    method record, conversation log, assumption register, decision log
  discussions/                                  solo answers and review responses
layer-04-requirements/
  Artifact_4_Requirements_Specification.md      the Layer 4 artifact
  Layer4_Worksheet_Filled.md                    method record, conversation log, assumption register, decision log
  discussions/                                  solo answers and review responses
layer-05-threat-modeling/
  Artifact_5_Threat_Model.md                    the Layer 5 artifact
  Layer5_Worksheet_Filled.md                    method record, conversation log, assumption register, decision log
  discussions/                                  solo answers and review responses
layer-06-system-architecture/
  Artifact_6_System_Architecture_Document.md    the Layer 6 artifact
  Layer6_Worksheet_Filled.md                    method record, conversation log, assumption register, decision log
  discussions/                                  solo answers and review responses
GLOSSARY.md                                     shared language used by every artifact
```

Each later layer gets its own `layer-NN-<name>/` folder with its artifact and worksheet.

## Method used in every layer

1. **Frame** the question in one sentence.
2. List **knowns**, **unknowns** and **assumptions** (assumptions marked provisional).
3. **Converse** with Claude and ChatGPT separately, and compare their answers.
4. **Resolve** as a decision, and record what stays unknown and who owns it.
5. **Commit** the decision to the conversation log and the artifact.

## Carried forward from Layer 1

These acceptance checks were still open when Layer 1 was closed:

- ~~Owners are not named for the assumptions (A1–A10).~~ Siddharth PG owns them (2026-12-05).
- The separate Claude vs ChatGPT comparison has not been run.
