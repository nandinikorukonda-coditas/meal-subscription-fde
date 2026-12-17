# Module Plan: Mxx <Name>

File: `docs/06-plans/Mxx-plan.md`. Create only when the module's spec is Approved (CLAUDE.md rule 4; implementation-plan P-1). Status of this plan: Draft | Approved by FDE.

## 1. Entry check
| Check | Value |
|---|---|
| Spec file and version | docs/04-specs/<file>, version/date |
| Spec status | Must read Approved |
| Approval checklist | link to completed `spec-approval-checklist.md` |
| Assumptions carried | list every FDE-Default / User-Decision as "assumes X, pending client validation (DEC-nnn)" |
| Open gaps affecting build | G- IDs, and how each is handled (configuration, stub, provisional section) |
| Stage entry gates (implementation-plan 5.3) | which apply to this module |

If the spec is not Approved, stop. Do not fill in the rest.

## 2. Scope
In scope (spec sections), out of scope (what other modules own, per ownership rules O1..O15).

## 3. Build order inside the module
Ordered steps, each with the spec section it delivers and why it comes at that point (hard problem first where the spec allows).

## 4. Interfaces to stub
| Interface | Provider module | Provider spec status | Stub behaviour | Replaced when |
|---|---|---|---|---|

Interfaces must match the provider's spec section 7 (dependency rules DEC-050).

## 5. Risks
| ID | Risk (R- ID if registered) | Mitigation |
|---|---|---|

## 6. BKL tasks covered
| BKL ID | Title | Draft hrs | Covered by spec section | Notes |
|---|---|---|---|---|
Also list spec scope with **no** BKL task (module-breakdown 2.2).

## 7. Re-estimate (X-10)
[BKL] hours are draft and low. Re-estimate task by task from the spec's ACs, by the engineers who will build it; estimate tests separately; state assumptions. Estimates are in hours; no dates until G-21.
| Work item | Estimate (hrs) | Assumptions |
|---|---|---|

## 8. Exit criteria
Exit = every AC in the spec's section 10 is met and traced in `docs/05-traceability/matrix.md`; definition of done (implementation-plan section 9) satisfied.

## 9. Sign-off
| Item | State |
|---|---|
| FDE approval of plan | Pending |
| Tasks written | link to `docs/07-tasks/Mxx-tasks.md` |
