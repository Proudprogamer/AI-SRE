---
type: request
repos:
  - identifier: Proudprogamer/AI-SRE
    sha: 95b7090b8d55539cace75243d600ba7069ea16e7
---

# Original Request: AI SRE MVP from Layers 1–4

Build the MVP of the AI SRE using only what Layers 1–4 decided. Follow a ladder approach: build the smallest working version now, then add one layer at a time on top of it. Do not overengineer. Anything Layers 1–4 did not decide stays out of the MVP, except the minimum the MVP needs in order to run.

Research should cover:

- how SREs work in general
- how an agent fixes code
- observability and evaluation standards
- how tests are written for the platform
- how human approvals are taken
- incident priority

## Desired result

The M1 demo from Artifact 4, cut to the MVP scope below: the reference scenario (Incident A) runs end to end, from alert to an approved Fix, with the two human checkpoints from Artifact 1, section 1.3.

## MVP scope (decided 2026-12-05 by Siddharth PG)

| Item | What Layers 1–4 say | MVP decision |
| --- | --- | --- |
| Organizations | A2 2.1: several from day one | One Organization. Several Organizations and isolation between them come after the MVP |
| Languages | A2 2.2: Java, C, Python | Python only. Java and C come after the MVP |
| Cloud | A2 2.1: modular across providers | One cloud provider. Other providers come after the MVP |
| Requirements | A4 FR, NFR, QR | Only those tagged M1. NFR-01 uptime, NFR-09, NFR-10, cross-Organization fairness and the global cap are M2 |
| Platform's last step | A1 1.5: the platform's work ends at approval; A4 FR-13 and FR-14 add a pull request and a recovery watch | The platform's work ends at approval (A1 1.5). Approve → **Fix approved**; reject → **Fix rejected**, and the engineer takes over. Afterwards the engineer clicks **Mark recovered** in the dashboard; the platform records the time but does not verify it |
| Priority scale | No artifact defines levels | The platform proposes a Priority from what the Incident shows; the On-call engineer verifies it. Research covers how levels are assigned |
| Interface and notification | A2 2.3 (changed 2026-12-06, D29) | A basic Engineer dashboard (web) for the On-call engineer; notifications appear in it, and the engineer is assumed to be watching it (P5a). Slack or another messaging app comes later and extends the dashboard |
| Incident intake | A4 FR-01, FR-03 assume monitoring alerts | The engineer raises Incidents from the dashboard (FR-02, now MUST); no monitoring system (D30). A Flask test application on Render stands in for a client |
| Success | A1 1.6 success measures; A4 quantified targets | **Limitation (D32):** the MVP only checks that the platform works, per Incident, against Artifact 3's expected outcomes. No baselines, rates or targets are measured; Layers 1–4's quantified decisions still stand and are measured in the next version. No Investigation limit in the MVP; hard ceilings and cancellation apply |
| Owner of every assumption | Layer 1 owners left blank | Siddharth PG owns every assumption, Layer 1 included |
| Claude vs ChatGPT comparison | Skipped in every layer | Accepted as is |

## Open points after the MVP

| ID | Point | Owner | When |
| --- | --- | --- | --- |
| O2 | Push notifications through a messaging app such as Slack, extending the Engineer dashboard | Siddharth PG | After the MVP |
| O3 | Alerts from a monitoring system: FR-03 (duplicates), NFR-01 (webhook retries, polling), NFR-04 (acknowledgement from the alert's timestamp). Until then, Incidents are raised by the engineer from the dashboard (D30) | Siddharth PG | When a monitoring system is connected |
| O4 | How the AI SRE sees a configuration change (environment values are not in git; Incident A). Direction: reproduce in the Sandbox by varying development config values until the production error signature matches; resolve what the Fix holds when the real fix is a production environment value | Siddharth PG | While testing the MVP's incidents |
| O5 | How the platform reaches a model in production (the Claude Agent SDK on the Pro plan is for the MVP only; options such as other model APIs or a workflow engine are undecided) | Siddharth PG | Before the platform serves an outside Organization |
| O1 | Extend the platform past approval with FR-14 (recovery watch on the deployed Fix version) and the pull request step in FR-13 | Siddharth PG | After the MVP |

## Source Pointers

- Worksheet: `AI_SRE_Engineering_Worksheet_1.pdf` (13 layers; this MVP uses Layers 1–4)
- `README.md`, `GLOSSARY.md`
- `layer-01-problem-discovery/Artifact_1_Product_Requirements_Document.md`
- `layer-02-scope-and-constraints/Artifact_2_Scope_and_Constraints_Document.md`
- `layer-03-sre-fundamentals/Artifact_3_Incident_and_Evidence_Catalog.md`
- `layer-04-requirements/Artifact_4_Requirements_Specification.md`
- `layer-0N-*/LayerN_Worksheet_Filled.md` (assumptions, decision logs, unknowns)
- `layer-0N-*/discussions/` (source transcripts)
- RPI skill: https://github.com/humanlayer/skills (`plugins/rpi`)
