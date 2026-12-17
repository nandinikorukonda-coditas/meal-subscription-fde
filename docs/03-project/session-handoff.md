# Dabba: Session Handoff

Refreshed 2026-12-17 (supersedes the earlier version, which said no spec existed). This is a pointer file, not a source of truth. Where it differs from the registers, specs or project documents, they win.

## 1. Where we are
- Discovery, analysis, registers and the three skills (`/ingest`, `/gap-review`, `/client-brief`) are done.
- Five project documents in `docs/03-project/` are written and **approved by the FDE**: `project-specification.md`, `architecture.md`, `technology-stack.md`, `module-breakdown.md`, `implementation-plan.md`.
- **All 14 module specs exist as Draft** (M01..M09, M11..M15; M10 retired, DEC-049) in `docs/04-specs/`. **None is Approved. None is client-validated.** Every FDE-Default and User-Decision inside them reads "assumes X, pending client validation".
- `docs/04-specs/_cross-spec-audit.md` lists **30 inconsistencies between specs; none fixed yet** (11 blocking, 12 should-fix, 7 minor).
- `docs/05-traceability/matrix.md` is refreshed: requirement -> module -> spec section -> spec AC IDs. Task and test columns are "not yet".
- Stage S0 (client call, lead-time items, technical validations V1..V7) has not started. The FDE chose not to run `/client-brief` yet.
- **No application code may be written until the module's spec is Approved** (CLAUDE.md rule 4). Module plans, tasks and tests are written per module after its spec is Approved (implementation-plan P-1).
- Folder map and stage gates: `docs/README.md`. DevOps design: `docs/09-devops/`. QA strategy: `docs/08-qa/`. Plans and tasks: `docs/06-plans/`, `docs/07-tasks/` (empty until a spec is Approved; templates in `docs/templates/`). All of these are Proposed, not yet FDE-approved.
- The DevOps and QA agents' suggested gaps, risks and questions are now in the registers (G-76..G-92, X-28..X-30, A-16, R-27..R-35, Q54..Q59).

## 2. Read first, in this order
1. `CLAUDE.md` (rules, status vocabulary, module list)
2. `docs/README.md` (folder map, stage gates)
3. `docs/04-specs/_cross-spec-audit.md` (what is wrong between specs)
4. `docs/03-project/module-breakdown.md` (ownership rules O1..O15, dependency rules, events), then `architecture.md`
5. `docs/02-registers/` (decision-log DEC-001..059, requirements, gap-tracker G-1..G-92, conflicts X-1..X-30, risks to R-35, client questions to Q59, assumptions-risks, questions-for-client)
6. The spec being worked on, then `docs/templates/module-spec.md` for format
Sources in `docs/00-sources/` are never edited. (Duplicate copies of the three sources sit at the repo root; ignore them.)

## 3. Rules that matter most
- Status vocabulary: Confirmed-Client, User-Decision, FDE-Default, Proposed, Assumption, Pending. Never upgrade a status without a source or an explicit user decision.
- Cite requirement IDs and sources (CALL timestamp, REF section, BKL ID).
- New input: update the registers first, then specs (rule 7). Conflicts go to `conflicts.md`; never resolve silently.
- Technology other than DEC-002/003 (React, NestJS, PostgreSQL, modular monolith, web apps plus rider PWA) is a proposal, not a decision. Hosting and CI vendor are unknown (G-27).
- Stakeholder and personal data in sources are private: refer to roles, not names.
- If you find a gap or contradiction, add it to the registers and tell the user.
- Write one document at a time and stop for review.

## 4. Module list (14 active)
M01 Platform Foundation & Rules Config, M02 Identity, M03 Cook Mgmt, M04 Menu & Pricing, M05 Capacity & Allocation, M06 Group & Subscription, M07 Skip/Pause/Redirect, M08 Delivery & Containers (includes former M10), M09 Payments & Finance, M11 Cook Replacement, M12 Complaints & Compensation, M13 Notifications & Alerts, M14 Trial/Referral/Ratings, M15 Ops Console & Reporting.

## 5. Dependency rules (DEC-050; graph must stay acyclic)
1. A dependency exists only where one module calls another. Events never create a dependency.
2. M05 is a lower layer: M06 and M07 call M05; M05 never calls them.
3. Shared read data is pushed down into M04 (M05 pushes availability, M14 pushes rating summary); M04 never calls M05 or M14.
4. M06 calls M14 for the trial check; M14 does not call M06.
5. M08 calls M09 to charge a delivered meal; M09 calls no business module.
The audit (item 21) lists edges the specs added that `module-breakdown.md` 1.1 does not yet show (M03 to M09, M13 to M02 and M05, M15 commands). M01 is implicitly called by all.

## 6. Spec order and approval (waves, Proposed)
| Wave | Specs |
|---|---|
| 1 | M01, M02, M03, M04 |
| 2 | M09 first, then M05, then M06 |
| 3 | M07, M08, M11, M12, M14 |
| 4 | M13, M15 |
Fix the audit's blocking items before approving wave 2 and 3 specs. The plan wants the client call before wave 2 where possible.

## 7. Rulings (done 2026-12-17; FDE accepted Claude's recommendations, so FDE-Default, pending client validation)
1. **DEC-060 (X-14, audit 1):** M09 owns the payout destination; M03 calls M09 `SetPayeeDetails` and `GetPayeeStatus`; edge M03 to M09 added.
2. **DEC-061 (X-31, audit 9):** trial is claimed by call (`CheckTrialEligibility(..., Claim)` inside M06's checkout transaction); trial checkout itself stays provisional (G-14, G-35).
3. **DEC-062 (X-19, audit 10):** M13 keeps three read-only queries to M02 and M05; edges M13 to M02 and M05 added.
`module-breakdown.md` 1.1 was updated for the new edges. Still to rule: who decides the absorbed amount (audit 3) and the cook-fault reason in the hold release (audit 4). Audit items 2-8 and 11 are alignments of callers to M05 and M09 signatures and need no ruling. The DEC-050 text in the decision log has not been updated for the new edges (audit 21).

## 8. Still Pending (client-only values; configurable in specs)
Cutoff time, commission %, compensation amounts, refund formula details, GST and prepaid-wallet regulation and the legal structure of collecting for cooks (G-17, G-33), cook/rider document list (G-18), rider employment model (G-19), referral amount, box deposit and loss charge, leave notice days, renewal window, route-freeze and delivery times, launch date, budget, team, single decision-maker (G-21), service area (G-26), data protection and hosting (G-27), group privacy (G-30), pilot transition (G-36), language of cook content (G-34), festival days (G-20), payer leaving (G-23), trial rules (G-35).

## 9. Other open points
- M13 vs M15 alert-engine ownership ([BKL] M-03 vs DEC-042; O10); audit item 20 says M13 alone owns lateness alerting.
- Q27 appears under both CP2 and CP3 in `implementation-plan.md` section 6.1 (small fix not yet applied).
- OR-06 (training, runbooks, pilot monitoring) is cited by no spec; belongs to the implementation plan's S6 and `docs/09-devops/` runbooks.
- X-10: [BKL] estimates are low; re-estimate per module after its spec is Approved.

## 10. Suggested next steps
1. Apply the remaining audit fixes (providers M05 and M09 first; 27 items left); regenerate the matrix.
2. Review and approve wave 1 specs (M01..M04); on approval write each module's plan, tasks and tests in `docs/06-plans/`, `docs/07-tasks/`, `docs/08-qa/modules/` using the templates.
3. Client call (`/client-brief`), then `/ingest` the transcript, then update registers, then specs.

## 11. Paste-ready prompt
> You are continuing the Dabba FDE project in c:\Users\Coditas\Desktop\Assignment. This is a spec-driven documentation workspace, not an application codebase. Do not write application code until a module spec is Approved. Read `docs/03-project/session-handoff.md`, then `docs/README.md`, then `docs/04-specs/_cross-spec-audit.md`. Apply the audit fixes I rule on, keep every FDE-Default or User-Decision flagged as "assumes X, pending client validation" with its DEC- ID, update the registers before the specs, regenerate `docs/05-traceability/matrix.md`, and stop for my review. If you find a gap or contradiction, add it to the registers and tell me.
