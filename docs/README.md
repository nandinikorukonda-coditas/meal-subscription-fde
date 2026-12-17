# Dabba FDE Workspace: Folder Map and Stage Gates

This is a spec-driven **documentation** workspace, not an application codebase. It turns business conversations into explicit, traceable, approved specifications. Rules live in `CLAUDE.md` (link, not copied here). If this file differs from `CLAUDE.md`, the registers or an approved project document, they win.

Last refreshed 2026-12-17. Gate definitions in section 3 are **Proposed** until the FDE approves this file; they restate CLAUDE.md and `docs/03-project/implementation-plan.md` (P-1, sections 5.3 and 9), they do not add decisions.

## 1. Current state
- 14 module specs exist, all **Draft** (M01..M09, M11..M15; M10 retired, DEC-049). None is Approved. None is client-validated.
- 30 cross-spec audit items are **open** (11 blocking, 12 should-fix, 7 minor): `docs/04-specs/_cross-spec-audit.md`.
- No module plan, task list or test file exists. No application code may be written (CLAUDE.md rule 4).
- Stage S0 (client call, lead-time items, validations V1..V7) has not started.
- Start with `docs/03-project/session-handoff.md` (pointer file; registers and specs win over it).

## 2. Folder map

| Path | What lives there | Who writes it | Pipeline stage |
|---|---|---|---|
| `CLAUDE.md` | Operating rules, status vocabulary, ID prefixes, module list | FDE | Governs all stages |
| `docs/00-sources/` | [CALL] transcript, [REF] analysis, [BKL] backlog. **Never edited** | Client or source owner; FDE only adds new files | Source |
| `docs/01-discovery/` | `business-analysis.md`, `glossary.md`, `stakeholders.md` (stakeholder data is private) | FDE with Claude | Source -> Requirement |
| `docs/02-registers/` | requirements, gap-tracker, decision-log, assumptions-risks, questions-for-client, conflicts. Markdown is the single source of truth | FDE with Claude (registers first, rule 7) | Requirement, Gap/Decision |
| `docs/03-project/` | project-specification, architecture, technology-stack, module-breakdown, implementation-plan, session-handoff | FDE with Claude; FDE approves | Spec (project level) and Plan (overall sequence) |
| `docs/04-specs/` | One Draft spec per module (`Mxx-<name>.md`) and `_cross-spec-audit.md` | FDE with Claude; FDE approves | Spec |
| `docs/05-traceability/` | `matrix.md`: requirement -> module -> spec section -> AC IDs -> task -> test | Regenerated from specs, plans, tasks, tests | Cross-cutting, every stage |
| `docs/06-plans/` | Per-module plans (`Mxx-plan.md`) and `_status.md`. See its README | FDE with Claude, after the spec is Approved | Plan |
| `docs/07-tasks/` | Per-module task lists (`Mxx-tasks.md`) and `_status.md`. See its README | FDE with Claude and the engineers who will build; after the plan | Tasks |
| `docs/08-qa/` | QA strategy and per-module test specs (`docs/08-qa/modules/`) | QA with FDE; written by a separate setup agent | Tests, Acceptance |
| `docs/09-devops/` | DevOps design, environments, CI/CD, runbooks (OR-06 belongs here and in implementation-plan S6) | DevOps with FDE; written by a separate setup agent | Cross-cutting; supports Code and Acceptance |
| `docs/templates/` | module-spec, decision-entry, ingest-checklist, module-plan, task-list, spec-approval-checklist, stage-gate-checklist, change-request | FDE | All stages |
| `.claude/skills/` | `ingest`, `gap-review`, `client-brief` | FDE | Ingest, Gap/Decision, client call prep |

Duplicate copies of the three sources sit at the repo root; ignore them.

## 3. Pipeline and stage gates

Pipeline: Source -> Requirement -> Gap/Decision -> Spec -> Plan -> Tasks -> Tests -> Code -> Acceptance. Every item carries a stable ID and a source reference. Use `docs/templates/stage-gate-checklist.md` to record any gate pass.

| # | Gate | Entry condition | Exit evidence | Approver | Where recorded |
|---|---|---|---|---|---|
| G1 | Ingest | New source file (transcript, email, document, backlog, change request) received | Raw file copied unchanged to `docs/00-sources/`; `docs/templates/ingest-checklist.md` followed; FDE approved the change summary | FDE | Ingest summary in session; checklist in the ingest note |
| G2 | Registers updated | G1 passed | requirements, gap-tracker, conflicts, decision-log, assumptions-risks updated; no status upgraded without a source or explicit decision; conflicts logged, not resolved silently | FDE | `docs/02-registers/` |
| G3 | Client questions approved | G2 passed | `questions-for-client.md` regenerated, answered items removed, every FDE-Default and unvalidated User-Decision listed; FDE approved the list before it goes to the client | FDE (then the client answers) | `docs/02-registers/questions-for-client.md` |
| G4a | Spec Draft -> In review | Spec written to `docs/templates/module-spec.md`; registers current | All sections present; every decision row cites DEC- ID; FDE-Default and User-Decision rows read "assumes X, pending client validation"; matrix row exists | FDE | Spec header `Status:` and section 12 |
| G4b | Spec In review -> Approved | G4a passed; module's blocking audit items fixed | `docs/templates/spec-approval-checklist.md` fully ticked and signed (audit items cleared, interfaces match providers, ACs testable, registers updated, matrix refreshed) | FDE (client validation is separate and not required by rule 3, but is tracked) | Spec section 12 and the completed checklist |
| G5 | Module plan | Spec Approved (state version) | `docs/06-plans/Mxx-plan.md` from `module-plan.md`; entry check cites spec version; estimate re-done per X-10 | FDE | `docs/06-plans/_status.md` |
| G6 | Tasks | Plan exists | `docs/07-tasks/Mxx-tasks.md` from `task-list.md`; every task cites a spec section and AC ID | FDE | `docs/07-tasks/_status.md`; matrix Task column |
| G7 | Tests | Tasks exist (ACs fixed by the Approved spec) | Test spec per module in `docs/08-qa/modules/` covering every AC | FDE with QA | Matrix Test column; `docs/08-qa/` |
| G8 | Code allowed | Spec Approved, plan, tasks and tests exist; definition of ready met (implementation-plan section 9); stage entry gates met (section 5.3: decision, money and legal, offline, and so on, as relevant) | Gate record signed | FDE | Stage-gate checklist; `docs/06-plans/_status.md` |
| G9 | Acceptance against spec | Code complete for the module's tasks | Tests pass against the spec's ACs; matrix updated; audit and configuration points in place; runbook entry (definition of done, implementation-plan section 9) | FDE (client acceptance where the stage requires it, e.g. UAT, pilot gate) | Matrix; `_status.md`; gate record |

Rules of the gates: a gate is passed only with its exit evidence. Gates are sequential per module; modules proceed in the waves of `docs/03-project/module-breakdown.md` section 7. A post-approval spec change uses `docs/templates/change-request.md` and re-opens G5..G7 for what it touches.

## 4. Rules (summary; the authority is `CLAUDE.md`)
1. Never upgrade a status without a source or an explicit user decision (rule 1).
2. Every item cites its source; conflicts go to `docs/02-registers/conflicts.md` (rule 2).
3. Specs use FDE-Default and User-Decision items only with "assumes X, pending client validation" (rule 3).
4. No application code before the module spec is Approved; no detailed module plans before the analysis is approved (rule 4).
5. Use glossary terms (`docs/01-discovery/glossary.md`); no synonyms (rule 5).
6. Stakeholder and personal data are private; refer to roles (rule 6).
7. Registers first, then specs (rule 7). No xlsx copies of registers.
Status vocabulary: Confirmed-Client, User-Decision, FDE-Default, Proposed, Assumption, Pending.

## 5. After each client call
Ingest transcript (`/ingest`) -> update registers -> regenerate `questions-for-client.md` -> FDE approval -> update specs -> refresh the matrix. Prepare the call with `/client-brief`; settle internal gaps with `/gap-review`. Specs already Approved that are touched follow `change-request.md`.

## 6. Cross-cutting documents
- **QA** (`docs/08-qa/`): strategy plus per-module test specs. Test specs are written after the spec is Approved, in parallel with tasks, and referenced from the matrix Test column.
- **DevOps** (`docs/09-devops/`): environments, CI/CD, hosting design, runbooks. Hosting and CI vendor are unknown (G-27). Feeds M01 (NFR-08), stage S1 entry and the rollback gate.
- Neither is a module; neither lets code start before the module spec is Approved.

## 7. Where to look next
- Per-module progress: `docs/06-plans/_status.md`, `docs/07-tasks/_status.md`.
- What blocks approval: `docs/04-specs/_cross-spec-audit.md`.
- Overall sequence, gates, client checkpoints: `docs/03-project/implementation-plan.md`.
