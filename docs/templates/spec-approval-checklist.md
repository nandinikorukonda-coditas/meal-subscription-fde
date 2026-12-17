# Spec Approval Checklist: Mxx <Name>

Spec: <file>. Version/date reviewed: <>. Moves status In review -> Approved. Tick only with evidence; link it.

## A. Cross-spec audit
- [ ] Every audit item in `docs/04-specs/_cross-spec-audit.md` that names this module is fixed or explicitly deferred with FDE ruling (list item numbers and result)
- [ ] All blocking items for this module are fixed (none deferred)
- [ ] Audit file updated to show what was cleared

## B. Decisions and status
- [ ] Section 3 lists every DEC- ID relied on
- [ ] Every FDE-Default and User-Decision reads "assumes X, pending client validation" (rule 3)
- [ ] No Pending or Proposed item is shown as Confirmed-Client; no status upgraded without a source (rule 1)
- [ ] Remaining Pending values (G- IDs) are configuration or a marked provisional section
- [ ] Client-validation state of each assumption is recorded (not required for Approved, but visible)

## C. Interfaces
- [ ] Every call this spec makes matches the provider spec's section 7 (names, parameters, errors)
- [ ] Every interface this spec provides matches its callers' expectations
- [ ] Dependency rules DEC-050 respected; no cycle; events never create a dependency

## D. Acceptance criteria
- [ ] Each AC is testable (observable input, expected result), not a restatement of a rule
- [ ] Every requirement ID in section 2 has at least one AC
- [ ] AC IDs are stable and unique within the spec

## E. Registers and traceability
- [ ] Registers updated first (rule 7): requirements, gap-tracker, decision-log, conflicts, assumptions-risks, questions-for-client
- [ ] `docs/05-traceability/matrix.md` refreshed for this module
- [ ] Glossary terms used; no personal names

## F. FDE sign-off
| Item | State |
|---|---|
| Reviewer role | FDE |
| Decision | Approved / Returned with comments |
| Date | |
| Version approved | |
| Open conditions | none / list |

On Approved: set spec `Status: Approved`, update spec section 12, update `docs/06-plans/_status.md` (spec status column), then a plan may start.
