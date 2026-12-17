# Spec-to-test conventions

Purpose: define how a spec acceptance criterion (AC) becomes one or more test cases, how cases are numbered and traced, and what happens when a spec changes.
Status: Proposed, not client-validated.

Sources: spec section 10 of each module (M01 is the model), `docs/05-traceability/matrix.md`, CLAUDE.md rules 1, 2, 4, 7. The conventions apply only after a module's spec is Approved.

## 1. IDs

| Item | Format | Example | Notes |
|---|---|---|---|
| Spec AC | `AC-nn` inside a module spec (as written in the spec) | M05 `AC-12` | Local to the module. Always qualify as `M05 AC-12` outside the spec |
| Test case | `TC-<module>-AC-<nn>-<seq>` | `TC-M05-AC-12-01` | `seq` is 01, 02... per AC. Never renumbered |
| Non-AC spec criterion | `TC-<module>-<criterion id>-<seq>` | `TC-M08-Box-03-01` | M08 section 10 uses `Box-01..13` for container criteria; the matrix cites them as such. Use the id exactly as the spec writes it |
| Success criterion (cross-module) | `TC-SYS-S<n>-<seq>` | `TC-SYS-S1-01` | S1..S9, project-specification 13 |
| Non-functional | `TC-NFR-<nn>-<seq>` | `TC-NFR-02-01` | NFR-01..NFR-10, `non-functional-testing.md` |
| Contract | `TC-<provider>-CT-<caller>-<seq>` | `TC-M09-CT-M06-01` | One edge of the allowed-call table; cites provider spec 7.1 |
| Event | `TC-<publisher>-EV-<EventName>-<seq>` | `TC-M05-EV-SlotsReleased-01` | |
| UAT script | `UAT-CP<n>-<seq>` or `UAT-S6-<seq>` | | See `uat-and-pilot-plan.md` |

IDs are stable. A case ID is never reused for a different case, even after deletion (record it as Retired).

## 2. From AC to cases

1. One AC maps to one or more cases. Split an AC into several cases when it contains: more than one outcome (for example "rejected ... accepted"), a boundary pair, several roles or several languages, or both a normal and a concurrent run.
2. Name the case for the single thing it proves; the AC text stays the reference, not copied.
3. Each case records: ID, AC, requirement ID(s), level (L1..L8, `test-strategy.md`), preconditions (fixtures, rule versions, Clock instant), steps, expected result, data persona (`test-environments-and-data.md`), automation status (Automated, Manual, Device), status of the spec assumption it relies on.
4. If an AC is not testable as written (ambiguous, no observable result, depends on a Pending decision), do not invent a result. Log the gap (section 6) and mark the case Blocked.
5. High-risk ACs get explicit extra cases (examples): bypass-the-application-check (database rejects), parallel run of N, replay of the same key, restart mid-run, both languages, fixed Clock on both sides of a boundary.
6. A case that relies on an FDE-Default or User-Decision in the spec carries the line "assumes X, pending client validation (DEC-nnn)". It is never described as a client requirement.

## 3. Coverage rules

| # | Rule | Check |
|---|---|---|
| CV-1 | Every spec AC has at least one case | Matrix: no AC with an empty test column |
| CV-2 | Every case cites at least one AC (or one success criterion or NFR) and at least one requirement ID | Case table has both columns filled |
| CV-3 | Every refusal reason, state transition and rule key in the spec has a case, even if no AC lists it separately. Missing ones are reported as spec gaps | Review against spec sections 4..6 |
| CV-4 | Every success criterion S1..S9 has a system-level case (`TC-SYS-`) in addition to module cases | See `entry-exit-criteria.md` |
| CV-5 | Every NFR-01..NFR-10 has a case or a documented "not testable now" with a reason | `non-functional-testing.md` |
| CV-6 | A requirement of a module with no AC in the spec is a spec gap, not a test to invent | Proposed register entries |
| CV-7 | Coverage is reported as AC coverage (ACs with at least one passing case), not as code-line coverage. Code coverage may be reported as information only; [BKL] Q-01 asks for it on the order engine and ledger | Report |

## 4. Matrix columns

`docs/05-traceability/matrix.md` has per-requirement columns "Task" and "Test file" and a module table with "Module plan | Tasks | Tests". Proposed filling (matrix is owned by the FDE; QA proposes the values):

| Column | Filled with | When |
|---|---|---|
| Task | Task ID(s) from `docs/07-tasks/` that deliver the AC | After the module's spec is Approved and tasks are written |
| Test file | Path to the module test specification `docs/08-qa/modules/<Mxx>-tests.md` plus case ID range for that row (for example `M05-tests.md TC-M05-AC-01..05`) | After the test specification is written. Application test file paths are added later when code exists |
| Module table "Tests" | `not started: spec Draft` -> `designed` -> `automated` -> `passed` -> `signed off` | Per `modules/README.md` status vocabulary |

Until then both columns stay "not yet" (matrix section 1). Never fill them in advance.

## 5. When a spec changes

| Change | Rule |
|---|---|
| AC text edited, same intent | Keep AC ID. Review its cases; bump case revision; note the spec version in the module test header |
| AC added | New ID at the end of the numbering. New case(s) |
| AC removed or superseded | The AC ID is **never reused**. Mark its cases Retired with the reason and the superseding AC (if any). Keep the row in the table |
| AC split | Old ID stays (Retired or narrowed); new ACs get new IDs; cases are re-pointed |
| Cross-spec ruling changes an interface (`_cross-spec-audit.md`) | Contract cases of the affected edge become Blocked until the spec is updated, then are revised |
| Decision changes (new DEC-) | Specs update first (CLAUDE.md rule 7); then cases; list in the module sign-off what was re-tested |
| Spec drops to Draft after approval | Module test status returns to "designed, spec changed" and the module's Definition of Done is reopened |

Order always: registers, then specs, then test specifications, then automated tests.

Note: existing specs sometimes write ranges such as "AC-01..05" in the matrix. A case range in the matrix follows the same compact form but the per-case table in the module test specification lists each case.

## 6. Spec gaps found while designing tests

A tester who finds an untestable, ambiguous or contradictory AC does not decide. Entry goes to the Proposed register entries list (README) and, on FDE approval, to `gap-tracker.md` or `conflicts.md` (defect-management.md section 4). The case stays Blocked with the register ID.

## 7. Pseudo-example (format only)

| Case | AC | Requirement | Level | Clock | Persona | Expected |
|---|---|---|---|---|---|---|
| TC-M05-AC-01-01 | AC-01 | FR-17, BR-05, NFR-02, S1 | L2 | any fixed | Customer x50 | One reservation succeeds, 49 refused Full, reserved equals maximum |
| TC-M05-AC-01-02 | AC-01 | NFR-02 | L7 | any fixed | Customer x50 | Same scenario repeated 100 times, zero over-allocation |

This is an illustration of layout, not a test specification for M05.
