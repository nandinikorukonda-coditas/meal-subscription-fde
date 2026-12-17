# DevOps Design Workspace (docs/09-devops)

Purpose: index of the Proposed delivery and operations design for Dabba (environments, repository, pipeline, release, observability, security, recovery, runbooks, provisioning).
Status: Proposed, not client-validated. Design in markdown only; no application code, pipeline definitions, container files or infrastructure code (CLAUDE.md rule 4).

## 1. Scope

Covers delivery and operations for the modular monolith (DEC-003; assumes DEC-002 and DEC-003, pending client validation): API and worker processes, four front ends (customer, cook, admin, rider PWA), PostgreSQL, object storage.
Anchors: M01 4.8 (delivery platform, boundary enforcement), 4.9 (monitoring), 5.9 (release), section 8 (NFRs), AC-22 and AC-24..AC-28; NFR-08, NFR-09, NFR-10; architecture 4.2, 11, 13, 14; technology-stack 7, 9; implementation-plan stages S0..S7.

Not covered: module designs (docs/04-specs), QA plans (docs/08-qa), module plans and tasks (docs/06-plans, docs/07-tasks), provider selection.

## 2. Documents

| File | Content |
|---|---|
| `environments.md` | Dev, staging, production; data and anonymisation rules; secrets inventory; parity |
| `repo-and-branching.md` | Monorepo layout mapped to M01..M15; allowed-call table; boundary rules; branch/PR rules; review ownership; definition-of-done hooks |
| `ci-cd-pipeline.md` | Gates G1..G14, what fails the build, mapping to M01 ACs |
| `release-and-rollback.md` | Release steps, migration and rollback policy, rehearsal, what needs no release (NFR-10) |
| `observability-and-alerting.md` | Logs, correlation ID, error tracking, uptime, job alerts, engineer vs Ops alerts, paging |
| `security-and-secrets.md` | Secrets, access, scanning, personal/payment data, audit immutability, pen-test slot |
| `backup-restore-dr.md` | Backups, PITR, restore drill, Proposed recovery targets |
| `runbooks/README.md` | Runbook index, template, stub titles |
| `provisioning-checklist.md` | What must be decided or obtained before S1 |

## 3. M01 acceptance criteria coverage

| AC | Where addressed |
|---|---|
| AC-22 boundary check fails build | ci-cd-pipeline G3; repo-and-branching 3, 4 |
| AC-24 CI to staging, approved prod, rehearsed rollback, migrations by pipeline | ci-cd-pipeline G6, G8, G11, G13; release-and-rollback 3, 5 |
| AC-25 separate databases and secrets, secret scan | environments 1, 2, 4; ci-cd-pipeline G7; security-and-secrets 1 |
| AC-26 error tracking, uptime, failed job visibility | observability-and-alerting 2, 3 |
| AC-27 log redaction scan | ci-cd-pipeline G9; observability-and-alerting 2.1 |
| AC-28 restore drill | backup-restore-dr 4 |

## 4. What is blocked on G-21 and G-27

| Blocked item | Because | Consequence |
|---|---|---|
| Hosting, cloud, region, managed services | Budget, existing environment, data-location rules unknown (G-21, G-27, Q25) | Environments cannot be provisioned; design stays provider-neutral (M01 4.8.6) |
| CI vendor, repo host, runners | G-21 | Pipeline cannot be written; gates are described by behaviour only |
| Monitoring, error tracking, paging tools | Budget, region, data location | Observability cannot be set up; thresholds untested |
| Secrets store, backup retention, log retention | G-27 (retention, deletion, region) | Policy periods stay Pending |
| On-call, approver roles, escalation | Team size, skills, single decision-maker unknown (G-21) | "Who gets paged" is a role, not a rota |
| Pen test scope and cost | Budget (G-21) | Slot reserved in S6, not scoped |
| Recovery targets | Not client-set | Placeholders only (backup-restore-dr 1) |

Nothing in this folder is a decision. Only DEC-002 and DEC-003 are decided, and they are themselves User-Decisions pending client validation. Everything else is Proposed or FDE-Default once the FDE accepts it.

## 5. Status of content

| Content | Status |
|---|---|
| Gates, policies, roles, rehearsals, runbook list | Proposed |
| Numeric values (RPO 15 min, RTO 4 h, p95 500 ms, 99.5%) | Proposed, copied from architecture 12 and M01 section 8; not client-set |
| Vendors and products | None named; open |
| Source facts quoted | Cited inline to M01, architecture, technology-stack, [BKL], requirements |

## 6. Proposed register entries

Not applied. Registers are owned elsewhere (CLAUDE.md rule 7); the FDE decides whether to add them. IDs are suggestions; use the next free number.

### 6.1 Gaps (gap-tracker)

| Suggested | Module | Gap wording | Source |
|---|---|---|---|
| G-new-1 | M01 | Recovery targets (data loss, restore time, availability) have never been put to the client. The 15 minutes and 4 hours in architecture 12 and M01 section 8 are FDE placeholders, and both cite NFR-03, which in requirements.md is the audit-log requirement. No requirement carries recovery targets | architecture 12; M01 section 8; requirements NFR-03; backup-restore-dr 1 |
| G-new-2 | M01 | Anonymisation of production data for staging has no method or owner; also whether any production copy is permitted for the restore drill (AC-28 needs a staging copy that holds real personal data) | technology-stack 5; environments 3 |
| G-new-3 | M01 | DevOps roles undefined: who is on duty during the operating window, who approves production release (AC-24), who may break-glass into production | G-21; M01 AC-24; observability 5 |
| G-new-4 | M01 | Retention versus deletion on request: audit, ledger and rule data are never physically deleted (M01-P9) but personal data deletion is open, and backups retain deleted data for the retention period. Extends G-27 | M01 6.4; G-27; security-and-secrets 3 |
| G-new-5 | M01 | M01 4.8.5 and AC-22 omit the architecture 4.2 rule 7 boundary "providers only through adapters". Add as a build check or record that it is review-only | architecture 4.2 rule 7; M01 4.8.5 |
| G-new-6 | M01 | M01 4.8.3 lists the CI checks but omits the missing-Hindi-key check that 5.9, section 8 and AC-21 require; and no spec covers migration check, dependency/image scan or redaction scan as CI gates (AC-27 only says "a log scan") | M01 4.8.3, 5.9, 8; ci-cd-pipeline G4, G8..G10 |
| G-new-7 | M01 | Backup-failure and stale-backup alerts are listed in architecture 14 but absent from M01 4.9 | architecture 14; M01 4.9 |
| G-new-8 | M01 | Release timing rule: no definition of when production releases are barred (operating window times are Pending) | G-29; release-and-rollback 1 |

### 6.2 Risks (assumptions-risks)

| Suggested | Risk | Mitigation proposed |
|---|---|---|
| R-new-1 | S1 start slips because hosting, repo host and CI are undecided (G-21, G-27), which blocks AC-24 and AC-25 | Decide P-01..P-04 (provisioning-checklist) in S0; keep provider-neutral until then |
| R-new-2 | Single-region launch cannot meet the Proposed RTO in a region outage | Accept with manual fallback or store backups in a second region, depending on G-27 |
| R-new-3 | Staging copy for the restore drill holds real personal data, a data-protection exposure | Restricted access and destruction after the drill; or drill on synthetic data at production size and verify PITR separately |
| R-new-4 | Production released during the operating window harms the daily lunch promise | Release freeze rule once G-29 times exist |
| R-new-5 | Alert response depends on a small team: one engineer on duty is a single point of failure | Named secondary; decided with G-new-3 |

### 6.3 Questions for the client (questions-for-client)

| Suggested | Question | Why |
|---|---|---|
| Q-new-1 | How much data loss and how long an outage is acceptable for orders and wallet balances? (Placeholders: 15 minutes and 4 hours) | G-new-1 |
| Q-new-2 | Do you have an existing cloud account, region preference, repository or CI tool we must use? | G-21, G-27 (extends Q25) |
| Q-new-3 | Who on your side approves a production release and who is contacted when the daily cycle fails? | G-new-3, G-21 |

### 6.4 Conflicts (conflicts)

| Suggested | Conflict | Sources |
|---|---|---|
| X-new-1 | Recovery targets cite NFR-03 (audit log) in architecture 12 and M01 section 8; the requirement does not mention recovery | requirements NFR-03; architecture 12; M01 section 8 |
