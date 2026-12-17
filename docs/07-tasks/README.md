# Module Task Lists

**Purpose.** One task list per module: the work items that deliver the Approved spec, each traceable to a spec section and acceptance criterion. Pipeline stage "Tasks" (gate G6 in `docs/README.md`).

**Naming.** `docs/07-tasks/M05-tasks.md`. Task IDs are `T-M05-001` and are never reused. M10 is retired (DEC-049).

**When allowed.** Only after the module's plan (`docs/06-plans/Mxx-plan.md`) exists, which in turn needs an Approved spec (CLAUDE.md rule 4). Today all 14 specs are Draft, so this folder holds only this README and `_status.md`. Do not create placeholder task lists.

**How to write one.** Copy `docs/templates/task-list.md`. Rule: every task cites a spec section and at least one AC ID, plus requirement IDs, a BKL ID if one exists, an estimate (from the plan's re-estimate), dependencies and an owner role.

**Link to the matrix.** Each task's requirement and AC IDs must match rows in `docs/05-traceability/matrix.md`. Add the task ID to the matrix Task column when the list is approved; the Test column is filled from `docs/08-qa/modules/`.

**Updating `_status.md`.** Update the Spec status, Plan and Tasks columns when any of them changes. While work is in progress write "In progress (n of m Done)". Mark Complete only when all tasks are Done and the spec ACs pass (gate G9).

**Changes after approval.** Use `docs/templates/change-request.md`; reopen invalidated tasks.
