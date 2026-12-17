# DevOps: CI/CD Pipeline Design

Purpose: define the pipeline stages and gates, what fails the build, and how each gate maps to M01 acceptance criteria.
Status: Proposed, not client-validated. CI vendor and repo host unknown (G-21, G-27); the design is vendor-neutral. No pipeline definition is written here (CLAUDE.md rule 4).

Sources: [BKL] F-03, Q-01, Q-07; NFR-08, NFR-09; M01 4.8.3, 4.8.4, 5.9, AC-22, 24, 25, 26, 27, 28; technology-stack 7.2, 7.4, 8; architecture 4.2.

## 1. Flow

```
PR opened ->  G1..G10 (pre-merge)  -> merge to main -> build once -> G11 deploy staging -> G12 smoke
          -> G13 manual production approval -> G14 deploy production -> post-deploy check
```

Principles (Proposed): build the artefact once and promote the same one; the pipeline is the only thing that deploys and the only thing that applies migrations (M01 4.8.4, AC-24); a gate that cannot run fails closed.

## 2. Gates

| Gate | Stage | What it checks | Fails the build when | M01 AC / source |
|---|---|---|---|---|
| G1 | Build | Back end and four front ends compile, type-check, shared packages build | Any compile or type error | [BKL] F-03; T1 strict mode (Proposed) |
| G2 | Lint | Style and static rules | Any violation | [BKL] F-03 |
| G3 | Module-boundary check | Rules B1..B7 in repo-and-branching.md 4: public-interface imports, table ownership, allowed-call table, no cycle, money only via M09, rules only via `ConfigService`, time only via `Clock` | Import of internals, cross-module table access, undeclared call (e.g. M05 to M06), cycle, direct clock use, rule value not read via `ConfigService` | AC-22, AC-15; M01 4.8.5; DEC-050 |
| G4 | i18n key check | Every key used in user-visible code has an English and Hindi value | Missing Hindi value | AC-21; M01-P7 (Proposed); M01 5.9 |
| G5 | Unit tests | Domain rules, state machines | Any failure | [BKL] Q-01; architecture P3, P5 |
| G6 | Integration tests on real PostgreSQL | Constraints, transactions, concurrency, idempotency, outbox, job runner. A substitute database is not allowed | Any failure, or the run used a non-PostgreSQL substitute | AC-01..AC-21 and others (all M01 tests run on real PostgreSQL, M01 section 10); M01 4.8.3 |
| G7 | Secret scan | Repository history diff and build output, including front-end bundles | A detected secret, including a seeded fake one used to prove the scan | AC-25; M01 4.8.2 |
| G8 | Migration check | Migrations are SQL, versioned, apply cleanly on an empty database and on the previous release's schema; no edits to already-applied files; destructive steps flagged for review; expand-then-contract respected | Failed apply, edited applied migration, unflagged destructive change | AC-24; M01 4.8.4; technology-stack 7.2 |
| G9 | Log and audit redaction scan | After a test run that handles seeded sentinel values (fake OTP, token, bank number), none appear in logs or audit entries | Any sentinel found | AC-27; M01 4.9.2 |
| G10 | Dependency and image scan | Known vulnerabilities in dependencies and container image | Findings above an agreed severity threshold (threshold Pending) | technology-stack 7.4; [BKL] Q-04 (not in M01 ACs) |
| G11 | Deploy to staging | Pipeline applies migrations, deploys API and worker roles, publishes front ends | Failed migration or deploy, which also stops promotion | AC-24; M01 4.8.3 |
| G12 | Smoke test on staging | Health endpoint, login stub, one rule read, one job run record, seeded error appears in error tracking | Any failure | AC-26 partly; M01 4.9 |
| G13 | Manual production approval | A named approver (role) confirms: staging green, release notes, migration review, rollback plan, no open alert | No approval recorded | AC-24; M01 4.8.3, 5.9; [BKL] Q-07 |
| G14 | Deploy production and post-deploy check | Migrations, deploy, health and job-visibility check; automatic stop if the check fails | Failed check triggers the rollback decision (release-and-rollback.md) | M01 5.9 |

Scheduled (not per-PR) pipeline jobs, Proposed: nightly dependency scan; periodic restore drill in staging (AC-28, backup-restore-dr.md); weekly seeded-secret and seeded-sentinel self-test so the scans are known to work.

## 3. What fails the build (summary)

Boundary violation or cycle; failing unit or integration test; missing Hindi key; secret detected; redaction sentinel found; migration that does not apply or edits history; vulnerability above threshold. This matches M01 section 8 "Build integrity" and extends it with G8..G10, which are Proposed additions not listed in M01 (README Proposed entries).

## 4. M01 AC coverage

| AC | Satisfied by |
|---|---|
| AC-22 | G3 (with one seeded violation per rule kept as a self-test) |
| AC-24 | G6, G8, G11, G13 plus a rehearsed rollback (release-and-rollback.md section 5) |
| AC-25 | G7, plus environment separation in environments.md |
| AC-26 | G12 and observability-and-alerting.md |
| AC-27 | G9 |
| AC-28 | Scheduled restore drill, backup-restore-dr.md |
| AC-21 | G4 |
| AC-15 | G3 |

## 5. Pipeline permissions (Proposed)

| Role | Permission |
|---|---|
| Engineer | Open PRs; cannot bypass gates; cannot deploy |
| Reviewer | Approve PRs |
| Release approver (role) | Approve G13; cannot be the sole author of the release's changes |
| DevOps role | Maintain pipeline; no production data access |

Pipeline deploy credentials are per environment (environments.md section 4). Pipeline-definition changes follow the same PR path and review ownership.

## 6. Dependencies on unknowns

| Needs | Blocked by |
|---|---|
| CI vendor, runners, caching, cost | G-21, G-27 |
| Where the secret store lives | G-27 |
| Test data and PostgreSQL service for G6 | None; any real PostgreSQL works |
| Severity threshold for G10 | FDE decision |
| Approver roles for G13 | Team structure, G-21 |
