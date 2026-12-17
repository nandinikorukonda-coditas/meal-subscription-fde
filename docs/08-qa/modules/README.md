# Module test specifications

Purpose: explain why no per-module test specification exists yet and track the status of each module's test specification.
Status: Proposed, not client-validated.

## Rule

Per-module test specifications are **not written now**. All 14 module specs are Draft, and 30 cross-spec inconsistencies are open (`docs/04-specs/_cross-spec-audit.md`), so acceptance criteria may still change. CLAUDE.md rule 4 and `implementation-plan.md` P-1 put tests after an Approved spec (spec, module plan, tasks, tests, code). Writing tests earlier would encode unresolved decisions and invent expected results.

When a module's spec is Approved:
1. Copy `_template.md` to `<Mxx>-tests.md` in this folder.
2. Fill the AC-to-case table following `../spec-to-test-conventions.md` (case IDs `TC-Mxx-AC-nn-seq`).
3. Record the spec version, fixtures, environment, non-functional cases, open dependencies.
4. Update this table and, through the FDE, the traceability matrix.

## Module status

Test status vocabulary (Proposed): not started (spec Draft) -> not started (spec Approved) -> designed -> automated -> passed -> signed off. A later spec change sets "designed, spec changed".

| Module | Spec ACs (count in matrix) | Spec status | Test specification | Test status |
|---|---|---|---|---|
| M01 Platform Foundation & Rules Config | 29 | Draft | not written | not started: spec Draft |
| M02 Identity | 43 | Draft | not written | not started: spec Draft |
| M03 Cook Mgmt | 35 | Draft | not written | not started: spec Draft |
| M04 Menu & Pricing | 35 | Draft | not written | not started: spec Draft |
| M05 Capacity & Allocation | 51 | Draft | not written | not started: spec Draft |
| M06 Group & Subscription | 31 | Draft | not written | not started: spec Draft |
| M07 Skip/Pause/Redirect | 29 | Draft | not written | not started: spec Draft |
| M08 Delivery & Containers (includes former M10) | 33 | Draft | not written | not started: spec Draft |
| M09 Payments & Finance | 43 | Draft | not written | not started: spec Draft |
| M11 Cook Replacement | 30 | Draft | not written | not started: spec Draft |
| M12 Complaints & Compensation | 28 | Draft | not written | not started: spec Draft |
| M13 Notifications & Alerts | 28 | Draft | not written | not started: spec Draft |
| M14 Trial/Referral/Ratings | 29 | Draft | not written | not started: spec Draft |
| M15 Ops Console & Reporting | 29 | Draft | not written | not started: spec Draft |

M10 is retired and merged into M08 (DEC-049); there is no M10 test specification. AC counts are from `docs/05-traceability/matrix.md` (2026-12-17) and may change.

Cross-module tests (success criteria S1..S9, end-to-end, non-functional) are not per module; they are defined in `../test-strategy.md` and `../non-functional-testing.md` and become cases when the modules they span are Approved.
