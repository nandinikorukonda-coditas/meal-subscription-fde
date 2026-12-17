# DevOps: Provisioning Checklist (before S1 starts)

Purpose: list what must be decided or obtained before the Foundation stage (S1) can begin, with lead times and what each item blocks.
Status: Proposed, not client-validated. Lead times are the register's own wording; no durations are known or invented. No vendor is chosen.

Sources: implementation-plan 4 (S1 entry), 5.1, 5.2, 7; technology-stack 6.8, 7, 9; G-21, G-27; R-08, R-11, R-12; M01 4.8.6.

## 1. S1 entry conditions (implementation-plan S1)

| Condition | State today |
|---|---|
| M01 and M02 specs Approved | Not yet |
| Environments and hosting decided enough to provision (G-27) | Pending |
| SMS provider onboarding started (R-11) | Not started (needs client entity details, G-21) |

## 2. Decisions needed

| # | Decision | Needed from | Blocks | Register |
|---|---|---|---|---|
| P-01 | Hosting approach: cloud or simpler container host, region, managed PostgreSQL with PITR, managed object storage, secrets store | Client and FDE; existing client environment? | Environments, CI deploy step, backups | G-21, G-27, Q25 |
| P-02 | Repo host and CI vendor | Client/FDE | Branch protection, pipeline | G-21 |
| P-03 | Budget envelope for hosting, monitoring, paging, scans, pen test | Client | Tool choices | G-21 |
| P-04 | Delivery team: size, skills, availability; DevOps role owner | Client/FDE | On-call, approvers, tooling fit (T1..T11) | G-21; technology-stack 12 |
| P-05 | Single client decision-maker and weekly slot | Client | Production approvals for business impact | G-21, [BKL] D-01 |
| P-06 | Task ID convention for commits (ProofHub appears only in [BKL] F-01) | FDE | Repo conventions | X-08 |
| P-07 | Data rules: personal-data region and retention, logs and backups | Client/legal | Region, backup retention, log retention | G-27 |
| P-08 | Recovery targets (RPO, RTO, availability window) | Client | Backup design, DR | Proposed entry in README |
| P-09 | Anonymisation method and owner for staging copies | FDE | Staging data | Proposed entry in README |
| P-10 | Severity threshold for dependency scan; rotation periods | FDE | Gates G10, secrets | Proposed |
| P-11 | Monitoring, error tracking, uptime and paging tools | FDE after budget and region | Observability | G-21, G-27 |

## 3. Accounts and access to obtain

| Item | Lead time (source wording) | Needed by | Register |
|---|---|---|---|
| Hosting account and region | Needed for environments; waits on G-27 | S1 | G-27 |
| Repository and CI accounts | Not stated in sources; depends on P-02 | S1 | G-21 |
| SMS sender and template registration | May take weeks; blocks login for every role | S1 (login) | R-11 |
| Payment provider onboarding (business verification, KYC) | May take weeks; build against sandbox first | S2 | R-12 |
| WhatsApp Business verification and templates | Approval time; fallback SMS plus web push | S5 | R-08 |
| Legal and finance advice on collecting for cooks and prepaid balances | Before S2 build; hard gate before real money | S2 | G-17, G-33, R-03 |
| Object storage and secrets store (inside hosting) | With hosting account | S1 | G-27 |
| Monitoring, error tracking, paging accounts | Not stated | S1 (M01 4.9 needs them) | G-21 |

The provider items start in S0 and need the client's legal entity and budget input (G-21). A technology-stack 6.8 note says starting them is a plan task, but starting depends on G-21.

## 4. Technical validations touching DevOps (technology-stack 9)

| # | Validation | Stage | DevOps relevance |
|---|---|---|---|
| V4 | OTP SMS delivery on target networks | S0/S1 | Sandbox/test numbers in staging |
| V7 | Database-backed queue and scheduler meet daily job needs, no double run on multi-instance deploy | S1 | Worker deployment shape; staging must run 2+ API/worker instances to prove it |
| V2, V3 | Data access and ledger invariants in a real database | S0/S1 | CI PostgreSQL version and extensions |
| V1 | Rider PWA offline on real devices | before S4 | Staging PWA hosting, service-worker update test |

## 5. Ready-to-start checklist (tick when true)

| Item | Done |
|---|---|
| P-01, P-02 decided and recorded as DEC- entries or accepted FDE-Defaults | [ ] |
| Dev, staging, production provisioned empty with separate databases and secrets (AC-25) | [ ] |
| Repository created; protections on `main`; CODEOWNERS roles filled | [ ] |
| Pipeline skeleton runs G1..G3 on an empty module set | [ ] |
| Real PostgreSQL service available to CI | [ ] |
| Secret scan active and self-tested | [ ] |
| Error tracking and uptime check receiving from staging | [ ] |
| Backup and PITR enabled on staging and production databases | [ ] |
| On-duty and approver roles named | [ ] |
| SMS provider onboarding started | [ ] |
| M01 and M02 specs Approved | [ ] |

## 6. What stays blocked if P-01..P-04 stay open

Everything in this folder remains a design. No environment can be created, no pipeline written, no cost estimated (G-21, G-27). Per M01 4.8.6, definitions stay provider-neutral until then.
