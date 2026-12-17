# Module Spec: M06 Group and Subscription Management

Status: **Draft** (written 2026-12-17, awaiting FDE review). Not Approved. Not client-validated. No application code may be written from this spec until it is Approved (CLAUDE.md rule 4).
Depends on: M05, M09, M04, M02, M14, and M01 (DEC-050; see X-NEW-4 on M01). M06 calls M05 (reserve, release, snapshot update, order lists and transitions), M09 (balance read, allocation, payment start, coverage check, hold, exit amount, refund request), M04 (price, menu), M02 (profile, address, diet), M14 (`CheckTrialEligibility`, Preview or Claim). Called by: M07 (`GetSubscription`, `FindActiveSubscription`, 7.1), by customer-facing screens, and by Ops through M15. Events published are consumed by M13, M14 and M15 (6.3); events create no dependency (DEC-050).
Roles: Customer (acting as group creator, member or payer), Ops (override and support through M15), engineers (jobs).
Sources: [CALL] 00:00:44, 00:01:29; [REF] 5.1, 9.1, 9.2, Gaps 1 to 5; [BKL] S-04, S-05 (both rewritten, X-04). Registers in `docs/02-registers/`. Parent documents: `module-breakdown.md` section 3 (M06) and sections 4, 4.1, 5, 6, 7; `architecture.md` (P1, P10, 8.2, 9.1); M01, M09 and M05 specs (`M01-platform-foundation.md`, `M09-payments-finance.md`, `M05-capacity-allocation.md`).

## 0. How to read this spec

### 0.1 Flagging convention
Every User-Decision or FDE-Default this spec relies on is written "**assumes X, pending client validation (DEC-nnn)**". Nothing in the decision log is client-validated.

### 0.2 Status labels used inside this spec
| Label | Meaning here |
|---|---|
| (DEC-nnn) with the flag | Taken from the decision log, status as shown in section 3 |
| **Proposed (M06-Pn)** | A design choice made in this spec that no source or decision states. It is **not** a decision. It becomes one only when the FDE approves this spec. Listed in section 3.2 |
| Pending | Needs a client or FDE answer. Behaviour is made configurable or provisional |

### 0.3 What this spec does not contain
No code, no table definitions, no API contracts, no screen layouts, no product names.

### 0.4 Terms
Glossary terms are used: **Group** (container, holds payer arrangement and common address), **Member** (a customer inside a group with their own subscription), **Payer** (separate from the meal receiver), **Subscription** (one member's monthly plan with one cook). A **period** is one calendar month of a subscription (DEC-024). An **individual customer** is a member too (M06-P1).

## 1. Purpose and responsibility

M06 is the customer's agreement with Dabba. It does seven things:

1. **Groups and members.** Create groups, invite members, hold the payer arrangement and the common default address with per-member override (FR-07, FR-08, DEC-019, DEC-022).
2. **Subscriptions and periods.** One member, one cook, one calendar-month period at a time, with proration by remaining working days (DEC-024, FR-02).
3. **Checkout.** One database transaction that reserves capacity through M05, checks wallet funds through M09 and creates the subscriptions, for one member or a whole group (architecture 9.1, P1).
4. **Cook change** for future days and **renewal** with a window and first claim (DEC-023, DEC-056).
5. **Member exit** with the unused-balance calculation, payer notification and a settlement status (FR-10, DEC-021, BR-15).
6. **The daily jobs that sit on the subscription side of the call graph:** the wallet hold step for generated orders and the low-balance warning (DEC-051, DEC-052; M06-P2).
7. **Customer subscription and group screens** (UR-C2).

**In scope:** everything above, including customer screens for groups and subscriptions (ownership rule O9) and the visibility rules for group data (ownership rule O14, enforced by M02).

**Not here:**
- Slot arithmetic and orders (M05). Money in any form (M09): M06 never writes a balance and never posts.
- Skip, pause, redirect (M07); delivery (M08); replacement (M11).
- Trial eligibility rules (M14): M06 only calls the check.
- Price and menu (M04); profile, address, diet (M02).
- Settlement of money **between people**: Dabba makes no transfer between members; M06 only tracks a status (DEC-021).

## 2. Requirements covered

| ID | Requirement | Source | Status | How M06 covers it |
|---|---|---|---|---|
| FR-02 | Monthly subscription paid in advance | [CALL] 00:00:44 | Confirmed-Client | 4.3, 4.4 |
| FR-07 | Shared subscription (flatmates, family) | [CALL] 00:01:29 | Confirmed-Client (existence) | 4.1 |
| FR-08 | Group contains independent member subscriptions | [REF] Gap 1, 4 | User-Decision | 4.1, 4.3 |
| FR-09 (group side) | Payer separate from meal receivers; per-member allocation | [REF] Gap 2 | User-Decision | 4.2 |
| FR-10 | Member leaves without affecting others | [REF] Gap 3 | FDE-Default | 4.8 |
| BR-15 | Leaving member's refund goes via payer; settlement tracked separately | [REF] Gap 3 | FDE-Default | 4.8 |
| UR-C2 | Group member: own profile, cook, price, schedule, skips, balance | requirements.md | FDE-Default (DEC-019) | 4.10, 7.3 |
| FR-01 (subscribe step) | Customer chooses a cook and subscribes | [CALL] 00:00:44; [BKL] S-02 | Confirmed-Client (need) | 4.4 (M04 provides the listing) |
| BR-08 (supporting) | Price changes affect future periods only | [BKL] C-03; DEC-012 | User-Decision | 4.3.4 |
| BR-04, FIN-01 (supporting) | Customer pays only for what they get; advance payment | [CALL] 00:01:19 | Confirmed-Client | 4.4.4 (funds check) |
| FR-16, OR-04 (supporting) | Daily cycle | [REF] 9.5 | Proposed | 4.6 (hold step) |
| BR-11, FR-23 (supporting) | One free trial per person | [CALL] 00:03:36 | Confirmed-Client | 4.11 (check only; provisional) |

## 3. Decisions relied on

### 3.1 Decision-log items
| DEC | Decision (short) | Status | Flag | Used in |
|---|---|---|---|---|
| DEC-001 | 50 cooks, 2,000 subscribers | User-Decision | **assumes** this scale, pending client validation | Section 8 |
| DEC-005 | Roles Customer, Cook, Rider, Ops, Finance | User-Decision | **assumes** these roles, pending client validation | Group member and payer are relations of a Customer, not roles |
| DEC-009 | Customer picks the cook; ranking only orders the list | User-Decision | **assumes** this, pending client validation | 4.4 |
| DEC-012 | Price changes apply to future periods only | User-Decision | **assumes** this, pending client validation | 4.3.4, 4.7 |
| DEC-013 | Per-meal price set by the cook | User-Decision | **assumes** this, pending client validation | 4.3.3 |
| DEC-016 | Slots reserved at subscription for the whole period | User-Decision | **assumes** this, pending client validation | 4.4 |
| DEC-018 | Working days Mon-Fri minus public holidays | User-Decision | **assumes** this, pending client validation | 4.3.2 via `CalendarService` |
| DEC-019 | Group is a container of independent member subscriptions | User-Decision | **assumes** this, pending client validation (Q7) | 4.1, 4.3 |
| DEC-020 | One payer or each member pays; payer recorded separately; allocation per member | User-Decision | **assumes** this, pending client validation | 4.2 |
| DEC-021 | Member leaves alone; unused eligible balance computed; payer notified; settlement tracked separately; Dabba not liable for member-to-member settlement | FDE-Default | **assumes** this, pending client validation | 4.8 |
| DEC-022 | Common default address with per-member override | FDE-Default | **assumes** this, pending client validation | 4.1.5 |
| DEC-023 | Cook change for future days only; remaining balance carries over | FDE-Default | **assumes** this, pending client validation | 4.5 |
| DEC-024 | Calendar-month term; mid-month start prorated by remaining working days | FDE-Default | **assumes** this, pending client validation | 4.3 |
| DEC-025 | Cutoff configurable; default previous working day 18:00 | FDE-Default | **assumes** this, pending client validation | 4.6.4 (warning time must precede it) |
| DEC-033 | Prepaid wallet, charged per delivered meal | FDE-Default | **assumes** this, pending client validation | 4.4.4 |
| DEC-038 | Payments and wallet before checkout | FDE-Default | **assumes** this, pending client validation | 4.4 (payment is a separate earlier step) |
| DEC-043 | One trial per verified phone with device and address checks | FDE-Default | **assumes** this, pending client validation | 4.11 |
| DEC-047 | Rules are versioned, effective-dated, audited runtime configuration | FDE-Default | **assumes** this, pending client validation | 6.4 |
| DEC-048 | Group subscriptions are in launch scope | User-Decision | **assumes** this, pending client validation (Q7) | Whole spec |
| DEC-050 | Dependency rules; M06 calls M14 for trial; M06 and M07 call M05, never the reverse; events never create a dependency | User-Decision | **assumes** these rules, pending client validation | Section 7.2, 4.6 |
| DEC-051 | Wallet: hold at order generation; convert on delivery; release if skipped in time, fault or replaced | User-Decision | **assumes** this, pending client validation (Q23) | 4.6 (hold step) |
| DEC-052 | Low balance: warn before the cutoff; if still short, the meal is not scheduled; slot stays reserved; no negative balance | User-Decision | **assumes** this, pending client validation (Q23) | 4.6.3, 4.6.4 |
| DEC-061 | Trial is claimed by call: M06 calls `M14.CheckTrialEligibility(user, key, Claim)` inside the checkout transaction | FDE-Default | **assumes** this, pending client validation | 4.11.1 |
| DEC-053 | Period price paid into the wallet; carry-over while active; refund on end or exit on request; no expiry | FDE-Default | **assumes** this, pending client validation (Q23) | 4.4.4, 4.7, 4.8 |
| DEC-055 | Skipped or paused slots stay held; released when a subscription ends or a member leaves | FDE-Default | **assumes** this, pending client validation | 4.8.2 |
| DEC-056 | Manual renewal; renewal window of N working days; existing subscribers first claim; new price at renewal | FDE-Default | **assumes** this, pending client validation | 4.7 |

### 3.2 Decisions made inside this spec (Proposed, for the FDE to approve or change)
These have no source. None is in the decision log.

| ID | Proposal | Reason |
|---|---|---|
| M06-P1 | **Group of one.** An individual customer is a member of an automatically created, hidden group of one with arrangement "each member pays". A user belongs to exactly one group at a time; accepting an invitation moves the membership and closes the empty group of one; leaving a group closes only the subscription (DEC-021) and the user gets a new group of one when they next subscribe | Architecture 8.2 (5) leaves this choice to M06; one model for wallet, payer and screens |
| M06-P2 | **M06 hosts the daily hold step and the low-balance warning** as jobs registered through M01 `Jobs`. The hold step reads PendingHold orders from M05, calls M09 `PlaceHold`, then calls M05 `TransitionOrder`. The warning reads expected meals from M05 and calls M09 `CheckCoverage` | The hold needs both M05 and M09; M05 cannot call M09, M09 cannot call M05, events cannot cause state change (DEC-050). Of M06, M07, M08 only M06 is a subscription-side module. Alternative hosts in M05 spec 4.7.7 |
| M06-P3 | **Checkout basket.** `Subscribe` takes one or many items (member, cook, start date). Every item for a member other than the initiator needs that member's recorded confirmation (a draft the member confirmed). All items commit or none | Architecture 9.1 and P1 need one transaction for a group; DEC-019 says members choose their own cook, so a payer cannot silently subscribe someone |
| M06-P4 | A period runs from the start date to the **last working day of the calendar month** of the start date, listed through `CalendarService.listWorkingDays`. The period price is the price snapshot times the number of those days | DEC-024 states proration by remaining working days; this is the arithmetic |
| M06-P5 | **At most one active subscription per member for any date** (one meal per subscription per day, A-08, so a second subscription would be a second meal on the same date) | A-08 "a member wanting two meals is not modelled" |
| M06-P6 | **Funds check.** Checkout requires the member's available wallet balance to be at least the period price. Carry-over counts (DEC-053). Checkout posts nothing to the ledger | DEC-053: the period price is paid into the wallet; holds start at order generation |
| M06-P7 | **Settlement status**: Open, then ConfirmedByPayer and ConfirmedByMember; **Settled only when both confirmed**; NotApplicable when each member pays for themself. Never set to settled by the system alone | [REF] 5.1 "never mark settled until confirmed"; who confirms is not stated (NEW-M06-2) |
| M06-P8 | **A payer cannot leave** the group, or have a payer arrangement removed, while it is "single payer" and members have active subscriptions; the payer must first change the arrangement to "each member pays" or name another payer | G-23 is Pending; this is the least harmful default |
| M06-P9 | **Visibility defaults** (4.10): a member sees their own data and the member names; a payer sees for the members they pay for: name, subscription status, cook, period, amounts they allocated, meals charged; not addresses, skip dates or balances of others | G-30 Pending; default restrictive |
| M06-P10 | **Cook change** takes effect from the next working day; the old cook keeps dates that already have an order; if the new cook's price makes the remaining balance short, the change is allowed and the customer is warned (the low-balance rule then applies) | DEC-023 gives no rule for the price difference |
| M06-P11 | **Renewal window closes on the last working day of the period** (the day before the next period starts) | DEC-056 gives the opening, not the closing (NEW-M06-3) |
| M06-P12 | Operations beyond module-breakdown section 3: `GetSubscription`, `FindActiveSubscription`, `RenewSubscription`, `EndSubscription`, `InviteMember`, `AcceptInvitation`, `SetPayerArrangement`, `SetDefaultAddress`, `SetMemberAddress`, `ConfirmDraft`, `RecalculateSettlement`, `ConfirmSettlement` | M07 needs lookups; the rest are screens |
| M06-P13 | **Trial checkout is specified up to the eligibility check only.** `Subscribe` refuses trial items with `TrialNotAvailable` until the trial funding and shape are decided (NEW-M06-4) | Trial length, cook payment for trial meals and period shape are Pending (G-14) |
| M06-P14 | **Checkout refuses a period that extends beyond the calendar's covered-through date** (`CalendarService.coveredThrough`) and tells the customer to try later; Ops are alerted | M01 4.2.4 and R-14: reserving a whole period against an incomplete holiday list creates slots and prices for days nobody will cook |
| M06-P15 | Exit effective date for a leaving member is the **next working day**; dates with an order already generated stay with that order (M05 `Release` keeps them) | No cutoff arithmetic needed in M06 |
| M06-P16 | Rules owned by M06: `renewal.window_working_days`, `order.hold_start_time`, `wallet.low_balance_warning_time`, `group.visibility` (6.4; the last is owned by M06 and read by M02, M02 4.5.5, audit item 22) | Pending values stay configurable |
| M06-P17 | Invitation is to a verified phone number; an invitation expires after a technical period; a user can accept only an invitation addressed to their own phone | M02 identity is one account per verified phone (DEC-059) |
| M06-P18 | Events beyond module-breakdown section 5: `MemberInvited`, `GroupChanged`, `RenewalWindowOpened`, `LowBalanceWarning`, `SettlementStatusChanged` | Notifications and Ops views need them; events carry references only |
| M06-P19 | Error handling of M05 and M09 calls follows their transient and permanent classes (4.14) | Both providers state the classes; M06 must behave the same way in every flow |

**On approval,** the FDE should record M06-P1..P19 as decisions.

## 4. Business rules

### 4.1 Groups, members and invitations (FR-07, FR-08)
**Assumes** a group is a container of independent member subscriptions (own cook, menu, price, schedule) and groups are in launch scope, pending client validation (DEC-019, DEC-048, Q7).

4.1.1 A **group** has: an identity, a name, a payer arrangement (4.2), a common default address, a status (Active or Closed). It holds no subscription: a subscription belongs to one member (architecture 8.2 (5)).
4.1.2 `CreateGroup(creator, name, payerArrangement, defaultAddress, key)`: the creator becomes the first member. Event `GroupCreated`.
4.1.3 **Individual customers** are members of a group of one (M06-P1). The group of one is created automatically at the first subscription; it has no name shown, arrangement "each member pays", and the member's own address as default.
4.1.4 **Invitation (M06-P17).** A member invites a verified phone number (`InviteMember`). The invitee accepts with their own account (`AcceptInvitation`). A user is a member of one group at a time: accepting moves them from their group of one; their existing subscription, wallet and history stay with the member. Event `MemberInvited`. A group's member limit is not defined (NEW-M06-7).
4.1.5 **Address (DEC-022).** **Assumes** a common default address with a per-member override, pending client validation (DEC-022). `SetDefaultAddress` (any member, or the creator only: open, Q10) and `SetMemberAddress` (the member). The address used is resolved when a reservation is made and copied as a snapshot to M05; a later change calls M05 `UpdateSnapshot` for the dates that have no order yet.
4.1.6 A member who leaves (4.8) stops being a member; their history stays with the user.
4.1.7 A group with no members is Closed. A Closed group is never deleted.
4.1.8 Group changes publish `GroupChanged`; none changes another module's state by event (DEC-050).

### 4.2 Payer arrangement and payments (FR-09, DEC-020)
**Assumes** one payer or each member pays, with the payer recorded separately and payments allocated per member, pending client validation (DEC-020).

4.2.1 The arrangement is **SinglePayer(payer)** or **EachMemberPays**. The payer is a Customer; the payer need not be a member (REF Gap 2).
4.2.2 Money never sits "in the group". Each member has their own wallet (M09). A payment is made by a payer and **allocated per member** (M09 `AllocatePayment(payer, allocations[{member, amountPaise}], key)`); the payer is recorded on the payment and allocation. Over-allocation is `AllocationExceedsUnallocated` (permanent: shown to the payer).
4.2.3 For a checkout that needs funds, `Subscribe` returns `PaymentRequired` with the shortfall per member (4.4.5). The payer then pays through M09 `StartPayment(payer, amountPaise, allocationPlan, purpose, key)` with an allocation plan equal to the shortfalls; on payment M09 allocates automatically (M09 5.2). Without a plan the funds wait in the payer's clearing account until `AllocatePayment` is called. The checkout is then repeated with the same basket.
4.2.4 `SetPayerArrangement` changes the arrangement for **future payments only**; wallet balances and past allocations do not change. M06-P8 applies to a payer leaving.
4.2.5 Refunds of a leaving member's money go to the instrument of the payers who funded it (BR-15; M09 spec 4.7.3); who owes what between people is a status only (4.8).
4.2.6 **Assumes** Dabba holds money for payers and members only through M09's ledger and takes on no liability for settlement between people at launch, pending client validation and legal check (DEC-021, R-02, R-03, Q9).

### 4.3 Subscriptions, periods and price (DEC-024, FR-02)
**Assumes** a calendar-month term with mid-month start prorated by remaining working days, pending client validation (DEC-024).

4.3.1 A **subscription** links a member and a cook. It has periods, one after another. Status: Active, Lapsed (renewal window closed without renewal), Ended (exit or end by customer or Ops).
4.3.2 A **period** has: start date, end date, the list of its working days, the price snapshot per meal, the M04 price version reference, the period price and a status (Active, Tentative-renewal, Ended). Working days come only from `CalendarService.listWorkingDays(start, end)` (O13). M06-P4: the period ends on the last working day of the start date's month.
4.3.3 **Price.** The per-meal price is read from `M04.GetPrice(cook, startDate)` and snapshotted with its version reference (DEC-013, DEC-012). Period price = price x number of working days in the period, in integer paise. The same snapshot is copied to every reservation in M05.
4.3.4 **A price change by the cook never alters an active period** (DEC-012). A new price applies from the next period (renewal, 4.7).
4.3.5 One active subscription per member per date (M06-P5), enforced by the database (6.2 (3)).
4.3.6 A period beyond the calendar's covered-through date is refused (M06-P14). A holiday added later for a date inside an active period has **no automatic effect on slots, price or orders** (G-37; M05 generation skips non-working days).
4.3.7 One meal per subscription per working day (A-08, pending client validation). Lunch only (DEC-014).

### 4.4 Checkout (architecture 9.1, P1)
**Assumes** payments are built before checkout and the period price is paid into the wallet beforehand, pending client validation (DEC-038, DEC-053).

4.4.1 `Subscribe(checkout, key)` where `checkout` = initiator, basket ID, items [member, cook, start date, trial?]. The basket ID is the idempotency fingerprint scope (`m06.checkout`): a repeat returns the stored result.
4.4.2 **Validation before the transaction** (no side effects): initiator may act for each member (M06-P3: the member themself, or a confirmed draft); members are in the group; M02 profile and address exist (`GetProfile`, `GetAddresses`, `GetDietPreferences`); `M04.GetPrice(cook, start)` and the cook's menu exist (`M04.GetMenu`); working dates and period price (4.3); covered-through (M06-P14); one active subscription per member per date (M06-P5); trial items refused (M06-P13).
4.4.3 **One database transaction** (the unit of work is shared by M05 and M09 inside it, M09 spec 4.1.7):
 1. Lock the member rows involved.
 2. `M05.ReserveBatch(requests[], key)`: each request is `cook, dates[], subscriptionRef, snapshot, kind = Firm`; every date of every item, all or nothing (M05 4.2). Result: reservation per date, or Failed with reason per date (Full, NotWorkingDay, CookUnavailable, TooLate, CapacityNotSet).
 3. For each member, a **plain, non-locking** `M09.GetBalance(wallet)` (`forUpdate` not used; audit item 29) must show an available balance at least the period price (M06-P6). M06 takes no lock on the wallet: M09 does not earmark funds (M09 5.3, M09-P23), so a lock would not make the check binding. The binding guard is M09 `PlaceHold`, which checks coverage atomically with the hold (M09 4.5.2); two parallel checkouts for one member can both pass this check, and a later hold that finds too little money gives `InsufficientFunds`, the order is NotScheduled and the slot stays reserved (DEC-052, 4.6.1). This is the accepted behaviour, not a defect.
 4. Create subscriptions and periods; write the `SubscriptionActivated` events (payload in 6.3).
 5. Commit.
4.4.4 **Funds.** Checkout posts nothing to the ledger (M06-P6, DEC-053). The money is already in the member's wallet from an earlier payment; holds start at order generation (DEC-051). Carry-over balance counts toward the requirement.
4.4.5 **Outcomes.**
 - Activated: every item is active; event `SubscriptionActivated` per subscription. Payload (audit item 23; fields M14 needs, M14 7.5): member user reference, subscription ID, period ID, cook, **`periodKind` (Paid or Trial; always Paid while M06-P13 refuses trial items)**, **`activationBusinessDate`** (`Clock.businessDateOf` of the commit instant), and whether it is the member's first paid subscription (DEC-044). References only.
 - PaymentRequired: at least one member's balance is short. The transaction rolls back (nothing reserved). The result lists the shortfall per member.
 - Failed(dates): M05 reported dates it could not reserve (Full, CookUnavailable, TooLate, and so on). Nothing is held. The customer sees the dates. Any payment already made stays in the wallet (architecture 9.1 step 4).
 - Conflict: same basket ID with different content.
4.4.6 Concurrency: two checkouts for the last slot: exactly one wins in M05; the other gets Failed(Full) with no residue (M05 AC-01).
4.4.7 After commit M13 sends confirmation from the event (P6). No external provider is called inside the transaction.
4.4.8 **Draft and consent (M06-P3).** A member records and confirms their own choice (`ConfirmDraft`); a basket may include only confirmed drafts for other members. A confirmed draft expires after a technical period.

### 4.5 Cook change (DEC-023)
**Assumes** cook change for future days only, subject to capacity reservation, with remaining balance carried over, pending client validation (DEC-023).

4.5.1 `ChangeCook(subscriptionRef, newCook, key)`. Effective from the next working day (M06-P10).
4.5.2 One transaction: `M05.Release(subscriptionRef, fromDate, CookChanged, key)` (returns `releasedDates` and `keptDates` with orderRef and state, the dates kept because an order already exists); `M05.ReserveBatch` for the new cook on the remaining dates of the period (and of the Tentative renewal period if one exists); the new per-meal price (`M04.GetPrice(newCook, fromDate)`) replaces the snapshot for those dates; update the subscription. If any new date fails, everything rolls back and the old cook stays.
4.5.3 The wallet is not touched. If the remaining balance cannot cover the remaining dates at the new price, the customer is warned; the low-balance rule applies later (DEC-052). Not blocked (M06-P10).
4.5.4 Event `SubscriptionChanged` (kind CookChanged).

### 4.6 Jobs hosted by M06 (M06-P2)
These two jobs exist **only because the call graph allows M06 to call both M05 and M09**. They are Proposed. They run through M01 `Jobs`, are idempotent per (job, business date), and are visible to Ops in run history.

**4.6.1 Hold step** (`m06.order-hold`).
1. Runs at rule `order.hold_start_time` (Pending) on each working day T for the service date D = `CalendarService.nextWorkingDay(T)`.
2. Waits for `M05.GetGenerationStatus(D)` to be Completed or CompletedWithErrors; if not, it re-enqueues itself with a delay (technical) and, if still not complete by `cook.prep_summary_time`, publishes `JobRunLate`.
3. Pages through `M05.ListOrdersByState(D, PendingHold, page)` (the `Hold` projection: orderRef, state, orderSeq, cook, serviceDate, subscriptionRef, memberRef, price snapshot). For each order: `M09.PlaceHold(orderRef, member, cook, amountPaise = the order's price snapshot, serviceDate = D, key = "hold:" + orderId)`.
 - `Placed`: `M05.TransitionOrder(order, event = HoldPlaced, payload, actor = job name, occurredAt, key, expectedState = PendingHold)` -> Scheduled.
 - `InsufficientFunds(shortfallPaise)`: `M05.TransitionOrder(order, HoldFailed, ...)` -> NotScheduled. M09 has published `HoldFailed`; M13 notifies the customer (DEC-052). The slot stays reserved.
 - `AlreadyResolved(state)`: `M05.GetOrder(orderRef)`; if it is Skipped or Cancelled, nothing more to do; any other state is logged as an anomaly for Ops. (M05 4.5.4: a skip that arrived before the hold leaves a Released hold, and a later `HoldPlaced` would be rejected as the order is already Skipped.)
 - `TransitionOrder` refused with `TerminalWins`, `InvalidTransition` or `StateMismatch` after a `Placed` result: read the order; if it is Skipped or Cancelled the hold was just released by that path (M09 4.5.8); any other state is an Ops anomaly. Never retried blindly.
 - Transient errors (`Busy` from M05 or M09, `StorageUnavailable`): retry with the same key in the same run or the next; the order stays PendingHold meanwhile. Permanent M09 codes other than the results above (for example `InvalidAmount` for a zero price): the order is left PendingHold, logged for Ops, the run continues (4.14).
4. A re-run changes nothing already done: `PlaceHold` and `TransitionOrder` are idempotent by key.
5. The actor on each transition is the job name.
M06 does not lock the wallet in this step: `PlaceHold` is atomic with its coverage check, and holds on one wallet are serialised by M09 (M09 4.5.2).
Orders in state Reassigning are not processed here; M11 resolves them (M05 4.7.4).

**4.6.2** The hold step never decides amounts: the amount is the order's price snapshot.
**4.6.3 Low-balance warning** (`m06.low-balance-warning`). **Assumes** the customer is warned before the cutoff if the wallet will not cover tomorrow's hold, pending client validation (DEC-052). Runs at rule `wallet.low_balance_warning_time` (Pending) on each working day T for D = `nextWorkingDay(T)`: `M05.ListExpectedMeals(D, page)` gives (memberRef, subscriptionRef, price, cook) for each reservation that would produce an order, excluding marks; `M09.CheckCoverage(items[{member, amountPaise, forDate}])` returns the shortfalls (members whose available balance is below the amount); for each, the job publishes `LowBalanceWarning`, once per (member, date). Payload: `member`, `payer` (reference of the current payer, if SinglePayer), `shortfallPaise`, `forDate` (business date D); M13 needs the member reference and the business date (see 11.3 on M13's producer table) and decides channel and wording. The event name stays `LowBalanceWarning` and M06 is its only publisher (M09 does not publish it, M09 6.3). Whether the payer of a group is also told is open (G-30). A member with several expected meals on D is one item with the summed amount (one reservation per member per date, M06-P5, so in practice one).
**4.6.4** A configuration check: the warning time must be earlier than the cutoff instant of D; otherwise the job fails and publishes `JobRunFailed` (it would warn too late to matter).
**4.6.5** If `order.hold_start_time` or `wallet.low_balance_warning_time` is NotSet, the job does not run and the launch-readiness report lists it (M01-P3, 5.10).

### 4.7 Renewal (DEC-056, G-32)
**Assumes** manual renewal with no auto-debit, a renewal window of N working days before the period end, first claim for existing subscribers, unclaimed slots then open to new customers, and a changed cook price applying at renewal, pending client validation (DEC-056).

4.7.1 A daily job `m06.renewal-windows` opens the window for each Active subscription whose period end satisfies `addWorkingDays(periodEnd, -N) <= today`, where N is `renewal.window_working_days` (Pending; NotSet: no window opens and the report lists it).
4.7.2 Opening: `M05.Reserve(cook, dates[], subscriptionRef, snapshot, key, kind = Tentative, expiresOn = last working day of the period (M06-P11))` for the next period's dates, under P1, so existing subscribers have first claim. If some dates are full (cook reduced capacity or another subscriber took them), the window is opened for the available dates only and the subscriber is told which dates are unavailable; this is the cook's problem to resolve, not blocked silently. Event `RenewalWindowOpened`.
4.7.3 `RenewSubscription(subscriptionRef, key)`: reads `M04.GetPrice(cook, nextPeriodStart)` (new price applies, DEC-012); funds check against the next period price (M06-P6, carry-over counts; plain `M09.GetBalance(wallet)`, as 4.4.3 step 3); `M05.ConfirmReservations(subscriptionRef, dates[], snapshot, key)` with the new snapshot (refusals `NoReservation`, `NotTentative`, `TentativeExpired` are permanent: the customer is told the dates are no longer held and the window result is shown); creates the next period; event `SubscriptionChanged` (kind Renewed). If funds are short: `PaymentRequired`.
4.7.4 The window closes on the last working day of the period (M06-P11). M05's expiry job releases Tentative reservations not confirmed (M05 4.2.8) and the slots open to new customers.
4.7.5 A subscription whose last period has finished without a next Firm period becomes Lapsed, then Ended; event `SubscriptionEnded`. No wallet posting happens: the balance stays in the wallet and can be refunded on request (DEC-053, 4.8.4).
4.7.6 No auto-renew and no auto-debit at launch (DEC-056). Recurring payment is a later decision (technology-stack 6.1).

### 4.8 Member exit and settlement (FR-10, DEC-021, BR-15)
**Assumes** a leaving member's subscription closes alone, the unused eligible balance is calculated, the payer is notified, settlement between people is tracked separately and Dabba is not liable for it, pending client validation (DEC-021, Q9).

4.8.1 `LeaveGroup(member, refundChoice, key)` where refundChoice is Wallet (default) or Source. For an individual, `EndSubscription(subscriptionRef, refundChoice, key)` does the same without membership change.
4.8.2 One transaction: `M05.Release(subscriptionRef, nextWorkingDay, MemberLeft, key)` (reason `SubscriptionEnded` for `EndSubscription` of an individual; dates with an order already generated are returned as `keptDates`, are delivered and are not released; M06-P15); the subscription becomes Ended at the last kept date or today; the member leaves the group; `M09.ComputeExitAmount(member, subscriptionRef, asOf)` is stored in a **settlement record**. Other members' subscriptions are untouched.
4.8.3 **Payer notification.** Event `MemberLeft` carries the member user reference, the subscription ID, the group and the settlement record reference (consumers M13, M14, M15; 6.3); M13 notifies the payer. The amount is in the record; what the payer may see is M06-P9.
4.8.4 **Refund choice.** Wallet: nothing to do; the balance stays in the member's wallet (it is already there, DEC-053). Source: M06 calls `M09.Refund(request, key)` with a request of kind `EXIT_TO_SOURCE` for the leaving member (result: refund request ID, status Requested; `RefundAboveLimit` carries the limit and is shown to the member, M09 4.6.3); Finance approves (M09-P8); the refund goes to the instrument of the payers who funded the wallet (BR-15). The member can also ask later through the wallet screen (M09).
4.8.5 **Settlement status (M06-P7).** The record's status is Open when the arrangement is SinglePayer and an amount is due; NotApplicable when each member paid for themself; ConfirmedByPayer, ConfirmedByMember, then Settled when both have confirmed. The system never sets Settled alone. Dabba makes no transfer between members. Event `SettlementStatusChanged`.
4.8.6 `RecalculateSettlement(member)` repeats the exit calculation after holds that were still Placed have resolved (M09 spec 4.7.2); M06 cannot be updated by an M09 event (DEC-050), so a person or Ops requests it.
4.8.7 Whether Dabba is liable for settlement, and who confirms, are open (Q9, NEW-M06-2).

### 4.9 Payer leaving the group or the platform (G-23)
4.9.1 G-23 is Pending. **Proposed (M06-P8):** while the arrangement is SinglePayer and any member has an active subscription, the payer cannot leave and the arrangement cannot be removed; the payer must change to EachMemberPays or name another payer, and only for future payments (4.2.4). A payer who is also a member who leaves follows 4.8 for their own subscription only.
4.9.2 Funds the payer has paid and not allocated stay in M09's payer clearing account and can be refunded to source on the payer's request (M09 M09-P10). Account deletion on request is open (G-27).

### 4.10 Visibility (G-30, ownership rule O14)
**Pending (G-30).** M06 defines, M02 enforces through the permission and ownership ports. Proposed defaults (M06-P9):

| Viewer | Sees | Does not see |
|---|---|---|
| Member | Own subscription, period, price, cook, schedule, skips, wallet; group name; member names; payer name | Other members' addresses, skips, wallet balances |
| Payer (not a member) | For each member they pay for: name, subscription status, cook, period, amounts they allocated, number of meals charged | Addresses, skip dates, wallet balance |
| Payer (also a member) | As a member plus the above for members they pay for | Same |
| Ops | Everything through M15, audited | n/a |

`GetGroupView(group, viewer)` returns only the viewer's part. The settlement record is visible to the payer and the leaving member.

### 4.11 Trial (BR-11, FR-23, DEC-043)
**Assumes** one trial per verified phone with device and address checks, trial length configurable, pending client validation (DEC-043).
4.11.1 M06 calls `M14.CheckTrialEligibility(user, key, Preview)` when a customer asks for a trial (call allowed by DEC-050); Preview records nothing. The answer (Eligible with trial length in working days, Blocked, UnderReview, AlreadyClaimed) is shown; for Blocked and UnderReview M06 offers a paid subscription (M14 7.5). **Assumes DEC-061 (FDE-Default, pending client validation):** the trial is claimed by call. When trial checkout is enabled (M06-P13 lifted, G-14/G-35), `Subscribe` calls `M14.CheckTrialEligibility(user, key, Claim)` inside the checkout transaction with the basket key, and M14 records the claim and publishes `TrialStarted` there. Until then only the preview call is made and `Subscribe` still refuses trial items. M14 consumes `SubscriptionActivated` only to qualify a referral on a paid period, never to learn that a trial started.
4.11.2 **Provisional (M06-P13).** `Subscribe` refuses trial items (`TrialNotAvailable`). Reasons: the trial length is a number of working days (`trial.length_days`, M14-P6; unit open, NEW-M14-2) while periods are calendar months; the customer price is zero, which M09 `PlaceHold` rejects; and no source says whether the cook is paid for trial meals (NEW-M06-4, NEW-M09-4). This section is completed when G-14 and those questions are answered.

### 4.12 Rules and configuration used
`ConfigService`: M06's own keys in 6.4; read-only `skip.cutoff` (M07, for 4.6.4), `cook.prep_summary_time` (M05, 4.6.1), `trial.length_days` (M14, working days, later). `CalendarService` for working days, `nextWorkingDay`, `addWorkingDays`, `coveredThrough`. `Clock` for every instant. `Idempotency` for checkout, renewal, exit and every job step. `Jobs`, `AuditService`, `EventPublisher`, `Translations` as in M01 section 7.1.

### 4.13 Access and audit
Customers act on their own groups, subscriptions and drafts; invitations and group changes by members as in 4.1; Ops override through M15 with a reason. Audited: group and payer changes, checkout, cook change, renewal, exit, settlement confirmations, every manual job run (category orders and money references).

### 4.14 Error handling for calls to M05 and M09 (M05 7.1.2, M09 7.1.2)
Every write is called with an idempotency key. **Transient** codes (M05 `Busy`; M09 `Busy`, `ProviderUnavailable`, `StorageUnavailable`): retry with the same key; in a checkout the whole transaction is retried or the customer is asked to try again, nothing is left half done. **Permanent** codes: do not retry; the caller's unit of work rolls back and the reason is shown (checkout, cook change, renewal, exit) or the item is logged for Ops (daily jobs, 4.6.1). Results that are not errors: M09 `InsufficientFunds` and `ReleasedNoFunds`; M05 per-date `Failed` reasons from `Reserve`. Proposed (M06-P19): this mapping; it adds no call.

## 5. Workflows

### 5.1 Individual checkout (happy path)
1. Customer picks a cook (M04 listing), a start date and sees the period price (M04 price, calendar days).
2. If the wallet is short, M06 shows the shortfall; the customer pays through M09 (`StartPayment`) and returns.
3. Customer confirms. `Subscribe` runs the transaction (4.4.3).
4. Confirmation arrives by notification from the event.

**Exceptions:** a date is full (listed, nothing reserved, wallet untouched); cook on leave on a date (listed); start date too late (the cutoff has passed, listed); period beyond covered-through (refused, Ops alerted); funds short (PaymentRequired); the same basket repeated (stored result); trial requested (TrialNotAvailable).

### 5.2 Group checkout
1. Creator creates the group, sets the payer arrangement and default address, invites members (`MemberInvited`).
2. Members accept, record their own cook and start date (`ConfirmDraft`), optionally set an address override.
3. The initiator (a member or the payer) submits the basket of confirmed drafts.
4. If any member's wallet is short the result is PaymentRequired with the shortfall per member; the payer pays with an allocation plan; repeat.
5. One transaction reserves every member's slots (all cooks) and creates all subscriptions, or nothing.

### 5.3 Daily hold step and warning
Warning before the cutoff (4.6.3). After the cutoff M05 generates orders; at `order.hold_start_time` the hold step requests holds and moves orders to Scheduled or NotScheduled (4.6.1). Cooks see Scheduled orders only (M05 4.9).

### 5.4 Cook change
Customer chooses a new cook; the system shows new price and any dates the new cook cannot take. One transaction as 4.5.2. If dates already ordered exist they stay with the old cook.

### 5.5 Renewal
Window opens (`RenewalWindowOpened`); customer sees the new price and unavailable dates; tops up if short; renews. Unrenewed slots open to others after the window; the subscription lapses at period end.

### 5.6 Member leaves a group
Member chooses leave and refund choice; transaction 4.8.2; payer notified; settlement record Open; the two people confirm outside Dabba; both confirm in the app; status Settled.

### 5.7 Payer change
Creator or payer changes the arrangement (4.2.4). A payer who wants to leave: blocked while SinglePayer with active subscriptions (4.9.1).

## 6. Data entities and key constraints

### 6.1 Entities owned by M06
Conceptual, not table definitions.

| Entity | Key fields | Constraints |
|---|---|---|
| Group | ID, name, status, default address (snapshot reference), created by/at | |
| GroupMember | group, user, status (Active, Left), joined/left | A user has at most one Active membership (architecture 8.2 (5)) |
| PayerArrangement | group, mode (SinglePayer, EachMemberPays), payer user, effective from | Append-only history; one current per group |
| Invitation | ID, group, invited phone, status, expiry, by/at | Accept only by the user with that verified phone |
| SubscriptionDraft | member, cook, start date, status (Proposed, Confirmed, Expired, Used) | Confirmed only by the member |
| Subscription | ID, member, cook, status (Active, Lapsed, Ended), first paid flag, created/ended | One member per subscription |
| SubscriptionPeriod | subscription, start, end, working days count, price per meal, price version reference, period price, status | No two Active periods of a member overlap in dates (6.2 (3)) |
| RenewalWindow | subscription, period, opened on, closes on, outcome | One per (subscription, next period) |
| SettlementRecord | ID, group, leaving member, payer, exit figures (from M09), status, confirmations by/at | Status moves only Open -> ConfirmedBy... -> Settled; never Settled without two confirmations |
| CheckoutRecord | basket ID, initiator, items, outcome, created | Unique basket ID (idempotency) |

### 6.2 Invariants the database must enforce
Matches architecture 8.2 where it applies to M06.
1. A subscription belongs to exactly one member; a member to one Active group at a time.
2. A checkout's reservations, subscriptions and wallet check commit together or not at all (one transaction).
3. No overlap of Active periods for one member (exclusion on member and date range).
4. A basket ID is unique per initiator scope.
5. A settlement record cannot be Settled without both confirmations.
6. Period and price snapshot values are immutable after creation.
7. At most one current payer arrangement per group.

### 6.3 Events published
| Event | When | Main consumers | Note |
|---|---|---|---|
| `SubscriptionActivated` | Checkout commits | M14, M13, M15 | In module-breakdown section 5. Payload: member user reference, subscription ID, period ID, cook, `periodKind` (Paid or Trial), `activationBusinessDate`, first-paid flag (audit item 23; M14 7.5). M14 qualifies a referral only on `periodKind` = Paid |
| `SubscriptionChanged` | Cook change, renewal | M13, M15 | Same. Payload: subscription ID, member, kind (CookChanged, Renewed), old and new cook where relevant |
| `MemberLeft` | A member leaves | M13, M14, M15 | Same. Payload: member user reference, subscription ID, group, settlement record reference. M14 uses it to lapse a pending referral (M14 4.3.5); M13 notifies the payer (audit item 23) |
| `SubscriptionEnded` | Lapsed or ended | M14, M13, M15 | Same. Payload: member user reference, subscription ID, reason (Lapsed, EndedByCustomer, EndedByOps, Exit) |
| `GroupCreated` | Group created | M13, M15 | Same |
| `MemberInvited` | Invitation sent | M13 | **New**, Proposed (M06-P18) |
| `GroupChanged` | Payer or address changed | M13, M15 | **New**, Proposed |
| `RenewalWindowOpened` | 4.7.2 | M13, M15 | **New**, Proposed |
| `LowBalanceWarning` | 4.6.3 | M13, M15 | **New**, Proposed. Payload: member, payer reference (if any), `shortfallPaise`, `forDate`. Published by M06 only |
| `SettlementStatusChanged` | 4.8.5 | M13, M15 | **New**, Proposed |

Events carry references only. No consumer's state changes because of an event (DEC-050).

### 6.4 Rules owned by M06
Keys are provisional. Values are Pending; none is set here. Added to M01's catalogue (spec 4.1.9) on approval; `renewal.window_working_days` is already there.

| Key | Type | Initial value | Value status | Source |
|---|---|---|---|---|
| `renewal.window_working_days` | count | none | Pending | DEC-056, G-32, Q30 |
| `order.hold_start_time` | time of day | none | Pending | **New**, DEC-051, G-29 |
| `wallet.low_balance_warning_time` | time of day | none | Pending | **New**, DEC-052, G-29 |
| `group.visibility` | structured policy: per viewer kind (Member, Payer, Payer-and-member), the list of data fields visible | none | Pending | **New**, G-30, ownership rule O14, audit item 22. **Owner M06**: M06 defines the key and type; M02 only reads it through its registered policies (M02 4.5.5). The 4.10 table (M06-P9) is the Proposed content, not a value |

`launchCritical`: all four. Until `group.visibility` is set, M02 default-denies one customer reading another's data (M02 4.5.5) and `GetGroupView` returns the viewer's own part and the group name only. Technical settings (draft and invitation expiry, hold-step retry delay, page sizes) are deployment configuration (M01-P8).

## 7. Interfaces

### 7.1 Provided (called by other modules)
| Operation | Signature (conceptual) | Called by | Status |
|---|---|---|---|
| `CreateGroup` | `CreateGroup(creator, name, payerArrangement, defaultAddress, key)` | Customer app | In breakdown |
| `Subscribe` | `Subscribe(checkout, key)` -> Activated, PaymentRequired(shortfalls), Failed(dates) | Customer app | In breakdown; basket form (M06-P3) |
| `ChangeCook` | `ChangeCook(subscriptionRef, newCook, key)` | Customer app | In breakdown |
| `LeaveGroup` | `LeaveGroup(member, refundChoice, key)` | Customer app | In breakdown |
| `GetGroupView` | `GetGroupView(group, viewer)` | Customer app, Ops (M15) | In breakdown |
| `GetSubscription` | `GetSubscription(subscriptionRef)` -> `{subscriptionRef, member, cook, status (Active, Lapsed, Ended), currentPeriod {periodId, start, end, status}}`; error `SubscriptionNotFound` (permanent). Read-only, no key | M07 (M07 4.1.8, 7.2 adopt this); M15 (read) | **New**, Proposed (M06-P12, audit item 15). `currentPeriod` is the Active period, else the latest period |
| `FindActiveSubscription` | `FindActiveSubscription(member, date)` -> `subscriptionRef` or `none`. Read-only, no key; no error for "none" | M07; M15 (read) | **New**, Proposed (audit item 15). A subscription is returned when its status is Active and `date` lies in an Active period; M06-P5 makes this unique |
| `RenewSubscription`, `EndSubscription`, `InviteMember`, `AcceptInvitation`, `SetPayerArrangement`, `SetDefaultAddress`, `SetMemberAddress`, `ConfirmDraft`, `RecalculateSettlement`, `ConfirmSettlement` | use cases | Customer app, Ops | **New**, Proposed (screens) |
| Jobs | `m06.order-hold`, `m06.low-balance-warning`, `m06.renewal-windows`, `m06.end-lapsed` | M01 `Jobs` | **New**, Proposed (M06-P2, 4.7) |

Active subscriptions for a date are **not** requested from M06 by M05 or M08: M05 already holds them as reservations (module-breakdown 3).

### 7.2 Called by M06
| Module | Operations |
|---|---|
| M05 (7.1.1) | `ReserveBatch(requests[], key)`; `Reserve(cook, dates[], subscriptionRef, snapshot, key, kind, expiresOn?)`; `Release(subscriptionRef, fromDate, reason, key)`; `ConfirmReservations(subscriptionRef, dates[], snapshot, key)`; `UpdateSnapshot(subscriptionRef, fromDate, patch, key)`; `ListOrdersByState(date, state, page)`; `GetGenerationStatus(date)`; `ListExpectedMeals(date, page)`; `TransitionOrder(order, event, payload, actor, occurredAt, key, expectedState?)`; `GetOrder(orderRef)` |
| M09 (7.1.1) | `GetBalance(account)` (plain read, `forUpdate` not used, 4.4.3); `AllocatePayment(payer, allocations[{member, amountPaise}], key)` (manual allocation use case); `StartPayment(payer, amountPaise, allocationPlan?, purpose, key)`; `CheckCoverage(items[{member, amountPaise, forDate}])`; `PlaceHold(orderRef, member, cook, amountPaise, serviceDate, key)`; `ComputeExitAmount(member, subscriptionRef, asOf)`; `Refund(request, key)` |
| M04 | `GetPrice(cook, onDate)`, `GetMenu(cook, date)` |
| M02 | `GetProfile`, `GetAddresses`, `GetDietPreferences` |
| M14 | `CheckTrialEligibility(user, key, mode)`, mode Preview or Claim (module-breakdown 1.1, DEC-050 rule 4; DEC-061: Claim inside checkout, 4.11.1) |
| M01 | `ConfigService`, `CalendarService`, `Clock`, `AuditService`, `EventPublisher`, `Idempotency`, `Jobs`, `Translations`, auth ports (see X-NEW-4: M01 is absent from M06's list in module-breakdown 1.1 though M06 needs it) |
M06 does **not** call M03, M07, M08, M11, M12 or M13.

### 7.3 Screens (customer app)
Group: create, invite, payer arrangement, default address, member list, group view. Subscription: choose cook and start date, price, checkout, funds shortfall and pay, my subscription, change cook, renewal, leave, settlement status. Ops (through M15): groups and subscriptions lookup, override with reason. All in English and Hindi. Layouts belong to a later plan.

### 7.4 External adapters
None. The payment provider is behind M09.

## 8. Non-functional requirements

Targets are **Proposed** (architecture 12). Sizing basis: **assumes** 50 cooks and 2,000 subscribers, pending client validation (DEC-001).

| Attribute | Target (Proposed) | Requirement |
|---|---|---|
| Checkout latency | Individual checkout under 1 second at the 95th percentile; a group of 6 under 3 seconds | architecture 12 |
| Atomicity | A failed checkout leaves no reservation, subscription or posting | architecture 9.1, P1 |
| Hold step | About 2,000 holds in under 5 minutes; re-runnable | architecture 12, A8 |
| Warning | Sent before the cutoff on every working day | DEC-052 |
| Privacy | Group data returned only per 4.10 | NFR-04, G-30 |
| Audit | Group, payer, checkout, change, exit and settlement actions audited in the same transaction | NFR-03 |
| Language | Every M06 screen and error in English and Hindi | NFR-07 |
| Independence from provider outage | Checkout and the hold step make no external call | architecture 10 |

## 9. Open gaps

| ID | Gap | Effect on this spec |
|---|---|---|
| G-23 | Payer leaves group or platform | M06-P8 provisional block |
| G-25 | Wallet semantics | Decided for design by DEC-051..053; client to confirm (Q23) |
| G-30 | Group privacy | Defaults in 4.10 are Proposed; rule `group.visibility` (6.4) Pending |
| G-32 | Renewal window length, first claim, new price timing | Assumed by DEC-056; N Pending (Q30) |
| G-05 | Common versus individual address | DEC-022 assumed; who may set the default is open (Q10) |
| G-03 | Is Dabba liable for member-to-member settlement | Assumed not (DEC-021, Q9) |
| G-14 | Trial identity, length, reward | Trial provisional (4.11) |
| G-37 | Holiday change after pricing | No automatic effect (4.3.6) |
| G-29 | Daily timeline | Job times are rules (6.4) |
| R-02, R-03 | Money held for others; prepaid regulation | 4.2.6; payer clearing is M09's |
| Q7 | Confirm group model and launch scope | Assumed in scope (DEC-048) |
| **NEW-M06-1** | Who may submit a basket on behalf of other members; whether a payer may subscribe a member | M06-P3 requires member consent |
| **NEW-M06-2** | Who confirms settlement, and whether Dabba must hold or mediate | M06-P7 requires both confirmations |
| **NEW-M06-3** | When the renewal window closes, and how new customers get next-period slots in time | M06-P11 closes at period end; new customers can then book next-period slots only for the last working day and after (tight); client |
| **NEW-M06-4** | Free trial shape and cook payment (with NEW-M09-4) | M06-P13 refuses trial |
| **NEW-M06-5** | Customer cancelling mid-period for an individual, and refund | `EndSubscription` follows 4.8; client |
| **NEW-M06-6** | Period beyond covered-through refused | M06-P14; Ops must keep the holiday list ahead (R-14) |
| **NEW-M06-7** | Maximum group size, and members per user | Not limited; technical limit possible |
| X-04 | [BKL] S-05 scope and estimate | Rewritten in section 11; re-estimate after Approval |
| X-NEW-4 | M01 missing from M06's call list | See section 11 notes |
| X-10 | [BKL] estimates low | Re-estimate |
| Q9, Q10, Q23, Q30 | Open | |

## 10. Acceptance criteria

Each is testable. "Fixed clock" means the test supplies `Clock`. Tests run against a real PostgreSQL; M04, M02, M14 are stubs; M05 and M09 are the real modules in integration tests.

| ID | Criterion | Covers |
|---|---|---|
| AC-01 | **Atomic checkout.** A checkout whose reservation fails for any date leaves no subscription, no reservation in any cook, and an unchanged wallet; a checkout that fails after the reservation (forced error) rolls back the reservation too | 4.4.3, 6.2 (2) |
| AC-02 | **Concurrency.** Two individual checkouts for the last slot of a date: exactly one is Activated, the other Failed(Full) with no residue | 4.4.6 |
| AC-03 | **Group atomicity.** A basket of 6 members on 6 cooks where one cook's date is full: nothing is reserved for any member; with all dates free all 6 subscriptions and their reservations commit together | 4.4.3, P1 |
| AC-04 | A member whose wallet is below the period price makes the whole basket return PaymentRequired with that member's shortfall; nothing reserved; after allocation of exactly the shortfall the repeat succeeds | 4.4.5, M06-P6 |
| AC-05 | Checkout writes no posting: the ledger line count is unchanged by a successful checkout | 4.4.4, M06-P6 |
| AC-06 | The same basket ID repeated returns the stored result; the same ID with different content is a conflict | 4.4.1 |
| AC-07 | A basket item for a member other than the initiator is refused without that member's confirmed draft, accepted with it | M06-P3 |
| AC-08 | Period arithmetic: a start on the 17th of a month with one holiday and weekends gives the exact list of working days from `CalendarService`; the period price equals price x that count in paise; a start on the last working day gives one day | 4.3.2, 4.3.3, M06-P4, DEC-024 |
| AC-09 | A second subscription for a member overlapping dates of an Active period is rejected, also when the application check is bypassed | M06-P5, 6.2 (3) |
| AC-10 | A period extending beyond `coveredThrough` is refused with a clear message and an Ops alert; a period inside is accepted | M06-P14 |
| AC-11 | After M04 changes the cook's price, an existing period, its reservations and its orders keep the old price; the renewal uses the new price | 4.3.4, DEC-012 |
| AC-12 | A holiday added after checkout for a date inside a period changes neither the period price nor the reservations; M05 generation skips the date | 4.3.6, G-37 |
| AC-13 | `ChangeCook`: dates with an order stay with the old cook; remaining dates move to the new cook atomically; if the new cook is full on any date nothing changes; the wallet is unchanged; a shortfall at the new price produces a warning and no block | 4.5, M06-P10 |
| AC-14 | **Hold step.** Over a day with orders for funded wallets, one unfunded wallet and one order skipped between generation and hold: funded orders become Scheduled with a Placed hold; the unfunded becomes NotScheduled with `HoldFailed` published and its slot still reserved; the skipped order stays Skipped and no money is held | 4.6.1, DEC-051, DEC-052 |
| AC-15 | The hold step run twice for one date places no second hold and makes no second transition; a crash between `PlaceHold` and `TransitionOrder` is repaired by the re-run | 4.6.1 (4), M09 AC-12 |
| AC-16 | If generation is not Completed the hold step re-enqueues and, past the prep-summary time, `JobRunLate` is published; no hold is placed on an order that does not exist | 4.6.1 (2) |
| AC-17 | **Warning.** For a date with expected meals, `LowBalanceWarning` is published for exactly the members whose available balance is below their expected hold, once per member and date, before the cutoff instant; a warning time at or after the cutoff fails the job | 4.6.3, 4.6.4 |
| AC-18 | Renewal window: on the opening date Tentative reservations exist for each subscription; a new customer cannot take those slots; `RenewSubscription` confirms them at the new price and creates the next period; at the window close unconfirmed slots return to the pool and the subscription lapses at period end | 4.7 |
| AC-19 | `renewal.window_working_days`, `order.hold_start_time`, `wallet.low_balance_warning_time` NotSet: the corresponding job does not run and the launch-readiness report lists the rule | 4.6.5, 4.7.1, M01 5.10 |
| AC-20 | **Member exit.** In a group of three, one member leaves: only that subscription ends; the other two are unchanged; dates with generated orders are still delivered; the exit figures are stored; `MemberLeft` is published; the payer sees the settlement record as Open | 4.8, DEC-021 |
| AC-21 | Settlement status never becomes Settled with fewer than two confirmations, including by direct database write; NotApplicable when each member paid for themself | M06-P7, 6.2 (5) |
| AC-22 | A refund choice Source on exit creates an M09 refund request limited as in M09 AC-19; choice Wallet creates none | 4.8.4 |
| AC-23 | A payer of a SinglePayer group with active member subscriptions cannot leave or remove the arrangement; after changing to EachMemberPays it can | M06-P8 |
| AC-24 | A payer arrangement change applies only to later payments; past allocations and balances are unchanged | 4.2.4 |
| AC-25 | `GetGroupView` returns to each of member, payer-not-member and unrelated user only the data in 4.10; an unrelated user gets nothing | 4.10, M06-P9 |
| AC-26 | A trial item in `Subscribe` is refused with `TrialNotAvailable`; the eligibility check is called when requested | 4.11, M06-P13 |
| AC-27 | A user accepts an invitation only from the invited phone; accepting moves membership, keeps wallet and subscriptions, and closes the empty group of one | M06-P1, M06-P17 |
| AC-28 | A customer changes the group default address: reservations without an order get the new address through `UpdateSnapshot`; a member with an override keeps it; generated orders are unchanged | 4.1.5 |
| AC-29 | The module-boundary check fails the build if M06 calls M03, M07 or M08, or if M05 calls M06 (M01 AC-22); M06 writes no ledger table | 7.2, DEC-050 |
| AC-30 | Every M06 screen string renders in English and Hindi; money as INR with Indian digit grouping | NFR-07 |
| AC-31 | Audit entries exist in the same transaction for checkout, cook change, renewal, exit and settlement confirmation; a forced audit failure rolls the change back | 4.13, NFR-03 |
| AC-32 | **No wallet lock (audit item 29).** Checkout calls `M09.GetBalance` without `forUpdate` (a recording M09 double shows no locked read). Two parallel checkouts by one member with a wallet covering only one period both pass the funds check; at the hold step the first `PlaceHold` is Placed and the second gives `InsufficientFunds`, its order becomes NotScheduled, its slot stays reserved and no balance is negative | 4.4.3 (3), 4.6.1 |
| AC-33 | **Provider call shapes.** The M05 and M09 calls made by checkout, cook change, renewal, hold step, warning and exit use exactly the operation names and parameters in 7.2 (contract test against the M05 7.1.1 and M09 7.1.1 doubles); `PlaceHold` carries `amountPaise` equal to the order's price snapshot and `serviceDate` D | 7.2, 4.6.1 |
| AC-34 | **Error classes.** A transient `Busy` from M05 or M09 inside checkout is retried with the same key and leaves no duplicate; a permanent `AllocationExceedsUnallocated` or `RefundAboveLimit` is shown with its reason and leaves nothing changed; in the hold step a permanent code on one order leaves it PendingHold, is logged for Ops and does not stop the run | 4.14, 4.6.1 |
| AC-35 | **Event payloads.** `SubscriptionActivated` carries member, subscription ID, period ID, `periodKind` and `activationBusinessDate` (the business date of the commit instant); `MemberLeft` has consumers M13, M14, M15 and carries member, subscription ID, group and settlement reference; `LowBalanceWarning` carries member, payer reference, `shortfallPaise`, `forDate` | 6.3, 4.4.5 |
| AC-36 | **Lookups for M07.** `GetSubscription` returns member, cook, status and current period for a known reference and `SubscriptionNotFound` for an unknown one; `FindActiveSubscription(member, date)` returns the reference for a date inside an Active period and `none` for a date outside or after the subscription ended | 7.1 |
| AC-37 | **`group.visibility`.** The key exists in M06's rule list with owner M06 and value Pending; while NotSet, `GetGroupView` returns only the viewer's own part and the group name and the launch-readiness report lists the rule; M06 never reads another customer's profile through any other path | 6.4, M02 4.5.5 |

## 11. Traceability

| Source or requirement | Spec section | Acceptance |
|---|---|---|
| FR-07, FR-08, DEC-019, DEC-048 | 4.1 | AC-27, AC-28 |
| FR-09, DEC-020 | 4.2 | AC-04, AC-24 |
| FR-02, DEC-024, [BKL] S-04 | 4.3, 4.4 | AC-08..AC-12 |
| Architecture 9.1, P1, DEC-016 | 4.4 | AC-01..AC-07 |
| DEC-023 | 4.5 | AC-13 |
| DEC-051, DEC-052 | 4.6 | AC-14..AC-17 |
| DEC-056, G-32 | 4.7 | AC-18, AC-19 |
| FR-10, BR-15, DEC-021, DEC-053 | 4.8 | AC-20..AC-22 |
| G-23 | 4.9 | AC-23 |
| G-30, UR-C2 | 4.10 | AC-25 |
| DEC-043, BR-11 | 4.11 | AC-26 |
| DEC-050 | 7.2 | AC-29 |
| Audit items 15, 22, 23, 28, 29; DEC-061, DEC-063 (not used by M06) | 4.4.3, 4.6, 4.11, 6.3, 6.4, 7.1, 7.2, 4.14 | AC-32..AC-37 |
| NFR-03, NFR-07 | 4.13, 8 | AC-30, AC-31 |

### 11.1 [BKL] S-04 and S-05, rewritten (X-04)
No hour estimate is given; re-estimate after Approval (X-10, R-09). The original rows: S-04 "Subscription plans and checkout: monthly plan, advance payment, confirmation" (12 hrs, depends on P-03, S-03); S-05 "Shared subscription: flatmates or family share one subscription with members" (8 hrs, depends on S-04).

**S-04 rewritten, "Subscription, period and checkout".** Calendar-month period with proration by working days and price snapshot; checkout basket in one transaction across M05 (reserve, all dates, all members), M09 (funds check, shortfall result) and the subscription; payment-required and failure results; idempotent basket; cook change; renewal window with tentative reservations and renewal; subscription end and lapse; the hold step and low-balance warning jobs; customer subscription screens. Depends on M05, M09, M04, M02 specs and the M09 payment flow.

**S-05 rewritten, "Groups, members and payer".** Group of one for individuals; group creation; invitation by verified phone and acceptance; member confirmation of own cook; payer arrangement and per-member allocation plan; common default address with override and snapshot update; member exit with exit amount, payer notification and settlement status; payer-leaving block; group view with visibility rules. Replaces "share one subscription" (a group is a container of independent member subscriptions, DEC-019).

### 11.2 Notes for the registers (not edited here)
- **X-NEW-4.** module-breakdown 1.1 omits M01 from the call lists of M06, M08 and M11 although each needs `CalendarService`, `ConfigService` or `Clock` and M01 spec 7.1 says all modules call M01. Treated as an omission, not a rule.
- **Design note, not a contradiction.** The hold at order generation needed an orchestrator (M06-P2, M05-P6). If the FDE rejects hosting it in M06, M07 or M08 are the only other modules that call both M05 and M09.
- [BKL] coverage: S-04 (4.3, 4.4, 4.7), S-05 (4.1, 4.2, 4.8). Not in [BKL]: renewal, exit and settlement, the hold step and warning, visibility, draft and consent (X-10).

### 11.3 Changes after cross-spec audit (2026-12-17, Phase 2 provider alignment)
All additions are Proposed (M06-P19 and the items below); nothing is client-validated.
- **Item 15:** `GetSubscription(subscriptionRef)` and `FindActiveSubscription(member, date)` signatures, results and errors stated in 7.1 for M07 to adopt.
- **Item 22:** `group.visibility` added to M06's rules (6.4, M06-P16), type structured policy, value Pending, owner M06, read by M02.
- **Item 23:** `SubscriptionActivated` payload gains `periodKind` and `activationBusinessDate`; `MemberLeft` consumers now M13, M14, M15; other payloads stated (6.3).
- **Item 28:** `trial.length_days` is working days (M14-P6); "days or meals" removed (4.11.2, 4.12).
- **Item 29:** checkout uses a plain `GetBalance` read, no lock; M09 does offer `forUpdate` (M09-P23) but it does not earmark funds, so M06 does not use it; the binding guard is `PlaceHold` (4.4.3, 4.6.1; AC-32). The old "locked read" wording is gone.
- **M05 and M09 alignment:** exact names, parameters, results and error classes in 4.4.3, 4.6, 4.7, 4.8, 4.14 and 7.2. Name `LowBalanceWarning` kept. DEC-061 kept in 4.11.1. M06 uses neither `CreditSkip` nor `PostCostAbsorbed` (DEC-063 is M07's).
- **Notes for others:** M13's producer table lists `LowBalanceWarning` under M09; the producer is M06 (M09 6.3 says so). M07 7.2 says it needs `GetGroupView` from M06, while M07 4.1.8 and its dependency line use `GetSubscription` and `FindActiveSubscription`.

## 12. Approval

| Item | State |
|---|---|
| FDE review | **Pending. Stop here for review** |
| M06-P1..P19 | Proposed; to be approved, changed or rejected by the FDE |
| New operations (7.1) and jobs | Proposed; update module-breakdown section 3 on approval (M06 scope now includes the hold step and warning) |
| New events `MemberInvited`, `GroupChanged`, `RenewalWindowOpened`, `LowBalanceWarning`, `SettlementStatusChanged` | Proposed; add to module-breakdown section 5 |
| New rules `order.hold_start_time`, `wallet.low_balance_warning_time`, `group.visibility` | Proposed; add to M01 catalogue (4.1.9) |
| New gaps NEW-M06-1..7; conflict X-NEW-4 | To be added to the registers (provisional IDs) |
| Client validation | Not started. Every flagged item above is unvalidated |
| After approval | Update `docs/05-traceability/matrix.md`; record decisions; update module-breakdown M06 scope; then wave 3 (M07, M08, M11, M12, M14) |
