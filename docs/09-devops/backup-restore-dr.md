# DevOps: Backup, Restore and Disaster Recovery

Purpose: define backup coverage, point-in-time recovery, the restore drill that proves it, and recovery targets.
Status: Proposed, not client-validated. Recovery targets are Proposed placeholders; the client has given none. Provider capabilities are unknown (G-27).

Sources: architecture 12, 13, 14; M01 section 8 (Recovery row), AC-28, 4.3, 4.6; technology-stack 5 ("Backups"); NFR-03 (see conflict note); implementation-plan 5.3.

## 1. Recovery targets (Proposed placeholders)

| Target | Value | Status |
|---|---|---|
| RPO (maximum data loss) | 15 minutes, via point-in-time recovery | Proposed (architecture 12; M01 section 8). Not client-set |
| RTO (restore time) | 4 hours | Proposed (same). Not client-set |
| Availability in operating window | 99.5% between cutoff and delivery deadline on working days (times Pending, G-29) | Proposed (architecture 12) |
| Manual fallback | The old way of running lunch during an outage | implementation-plan 5.3 |

These are placeholders to confirm with the client once the cost of downtime and data loss is understood. Money data and wallet balances make a tighter RPO a possible ask. Note: M01 and architecture cite NFR-03 for recovery, but NFR-03 in requirements.md is the audit-log requirement (README Proposed entries).

## 2. What is backed up

| Asset | Method (Proposed) | Notes |
|---|---|---|
| PostgreSQL (all modules, incl. ledger, audit, outbox, idempotency, job runs) | Automated full backups plus continuous log archiving for PITR | architecture 13; technology-stack 5. Only production and staging are backed up; dev is disposable |
| Object storage (documents, evidence, media) | Versioning or replication plus periodic copy; documents area stricter | Retention open (G-27) |
| Secrets | Held in the secrets store with its own recovery path; not in database backups | Proposed |
| Pipeline and infrastructure definitions | Kept in the repository | Proposed |
| Container images and artefacts | Retain the last N releases for rollback; N Pending | release-and-rollback.md |
| Repository | Provided by the repo host; secondary mirror optional | Host unknown (G-21) |
| Monitoring and logs | Not a recovery dependency | Proposed |

Backups live in a separate failure domain from the primary database (separate account/region choice open, G-27 region constraints).

## 3. Backup operations

| Item | Proposal |
|---|---|
| Schedule | Full backup daily; log archiving continuous. Times outside the operating window |
| Retention | Period Pending; must reconcile with personal-data deletion duties (G-27) |
| Encryption | At rest and in transit, keys managed separately from data |
| Monitoring | Alert if the last successful backup or last archived log segment is older than a threshold (observability-and-alerting.md) |
| Access | Restore rights limited to named roles; every restore logged |
| Pre-release restore point | Before any release with a destructive migration (release-and-rollback.md M-5) |

## 4. Restore drill (AC-28)

| Item | Detail |
|---|---|
| Acceptance (M01) | A point-in-time restore into a staging copy succeeds within the Proposed recovery target |
| Frequency | Before first production release; after any change to backup method; then at least quarterly (Proposed); once in S6 against a production-shaped data set |
| Procedure | (1) pick a target time inside the retention window, (2) restore into a new, isolated database, (3) run the migration check and start the application read-only against it, (4) validate invariants below, (5) record elapsed time, (6) destroy the copy |
| Validation checks | Ledger postings balance; rule versions have no overlap; audit row counts match around the target time; outbox and idempotency tables present; job-run history consistent; sample of object-storage references resolves |
| Pass | Restore completes within RTO; data loss at most RPO against a known marker (a heartbeat row written periodically is a Proposed way to measure it) |
| Data handling | The restored copy holds production personal data: restricted access, not shared with non-authorised staff, destroyed after the drill (environments.md section 3) |
| Evidence | Drill report with times and defects; defects become tasks |

## 5. Disaster scenarios (Proposed)

| Scenario | Response | Runbook |
|---|---|---|
| Database corruption or bad migration | PITR to a new instance, reconcile the gap, switch over | To be written |
| Region or provider outage | Cannot be met by a single-region launch (architecture 13); response is the manual fallback and restoring in another region within the RTO only if backups are stored there. Decision depends on G-27 and cost | To be written |
| Accidental deletion of storage objects | Restore from versioning | To be written |
| Lost secrets store | Re-issue provider and signing secrets, rotate | To be written |
| Pipeline or repo host outage | No releases; production keeps running | Not a DR event |
| Provider outage (payment, SMS, WhatsApp) | Adapter fallback (architecture 10; SMS plus web push if WhatsApp fails); not a restore | Per M13/M09 specs |

## 6. After a restore

Money and event consistency: re-run reconciliation against the payment provider for the gap window; replay or re-request provider webhooks if supported (verify), relying on idempotency keys (DEC-036, assumes pending client validation); re-run daily jobs for affected business dates (idempotent per M01 4.5.11); tell Ops what data window was affected.

## 7. Open items

| Item | Blocked by |
|---|---|
| Hosting, region, managed-database PITR capability | G-21, G-27 |
| Client-agreed RPO, RTO and availability | Client call (new question suggested in README) |
| Retention versus deletion on request | G-27 |
