# Task List: Mxx <Name>

File: `docs/07-tasks/Mxx-tasks.md`. Create only after `docs/06-plans/Mxx-plan.md` exists for an Approved spec.

Spec: <file, version>. Plan: <link>.

**Rule: every task cites a spec section and at least one AC ID. A task with neither is not allowed; if the work is real, the spec is missing something: raise a change request.**

Task ID format: `T-Mxx-nnn` (for example `T-M05-001`), numbered in order, never reused.

Status values: Todo, In progress, Blocked, Done. Owner is a role (backend, front-end, QA, DevOps, FDE), not a person.

| Task ID | Title | Spec section | AC IDs | Requirement IDs | BKL ID | Estimate (hrs) | Depends on | Owner role | Status |
|---|---|---|---|---|---|---|---|---|---|
| T-Mxx-001 | | | | | n/a or X-nn | | none | | Todo |

Notes
- BKL ID is "n/a" where the task comes from spec scope with no backlog task.
- Estimates follow the plan's re-estimate (X-10), not the draft [BKL] hours.
- When a task is Done, update the matrix Task column and the module row in `docs/07-tasks/_status.md`.
