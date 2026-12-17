# Dabba: Architecture

**Document status: Draft for FDE review. Not approved. Not client-validated.**
Depends on: `project-specification.md` (approved by the FDE). Followed by: `technology-stack.md`, `module-breakdown.md`, `implementation-plan.md`.
Scope: system structure, module boundaries, data and money architecture, the patterns that satisfy the hard requirements, integration, security and operations. It contains no module specifications, no schemas, no API contracts and no code.

Sources: [CALL] transcript, [REF] reference document, [BKL] backlog. Registers: `docs/02-registers/`.

## 0. How to read this document

### 0.1 Flagging convention
Same as the project specification. Anything resting on a User-Decision or FDE-Default reads:

> **Assumes** *X*, pending client validation (DEC-nnn).

Nothing in the decision log is client-validated today.

### 0.2 What is decided and what is proposed
| Kind | Examples | Label used here |
|---|---|---|
| Technology decisions | React, NestJS, PostgreSQL, modular monolith (DEC-003); web apps plus offline-first rider PWA (DEC-002) | User-Decision. **Assumes** these, pending client validation |
| Business-driven design decisions | Wallet charged per delivered meal (DEC-033), double-entry ledger (DEC-037), rules as runtime configuration (DEC-047), idempotent offline sync (DEC-032) | FDE-Default or User-Decision, flagged inline |
| Architecture patterns in section 7 (P1..P11) | Capacity reservation, outbox, sync protocol | **Proposed**. They are the architect's recommendation to satisfy a requirement. Not decisions until the FDE approves this document |
| Provider and infrastructure choices | Redis, queue, payment gateway, SMS, WhatsApp, maps, cloud | **Proposed**, and only named in `technology-stack.md`. This document uses neutral terms ("job queue", "payment provider") |
| Numeric quality targets | Section 12 | **Proposed**. No numbers have been given by the client |

### 0.3 Names and terms
Glossary terms only. Roles not people (CLAUDE.md rule 6). "Launch scope", "REF roadmap phase n" as defined in the project specification (X-12).

## 1. Architecturally significant requirements

These are the requirements that shape the structure. Everything else can be changed late; these cannot.

| # | Driver | Requirement IDs | Source | Status | Architectural consequence |
|---|---|---|---|---|---|
| A1 | Never allocate beyond capacity, even with simultaneous bookings | BR-05, FR-17, NFR-02 | CALL 00:01:51; REF 2.3 | Confirmed-Client (BR-05); NFR-02 Proposed | Atomic capacity reservation inside the database (P1) |
| A2 | Books tally to the rupee; no silent edits | FIN-04, FIN-08, FIN-09, NFR-03 | CALL 00:04:17; BKL P-02 | FIN-04 Confirmed-Client; FIN-08 FDE-Default | Double-entry append-only ledger, single money path (P2) |
| A3 | Rider can work offline and knows what was saved | FR-19, NFR-01 | CALL 00:02:44, 00:03:12 | Confirmed-Client (need) | Offline command log, idempotent sync, visible state (P7) |
| A4 | Rules change without a release | NFR-10 | BKL F-06, M-07 | FDE-Default | Effective-dated configuration service (P5) |
| A5 | Many modules, one team, one launch | NFR-09 | DEC-003 | User-Decision | Modular monolith with enforced boundaries (section 4) |
| A6 | Group is a container of independent member subscriptions | FR-08, FR-09 | REF Gap 1-4; DEC-019, 020 | User-Decision | Group and member records separate; money allocated per member (P10) |
| A7 | Ops learns of problems before customers | FR-29, OR-01, OR-02 | CALL 00:04:08 | Confirmed-Client | Domain events feed alerts; a console that is not a passive report (P6) |
| A8 | Daily cycle must run on time every working day | FR-16, BR-06 | CALL 00:02:04; REF 9.5 | FR-16 Proposed; BR-06 Confirmed-Client | Scheduled, idempotent, re-runnable jobs with monitoring (P4) |
| A9 | Fault and compensation must be traceable | FR-25, FR-26, BR-12, BR-13 | CALL 00:03:36; REF Gap 12 | FR-25 Confirmed-Client; FR-26 FDE-Default | Evidence, timestamps and audit on every order event |
| A10 | Cook and rider UI usable by non-technical people on weak networks | NFR-06, NFR-07 | BKL C-01, I-06 | Assumption (A-05); NFR-07 User-Decision | Mobile-first, low-data, two languages from the start |
| A11 | Personal and payment data protected | NFR-04 | REF 7.1 | Proposed | Role- and ownership-based access, data minimisation (section 11). Rules open (G-27) |

### 1.1 Sizing basis
**Assumes** 50 cooks and 2,000 subscribers, pending client validation (DEC-001, X-01). **Assumes** one meal per subscription per working day (A-08, pending client validation).

| Quantity | Derivation | Value |
|---|---|---|
| Meals per working day | 2,000 subscriptions x 1 | at most about 2,000 |
| Meals per cook per day (average) | 2,000 / 50 | about 40 |
| Working days per month | Mon-Fri minus holidays | about 20-22 |
| Ledger entries per delivered meal | customer charge, cook earning, commission (3 lines, possibly more) | about 3-6 |
| Ledger entries per month | 2,000 x 21 x about 5 | about 200,000 |

Conclusion: this is a small transactional workload. It does not need distributed systems, sharding or microservices. The difficulty is correctness (A1, A2, A3), not throughput. The peak is the morning window: order generation, cook prep, pickups and delivery marks all happen in a few hours (NFR-05 lists the morning peak; CALL 00:04:33 itself only gives the scale).

## 2. Constraints

| # | Constraint | Status | Flag |
|---|---|---|---|
| C1 | Frontend: React. Backend: NestJS. Database: PostgreSQL. Modular monolith | User-Decision | **Assumes** DEC-003, pending client validation |
| C2 | Customer, Cook, Admin = responsive web apps. Rider = PWA, offline-first | User-Decision | **Assumes** DEC-002, pending client validation |
| C3 | Phone OTP for all roles | User-Decision | **Assumes** DEC-004, pending client validation |
| C4 | Roles: Customer, Cook, Rider, Ops, Finance | User-Decision | **Assumes** DEC-005, pending client validation |
| C5 | English and Hindi at launch, extensible | User-Decision | **Assumes** DEC-006, pending client validation |
| C6 | Payments and wallet are built before subscription checkout | FDE-Default | **Assumes** DEC-038, pending client validation |
| C7 | India: INR, IST, Indian holiday calendar | Assumption | A-07. All dates and times in the system are IST, stored as UTC instants plus an explicit business date |
| C8 | Hosting, cloud provider, region, budget unknown | Pending | G-21, G-27 |
| C9 | No application code until a module spec is Approved | Rule | CLAUDE.md rule 4 |

## 3. System context

### 3.1 Context diagram

```
                    +------------------+   +----------------+   +----------------+   +------------------+
                    | Customer web app |   | Cook web app   |   | Rider PWA      |   | Admin web app    |
                    | (customer,       |   | (cook)         |   | (rider,        |   | (Ops, Finance)   |
                    |  group member,   |   | responsive     |   |  offline-first)|   | responsive       |
                    |  payer)          |   |                |   |                |   |                  |
                    +---------+--------+   +--------+-------+   +--------+-------+   +---------+--------+
                              \                    |                    |                    /
                               \                   |  HTTPS, one API    |                   /
                                +------------------+--------------------+------------------+
                                                   |
                                      +------------v-------------+
                                      |   Dabba backend          |
                                      |   (modular monolith)     |
                                      |  API process | Worker    |
                                      +--+------+------+------+--+
                                         |      |      |      |
                        +----------------+  +---+----+ |  +---+--------------+
                        | Relational DB  |  | Object | |  | Job scheduler    |
                        | (system of     |  | storage| |  | and queue        |
                        |  record)       |  | (photos|  |  | (Proposed)       |
                        +----------------+  | docs)  |    +------------------+
                                            +--------+
                                         |
          +------------------+-----------+-----------+------------------+
          |                  |                       |                  |
   +------v------+   +-------v-------+   +-----------v------+   +-------v-------+
   | Payment     |   | SMS / OTP     |   | Push, WhatsApp   |   | Maps / geo    |
   | provider    |   | provider      |   | providers        |   | provider      |
   | (INT-01,06) |   | (INT-04)      |   | (INT-03)         |   | (INT-02)      |
   +-------------+   +---------------+   +------------------+   +---------------+
```

All providers are **Proposed**; none is selected (INT-01..07). The boxes show roles, not products.

### 3.2 Actors and entry points
| Actor | Entry point | Network assumption |
|---|---|---|
| Customer, group member, payer | Customer web app | Normal mobile data or office wifi |
| Cook | Cook web app (mobile-first, low data) | Home wifi or mobile data (A-05) |
| Rider | Rider PWA | Unreliable. IT-park basement has none (CALL 00:03:12) |
| Ops, Finance | Admin web app | Office network |
| Payment provider | Webhooks into the backend | Must be treated as untrusted and retried |
| Scheduler | Time-based triggers into the worker | Internal |

## 4. Architectural style

### 4.1 Modular monolith
**Assumes** a modular monolith, pending client validation (DEC-003; [REF] 7 recommends it unless scale or independent deployment demands otherwise). Section 1.1 shows scale does not demand otherwise.

One codebase, one deployable backend image run in two roles:
- **API process** serves the four front ends.
- **Worker process** runs scheduled and queued jobs (daily order generation, payout, reconciliation, notifications, replacement timeouts).

Both roles use the same database. They scale separately if ever needed. This is the same code, not two services.

### 4.2 Boundary rules (Proposed, to be enforced by tooling)
1. Each module (M01..M15, M10 retired, DEC-049) owns its tables. No other module reads or writes them directly.
2. Modules talk through (a) a public service interface in the module's own package, or (b) domain events (P6). Nothing else.
3. Dependencies follow the direction in section 5.2. Circular dependencies are a build failure.
4. Money is only written through the M09 ledger interface (P2). No module writes a balance.
5. Business rule values are only read through the M01 configuration interface (P5). No module hard-codes a cutoff, a percentage or a tier.
6. Time and business date are only obtained through a clock and calendar interface (so tests can fix time and the holiday calendar is respected).
7. External providers are only reached through adapters (section 10). No provider SDK type appears in a module's domain code.

### 4.3 Front ends
Four applications (CALL 00:04:37 asks for four). **Assumes** React and responsive web, rider as PWA, pending client validation (DEC-002, 003).

| App | Roles | Notes |
|---|---|---|
| Customer web | Customer, group member, payer | Responsive. English and Hindi |
| Cook web | Cook | Large controls, low data, English and Hindi (A-05) |
| Admin web | Ops, Finance | Desktop first; responsive |
| Rider PWA | Rider | Installable, local storage, sync queue. Separate build because the offline shell and storage have different constraints |

Whether the three non-rider apps are one React codebase with role-based routes or three builds sharing a component and i18n library is a `technology-stack.md` decision. The architecture requires only: one API, one shared contract definition, one translation resource set, and the rider app as its own installable package.

## 5. Logical architecture

### 5.1 Layers
```
+------------------------------------------------------------------+
| Presentation: customer web | cook web | admin web | rider PWA     |
+------------------------------------------------------------------+
| API layer: authentication, authorisation, validation, versioning  |
+------------------------------------------------------------------+
| Application layer: use-case orchestration per module              |
+------------------------------------------------------------------+
| Domain layer: rules, state machines, invariants (per module)      |
+------------------------------------------------------------------+
| Cross-cutting: config (M01), audit, events/outbox, clock/calendar,|
| idempotency, i18n, file storage, notifications port (M13)         |
+------------------------------------------------------------------+
| Infrastructure: database, object storage, queue, provider adapters|
+------------------------------------------------------------------+
```

### 5.2 Module map and dependency direction
Module list from CLAUDE.md. Dependencies from `business-analysis.md` section 8. "Depends on" means calls the module's interface. Domain events never create a dependency (DEC-050, section 5.3).

| Module | Type | Depends on | Owns (conceptual data) |
|---|---|---|---|
| M01 Platform Foundation and Rules Config | Foundational | none | Rule definitions and versions, holiday calendar, audit log, feature flags, i18n resources |
| M02 Identity | Foundational | M01 | Users, phone identity, roles, sessions, customer profile, addresses, diet preferences, onboarding status |
| M03 Cook Management | Foundational | M02 | Cook profile, kitchen, documents, availability, leave, status |
| M04 Menu and Pricing | Foundational | M03 | Weekly menu, menu items, diet tags, per-meal price with effective dates |
| M05 Capacity and Allocation | Core | M04, M03, M01 | Cook capacity, per-date overrides, slot reservations (each carrying subscription, member, address and price snapshot), daily orders, order state |
| M06 Group and Subscription | Core | M05, M09, M04, M02, M14 (trial check) | Groups, members, subscriptions, periods, payer arrangement |
| M07 Skip, Pause, Redirect | Dependent | M05, M06, M09, M01 | Skip, pause and redirect requests |
| M08 Delivery and Containers | Dependent | M05, M02, M09 | Pickup and delivery tasks, routes, rider assignment, proof, sync log, box registry, issue/return events, overdue flags (former M10, DEC-049) |
| M09 Payments and Finance | Core | M01, M02 | Ledger, accounts, wallet balances, payment records, allocations, payouts, refunds, reconciliation runs |
| M11 Cook Replacement | Dependent | M05, M03, M04, M09 | Replacement cases, offers, responses |
| M12 Complaints and Compensation | Dependent | M08, M09, M05 | Complaints, evidence, fault assignment, compensation decisions |
| M13 Notifications and Alerts | Cross-cutting | consumes events from all | Message templates, delivery log, ops alerts and acknowledgements |
| M14 Trial, Referral, Ratings | Dependent | M02, M09, M04 (pushes rating summary) | Trial eligibility records, referrals, ratings |
| M15 Ops Console and Reporting | Top layer | reads from all through interfaces or read models | Dashboards, report definitions, read models |

Notes:
- M05, M06 and M09 are tightly coupled at checkout (capacity reservation plus wallet debit plus subscription activation). Section 9.1 shows how this is handled in one database transaction without merging the modules.
- M09 does not depend on M05 or M06. It exposes account and posting interfaces; M06 and M08 call it. This keeps the ledger independent and testable and respects the "payments before checkout" order (C6).
- M13 is event-driven: it consumes events and never calls back into business modules.
- M15 reads through module interfaces and, where reports need joins, through read models fed by events. It never writes business data directly, except through the same use-case interfaces used for manual override (FR-28), which write audit entries.

### 5.3 Dependency rules
**Assumes** these rules, pending client validation (DEC-050, a User-Decision). They were adopted after a check of `module-breakdown.md` found call cycles (M04-M05, M05-M06, M05-M07, M08-M10, M04-M14-M06). The dependency graph must stay acyclic; a cycle is a build failure (section 4.2 rule 3).
1. A dependency exists only where one module calls another. Events are one-way notifications and never create a dependency or a call back.
2. M05 is a lower layer. M06 and M07 call M05 (reserve, release, mark a date as skipped, change a date's address). M05 never calls M06 or M07; its reservations carry the subscription, member, address and price snapshot it needs to generate orders.
3. Shared read data is pushed down into M04: M05 pushes availability, M14 pushes the rating summary. M04 never calls M05 or M14, so the cook list can be ordered and filtered without a cycle. The authoritative capacity check remains the atomic reservation (P1).
4. M06 calls M14 for the trial check. M14 does not call M06; it learns of a first paid period from events.
5. M08 calls M09 to charge a delivered meal or a failed delivery. M09 calls no business module.
6. M10 is merged into M08 (DEC-049): box tracking is part of delivery.

## 6. Cross-cutting services

| Service | Responsibility | Requirement | Flag |
|---|---|---|---|
| Configuration (M01) | Typed rules, versioned, effective-dated, audited, edited by Ops without a release | NFR-10 | **Assumes** DEC-047, pending client validation. Who approves a rule change is Q20 |
| Holiday and working-day calendar (M01) | Mon-Fri minus public holidays; admin-maintained | BR-16 | **Assumes** DEC-018, pending client validation |
| Identity and sessions (M02) | Phone OTP, sessions, role resolution | FR-32 | **Assumes** DEC-004, 005, pending client validation |
| Authorisation | Role check plus ownership check (a cook sees only own orders; a member sees only own data) | NFR-04 | Group visibility rules open (G-30) |
| Audit | Append-only record of who changed money, orders, rules, overrides | NFR-03 | Proposed |
| Events and outbox (P6) | Reliable publication of domain events | A7 | Proposed |
| Idempotency | Idempotency keys for payments (DEC-036) and offline commands (DEC-032) | FIN-10, NFR-01 | **Assumes** DEC-032, 036, pending client validation |
| Internationalisation | Translation resources, locale per user, all user-visible text externalised | NFR-07 | **Assumes** English and Hindi, pending client validation (DEC-006) |
| File storage | Photos (menu, delivery proof, complaint) and documents (cook and rider) behind access control | INT-05 | Retention open (G-27) |
| Clock and calendar | One source of "now" and "business date" in IST | C7 | Assumption A-07 |

## 7. Key patterns

Every pattern below is **Proposed**. Each states the requirement it serves and the decision it builds on.

### P1. Transactional capacity reservation
Serves A1: BR-05, FR-17, NFR-02. Builds on: **assumes** capacity = max meals per day with per-date override and slots reserved for the whole period at subscription, pending client validation (DEC-015, 016).

Design:
- Capacity is stored as a row per cook per business date holding the effective maximum and the reserved count. The effective maximum is the cook default unless a per-date override exists.
- Reserving a slot is one conditional update inside a database transaction: increase reserved only if reserved is below the maximum. If zero rows change, the reservation fails. There is no read-then-write gap, so two customers cannot take the last slot.
- A subscription for a whole period reserves one slot for every working day of that period (A-08) in a single transaction. If any date is full, the whole reservation fails and nothing is held. The customer is told which dates failed.
- A group with members on different cooks reserves all member slots in one transaction, so a group is created whole or not at all.
- A database constraint (reserved never exceeds maximum, never negative) is the final safety net. Application code is not trusted alone.
- Reservation and the wallet movement (P2) commit in the same transaction (section 9.1).

Open rules that the pattern deliberately does not fix: a cook who lowers capacity or takes leave after reservation (G-28, R-05), release of slots when a member skips, pauses or leaves (G-31), renewal timing (G-32), capacity by diet type (Q11). Each needs a client answer before the M05 spec.

### P2. Double-entry ledger as the only money path
Serves A2: FIN-04, FIN-08, FIN-09, FIN-10, NFR-03. Builds on: **assumes** a double-entry append-only ledger with daily reconciliation, pending client validation (DEC-037); idempotency keys and automatic refund of duplicates, pending client validation (DEC-036).

Design:
- Accounts (conceptual): customer wallet (one per subscribing member, because payments are allocated per member, DEC-020), payer clearing, cook earnings payable, Dabba commission revenue, payment-provider clearing, refunds and compensation, platform loss absorption (for cost Dabba bears, DEC-026), box charges (reserved, not used at launch, DEC-039).
- A posting is a set of lines that sum to zero. The database rejects an unbalanced posting.
- Entries are never updated or deleted. A mistake is corrected by a reversing posting that references the original.
- Every posting carries: idempotency key, business reason, references to order, subscription, payment, complaint or payout, actor and rule version that applied (P5).
- Balances are derived from entries. A cached balance, if used for speed, is rebuilt from entries and compared in reconciliation.
- Money enters and leaves only through postings. Order events (delivered, failed) cause postings through a single M09 interface.
- Amounts are integer minor units (paise) with an explicit currency. No floating point.
- Daily reconciliation compares ledger provider-clearing against the provider's settlement data and flags differences (FIN-09). Month-end report is a view of the same data (FIN-04).

Wallet semantics are not fixed here. DEC-033 charges on delivery and DEC-027 credits skips, which are not fully consistent (X-11, G-25, Q23). The ledger supports both alternatives without change:
- Option A, plain balance: wallet account is debited only on delivery. A skip creates no entry.
- Option B, hold per scheduled meal: a hold moves money from wallet to a held sub-account when the order is generated; delivery converts the hold to earnings; a skip releases it.
Decided: option B, hold at order generation (DEC-051, User-Decision), pending client validation (Q23). Low balance: warn, then do not schedule (DEC-052). Period end: DEC-053.

### P3. Order state machine
Serves FR-16, FR-19, BR-06, A9. Source: [BKL] O-05 asks for "defined states from scheduled to delivered, skipped, failed, with valid transitions only". Proposed states (names only; full table belongs in the M05/M08 specs): Scheduled, Skipped, Paused, Reassigning, Reassigned, Ready, Picked up, Out for delivery, Delivered, Failed, Cancelled.

Rules:
- Transitions are validated in the domain layer. Invalid transitions are rejected and logged.
- Each transition writes an immutable order-event row (who, role, device, occurred-at, received-at, reason). These rows are the evidence for complaints (A9).
- **Assumes** terminal states win offline conflicts, pending client validation (DEC-032).
- Delivered and Failed trigger the M09 posting (DEC-033, 031). **Assumes** a failed delivery is charged unless the fault is Dabba's or the rider's, pending client validation (DEC-031).

### P4. Daily order generation and scheduled jobs
Serves A8: FR-16, BR-06. Source: [REF] 9.5 and [BKL] O-01 (both Proposed).

Design:
- A scheduled job generates orders for one business date: active subscriptions, minus working-day exclusions, skips, pauses and leave (BR-16).
- The job is idempotent per (subscription, business date). Running it twice produces the same result. It can be re-run after a fix.
- It reads rules as of the date being generated (P5), never the current rule.
- It does not change capacity: slots were reserved at subscription (P1). Its failures are therefore about data, not about racing.
- Each run records its start, end, counts and errors. A failed or late run raises an Ops alert (P6, section 14).
- Other scheduled jobs use the same pattern: weekly payout, daily reconciliation, replacement timeouts, overdue-box flags, referral and trial rules.
- Times of day (generation, freeze, cook summary, pickup, deadline) are configuration. Their values are not set (G-29, G-26, Q24, Q27).

### P5. Effective-dated rules configuration
Serves A4: NFR-10. **Assumes** rules are versioned, effective-dated, audited runtime configuration editable by Ops, pending client validation (DEC-047).

Design:
- Each rule is a typed key with a validated value and a validity start. Changing it creates a new version; old versions stay.
- Reading "the value on date D" is a standard operation. Jobs and use cases always pass the date they are acting for.
- A decision that depends on a rule stores the rule version it used (for example, which cutoff applied to a skip). This answers "why was I charged" later.
- Rule edits go through the audit log (who, old, new, effective from). An approval step is possible but not assumed (Q20).
- Rules in scope: skip/pause/redirect cutoff (DEC-025), sick-day exception (DEC-026), pause limits (DEC-028), stop limit per route (DEC-029), commission % (DEC-034), trial length and referral amount (DEC-043, 044), compensation tiers (DEC-041), box overdue days (DEC-039), replacement time limit (DEC-040), minimum rating count (DEC-045), holiday calendar (DEC-018). All values except structure are Pending or FDE-Default.
- Money-affecting rules cannot be edited retroactively. A change applies from its effective date.

### P6. Domain events with transactional outbox
Serves A7: FR-29, FR-33, OR-02, and keeps modules decoupled (section 4.2).

Design:
- A module writes its change and an event row in the same database transaction. A worker later publishes the event to subscribers. This avoids "saved but no event" and "event but not saved".
- Subscribers are idempotent (an event may arrive twice).
- M13 turns events into customer, cook and rider notifications and Ops alerts. M15 builds read models from events. M11 and M12 start workflows from events.
- Examples: SubscriptionActivated, OrderGenerated, OrderStateChanged, CookUnavailable, CapacityLow, PaymentFailed, PayoutRun, BoxOverdue, ComplaintRaised.
- This needs no external broker for launch scale. A broker is a `technology-stack.md` option (Proposed).

### P7. Offline sync protocol for the rider PWA
Serves A3: FR-19, NFR-01, G-24. **Assumes** client-generated event IDs, idempotent sync, visible pending/synced state, terminal states win conflicts, pending client validation (DEC-032).

Design:
- The rider app downloads the day's route and task data while online and stores it locally.
- Every rider action (picked up, delivered, failed, photo, note, issue) is saved locally first as a command with a client-generated unique ID and the device time.
- The UI shows each command as Pending, Synced or Rejected. This answers the rider's complaint that they do not know whether the delivery was marked (CALL 00:03:12).
- On connectivity, commands are sent in order. The server stores the ID; a repeat is acknowledged without being applied twice.
- The server records both the rider's event time and the server's receipt time. **Assumes** delivery time, not sync time, decides the order, the weekly payout week and the day a meal is charged, pending client validation (proposed here; needs M08/M09 spec decision). Device clock drift is bounded by comparing device time to server time at each sync and flagging large differences.
- Photos upload separately and can lag. A delivery is valid without a photo (**assumes** optional photo, pending client validation, DEC-030).
- Conflicts: if a task was reassigned or cancelled by Ops while the rider was offline, the server returns Rejected with a reason and the app shows it. A terminal state already recorded is not overwritten (DEC-032).
- Limit: background sync in PWAs is unreliable on iOS. The app must also sync when opened and on a manual "sync now". A technical spike and a field test are required (G-24, R-04, [BKL] Q-03). If the spike fails, the fallback is a different packaging of the same client (to be decided in `technology-stack.md`), which would revisit DEC-002.

### P8. Replacement as a time-boxed workflow
Serves FR-14, FR-15, BR-06, UR-K2, OR-03. **Assumes** automatic search for a compatible cook with capacity, auto-accept at price at or below the original, customer approval above it, cook accept/decline within a time limit, then ops fallback, and refund plus compensation if none, pending client validation (DEC-040, DEC-017, DEC-008).

Design:
- A case record with states (Open, Offered, Accepted, Declined, Expired, Escalated, Resolved, Unresolved).
- A candidate search reads M03 (status, leave), M04 (menu, diet tags, price) and M05 (capacity) through their interfaces.
- Each offer has a timer. Expiry is processed by the worker, so no human or open browser is needed.
- Accepting a replacement reserves capacity through P1 and updates the order (P3). Unresolved cases raise an Ops alert and carry refund plus compensation postings through P2.
- Festival days when many cooks are out are not handled specially (G-20 pending).

### P9. Audit trail
Serves NFR-03. Records who did what and when for money postings, rule changes, manual overrides, approvals, cook status changes, replacement decisions and compensation. Append-only. Readable by Finance and Ops with filters. Retention period open (G-27).

### P10. Group and member separation
Serves A6: FR-07..10. **Assumes** a group is a container of independent member subscriptions with their own cook, menu, price and schedule, and that a payer is separate from the meal receiver with payments allocated per member, pending client validation (DEC-019, DEC-020).

Design:
- Group: identity, payer arrangement, default address. Member: link between user and group. Subscription: belongs to a member, never to the group.
- Skips, pauses, redirects, orders and ledger accounts are member-level. A group view aggregates them.
- A payment by a payer is split into member-level wallet postings (P2). The payer is recorded on the payment, not as the owner of the balance.
- **Assumes** a common default address with per-member override, pending client validation (DEC-022).
- **Assumes** a leaving member's subscription closes alone; the unused eligible amount is computed and the payer is notified; settlement between people is tracked as a status, with no transfer by Dabba, pending client validation (DEC-021). The system must never mark that amount as settled until confirmed ([REF] 5.1).
- Delivery consolidation: orders for the same cook and address can share a stop. Different cooks require separate pickups ([REF] Gap 5; **assumes** DEC-029, pending client validation).
- Open: payer leaving the group or platform (G-23), group privacy (G-30), regulatory view of money held for others (R-02, R-03).

### P11. Trial and referral eligibility
Serves BR-11, FR-23, FR-24. **Assumes** one trial per verified phone with device and address checks, trial length configurable, referral credit to the referrer after the friend's first paid period, pending client validation (DEC-043, 044).

Design: an eligibility record per identity key (phone, device fingerprint, normalised address). A trial request checks all keys; a hit blocks or sends to Ops review. Referral credit is a ledger posting (P2). Weak points to be accepted knowingly: shared devices and shared flats cause false positives. The identity rule and reward amount are Pending (Q14).

## 8. Data architecture

### 8.1 Conceptual model
Based on [REF] 8, adjusted for decisions. Names are conceptual, not table names.

```
User ----< Role assignment
User ----< Address, DietPreference
User ----< GroupMember >---- SubscriptionGroup ----(payer)---- User
GroupMember ---- Subscription ---- Cook
Cook ----< MenuItem ----< Price (effective-dated)
Cook ----< CapacityDay (cook, date, max, reserved)
Subscription ----< SlotReservation (per CapacityDay)
Subscription ----< DailyOrder ----< OrderEvent
DailyOrder ---- DeliveryTask >---- Route ---- Rider
DeliveryTask ----< ProofItem, SyncCommand
DailyOrder ----< Complaint ----< Evidence, Compensation
Payment ----< PaymentAllocation >---- WalletAccount ----< LedgerLine >---- Posting
CookPayout >---- Posting
Container ----< ContainerEvent
Cook ----< LeaveRecord
ReplacementCase ----< Offer
Rule ----< RuleVersion
AuditEntry, Notification, OutboxEvent
```

Compared with [REF] 8: SlotReservation and CapacityDay are added to support P1; Posting, LedgerLine and WalletAccount replace a simple Refund/Payment balance to support P2; RuleVersion supports P5; OrderEvent, SyncCommand and ProofItem support P3 and P7. [REF] 8 is Proposed; this model is Proposed.

### 8.2 Invariants the database must enforce
Constraints, not only application checks (REF 7.1: "use database transactions and constraints").
1. CapacityDay reserved is at least 0 and at most the effective maximum (P1).
2. Every ledger posting sums to zero; ledger lines are insert-only (P2).
3. An idempotency key is unique per scope (payments, postings, offline commands).
4. An order has exactly one cook and one business date per subscription and date.
5. A subscription belongs to exactly one member; a member to one group, or none for an individual (an individual customer is modelled as a member of no group, or a group of one: a design choice for the M06 spec).
6. A rule version has a validity start and no overlapping versions for the same key.
7. Order state changes follow the permitted transitions and are recorded.

### 8.3 Data classification (proposal)
| Class | Examples | Handling |
|---|---|---|
| Identity and contact | Phone, name, addresses | Access by role and ownership; minimised in logs |
| Payment | Payment references, bank/UPI details of cooks, wallet balances | **Assumes** card data never touches Dabba servers, because a hosted provider flow is used (Proposed; provider not chosen). Bank/UPI details encrypted at rest and visible only to Finance |
| Documents | Cook and rider documents (list pending, G-18) | Private object storage, time-limited signed access, Ops approval only |
| Operational | Orders, deliveries, complaints | Standard role-based access |
| Evidence | Delivery and complaint photos | Private storage, linked to order, retention open (G-27) |
| Audit | Audit trail | Append-only, restricted read |

Personal data is private (CLAUDE.md rule 6). Retention, deletion on request and any legal requirement are open (G-27, Q25).

## 9. Runtime flows

Sequences are described in text. They are architecture-level; detail belongs in module specs.

### 9.1 Subscription checkout (W1, W2)
Basis: [REF] 9.1, 9.2; **assumes** DEC-016, 033, 038, pending client validation.
1. Customer chooses cook and period (M06 calls M04 for price and menu).
2. Customer pays; the provider notifies the backend by webhook; M09 posts the payment to the wallet (idempotent, DEC-036). Payment comes first (C6) or in the same flow.
3. M06 starts one database transaction: reserve slots for every working day (P1, via M05); check wallet funds through M09; create the subscription; write the outbox event.
4. If any step fails, the transaction rolls back; the customer is told why (full date, no balance). The payment remains in the wallet.
5. After commit, M13 sends confirmation (event, P6).
For a group (W2), step 3 covers all members' subscriptions in one transaction.

Note: whether the full period price is held at activation or only debited per delivery is X-11/G-25. Step 3 is the same either way; only the M09 posting differs (P2 options).

### 9.2 Daily cycle (W5)
Times below are configuration. **Their values are not decided** (G-29, G-26).
1. Cutoff passes (skip, pause, redirect closed for the target date; default previous working day 18:00, **assumes** DEC-025, pending client validation).
2. Orders for the next business date are generated or finalised (P4).
3. Cooks receive the prep summary with allergy and diet notes (UR-K1) and a pickup time.
4. Routes are built from orders; **assumes** ops assigns riders manually at launch, pending client validation (DEC-029).
5. Cook marks ready; rider picks up and delivers offline-first (P7).
6. Delivered or failed states post to the ledger (P2, P3).
7. Ops console shows progress and exceptions live (M15). Late pickup or delivery raises an alert.
Same-day redirect conflicts with a previous-day cutoff (G-29).

### 9.3 Cook unavailable (W4)
Cook reports or leave starts (M03) -> event -> M11 opens cases for affected orders -> search -> offers with timers -> accept reserves capacity (P1) and moves the order (P3) -> notifications (M13) -> unresolved cases go to Ops, and refund plus compensation postings run (P2). Basis: **assumes** DEC-008, 017, 040, pending client validation.

### 9.4 Weekly payout and reconciliation (W8)
Weekly job totals delivered meals per cook for the week, computes commission from the rule version in force (P5), posts payable amounts, produces a statement ([BKL] C-08), and marks the run for payment. **Assumes** payout on delivered meals and commission as a flat configurable % deducted at payout, pending client validation (DEC-034). Daily reconciliation compares ledger and provider data and raises alerts on mismatch (FIN-09). Payout rails (UPI or bank transfer through the provider) are a provider question (INT-01, INT-06).

### 9.5 Complaint and compensation (W7)
Customer reports with photo (M12) -> order and event history are attached automatically (P3) -> Ops investigates, assigns fault, approves compensation -> M09 posts compensation and any cook or rider share. **Assumes** no automatic charge-back and configurable compensation tiers, pending client validation (DEC-041, BR-13). Amounts are Pending (Q13).

## 10. Integration architecture

Pattern for every provider: a port (interface owned by the module) and an adapter (provider-specific code). Replacing a provider changes only the adapter. All providers are **Proposed**; none is selected.

| INT | Port used by | Direction | Failure handling | Notes |
|---|---|---|---|---|
| INT-01 Payment provider | M09 | Out: create payment, refund, payout. In: webhook | Webhook signature check, idempotency key, retry with backoff, daily reconciliation catches misses | Failed/duplicate payments **assume** DEC-036. Onboarding and KYC lead time: R-12 |
| INT-02 Maps/routing | M08, M02 | Out: geocode, distance | Degrade to manual routing by Ops (manual assignment is already the launch default, DEC-029) | Service area undefined (G-26) |
| INT-03 SMS, push, WhatsApp | M13 | Out | Per-channel retry, fallback channel order configurable, delivery log | **Assumes** channels web push, SMS, WhatsApp, pending client validation (DEC-042). WhatsApp approval lead time R-08. Web push on iOS has the same installation limits as PWAs (to verify) |
| INT-04 Phone OTP | M02 | Out SMS | Rate limit, expiry, provider fallback | R-11 registration lead time |
| INT-05 Object storage | M03, M08, M12 | Out/In | Signed URLs, upload retry | Retention G-27 |
| INT-06 Cook bank/UPI details | M03, M09 | Out to provider | Verification before first payout | Document and bank data rules G-18, G-27 |
| INT-07 Finance export | M09, M15 | Out | Re-runnable export, no secrets in files | Format not specified; ask Finance |

Webhook endpoints are public, signed, minimal and idempotent. A provider outage must not stop deliveries: payments can be reconciled late; delivery marks and order generation do not depend on a live provider call.

## 11. Security architecture

Basis: NFR-04 (Proposed) and [REF] 7.1. All items below are Proposed.

| Area | Design |
|---|---|
| Authentication | **Assumes** phone OTP for all roles, pending client validation (DEC-004). Short-lived access tokens with refresh; OTP rate limits per phone and per device; account lockout; a stolen phone ends with session revoke by Ops |
| Authorisation | Role-based (DEC-005) plus ownership checks. Ops and Finance see different screens (Finance sees money, Ops sees operations). Group member data rules are open (G-30) |
| Privileged actions | Manual overrides, compensation approvals, rule edits and payouts are audited. Four-eyes approval for payouts and rule changes is a candidate, not assumed (Q20) |
| Data in transit | TLS everywhere |
| Data at rest | Encrypted storage; field-level protection for bank/UPI details and documents |
| Secrets | Environment secrets store per environment ([BKL] F-02). No secrets in the repository or front ends |
| Input handling | Validation at the API; parameterised queries; output encoding; upload type and size checks |
| Public endpoints | Webhooks and login only; rate limited |
| Rider device | Local storage holds only the day's tasks and minimal customer data; cleared at end of day and on logout; access to the device is the rider's own phone (employment model open, G-19) |
| Logging | No OTPs, tokens or full bank details in logs |
| Review | Security review before release ([BKL] Q-04) |

Regulatory obligations (data protection, prepaid balances, GST) are unknown (G-17, G-27, R-03) and may change this section.

## 12. Quality attributes and proposed targets

No numeric target has been given by the client or decided by the FDE. The numbers below are **Proposed** starting points for review and for the client. They are sized with section 1.1.

| Attribute | Proposed target | Reason | Requirement |
|---|---|---|---|
| Interactive API response | 95th percentile under 500 ms at 2,000 subscribers | Cook and customer apps on mobile data | NFR-05, NFR-06 |
| Order generation for one business date | Completes in under 5 minutes; re-runnable | Section 1.1: at most 2,000 orders | FR-16 |
| Capacity correctness | 0 over-allocations in concurrency tests | BR-05 | NFR-02 |
| Ledger correctness | 100% of postings balanced; daily reconciliation differences are zero or alerted | FIN-04 | FIN-08, 09 |
| Availability during the operating window | 99.5% between the cutoff and delivery deadline on working days (times pending, G-29) | The promise is a lunch each working day | BR-06 |
| Recovery | Data loss at most 15 minutes (point-in-time recovery); restore within 4 hours | Money data | NFR-03 |
| Rider offline | Full day's tasks usable with no network after one morning sync; commands persist across app restart | CALL 00:03:12 | NFR-01 |
| Sync visibility | Every rider action shows Pending, Synced or Rejected | CALL 00:03:12 | NFR-01 |
| Accessibility and language | English and Hindi for all user-visible text including errors and notifications | DEC-006 | NFR-07 |
| Cook usability | Core cook tasks (see tomorrow's meals, mark ready, mark unavailable) reachable in few taps without training | A-05 | NFR-06 |
| Audit | Every money, rule and override change has an audit entry | NFR-03 | NFR-03 |
| Observability | Every failed job and failed webhook visible within minutes | A8 | NFR-08 |

## 13. Deployment view (logical)

Technology and provider details are deferred to `technology-stack.md`. Logical shape (Proposed):

- Three environments: development, staging, production, each with its own secrets and data ([BKL] F-02, NFR-08).
- One backend artefact, deployed as API instances and worker instances. API is stateless so more instances can be added.
- One primary relational database with automated backups and point-in-time recovery; one replica only if reporting load needs it.
- One private object store.
- A scheduler plus a job mechanism. At launch scale a database-backed job queue is enough (Proposed); an external broker is optional.
- Front ends as static builds behind a CDN or web server; the rider PWA with a versioned service worker so a new release never strands a rider mid-route (update on next open, not mid-task).
- Automated build, test, deploy to staging on merge; production release with rollback plan ([BKL] F-03, Q-07).
- Single region at launch (**hosting region and provider Pending**, G-27, C8).
- Timezone: server in UTC, business logic in IST (A-07).

Scale-out path if needed later: separate worker pool, read replica for reporting, cache for read-heavy lists. Extract a module to a service only if a clear trigger appears (independent scaling, independent team, different release cadence). None applies at launch scale.

## 14. Observability and operations

Two different kinds of alert, kept separate:

| Kind | Audience | Examples | Where |
|---|---|---|---|
| System alerts | Engineers | Job failed, webhook failing, queue backlog, error rate, slow queries, backup failed | Monitoring tools ([BKL] F-08) |
| Operations alerts | Ops, Finance | Cook cancelled, late pickup or delivery, capacity risk, failed payment, box overdue, replacement unresolved, reconciliation mismatch | Ops console (M15) via M13 events. **Assumes** acknowledge/escalate flow, pending client validation (DEC-042; owner, priority and escalation are open, G-15) |

Also: structured logs with a correlation ID per request and per job; business metrics (orders by state, capacity utilisation, sync lag, failed deliveries); a runbook per alert type ([BKL] Q-08); job run history visible to Ops for the daily cycle.

## 15. Architecture-level risks

| ID | Risk | Mitigation | Register |
|---|---|---|---|
| R-04 | iOS PWA background sync unreliable | Sync on open and manual sync; spike; field test; packaging fallback | Existing |
| R-05 | Reservation for whole period blocks cooks from cutting capacity | Rules G-28, G-31, G-32 | Existing, widened |
| R-02, R-03 | Money held for group members; prepaid balance regulation | Legal check; settlement as status only | Existing |
| R-07 | Reconciliation errors repeat | P2, P9, daily reconciliation | Existing |
| R-08, R-11 | Provider approval lead times | Start provider onboarding early | Existing |
| R-09 | Estimates low | Re-estimate after specs | Existing |
| X-11 | Wallet semantics unresolved | P2 supports both; decide in M09 spec | Open conflict |
| R-12 | Payment-provider onboarding (KYC, business verification) may take weeks and sits on the critical path because payments come first (C6) | Start early; sandbox first | New, added to assumptions-risks.md |

## 16. Open questions and gaps that affect the architecture

| ID | Why it matters here |
|---|---|
| X-11, G-25 | Ledger posting design for skips and holds (P2) |
| G-28, G-31, G-32 | Capacity reservation lifecycle (P1) |
| G-29 | Job schedule and cutoff behaviour (P4, 9.2) |
| G-26 | Geography, maps, delivery window |
| G-27 | Hosting, retention, data rules |
| G-30 | Authorisation of group data |
| G-24 | Rider PWA viability on iOS |
| G-17, R-03 | Wallet and tax rules may change the money design |
| G-19 | Rider employment model affects rider payments and data handling |
| G-21 | Budget limits environments and provider choices |

New register entries created while writing this document: G-29, G-30, G-31, G-32, A-08 and R-12, plus questions Q27..Q30 (added to the registers before this document, rule 7).

## 17. Traceability

| Driver | Pattern or section | Modules |
|---|---|---|
| A1 capacity | P1, 9.1 | M05, M06, M11 |
| A2 money | P2, 9.4, 9.5 | M09 (all modules post through it) |
| A3 offline | P7 | M08, rider PWA |
| A4 rules | P5, section 6 | M01 and every consumer |
| A5 monolith | Section 4 | all |
| A6 groups | P10 | M06, M09, M08 |
| A7 alerts | P6, section 14 | M13, M15 |
| A8 daily cycle | P4, 9.2 | M05, M08, M09 |
| A9 evidence | P3, P9 | M08, M12 |
| A10 usability | Sections 4.3, 12 | M03, M04, M08 front ends |
| A11 data | Sections 8.3, 11 | M01, M02 |

## 18. Approval

| Item | State |
|---|---|
| FDE review | Pending |
| Patterns P1..P11 | Proposed |
| Client validation | Not started |
| Next document | `technology-stack.md`, only after FDE approval of this one |
