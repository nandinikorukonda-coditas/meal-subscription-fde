# Dabba: Project Specification

**Document status: Draft for FDE review. Not approved. Not client-validated.**
Audience: the FDE and, after approval, the engineering team and the client.
Scope of this document: what Dabba is, what the launch must do, the rules it must obey, and how sure we are of each. It does not describe design (see `architecture.md`, `technology-stack.md`), module detail (module specs) or schedule (`implementation-plan.md`).

Sources: [CALL] discovery transcript, [REF] reference document, [BKL] draft backlog (`docs/00-sources/`). Registers: `docs/02-registers/`. Analysis: `docs/01-discovery/business-analysis.md` (approved by the FDE on 2026-12-17; the approval is not client validation).

## 0. How to read this document

### 0.1 Status labels
Labels follow CLAUDE.md exactly: Confirmed-Client, User-Decision, FDE-Default, Proposed, Assumption, Pending.

### 0.2 Flagging convention
Anything that rests on a User-Decision or an FDE-Default is written as:

> **Assumes** *X*, pending client validation (DEC-nnn).

The ID points to `docs/02-registers/decision-log.md`. Nothing in the decision log is client-validated today. "Confirmed-Client (need)" in the requirements register means the client stated the **need**, not the solution chosen for it.

### 0.3 Names and personal data
Stakeholders are referred to by role, not name (CLAUDE.md rule 6). Roles are themselves inferred (A-03).

### 0.4 Terminology
Glossary terms are used as written (`docs/01-discovery/glossary.md`). "Launch scope" means what [BKL] calls "Phase 1" (88 tasks, 676 hrs). "REF roadmap phase n" means a phase in [REF] section 10. The bare words "Phase 1" are avoided because the two sources use them differently (conflict X-12).

## 1. Purpose

Dabba is a subscription marketplace for home-cooked lunches ([CALL] 00:00:15; [REF] 1.1). Home cooks publish a fixed daily menu, set their own per-meal prices and state how many meals they can make. Customers, including flatmate and family groups, subscribe monthly and prepay. Riders collect from several kitchens and deliver before lunch. Dabba earns a commission and pays cooks weekly.

The system to be built coordinates customers, cooks and riders, and gives the operations and finance teams control and visibility. It replaces manual calls and WhatsApp groups ([CALL] 00:04:08, OR-01).

## 2. Problems and objectives

| # | Problem observed in the pilot | Source | Objective the system must meet | Related IDs |
|---|---|---|---|---|
| P1 | Cooks have no way to sell properly | CALL 00:00:15 | Cooks publish menu, prices and capacity and receive orders | FR-11, FR-12, FR-13 |
| P2 | Cooks were overloaded; two were lost | CALL 00:01:51 | Never assign more meals than a cook's capacity | BR-05, FR-17, NFR-02 |
| P3 | A cook can't cook (sick, gas, festival); other cooks were called by hand | CALL 00:02:14 | Automatic replacement; lunch still arrives | FR-14, FR-15, BR-06 |
| P4 | Rider app hangs without network; rider cannot tell if a drop was marked | CALL 00:02:44, 00:03:12 | Offline-first rider app with visible sync state | FR-19, NFR-01 |
| P5 | Steel boxes are lost | CALL 00:02:44 | Track boxes | FR-22 |
| P6 | Some offices stop riders at reception | CALL 00:02:44 | Drop instructions and handoff notes | FR-21 |
| P7 | A free trial was used four times by one person | CALL 00:03:33 | One free trial per person | FR-23, BR-11 |
| P8 | Cook and rider blame each other for late food | CALL 00:03:49 | Fair, evidence-based fault and compensation | FR-25, FR-26, BR-12 |
| P9 | Ops hears about problems from customers via WhatsApp | CALL 00:04:08 | Proactive alerts before the customer calls | FR-29, OR-01 |
| P10 | Month-end books did not tally | CALL 00:04:17 | Every rupee traceable; reconciliation to the rupee | FIN-04, FIN-08, FIN-09 |
| P11 | New cooks get no orders when only good cooks are favoured | CALL 00:03:53 | Fair exposure for new cooks | FR-27, BR-14 |

Business objectives (all from [CALL]): a reliable lunch every working day (00:02:04, transcribed "launch"; read as lunch); customers pay only for what they get (00:01:19); cooks keep price control and get weekly pay (00:02:27); fair compensation with the at-fault party bearing the cost (00:03:36); proactive ops visibility (00:04:08); books that tally (00:04:17).

## 3. Users, roles and applications

### 3.1 People and system roles
| Role | Who | Main needs | Requirement refs |
|---|---|---|---|
| Customer | Office worker, student, flatmate, family member | Find a cook, subscribe, skip/pause/redirect, diet needs, status, rating | UR-C1, FR-01..06 |
| Group member | A customer inside a group | Own cook, menu, price, schedule, skips, balance | UR-C2, FR-08 |
| Payer | Person who pays for a group or a member | Pay once or per member; be told when a member leaves | FR-09, FR-10 |
| Cook | Home cook | Menu, capacity, prices, prep summary, leave, earnings | UR-K1, UR-K2 |
| Rider | Delivery person | Multi-kitchen route, offline use, handoff notes, issue reporting | UR-R1 |
| Ops | Day-to-day operations team | Early visibility, reassign, override, approve compensation | UR-O1 |
| Finance | Finance owner | Balanced books across advances, refunds, payouts | UR-F1 |

**Assumes** the five system roles Customer, Cook, Rider, Ops, Finance, pending client validation (DEC-005). The mapping of call participants to these roles is an assumption (A-03).

### 3.2 Applications
[CALL] 00:04:37 asks for four applications: customer, cook, rider, and one for the ops team (Confirmed-Client, need).

**Assumes** Customer, Cook and Admin (Ops and Finance) are responsive web apps and the Rider app is an offline-first PWA, pending client validation (DEC-002). This overrides [BKL] S-01, which says "mobile app", and [REF] 7 which leaves the rider app open (conflict X-07).

## 4. Scope

### 4.1 In launch scope
Everything below is in launch scope for the draft. Scope rests on FDE decisions until the client validates them (section 12).

| Area | Capability | Module | Key requirements | Basis |
|---|---|---|---|---|
| Foundation | Rules as Ops-editable configuration, audit, environments | M01 | NFR-10, NFR-03, NFR-08 | **Assumes** runtime configuration, pending client validation (DEC-047) |
| Identity | Phone OTP login, five roles, English + Hindi, onboarding with ops approval | M02 | NFR-07, OR-05, FR-32 | **Assumes** OTP, roles, languages, onboarding rule, pending client validation (DEC-004..007) |
| Cooks | Cook profile, leave and unavailability, ops pause/deactivate | M03 | FR-14, FR-32 | **Assumes** DEC-008, DEC-010, pending client validation |
| Menu and pricing | One fixed menu per day, cook-set per-meal price, diet tags | M04 | FR-11, FR-13, FR-06, BR-07, BR-08 | **Assumes** fixed menu with no dish choice (DEC-011), per-meal price (DEC-013), price changes for future periods only (DEC-012), lunch only (DEC-014), pending client validation |
| Capacity | Max meals per day with per-date override; slots reserved for the whole period; daily order generation | M05 | FR-12, FR-16, FR-17, BR-05, BR-16 | **Assumes** DEC-015, 016, 018, pending client validation. Slot change rules are open (G-28) |
| Subscription | Monthly subscription, calendar-month term, proration, cook change | M06 | FR-02, FR-07 | **Assumes** calendar-month term with proration (DEC-024) and cook change for future days only (DEC-023), pending client validation |
| Groups | Group as a container of independent member subscriptions; payer separate from member; member exit | M06 | FR-07..10 | **Assumes** DEC-019, 020, 021, 022, pending client validation. **Assumes** groups are in launch scope, pending client validation (DEC-048; Q7). [BKL] S-05 (8 hrs) must be rewritten (X-04, X-10) |
| Skip, pause, redirect | Member-level skip, pause, same-day redirect with a cutoff | M07 | FR-03..05, BR-01..03 | **Assumes** DEC-025..028, pending client validation. Cutoff time is Pending |
| Delivery | Multi-pickup routes, manual rider assignment, proof, failed delivery, offline sync | M08 | FR-18..21, NFR-01 | **Assumes** DEC-029..032, pending client validation |
| Payments and finance | Prepaid wallet, per-delivered-meal charge, double-entry ledger, weekly payout, daily reconciliation | M09 | FR-31, FIN-01..10 | **Assumes** DEC-033..038, pending client validation. Wallet semantics are open (G-25, X-11) |
| Containers | Steel box tracking with overdue flag | M08 (former M10, DEC-049) | FR-22 | **Assumes** tracking only, no deposit, pending client validation (DEC-039) |
| Replacement | Automatic search, price rule, accept/decline, ops fallback | M11 | FR-15, UR-K2, OR-03 | **Assumes** DEC-040, 017, pending client validation |
| Complaints | Photo evidence, ops investigation, fault assignment, compensation tiers | M12 | FR-25, FR-26, BR-12, BR-13, FIN-06 | **Assumes** DEC-041, pending client validation. Amounts are Pending |
| Notifications | Web push, SMS, WhatsApp; ops alerts with acknowledge/escalate | M13 | FR-29, FR-33, OR-02 | **Assumes** channels, pending client validation (DEC-042) |
| Trial, referral, ratings | One trial per verified phone with device/address checks; referral credit; ratings on delivered meals | M14 | FR-23, FR-24, FR-27, BR-11, BR-14 | **Assumes** DEC-043..045, pending client validation. Referral amount is Pending |
| Ops console and reports | Live "today" dashboard, finance exports, cook/capacity/delivery reports | M15 | FR-28, FR-34 | **Assumes** DEC-046, pending client validation |

### 4.2 Out of scope for launch
| Item | Why | Basis |
|---|---|---|
| Meals other than lunch | Decided | **Assumes** lunch only, pending client validation (DEC-014, BR-17). Q22 asks about the future |
| Delivery on Saturdays, Sundays, public holidays | Decided | **Assumes** Mon-Fri minus public holidays, pending client validation (DEC-018, BR-16) |
| Customer choice between dishes on a given day | Decided | **Assumes** DEC-011, pending client validation |
| Dabba setting or capping cook prices | Client said Dabba will not control prices | CALL 00:02:27, BR-07 (Confirmed-Client) |
| Automatic rider assignment | Manual at launch; automation later | **Assumes** DEC-029, pending client validation ([BKL] R-08 also says later) |
| Container deposit or charge | Tracking only | **Assumes** DEC-039, pending client validation |
| Automatic charge-back to cook or rider | Needs investigation first | **Assumes** DEC-041, pending client validation (BR-13) |
| Dabba mediating money between group members | Not Dabba's liability at launch | **Assumes** DEC-021, pending client validation. R-02 and G-23 remain open |
| Native mobile apps | Web and PWA only | **Assumes** DEC-002, pending client validation |
| Languages beyond English and Hindi | Extensible, not delivered | **Assumes** DEC-006, pending client validation |

### 4.3 Scope that is not yet decided
Open items that change scope if the client answers differently. See section 12 for the full list.
- Groups: **assumed in launch scope**, pending client validation (DEC-048, Q7). If the client defers them, M06 group features, FR-08..10 and the member-allocation part of M09 move out of launch scope.
- Festival days when many cooks are unavailable (G-20).
- Rider employment model and pay (G-19). It affects whether rider payout is in scope for M09.
- Service area and delivery window (G-26).
- Launch date and budget (G-21).

## 5. Business model and money flow

Stated by the client: monthly subscriptions paid in advance (CALL 00:00:44); customers pay only for what they actually get (00:01:19); Dabba earns a "permission" on every meal (00:03:21, read as commission, A-01); cooks are paid weekly (00:02:27).

The draft model that reconciles these statements:
1. A customer pays into a prepaid wallet. **Assumes** a prepaid wallet charged per **delivered** meal, pending client validation (DEC-033; resolves X-02).
2. A delivered meal debits the wallet at the cook's per-meal price (FIN-01, BR-04).
3. Dabba keeps a commission per meal. **Assumes** a configurable flat percentage, deducted at payout, pending client validation (DEC-034). Whether the commission is inside or on top of the customer's price is a client question (Q5).
4. Each week the cook is paid for delivered meals less commission (FIN-02, BR-09).
5. Skips, failed deliveries and compensation produce credits or refunds. **Assumes** refunds go to the wallet by default and to the source on request or exit, with refund = paid minus consumed value, pending client validation (DEC-035). **Assumes** skipped meals are credited to the wallet with no period extension, pending client validation (DEC-027).
6. Every movement is a ledger entry. **Assumes** a double-entry append-only ledger with daily reconciliation, pending client validation (DEC-037).

Known weakness in this model: DEC-027 (skip refund) and DEC-033 (charge on delivery) are not fully consistent, because a meal that is never debited cannot be refunded. This is logged as X-11 and G-25 and must be resolved in the M09 spec. The [REF] 5.1 example (₹2,640, 10 meals at ₹120, ₹1,440 remaining) is illustrative only.

Commission percentage, cutoff, compensation amounts, referral amount and box loss charge are **Pending** (client-only). No number is assumed in any project document.

## 6. Business rules

| ID | Rule | Source | Status | Flag |
|---|---|---|---|---|
| BR-01 | Skip, pause, redirect allowed if told in time | CALL 00:00:44 | Confirmed-Client (value pending) | Cutoff **assumes** configurable, default previous working day 18:00, pending client validation (DEC-025) |
| BR-02 | The cutoff exists because cooks buy ingredients early | CALL 00:01:06 | Confirmed-Client | |
| BR-03 | Cutoff is not very strict; sick-day exception | CALL 00:01:09 | Confirmed-Client (principle) | **Assumes** one same-day sick skip per month at ops discretion, Dabba absorbs the cook cost, pending client validation (DEC-026) |
| BR-04 | Customer pays only for what they get | CALL 00:01:19 | Confirmed-Client | Mechanism **assumes** DEC-033, pending client validation |
| BR-05 | Never assign beyond capacity | CALL 00:01:51 | Confirmed-Client | Mechanism **assumes** DEC-015, 016, pending client validation |
| BR-06 | Lunch guaranteed every working day | CALL 00:02:04 | Confirmed-Client | If no replacement exists **assumes** refund plus compensation, pending client validation (DEC-017; X-03) |
| BR-07 | Dabba does not control cook prices | CALL 00:02:27 | Confirmed-Client | |
| BR-08 | Price changes affect future periods only | BKL C-03 | User-Decision | **Assumes** DEC-012, pending client validation |
| BR-09 | Cooks are paid weekly | CALL 00:02:27 | Confirmed-Client | |
| BR-10 | Commission on every meal | CALL 00:03:21 | Confirmed-Client (rate pending) | |
| BR-11 | One free trial per person | CALL 00:03:36 | Confirmed-Client | "Person" **assumes** verified phone plus device/address checks, pending client validation (DEC-043) |
| BR-12 | At-fault party bears compensation cost, fairly | CALL 00:03:36, 00:03:53 | Confirmed-Client | |
| BR-13 | No automatic charge to cook or rider without investigation | REF Gap 12 | FDE-Default | **Assumes** DEC-041, pending client validation |
| BR-14 | Good cooks get more orders; new cooks get a chance | CALL 00:03:53 | Confirmed-Client | **Assumes** the customer picks the cook and ranking only orders the list, with a minimum rating count, pending client validation (DEC-009, DEC-045) |
| BR-15 | A leaving member's refund goes through the payer; settlement tracked separately | REF Gap 3 | FDE-Default | **Assumes** DEC-021, pending client validation |
| BR-16 | Delivery days are Mon-Fri minus public holidays | | User-Decision | **Assumes** DEC-018, pending client validation |
| BR-17 | Lunch only | | User-Decision | **Assumes** DEC-014, pending client validation |

Rule on rules (NFR-10): cutoffs, commission %, trial and referral settings, compensation tiers and the holiday calendar are runtime configuration, versioned, effective-dated, audited and editable by Ops without a release. **Assumes** this, pending client validation (DEC-047; [BKL] F-06, M-07). Whether Ops may change them and who approves is Q20.

## 7. Core workflows (summary)

Detail belongs in the module specs. Each workflow below is a summary of `business-analysis.md` section 4 and [REF] 9.

| # | Workflow | Main modules | Basis |
|---|---|---|---|
| W1 | Individual subscription: register, pick cook, validate capacity, pay into wallet, activate, daily orders, delivery, charge per delivered meal | M02 M03 M04 M05 M06 M09 M08 | [REF] 9.1. **Assumes** DEC-016, 033, 038, pending client validation |
| W2 | Group subscription: create group, members join, each picks cook, capacity checked per cook, payments allocated per member, pickups coordinated per kitchen and destination | M06 M05 M09 M08 | [REF] 9.2. **Assumes** DEC-019, 020, 022, pending client validation |
| W3 | Member leaves: stop future meals, compute consumed value and unused balance, notify payer, track settlement | M06 M09 | [REF] 9.3. **Assumes** DEC-021, pending client validation |
| W4 | Cook unavailable: report or advance leave, find compatible cook with capacity, price rule, accept/decline, ops fallback, refund plus compensation if none | M03 M11 M05 M09 | [REF] 9.4; CALL 00:02:14. **Assumes** DEC-008, 017, 040, pending client validation |
| W5 | Daily cycle: active subscriptions, working-day/skip/pause rules, per-cook quantities, pickup tasks, rider assignment, tracking, ledger update | M05 M08 M09 M15 | [REF] 9.5 (Proposed). **Assumes** DEC-018, 029, pending client validation |
| W6 | Skip, pause, redirect with cutoff | M07 M05 M09 | CALL 00:00:44. **Assumes** DEC-025..028, pending client validation |
| W7 | Complaint and compensation | M12 M09 M15 | CALL 00:03:36. **Assumes** DEC-041, pending client validation |
| W8 | Weekly payout and daily/month-end reconciliation | M09 M15 | CALL 00:02:27, 00:04:17. **Assumes** DEC-034, 037, pending client validation |
| W9 | Steel box lifecycle | M08 | CALL 00:02:44. **Assumes** DEC-039, pending client validation |
| W10 | Trial and referral | M14 M09 | CALL 00:03:21. **Assumes** DEC-043, 044, pending client validation |

## 8. Requirements coverage

Full text, IDs and sources are in `docs/02-registers/requirements.md`. This table shows how much of the register is actually backed by the client. "Confirmed-Client" includes items where only the need or principle was stated.

| Category | Total | Confirmed-Client | User-Decision | FDE-Default | Proposed | Assumption | Pending |
|---|---|---|---|---|---|---|---|
| Functional (FR) | 34 | 23 | 3 | 6 | 2 | 0 | 0 |
| Business rules (BR) | 17 | 12 | 3 | 2 | 0 | 0 | 0 |
| Non-functional (NFR) | 10 | 1 | 3 | 1 | 4 | 1 | 0 |
| Operational (OR) | 6 | 1 | 1 | 2 | 2 | 0 | 0 |
| Financial (FIN) | 11 | 4 | 1 | 5 | 0 | 0 | 1 |
| Integration (INT) | 7 | 0 | 0 | 0 | 7 | 0 | 0 |

Reading: the client confirmed needs and principles; most mechanisms (wallet, group model, cutoff handling, delivery policy, ledger) are decisions by the FDE awaiting validation. Of the 78 FR, BR, NFR, OR and FIN items, 41 are Confirmed-Client (need or principle) and 37 (47%) are not. All 7 INT items are Proposed.

## 9. Non-functional requirements (summary)

| ID | Requirement | Status | Flag |
|---|---|---|---|
| NFR-01 | Rider app offline-first, idempotent sync | Confirmed-Client (need) | Mechanism **assumes** client-generated event IDs and terminal states winning conflicts, pending client validation (DEC-032). iOS limits (G-24, R-04) |
| NFR-02 | Concurrency-safe capacity booking | Proposed | Needed to meet BR-05 |
| NFR-03 | Audit log for money, orders, overrides | Proposed | |
| NFR-04 | Protect personal and payment data | Proposed | Data-protection rules open (G-27) |
| NFR-05 | Scale: 50 cooks, 2,000 subscribers, morning peak | User-Decision | **Assumes** 50 cooks, 2,000 subscribers, pending client validation (DEC-001; X-01; CALL 00:04:33) |
| NFR-06 | Cook app simple, mobile-first, low-data | Assumption (A-05) | |
| NFR-07 | English and Hindi, extensible | User-Decision | **Assumes** DEC-006, pending client validation |
| NFR-08 | CI/CD, three environments, monitoring | Proposed | [BKL] F-02, F-03, F-08 |
| NFR-09 | React, NestJS, PostgreSQL; web apps plus rider PWA | User-Decision | **Assumes** DEC-002, 003, pending client validation |
| NFR-10 | Business rules are runtime configuration | FDE-Default | **Assumes** DEC-047, pending client validation |

No performance, availability, recovery or retention numbers have been set by the client or the FDE. They are Pending and will be proposed in `architecture.md` as Proposed values only.

## 10. Integrations (all Proposed; none selected)

INT-01 payment gateway (including refunds and payouts); INT-02 maps and routing; INT-03 SMS, push, WhatsApp; INT-04 phone OTP via SMS; INT-05 object storage for photos and documents; INT-06 cook bank/UPI details; INT-07 finance export. Source: [REF] 7, [BKL] P-01, N-01, I-01. Per project instructions, provider choices are proposals, not decisions. Only DEC-002 and DEC-003 are technology decisions.

Lead-time dependencies: WhatsApp Business approval (R-08), SMS sender registration for OTP (R-11), payment-gateway onboarding and KYC (not yet a registered risk; to be raised in `technology-stack.md`).

## 11. Constraints and assumptions

| # | Constraint or assumption | Status | Flag / ID |
|---|---|---|---|
| K1 | Launch scale 50 cooks and 2,000 subscribers; call said "fifteen", then "fifty" | User-Decision | **Assumes** 50 cooks, pending client validation (DEC-001, X-01, A-06) |
| K2 | Technology: React, NestJS, PostgreSQL, modular monolith | User-Decision | **Assumes** DEC-003, pending client validation |
| K3 | Market is India: INR, IST, Indian holiday calendar, GST and data-protection law may apply | Assumption | A-07 (new). Legal check open (G-17, G-27) |
| K4 | Payments are built before subscription checkout | FDE-Default | **Assumes** DEC-038, pending client validation (X-05) |
| K5 | Delivery before lunch; exact deadline unknown | Pending | G-26 |
| K6 | Call participants' roles are inferred | Assumption | A-03 |
| K7 | Transcript errors read as: home books = home cooks, the bar = Dabba, paws = pause, writers = riders, permission = commission, launch = lunch (CALL 00:02:04) | Assumption | A-01, A-02, glossary |
| K9 | Groups are in launch scope | User-Decision | **Assumes** DEC-048, pending client validation |
| K8 | [BKL] estimates are low for complex work and exclude group payments and refund settlement | Proposed | X-10, R-09 |

## 12. Open items that affect this specification

### 12.1 Pending, client-only
Commission %, cutoff time, compensation amounts, refund formula details, GST and prepaid-wallet regulation (G-17), cook and rider document list (G-18), rider employment model (G-19), referral amount, box loss charge, launch date and budget (G-21). Agenda: `questions-for-client.md`.

### 12.2 New items raised while writing this document
Added to the registers before this document (rule 7).

| ID | Register | Item |
|---|---|---|
| X-11 | conflicts.md | DEC-027 (skip refunded as wallet credit) and DEC-033 (charge only on delivery) are not fully consistent |
| X-12 | conflicts.md | "Phase 1" means different things in [BKL] and [REF] |
| G-25 | gap-tracker.md | Wallet semantics: top-up vs period price, low balance, period-end balance |
| G-26 | gap-tracker.md | Service area and lunch delivery deadline |
| G-27 | gap-tracker.md | Personal-data protection, retention, hosting region |
| G-28 | gap-tracker.md | Capacity changes or leave after slots are reserved for the period |
| A-07 | assumptions-risks.md | Market is India (INR, IST, holidays, GST) |
| R-11 | assumptions-risks.md | SMS sender registration lead time can block OTP login |
| Q-23..26 | questions-for-client.md | Client questions for G-25..G-28; Q5 widened to ask whether commission is inside or on top of price |

### 12.3 Existing open risks that shape the plan
R-01 (many FDE defaults), R-02 (money held for group members), R-03 (prepaid wallet regulation), R-04 (iOS offline sync), R-05 (reserved capacity blocks capacity cuts), R-07 (reconciliation errors), R-08 (WhatsApp approval), R-09 (low estimates), R-10 (launch date unknown).

## 13. Success criteria (testable, no invented targets)

Drawn from client statements. Numeric targets are Pending and are not invented here.

| # | Criterion | Source | Test direction |
|---|---|---|---|
| S1 | No cook is ever allocated more meals than their capacity, including under simultaneous bookings | BR-05, NFR-02 | Concurrency test; [REF] 11 "capacity exhausted" |
| S2 | A cook cancellation leads to a replacement, or to refund plus compensation, without manual phone calls | BR-06, FR-15 | Scenario test; [REF] 11 |
| S3 | A rider can mark pickup and delivery with no network and sees pending vs synced; no mark is lost or duplicated | FR-19, NFR-01 | Offline field test ([BKL] Q-03) |
| S4 | Ledger balances to the rupee; daily ledger vs gateway mismatch is flagged | FIN-04, FIN-08, FIN-09 | Reconciliation test |
| S5 | A second free trial for the same person is blocked | BR-11 | Eligibility test |
| S6 | Ops sees cook cancellation, late pickup or delivery, capacity risk and failed payment as alerts before the customer reports them | FR-29, OR-02 | Alert test |
| S7 | A complaint can be traced to meal, cook, rider, time and evidence; no automatic charge-back | FR-26, BR-13 | Complaint scenario |
| S8 | A customer is charged only for delivered meals, except as the failed-delivery and late-skip rules say | BR-04 | Wallet scenario. Depends on resolving G-25 |
| S9 | Skip, pause and redirect obey the configured cutoff and the cutoff can be changed by Ops without a release | BR-01, NFR-10 | Config test |

S1 to S9 become acceptance criteria in module specs and tests. Each is only as firm as the decisions behind it (section 6).

## 14. Dependencies on other project documents

| Document | Depends on this one for |
|---|---|
| `architecture.md` | Scope, NFRs, constraints K1..K8 |
| `technology-stack.md` | DEC-002/003 as the only fixed choices; integrations as Proposed |
| `module-breakdown.md` | Scope table in 4.1 |
| `implementation-plan.md` | Open items in 12, dependency order in `business-analysis.md` section 8, re-estimate (X-10) |

## 15. Approval

| Item | State |
|---|---|
| FDE review | Pending |
| Client validation | Not started. The first follow-up call should use `questions-for-client.md` |
| Module specs | Not started. No application code until a module spec is Approved (CLAUDE.md) |
