# Defect management

Purpose: define how defects are classified, triaged and linked to specs and registers, so that a test failure is routed to the right place (code, spec or requirement) and nothing is fixed silently.
Status: Proposed, not client-validated.

Sources: CLAUDE.md rules 1, 2, 7 and the registers list; `implementation-plan.md` P-9, section 9 (change handling). The defect tracker tool is not chosen; no tool is implied.

## 1. Three kinds of failure

A failing test, UAT finding or pilot incident is first classified. Classification is made by QA with the FDE (and the engineer for code).

| Kind | Meaning | Test of the kind | Fix goes to | Register action |
|---|---|---|---|---|
| Code bug | Code does not do what the Approved spec says | The AC is clear and the behaviour differs | Engineer | None. Defect record only. Add a regression case under the same AC |
| Spec gap | The spec is silent, ambiguous, untestable or contradicts another spec, or a decision it relies on is Pending | No reading of the AC gives a single expected result | FDE | New or updated entry in `gap-tracker.md` (G-) or `conflicts.md` (X-); then spec update. Case Blocked until then |
| Requirement change | The client or Ops wants different behaviour than the Confirmed or defaulted rule | The system does what the spec says and the user disagrees | FDE with the client | New DEC- entry (decision-log), requirement update, then spec, then test (P-9). Status never upgraded without source (rule 1) |

Rules:
1. QA never edits a spec or register to match behaviour. A code defect is not "fixed" by changing the spec.
2. A defect that touches an FDE-Default or User-Decision is noted "assumes X, pending client validation" and reported at the next checkpoint.
3. Spec gap and requirement change defects are not counted as code defects in quality metrics, but are reported separately (they are schedule risk, R-13).
4. Order after a decision: registers, specs, test specification, automated tests, code (CLAUDE.md rule 7).

## 2. Severity

| Sev | Definition | Examples (illustrative) |
|---|---|---|
| 1 Critical | Money wrong or lost, capacity over-allocated, data loss, lost or duplicated rider mark, security breach, ledger unbalanced, cannot log in at all | Hold converted twice; two cooks' slots over capacity; delivered marks lost after restart |
| 2 High | Core flow blocked with no workaround; wrong cutoff or rule version applied; reconciliation difference unexplained; alert missing for an S6 exception | Subscription cannot be created; skip accepted after cutoff |
| 3 Medium | Feature wrong with a workaround; wrong text in one language; slow but within a revised target | Hindi error shows in English; Ops report column wrong |
| 4 Low | Cosmetic, minor wording, no effect on outcome | Alignment, label typo |

Severity is separate from priority; the FDE sets priority with Ops.

## 3. Defect record (fields)

ID, title, kind (code bug / spec gap / requirement change), severity, environment, build, steps, expected (cite spec AC and case ID), actual, evidence (log, screenshot, correlation ID; no personal data or secrets), persona, Clock instant, module, requirement ID, found in (CI, QA, UAT, pilot), owner, status, linked register ID (G-, X-, DEC-), regression case ID, fix version.

Status flow: New -> Triaged -> In progress -> Fixed -> Verified -> Closed. Other end states: Rejected (not a defect, with reason), Deferred (with decision), Moved to register (spec gap or requirement change; stays open until the register item is resolved and the spec updated).

## 4. Triage

| Step | Who | When |
|---|---|---|
| Classify kind and severity | QA lead + FDE (+ engineer for code) | Within the working day for Sev 1 and 2; weekly otherwise (cadence Proposed) |
| Route | Code bug to engineer; spec gap or requirement change to FDE, and a Proposed register entry is drafted for FDE approval | |
| Decide | Fix now, schedule, defer, reject | FDE for scope; engineering lead for code |
| Verify | QA re-runs the failing case and the regression case; verification on the build where it was fixed | |
| Report | Per stage: open by severity and kind; spec gaps and requirement changes listed separately | Stage review |

## 5. Defect-to-spec linkage

1. Every defect cites an AC (or S-criterion, NFR) and a case ID. A defect with no AC is either a spec gap (an uncovered behaviour) or not a defect.
2. A fixed code bug adds a regression case under the same AC, using the next sequence number (`TC-M05-AC-12-03`). Existing case IDs are not changed.
3. A spec gap that becomes a new AC gets a new AC ID (never reused) and new cases.
4. Spec-change defects update the module test status (`modules/README.md`) and the traceability matrix through the FDE.
5. Escaped defects (found in UAT or pilot) get a root-cause note: which case was missing and why.

## 6. Release rules (Proposed)

| Stage gate | Open defects allowed |
|---|---|
| Module Done | No open Sev 1 or 2 on that module; Sev 3 and 4 accepted by FDE with a list |
| Stage exit | As the stage's exit criteria in `entry-exit-criteria.md`; money, capacity and offline have zero open Sev 1 or 2 |
| Production release | No open Sev 1 or 2; accepted Sev 3 and 4 listed in release notes; rollback ready |
| Pilot | Daily review; Sev 1 stops cohort growth (uat-and-pilot-plan section 5) |
