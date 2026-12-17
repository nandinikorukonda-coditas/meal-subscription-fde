# DevOps: Release and Rollback

Purpose: define how a release reaches production, the migration and rollback policy, and the rehearsal that proves rollback works.
Status: Proposed, not client-validated. Hosting-specific mechanics are deferred (G-21, G-27).

Sources: M01 4.8.3, 4.8.4, 5.9, AC-24; [BKL] F-03, Q-07; NFR-10 (DEC-047, assumes DEC-047 pending client validation); architecture 13; technology-stack 3.3, 7.2; implementation-plan 5.3 (Rollback gate).

## 1. Release steps (engineers; M01 5.9)

| Step | Action | Owner (role) |
|---|---|---|
| 1 | Merge to `main` after gates G1..G10 | Engineer, reviewer |
| 2 | Pipeline builds one artefact and deploys it to staging (G11, G12) | Pipeline |
| 3 | Verify on staging: smoke, release notes, any migration with data effect, any new alert has a runbook stub | Engineer, QA |
| 4 | Record the release candidate: version, migrations, changed modules, rollback type (section 3) | Engineer |
| 5 | Manual production approval (G13) | Release approver |
| 6 | Pipeline applies migrations, then deploys API and worker, then front ends (G14) | Pipeline |
| 7 | Post-deploy check: health, job visibility, error rate, daily job state | Engineer on duty |
| 8 | Tag release; notify Ops of user-visible change | Engineer, FDE |

Timing rule (Proposed): no production release between the cutoff and delivery deadline on a working day, and none while an Ops alert for a daily job is open. Times are rules, values Pending (G-29); until set, the rule reads "avoid the working day's operating window".

## 2. What needs a release and what does not

| Change | Needs release | Source |
|---|---|---|
| Rule value (cutoff, commission %, tiers, holiday, working weekdays) | No. Ops edits with effective date and audit (AC-23) | NFR-10; M01 5.1 |
| New rule definition, rule type, validation | Yes | M01 4.1 |
| Translation text | Yes (resources ship with the build); Hindi key check applies | M01 4.7 |
| Re-drive a parked event or re-run a job for a business date | No; operational action by role | M01 4.5.4, 4.5.11 |
| Rider PWA | Yes; update applies on next open, never mid-route | architecture 13; technology-stack 3.3 |

## 3. Migration policy (Proposed)

| Rule | Detail | Source |
|---|---|---|
| M-1 | Migrations are hand-reviewed SQL, versioned, applied only by the pipeline; never by hand in any shared environment | M01 4.8.4, AC-24 |
| M-2 | Expand then contract: release N adds (nullable columns, new tables, new indexes created without long locks); release N+1 removes what N no longer uses | technology-stack 7.2 |
| M-3 | Release N-1 code must run against release N schema, so the application can be rolled back without a schema rollback | follows from M-2; Proposed |
| M-4 | Applied migrations are never edited; a fix is a new migration | Proposed; G8 |
| M-5 | Destructive steps (drop, type change, bulk update) need a separate release from the code that stops using the data, and a verified backup/restore point immediately before | Proposed |
| M-6 | Money, audit and rule data are never deleted or rewritten by a migration; corrections are new rows/reversals | architecture P2, M01-P9 |
| M-7 | Long data backfills run as jobs (idempotent, re-runnable per M01 4.5.11), not inside the deploy | Proposed |
| M-8 | The seed migration loads only non-Pending initial versions (AC-29) | M01 5.11 |

## 4. Rollback policy

| Situation | Action |
|---|---|
| Failed post-deploy check, code defect, schema compatible (M-3) | Redeploy the previous artefact through the pipeline (one step); no database change |
| Defect after an additive migration | Same as above; the extra column/table stays |
| Migration failed midway | Pipeline halts; transaction-safe migrations roll back themselves; otherwise restore from the pre-release restore point (backup-restore-dr.md) after a decision by the engineer on duty and FDE |
| Data corruption or bad destructive step | Point-in-time restore into a new database and reconcile, not an in-place overwrite, because money data is append-only |
| Wrong rule value | Not a release: schedule a new version or cancel a Scheduled version (M01 5.2); current versions cannot be cancelled, so a correcting version with a new effective date is used |
| Bad rider PWA build | Publish the previous build as a new version; riders pick it up on next open (a new, higher version, not a deletion) |
| Manual fallback | The old way of running lunch (WhatsApp coordination) remains available until the pilot gate says otherwise | implementation-plan 5.3 Rollback gate, [BKL] Q-07 |

Rollback authority: the release approver role or the engineer on duty may roll back without further approval. Who fills those roles is Pending (G-21).

## 5. Rollback rehearsal (AC-24)

| Item | Proposal |
|---|---|
| When | Once in staging before the first production release (S1 exit), then before any release that carries a destructive migration, and at least once in S6 against a production-shaped data set |
| What is rehearsed | (a) deploy release N, (b) deploy N-1 over it, (c) confirm app, jobs and worker run, (d) restore a pre-migration restore point into a fresh database and confirm app starts against it |
| Pass | No data loss for committed records; jobs resume; outbox events not lost or doubled (M01 AC-16 semantics); time taken is recorded and compared with the Proposed recovery targets |
| Evidence | Dated record kept in the release log; failures become tasks |
| Gate | Implementation-plan Rollback gate: no production release without rehearsed rollback and a manual fallback |

## 6. Release log (Proposed)

One entry per release: version, date, approver role, migrations, changed modules, gates result, rollback type, outcome. Kept in the repository or tracker; not in the registers.

## 7. Open items

| Item | Blocked by |
|---|---|
| Deployment mechanism (container platform, blue/green vs rolling) | G-21, G-27 |
| Approver and on-duty roles | G-21 |
| Operating-window times for the release freeze | G-29 |
| Whether Ops need an in-app notice of release windows | M13/M15 specs |
