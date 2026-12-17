# Dabba: Module Breakdown

**Document status: Draft for FDE review. Not approved. Not client-validated.**
Depends on: `project-specification.md`, `architecture.md`, `technology-stack.md` (all approved by the FDE). Followed by: `implementation-plan.md`, then module specs in `docs/templates/module-spec.md` format.
Scope: what each of the 14 active modules (M01..M15 with M10 retired and merged into M08, DEC-049) is responsible for, where the boundaries are, what each owns and exchanges, which requirements and decisions it relies on, what blocks its spec, and the order in which specs should be written. This is not a module spec, not a plan, not a task list and not a design of screens or tables.

Sources: [CALL], [REF] section 6, [BKL]. Registers: `docs/02-registers/`.

## 0. How to read this document

### 0.1 Flagging convention
Same as the earlier project documents. Each module's "Assumes" line lists every User-Decision or FDE-Default it relies on, in the form *X (DEC-nnn)*. The whole line reads as: **assumes** those items, **pending client validation**. Nothing in the decision log is client-validated.

### 0.2 Status of what is below
| Content | Status |
|---|---|
| Module list M01..M15 (M10 retired, merged into M08) and the one-line names | Fixed by CLAUDE.md, amended by DEC-049 (User-Decision) |
| Dependency rules (section 4.1) | User-Decision DEC-050. Replaces the call lists first drafted here, which contained cycles |
| Requirement-to-module mapping | Taken from the register's Module column; differences noted |
| Responsibilities, ownership rules (section 4), events, spec waves | **Proposed** (my recommendation). Become decisions only when the FDE approves this document |
| Backlog mapping and hours | Draft. [BKL] hours are the original draft figures, known to be low (X-10, R-09) |

### 0.3 Spec-readiness labels
| Label | Meaning |
|---|---|
| Ready | Spec can be written now. Unvalidated decisions are flagged, as CLAUDE.md rule 3 allows |
| Ready after FDE choice | Spec cannot be written until the FDE makes a named internal decision |
| Conditional | Spec can start; a named section is provisional until the client answers |
| Blocked | Spec cannot be written (none at present) |

No module is Blocked. Readiness is about writing the spec, not about validation.

## 1. Module map

Type, dependencies and order are from `business-analysis.md` section 7 and 8 and `architecture.md` 5.2.

| # | Module | Type | Depends on | Primary roles | Spec wave | Readiness |
|---|---|---|---|---|---|---|
| M01 | Platform Foundation and Rules Config | Foundational | none | Ops (rules), engineers | 1 | Ready |
| M02 | Identity and User Management | Foundational | M01 | all | 1 | Ready (default DEC-059) |
| M03 | Cook Management | Foundational | M02 | Cook, Ops | 1 | Ready |
| M04 | Menu and Pricing | Foundational | M03, M02 | Cook, Customer | 1 | Ready |
| M09 | Payments and Financial Management | Core | M01, M02 | Customer, Payer, Cook, Finance | 2 (first) | Ready (wallet model decided, DEC-051) |
| M05 | Capacity and Meal Allocation | Core | M04, M03, M01 | Cook, Ops | 2 | Ready (defaults DEC-054, 055) |
| M06 | Group and Subscription Management | Core | M05, M09, M04, M02, M14 | Customer, Group member, Payer | 2 (last) | Conditional (needs M05 and M09 specs) |
| M07 | Skip, Pause and Redirect | Dependent | M05, M06, M09, M01 | Customer, Ops | 3 | Conditional (G-29, X-11) |
| M08 | Delivery and Container Management (includes former M10) | Dependent | M05, M02, M09 | Rider, Ops, Cook | 3 | Conditional (G-24, G-26, G-29) |
| M10 | (retired, merged into M08, DEC-049) | n/a | n/a | n/a | n/a | n/a |
| M11 | Cook Replacement | Dependent | M05, M03, M04, M09 | Cook, Customer, Ops | 3 | Ready |
| M12 | Complaint and Compensation | Dependent | M08, M09, M05 | Customer, Ops, Finance | 3 | Ready |
| M14 | Trial, Referral and Ratings | Dependent | M02, M09, M04 | Customer, Ops | 3 | Conditional (G-35, G-32) |
| M13 | Notification and Alerts | Cross-cutting | consumes events from all | all | 4 | Ready |
| M15 | Ops Console and Reporting | Top layer | reads from all | Ops, Finance | 4 | Ready |

Ordering note (dependency columns above follow section 4.1): `business-analysis.md` section 10 lists "M01-M04, then M05/M06/M09". This document places **M09 first within wave 2** because payments are built before subscription checkout (**assumes** DEC-038, pending client validation) and M09 depends only on M01 and M02. M06 comes last in wave 2 because checkout needs both M05 and M09.

### 1.1 Dependency graph
Each module lists the modules it **calls** (DEC-050). Events are not listed: they never create a dependency. M01 is implicit for every module and is listed only where a spec names a call. M13 and M15 consume events or read; M13's three read queries (DEC-062) are shown in its row.

| Module | Calls |
|---|---|
| M01 | none |
| M02 | M01 |
| M03 | M02, M01, M09 (payee details only, DEC-060) |
| M04 | M03, M02, M01 |
| M05 | M04, M03, M01 (also pushes availability to M04) |
| M09 | M01, M02 (calls no business module) |
| M14 | M02, M09, M04 (pushes rating summary to M04) |
| M06 | M05, M09, M04, M02, M14 |
| M07 | M05, M06, M09, M01 |
| M08 | M05, M02, M09 |
| M11 | M05, M03, M04, M09 |
| M12 | M08, M09, M05, M01, M02 |
| M13 | consumes events; read-only queries to M02 (`ResolveRecipient`, `ListUsersByRole`) and M05 (`ListUpcomingMealRecipients`), DEC-062; no commands; never called by business modules |
| M15 | consumes events or reads; never called by business modules (override and export commands: audit item 21, still open) |

Checked after the DEC-060 and DEC-062 edits: M09 calls only M01 and M02, and M13 calls nothing that calls it, so no cycle is added (re-run the mechanical check when the audit fixes are done). M05 never calls M06 or M07; M04 never calls M05 or M14.

## 2. Backlog and requirements coverage

### 2.1 Backlog mapped to modules
[BKL] has 88 tasks and 676 hours (draft). Each task is placed with its primary owner. Rule used: an admin screen belongs to the module whose data it edits; M15 owns the console shell, the live dashboard, the alert inbox, manual override and reports (section 4, item O9). App shells go with the module of the app's main users.

| Module | [BKL] tasks | Draft hours |
|---|---|---|
| M01 | F-01..F-08, I-06, M-07 | 69 |
| M02 | I-01..I-05, S-01 | 44 |
| M03 | C-01, C-07, M-06 | 17 |
| M04 | C-02, C-03, S-02, S-03 | 35 |
| M05 | C-04, C-05, C-06, O-01, O-03, O-05, O-07 | 55 |
| M06 | S-04, S-05 | 20 |
| M07 | S-06, S-07, S-08, O-02 | 26 |
| M08 (incl. former M10) | R-01..R-08, S-10, M-09 | 82 |
| M09 | P-01..P-04, P-06..P-08, S-12, C-08, M-08 | 93 |
| M11 | O-04, O-06 | 22 |
| M12 | P-05, M-05, S-11 | 24 |
| M13 | N-01..N-03 | 21 |
| M14 | S-09 | 8 |
| M15 | M-01..M-04 | 38 |
| Module total | 69 tasks | 554 |
| Discovery and decisions | D-01..D-10 | 40 |
| QA, pilot, deployment | Q-01..Q-09 | 82 |
| Total | 88 tasks | 676 |

Notes:
- S-11 "Rating and issue reporting" mixes two modules' work: issue reporting (M12) and ratings (M14). It is placed in M12; the ratings half has no other task.
- M-06 "Cook and rider approvals" is placed in M03. The rider half touches M02 (rider activation).
- D-10 is partly closed by DEC-002/003 (`technology-stack.md` section 11).
- M08 now carries the box tasks R-06 and M-09 (14 hrs) after the merge (DEC-049).
- M14 has 8 hours and M07, M06 are small compared with their real scope (X-10). The numbers are only the original draft.

### 2.2 Scope that has no backlog task
These come from the decisions and requirements, not from [BKL]. They widen conflict X-10, which has been updated. Not estimated here.

| Module | Scope with no [BKL] task | Basis |
|---|---|---|
| M01 | Holiday-calendar administration; audit read screens | DEC-018, NFR-03 |
| M02 | Phone change and account recovery; multi-role users | G-35, DEC-004/005 |
| M03 | Cook and rider document verification workflow | DEC-007, G-18 |
| M04 | Ranking and new-cook exposure in the cook list | FR-27, BR-14, DEC-045 |
| M05 | Slot release and capacity-change rules | G-28, G-31 |
| M06 | Group member exit, payer notification and settlement status; renewal; proration | FR-10, DEC-021, DEC-024, G-32 |
| M09 | Wallet holds and low-balance handling; member-level payment allocation; refund settlement; failed/duplicate payment handling; invoices | DEC-020, 035, 036, G-25 |
| M11 | Customer approval for a higher-priced replacement | DEC-040 |
| M13 | Notification templates in two languages | DEC-006, G-34 |
| M14 | Referral reward processing; ratings-based ordering | FR-24, DEC-044, 045 |
| All | Data retention, export and deletion | G-27 |

### 2.3 Requirements without a software module owner
| ID | Why | Where it goes |
|---|---|---|
| OR-04 Daily meal and delivery cycle | A cross-module flow, not one module | M05 (orders), M08 (delivery), M09 (money). Defined end to end in `architecture.md` 9.2 |
| OR-06 Training, runbooks, pilot monitoring | Delivery work, not software | `implementation-plan.md` ([BKL] Q-08, Q-09) |
| NFR-08 CI/CD, environments, monitoring | Platform work | M01 |
| NFR-04 Protect personal and payment data | Every module | M01 and M02 set the baseline; each spec applies it |

All other FR, BR, NFR, OR, FIN, INT and UR IDs have an owning module in section 3.

## 3. Modules in detail

Each module lists: responsibility, scope boundary, requirements, decisions assumed, data owned, interfaces and events, patterns used, open items that affect its spec, backlog, readiness. "Provides" means interfaces other modules call. Event names are **Proposed** (architecture P6).

### M01 Platform Foundation and Rules Config
**Responsibility.** The shared base every module stands on: repository and environments, CI/CD, API skeleton and permission hooks, the rules configuration service, the working-day and holiday calendar, the audit log, clock, the event outbox and idempotency helper, file-storage port, the i18n framework and monitoring.
**In scope.** Typed rule definitions with versions and effective dates; "value on date D" lookups; audit of rule changes; holiday calendar CRUD; the Ops screen to edit rules (rule screens are owned here, hosted in the admin app).
**Not here.** The values of the rules (Pending or FDE-Default); money; user roles (M02).
**Requirements.** NFR-10, NFR-03, NFR-07, NFR-08, NFR-09, NFR-05, BR-16 (calendar). INT-05 port.
**Assumes.** Rules as versioned, effective-dated runtime configuration edited by Ops (DEC-047); Mon-Fri minus public holidays with an admin holiday calendar (DEC-018); English and Hindi, extensible (DEC-006); React, NestJS, PostgreSQL modular monolith (DEC-003); 50 cooks and 2,000 subscribers (DEC-001).
**Owns data.** Rule definitions and versions, holiday calendar, audit entries, outbox events, idempotency records.
**Provides.** `ConfigService(key, onDate)`, `CalendarService` (working day, next working day), `AuditService`, `Clock`, event publishing, idempotency helper, storage port, translation resources.
**Calls.** None (foundation).
**Events.** `RuleChanged`.
**Patterns.** P5, P6, P9; boundary rules (architecture 4.2).
**Open items.** G-16 (who may edit; approval step, Q20), G-21 (budget), G-27 (hosting, retention), G-29 (times are config).
**Backlog.** F-01..F-08, I-06, M-07.
**Readiness.** Ready. The spec assumes Ops can edit rules with an audit trail and no approval step, pending Q20.

### M02 Identity and User Management
**Responsibility.** Who a person is and what they may do: phone OTP, sessions, roles and permissions, profiles (customer, rider), addresses, dietary preferences, locale, onboarding status and ops approval for riders.
**In scope.** Registration and login for all roles; role assignment; customer profile and multiple addresses; diet preferences (Jain, no onion/garlic, allergies); rider profile and activation; customer app shell and login.
**Not here.** Cook profile, kitchen and documents (M03); group membership (M06); money.
**Requirements.** FR-06 (preferences), FR-32 (rider approval; cook part in M03), NFR-04, NFR-07, OR-05 (rider part), UR-C1 (profile part), INT-04.
**Assumes.** Phone OTP for all roles (DEC-004); roles Customer, Cook, Rider, Ops, Finance (DEC-005); English and Hindi (DEC-006); cooks and riders onboarded with ops approval and documents (DEC-007); trial identity is the verified phone (DEC-043).
**Owns data.** Users, phone identities, role assignments, sessions, profiles, addresses, diet preferences, rider profile and status.
**Provides.** `Authenticate`, `CurrentUser(roles, ownerships)`, `GetProfile`, `GetAddresses`, `GetDietPreferences`, `ActivateRider`.
**Calls.** M01 (config, audit), SMS adapter (INT-04) through M13 or a port.
**Events.** `UserRegistered`, `RoleChanged`, `RiderActivated`.
**Open items.** G-35 (phone change, multi-role, shared phones; Q33), G-18 (documents; shared with M03), G-27, G-30 (what group payers may see, with M06), R-11 (SMS registration lead time).
**Backlog.** I-01..I-05, S-01.
**Readiness.** Conditional. G-35 affects session, recovery and trial checks; the spec can mark that section provisional.

### M03 Cook Management
**Responsibility.** The cook as a business partner: profile, kitchen, food types, documents, bank or UPI details, approval, active status, planned leave and same-day unavailability, ops pause or deactivation, the cook app shell.
**In scope.** Cook onboarding with ops approval; leave calendar and "cannot cook today" reports (the trigger for M11); status changes by Ops; cook approvals screen.
**Not here.** Menu and prices (M04); capacity (M05); ratings logic (M14); payouts (M09).
**Requirements.** FR-14, FR-32 (cook part), OR-05, UR-K1 (profile, unavailability), INT-05, INT-06 (data capture).
**Assumes.** Cook reports unavailability in the app or books leave in advance (DEC-008); ops pauses or deactivates cooks manually (DEC-010); onboarding with ops approval and documents (DEC-007).
**Owns data.** Cook, kitchen, documents (references), bank/UPI details, leave records, status history.
**Provides.** `GetCook`, `IsCookAvailable(date)`, `ListActiveCooks`, `SetCookStatus`.
**Calls.** M02, M01, storage port.
**Events.** `CookApproved`, `CookStatusChanged`, `CookUnavailable`, `CookLeaveBooked`.
**Patterns.** P9; documents under the strict-access area (architecture 8.3).
**Open items.** G-18 (document list; spec makes document types configurable), G-20 (festival days), G-28 (leave versus reserved slots), G-27, Q12.
**Backlog.** C-01, C-07, M-06.
**Readiness.** Ready.

### M04 Menu and Pricing
**Responsibility.** What a cook offers and at what price, and how customers find it: weekly menu with one fixed meal per day, diet and allergen tags, per-meal price with effective dates, cook listing and discovery (diet filters, distance, ratings), cook detail view.
**In scope.** Menu authoring and copy-last-week; price setting with future-only effect; list ordering (ranking input from M14); availability display (read from M05).
**Not here.** Choosing among dishes in a day (out of scope, DEC-011); rating calculation (M14); capacity (M05).
**Requirements.** FR-01, FR-11, FR-13, FR-06 (tags), BR-07, BR-08, BR-14 (list order, with M14), BR-17.
**Assumes.** One fixed menu per day with no dish choice (DEC-011); price changes apply to future periods only (DEC-012); pricing unit is a per-meal price set by the cook (DEC-013); lunch only (DEC-014); the customer picks the cook and ranking only orders the list (DEC-009).
**Owns data.** Weekly menu, menu items, diet tags, price versions.
**Provides.** `GetMenu(cook, date)`, `GetPrice(cook, onDate)`, `SearchCooks(location, filters)`, `SetAvailabilitySummary` (called by M05), `SetRatingSummary` (called by M14). The summaries are for listing only; the authoritative capacity check is the atomic reservation in M05.
**Calls.** M03, M02 (addresses), M01, maps adapter (geocoding). Receives availability pushed by M05 and the rating summary pushed by M14; never calls them (DEC-050).
**Events.** `MenuPublished`, `PriceChanged`.
**Open items.** G-26 (service area, "near me" radius), G-13 (ranking factors), G-32 (when a new price starts for a renewing subscriber), G-34 (language of cook-written menu), Q11 (capacity by diet type).
**Backlog.** C-02, C-03, S-02, S-03.
**Readiness.** Ready.

### M09 Payments and Financial Management
**Responsibility.** All money. The ledger, accounts and wallet balances, the payment provider integration, allocation of a payment to member wallets, the charge for a delivered meal, skip credits, refunds, commission, weekly cook payouts, daily reconciliation, month-end reporting, finance screens, earnings and wallet views, invoices.
**In scope.** The single money path (architecture P2); posting interface for every other module; webhook handling with idempotency; payout batches and statements; reconciliation.
**Not here.** Deciding who is at fault or how much compensation is (M12 decides, M09 posts); deciding that a meal was delivered (M08); the group itself (M06).
**Requirements.** FR-31, FR-02 (money part), FR-09 (allocation), BR-04, BR-09, BR-10, FIN-01..FIN-11, NFR-03, UR-F1, INT-01, INT-06, INT-07.
**Assumes.** Prepaid wallet charged per delivered meal (DEC-033); weekly payout on delivered meals with a flat configurable commission deducted at payout (DEC-034); refunds to wallet by default and to source on request or exit, refund = paid minus consumed (DEC-035); idempotency keys and automatic refund of duplicates (DEC-036); double-entry append-only ledger with daily reconciliation (DEC-037); payments built before checkout (DEC-038); skipped meals credited to wallet (DEC-027); payment allocated per member, payer recorded separately (DEC-020); failed deliveries per DEC-031.
**Owns data.** Accounts, postings and lines, payments, allocations, refunds, payout runs and statements, reconciliation runs.
**Provides.** `Post(lines, key)`, `GetBalance(account)`, `AllocatePayment`, `ChargeDelivered(order)`, `CreditSkip`, `Refund`, `ComputeExitAmount(subscription)`, `RunPayout`, `Reconcile`.
**Calls.** M01, M02 (identity), payment adapter (INT-01).
**Events.** `PaymentReceived`, `PaymentFailed`, `WalletCredited`, `OrderCharged`, `RefundIssued`, `PayoutRunCompleted`, `ReconciliationMismatch`.
**Patterns.** P2, P5, P9.
**Open items.** **X-11 and G-25 (wallet semantics) must be decided first.** G-11 (commission %, refund formula; Q5, Q6), G-17, G-33, R-03 (regulation; Q8, Q31), R-02 (money held for others), R-07, R-12 (provider onboarding), G-19 (rider pay, if in scope), Q23.
**Backlog.** P-01..P-04, P-06..P-08, S-12, C-08, M-08.
**Readiness.** Ready. The wallet model is decided: hold at order generation, convert on delivery (DEC-051, architecture P2 option B), low balance (DEC-052) and period end (DEC-053). To be validated by the client (Q23). Consequences for M06 and M07 are carried in their specs.

### M05 Capacity and Meal Allocation
**Responsibility.** Never exceeding a cook's capacity, and turning subscriptions into each day's orders. Capacity per cook and date, slot reservation, daily order generation, the order state machine, the cook's prep summary and "mark ready".
**In scope.** Capacity default and per-date override; atomic reservation of all days of a period; generation of orders for a business date from subscriptions, working-day rules, skips, pauses and leave; order states and transitions; prep summary with allergy notes; edge-case tests.
**Not here.** Delivery task content (M08); money (M09); cook search (M04); cutoff times and the skip request itself (M07).
**Requirements.** FR-12, FR-16, FR-17, BR-05, BR-06 (with M11), BR-16, NFR-02, UR-K1 (prep summary, ready), OR-04 (orders part).
**Assumes.** Capacity is max meals per day with per-date override (DEC-015); slots reserved at subscription for the whole period (DEC-016); working days Mon-Fri minus public holidays (DEC-018); no replacement leads to refund plus compensation (DEC-017); one meal per subscription per day (assumption A-08).
**Owns data.** Capacity days, slot reservations (each carrying subscription, member, address and price snapshot and any skip, pause or redirect mark), daily orders, order events.
**Provides.** `Reserve(cook, dates, subscriptionRef, snapshot, key)`, `Release`, `MarkDateException(reservation, kind)` (skip, pause), `SetDateAddress` (redirect), `GenerateOrders(date)`, `GetOrder`, `TransitionOrder(order, event)`, `GetAvailability(cook, dates)`.
**Calls.** M03 (availability), M04 (menu; pushes availability summary), M01 (config, calendar). Does **not** call M06 or M07; they call M05 (DEC-050).
**Events.** `SlotsReserved`, `SlotsReleased`, `OrderGenerated`, `OrderStateChanged`, `CapacityLow`, `OrderGenerationFailed`.
**Patterns.** P1, P3, P4.
**Open items.** G-28 (cook lowers capacity or takes leave after reservation), G-31 (slot release on skip, pause, leave), G-32 (renewal), G-29 (timeline), G-20, G-06 (capacity by diet type; Q11), R-05.
**Backlog.** C-04, C-05, C-06, O-01, O-03, O-05, O-07.
**Readiness.** Conditional. The spec can proceed with explicit FDE defaults for G-28 and G-31 (to be recorded as FDE-Default decisions first, since neither exists yet).

### M06 Group and Subscription Management
**Responsibility.** The customer's agreement with Dabba: groups, members, payer arrangement, subscriptions and periods, cook change, checkout orchestration, member exit, default address and per-member override.
**In scope.** Group creation and invitations; individual customer as a degenerate case; selecting cook and period; checkout in one transaction (capacity + wallet + subscription, architecture 9.1); calendar-month terms with proration; cook change for future days; member exit with calculation request; customer subscription screens.
**Not here.** Slot arithmetic (M05); posting money (M09); skip, pause, redirect (M07).
**Requirements.** FR-02, FR-07, FR-08, FR-09 (group side), FR-10, BR-15, UR-C2.
**Assumes.** Groups are in launch scope (DEC-048); group is a container of independent member subscriptions (DEC-019); one payer or each member pays, payer separate, payments allocated per member (DEC-020); member leaves alone, unused balance computed, payer notified, settlement tracked separately, Dabba not liable for member-to-member settlement (DEC-021); common default address with per-member override (DEC-022); cook change for future days only, balance carries over (DEC-023); calendar-month term with proration by remaining working days (DEC-024); payments before checkout (DEC-038).
**Owns data.** Groups, members, payer arrangement, subscriptions, periods, settlement status records.
**Provides.** `CreateGroup`, `Subscribe`, `ChangeCook`, `LeaveGroup`, `GetGroupView`. (Active subscriptions for a date are not asked of M06; M05 already holds them as reservations.)
**Calls.** M05 (reserve, release), M09 (allocate, check balance, exit amount), M04 (price, menu), M02 (profile, address), M14 (trial eligibility check at checkout).
**Events.** `SubscriptionActivated`, `SubscriptionChanged`, `MemberLeft`, `SubscriptionEnded`, `GroupCreated`.
**Patterns.** P1 (transaction), P10.
**Open items.** G-23 (payer leaves), G-30 (privacy), G-32 (renewal), G-25 (wallet), R-02, Q9, Q10, Q7 (confirm group model; assumed in scope, DEC-048).
**Backlog.** S-04, S-05 (to be rewritten, X-04).
**Readiness.** Conditional. Cannot be completed before the M05 and M09 specs exist (checkout spans them).

### M07 Skip, Pause and Redirect
**Responsibility.** Member-level changes to a day's meal within the cutoff: skip a day, pause for a period, redirect to another address.
**In scope.** Request intake and eligibility against the cutoff (as of the rule in force, P5); sick-day exception handled by Ops; pause limits; effect on the order (via M05) and on money (via M09).
**Not here.** Slot ownership (M05); ledger entries (M09); cook-side cancellations (M11).
**Requirements.** FR-03, FR-04, FR-05, BR-01, BR-02, BR-03, UR-C1.
**Assumes.** Cutoff is configurable with default previous working day 18:00 (DEC-025); one same-day sick-day skip a month at ops discretion, Dabba absorbs the cook cost, a later skip is charged (DEC-026); skipped meal credited to wallet, no period extension (DEC-027); pause between 1 working day and 30 days (DEC-028).
**Owns data.** Skip, pause and redirect requests with the rule version applied.
**Provides.** `RequestSkip`, `RequestPause`, `RequestRedirect`, `GrantSickDayException`.
**Calls.** M01 (cutoff, calendar), M05 (`MarkDateException`, `SetDateAddress`), M09 (credit or charge), M06 (subscription and member lookup).
**Events.** `MealSkipped`, `PauseStarted`, `PauseEnded`, `MealRedirected`.
**Open items.** G-07 (cutoff, who pays ingredient cost; Q4), G-22 (redirect and sick-day money), G-29 (**same-day redirect versus previous-day cutoff**), G-31 (slot release), X-11 (what a skip does to money), Q27, Q29.
**Backlog.** S-06, S-07, S-08, O-02.
**Readiness.** Conditional on the M09 wallet decision and G-29.

### M08 Delivery and Container Management
(Includes the former M10 Container Management, merged by DEC-049. The ID M10 is retired.)
**Responsibility.** Getting meals from kitchens to customers, including when the network fails, and getting the steel boxes back. Pickup and delivery tasks, multi-pickup routes with a stop limit, manual rider assignment, the rider PWA, offline sync, proof of delivery, drop instructions, failed deliveries, rider issue reports, customer-facing meal status, box issue and return, overdue flags.
**In scope.** Task generation from orders; routing and grouping by kitchen and destination; rider assignment by Ops; sync protocol and pending/synced/rejected states; photo and notes; reception-handoff instructions; failed-delivery reason and fault attribution input; the charge request to M09 on a delivered or failed meal; box handover recorded in the same rider flow, overdue flag after N days, box inventory view and alert.
**Not here.** Deciding the charge amount or refund (M09); complaint outcome (M12); deposits, penalties and loss charges (not at launch, DEC-039).
**Requirements.** FR-18, FR-19, FR-20, FR-21, FR-22, FR-30, NFR-01, UR-R1, OR-02 (box overdue), OR-04 (delivery part), INT-02.
**Assumes.** Multi-pickup routes with a stop limit, ops assigns riders manually at launch (DEC-029); proof is timestamp plus optional photo plus handoff note (DEC-030); a failed delivery is charged unless the fault is Dabba's or the rider's (DEC-031); client-generated event IDs, idempotent sync, visible state, terminal states win (DEC-032); rider app is an offline-first PWA (DEC-002); steel boxes tracked only, no deposit, overdue flag after N days, loss charge pending (DEC-039); status tracking only, no live GPS (A-09); M10 merged into M08 (DEC-049). All pending client validation.
**Owns data.** Delivery tasks, routes, assignments, proof items, sync commands, issue reports, boxes (individual or counted, see open items), box movement events, overdue flags.
**Provides.** `GetRiderDay(rider)`, `SubmitCommands(rider, commands)`, `AssignRider`, `GetOrderStatus`, `RecordBoxIssue`, `RecordBoxReturn`, `ListOverdueBoxes`.
**Calls.** M05 (orders, state transitions), M02, M09 (`ChargeDelivered`, failed-delivery charge), M01 (N days, stop limit), maps adapter. Does **not** call M06: the order carries the address and group consolidation key it needs (DEC-050).
**Events.** `TaskCreated`, `PickedUp`, `Delivered`, `DeliveryFailed`, `RiderIssueReported`, `SyncRejected`, `UnsyncedCommandsAged`, `BoxOverdue`, `BoxLost`.
**Patterns.** P3, P7.
**Open items.** G-24 (iOS offline spike V1), G-19 (rider employment model, pay, route limits; Q17), G-26 (delivery deadline), G-29, G-09, R-04. G-10 (deposit, penalty, loss charge; Q15), and **individual box IDs ([REF] Gap 10) versus a count per customer ([BKL] R-06)**, recorded in G-10; the spec must pick one.
**Backlog.** R-01..R-08, S-10, M-09 (the box tasks are R-06 and M-09).
**Readiness.** Conditional. The spec can be written now; the rider-app packaging depends on technical validation V1 (`technology-stack.md` section 9). This is the largest module spec after M09; box tracking is a self-contained section.

### M10 (retired)
Merged into M08 Delivery and Container Management by DEC-049. The ID is not reused and other module IDs are not renumbered.

### M11 Cook Replacement
**Responsibility.** When a cook cannot cook, find another and keep the promise of a lunch, or fail safely.
**In scope.** Affected-order identification; compatible-cook search (diet, capacity, menu, price); offers with a time limit; accept or decline; customer approval above the original price; ops fallback; unresolved cases leading to refund plus compensation.
**Not here.** Cook leave records (M03); slot arithmetic (M05); posting (M09).
**Requirements.** FR-15, FR-14 (flow part), BR-06, OR-03, UR-K2.
**Assumes.** Auto-search for a compatible cook with capacity; price at or below the original is auto-accepted, higher needs customer approval; the cook accepts or declines in a time limit; then ops (DEC-040); no replacement gives refund plus compensation (DEC-017); cook unavailability reporting (DEC-008).
**Owns data.** Replacement cases and offers.
**Provides.** `OpenCase`, `RespondToOffer`, `EscalateCase`.
**Calls.** M03, M04, M05, M09. Notifications reach M13 through events.
**Events.** `ReplacementOffered`, `ReplacementAccepted`, `ReplacementUnresolved`.
**Patterns.** P8, P1.
**Open items.** G-08 (approval and price-difference policy; Q12), G-20 (festival days), G-28.
**Backlog.** O-04, O-06.
**Readiness.** Ready.

### M12 Complaint and Compensation
**Responsibility.** Evidence, fault, and fair compensation.
**In scope.** Customer issue intake with photo; automatic attachment of the order's event history; Ops investigation; fault assignment; compensation tier selection; approval; the compensation screen.
**Not here.** Automatic charge-back (excluded, BR-13); ledger entries (M09); rider delay evidence capture (M08).
**Requirements.** FR-25, FR-26, BR-12, BR-13, FIN-06, UR-O1 (compensation part).
**Assumes.** Photo evidence, ops investigates, assigns fault, approves compensation, no automatic charge-back, compensation tiers configurable (DEC-041).
**Owns data.** Complaints, evidence, fault assignments, compensation decisions.
**Provides.** `RaiseComplaint`, `AssignFault`, `ApproveCompensation`.
**Calls.** M08, M05 (history), M09 (post), M01 (tiers), M02.
**Events.** `ComplaintRaised`, `ComplaintResolved`, `CompensationApproved`.
**Open items.** G-12 (amounts, fault-split rules; Q13), R-06 (cook attrition).
**Backlog.** P-05, M-05, S-11.
**Readiness.** Ready; amounts are configuration.

### M13 Notification and Alerts
**Responsibility.** Telling the right person at the right time, so Ops knows before the customer calls.
**In scope.** Channel adapters (web push, SMS, WhatsApp), templates in two languages, per-user language and channel, delivery log, retries and fallback; ops alert generation, priority, acknowledge and escalate.
**Not here.** Business decisions (every other module); the alert inbox screen (M15 hosts).
**Requirements.** FR-29, FR-33, OR-01, OR-02, INT-03.
**Assumes.** Channels web push, SMS and WhatsApp; ops alerts in the console with acknowledge and escalate (DEC-042); English and Hindi (DEC-006).
**Owns data.** Templates, notification log, ops alerts and acknowledgements.
**Provides.** `Notify(user, template, data)`, `RaiseAlert`, `Acknowledge`, `Escalate`.
**Consumes.** Events from every module (section 5).
**Patterns.** P6.
**Open items.** G-15 (owner, priority, escalation; Q19), G-34 (language of notifications, content; Q32), R-08 (WhatsApp approval), R-11.
**Backlog.** N-01..N-03.
**Readiness.** Ready, written last so the event list is stable.

### M14 Trial, Referral and Ratings
**Responsibility.** Growth and trust mechanics: one free trial per person, referral rewards, ratings and fair exposure for new cooks.
**In scope.** Trial eligibility checks and Ops review of hits; referral tracking and reward; ratings on delivered meals; the rating and exposure inputs that M04 uses to order the cook list.
**Not here.** Wallet postings (M09); list rendering (M04).
**Requirements.** FR-23, FR-24, FR-27, BR-11, BR-14.
**Assumes.** One trial per verified phone with device and address checks, length configurable (DEC-043); referral gives wallet credit to the referrer after the friend's first paid period (DEC-044); ratings only for delivered meals, minimum count before affecting ranking (DEC-045); the customer picks the cook (DEC-009).
**Owns data.** Eligibility keys, trial records, referrals, ratings.
**Provides.** `CheckTrialEligibility` (called by M06), `RecordReferral`, `SubmitRating`. Pushes the cook rating summary to M04.
**Calls.** M02 (phone, device), M09 (referral credit), M04 (push rating summary). Learns of a first paid period and of delivered meals through events from M06 and M08, so it does not call them (DEC-050).
**Events.** `TrialStarted`, `ReferralRewarded`, `RatingSubmitted`.
**Patterns.** P11.
**Open items.** G-14 (identity rule, trial length, reward; Q14), G-13 (ranking factors, sample, manipulation; Q16), G-35 (phone change and trial abuse), G-32.
**Backlog.** S-09 (ratings and referral have no task).
**Readiness.** Conditional on G-35 for the trial section.

### M15 Ops Console and Reporting
**Responsibility.** The Ops and Finance control room: shell and navigation, live "today" dashboard, alert inbox, manual reassign and override, reports.
**In scope.** Admin app shell and role-based navigation; live view of meals, cooks, riders, exceptions and progress; alert inbox UI over M13; manual override with audit through the owning module's interfaces; finance exports; cook, capacity and delivery reports; read models fed by events.
**Not here.** Screens that edit a module's own data (rules in M01, cook approvals in M03, finance in M09, boxes in M08, complaints in M12); business logic.
**Requirements.** FR-28, FR-29 (alerts view), FR-34, UR-O1, OR-02, OR-03 (view), FR-30 (Ops view).
**Assumes.** Live "today" dashboard, finance exports, cook, capacity and delivery reports (DEC-046); alerts with acknowledge and escalate (DEC-042); rules edited by Ops (DEC-047).
**Owns data.** Read models, report definitions, saved views.
**Provides.** The admin shell and the dashboards.
**Calls.** All modules' interfaces and events (read), `AuditService`.
**Open items.** G-15, G-29 (dashboard timeline), Q19.
**Backlog.** M-01..M-04.
**Readiness.** Ready, written last.

## 4. Ownership and boundary rules (Proposed)

These resolve places where two modules could both claim a responsibility. They apply to every module spec.

| # | Question | Owner and rule |
|---|---|---|
| O1 | Who owns the daily order? | M05. M08 and others change it only through `TransitionOrder` |
| O2 | Who decides a meal was delivered? | M08 records it (rider event). M05 changes the order state. M09 posts the charge on `Delivered` |
| O3 | Who posts money? | Only M09. Other modules request a posting (skip credit, compensation, referral credit, payout) and never write a balance |
| O4 | Who decides how much? | The module that owns the rule: M07 (skip credit eligibility), M12 (compensation amount), M14 (referral amount), M09 (commission, refund formula). Amounts and percentages are M01 configuration |
| O5 | Who frees a slot on skip, pause or leave? | M05 owns slots. M07 and M06 call M05 (`MarkDateException`, `Release`). Whether the slot may be resold is G-31 |
| O6 | Who owns cook change? | M06 orchestrates (the subscription); M05 reserves the new slots; M09 carries the balance |
| O7 | Who owns the price? | M04 (price versions). M06 snapshots the price at subscription. A price change never alters an active period (DEC-012) |
| O8 | Who owns ratings and exposure? | M14 computes. M04 orders the list using M14's output. M03 does not rank |
| O9 | Who owns admin screens? | The module whose data the screen edits. M15 owns the console shell, dashboard, alert inbox, override and reports |
| O10 | Who owns alerts versus notifications? | M13 generates both. M15 displays ops alerts. Business modules only publish events. **Open point:** [BKL] M-03 "Proactive alerts engine" sits in the Ops Console group while DEC-042 gives alerts to M13; the spec of M13 and M15 must confirm that M13 owns the engine and M15 only the inbox screen |
| O11 | Who owns the rider? | M02 owns the rider's identity and activation. M08 owns assignments, routes and tasks |
| O12 | Who owns box data? | M08 (former M10, DEC-049). Box handover is recorded in the same rider flow |
| O13 | Who owns the working-day calendar? | M01. Modules ask `CalendarService` and never compute working days |
| O14 | Who owns group data visibility? | M06 defines what a payer or member may see; M02 enforces it in authorisation. Rules are open (G-30) |
| O15 | Who owns the replacement flow? | M11 owns the case; M03 triggers it; M05 holds the order and slots; M09 posts refunds and compensation if unresolved |

### 4.1 Dependency rules (DEC-050)
**Assumes** these rules, pending client validation (User-Decision DEC-050). They replace the call lists first drafted in this document, which contained cycles (M04-M05, M05-M06, M05-M07, M08-M10, M04-M14-M06). Full text in `architecture.md` 5.3.
1. A dependency exists only where one module calls another. Events never create a dependency.
2. M05 is a lower layer. M06 and M07 call M05; M05 never calls them.
3. Shared read data is pushed down into M04 by M05 (availability) and M14 (rating summary). M04 never calls them.
4. M06 calls M14 for the trial check. M14 does not call M06.
5. M08 calls M09 to charge a delivered meal. M09 calls no business module.
6. The graph stays acyclic; a cycle is a build failure.

## 5. Event catalogue (Proposed, names provisional)

Events carry IDs and a version, not copies of other modules' data. Consumers are idempotent (architecture P6). Events are notifications only: a state change in another module happens by a call (section 4.1), never because an event was published. Detailed payloads belong to module specs.

| Event | Producer | Main consumers |
|---|---|---|
| `RuleChanged` | M01 | M15, M13 (for Ops), any cache |
| `UserRegistered` | M02 | M14 (trial check), M13 |
| `CookStatusChanged`, `CookUnavailable`, `CookLeaveBooked` | M03 | M11, M15, M13 |
| `MenuPublished`, `PriceChanged` | M04 | M13, M15 |
| `SubscriptionActivated`, `SubscriptionChanged`, `MemberLeft`, `SubscriptionEnded` | M06 | M14, M13, M15 |
| `SlotsReserved`, `SlotsReleased`, `CapacityLow` | M05 | M13, M15 |
| `OrderGenerated`, `OrderStateChanged`, `OrderGenerationFailed` | M05 | M08, M13, M15 |
| `MealSkipped`, `PauseStarted`, `PauseEnded`, `MealRedirected` | M07 | M08, M13, M15 |
| `TaskCreated`, `PickedUp`, `Delivered`, `DeliveryFailed`, `RiderIssueReported`, `SyncRejected`, `UnsyncedCommandsAged`, `BoxOverdue`, `BoxLost` | M08 | M12, M13, M14, M15 |
| `PaymentReceived`, `PaymentFailed`, `WalletCredited`, `OrderCharged`, `RefundIssued`, `PayoutRunCompleted`, `ReconciliationMismatch` | M09 | M06, M13, M15 |
| `ReplacementOffered`, `ReplacementAccepted`, `ReplacementUnresolved` | M11 | M13, M15 |
| `ComplaintRaised`, `ComplaintResolved`, `CompensationApproved` | M12 | M13, M15 |
| `TrialStarted`, `ReferralRewarded`, `RatingSubmitted` | M14 | M13, M15 |

## 6. Requirement-to-module map

Module column of `docs/02-registers/requirements.md`, refined by section 4. "Shared" means one module owns the rule and another the screen or mechanism.

| Requirement | Owner (shared with) |
|---|---|
| FR-01 | M04 (M14, M02) |
| FR-02 | M06 (M09) |
| FR-03, FR-04, FR-05 | M07 |
| FR-06 | M02 (M04) |
| FR-07, FR-08, FR-10 | M06 |
| FR-09 | M06 (M09) |
| FR-11, FR-13 | M04 |
| FR-12, FR-16, FR-17 | M05 |
| FR-14 | M03 (M11) |
| FR-15 | M11 |
| FR-18, FR-19, FR-20, FR-21, FR-30 | M08 |
| FR-22 | M08 |
| FR-23, FR-24, FR-27 | M14 (M04, M03) |
| FR-25, FR-26 | M12 |
| FR-28, FR-34 | M15 |
| FR-29, FR-33 | M13 (M15) |
| FR-31 | M09 |
| FR-32 | M03 (M02, M15) |
| BR-01..BR-03 | M07 |
| BR-04, BR-09, BR-10 | M09 |
| BR-05, BR-16 | M05 (M01) |
| BR-06 | M05 (M11) |
| BR-07, BR-08, BR-17 | M04 |
| BR-11, BR-14 | M14 (M04) |
| BR-12, BR-13 | M12 |
| BR-15 | M06 (M09) |
| NFR-01 | M08 |
| NFR-02 | M05 |
| NFR-03, NFR-08, NFR-09, NFR-10 | M01 |
| NFR-04 | M01, M02 (all) |
| NFR-05 | all (verified by tests, [BKL] Q-05) |
| NFR-06 | M03, M08, M04 front ends |
| NFR-07 | M01 (all) |
| OR-01, OR-02 | M13 (M15) |
| OR-03 | M11 (M15) |
| OR-04 | M05, M08, M09 (section 2.3) |
| OR-05 | M03, M02 |
| OR-06 | Delivery work (section 2.3) |
| FIN-01..FIN-11 | M09 (FIN-06 with M12) |
| INT-01, INT-06, INT-07 | M09 |
| INT-02 | M08 (M04, M02) |
| INT-03, INT-04 | M13, M02 |
| INT-05 | M01 port; used by M03, M08, M12 |
| UR-C1 | M02, M07, M08, M14 |
| UR-C2 | M06 |
| UR-K1 | M03, M04, M05 |
| UR-K2 | M11 |
| UR-R1 | M08 |
| UR-O1 | M15, M12, M11 |
| UR-F1 | M09 |

## 7. Spec order and what must be settled first

### 7.1 Waves (Proposed)
| Wave | Specs | Why this order |
|---|---|---|
| 0 | No spec. FDE decisions (7.2) | They remove ambiguity that would otherwise appear in several specs |
| 1 | M01, M02, M03, M04 | Foundational; each depends only on the previous |
| 2 | M09, then M05, then M06 | Payments before checkout (DEC-038); M06 needs both |
| 3 | M07, M08, M11, M12, M14 | Depend on wave 2 under the call rules of 4.1: M07 calls M05/M06/M09, M08 calls M05/M02/M09, M11 calls M05/M03/M04/M09, M12 calls M08/M09/M05, M14 calls M02/M09/M04 |
| 4 | M13, M15 | Consume from all; the event catalogue is stable by now |

Waves within a wave can overlap if there are separate authors. The client call (`questions-for-client.md`) should happen before wave 2 if possible, because wallet, capacity and renewal rules change those specs most.

### 7.2 FDE decisions requested before writing specs
These are internal decisions, not client questions. Each, once made, is recorded as a User-Decision or FDE-Default with a DEC- ID.

| # | Needed before | Decision | Register | Status |
|---|---|---|---|---|
| 1 | M09 spec | Wallet semantics | X-11, G-25 | Done: hold at order generation (DEC-051, User-Decision); low balance (DEC-052, User-Decision); period end (DEC-053, FDE-Default) |
| 2 | M05 spec | Cook lowering capacity or taking leave after reservation | G-28 | Done: DEC-054 (FDE-Default) |
| 3 | M05 spec | Slot release on skip, pause, leave | G-31 | Done: DEC-055 (FDE-Default) |
| 4 | M06 spec | Renewal and price change timing | G-32 | Done: DEC-056 (FDE-Default) |
| 5 | M07 spec | Same-day redirect cutoff and timeline | G-29 | Done: DEC-057 (FDE-Default); time values Pending |
| 6 | M08 spec (box section) | Individual box IDs or count per customer | G-10 | Done: count per customer and cook, DEC-058 (FDE-Default) |
| 7 | M02 spec | Phone change and multi-role users | G-35 | Done: DEC-059 (FDE-Default) |

All seven were settled at gap review on 2026-12-17. None is client-validated; each is flagged in the registers and in `questions-for-client.md`.

For each, the spec may also state "assumes X, pending client validation" without a decision if the FDE prefers to leave it Pending, but then the module cannot be Approved until the item is closed.

## 8. Findings while writing this document

Registers updated first (rule 7).

| Item | Register | Result |
|---|---|---|
| Phone change, account recovery, multi-role users | gap-tracker G-35, questions Q33 | New |
| Box tracking by individual ID versus count per customer | gap-tracker G-10 (widened) | Updated |
| Scope with no backlog task | conflicts X-10 (widened) | Updated |
| Order of specs differs slightly from `business-analysis.md` section 10 | Section 1 note | Explained, not a conflict |
| [BKL] M-07 and M-08 are screens; ownership rule O9 places them with M01 and M09 | Section 2.1 | Explained |
| Call lists in section 3 contained cycles (M04-M05, M05-M06, M05-M07, M08-M10, M04-M14-M06) although the declared dependencies did not; the event catalogue also made M09 a consumer of order events | decision-log DEC-049 (merge M10 into M08), DEC-050 (dependency rules); architecture 5.3 | Fixed in this document; graph rechecked acyclic |
| [BKL] M-03 alerts engine sits in the Ops Console group; DEC-042 assigns alerts to M13 | Ownership rule O10 (open point) | To be confirmed in the M13 and M15 specs |

No new source conflicts. No module was found to be missing from the CLAUDE.md list. M10 was found redundant as a separate module and is merged into M08 (DEC-049).

## 9. Approval

| Item | State |
|---|---|
| FDE review | Pending |
| Ownership rules O1..O15 | Proposed |
| Spec waves | Proposed |
| Module specs | None started. No application code until a module spec is Approved (CLAUDE.md) |
| Next document | `implementation-plan.md`, only after FDE approval of this one |
