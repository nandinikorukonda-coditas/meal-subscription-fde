# Test entry and exit criteria

Purpose: state, per stage S0..S6 (and S7 pilot), what testing needs before it starts and must show before the stage ends, plus the Definition of Done for a module.
Status: Proposed, not client-validated.

Sources: `implementation-plan.md` sections 4, 5.3, 9. These criteria add testing detail to the plan's stage gates; they do not replace them. Stage entry and exit in the plan remain the master. Gate roles Pending (see `uat-and-pilot-plan.md`).

## 1. Common rules

1. Test design for a module starts only when its spec is Approved (CLAUDE.md rule 4; P-1).
2. Every spec decision used by a test is flagged "assumes X, pending client validation" where it is an FDE-Default or User-Decision (rule 3).
3. A stage cannot exit with an open Sev 1 or Sev 2 defect on its modules, or with an AC that has no passing case, unless the FDE records an accepted exception as a DEC- entry.
4. Exit evidence: AC-to-case table with results, defect list by kind, matrix columns updated, environment and build identifiers.

## 2. By stage

| Stage | Test entry (additional to plan's entry) | Test exit (evidence the plan's exit criteria are met) |
|---|---|---|
| S0 Validate and decide | Strategy documents reviewed by FDE. No code, so no test execution. Fakes and device-lab list drafted | V1 started (rider offline spike) with pass condition recorded; V2 and V3 spike tests designed on the candidate data-access approach; V4, V5 test plans (OTP delivery, provider capabilities) ready; worked money scenarios prepared for CP1 |
| S1 Foundation (M01, M02) | M01, M02 specs Approved; CI with real PostgreSQL available; fake clock, storage, SMS adapters exist; test tool selection recorded as a DEC- | M01 AC-01..AC-29 and M02 AC pass, including the S9 config case (M01 AC-23), boundary-check seeded violations (AC-22), outbox and idempotency (AC-16..18), restore drill (AC-28), secrets and log sentinel scans (AC-25, AC-27); one user per role logs in with OTP in staging; English and Hindi on the shell; V4 result; baseline test pipeline in place ([BKL] Q-01) |
| S2 Catalogue and ledger (M03, M04, M09 first part) | M09 spec Approved with wallet semantics (X-11, G-25); V2 and V3 results; provider sandbox access (R-12) and payment fake adapter | Ledger invariants proved by tests including bypass-the-application-check, reversals, property tests; sandbox payment credits wallet via ledger; 50 identical webhooks post once; unbalanced posting rejected by the database (S4); cook onboarding to menu to listing scenario passes |
| S3 Subscription core (M05, M06, M09 wallet views) | Specs Approved; defaults for G-28, G-31, G-32 recorded; CP2 held; contract suites M05/M04/M03 and M06/M05/M09 unblocked | M05 concurrency suite passes at repeat count (S1, V2 pass); all-or-nothing and group batches; order generation re-runnable (M05 AC-16); subscribe-pay-reserve-generate scenario; group member exit calculation (M09 AC-19); settlement status never set by the system alone (DEC-021, assumes pending client validation) |
| S4 Delivery loop (M08, M07, M09 charge on delivery) | Specs Approved; V1 passed or fallback agreed; G-29 and G-26 defaults recorded; device lab and field location ready | M08 device cases pass on real phones (AC-08, AC-09) and the field test is done (S3); duplicate and conflicting command cases; delivered meal debits wallet and creates cook earning and commission (S8); skip, pause and redirect obey cutoff and a cutoff change needs no release (S9); second end-to-end slice passes |
| S5 Exceptions, money close, Ops control (M11, M12, M13, M15, M09) | Specs Approved; CP4 held; notification fake adapters; seeded provider settlement files | Cook cancellation produces replacement or refund plus compensation with no manual call (S2); alerts appear for the S6 exception list before customer report (S6); complaint traceable to meal, cook, rider, time, evidence and no automatic charge-back (S7; assumes DEC-041, pending client validation); weekly payout balances and reconciliation flags the seeded mismatch (S4); event catalogue vs consumer tests pass (audit item 18) |
| S6 Growth and hardening (M14, QA) | M14 spec Approved; all earlier modules Done; staging sized per load plan | Second trial blocked or reviewed (S5); end-to-end subscribe, deliver, payout in staging ([BKL] Q-02); security review closed ([BKL] Q-04); load meets the Proposed targets or targets are revised and recorded ([BKL] Q-05); UAT done, blocking issues fixed ([BKL] Q-06); all S1..S9 have a passing system-level case; training and runbooks exist ([BKL] Q-08) |
| S7 Pilot | Gates in plan 5.3 passed; rollback rehearsed; restore drill done; reconciliation seeded-mismatch test passed | Plan S7 exit (daily review, S1..S9 on production data, zero or explained reconciliation difference) |

## 3. Gates and the tests behind them

| Gate (plan 5.3) | Test evidence |
|---|---|
| Spec gate | Approved spec recorded in matrix before any case is designed |
| Decision gate | Each case relying on a default carries the "assumes" line; list reviewed by FDE |
| Money and legal gate | M09 AC suite and ledger property tests green; S4 and S8 system cases green; reconciliation test with seeded mismatch; restore drill; provider rehearsal in sandbox; G-17 and G-33 answered (not a test) |
| Offline gate | V1 pass and field test pass |
| Alert gate | S6 alert scenarios pass |
| Rollback gate | Rollback rehearsed in staging (M01 AC-24); manual fallback documented |
| Pilot gate | UAT signed; pilot scope agreed (not a test) |

## 4. Definition of Done for a module

A module is Done for testing when all hold (extends plan section 9; the plan's list remains the master):

1. Spec is Approved and its version is recorded in the module test specification header.
2. The module test specification exists; every AC has at least one case; every case cites an AC and a requirement ID (conventions CV-1, CV-2); no case Blocked without a register ID.
3. All cases pass on the release candidate build: L1, L2, applicable L3 and L4, and L5 or L6 where the spec marks them.
4. Contract suites for each provided edge pass and the boundary check passes (M01 AC-22).
5. High-risk areas that apply (money, capacity, offline, idempotency, effective dating, languages) have their extra cases and they pass.
6. English and Hindi checks pass for every user-visible string of the module.
7. No open Sev 1 or 2; Sev 3 and 4 listed and accepted by the FDE.
8. Traceability matrix updated (Task and Test columns); module status table in `modules/README.md` updated.
9. Audit points and configuration points tested; rules documented; runbook entry exists (plan section 9).
10. Every FDE-Default or User-Decision relied on is listed under "open dependencies" with "assumes X, pending client validation".
11. Sign-off section completed (QA lead, FDE; engineering lead).
