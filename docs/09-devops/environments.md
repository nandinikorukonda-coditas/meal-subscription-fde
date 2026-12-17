# DevOps: Environments

Purpose: define the three environments, what data and secrets each may hold, and how closely they must match.
Status: Proposed, not client-validated. Hosting, cloud and budget are unknown (G-21, G-27), so nothing here names a vendor.

Sources: [BKL] F-02; NFR-08; M01 4.8.2, AC-25; architecture 11, 13; technology-stack 5, 7.2.

## 1. Environment table

| Aspect | Development | Staging | Production |
|---|---|---|---|
| Purpose | Engineers build and run tests | Pre-release validation, rollback rehearsal, restore drill, UAT, load test | Real cooks, riders, customers, Ops, Finance |
| Deploy trigger | Local or ephemeral, per engineer | Automatic on merge to main (M01 4.8.3, AC-24) | Manual approval after staging passes (M01 4.8.3) |
| Database | Own per engineer or per CI run, disposable, real PostgreSQL (DEC-003) | Own, persistent | Own, persistent, backups with PITR (architecture 13) |
| Secrets | Dev-only values; no shared real credentials | Staging-only values | Production-only values, smallest possible access |
| Providers (payment, SMS, WhatsApp, maps) | Fakes and sandbox only | Provider sandbox/test mode only | Live accounts |
| Data | Synthetic only | Synthetic or anonymised copy (section 3) | Real |
| Sizing | Minimal | Same shape as production, smaller size (technology-stack 7.2) | Sized for DEC-001 scale (assumes 50 cooks, 2,000 subscribers, pending client validation) |
| Observability | Local logs | Full: error tracking, uptime, job visibility (M01 AC-26) | Full, plus paging (observability-and-alerting.md) |
| Who may deploy | Engineers | Pipeline only | Pipeline only, after approval |
| Who may access the database by hand | Owner engineer | Named engineers, audited | Break-glass only, logged, no routine access |

Backend runs as two roles from one artefact: API process and worker process (architecture 4.1). Every environment runs both.

## 2. Separation rules (Proposed)

| # | Rule | Source |
|---|---|---|
| E1 | One database per environment; no environment can connect to another's database | M01 4.8.2, AC-25 |
| E2 | Secrets per environment, kept in a secrets store, never in the repository or in front-end bundles | M01 4.8.2; architecture 11 |
| E3 | Staging and development never hold live provider credentials; production never holds sandbox credentials | FDE-Default for clarity; assumes payment/SMS providers expose sandboxes (V5, V4; verify) |
| E4 | Outbound messages from non-production go only to test numbers or a sink, so no real customer is messaged | Proposed; protects NFR-04 |
| E5 | Webhook endpoints exist per environment with their own signing secrets | architecture 11 (public endpoints: webhooks and login) |
| E6 | Server clock UTC, business logic IST, in every environment | architecture 13, A-07 |
| E7 | The first-seed migration and launch-readiness report run the same way in every environment (M01 5.10, 5.11, AC-29) | M01 |

## 3. Data rules

| Question | Proposal | Status / source |
|---|---|---|
| Production data in development | Never | Proposed; technology-stack 5 "no production data in dev or staging unless anonymised"; NFR-04 |
| Production data in staging | Not by default. Allowed only as an anonymised copy made by an approved, repeatable job, with Ops/FDE sign-off | Proposed; method unspecified in sources |
| What anonymisation must cover | Phone, name, addresses, bank/UPI details, document and photo references, free text in complaints and handoff notes; cook and rider documents never copied | Proposed from architecture 8.3 classes |
| Referential and money integrity after anonymisation | Ledger must still balance; identifiers stay opaque (M01-P9) | Proposed; M01 6.4 |
| Restore drill target | Staging copy (AC-28). The restored copy holds production data and is therefore access-restricted and destroyed after the drill | Proposed; see backup-restore-dr.md |
| Synthetic seed | A seed set covering all five roles, a holiday calendar, rules with versions, a few cooks near capacity | Proposed; supports AC-01..AC-29 and the QA workspace |
| Retention and deletion on request in non-production | Open | G-27, Q25 |
| Test phone numbers | A reserved set of test numbers for OTP in staging | Proposed; assumes Indian (+91) numbers only, A-11 |

## 4. Secrets per environment (inventory, no values)

| Secret class | Dev | Staging | Prod | Notes |
|---|---|---|---|---|
| Database credentials (application role, migration role, read-only role) | own | own | own | Application role cannot update/delete audit rows (M01 AC-05) |
| Session/token signing keys | own | own | own | M02 |
| Payment provider keys and webhook signing secret | sandbox | sandbox | live | Provider not chosen (T14) |
| SMS provider key | fake | sandbox/test | live | T15 |
| WhatsApp provider credentials | none | sandbox if available | live | T16; R-08 |
| Object storage credentials | local fake | own bucket | own bucket | Three areas: documents, evidence, media (M01 4.6.2) |
| Error tracking and monitoring ingest keys | optional | own project | own project | Vendor open |
| Pipeline deploy credentials | none | staging only | prod only, approval-gated | |

Policy for storage, rotation and access is in security-and-secrets.md.

## 5. Parity

| Dimension | Must match production | May differ |
|---|---|---|
| PostgreSQL major version and extensions | Yes (exclusion-style constraint extension for rule versions, if used; verify) | Size, replica count |
| Migrations | Same files, same order, same pipeline | None |
| Artefact | The exact image/build promoted from staging | Environment configuration only |
| Job schedules (IST) | Yes | Frequency may be accelerated for tests, by a test-only setting |
| Rules configuration | Same definitions; staging values may differ | Values, tagged as test |
| Provider adapters | Same code path | Sandbox endpoints |
| Service worker versioning for the rider PWA | Yes | |

One build, promoted, not rebuilt per environment (Proposed; see ci-cd-pipeline.md).

## 6. Open items

| Item | Blocked by |
|---|---|
| Cloud, region, managed services, environment provisioning method | G-21, G-27, Q25 |
| Whether an existing client engineering environment must be reused | G-21 ([REF] 7) |
| Anonymisation method and owner | Proposed register entry in README.md |
| Number of staging environments needed for UAT with pilot cooks and riders | Pilot plan (G-36) |
