# Test strategy

Purpose: define the levels of testing, what is mocked, who owns what and where to spend effort first, so that module test specifications can be written consistently once a spec is Approved.
Status: Proposed, not client-validated.

Sources: `implementation-plan.md` (P-1, section 9), `technology-stack.md` sections 8 and 9, `architecture.md` sections 4.2, 10 and 12, spec section 10 of M01, M05, M08, M09. Tool names below are **Proposed**; only DEC-002 and DEC-003 (React, NestJS, PostgreSQL, modular monolith, rider PWA) are decided (**User-Decision**, pending client validation). Nothing here is client-validated.

## 1. Principles

| # | Principle | Source | Status |
|---|---|---|---|
| TS-1 | Spec acceptance criteria (AC) are the test basis. No test without an AC; no AC without a test | spec-to-test-conventions.md | Proposed |
| TS-2 | Tests are designed after the spec is Approved, not before | CLAUDE.md rule 4; implementation-plan P-1 | Confirmed rule (CLAUDE.md) |
| TS-3 | The database is part of the design: integration tests run on a real PostgreSQL, never an in-memory substitute | technology-stack section 8; M01, M05, M09 AC preambles | Proposed (consistent with specs) |
| TS-4 | Time comes only from the `Clock` and calendar interfaces; every time-dependent test fixes the Clock | architecture 4.2 rule 6; M01 AC-15 | Proposed |
| TS-5 | Only external adapters are replaced by fakes (payment provider, SMS, WhatsApp, web push, maps, storage). Domain code, other modules and the database are real unless a spec says a neighbour "may be a test double" | architecture 4.2 rule 7, section 10; M08 section 10 preamble | Proposed |
| TS-6 | Money, capacity, offline, idempotency, rules effective dating and Hindi/English are tested first and deepest (section 7) | implementation-plan section 1 point 3; P-2 | Proposed |
| TS-7 | A numeric target not given by the client is a **Proposed** target. A test against it reports "meets / does not meet the Proposed target", not "client requirement failed" | architecture 12; project-specification 13 | Proposed |

## 2. Test levels

| Level | What it proves | Real vs fake | Runs | Typical home |
|---|---|---|---|---|
| L1 Unit | Domain rules, state machines (table-driven, every from/event pair), rounding, validators | No database, no I/O. Fixed Clock | Every commit | Module's own package |
| L2 Integration (real PostgreSQL) | Constraints, transactions, isolation, append-only grants, idempotency keys, outbox atomicity | Real database; adapters faked | Every commit (CI) | Module |
| L3 Contract | A provided interface (spec section 7.1) behaves as the caller (spec 7.2) expects; one suite per allowed edge | Both modules real, or provider real and caller as consumer-side expectation | Every commit | Provider module owns the suite; caller module owns the expectations |
| L4 Event and outbox | Event exists iff change committed; at-least-once delivery; subscriber idempotent; parked events re-drivable; payload matches the catalogue | Real database and outbox; subscribers real or sample | Every commit | Publisher owns delivery tests, subscriber owns idempotency tests |
| L5 Scenario and end-to-end | Success criteria S1..S9 across modules; subscribe -> reserve -> order -> deliver -> charge -> payout -> reconcile ([BKL] Q-02) | Whole system in staging; fake adapters except where a sandbox is the point (V5) | Nightly and per release candidate | QA |
| L6 Device and field | Rider PWA offline on real iOS and Android phones; low-network location ([BKL] Q-03; spec criteria marked "(device)") | Real devices; staging backend | Per rider-app release candidate; before the offline gate | QA with Ops pilot lead |
| L7 Non-functional | Load, concurrency at scale, security, accessibility, language, restore drill, reconciliation | See `non-functional-testing.md` | Scheduled and before gates | QA, DevOps |
| L8 UAT | Real users run the flow and accept | See `uat-and-pilot-plan.md` | At client checkpoints and S6 | Client and Ops, QA facilitates |

Proposed tool families (alternatives only, nothing chosen; `technology-stack.md` T22): unit and integration runner (alternatives: Jest, Vitest); browser end-to-end (Playwright, Cypress); load (k6, Artillery, Gatling); PostgreSQL in a container for CI (Testcontainers or CI service container); property testing for the ledger (fast-check or equivalent); accessibility checks (axe-based); contract checks (shared interface type checks plus consumer suites, Pact only if services are ever split). Selection is a FDE-and-engineer decision at S1; record it as a DEC- entry (see README, Proposed register entries).

## 3. Contract tests per allowed edge

The allowed-call table is `module-breakdown.md` 1.1 (DEC-050); M01 AC-22 enforces it in the build. For every row the provider's section 7.1 is the contract.

| Caller | Provider(s) to test against | Notes |
|---|---|---|
| M02 | M01 | |
| M03 | M02, M01 | M03 -> M09 payee calls are an open ruling (audit item 1, X-14); no contract test until decided |
| M04 | M03, M02, M01 | |
| M05 | M04, M03, M01 | Also M05 pushes availability to M04 |
| M09 | M01, M02 | Calls no business module |
| M14 | M02, M09, M04 | Pushes rating summary to M04 |
| M06 | M05, M09, M04, M02, M14 | Trial claim ruling open (audit item 9) |
| M07 | M05, M06, M09, M01 | Signature mismatches open (audit items 2, 3) |
| M08 | M05, M02, M09 | Audit items 4, 5 |
| M11 | M05, M03, M04, M09 | Audit items 6, 7 |
| M12 | M08, M09, M05, M01, M02 | Audit items 8, 16 |
| M13, M15 | Consume events or read only | Contract tests are event-payload tests (L4) |

Contract test rules (Proposed):
1. A contract case lists operation, input, expected result and every named refusal reason in the provider spec. A refusal reason without a case is a coverage gap.
2. A call outside this table has no contract and must fail the boundary check (M01 AC-22), which is itself tested with seeded violations.
3. Contract suites are written only against Approved specs. While the audit's 30 inconsistencies are open, the contract level is **blocked** for the affected edges (see section 8).

## 4. Fixed Clock rule

- Every test that depends on "now", a business date, a cutoff, a schedule or a calendar supplies a fixed `Clock` and the `Calendar` data it needs. No test reads wall-clock time. A static check (M01 AC-15) fails the build if a module reads the system clock directly.
- Time zone: server in UTC, business logic in IST (architecture 13, A-07). Required boundary cases in every module that has a cutoff or date logic: the cutoff instant (18:00 IST is the FDE-Default, DEC-025, assumes pending client validation), IST midnight, the UTC/IST date difference (M01 AC-02 uses 2026-12-31 19:00 UTC = 2027-01-01 00:30 IST), a weekend, a holiday, and year end.
- Rule values used by a test are seeded as explicit rule versions with effective dates; a test never relies on a launch default that is Pending (rule `NotSet` is itself a case: the spec states a refusal, for example M05 AC-09, M09 AC-21).

## 5. What is mocked

| Boundary | In tests | Reason |
|---|---|---|
| Payment provider | In-memory fake adapter that can emit webhooks (valid, bad signature, duplicate, out of order, delayed), fail, and expose settlement files for reconciliation | M09 AC preamble; INT-01 |
| SMS, WhatsApp, web push, email | Fake adapters that record messages; can simulate failure and delivery receipts | INT-03, INT-04, T15..T17 |
| Maps | Fake adapter with fixed distances | INT-02, T18 |
| Object storage | In-memory fake behind the storage port (M01 AC-20) | |
| Clock and calendar | Fixed Clock; seeded calendar | Section 4 |
| Neighbour module | Real by default. A stub is allowed only where the spec section 10 says so (M05 says M03 and M04 are stubs; M08 says M05, M02, M09 may be test doubles obeying 7.2). A stub must pass the provider's contract suite | Avoids drift between stub and provider |
| Database, outbox, job runner | Never mocked | TS-3 |

A sandbox of the real payment provider is used only for the V5 validation and a pre-pilot rehearsal, not for the regular suite (provider and sandbox terms are Proposed and Pending; R-12).

## 6. Ownership

Roles, not people (team is unknown, G-21). Assignments are Proposed.

| Activity | Owner role | Reviewer role |
|---|---|---|
| Spec ACs, matrix, registers | FDE | Client (at checkpoints) |
| L1, L2 tests of a module | Backend or front-end engineer of that module | QA |
| L3 contract suites | Provider module's engineer writes the suite; caller engineer writes the consumer expectations | QA |
| L4 event tests | Publisher engineer (delivery), subscriber engineer (idempotency) | QA |
| L5 scenarios, L6 field, L7 non-functional | QA (with DevOps for load, restore; offline engineer for V1) | FDE |
| Fake adapters and seed data | QA with DevOps | Backend engineers |
| UAT script and sign-off | FDE prepares, Ops pilot lead and client sign | Client |
| Defect triage | QA lead and FDE | Engineering lead |

## 7. Risk-based priorities

Order of effort. The first six are the high-risk areas named by the FDE rules and by `implementation-plan.md` section 1; "approach" gives where it is detailed.

| Priority | Area | Why | Requirement and criteria | Approach |
|---|---|---|---|---|
| 1 | Money (ledger, wallet, holds, charge, refund, payout, reconciliation) | Errors repeat and are costly (R-07); legal exposure (R-03) | FIN-04, FIN-08, FIN-09, FIN-10, S4, S8 | Database-level rejection tests with application checks bypassed; ledger property tests (every posting sums to zero, reversals net to zero, replayed key writes nothing, sum of all accounts is zero); scenario matrix of delivered, skipped, failed (Dabba, rider, customer fault), replaced; rounding half up per commission rule; reconciliation as a test (non-functional-testing section 7) |
| 2 | Capacity concurrency | The core promise (BR-05, S1) | NFR-02, S1 | N parallel reservations on the last slot, many dates, whole-or-nothing multi-date and group batches, opposite-order batches for deadlock, concurrent lowering vs reserving; database constraint tested with code bypassed; repeated runs (loop N times) because concurrency defects are probabilistic (V2) |
| 3 | Offline rider sync | Riders work in a no-network basement (S3, R-04) | NFR-01, FR-19, V1 | Network-off and app-restart scripts on browser engines for logic (L5), then L6 on real iOS and Android phones; duplicate and out-of-order commands; terminal-state-wins conflicts; visible Pending, Synced, Rejected; offline gate |
| 4 | Idempotency (payment webhooks, offline commands, job reruns, API keys) | Duplicate money, duplicate marks | FIN-10, NFR-01, DEC-032, DEC-036 | Same key N times in parallel; same key different fingerprint = conflict; replay and out-of-order events; job rerun for the same business date creates nothing new (V7) |
| 5 | Rules-config effective dating | Rules change without a release (S9); wrong version used silently corrupts money and cutoffs | NFR-10, S9, FR-16 | Fixed Clock across effective-date, IST-midnight and UTC boundaries; version id recorded on every consumer decision; `NotSet` refusals; stale concurrent edit; cancel scheduled version; "as of" reads; commission version by delivery date |
| 6 | Hindi and English | Cook and rider usability (NFR-07) | NFR-07, A-05 | Missing-key build failure; error messages, notifications and money formats in both languages; long-string layout; Devanagari rendering on target devices; see non-functional-testing section 6 |
| 7 | Authorisation (role and ownership) | Privacy; group visibility open (G-30) | NFR-04 | Every operation tested for allowed and denied roles and for ownership |
| 8 | Order and task state machines | Wrong state silently loses meals | FR-16, FR-18, FR-19 | Table-driven: every pair outside the table is refused, every pair inside succeeds only for allowed callers (M05 AC-19) |
| 9 | Jobs and scheduler (order generation, payout, reconciliation, timeouts) | Daily operation | A8, V7 | Rerun safety, two simultaneous runs, failure and late events |
| 10 | Everything else (screens, reports, notifications content) | Lower blast radius | | Standard L1/L2 and a smoke scenario |

## 8. Known limits on testing today

1. All 14 specs are Draft and 30 cross-spec inconsistencies are open (`_cross-spec-audit.md`). Contract tests (L3) cannot be finalised for the audited edges until the rulings land; AC IDs may change.
2. Several client-facing decisions behind money tests are unvalidated (wallet semantics X-11/G-25, group payments, refund formula). A test encodes the spec as written and carries the spec's note "assumes X, pending client validation".
3. No numeric performance, availability or recovery target is client-given. Every figure in `non-functional-testing.md` is **Proposed** (architecture 12).
4. Team, environments, budget and dates are unknown (G-21, G-27). Nothing here sets a schedule.
