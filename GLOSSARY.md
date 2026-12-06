# AI SRE

The shared language for the AI SRE platform: the people, the things they act on, and the states an incident moves through. Terms come from decisions recorded in Layers 1 to 4.

## People and organizations

**Organization**:
A company that uses the platform. One **Organization** contains many **Teams**, and the platform serves several **Organizations**.
_Avoid_: client, customer team, tenant (except when talking about isolation between **Organizations**)

**Team**:
A group of engineers inside an **Organization** that owns one part of the product.
_Avoid_: organization, engineering organization

**On-call engineer**:
The engineer of an **Organization** who, at a given time, receives **Incidents**, verifies their **Priority** and approves or rejects **Fixes**.
_Avoid_: owner, service owner, repository head, "the team"

## Incidents

**Incident**:
A failure in an **Organization's** production that the platform investigates.
_Avoid_: alert, bug, error (an alert is what announces an **Incident**)

**Real incident**:
An **Incident** that occurred in a production environment, including a builder's own production test deployment.
_Avoid_: live incident, synthetic incident, fixture

**Incident record**:
The platform's own record of one **Incident**: its evidence, hypotheses, actions, tests and human decisions. The platform owns it; similar past **Incidents** are found among **Incident records**.
_Avoid_: incident log, history

**Raw signals**:
The logs, metrics and traces held by an **Organization's** monitoring systems. The platform reads them and does not own them.
_Avoid_: telemetry data, logs (when the record is meant)

**Performance degradation**:
An **Incident** in which the service still answers but too slowly for its users, such as response time rising from 100 ms to 8 seconds. It is still an **Incident**, and its **Priority** is decided like any other (Layer 3, D13).
_Avoid_: optimization problem, "not an incident"

**Partial outage**:
An **Incident** in which a fraction of requests fails while the rest succeed, as opposed to a complete outage, in which every request fails.
_Avoid_: degraded mode (when failures are meant)

**Priority**:
The urgency of an **Incident**, proposed by the platform and decided by the **On-call engineer**. Deciding that an alert is noise is part of deciding **Priority**.
_Avoid_: severity, criticality

**Fix**:
A change built and tested by the platform outside production, waiting for the **On-call engineer's** approval.
_Avoid_: patch, repair, solution

**Fix branch**:
A separate branch in an **Organization's** codebase, created by the platform, that holds one unapproved **Fix**. It is not merged until the **On-call engineer** approves, and engineers, not the platform, merge it.
_Avoid_: patch branch, working copy

**Engineer dashboard**:
The web interface where the **On-call engineer** sees **Incidents**, verifies **Priority**, reviews a **Fix** and approves or rejects it. In the first version it also carries notifications (Artifact 2, D29).
_Avoid_: stakeholder dashboard, UI, frontend (when this interface is meant)

**Sandbox**:
An environment built around an **Organization's** existing codebase, not a copy of it, that recreates what is needed to reproduce a failure and test a **Fix**. It is thrown away once the **Fix** is approved.
_Avoid_: disposable environment, test environment, safe copy

**Acknowledged**:
The point at which an **Incident** is recorded by the platform and the **On-call engineer** is told it was received. It comes before the **Incident** is confirmed in production (Layer 4, D22).
_Avoid_: confirmed, started

**Hypothesis test**:
A test of one hypothesis in a **Sandbox**. At most two run in parallel for one **Incident** (Layer 4, D26).
_Avoid_: investigation (an investigation covers a whole **Incident**)

**Recovered**:
The state in which the defect behind an **Incident** is gone: the services are back up and no longer report errors.
_Avoid_: resolved, restored

**Fix approved**:
The state of an **Incident** after the **On-call engineer** approves its **Fix**. The platform's work on the **Fix** ends; the engineer merges and deploys it.
_Avoid_: resolved, merged, deployed

**Fix rejected**:
The state of an **Incident** after the **On-call engineer** rejects its **Fix**. The platform stops and the engineer takes over. A rejection does not send the **Incident** back to the hypotheses, because the platform already worked through them before proposing the **Fix**.
_Avoid_: failed, cancelled

**Mark recovered**:
The **On-call engineer's** action in the **Engineer dashboard** that records an **Incident** as **Recovered**, after a **Fix approved** or a **Fix rejected**. In the first version the platform records the time and does not verify recovery itself; automated verification (Artifact 4, FR-14) comes later.
_Avoid_: close, resolve

**Paused**:
The state of an **Incident** while it waits for a human, for the model, or for capacity, after a higher-**Priority** **Incident** moved ahead of it (Layer 4, D20). A **Paused** **Incident** resumes from where it stopped. A **Paused** **Incident** does not change the architecture.
_Avoid_: stopped, failed

**Cancelled**:
The final state of an **Incident** whose investigation the **On-call engineer** stopped in order to take it over. It cannot be resumed; starting again creates a new investigation linked to it (Layer 4, D19).
_Avoid_: paused, aborted

**Architecture break**:
A condition under which the platform's flow can no longer produce a trustworthy **Fix**, such as missing **Raw signals** or a failure that cannot be reproduced in a **Sandbox**.
_Avoid_: outage, crash

## Time

**Human baseline**:
The time humans took to resolve comparable past **Incidents**, as recorded by the **Organization**.
_Avoid_: average time, historic time

**Investigation limit**:
The longest the platform may work on one **Incident**, set at the **Human baseline**. Time the **Incident** spends **Paused** waiting for a human does not count.
_Avoid_: minimum threshold, timeout, time threshold
