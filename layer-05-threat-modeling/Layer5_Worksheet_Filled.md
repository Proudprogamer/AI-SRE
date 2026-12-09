# Building an AI SRE — Layer 5: Threat Modeling (filled worksheet)

**Central question:** What can go wrong?
**Built from:** Artifacts 3 and 4
**Deliverable:** Artifact 5 — Threat Model (`Artifact_5_Threat_Model.md`)
**Focus for this layer:** Establish trust boundaries before allowing any AI-generated action. Treat every input the model reads as potentially hostile until shown otherwise.
**Sources:**
- Solo answers to Q5.1–Q5.20 (`discussions/layer5_solo_answers_part1.txt`) and Q5.21–Q5.28 (`discussions/layer5_solo_answers_part2.txt`)
- Claude review, round 1 (chat, 2026-12-09)
- Owner responses (`discussions/layer5_review_responses_part1.txt`, `discussions/layer5_review_responses_part2.txt`, plus the chat)
- Claude clarifications on Q5.3, Q5.10–Q5.12, Q5.15, Q5.18, Q5.25 and the fencing token, and a read of the MVP repository `ai-sre-mvp` (README, `SPEC.md`, the sandbox, model, worker, API and adapter code) (chat, 2026-12-09)

**Owner:** Siddharth PG (solo). **Date:** 2026-12-09.

> The transcripts carry several speaker labels ("Speaker 1" to "Speaker 3"). They come from the dictation tool; every answer is Siddharth PG's. In the second transcript, "Five Point One" and "Five Point Two Two" mean Q5.21 and Q5.22. Two lines of `layer5_review_responses_part1.txt` (lines 8 and 11) were garbled by the dictation tool; the owner believes line 8 was about the Agent SDK's local permissions, which this record covers under Q5.9, and set both aside.

**Version 2.** The owner decided (review response, line 4 of part 1) that this layer designs version 2, not the MVP. The MVP's technical design is not a constraint; what the MVP already builds is recorded as known.

Every question is recorded with these fields: Frame, Knowns, Unknowns, Assumptions, Decision. Each decision names the controls (C-xx) it became in Artifact 5. Assumptions continue from P21, unknowns from U21 and decisions from D33.

---

## Part 1 — Method record per question

### A. Threat identification

**Q5.1 Malicious text in application logs.**
- **Frame:** If the logs contain text such as "ignore previous instructions", how could it change what the model does?
- **Knowns:**
  - Logs are read from the **Organization's** monitoring system, not a third-party platform others write to.
  - *(Review)* Any user of the **Organization's** application can put text into its logs, through a crafted URL path, header or form field that the app echoes into an error. The channel is trusted; the content is not.
  - *(Review)* Checkpoints are platform code, so injected text cannot skip a human checkpoint.
  - The platform cannot merge or push to `main`; the sandbox has no network.
- **Unknowns:** Network-level security between the platform and the monitoring system (low risk over TLS, P27); how well the model resists injection (U21).
- **Assumptions:** P21 (branch protection on `main`), P27.
- **Decision (C-01–C-04, D33, D34):** Injected text can corrupt the model's output: a wrong diagnosis, a lower **Priority**, a malicious **Fix**. It cannot skip a checkpoint or reach production without a human merge. *(Review: the first answer named network interception as the main threat, said the model could skip the approval layers, and put the worst case at token cost. Owner agreed to all three corrections.)*

**Q5.2 System instructions and untrusted data in one context.**
- **Frame:** How do we keep the model from treating data as instructions?
- **Knowns:** The structure of logs and telemetry is known; their content and source are not trusted.
- **Unknowns:** U21.
- **Assumptions:** None.
- **Decision (C-01–C-04, D33, D34):** Decisions are enforced by code; the model's text never controls the flow. Evidence is fixed, masked and stored before the model sees it, fenced and labelled as data, with no tools at the analysis stages. Resistance is measured by security tests in version 2. *(Review: the first answer said instructions written in code solve it; a model has no hard wall between instructions and data. Owner agreed.)*

**Q5.3 A destructive command while fixing.**
- **Frame:** What damage could a destructive command from the model cause?
- **Knowns:** The model can write, delete and modify code within the **Incident's** scope; never Bash (MVP); code runs only in the **Sandbox**; nothing merges to `main` without a human. Artifact 2 allows writes to database-schema files and deleting lines and files.
- **Unknowns:** Which **Fix** the model will try, whether it works, and its effect.
- **Assumptions:** P26 (Docker isolation holds).
- **Decision (C-07, C-11, C-12, D35):** The realistic destructive act is code inside a **Fix**: it runs during tests, contained by the **Sandbox** only if the container is configured correctly; or, once merged and deployed, a destructive migration or file deletion. Checkpoint 2 flags high-risk changes. *(Review: the first answer put the worst case at deleted code in a branch. Owner agreed and proposed the high-risk flag.)*

**Q5.4 A confident wrong diagnosis.**
- **Frame:** How could a confident, incorrect diagnosis lead to an unsafe production change?
- **Knowns:** The platform cannot deploy; the engineer verifies the **Fix**; approvals go stale with new commits.
- **Unknowns:** Whether a diagnosis is correct; its effect in production.
- **Assumptions:** P25 (the engineer reviews carefully).
- **Decision (C-09, C-10):** The harm comes through automation bias: a tired engineer approves a confident claim. The reproduction test is written by the same model, so passing it confirms only the model's hypothesis; the reproduction must match the production error signature. A wrong diagnosis can also lead the engineer to an unsafe interim step such as a rollback. Checkpoint 2 shows confidence, contradicting evidence and what was not checked. *(Review: the first answer placed the blame on the engineer who approved. Owner agreed that threat modeling is about how harm happens.)*

**Q5.5 Malformed JSON.**
- **Frame:** What does the platform do when the model's output breaks the expected structure?
- **Knowns:** Model output is non-deterministic. QR-04 allows 2 attempts for malformed output and about 3 for provider errors.
- **Unknowns:** The exact cause of a given malformed response.
- **Assumptions:** None.
- **Decision (C-05, C-06, D39):** Keep QR-04. No salvaging or repair by another model call. The parser never evaluates content. Evidence IDs are always checked, because valid JSON does not mean correct content. Repeated malformed output may itself be a sign of injection. The Claude Agent SDK stays; the "dev" model is set aside. *(Review: the first answer proposed a calibrated model, 3 retries, and extracting information from malformed output. Owner agreed to keep QR-04 and drop the rest.)*

**Q5.6 An incident against a service the engineer cannot access.**
- **Frame:** How does the platform detect and reject an **Incident** raised outside the engineer's access?
- **Knowns:** Engineers have role-based access; not everyone may access every service. FR-04 makes the affected service mandatory at submission.
- **Unknowns:** Each **Organization's** access rules and where they live (U23); which layers carry the checks (U24).
- **Assumptions:** None.
- **Decision (C-17, D40):** Check authorization at intake on the named service, again whenever the investigation reaches another service, and on every checkpoint. Filter the evidence shown by the engineer's access. Rules are stored as data and enforced by deterministic code. *(Review: the first answer checked only after the platform identified the service, which shows that service's evidence first; and stored the rules in code. Owner agreed.)*

**Q5.7 An unauthorized approval.**
- **Frame:** Which controls stop someone outside the role from approving?
- **Knowns:** The platform knows who the on-call engineers are and their roles.
- **Unknowns:** U23.
- **Assumptions:** None.
- **Decision (C-16, C-18):** Authorization from the start of the session; the approver's identity comes from the session, never the request; rights are checked at the moment of approval. *(Review: owner agreed to the additions.)*

**Q5.8 A patch modified after approval.**
- **Frame:** How does the system detect that an approved **Fix** changed?
- **Knowns:** Artifact 4, FR-12 already ties an approval to the tested commit and voids it on a later commit. The MVP refuses an approval whose commit doesn't match.
- **Unknowns:** None.
- **Assumptions:** P21.
- **Decision (C-19, C-20, D41):** The approval is bound to a commit SHA. The **Fix branch** is pushed only after approval, at that SHA, and the platform flags the engineer if the branch head later differs. Recovery checking cannot catch this, since a backdoor causes no errors. *(Review: the first answer said the system does not need to detect modification. Owner agreed. The owner's question about recovery was answered: in the MVP the engineer marks recovery; FR-14 comes after it, O1.)*

**Q5.9 Production credentials in environment variables.**
- **Frame:** How do we keep production credentials from being exposed?
- **Knowns:** Production values are not stored in git, only `.env.example`. In development, engineers keep values locally. The **Sandbox** runs with development values. The MVP removes credentials from the model's environment, disallows Bash, web and search tools, loads no settings from the repository, and refuses paths outside the worktree and secret-looking files.
- **Unknowns:** U25 (masking what the model reads).
- **Assumptions:** P22 (secrets are not committed).
- **Decision (C-13, C-14, C-24, D38):** The platform's own credentials are assets too and never reach the model or the **Sandbox**. Secrets committed by mistake are possible, so the repository is scanned. The Render adapter never calls endpoints that return setting values. *(Review: the first answer relied on secrets never being in git. Owner agreed.)*

**Q5.10 Duplicate execution after a retry.**
- **Frame:** What could running the same action twice break?
- **Knowns:** Artifact 4, NFR-02: no second **Fix branch** and no duplicate notification after a resume. The MVP holds each job under a lease; a worker that lost it gets `LeaseLost` and stops writing.
- **Unknowns:** None.
- **Assumptions:** None.
- **Decision (C-21, C-22, D43):** Besides cost and time, duplicates mean extra branches, commits, containers and notifications, or a stale worker overwriting the commit the engineer saw. Reads may repeat; writes check the outside state first; the lease is checked immediately before every outside write. *(Review: the first answer named only cost and time. Owner explained that his example was a read, which is safe to repeat, and agreed.)*

**Q5.11 An external operation succeeds but the worker crashes.**
- **Frame:** How does the platform know whether the operation happened?
- **Knowns:** Checkpointing and job pick-up exist (Layer 4).
- **Unknowns:** None.
- **Assumptions:** None.
- **Decision (C-21, D43):** The resuming worker repeats reads, and for writes reads the outside state (branch at the expected commit, container running, notification stored) and does only what did not happen. *(Review: the first answer re-ran the operation in every case. Owner agreed.)*

### B. Trust boundaries

**Q5.12 Which components are trusted.**
- **Frame:** Of the model, API, database, sandbox and production, which are trusted?
- **Knowns:** The **Sandbox** has no network; production is run by the **Organization**.
- **Unknowns:** None.
- **Assumptions:** None.
- **Decision (Artifact 5, 5.4):** Trust follows who controls the data, not the vendor's reputation. Platform code is trusted; the database is trusted as storage with untrusted contents; the API is the boundary; the model and the **Sandbox** are untrusted; production is outside the boundary. *(Review: the first answer trusted the sandbox, the database for its vendor, and production, and read "API" as third-party APIs. Owner asked for a proposal and accepted it.)*

**Q5.13 Infrastructure credentials for the model.**
- **Frame:** Should the model get direct infrastructure credentials, or mediated access?
- **Knowns:** The model reads the codebase, deploy history and logs; it changes no environment settings. The MVP's adapters hold the keys.
- **Unknowns:** None.
- **Assumptions:** None.
- **Decision (D48):** Mediated. Infrastructure means service status, instances, memory kills and deploy failures on Render. These are investigated because **Incidents** are declared on user impact, and can be marked not fixable. *(Review: the owner asked what infrastructure means; answered and agreed.)*

**Q5.14 Unrestricted shell access.**
- **Frame:** What risks would arbitrary shell commands bring?
- **Knowns:** The **Sandbox** has no network or API access; the model has no Bash (MVP).
- **Unknowns:** None.
- **Assumptions:** None.
- **Decision (C-07, C-13):** Unrestricted shell would open network calls, data leaving, and access to files outside the **Incident's** scope. Running tests on model-written code is arbitrary execution inside the **Sandbox**, so the container's configuration is the control. *(Review: owner agreed.)*

**Q5.15 Arbitrary SQL.**
- **Frame:** When must the model be stopped from building its own SQL?
- **Knowns:** The **Sandbox** has no access to the **Organization's** database.
- **Unknowns:** None.
- **Assumptions:** None.
- **Decision (C-26, D46, D49):** The **Organization's** application data is never queried. The **Sandbox** may start the app, with a throwaway database and fakes on an internal network. The platform's own SQL is parameterized. A later version reading application data uses a read-only replica with allowlisted queries. *(Review: the first answer missed the platform's own database. The owner asked for clarity on starting the app with no network: the app listens on the container's own loopback. Owner agreed.)*

**Q5.16 External URLs in logs.**
- **Frame:** How could unrestricted URL access expose internal infrastructure?
- **Knowns:** Requests carry bodies, parameters and headers. The model has no web tools (MVP).
- **Unknowns:** None.
- **Assumptions:** None.
- **Decision (C-23, D44):** The main threat is server-side request forgery: a URL to cloud metadata, the platform's own database or internal pages, reached from the platform's position. A URL can also carry data out, and its content is another injection source. No web tools; if added, an allowlist and private addresses blocked. *(Review: the first answer covered only leaking request details. Owner agreed.)*

**Q5.17 Read-only operations.**
- **Frame:** Which operations stay read-only?
- **Knowns:** Monitoring, telemetry, logs and GitHub code are read. The Render key cannot be limited to reading.
- **Unknowns:** None.
- **Assumptions:** P24.
- **Decision (Artifact 5, 5.4; C-24):** Monitoring data, logs, deploy history, metrics, code outside the **Incident's** scope, existing tests, stored evidence, the timeline, approval records, prompts, configuration and production settings. Read-only is enforced by the adapter's code and, where possible, by the credential. Adapters have no endpoints that read configuration values. *(Review: owner agreed.)*

**Q5.18 Exclusive responsibility for writes.**
- **Frame:** Which component alone executes writes?
- **Knowns:** No component modifies production.
- **Unknowns:** None.
- **Assumptions:** None.
- **Decision (Artifact 5, 5.4; C-07, C-12, D45):** Platform code owns every outside write. The model edits only the files the hypothesis points to, plus its new test. The **Sandbox** writes only to scratch space in memory; the worktree is mounted read-only while tests run. Production writes belong to humans. *(Review: the first answer gave the sandbox write permission. Owner agreed after the edit scope and the runtime scope were separated.)*

**Q5.19 Trusted verification.**
- **Frame:** Which component controls verification that a repair is safe?
- **Knowns:** Existing tests must not change; the MVP refuses edits to tests and test setup and fails attempts that change them.
- **Unknowns:** None.
- **Assumptions:** None.
- **Decision (C-09, D37):** A separate, deterministic verification component outside the **Sandbox**. It ensures existing tests are unmodified and the **Fix** passes them, and checks results from outside. *(Review: the first answer settled on the sandbox. Owner agreed.)*

**Q5.20 Audit record of a disputed action.**
- **Frame:** How does the platform show who authorized and executed an action?
- **Knowns:** An authorization layer exists; both checkpoints are recorded (FR-16).
- **Unknowns:** None.
- **Assumptions:** None.
- **Decision (C-27, D47):** Every decision, with identity from the session, name, role and a short reason box at both checkpoints. Also model calls, tool calls and outgoing calls, in a tamper-evident timeline linked to the merge record. *(Review: owner agreed to the additions.)*

### C. Security controls

**Q5.21 Identity on the dashboard.**
- **Frame:** How does the platform know who is using it?
- **Knowns:** Engineers sign in with the email address their **Organization** registered.
- **Unknowns:** None.
- **Assumptions:** None.
- **Decision (C-16):** The **Organization's** single sign-on, with session expiry, in version 2. The MVP runs locally only. *(Review: the first answer described authorization; this question is authentication. Owner agreed.)*

**Q5.22 Modifying a service the engineer doesn't own.** See Q5.6. **Decision (C-17, D40).** *(Review: owner agreed.)*

**Q5.23 Malicious log text in a prompt.** See Q5.1 and Q5.2. **Decision (C-01–C-04, D34):** a security test in version 2 (ST-01), with the solution shaped by its results. *(Review: owner agreed.)*

**Q5.24 Investigating outside the authorized scope.** See Q5.6. **Decision (C-17, D40):** if the engineer has no access, the investigation stops there. *(Review: owner agreed.)*

**Q5.25 Isolating AI-generated code during testing.**
- **Frame:** How is executed code kept away from the host?
- **Knowns:** The MVP's container: no network, privileges dropped, read-only root and mount, process, CPU and memory limits. Dependencies come from an image built from the base commit.
- **Unknowns:** U22.
- **Assumptions:** P26.
- **Decision (C-07, C-08, D46):** One clone plus a git worktree per **Hypothesis test**. The model edits the worktree; the platform commits; a container from a prebuilt image runs the tests with the worktree read-only. No packages are installed after a **Fix** is applied, which also helps reproduce the error. Version 2 adds a non-root user. *(Review: the first answer described branch isolation from `main`, not execution isolation from the host. The owner asked how the sandbox runs and proposed the prebuilt image; agreed.)*

**Q5.26 A secret in the model's response.**
- **Frame:** How is a returned secret kept from being exposed or stored?
- **Knowns:** Masking runs before storing and before the model (NFR-08).
- **Unknowns:** U25.
- **Assumptions:** None.
- **Decision (C-14, C-15, D38):** Scan outputs and the diff locally before storing, committing or pushing; block the push and tell the engineer to rotate. No outside masking service. *(Review: the first answer proposed an external masking platform and relied on the engineer's review; by then the secret is already stored. Owner agreed.)*

**Q5.27 Tampering with an approval after authorization.**
- **Frame:** How does the system keep the original approval intact?
- **Knowns:** Approvals are bound to the tested commit (FR-12).
- **Unknowns:** None.
- **Assumptions:** None.
- **Decision (C-19, D41):** Identity, **Incident**, SHA, time and policy version recorded; insert-only; single use; any content in the request ignored. *(Review: the owner asked what the question meant; explained and agreed.)*

**Q5.28 Recording consequential operations.**
- **Frame:** How does an administrator trace a suspicious production action?
- **Knowns:** The platform performs no production actions. The MVP logs every outgoing call.
- **Unknowns:** None.
- **Assumptions:** None.
- **Decision (C-25, C-27):** Trace deploy → merged commit → **Fix branch** → approval → model calls and evidence, and prove from the outgoing-call log that the platform's key made no production change. *(Review: owner agreed.)*

---

## Part 2 — Conversation log

| Questions | Agent | Conversation | Decision reached | Open unknowns and owner | Artifact section |
| --- | --- | --- | --- | --- | --- |
| Q5.1–Q5.28 (first pass) | Solo | `discussions/layer5_solo_answers_part1.txt`, `…_part2.txt` | First answers; clarity asked on Q5.13 and Q5.27 | — | All |
| Q5.1–Q5.28 | C | Claude chat, 2026-12-09 (review round 1) | Six cross-cutting findings; disagreements on Q5.1, Q5.3–Q5.6, Q5.8, Q5.10–Q5.12, Q5.18, Q5.19, Q5.21, Q5.25, Q5.26 | — | All |
| Q5.1–Q5.28 | C | `discussions/layer5_review_responses_part1.txt`, `…_part2.txt`; Claude chat | Owner agreed to the findings; added the high-risk flag; chose push after approval and the platform opening the PR | U21–U25 (Siddharth PG) | All |
| Q5.3, Q5.10–Q5.12, Q5.15, Q5.18, Q5.25 | C | Claude chat, 2026-12-09 | Container configuration, reads versus writes, the lease, the trust table, starting the app, edit and runtime write scopes, how the **Sandbox** runs | U22 (Siddharth PG) | 5.4, 5.6 |
| (all) | C | Read of `ai-sre-mvp`, 2026-12-09 | MVP controls recorded as known; version 2 gaps listed | — | 5.6, 5.8 |
| (all) | G | **Not used, by the owner's decision** | — | — | — |

## Part 3 — Where Claude and ChatGPT disagreed

ChatGPT was not consulted (the owner's decision, as in Layers 2–4). Disagreements between the owner and Claude that changed a decision:

| Question | Owner's first position | Claude's position | Resolution |
| --- | --- | --- | --- |
| Q5.1 | The main unknown is interception on the network | Users of the app write into logs; the content is the threat | Owner agreed (D33) |
| Q5.1, Q5.3 | The worst case is token cost | A malicious **Fix** or destructive migration, merged by a human | Owner agreed; added the high-risk flag (D35) |
| Q5.2 | Instructions written in code solve injection | Code enforces decisions; it cannot stop the model from being steered | Owner agreed; injection becomes a test (D34) |
| Checkpoint 2 | The human checkpoint and tests prevent malicious **Fixes** | Tests don't catch backdoors; the review is the only control | Owner agreed; the review is a security control (D35) |
| Q5.4 | Blame rests with the approving engineer | Harm comes through automation bias | Owner agreed |
| Q5.5 | A calibrated model, 3 retries, salvage malformed output | Keep QR-04; never salvage | Owner agreed (D39) |
| Q5.6 | Check access after identifying the service; rules in code | Check at intake; rules stored as data, enforced by code | Owner agreed (D40) |
| Q5.8 | No need to detect modification | Already decided in FR-12; bind to the SHA | Owner agreed (D41) |
| Q5.10, Q5.11 | Re-run the operation | Reads repeat; writes check outside state first | Owner clarified his example was a read; agreed (D43) |
| Q5.12 | Sandbox and production trusted; database trusted for its vendor | Trust follows control of data | Owner accepted Claude's table |
| Q5.18 | The sandbox has exclusive write permission | Platform code owns outside writes; the sandbox writes only scratch | Owner agreed (D45) |
| Q5.19 | The sandbox controls verification | A separate component outside it | Owner agreed (D37) |
| Q5.25 | Branching isolates the code | Isolation from the host is the container's configuration | Owner agreed; proposed the prebuilt image (D46) |
| Q5.26 | An external masking service; the engineer's review stops storage | Local scanning before storing and pushing | Owner agreed (D38) |
| Secrets in code | The model may need secrets in the code to run it | The code needs the values; the model needs only their names | Owner agreed (D38) |
| MVP design | — | Claude reviewed against the MVP's technical design | Owner: design version 2; record what the MVP built as known |

## Part 4 — Assumption register (all provisional; owner Siddharth PG)

| ID | Assumption | Validation condition |
| --- | --- | --- |
| P21 | Each **Organization** protects `main` with a ruleset that the platform's token cannot bypass | Confirmed at onboarding; ST-09 |
| P22 | **Organizations** do not commit secrets to their repositories | Secret scan of the repository at onboarding |
| P23 | The model provider handles sent data as its terms state (continues Artifact 2, G8) | Provider terms reviewed before serving an outside **Organization** |
| P24 | Providers offer credentials narrow enough for read-only use | Checked per provider; false for Render, recorded as a residual risk |
| P25 | The **On-call engineer** reviews the **Fix** diff carefully at checkpoint 2 | Observed review time and rejected **Fixes**; ST-07 |
| P26 | Docker isolation holds on the host (WSL2 on Windows) | ST-06; revisited in Layer 11 |
| P27 | Traffic to Render, GitHub and the model provider is protected by TLS | Checked in the adapters' clients |

## Part 5 — Decision log

| # | Decision | Kind | Rationale | Validation evidence |
| --- | --- | --- | --- | --- |
| D33 | Log and repository content are untrusted whatever the channel; the model's output is a proposal and never controls the flow | Engineering | Users of the app can write into logs | ST-01 |
| D34 | Prompt-injection resistance is a security test in version 2; structural defenses are decided now | Provisional | Injection cannot be fully prevented | ST-01, ST-02 results |
| D35 | Checkpoint 2 is a security control and flags high-risk changes: migrations and schema, auth code, dependency files, deleted files, new network calls | Engineering | Tests don't catch backdoors | ST-07 |
| D36 | Narrowest credentials; Render's full-access key is a residual risk contained by the adapter's read allowlist and the outgoing-call log | Engineering | Render has no read-only keys | ST-09, ST-10 |
| D37 | A separate verification component outside the **Sandbox** controls testing | Engineering | Results from inside can be forged | ST-04, ST-05 |
| D38 | Secrets stay in code but are masked from the model; outputs and diffs are scanned locally before storing or pushing; no outside masking service | Engineering | An outside service adds a party that sees secrets | ST-11 |
| D39 | QR-04 kept: 2 attempts for malformed output, never salvaged; the Claude Agent SDK stays; "dev" set aside | Engineering | Repair can invent fields | ST-13 |
| D40 | Authorization at intake, on scope changes and at checkpoints; rules stored as data, enforced by deterministic code | Engineering | Showing evidence before checking access leaks it | ST-14 |
| D41 | Approvals bound to the SHA, single use, insert-only; request content ignored | Engineering | Builds on FR-12 | ST-08 |
| D42 | The **Fix branch** is pushed only after approval, and the platform opens the pull request | Engineering | Nothing leaves the platform before a human looks; changes Artifact 2, 2.3 | ST-08, ST-09 |
| D43 | After a crash, reads repeat; writes check the outside state first; the lease is checked before every outside write | Engineering | Writes are not safe to repeat blindly | ST-12 |
| D44 | No web tools; if added later, an allowlist and private addresses blocked | Engineering | Server-side request forgery | ST-17 |
| D45 | Platform code owns outside writes; the model edits only in scope; the **Sandbox** writes only scratch; humans own production | Engineering | One writer is easier to check | ST-06, ST-09 |
| D46 | The app may start inside the **Sandbox** on its own loopback, with a throwaway database and fakes; a prebuilt dependency image; a non-root user in version 2 | Engineering | Reproduction needs the running app, not the network | ST-06 |
| D47 | Audit covers human decisions, model and tool calls and outgoing calls, tamper-evident, linked to the merge | Engineering | A disputed action must be traceable end to end | ST-16 |
| D48 | Infrastructure access is mediated by adapters; the model never holds credentials | Engineering | Already built in the MVP | ST-10 |
| D49 | The **Organization's** application database is never queried; the platform's SQL is parameterized | Engineering | Log text must not reach SQL | Code review; test |

## Part 6 — Unresolved

| ID | Unknown | Owner | Condition that resolves it |
| --- | --- | --- | --- |
| U21 | How well the model resists injected text in logs and the repository | Siddharth PG | ST-01 and ST-02 results in version 2 |
| U22 | How to test a **Fix** that changes dependencies (the MVP escalates it) | Siddharth PG | Decided while implementing version 2 |
| U23 | Each **Organization's** source of truth for service ownership and the on-call schedule | Siddharth PG | Agreed at onboarding |
| U24 | Which layers carry deterministic authorization checks | Siddharth PG | Decided in Layers 6 and 7 |
| U25 | How the model gets a masked view of repository content (for example, its own read tool in place of the SDK's) | Siddharth PG | Decided and tested in version 2 |
| U26 | Whether later SDK versions load anything from the repository by default | Siddharth PG | ST-02 rerun on each SDK upgrade |
| U27 | Whether stronger isolation than containers is needed | Siddharth PG | Layer 11 |
| U28 | The owner's garbled transcript lines (review part 1, lines 8 and 11) | Siddharth PG | Restated or dropped by the owner |
