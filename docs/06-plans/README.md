# Module Plans

**Purpose.** One plan per module: how that module will be built once its spec is Approved. This is pipeline stage "Plan" (gate G5 in `docs/README.md`). The overall stage sequence stays in `docs/03-project/implementation-plan.md`; this folder never replaces it.

**Naming.** `docs/06-plans/M05-plan.md` (module ID, then `-plan.md`). Use IDs M01..M09, M11..M15. M10 is retired (DEC-049); never create an M10 plan.

**When allowed.** Only when the module's spec reads `Status: Approved` (CLAUDE.md rule 4; implementation-plan P-1). Today all 14 specs are Draft, so this folder holds only this README and `_status.md`. Do not create placeholder plans.

**How to write one.** Copy `docs/templates/module-plan.md`. Fill the entry check first (spec file, version, completed `spec-approval-checklist.md`); if the spec is not Approved, stop. Re-estimate per X-10; do not reuse [BKL] hours as the estimate.

**Link to the matrix.** A plan cites spec sections and AC IDs, which are the same IDs as in `docs/05-traceability/matrix.md`. When a plan is approved, nothing in the matrix changes until tasks exist; the Task column is filled from `docs/07-tasks/`.

**Updating `_status.md`.** When a spec changes status, update the Spec status column. When a plan is started or approved, update the Plan column and write the date. Keep BKL ID groups as in module-breakdown section 3. If a change request alters an Approved spec, mark the plan "needs review" until updated.

**Changes after approval.** Use `docs/templates/change-request.md`.
