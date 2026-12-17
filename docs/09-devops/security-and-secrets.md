# DevOps: Security and Secrets

Purpose: define how secrets, access, dependencies and sensitive data are handled in delivery and operations, and where the security test sits in the plan.
Status: Proposed, not client-validated. Legal obligations (data protection, prepaid balances, GST) are unknown (G-17, G-27, R-03); this document may change when they are answered.

Sources: NFR-03, NFR-04 (Proposed); M01 4.3, 4.6, 4.8.2, 4.9.2, AC-05, AC-25, AC-27; architecture 8.3, 11; technology-stack 7.4; [BKL] F-02, Q-04; implementation-plan S6.

## 1. Secrets

| Rule | Detail | Source |
|---|---|---|
| S-1 | A managed secrets store per environment; no secrets in the repository, container images, build logs or front-end bundles | M01 4.8.2; architecture 11 |
| S-2 | Secrets are injected at runtime by environment, not baked into artefacts, so the same artefact is promoted | Proposed |
| S-3 | Secret scan on every PR and on history (gate G7); a seeded fake secret proves the scan works | AC-25 |
| S-4 | Rotation: scheduled for signing keys and provider keys; immediate on suspected leak or on a departure of anyone with access. Period Pending | Proposed |
| S-5 | Webhook signing secrets verified on every provider callback; per environment | architecture 11 |
| S-6 | Front ends hold only public configuration | architecture 11 |
| S-7 | A leaked secret is a security incident: revoke, rotate, review logs, record | Proposed; runbook stub |

Inventory is in environments.md section 4.

## 2. Access and least privilege

| Area | Rule (Proposed) |
|---|---|
| Production access | Named individuals, role-based, time-bound for break-glass, every access logged; no shared accounts |
| Database roles | Separate application, migration, and read-only roles. The application role cannot update or delete audit rows (AC-05; NFR-03). Migration role used only by the pipeline |
| Pipeline | Deploy credentials per environment; production credentials only available to the approved production job (ci-cd-pipeline.md section 5) |
| Repository | Protected `main`, mandatory review, two-person rule for pipeline and migration changes (repo-and-branching.md) |
| Joiners/leavers | Access removed on departure the same day; periodic review (period Pending) |
| Application roles | Customer, Cook, Rider, Ops, Finance plus ownership checks. Ops and Finance see different screens. Four-eyes approval for payouts and rule changes is a candidate, not assumed (Q20, G-16) |
| Support access to customer data | Through the Ops console with audit, not by direct database queries |
| Rider device | Local storage holds only the day's data; cleared at end of day and on logout (architecture 11) |

## 3. Data protection in operations (NFR-04)

| Data class (architecture 8.3) | Operational handling |
|---|---|
| Identity and contact | Minimised in logs; not copied to non-production unless anonymised |
| Payment | **Assumes** card data never touches Dabba servers (hosted provider flow, Proposed, provider not chosen). Bank/UPI details encrypted at rest, Finance only, never logged (AC-27) |
| Documents | Private bucket area, signed expiring links, Ops approval staff only; excluded from every copy outside production |
| Evidence | Private, linked to order; retention open (G-27) |
| Audit | Append-only (AC-05); restricted read; backup copies carry the same protection |

| Rule | Detail |
|---|---|
| D-1 | TLS everywhere; storage encrypted at rest; field-level protection for bank/UPI and documents (architecture 11) |
| D-2 | Uploads: allowed types and sizes per area; malware scanning of documents is a candidate (technology-stack 4.6, verify) |
| D-3 | Personal data stays in the chosen region; region unknown (G-27, Q25) |
| D-4 | Deletion on request, retention periods and breach-notification duties are unknown (G-27) |

Tension to resolve: audit, ledger and rule data are "never physically deleted" (M01-P9) while deletion of personal data on request is open (G-27). Backups also retain deleted data for their retention period. Logged in README Proposed entries.

## 4. Audit immutability

| Control | Source |
|---|---|
| Application database role has no update or delete on audit tables; test AC-05 | M01 4.3.1 |
| Audit write in the same transaction as the change; failure rolls back both | AC-04 |
| No sensitive values in audit entries; scan AC-27 | M01 4.3.4 |
| Backups of the audit table included in restore drills; after restore, audit integrity is spot-checked | Proposed; AC-28 |
| Direct database administration in production is logged and exceptional | Proposed |

## 5. Dependency and image scanning

| Item | Proposal | Source |
|---|---|---|
| Dependency vulnerability scan | Every PR (G10) and nightly | technology-stack 7.4 |
| Container image scan | On build | technology-stack 7.4 |
| Static analysis | With lint (G2) or separate gate; tool open | technology-stack 7.4 |
| Update policy | Security updates reviewed weekly during build and pilot; severity thresholds and SLAs Pending | Proposed |
| Lockfile and pinned versions | Required for reproducible builds | Proposed |
| Provider SDKs | Only inside adapters (architecture 4.2 rule 7), which limits blast radius | architecture 10 |

## 6. Security testing and review

| Activity | When | Source |
|---|---|---|
| Security review of auth, payments, personal data, access control | S6, before release ([BKL] Q-04) | implementation-plan S6; architecture 11 |
| Penetration test slot | Reserve in S6, after end-to-end test passes (Q-02) and before the pilot. External or internal is open; budget unknown (G-21). A "candidate", not decided | technology-stack 7.4 |
| Findings policy | Closed or explicitly accepted by the FDE and client before S7 | implementation-plan S6 exit |
| Authorisation tests | Role and ownership tests run in CI from S1 | technology-stack 8 |
| Rate limiting on login and webhooks | Verified in staging | architecture 11; M02 |

## 7. Incident handling (security)

| Step | Proposal |
|---|---|
| Detect | Alerts (observability-and-alerting.md) and security log lines |
| Contain | Revoke sessions (Ops can revoke, architecture 11), rotate secrets, disable affected adapter |
| Record | Incident entry with timeline; audit trail preserved |
| Notify | Client decision-maker; any legal notification duty is unknown (G-27) |
| Learn | Review, task for fix, update runbook |

## 8. Open items

| Item | Blocked by |
|---|---|
| Data-protection law applicability, retention, deletion, breach duties | G-27 |
| Managed secrets store and key management product | G-27 |
| Pen-test scope and budget | G-21 |
| Four-eyes approvals | Q20 |
