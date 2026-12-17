# Dabba: Implementation Plan

**Document status: Draft for FDE review. Not approved. Not client-validated.**
Depends on: `project-specification.md`, `architecture.md`, `technology-stack.md`, `module-breakdown.md` (all approved by the FDE). This is the last of the five project-level documents. Updated after the module merge (DEC-049) and dependency rules (DEC-050).
Scope: the overall sequence of work from now to a scaled launch: stages, gates, dependencies, critical path, external lead times, validation points, risks and how the plan will be re-estimated. It is **not** a schedule with dates, **not** a module plan, **not** a task list and **not** a test plan. Module plans, tasks and tests are created per module after that module's spec is Approved (CLAUDE.md rule 4).

Sources: [CALL], [REF] section 10 and 11, [BKL]. Registers: `docs/02-registers/`.

## 0. How to read this document

### 0.1 Flagging convention
Same as the earlier project documents. Anything resting on a User-Decision or FDE-Default reads: **assumes** *X*, pending client validation (DEC-nnn). Nothing in the decision log is client-validated.

### 0.2 Status of what is below
| Content | Status |
|---|---|
| Stages, gates, ordering, critical path | **Proposed**. Become decisions when the FDE approves this document |
| Draft hours | The original [BKL] figures, regrouped. Known to be low (X-10, R-09). **Not a forecast** |
| Calendar dates, team size, budget | **Unknown** (G-21). No date or headcount is invented here |

### 0.3 Terminology
"Launch scope" means the [BKL] build (X-12). "REF roadmap phase n" means a phase in [REF] section 10. This plan uses **Stages S0..S7** so as not to reuse either word "Phase".

## 1. What this plan is for

Turn the approved analysis into an order of work that:
1. Never writes code before the relevant module spec is Approved (CLAUDE.md rule 4).
2. Builds money before checkout (**assumes** DEC-038, pending client validation).
3. Finds the hard problems early: offline rider sync, capacity concurrency, ledger correctness, provider onboarding.
4. Puts unvalidated decisions in front of the client before large amounts of code depend on them (R-13).
5. Ends in a controlled pilot, not a big-bang launch ([BKL] Q-09).

## 2. Planning inputs and what is missing

| Input | State | Effect on the plan |
|---|---|---|
| Launch date | Unknown (G-21, R-10) | No dates. The plan gives order and gates; dating needs this and the team |
| Budget | Unknown (G-21) | Provider, hosting and security-test choices stay open |
| Delivery team (size, skills, availability) | Unknown. Not recorded anywhere (`technology-stack.md` section 12) | No effort-to-duration conversion. Stage widths cannot be compared in calendar time |
| Single client decision-maker and weekly decision slot | Not yet agreed ([BKL] D-01) | Client checkpoints (section 6) may slip. Biggest schedule risk after team size |
| Scale | **Assumes** 50 cooks and 2,000 subscribers, pending client validation (DEC-001) | Sizing of load tests and pilot growth |
| Scope | Groups are in launch scope (**assumes** DEC-048, pending client validation) | Raises M06, M09 and M05 effort (X-04, X-10) |
| Technology | React, NestJS, PostgreSQL, modular monolith, web apps plus rider PWA (**assume** DEC-002, DEC-003, pending client validation) | Fixed; providers and tooling are Proposed (`technology-stack.md`) |
| Backlog | 88 tasks, 676 hrs, draft and low (X-10) | Used for relative size only |

Roles the work needs (not people): FDE (specs, registers, client contact), backend engineers, front-end engineers, an engineer with offline/PWA experience for the rider app, QA, a designer for cook usability and Hindi, DevOps, a finance or legal adviser for the money rules, and a pilot lead from Ops. Availability of each is unknown.

## 3. Principles

| # | Principle | Reason |
|---|---|---|
| P-1 | Spec first, then module plan, then tasks, then tests, then code | CLAUDE.md pipeline and rule 4 |
| P-2 | One thin end-to-end slice early, then widen | Proves the hard parts (capacity, ledger, offline) before polish |
| P-3 | Payments and wallet before checkout | **Assumes** DEC-038, pending client validation |
| P-4 | Start external lead-time items in S0 | R-08, R-11, R-12, hosting |
| P-5 | Technical validations V1..V7 before the decisions that depend on them | `technology-stack.md` section 9 |
| P-6 | Rules are configuration, not code | **Assumes** DEC-047, pending client validation. Reduces rework when the client changes a number |
| P-7 | No real customer money before the money and legal gate (section 5.3) | G-17, G-33, R-03 |
| P-8 | Pilot small, then scale | [BKL] Q-09 |
| P-9 | Every change to a decision is recorded as a new DEC- entry and flows back to specs | CLAUDE.md rule 7 |
| P-10 | Re-estimate after each approved spec | X-10, R-09 |

## 4. Stages

Each stage lists modules, spec dependency, what must be true to start (entry gate), what must be true to finish (exit criteria), the draft backlog included and the main risks. Draft hours are [BKL] hours regrouped; they are not estimates for this plan.

Pipeline within every stage, per module: Spec Approved -> module plan -> tasks -> tests -> code -> acceptance against spec. Module plans and tasks are written when a module's spec is Approved, not before.

### Overview
| Stage | Name | Modules | Draft hrs | Main output |
|---|---|---|---|---|
| S0 | Validate and decide | none (no code) | 40 | Client answers, FDE decisions, provider onboarding started, validations V1..V7, field work |
| S1 | Foundation | M01, M02 | 123 | Environments, CI/CD, config, audit, login for all roles |
| S2 | Catalogue and ledger | M03, M04, M09 (first part) | 88 | Cooks, menus, prices; ledger and wallet in sandbox |
| S3 | Subscription core | M05, M06, M09 (wallet views) | 81 | Subscribe, reserve capacity, pay, generate orders; groups |
| S4 | Delivery loop | M08 (incl. containers), M07, M09 (charge on delivery) | 122 | Rider PWA offline; delivered meal charges the wallet; skip/pause/redirect |
| S5 | Exceptions, money close, Ops control | M11, M12, M13, M15, M09 (payout, reconciliation) | 146 | Replacement, complaints, alerts, console, weekly payout, daily reconciliation |
| S6 | Growth and hardening | M14, QA tasks | 52 | Trial, referral, ratings; end-to-end, security, load, UAT, training |
| S7 | Pilot and scale | all | 24 | Controlled pilot, then scale to launch scale |
| | Total | | 676 | |

### S0. Validate and decide
**Purpose.** Convert as many unvalidated defaults as possible into client answers, and remove internal ambiguity, before specs and code depend on them.

**Entry.** Approval of this document.

**Work (outcomes, not tasks).**
1. Follow-up client call using `questions-for-client.md` (Q1..Q34); agree a single decision-maker and weekly slot ([BKL] D-01, D-04..D-07, D-09). Run the `client-brief` skill to prepare it.
2. FDE decisions listed in `module-breakdown.md` 7.2 (seven items), recorded as DEC- entries.
3. Field work: shadow a cook and a rider, including the no-network basement; collect WhatsApp exports, finance sheets, cook list, box inventory ([BKL] D-02, D-03, D-08).
4. Start external lead-time items (section 5.2).
5. Technical validations V1..V7 started (section 5.1), at least V1 (rider offline) and V5 (payment provider flow).
6. Confirm team, budget, hosting preference (G-21, G-27).
7. Ingest each client answer through `/ingest`, update registers, then specs (CLAUDE.md "after each client call").

**Exit.** Registers updated; the blocking questions in section A of `questions-for-client.md` answered or explicitly accepted as FDE-Default; wave 1 specs ready to start; lead-time items in progress.

**Draft backlog.** D-01..D-10 (40 hrs). D-10 is partly closed by DEC-002/003.

**Risks.** Client unavailable or decision-maker unclear (R-10); answers contradict assumptions (R-01, R-13).

### S1. Foundation (M01, M02)
**Specs needed.** M01, M02 (wave 1).
**Entry.** M01 and M02 specs Approved; environments and hosting decided enough to provision (G-27); SMS provider onboarding started (R-11).
**Scope.** Repository, environments, CI/CD with boundary checks, API skeleton, rules configuration service, working-day calendar, audit, outbox and idempotency helper, storage port, i18n framework, monitoring; phone OTP login, roles and permissions, profiles, addresses, diet preferences, rider onboarding, customer app shell.
**Exit criteria.**
- A user of each role can log in with OTP in staging; role and ownership checks work.
- A rule can be changed by Ops with an audit entry, effective-dated, and read back "as of" a date (success criterion S9, project specification 13).
- CI builds, tests against a real PostgreSQL and deploys to staging; module boundary violations fail the build.
- English and Hindi both render across the shell; translation process agreed.
**Draft backlog.** F-01..F-08, I-01..I-06, S-01, M-07 and the test baseline Q-01 (123 hrs). The SMS adapter for OTP is built here under I-01; N-01 (all channels) comes later.
**Risks.** R-11 (SMS registration); team skill fit for the Proposed tools (T1..T11); G-35 (phone change) leaves the account-recovery section provisional.

### S2. Catalogue and ledger (M03, M04, M09 first part)
Two parallel tracks; M09 depends only on M01 and M02 (architecture 5.2).
**Specs needed.** M03, M04 (wave 1); M09 (wave 2, first).
**Entry.** M09 spec Approved with the wallet semantics chosen (X-11, G-25); payment provider sandbox available (R-12); V2 and V3 results in hand (data access proves capacity and ledger invariants).
**Track A, catalogue.** Cook onboarding with ops approval and documents, cook leave and status; weekly menu, diet tags, per-meal price with effective dates; cook listing and detail with diet filters and distance (ranking inputs stubbed until M14).
**Track B, ledger.** Double-entry ledger with database-enforced invariants, accounts, wallet credit on payment, payment provider integration in sandbox, webhook handling with idempotency.
**Exit criteria.**
- A cook is onboarded, approved, publishes a menu and a price; a customer can find and view the cook.
- A sandbox payment credits a wallet through the ledger; replayed webhooks change nothing; an unbalanced posting is rejected by the database (success criterion S4).
- Ledger invariants proved by tests, including reversing entries.
**Draft backlog.** M03: C-01, C-07, M-06; M04: C-02, C-03, S-02, S-03; M09 part: P-01, P-02, P-03 (88 hrs).
**Risks.** R-12 (provider onboarding); R-07 (ledger design errors are expensive later); G-18 (document list; kept configurable); G-33 (provider structure may change the wallet design).

### S3. Subscription core (M05, M06, M09 wallet views)
**Specs needed.** M05, M06 (wave 2).
**Entry.** M05 and M06 specs Approved; defaults for G-28, G-31, G-32 recorded as DEC- entries; client call held (R-13).
**Scope.** Capacity and per-date override; atomic reservation for a whole period; daily order generation and the order state machine; prep summary; subscription and checkout in one transaction (capacity + wallet + subscription); calendar-month term and proration; groups with independent member subscriptions, payer, member exit with a calculation, default address and override; wallet and refund views.
**Exit criteria.**
- A customer (and a group) subscribes, pays in sandbox and reserves every working day; if any date is full nothing is reserved (project specification 4.1).
- Concurrency test: no over-allocation under simultaneous bookings (success criterion S1).
- Orders generate for a business date, re-runnable with identical results; holidays and the working-day rule applied (**assumes** DEC-018, pending client validation).
- A member leaves a group and only that member's subscription ends; the unused amount is calculated; settlement status is tracked and never set to done by the system alone (**assumes** DEC-021, pending client validation).
**Draft backlog.** M05: C-04, C-05, C-06, O-01, O-03, O-05, O-07; M06: S-04, S-05 (to be rewritten, X-04); S-12 (81 hrs).
**Risks.** R-05 (capacity reserved for the period); R-02 (money held for group members); X-10 (S-05 and O-04 under-estimated); the largest rework exposure is here (R-13).
**First end-to-end slice reached:** subscribe, pay, reserve, generate orders. Delivery not yet in.

### S4. Delivery loop (M08 incl. containers, M07, M09 charge on delivery)
**Specs needed.** M07, M08 (wave 3; M08 now includes containers, DEC-049).
**Entry.** Specs Approved; V1 (rider PWA offline on real devices) has passed or the fallback is agreed (G-24, R-04); G-29 timeline and redirect cutoff set at least as FDE-Default; G-26 delivery deadline known.
**Scope.** Pickup and delivery tasks, multi-pickup routes with a stop limit, manual rider assignment, rider PWA with offline command log and visible sync state, proof, handoff notes, failed deliveries, customer meal status, box issue/return and overdue flag; skip, pause, redirect with cutoff and sick-day exception; charge on delivered and credit on skip per the M09 spec.
**Exit criteria.**
- A rider with no network for hours marks pickups and deliveries, restarts the app, and on reconnect every mark is synced once, with Pending, Synced or Rejected visible (success criterion S3).
- A delivered meal debits the wallet and creates the cook's earning and the commission (success criterion S8, depending on G-25).
- Skip, pause and redirect obey the cutoff from configuration; changing the cutoff needs no release (success criterion S9).
- Field test in a low-network location on real phones ([BKL] Q-03).
**Draft backlog.** M08: R-01..R-08, S-10, M-09; M07: S-06, S-07, S-08, O-02; M09 part: P-04; Q-03 (122 hrs).
**Risks.** R-04 and G-24 (iOS limits); G-19 (rider model); G-29 (same-day redirect); G-09 (route limits).
**Second slice reached:** subscribe, pay, reserve, order, deliver, charge. The core loop works.

### S5. Exceptions, money close and Ops control (M11, M12, M13, M15, M09)
**Specs needed.** M11, M12 (wave 3); M13, M15 (wave 4); remaining M09 parts.
**Entry.** Specs Approved; at least one pass of the client questions on replacement, compensation, alerts (Q12, Q13, Q19); notification providers selected; WhatsApp approval requested early or fallback accepted (R-08).
**Scope.** Replacement workflow with offers, timers, ops fallback and refund plus compensation if none; complaint intake, evidence, fault, compensation tiers and posting; notifications in two languages over web push, SMS and WhatsApp; ops alerts with priority, acknowledge and escalate; Ops console (shell, live dashboard, alert inbox, manual reassign and override, reports); commission, weekly cook payout with statements, daily ledger-vs-provider reconciliation, month-end report, finance screens, cook earnings view.
**Exit criteria.**
- A cook cancellation produces a replacement or refund plus compensation with no manual calls (success criterion S2).
- Ops sees cook cancellation, late pickup or delivery, capacity risk and failed payment as alerts before a customer reports them (success criterion S6).
- A complaint is traceable to meal, cook, rider, time and evidence; nothing is charged to a cook or rider automatically (success criterion S7; **assumes** DEC-041, pending client validation).
- A weekly payout runs and balances; reconciliation flags a seeded mismatch (success criterion S4).
**Draft backlog.** M11: O-04, O-06; M12: P-05, M-05, S-11; M13: N-01..N-03; M15: M-01..M-04; M09 part: P-06, P-07, P-08, C-08, M-08 (146 hrs).
**Risks.** R-08 (WhatsApp); R-06 (cook attrition from charge-backs); R-03 and G-33 must be answered before real money; X-10 (O-04 estimate).

### S6. Growth and hardening (M14, QA)
**Specs needed.** M14 (wave 3).
**Entry.** M14 spec Approved; G-35 and G-32 settled enough for the trial section.
**Scope.** Free trial with one-per-person checks, referral reward, ratings and fair exposure for new cooks; end-to-end test from subscribe to payout; security review; load test at launch scale; user acceptance with pilot cooks and riders; training and runbooks.
**Exit criteria.**
- A second trial for the same person is blocked or sent for review (success criterion S5).
- End-to-end subscribe, deliver, payout passes in staging ([BKL] Q-02).
- Security review findings closed or accepted ([BKL] Q-04). Load test at 2,000 subscribers with the morning peak meets the Proposed targets (`architecture.md` section 12) or the targets are revised ([BKL] Q-05).
- UAT with real cooks and riders; blocking issues fixed ([BKL] Q-06).
- Training and runbooks exist for cooks, riders, Ops and Finance ([BKL] Q-08, OR-06).
**Draft backlog.** M14: S-09; Q-02, Q-04, Q-05, Q-06, Q-08 (52 hrs). Ratings and referral processing have no task (module-breakdown 2.2).

### S7. Pilot and scale
**Entry.** All gates in section 5.3 passed; transition plan agreed (G-36, Q34); staging validation and rollback plan ready ([BKL] Q-07).
**Scope.** Production release; pilot with a small first group; daily review of orders, deliveries, ledger and alerts; fixes; staged growth to launch scale.
**Exit criteria (proposed, to be agreed with Ops and the client).**
- Every success criterion S1..S9 holds in production data for a stated run of working days.
- Daily reconciliation differences are zero or explained.
- No cook over-allocated; no unreconciled money.
- Ops handled problems from alerts, not from customer calls.
- Cohort growth steps and the length of each step set with the client (no numbers assumed here; G-36).
**Draft backlog.** Q-07, Q-09 (24 hrs).
**Risks.** R-04 in real conditions; R-07; pilot data and manual process transition (G-36).

## 5. Dependencies, validations and lead times

### 5.1 Technical validations (from `technology-stack.md` section 9)
| # | Validation | Needed before | Stage |
|---|---|---|---|
| V1 | Rider PWA offline and sync on real devices | M08 build; fallback decision on DEC-002 | Started S0, done before S4 |
| V2 | Data access supports capacity reservation under concurrency | S2 (tool choice) | S0/S1 |
| V3 | Ledger invariants enforced by the database | S2 (M09 build) | S0/S1 |
| V4 | OTP SMS delivery on target networks | S1 (login) | S0/S1 |
| V5 | Payment provider supports collect, hold, refund, split settlement, payout, reconciliation | S2 (M09 provider adapter) | S0 |
| V6 | WhatsApp approval timeline | S5 | S0 start; decision by S4 |
| V7 | Database-backed queue meets job needs | S1/S2 | S1 |

### 5.2 External lead-time items
| Item | Why start in S0 | Needed by | Register |
|---|---|---|---|
| Payment provider onboarding (business verification) | Blocks all of M09 and checkout | S2 | R-12 |
| SMS sender and template registration | Blocks login | S1 | R-11 |
| WhatsApp Business verification and templates | Approval time; fallback exists | S5 | R-08 |
| Hosting account and region | Needed for environments | S1 | G-27 |
| Legal and finance advice on collecting for cooks and holding prepaid balances | May change wallet design | Before S2 build; hard gate before real money | G-17, G-33, R-03 |
| Cook and rider document list | Onboarding rules | S2 | G-18 |

Starting these needs legal entity and budget input from the client (G-21).

### 5.3 Gates (Proposed)
| Gate | Rule | Why |
|---|---|---|
| **Spec gate** | No code for a module until its spec is Approved | CLAUDE.md rule 4 |
| **Decision gate** | Every FDE-Default or User-Decision a spec uses is listed with "assumes X, pending client validation" | CLAUDE.md rule 3 |
| **Money and legal gate** | No real customer money until G-17 and G-33 are answered, the payment flow is accepted by finance, and reconciliation (success criterion S4) passes | R-03, R-07 |
| **Offline gate** | The rider app goes live only after V1 and the field test pass | G-24, R-04 |
| **Alert gate** | Pilot starts only when Ops alerts work for the main exceptions | FR-29, OR-01 |
| **Rollback gate** | A production release has a rollback and a manual fallback (the old way of running lunch) | [BKL] Q-07 |
| **Pilot gate** | Pilot scope and transition plan agreed with Ops and the client | G-36 |

## 6. Client checkpoints and rework exposure

The client has validated nothing yet. Building on defaults is allowed (CLAUDE.md rule 3), but each default has a different cost if reversed.

### 6.1 Checkpoints
| # | When | Purpose | Questions (priority list) |
|---|---|---|---|
| CP1 | End of S0, before wave 2 specs and before S2 | Blocking items: launch date and budget, scale, wallet model, cutoff, commission, refund formula, group model, GST and wallet rules | Q1..Q8 and Q23, Q31 |
| CP2 | Before S3 build | Capacity, renewal, group details | Q9..Q11, Q26..Q30 |
| CP3 | Before S4 build | Delivery policy, boxes, rider model, timeline, delivery deadline | Q15, Q17, Q24, Q27 |
| CP4 | Before S5 build | Replacement, compensation, alerts, rules ownership | Q12, Q13, Q19, Q20, Q32 |
| CP5 | Before S6 and S7 | Trial, referral, ratings, onboarding documents, pilot definition | Q14, Q16, Q18, Q34, Q33 |

Questions Q21 and Q22 and Q25 (three-source reading, other meals, data rules) are asked at CP1.

### 6.2 Where reversal would hurt most
| Default | Built in | Cost if the client says no | Mitigation |
|---|---|---|---|
| Prepaid wallet charged per delivered meal (DEC-033) | S2, S3, S4 | High: touches M09, M06, M07 | Ledger supports both alternatives (architecture P2); CP1 first |
| Slots reserved for the whole period (DEC-016) | S3 | High: shapes capacity, checkout, renewal | CP1 and CP2 before S3; reservation isolated in M05 |
| Group as container of independent members (DEC-019, 020, 048) | S3 | High: M06, M09, M08 | Q7 at CP1; group tables separate from individual (architecture P10) |
| Calendar-month term with proration (DEC-024) | S3 | Medium | Term length and proration as configuration |
| Cutoff default 18:00 previous working day (DEC-025) | S4 | Low: configuration (**assumes** DEC-047) | Value is a rule, not code |
| Commission flat % at payout (DEC-034) | S5 | Medium | Rate is a rule; structure may change |
| Ops assigns riders manually (DEC-029) | S4 | Low | Automation is later anyway |
| Channels and providers (DEC-042) | S5 | Medium | Adapters (architecture section 10) |
| Rules editable by Ops with audit (DEC-047) | S1 | Medium | Approval step can be added later |

Rule of thumb for this plan: the more a default touches money and capacity, the earlier the client must confirm it. Defaults that are only configuration can be built first and changed later.

## 7. Critical paths

| # | Path | Why critical |
|---|---|---|
| 1 | Client call (CP1) -> FDE wallet decision -> M09 spec -> payment provider onboarding -> M09 build -> checkout (M06) -> charge on delivery -> payout -> reconciliation -> pilot | Money is built first and the provider has external lead time (R-12, DEC-038) |
| 2 | SMS registration -> OTP login (M02) -> everything that needs a user | R-11; login is the entry to every role |
| 3 | V1 rider offline validation -> M08 build -> field test -> pilot | R-04; a failure can reopen DEC-002 |
| 4 | Legal and finance answers (G-17, G-33) -> money and legal gate -> real-money pilot | R-03 |
| Off path | WhatsApp approval | Fallback: SMS and web push; does not block launch |

Whatever the team and dates turn out to be, these paths should start in S0.

## 8. Estimation and re-estimation

The 676 draft hours are not a basis for dates: they are low for complex tasks (X-10, R-09), omit the scope in `module-breakdown.md` 2.2, and omit the technical validations and any rework from client changes.

Approach (Proposed):
1. **Re-estimate per module after its spec is Approved**, by the engineers who will build it, task by task, from the spec's acceptance criteria. Each estimate states its assumptions.
2. **Add scope that has no backlog task** (module-breakdown 2.2), starting with group payments and exit, wallet holds, refund settlement, renewal, referral and ratings.
3. **Estimate tests and validation separately** from build, including concurrency, offline and reconciliation tests.
4. **Calibrate on S1 actuals.** After S1 the team's real pace compares with the draft hours and rescales S2..S7.
5. **Convert to a calendar** only when team, budget and launch date are known (G-21). Until then the plan gives sequence and gates.
6. **Track change.** Each client reversal (section 6.2) is logged with its DEC- ID and a rework estimate.

## 9. Governance and traceability

| Item | Rule |
|---|---|
| Definition of ready for a module build | Spec Approved; assumptions flagged; acceptance criteria and traceability entries present; open gaps listed; dependencies met |
| Definition of done for a module | Tasks done; tests pass against acceptance criteria; traceability matrix updated; audit and configuration points in place; documentation of rules and runbook entry |
| After each client call | Ingest transcript, update registers, regenerate `questions-for-client.md`, get approval, update specs (CLAUDE.md) |
| Change handling | A change to a decision becomes a new DEC- entry; affected specs and plans are updated; the traceability matrix is updated |
| Traceability | `docs/05-traceability/matrix.md`: requirement -> module -> spec section -> task -> test; populated as specs are written |
| Status reporting | Per stage: gates passed, decisions pending, client answers received, risks changed; no dates until G-21 |

## 10. Risks to the plan

| ID | Risk | Stage affected | Mitigation |
|---|---|---|---|
| R-01 | Many FDE defaults taken as decided | All | CP1..CP5; labels in every document |
| R-13 | Rework from building before validation | S2..S5 | Section 6.2; configuration for rules; ledger options open |
| R-10 | Client availability and unknown launch date; no single decision-maker | S0, all checkpoints | Agree decision-maker and weekly slot at CP1 |
| R-12 | Payment provider onboarding | S2 | Start in S0; sandbox first |
| R-11 | SMS registration | S1 | Start in S0 |
| R-08 | WhatsApp approval | S5 | Start early; fallback |
| R-04 | iOS PWA offline limits | S4, S7 | V1; sync on open; field test; fallback decision |
| R-03, G-33 | Regulation of prepaid balances and collecting for cooks | S2..S7 | Legal advice in S0; money and legal gate |
| R-02 | Money held for group members | S3 | Settlement as status only; legal check |
| R-05 | Capacity reserved for the whole period blocks capacity cuts | S3 | G-28, G-31 defaults, CP2 |
| R-07 | Reconciliation errors repeat | S2, S5 | Ledger invariants, daily reconciliation, reconciliation test |
| R-09, X-10 | Under-estimated scope | All | Section 8 |
| G-21 | Team and budget unknown | All | Input needed; plan has no dates |
| G-36 | Transition from the pilot and manual process undefined | S7 | Q34; pilot gate |

New in this document: R-13, G-36 (with Q34), and G-21 widened to include team and a single decision-maker.

## 11. Open items that most affect this plan

| ID | Needed to date or size the plan |
|---|---|
| G-21 | Launch date, budget, team, decision-maker |
| X-11, G-25 | Wallet semantics, blocks M09 spec |
| G-17, G-33, R-03 | Legal structure of the payment flow, gates real money |
| G-27 | Hosting, region, data rules |
| G-24, R-04 | Rider PWA viability |
| G-29, G-26 | Timeline, redirect cutoff, delivery deadline |
| G-36 | Pilot and transition |
| X-10 | Re-estimate |

## 12. What happens next

1. FDE reviews this document.
2. If approved, the five project-level documents are complete. The FDE then decides whether to start S0: prepare and hold the follow-up client call (`client-brief` skill), record the seven FDE decisions (`gap-review` skill can walk through them), and start the lead-time items.
3. Module specs are then written in the waves of `module-breakdown.md` section 7, using `docs/templates/module-spec.md`.
4. No application code until a module spec is Approved.

## 13. Approval

| Item | State |
|---|---|
| FDE review | Pending |
| Stages S0..S7, gates, critical paths | Proposed |
| Dates, effort, team | Not set (G-21) |
| Client validation | Not started |
| Module specs, plans, tasks, tests | Not started (CLAUDE.md rule 4) |
