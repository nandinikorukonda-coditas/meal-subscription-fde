# Change Request: CR-nnn

Use for any change to a spec that is already Approved (or to a decision that an Approved spec relies on). Draft specs are edited directly with registers first.

Date: <>. Raised by role: <>. Status: Draft | Approved by FDE | Applied | Rejected.

## 1. What changes
One paragraph, in glossary terms.

## 2. Source
CALL timestamp, REF section, BKL ID, client message, or FDE session decision. If none, the change is an Assumption or Proposed and cannot alter an Approved spec.

## 3. Affected items
| Kind | IDs |
|---|---|
| Requirements (FR/NFR/BR/...) | |
| Decisions (DEC-) and gaps (G-) | |
| Conflicts / risks / questions (X-, R-, Q-) | |
| Specs and sections | |
| Acceptance criteria (added, changed, removed) | |
| Interfaces and other modules | |
| Plans (`docs/06-plans/`) | |
| Tasks (`docs/07-tasks/`) | |
| Tests (`docs/08-qa/`) | |
| Matrix rows | |

## 4. Register updates (do these first, rule 7)
- [ ] New DEC- entry (supersedes which)
- [ ] requirements / gap-tracker / conflicts / assumptions-risks / questions-for-client updated

## 5. Spec update
- [ ] Spec sections edited; new version and date in the header
- [ ] Assumptions flagged "assumes X, pending client validation"
- [ ] Provider and caller specs aligned
- [ ] Re-approval via `spec-approval-checklist.md` (changed parts)

## 6. Downstream
- [ ] Plan re-estimated (X-10); tasks added, changed or cancelled; Done tasks that are invalidated reopened
- [ ] Test specs updated
- [ ] Matrix refreshed; `_status.md` files updated

## 7. Approval
| Item | State |
|---|---|
| FDE decision | Pending |
| Version bump | from <> to <> |
