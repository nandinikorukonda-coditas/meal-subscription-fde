# Non-functional testing

Purpose: define how each non-functional requirement (NFR-01..NFR-10) and the high-risk technical validations are tested.
Status: Proposed, not client-validated.

Sources: `requirements.md` NFR-01..10, `architecture.md` section 12 (Proposed targets), `technology-stack.md` sections 8 and 9 (V1..V7), project-specification 13, [BKL] Q-03..Q-05. Only the scale (50 cooks, 2,000 subscribers, DEC-001, User-Decision, pending client validation) and DEC-002/003, DEC-006 are decided. **Every numeric target below is Proposed** (architecture 12) unless stated. A result against a Proposed target is a finding for the FDE, not a client acceptance failure (test-strategy TS-7).

## 0. Coverage overview

| NFR | Requirement | Status of requirement | Section | Case prefix |
|---|---|---|---|---|
| NFR-01 | Rider offline-first, idempotent sync | Confirmed-Client (need) | 3 | TC-NFR-01 |
| NFR-02 | Concurrency-safe capacity booking | Proposed | 2 | TC-NFR-02 |
| NFR-03 | Audit log; recovery | Proposed | 8 | TC-NFR-03 |
| NFR-04 | Protect personal and payment data | Proposed | 4 | TC-NFR-04 |
| NFR-05 | 50 cooks, 2,000 subscribers; morning peak | User-Decision (DEC-001) | 1 | TC-NFR-05 |
| NFR-06 | Cook app simple, mobile-first, low-data | Assumption (A-05) | 5 | TC-NFR-06 |
| NFR-07 | English and Hindi, extensible | User-Decision (DEC-006) | 6 | TC-NFR-07 |
| NFR-08 | CI/CD, 3 environments, monitoring | Proposed | 9 | TC-NFR-08 |
| NFR-09 | React, NestJS, PostgreSQL, web apps plus rider PWA | User-Decision (DEC-002/003) | 9 | TC-NFR-09 |
| NFR-10 | Rules as runtime configuration | FDE-Default (DEC-047), assumes pending client validation | 10 | TC-NFR-10 |
| FIN-04 | Reconciliation to the rupee | Confirmed-Client | 7 | TC-SYS-S4 |

## 1. Load (NFR-05)

| Item | Proposed approach |
|---|---|
| Profile | 50 cooks, 2,000 subscribers, one month of history, morning window with order generation, cook prep views, pickup and delivery marks, rider sync and Ops dashboard together. Arrival shape and exact peak times are Pending (G-26, G-29); the profile is derived from the delivery deadline once known |
| Scenarios | (a) order generation for one business date; (b) morning marks from all riders including a reconnect burst of queued commands; (c) subscription checkout surge (evening before cutoff); (d) weekly payout and daily reconciliation on a full month; (e) notifications fan-out through fake adapters |
| Proposed targets (architecture 12) | Interactive API p95 < 500 ms at 2,000 subscribers; order generation for one date < 5 minutes and rerunnable; operating-window availability 99.5% (times pending G-29) |
| Environment | Staging sized like production (Pending). Run against the large seed set. Report the environment size with every result |
| Soak | Run the peak profile for a long enough window to see queue growth, connection leaks and job overlap (V7); duration Proposed and set with DevOps |
| Output | p50/p95/p99, error rate, database lock waits, queue depth, job duration; compared with the Proposed targets; revised targets go to the FDE ([BKL] Q-05) |

## 2. Capacity concurrency (NFR-02, S1, V2)

1. Last slot: 50 parallel reservations, exactly one succeeds (M05 AC-01). 200 parallel on capacity 40, exactly 40 succeed and reserved is never above 40 in sampled reads (AC-02).
2. Whole-or-nothing for 22-date and group batches (AC-03, AC-04), including two opposite-order batches in parallel: no deadlock.
3. Lowering vs reserving, default-change refusals (AC-06, AC-07).
4. Constraint last: bypass application code and set reserved above maximum; the database rejects (AC-05).
5. Probabilistic by nature: loop each concurrency case many times (count Proposed, for example 100) and run at several parallelism levels; a single pass proves little. Repeat inside load scenario (c).
6. V2 pass condition (no over-allocation under parallel load) is the same suite run against the chosen data-access approach before tool choice T7 is fixed.
7. Cross-module: concurrent reserve plus skip/pause plus replacement (M05 AC-12) and concurrent hold placement on one wallet (M09 AC-15).

## 3. Offline-first sync (NFR-01, S3, V1)

| Layer | Cases |
|---|---|
| Logic (L2/L5, simulated network) | Duplicate `clientCommandId` x5 including concurrent (M08 AC-10); batch with a server fault on one command; command after terminal state is Rejected; cancelled task while offline is Rejected with payload visible to Ops; command for a task not assigned to the rider; out-of-order arrival and device clock drift flagged; delivery time (not sync time) decides the day charged and payout week (**assumes** proposed rule, architecture section on offline, pending M08/M09 decision) |
| Browser, network off | Service worker caches the day's tasks after one sync; airplane mode; 20-task day; restart browser and device; Pending state survives; reconnect syncs in sequence order |
| Device (L6, V1) | Real Android and iOS phones, if any rider uses iOS: no network for hours, kill and reopen the app, low battery and memory pressure, "sync now" and sync-on-open because background sync is unreliable on iOS (R-04), PWA update mid-route (new version applies on next open only). Pass condition (Proposed, technology-stack V1): no lost or duplicated marks, clear pending/synced state |
| Field (L6) | Low-network location and the no-network basement ([CALL] and [BKL] Q-03), with a real rider if possible. Ops pilot lead attends |
| Outcome | V1 result recorded; failure reopens DEC-002 (new DEC- entry; not decided by QA) |

Offline gate (implementation-plan 5.3): the rider app goes live only after V1 and the field test pass.

## 4. Security (NFR-04, [BKL] Q-04)

Proposed scope; regulatory obligations unknown (G-17, G-27, R-03), so scope may grow.

| Area | Cases |
|---|---|
| Authentication | OTP flow: rate limits, expiry, reuse, replay; session fixation and expiry; account recovery is provisional (G-35, DEC-059) |
| Authorisation | Matrix of operation x role; ownership: cook sees own orders only, member sees own data only (group visibility open, G-30); direct object reference attempts across customers |
| Input and upload | Validation, injection, file type and size (M01 AC-20), signed URL expiry |
| Webhooks | Signature failure posts nothing (M09 AC-08); replay |
| Secrets and logs | Secret scan (M01 AC-25); sentinel scan finds no OTP, token or bank number in logs or audit (M01 AC-27) |
| Data exposure | API responses contain only role-permitted fields; export files (M15) are role-gated; personal data minimisation |
| Ledger and audit tampering | Application role cannot update or delete postings, lines or audit rows (M09 AC-02, M01 AC-05) |
| Dependencies and configuration | Dependency vulnerability scan in CI (tool Proposed); security headers; least-privilege database roles |
| Review | Independent security review before S6 exit; findings closed or accepted (implementation-plan S6) |

## 5. Accessibility and low data (NFR-06)

NFR-06 is an Assumption (A-05); "few taps" has no numeric definition. Proposed checks: core cook tasks (see tomorrow's meals, mark ready, mark unavailable) counted in taps and timed with a Hindi-first test user and recorded; large touch targets; contrast; screen-reader labels on core flows; keyboard operation on admin app; page weight and first load on throttled 3G-like network (budget Proposed and set with the front-end engineers); the cook and rider apps remain usable on low-end Android; images lazily loaded; offline shell for the rider PWA. Usability is confirmed in UAT with real cooks and riders ([BKL] Q-06), not in automation alone.

## 6. Languages (NFR-07)

| Check | Approach |
|---|---|
| Completeness | Seeded key without Hindi fails the build (M01 AC-21); locale fallback to English is logged |
| All text | Screens, validation errors (M01 AC-07), notifications (SMS, WhatsApp, push), statements and receipts, error pages |
| Formats | Money as INR with Indian grouping; dates in IST; numbers; Devanagari digits only if specified (Pending) |
| Rendering | Devanagari font rendering on the device lab; text expansion and long words do not break layouts; SMS length and encoding for Hindi (Unicode segments) in the fake SMS adapter and V4 |
| Translation quality | A Hindi reviewer role signs off terms against the glossary (no invented synonyms); who translates is Pending |
| Extensibility | Add a third locale in a test branch with resources only, no code change (NFR-07 "extensible") |

## 7. Reconciliation to the rupee (FIN-04, S4) as a test

| Case | Approach |
|---|---|
| Ledger balance | After a mixed day (payments, allocations, holds, charges, releases, refunds, one payout) the sum of all accounts is zero and cached wallet balances equal the sum of lines (M09 AC-05) |
| Ledger vs provider | Daily `Reconcile` over a settlement file with a seeded mismatch (missing, extra, amount differs, duplicate): flagged, `ReconciliationMismatch` published, alert raised; a clean file reports zero |
| Month end | Scenario: a month of subscription, skips, failures, replacements, compensation, payouts; month-end report totals equal the sum of ledger lines and the provider file to the paisa; commission rounded half up per delivery-date rule version (M09 AC-20) |
| Property tests | Random sequences of operations never leave a posting unbalanced or a wallet below zero; reversal nets to zero; replay of any key changes nothing |
| Independence | Expected values are computed by a separate test oracle (simple integer-paise arithmetic), never by the code under test |
| Pilot | Daily difference zero or explained during S7 (implementation-plan S7 exit, Proposed) |

Unit of money, rounding and the GST treatment are decided in the specs; where Pending (G-17, G-33) the cases are Blocked, not assumed.

## 8. Restore drill and audit (NFR-03)

Point-in-time restore into a staging copy succeeds within the Proposed targets (data loss at most 15 minutes, restore within 4 hours; architecture 12; M01 AC-28). After restore: ledger sums to zero, no duplicate or lost postings in the lost-window reconstruction, jobs resume without duplicates. Run before the money and legal gate and again before pilot. Backup retention is Pending (G-27). Audit: every money, rule and override change has an entry (sampled by category; M01 AC-04, AC-05).

## 9. Delivery pipeline, observability and stack (NFR-08, NFR-09)

CI builds, tests on real PostgreSQL, deploys to staging; production needs approval; one rollback rehearsed (M01 AC-24); a seeded exception reaches error tracking with a correlation ID; an uptime check reports a stopped API; a failed job and a failed webhook are visible within minutes (M01 AC-26; architecture 12). Boundary check seeded violations (M01 AC-22) cover NFR-09's modular monolith.

## 10. Rules configuration (NFR-10, S9)

See the effective-dating approach in `test-strategy.md` section 7 priority 5 and M01 AC-01..AC-10, AC-23: Ops changes the skip cutoff in staging with no deployment; today old value, tomorrow new; audit shows who, old, new, effective date, reason. Repeat for each rule with a Pending launch default to prove `NotSet` refusals.

## 11. Idempotency and jobs (supporting FIN-10, V7)

Same key in parallel (M01 AC-18, M09 AC-03, AC-08), duplicate webhooks, rerun of a job for the same business date (M01 AC-19, M05 AC-16), two simultaneous scheduler instances produce one run, failed run publishes `JobRunFailed`, late run publishes `JobRunLate`.
