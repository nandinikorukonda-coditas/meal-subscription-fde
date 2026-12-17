# Module Spec: M05 Capacity and Meal Allocation

Status: **Draft** (written 2026-12-17, awaiting FDE review). Not Approved. Not client-validated. No application code may be written from this spec until it is Approved (CLAUDE.md rule 4).
Depends on: M04, M03, M01 (DEC-050). M05 calls M04 (menu; pushes availability summary), M03 (`IsCookAvailable`; `GetCook` full subset for the kitchen pickup point, M05-P22) and M01. M05 **never** calls M06, M07, M08, M09, M11, M12, M13, M14 or M15. M06, M07, M08, M11, M12 and M15 call M05; M13 reads `ListUpcomingMealRecipients` (a new read edge, **FDE-Default, DEC-062 (X-19 ruled): assumes this, pending client validation**; audit item 10, 21). M15 overrides go through `TransitionOrder` only.
Roles: Cook (sets capacity, reads prep summary, marks ready), Ops (reads capacity and orders; override through M15), Customer and Group member (indirectly, through M06 and M07), engineers (job monitoring).
Sources: [CALL] 00:01:51, 00:02:04, 00:02:14; [REF] 2.3, 9.5, Gaps 6, 13; [BKL] C-04, C-05, C-06, O-01, O-03, O-05, O-07. Registers in `docs/02-registers/`. Parent documents: `module-breakdown.md` section 3 (M05) and sections 4, 4.1, 5, 6, 7; `architecture.md` (P1, P3, P4, 9.1, 9.2, 8.2); M01 spec (`M01-platform-foundation.md`); M09 spec (`M09-payments-finance.md`).

## 0. How to read this spec

### 0.1 Flagging convention
Every User-Decision or FDE-Default this spec relies on is written "**assumes X, pending client validation (DEC-nnn)**". Nothing in the decision log is client-validated.

### 0.2 Status labels used inside this spec
| Label | Meaning here |
|---|---|
| (DEC-nnn) with the flag | Taken from the decision log, status as shown in section 3 |
| **Proposed (M05-Pn)** | A design choice made in this spec that no source or decision states. It is **not** a decision. It becomes one only when the FDE approves this spec. Listed in section 3.2 |
| Pending | Needs a client or FDE answer. Behaviour is made configurable or provisional |

### 0.3 What this spec does not contain
No code, no table definitions, no API contracts, no screen layouts, no product names.

### 0.4 Terms
"Reservation" is one slot held for one subscription on one cook's date. "Exception" is a skip, pause or cook-unavailable mark on a reservation. "Order" is the daily order generated from a reservation. "Service date" is the business date of the meal.

## 1. Purpose and responsibility

M05 guarantees that a cook is never given more meals than their capacity, and turns reservations into each day's orders. It does five things:

1. **Capacity.** Default capacity per cook (maximum meals per day) with per-date overrides (DEC-015, FR-12).
2. **Atomic reservation.** Reserve every working day of a period in one transaction, all or nothing, never above capacity, even under simultaneous requests (P1, BR-05, FR-17, NFR-02).
3. **Reservation lifecycle.** Release, exceptions (skip, pause, cook unavailable), address changes, tentative reservations for renewal, replacement slots (DEC-054, DEC-055, DEC-056).
4. **Daily order generation** as a re-runnable job through M01 `Jobs` (P4, FR-16), carrying the snapshot each reservation holds.
5. **Order state machine** (P3) with immutable order events, the cook's prep summary and "mark ready" (UR-K1), and the availability summary pushed to M04.

**In scope:** everything above; the cook screens for capacity, tomorrow's orders and mark ready (screen ownership O9).

**Not here:**
- Money in any form (M09). M05 stores the price snapshot but never charges or holds.
- The skip request, cutoff checks and sick-day exception (M07); the subscription, period and price (M06, M04).
- Delivery tasks, routes, proof (M08); replacement search and offers (M11).
- Cook leave records and approval (M03). M05 only asks `IsCookAvailable`.
- **Requesting the wallet hold for an order.** M05 cannot call M09 (DEC-050). The hold step is done by an orchestrating job in M06 (M05-P6, M06-P2); see 4.7.

## 2. Requirements covered

| ID | Requirement | Source | Status | How M05 covers it |
|---|---|---|---|---|
| FR-12 | Cook sets daily capacity with date override | [CALL] 00:01:51; [BKL] C-04 | Confirmed-Client | 4.1 |
| FR-17 | Capacity-aware allocation, never exceed | [CALL] 00:01:51; [BKL] O-03 | Confirmed-Client | 4.2 |
| BR-05 | Never assign beyond capacity | [CALL] 00:01:51 | Confirmed-Client | 4.2, 6.2 |
| NFR-02 | Concurrency-safe capacity booking | [REF] 2.3 | Proposed | 4.2, AC-01..AC-06 |
| FR-16 | Daily order generation from subscriptions, skips, pauses, holidays | [REF] 9.5; [BKL] O-01 | Proposed | 4.6 |
| BR-16 | Delivery days Mon-Fri minus public holidays | DEC-018 | User-Decision | 4.2, 4.6 via `CalendarService` |
| BR-06 | Lunch guaranteed every working day (with M11) | [CALL] 00:02:04 | Confirmed-Client | 4.3.5, 4.8 (`Reassigning`) |
| FR-14 (flow part) | Cook unavailable or leave | [CALL] 00:02:14 | Confirmed-Client (need) | 4.3.4, 4.5 |
| UR-K1 (prep summary, ready) | Cook sees tomorrow's meals with allergy notes, marks ready | [BKL] C-05, C-06 | see register | 4.9, 4.10 |
| OR-04 (orders part) | Daily meal and delivery cycle | [REF] 9.5 | Proposed | 4.6, 4.8 |
| FR-30 (supporting) | Meal status | [BKL] S-10 | Proposed | Order states (4.8) are what M08 shows |
| NFR-05 (supporting) | 2,000 orders a day; morning peak | CALL 00:04:33; DEC-001 | User-Decision | Section 8 |

Project success criterion S1 ("no cook is ever allocated more meals than their capacity, including under simultaneous bookings", `project-specification.md` section 13) is covered by AC-01..AC-07. [BKL] O-07 edge-case tests are covered by section 10.

## 3. Decisions relied on

### 3.1 Decision-log items
| DEC | Decision (short) | Status | Flag | Used in |
|---|---|---|---|---|
| DEC-001 | 50 cooks, 2,000 subscribers | User-Decision | **assumes** this scale, pending client validation | Section 8 |
| DEC-008 | Cook reports unavailability or books leave in advance | User-Decision | **assumes** this, pending client validation | 4.3.4 (through M03, M11) |
| DEC-009 | Customer picks the cook; ranking only orders the list | User-Decision | **assumes** this, pending client validation | No allocation by ranking (4.2) |
| DEC-010 | Ops pauses or deactivates cooks manually | User-Decision | **assumes** this, pending client validation | `IsCookAvailable` returns false for a deactivated cook (4.3.4) |
| DEC-011 | One fixed menu per day | User-Decision | **assumes** this, pending client validation | 4.6.3 (order carries the day's menu reference) |
| DEC-012 | Price changes apply to future periods only | User-Decision | **assumes** this, pending client validation | Price is a snapshot (4.4.2) |
| DEC-015 | Capacity = max meals per day plus per-date override | User-Decision | **assumes** this, pending client validation | 4.1 |
| DEC-016 | Slots reserved at subscription for the whole period | User-Decision | **assumes** this, pending client validation | 4.2 |
| DEC-017 | No replacement available: refund the meal plus compensation | User-Decision | **assumes** this, pending client validation | 4.8 (Cancelled with reason) |
| DEC-018 | Working days Mon-Fri minus public holidays | User-Decision | **assumes** this, pending client validation | 4.2.2, 4.6 |
| DEC-025 | Cutoff: configurable, default previous working day 18:00 | FDE-Default | **assumes** this, pending client validation | 4.2.4 (booking freeze), 4.6.2 (generation guard) |
| DEC-026 | Sick-day exception at Ops discretion | FDE-Default | **assumes** this, pending client validation | 4.5.3 (skip after generation) |
| DEC-027 | Skipped meal credited to wallet, no period extension | FDE-Default | **assumes** this as reinterpreted by DEC-051, pending client validation | 4.5 (no extension) |
| DEC-029 | Multi-pickup routes; Ops assigns riders manually | FDE-Default | **assumes** this, pending client validation | Order carries consolidation key (4.4.2) |
| DEC-040 | Replacement: auto-search, accept or decline in time, then Ops | FDE-Default | **assumes** this, pending client validation | 4.3.5, 4.8 |
| DEC-047 | Rules are versioned, effective-dated, audited runtime configuration | FDE-Default | **assumes** this, pending client validation | 6.4 |
| DEC-050 | Dependency rules; M05 is a lower layer; events never create a dependency | User-Decision | **assumes** these rules, pending client validation | Throughout; 4.7, 7.2 |
| DEC-051 | Wallet: hold at order generation, convert on delivery, release if skipped in time, Dabba or rider fault, or replaced | User-Decision | **assumes** this, pending client validation (Q23) | Order states PendingHold, Scheduled (4.7, 4.8) |
| DEC-052 | Low balance: warn; if still short at generation the meal is not scheduled; slot stays reserved; no negative balance | User-Decision | **assumes** this, pending client validation (Q23) | State NotScheduled (4.8) |
| DEC-054 | A cook cannot lower capacity below the reserved count; planned leave needs notice; leave on reserved dates opens replacement cases | FDE-Default | **assumes** this, pending client validation | 4.1.4, 4.3.4 |
| DEC-055 | Slots of a skipped or paused date stay held, not resold, usable by replacement that date; released when a subscription ends or a member leaves | FDE-Default | **assumes** this, pending client validation | 4.3, 4.4 |
| DEC-056 | Manual renewal; renewal window; existing subscribers have first claim | FDE-Default | **assumes** this, pending client validation | Tentative reservations (4.3.6) |

### 3.2 Decisions made inside this spec (Proposed, for the FDE to approve or change)
These have no source. None is in the decision log.

| ID | Proposal | Reason |
|---|---|---|
| M05-P1 | A capacity row per cook per date is created the first time it is needed, with the cook's current default as its maximum. A change of default is applied to existing future rows that have no override, in one transaction, and is refused if any of them would fall below its reserved count | P1 needs a stored maximum for the database constraint; DEC-054 |
| M05-P2 | `ReserveBatch(requests[], key)` reserves several cooks and dates in one transaction, taking row locks in (cook, date) order, so that a group checkout cannot deadlock. `Reserve` is a batch of one | Architecture P1 "a group is created whole or not at all"; deadlock safety is not stated in any source |
| M05-P3 | Reservation kinds: **Firm** (subscription), **Tentative** (renewal window, with an expiry date, converts to Firm or expires), **Replacement** (single date, for a replacement case) | DEC-056 "first claim" and DEC-055 replacement use need distinct handling |
| M05-P4 | `Reserve` refuses a date whose cutoff has passed ("too late"), a non-working day, and a date on which `M03.IsCookAvailable` is false | Order freeze equals cutoff (DEC-057); BR-06 guarantee; otherwise a customer could pay for a day nobody will cook |
| M05-P5 | Order states: architecture P3 list plus **PendingHold** and **NotScheduled**; `Paused` and `Reassigned` are not states. A pause or sick-day skip arriving after generation is state `Skipped` with a kind; a reassigned order is returned to `PendingHold` with the new cook and price | DEC-051, DEC-052 need the two states; DEC-051 says an in-time skip creates no order |
| M05-P6 | **Hold orchestration is outside M05.** M05 generates orders in `PendingHold` and exposes lists and transitions; a job hosted by M06 requests the wallet hold from M09 and then moves each order to `Scheduled` or `NotScheduled` (M06-P2). M05 learns the result only through `TransitionOrder` | M05 may not call M09; M09 may not call M05; events cannot cause state changes (DEC-050) |
| M05-P7 | `GenerateOrders(date)` refuses to run before the cutoff instant of that date, and refuses if the cutoff rule is NotSet | Orders generated before the cutoff would create holds that a legitimate skip must undo |
| M05-P8 | Capacity accounting adds two counters per row: **excepted** (held slots whose date is skipped or paused) and **replacement used**. Invariants: reserved <= maximum; reserved minus excepted plus replacement used <= maximum | DEC-055 lets replacement use a held-but-skipped slot without selling it to a new subscriber |
| M05-P9 | The availability summary is pushed to M04 by a job that drains a "changed cooks" set written in the same transaction as the change, not inline in the reservation transaction | An M04 failure must never roll back a reservation; push is eventual |
| M05-P10 | Reservations are identified to callers by (subscriptionRef, date), not by internal ID, in `MarkDateException`, `ClearDateException`, `SetDateAddress`, `UpdateSnapshot`, `Release` | M07 and M06 hold only the subscription reference; one reservation per (subscription, date) |
| M05-P11 | Extra operations beyond module-breakdown section 3 are listed in the table in 7.1 (all marked New or Changed there): `ReserveBatch`, `ConfirmReservations`, `ClearDateException`, `UpdateSnapshot`, `GetReservation`, `ListReservations`, `MoveMeal`, `ListOrders` (and its aliases), `GetOrderEventHistory`, `ListExpectedMeals`, `ListUpcomingMealRecipients`, `GetGenerationStatus`, `GetPrepSummary`, `GetCookOrders` | Needed for renewal, address change, resume, the hold job, the low-balance warning, replacement, delivery hand-over, complaint evidence and cook screens |
| M05-P12 | A cook is shown a **provisional** prep summary until the hold step for the date is complete; orders in `PendingHold` are counted separately and not as meals to cook | DEC-052: no cook purchase for a meal that is not scheduled |
| M05-P13 | A reservation made after the generation run of its date is impossible (freeze, M05-P4), so a re-run of generation produces the same orders | P4 idempotency |
| M05-P14 | `OrderFlagged(order, flag)` event, first flag `MenuMissing` (the cook has no menu for a date with orders) | OR-02 asks for alerts before the customer calls; no existing event fits |
| M05-P15 | A terminal order state is never overwritten; a later conflicting command is rejected with the recorded state (DEC-032 principle extended to all callers) | Single rule for rider sync, Ops override and M11 |
| M05-P16 | `Release` never frees a date that has a non-terminal order; it returns those dates as kept | A member who leaves still gets a meal already ordered |
| M05-P17 | Rules owned: `order.generation_time`, `cook.prep_summary_time`, `capacity.low_threshold_bps` (6.4). Unit: **basis points of the maximum** (10000 = 100 per cent). Renamed after the cross-spec audit (item 28) from the provisional `capacity.low_threshold_percent` | Pending values stay configurable; one unit convention for percentage rules (also M09 `payout.commission_bps`) |
| M05-P18 | **Lookup by (subscriptionRef, date).** `GetReservation(subscriptionRef, date)` returns whether a reservation exists, its cook, kind, exception mark, address, replacement pointer, and the order reference and state if an order exists. `GetOrder` takes an order reference only | M07 holds only the subscription reference (audit item 2) |
| M05-P19 | **Exceptions after order generation.** `MarkDateException` has a parameter `orderPolicy` (`RefuseIfOrder` default, `ApplyToOrder`) and a flag `sickDayGrant`. By default a call touching a date that already has an order is refused whole with `OrderAlreadyGenerated`. With `ApplyToOrder` the mark is applied to the existing order in the states listed in 4.3.3. Kinds: Skip, Pause (M07), CookUnavailable, Unresolved (M11). A skip is **not** an event of `TransitionOrder` | Audit item 2; M07 expects a refusal code, M05 wanted to apply the skip; both are met by an explicit policy |
| M05-P20 | **One replacement protocol: `MoveMeal`.** `MoveMeal(subscriptionRef, date, newCook, newPrice, key)` is atomic: takes a replacement slot at the new cook, creates a Replacement reservation, moves the order (if any) to the new cook in `PendingHold`. `Reserve(kind=Replacement)` is internal to `MoveMeal` and not callable; `Release` has no `CaseClosed` reason. `MarkDateException(CookUnavailable)` is called by **M11** | Audit item 6; an atomic move leaves no half-moved meal, which three separate calls could |
| M05-P21 | **`ListOrders(date, filter, projection, page)`** is the one order list. `ListOrdersByState(date, state, page)` and `ListOrdersForDate(date, page)` are aliases of it. Projections: `Hold` (M06), `Delivery` (M08), `Summary` (M11, M15) | Audit items 5, 17 |
| M05-P22 | **Pickup point on the order.** At generation (and at `MoveMeal`) M05 calls `M03.GetCook(cook)` (full subset, M03-P12) and copies the kitchen pickup address, location, pickup contact and note onto the order. A failure to read it creates the order with flag `PickupPointMissing` and publishes `OrderFlagged` | M08 has no edge to M03; M03 already offers the full subset to M05 |
| M05-P23 | The snapshot carries **structured diet tag IDs and allergen IDs** (M04 catalogue IDs, supplied by the caller) next to the free-text diet notes. Snapshot schema version 2 | Audit item 14; M04 `CheckMenuCompatibility` and M11 need IDs |
| M05-P24 | `GetOrderEventHistory(orderRef, afterEventId?, limit?)` returns order events in event-ID order with `occurredAt` and `receivedAt` | Audit item 16 (M12, M15) |
| M05-P25 | `TransitionOrder` gains `expectedState`, `override` and `reason`. Overrides are allowed only for the events marked in the table of 4.8 and only for role Ops | Audit item 17 (M15) |
| M05-P26 | Every order carries a per-order sequence `orderSeq` (1 at generation, +1 per transition) and every transition event carries it with the order event ID | Audit item 19; consumers drop stale or duplicate events |
| M05-P27 | **M05 maps remaining slots to a band** (Open, Limited, Full) and pushes the band with the numbers. Limited means remaining new slots at or below `capacity.low_threshold_bps` of the maximum; Full means zero. The same threshold drives `CapacityLow` | Audit item 12; M04 stores bands; the threshold was defined nowhere |
| M05-P28 | `ListUpcomingMealRecipients(businessDate, page)` returns member references (and subscription references) with a Firm reservation on the date that has no mark. Read-only. **FDE-Default, DEC-062 (X-19 ruled): assumes this, pending client validation** | Audit item 10 (M13 cutoff reminder) |
| M05-P29 | `GetAvailability` returns two remaining figures: `remainingNew` (maximum minus reserved) and `remainingForReplacement` (maximum minus (reserved minus excepted plus replacement used)) | Audit item 6: M11 needs replacement-eligible slots (DEC-055) |
| M05-P30 | A **CookUnavailable** or **Unresolved** mark raises `excepted` like Skip and Pause. Generation uses the Replacement reservation of a moved meal as the live reservation (4.6.3) | A held slot that produces no meal at that cook must not block replacement capacity |
| M05-P31 | Error codes are a fixed list (7.1.2). Class **Transient** (`Busy`): retry with the same key. Everything else is **Permanent** | Callers need a retry rule |
| M05-P32 | **Result of `MarkDateException` carries `cook` and `pricePaise` of the order** (when an order existed), next to `orderRef`, `previousOrderState`, `orderState`, `holdMayExist`. M05 never decides money; the caller (M07) needs the cook and the order price to request M09 `CreditSkip` and `PostCostAbsorbed` without a second read. **Proposed** | Audit items 2, 3 (M07 supplies the absorbed amount to M09, which bounds it by the hold amount) |
| M05-P33 | **Clearing, one rule per kind.** Only **Skip and Pause** marks are clearable, only by **M07** (`ClearDateException`, before the cutoff, with no order). **CookUnavailable and Unresolved have no clear operation at launch**: a CookUnavailable mark ends by `MoveMeal` (to another cook) or by an Unresolved mark (M11); an Unresolved mark is final. If the original cook becomes available again after the mark, M05 does not undo it (NEW-M05-7). **Proposed** | Audit item 2 ("how a caller clears"); keeps order and capacity states simple |
| M05-P34 | **Reassigning orders and M08.** M05 hands M08 **only deliverable orders** (state Scheduled and later) through `ListOrders` default filter, plus the event `OrderStateChanged` with `toState = Reassigning` (and `Skipped`, `Cancelled`) so that M08 can hold or cancel a task it already built. M05 does **not** hand Reassigning orders as Held tasks. The order reaches M08 again as `OrderStateChanged(toState = Scheduled)` with the new cook and pickup point after `MoveMeal`, the hold and `HoldPlaced`. **Proposed** (M08's draft Held-task design adapts) | Audit item 5; the old pickup point is invalid and the new cook is unknown while Reassigning (4.8.9) |
| M05-P35 | **One replacement call sequence and name map** (4.3.12), using M05's state names (Reassigning, then PendingHold). `Reassigned` is not a state; `ListAffectedMeals` is `ListReservations`; the atomic move is `MoveMeal`; the no-replacement close is `MarkDateException(Unresolved, ApplyToOrder)` (which also closes a reservation with no order). **Proposed** | Audit item 6 |

**On approval,** the FDE should record M05-P1..P35 as decisions and update the architecture P3 state list.

## 4. Business rules

### 4.1 Capacity (DEC-015, FR-12)
**Assumes** capacity is the maximum number of meals per day with a per-date override, pending client validation (DEC-015).

4.1.1 A cook sets a **default capacity** (maximum meals per working day) and may set an **override** for a date (higher, lower, or zero). One meal per subscription per working day (A-08), so a slot is one meal.
4.1.2 There is no capacity by diet type at launch (G-06, Q11 open); one number per date. The reservation carries diet notes for the prep summary only.
4.1.3 Capacity is set only for dates after today. Raising it is always allowed.
4.1.4 **Lowering (DEC-054).** **Assumes** a cook cannot lower capacity for a date below the count already reserved, pending client validation (DEC-054). The request is rejected and returns the reserved count per affected date. A default change is checked against every existing future row without override (M05-P1) and applied only if all pass.
4.1.5 Capacity is a single number per cook and date. Slots are not tied to a menu item (DEC-011).
4.1.6 Upper limits on a capacity value are a technical setting, not a rule (M01-P8). Whether capacity is by diet type, whether an Ops cap exists, and festival-day behaviour (G-20) are open.
4.1.7 Only the owning cook (ownership policy) or Ops may change capacity. Every change is audited (`AuditService`, category orders).

### 4.2 Reservation (P1, DEC-016, BR-05)
**Assumes** slots are reserved at subscription for the whole period, pending client validation (DEC-016).

4.2.1 `Reserve` reserves one slot of one cook on each date in `dates` for one subscription. `ReserveBatch` does so for several requests in one transaction (M05-P2). The result is **all or nothing**: either every slot of every request is held, or nothing is and the failures are listed per date.
4.2.2 Per date, in this order: the date is a working day (`CalendarService.isWorkingDay`, never computed locally, O13); the date is after today and its cutoff has not passed (M05-P4, 4.2.4); the cook is available (`M03.IsCookAvailable(cook, date)`, M05-P4); capacity is set for the cook; a slot is free.
4.2.3 **The capacity check is a single conditional update inside the database transaction**: increase reserved only if reserved is below the maximum (architecture P1). If zero rows change the date fails. There is no read-then-write gap. Locks are taken in (cook, date) order (M05-P2). A database constraint (reserved never below zero, never above maximum) is the final safety net; application code is not trusted alone (6.2).
4.2.4 **Booking freeze (M05-P4).** A reservation for service date D is refused at or after the cutoff instant of D. The cutoff instant is derived from rule `skip.cutoff` (owner M07, read through `ConfigService`): the working day that many working days before D at the time of day, through `CalendarService.addWorkingDays`. If the rule is NotSet, `Reserve` refuses (fail closed, M01-P3). The same freeze is "order freeze = cutoff" of DEC-057.
4.2.5 Failure reasons per date: Full, NotWorkingDay, CookUnavailable, TooLate, CapacityNotSet. The caller (M06) tells the customer which dates failed.
4.2.6 `Reserve` is idempotent through `Idempotency.run` (scope `m05.reserve`, key from the caller, fingerprint of the request): a repeat returns the stored result; the same key with a different request is a conflict.
4.2.7 Reservations are never allocated by ranking, price or order of arrival beyond the database's serialisation (DEC-009). There is no waiting list (not in any source).
4.2.8 **Reservation kinds (M05-P3).**
 - Firm: counts toward reserved.
 - Tentative: counts toward reserved, has an expiry business date, carries no order. Created by M06 when a renewal window opens (DEC-056 first claim). `ConfirmReservations` makes it Firm and replaces the snapshot (new price applies at renewal). An M05 job `m05.expire-tentative` releases Tentative reservations whose expiry date has passed and publishes `SlotsReleased`, so unclaimed slots open to new customers.
 - Replacement: one date, created **only inside `MoveMeal`** (4.3.5); not callable through `Reserve`.
4.2.9 `CapacityLow` is published when remaining new slots on a date within the next working days fall to or below `capacity.low_threshold_bps` basis points of the maximum (OR-02 "capacity risk"). The same threshold decides the band **Limited** in the availability push (4.10). Value Pending; NotSet disables the event and the Limited band (Open and Full only) and is listed in the launch-readiness report (M01 5.10) as launch-critical.

### 4.3 Reservation lifecycle and exceptions
4.3.1 **Release (DEC-055).** `Release(subscriptionRef, fromDate, reason, key)` returns the slots of all Firm, Tentative and Replacement reservations of the subscription on or after `fromDate` to the pool. Reasons: SubscriptionEnded, MemberLeft, CookChanged, TentativeExpired. Dates that already have a non-terminal order are **kept** and returned to the caller with order reference and state (M05-P16). Event `SlotsReleased`.
4.3.2 **Skip and pause do not release (DEC-055).** **Assumes** slots of a skipped or paused date stay held for the subscriber and are not sold to new subscribers, pending client validation (DEC-055, G-31).
4.3.3 **`MarkDateException(subscriptionRef, dates[], kind, reason, key, orderPolicy = RefuseIfOrder, sickDayGrant = false)`** (M05-P10, M05-P19). Kinds and callers: **Skip, Pause** by M07; **CookUnavailable, Unresolved** by M11. A caller using a kind it does not own is refused `KindNotAllowedForCaller`. **M05 does not decide eligibility or cutoff**: M07 has applied the cutoff rule (M07 spec); M11 has decided the case. The call is **all or nothing** over `dates`; every refusal lists the offending dates. Per date, in one transaction with the reservation row locked:
 - **No order exists:** the reservation is marked and `excepted` rises (M05-P30). Generation then makes no order for Skip, Pause and Unresolved, and makes a `Reassigning` order for CookUnavailable (4.6.3).
 - **An order exists and `orderPolicy = RefuseIfOrder`:** the whole call is refused `OrderAlreadyGenerated` (dates, order references and states returned). Nothing changes. M07 maps this to "too late" and may offer its late path.
 - **An order exists and `orderPolicy = ApplyToOrder`:** for **Skip and Pause** the order moves to `Skipped` from PendingHold, Scheduled or Reassigning; from Ready only when `sickDayGrant = true` (else `OrderReadyNeedsGrant`); from NotScheduled the mark is applied and the order stays NotScheduled; from PickedUp or OutForDelivery the call is refused `OrderTooAdvanced`; from Delivered, Failed, Cancelled or Skipped it is refused `OrderTerminal` (a repeat of the same mark is a success). For **CookUnavailable** the order moves to `Reassigning` from PendingHold, Scheduled or Ready (a Reassigning order stays); PickedUp and later are refused as above. For **Unresolved** the order moves to `Cancelled` with reason code NoReplacement from PendingHold, Scheduled, Ready or Reassigning.
 - `sickDayGrant` is honoured only for an Ops actor (Ops sick-day or Ops exception path, DEC-026) and is audited; otherwise `GrantNotAllowed`.
 - **Marks do not stack**, except that Skip or Pause may replace CookUnavailable (a member skips a meal in a replacement case, M07 4.2.4; a Replacement reservation of the date is then released and its order moved to Skipped) and Unresolved may replace CookUnavailable. Any other second mark is refused `DateAlreadyMarked` (M07-P3). The same mark repeated is a success.
 - **Result** per date: `date`, `previousMark`, `orderRef` (if an order existed), `cook` and `pricePaise` of that order (M05-P32), `previousOrderState`, `orderState` (after), `holdMayExist` (true when an order existed and its previous state was not NotScheduled). M05 never calls M09: M07 then calls M09 `CreditSkip` for a skipped order (and, where its sick-day rule applies, `PostCostAbsorbed` with the amount **M07 computes**; M09 bounds it by the hold amount, M09 spec 4.2.1), M11 calls `ReleaseHold(CANCELLED)` for an Unresolved one.
 - **Refusal versus apply, summary.** Default `RefuseIfOrder`: any date with an order refuses the whole call (`OrderAlreadyGenerated`). `ApplyToOrder` is used only by the M07 sick-day and Ops path (Skip, Pause) and by M11 (CookUnavailable, Unresolved). A skip is never an event of `TransitionOrder` (M05-P19).
4.3.4 **Cook unavailable (DEC-008, DEC-054).** M03 publishes `CookLeaveBooked`, `CookUnavailable` or `CookStatusChanged`. **M11 reacts**: it calls `ListReservations` and then `MarkDateException(kind = CookUnavailable, orderPolicy = ApplyToOrder)` for each affected meal when it opens a case. M05 does not subscribe to those events and M03 never calls M05. **Assumes** leave on reserved dates opens replacement cases, and the minimum notice for planned leave is the rule `leave.min_notice_days` enforced where leave is booked (M03), pending client validation (DEC-054). New reservations on a cook's leave dates are refused (M05-P4, `CookUnavailable`); whether a customer may subscribe across a cook's leave is open (NEW-M05-2).
4.3.5 **Replacement: `MoveMeal(subscriptionRef, date, newCook, newPrice, key)` (M05-P20, DEC-055, DEC-040).** `newPrice` is the price in paise and the M04 price version reference. Preconditions: the original reservation is Held and marked CookUnavailable (4.3.4); `newCook` differs from the original cook and `M03.IsCookAvailable(newCook, date)` is true; the freeze of 4.2.4 does **not** apply (a replacement is allowed after the cutoff). M05 does not check diet or allergen compatibility (M11 does, from the snapshot and M04). Atomically, locking both capacity rows in (cook, date) order:
 - at the new cook, the replacement test is (reserved minus excepted plus replacement used) below the maximum, a looser test than 4.2.3 because a held-but-excepted slot is physically free (M05-P8); on success `replacement used` rises and a **Replacement reservation** (Held) is created with a copy of the original snapshot carrying the new price and the new cook's pickup point;
 - the original reservation stays Held at the old cook with its mark and a `movedTo` pointer (it counts as excepted and is freed only by `Release`);
 - if an order exists it must be `Reassigning`; it moves to the new cook (new reservation, price, pickup point from `M03.GetCook(newCook)`) and to `PendingHold` (transition 12, actor M11); if no order exists yet, the Replacement reservation is the live reservation for generation (4.6.3).
 - **Result:** `replacementReservationRef`, `orderRef`, `orderState` (PendingHold or none). **Refusals:** `CapacityGone`, `NewCookUnavailable`, `SameCook`, `NoReservation`, `NotMarkedCookUnavailable`, `MealNoLongerAffected` (the date was skipped, paused, marked Unresolved or already moved), `InvalidOrderState`.
 - After a successful move M11 calls M09 `ReplaceHold` (new cook and amount) and then `TransitionOrder(HoldPlaced)` or `(HoldFailed)` (4.7.4). If no replacement is found M11 calls `MarkDateException(Unresolved, ApplyToOrder)` and M09 `ReleaseHold(CANCELLED)` plus `PostCompensation` (DEC-017).
4.3.6 **Renewal (DEC-056, G-32).** **Assumes** manual renewal with a window and first claim for existing subscribers, pending client validation (DEC-056). M06 opens the window (rule `renewal.window_working_days`, owner M06) by calling `Reserve(kind=Tentative, expiresOn = window close)` for each subscription of the period; M05 takes the slots under P1. A subscriber who renews calls M06, which calls `ConfirmReservations`. This is M05's whole part in renewal.
4.3.7 **`ClearDateException(subscriptionRef, dates[], key)`** removes a **Skip or Pause** mark (resume early, FR-04; for a date before its cutoff only, M07 decides; M07 is the only caller, M05-P33). All or nothing. Refused `OrderAlreadyGenerated` for a date that has an order in any state (a Skipped order stays Skipped, terminal, M05-P15); refused `KindNotClearable` for CookUnavailable or Unresolved marks (M11 owns them); a date with no mark is a no-op success. `excepted` falls by one per cleared date.
4.3.8 **`SetDateAddress(subscriptionRef, date, address, key)`** (redirect, FR-05) where `address` is either an address snapshot (address text, location if geocoded, contact name, contact phone, drop instruction) or `RevertToDefault` (the reservation's own base snapshot address). It sets the address for that one date on the reservation and on an existing order in PendingHold, Scheduled, Ready or Reassigning. Refusals: `NoReservation`; `DateExcepted` (date is skipped, paused or unresolved); `OrderTooAdvanced` (PickedUp or OutForDelivery); `OrderTerminal`; `InvalidAddress`. M07 decides the time limit (cutoff or Ops discretion before route freeze, DEC-057). Result: reservation updated, `orderRef` and `orderState` if an order was changed.
4.3.9 `UpdateSnapshot(subscriptionRef, fromDate, patch, key)` changes snapshot fields (address, contact, drop instruction, diet notes text, diet tag IDs, allergen IDs) on reservations from a date onward that have no order yet. Orders already generated keep their own snapshot. Price and cook cannot be changed this way (`ForbiddenField`; cook change is Release plus Reserve, DEC-023).
4.3.10 **`GetReservation(subscriptionRef, date)`** (M05-P18) returns: `reserved` (yes or no), `reservationRef`, `kind`, `cook`, `mark` (none, Skip, Pause, CookUnavailable, Unresolved), `movedTo` (new cook, if moved), the effective `address`, and `orderRef` and `orderState` if an order exists. No reservation is `reserved = no`, not an error.
4.3.11 **`ListReservations(cook?, dates[], includeExcepted = false, page)`** (for M11 and Ops). Returns one row per Held reservation of Firm, Tentative or Replacement kind on the given dates: `reservationRef`, `subscriptionRef`, `memberRef`, `date`, `kind`, `mark`, `movedTo`, `orderRef`, `orderState`, price snapshot, diet tag IDs, allergen IDs, diet notes text, address text and location (for the location search). With `includeExcepted = false` rows with a Skip, Pause or Unresolved mark and rows already moved are left out; rows marked CookUnavailable and not yet moved are included. When `cook` is omitted the call covers all cooks for the dates (the M11 scan). This replaces the name `ListAffectedMeals` used in the M11 draft.

4.3.12 **Replacement protocol, one sequence (M05-P35; Proposed).** What M11 calls, in order, per affected meal. M05 names and states only:
1. `ListReservations(cook?, dates[])` finds the affected meals (replaces `ListAffectedMeals`).
2. `MarkDateException(subscriptionRef, [date], CookUnavailable, reason, key, ApplyToOrder)`: a reservation is marked; an existing order moves to `Reassigning`.
3. `GetAvailability(newCook, [date])`: `remainingForReplacement` greater than zero means a replacement-eligible slot, which includes held slots of skipped or paused dates (DEC-055).
4. **Replacement found:** `MoveMeal(subscriptionRef, date, newCook, newPrice, key)` (atomic: replacement slot taken, Replacement reservation created, order moved to the new cook in `PendingHold`). The M11 draft state "Reassigned" is the M05 state `PendingHold` after `MoveMeal`; the M11 draft `MoveMeal` that "releases the original" is not M05's: the original stays held and excepted until `Release` (4.3.5). Then M09 `ReplaceHold` and `TransitionOrder(HoldPlaced)` or `(HoldFailed)` (4.7.4).
5. **No replacement:** `MarkDateException(subscriptionRef, [date], Unresolved, reason, key, ApplyToOrder)`. It cancels an existing order (reason NoReplacement, `Cancel`) **and** closes a reservation that has no order, so M11 uses this one call for both and does not call `TransitionOrder(NoReplacement)`. Then M09 `ReleaseHold(CANCELLED)` (only if `holdMayExist`) and `PostCompensation`. `TransitionOrder(Cancel, NoReplacement)` remains valid for Ops through M15 only.
6. A customer who skips a meal during a case: M07 `MarkDateException(Skip)` may replace a CookUnavailable mark (4.3.3). M11 learns it from `MealNoLongerAffected` on its next call.

### 4.4 The snapshot carried by a reservation (DEC-050)
4.4.1 Because M05 cannot call M06, M02 or M04 to learn them later, every reservation carries a **snapshot** supplied by the caller at `Reserve`. Orders copy it at generation.
4.4.2 Snapshot contents (conceptual): subscription reference; member reference; group reference and **consolidation key** (orders for the same cook and address may share a stop, DEC-029, architecture P10); delivery address (text, location if geocoded) with the group default or the member's override resolved (DEC-022); delivery contact (name and phone); drop instruction (reception handoff, FR-21); **diet**: structured `dietTagIds[]` and `allergenIds[]` (M04 catalogue IDs, supplied by the caller, M05-P23) plus free-text diet notes (Jain, no onion or garlic, allergy text, FR-06); **price in paise** and the M04 price version reference (DEC-012, P5); a schema version (2). The **kitchen pickup point** is not part of the snapshot: it belongs to the cook and is copied onto the order at generation (4.6.3, M05-P22).
4.4.3 The snapshot is data of other modules copied at a moment; its retention follows the personal-data rules still open (G-27). Cooks never see address or phone; riders and Ops do (4.9.3).
4.4.4 A later price change in M04 never alters an existing snapshot (DEC-012). A renewal replaces the price through `ConfirmReservations`.

### 4.5 Exceptions that arrive after the order exists
4.5.1 In-time skips and pauses produce **no order** (DEC-051): generation ignores reservations with a Skip or Pause mark for the date (4.6.4).
4.5.2 A skip accepted after generation is possible only through M07's sick-day or Ops path (DEC-026, G-29), as `MarkDateException(Skip, orderPolicy = ApplyToOrder)` (4.3.3). M05 then moves the order to Skipped. Whether the hold is released is M07 calling M09 `CreditSkip`.
4.5.3 **Race between generation and an exception.** Both take a row lock on the reservation first. Whichever commits first is seen by the other: either the exception is marked before generation (no order) or the order exists and the exception moves it to Skipped.
4.5.4 **Race between the hold step and an exception.** M09 records a Released hold with no funds if a release arrives before a hold (M09 spec 4.5.7); the hold job then finds `AlreadyResolved`, and its `TransitionOrder(HoldPlaced)` is rejected as the order is already Skipped. No money is held for a skipped meal.
4.5.5 No extension of the period for skipped or paused days (DEC-027). The slot stays held until the period ends.

### 4.6 Daily order generation (P4, FR-16)
**Assumes** working days Mon-Fri minus public holidays (DEC-018), pending client validation.

4.6.1 `GenerateOrders(date)` is registered through M01 `Jobs` (M01 4.5) and scheduled at rule `order.generation_time` (Pending). On each working day T (by `CalendarService`) the job generates for the next working day `CalendarService.nextWorkingDay(T)`. A manual run for any date is possible (Ops or engineers). Only one active run per (job, business date) (M01 4.5.14).
4.6.2 **Guard (M05-P7).** Refused if `Clock.now` is before the cutoff instant of the date (4.2.4), if the date is not a working day, or if `skip.cutoff` is NotSet. Refusals are recorded in the run and publish `OrderGenerationFailed` (run level).
4.6.3 **Selection.** For each (subscription, date) the **live reservation** is the Firm reservation, or, when the Firm reservation is marked CookUnavailable and has a Replacement reservation (a moved meal, 4.3.5), the Replacement reservation. In id order with the reservation row locked: skip if the live reservation has a Skip, Pause or Unresolved mark; skip if the subscription's slots were Released; otherwise create the order. Tentative reservations are not generated. The cook's availability is read once per cook through `M03.IsCookAvailable`: if false, or if the Firm reservation carries a CookUnavailable mark and has not been moved, the order is created in state **Reassigning** (M11 resolves; no hold step for it), otherwise **PendingHold**. The kitchen **pickup point** (address, location, pickup contact name and phone, pickup note) is read once per cook through `M03.GetCook` (full subset) and copied onto the order; if it cannot be read the order is created with flag `PickupPointMissing` and an `OrderFlagged` event (M05-P22). The day's menu reference comes from `M04.GetMenu(cook, date)`; if none is published the order is created anyway with `menuMissing` and an `OrderFlagged` event (M05-P14).
4.6.4 **Idempotency.** An order is unique per (subscription, service date). A re-run for the same date adds only missing orders and never changes existing ones. It can be re-run after a fix. It reads rules as of the service date (P5), never "now". The run records start, end, counts and per-item errors in the M01 job record and in a generation record per date (4.6.6).
4.6.5 **Capacity is not changed at generation.** Slots were taken at reservation (P1). Failures at generation are about data (missing snapshot, unknown cook), not about racing. A failed item creates no order, is listed in the run and publishes `OrderGenerationFailed` (item level); the job continues. Ops sees the run history (M01 4.5.13).
4.6.6 `GetGenerationStatus(date)` returns NotRun, Running, Completed, CompletedWithErrors and the counts. M06's hold job uses it (4.7).
4.6.7 Each created order publishes `OrderGenerated` (references only) and writes the first order event.
4.6.8 Generated orders carry: cook, service date, the reservation and subscription references, the snapshot copy (effective address after any redirect), the price snapshot, menu reference, flags.

### 4.7 The hold step and how it is requested (DEC-051, DEC-052, M05-P6)
This section states what M05 provides so the hold can be requested **without M05 calling M09**. It is Proposed, because no source says who requests the hold.

4.7.1 M05 creates orders in `PendingHold`. M05 does not know the wallet.
4.7.2 M05 provides `ListOrders(date, filter, projection = Hold, page)` (alias `ListOrdersByState`; projection `Hold` returns order reference, member reference, cook, price snapshot, service date and state), `GetOrder`, `GetGenerationStatus` and `TransitionOrder`.
4.7.3 A job hosted by **M06** ("hold step", M06-P2) reads PendingHold orders, calls M09 `PlaceHold` for each, and then calls `TransitionOrder(HoldPlaced)` or `TransitionOrder(HoldFailed)`. M06 and M09 may both be called by M06 under module-breakdown 1.1.
4.7.4 Replacement and reassignment (M11) place and release holds the same way: M11 calls M09 and then `TransitionOrder`.
4.7.5 Until an order is `Scheduled` it is not a meal for the cook (M05-P12) and is not given to M08 as deliverable. M08 acts on `OrderStateChanged` to Scheduled (event) or reads orders through `ListOrders` (default filter: Scheduled, Ready, PickedUp, OutForDelivery). Reassigning orders are exposed to M08 only when asked for by state (4.8.9).
4.7.6 If the hold step has not finished by `cook.prep_summary_time`, the prep summary is provisional (4.9.4) and the M01 runner publishes `JobRunLate` for the M06 job; Ops learn through M13.
4.7.7 **If the FDE prefers another host** (M07 or M08 are the only other modules whose call lists contain both M05 and M09), only 4.7.3 and the job's owner change.

### 4.8 Order state machine (P3, [BKL] O-05)
States, all **Proposed** (architecture P3 with M05-P5):

| State | Meaning | Terminal |
|---|---|---|
| PendingHold | Generated; the wallet hold is not yet confirmed | No |
| NotScheduled | Hold failed for lack of funds (DEC-052); no meal to cook; slot stays reserved | Yes |
| Scheduled | Hold placed; the cook cooks it | No |
| Skipped | Skipped or paused after generation (kind recorded) | Yes |
| Reassigning | Cook cannot cook; M11 is finding another (BR-06) | No |
| Ready | Cook marked ready | No |
| PickedUp | Rider collected | No |
| OutForDelivery | On the way | No |
| Delivered | Delivered (M08) | Yes |
| Failed | Delivery failed (reason and fault recorded) | Yes |
| Cancelled | Cancelled, for example no replacement (DEC-017), or by Ops | Yes |

**Transitions.** Only these are valid. "Caller" is the module that may request the event. "Through TransitionOrder" says whether `TransitionOrder` accepts the event; events marked "no" happen only inside the named M05 operation. "Override" says whether role Ops may force the event with `override = true` (4.8.5).

| # | Event | From | To | Caller | Through TransitionOrder | Override | Notes |
|---|---|---|---|---|---|---|---|
| 1 | Generate | none | PendingHold | M05 job | no | no | Cook available |
| 2 | Generate (cook unavailable) | none | Reassigning | M05 job | no | no | Cook not available, or marked CookUnavailable and not moved (4.6.3) |
| 3 | HoldPlaced | PendingHold | Scheduled | M06 (hold step), M11 | yes | no | After M09 `PlaceHold` or `ReplaceHold` returned Placed |
| 4 | HoldFailed | PendingHold | NotScheduled | M06, M11 | yes | no | After M09 returned InsufficientFunds |
| 5 | SkipApplied | PendingHold, Scheduled, Reassigning (Ready with `sickDayGrant`) | Skipped | M07 | **no**, only inside `MarkDateException` | no (grant flag instead) | M07 must not call `TransitionOrder` with a skip. A NotScheduled order takes the mark and stays NotScheduled (no transition, no event 5) |
| 6 | MarkReady | Scheduled | Ready | Cook (owner) | yes | yes | |
| 7 | PickedUp | Scheduled, Ready | PickedUp | M08 | yes | yes, through M08 | A rider may pick up before the cook taps Ready (offline) |
| 8 | OutForDelivery | PickedUp | OutForDelivery | M08 | yes | yes, through M08 | **Optional.** M08 does not send it at launch (audit item 26); 9 and 10 are valid from PickedUp. Customer "on the way" is derived from PickedUp |
| 9 | Delivered | PickedUp, OutForDelivery | Delivered | M08 | yes | yes, through M08 | M08 then calls M09 `ChargeDelivered` |
| 10 | DeliveryFailed | PickedUp, OutForDelivery | Failed | M08 | yes | yes, through M08 | Payload: reason code and fault party. M08 then calls M09 (charge or release) |
| 11 | CookUnavailable | PendingHold, Scheduled, Ready | Reassigning | M11 | **no** for M11 (it uses `MarkDateException`); yes for Ops override | yes | Order moves inside `MarkDateException(CookUnavailable, ApplyToOrder)` |
| 12 | Reassigned | Reassigning | PendingHold | M11 | **no**, only inside `MoveMeal` | no | New cook, price, reservation and pickup point; M11 replaces the hold (`ReplaceHold`) after the move |
| 13 | Cancel | PendingHold, Scheduled, Ready, Reassigning | Cancelled | M11 (reason NoReplacement, normally inside `MarkDateException(Unresolved)`), Ops | yes | yes (reason code OpsCancelled) | Reason code recorded; the caller then calls M09 release and compensation |

**Rules.**
4.8.1 Transitions are validated in the domain layer by one conditional update on the current state; an invalid transition is rejected, logged, and leaves nothing changed (architecture P3).
4.8.2 Each valid transition writes an immutable **order event**: from, to, event, actor (user or module), role, device (when sent), **occurred-at** (the actor's time, for example the rider's device time), **received-at**, reason, correlation ID, idempotency key. These rows are the evidence for complaints (A9, M12).
4.8.3 **Terminal wins (M05-P15, DEC-032).** **Assumes** terminal states win conflicts, pending client validation (DEC-032). A command that would leave a terminal state is rejected with the recorded state. The same command repeated (same key) returns the stored result. This protects rider offline sync: a Delivered mark synced after Ops cancelled the order is rejected, which leaves a delivered but cancelled meal (NEW-M05-4).
4.8.4 **`TransitionOrder(order, event, payload, actor, occurredAt, key, expectedState?, override = false, reason?)`** is idempotent per key (the rider's client-generated command ID, DEC-032). The caller's identity and role are checked against the table above through the permission port (M01 4.4.4); a caller or event not allowed is rejected `CallerNotAllowed`. `expectedState`, when given, must equal the order's current state, else `StateMismatch` (with the current state), checked before `InvalidTransition`. Payload by event: DeliveryFailed carries a reason code and fault party (Customer, Dabba, Rider, Cook); Cancel carries a reason code (NoReplacement, OpsCancelled); the others carry none.
4.8.5 **Ops overrides (FR-28, M05-P25).** `override = true` is accepted only from role Ops (M15 passes the Ops user as actor), only for the events marked "Override" in the table, and needs a non-empty `reason` (`ReasonRequired`, `OverrideNotAllowedForEvent`). Overrides follow the same from-states as normal events; terminal states still win (4.8.3). Events 7 to 10 on behalf of a rider go through M08, which passes actor Ops and `override = true`. Each override is audited.
4.8.6 M05 publishes `OrderStateChanged` for each transition (references and states, no copies; payload in 6.3). A MarkDateException or MoveMeal that moves an order publishes it as well.
4.8.7 **Per-order sequence (M05-P26).** Each order has `orderSeq`, 1 at generation and +1 per transition, with no gaps. Events carry it with the order event ID. A consumer that has seen sequence n ignores any event of the same order with sequence n or less.
4.8.8 **`GetOrderEventHistory(orderRef, afterEventId?, limit?)`** (M05-P24) returns the order events in ascending event-ID order: `eventId`, `event`, `from`, `to`, `actor`, `role`, `device`, `occurredAt`, `receivedAt`, `reason`, `correlationId`, `orderSeq`. With `afterEventId` only later events are returned. Errors: `OrderNotFound`, `UnknownEventId`.
4.8.9 **Reassigning orders and M08.** A Reassigning order has no valid pickup point (the old cook cannot cook) and its new cook is unknown, so its `Delivery` projection carries no pickup point. `ListOrders` returns Reassigning orders only when the filter names the state. **Proposed (M05-P34):** M08 does not create deliverable tasks for Reassigning orders; it acts when the order reaches Scheduled at the new cook. A task M08 already built for the order while it was Scheduled is held or cancelled by M08 on the event `OrderStateChanged(toState = Reassigning)` (an event is a notification; M08 then acts through its own operations, DEC-050). If the FDE prefers M08 to hold placeholder tasks (M08 draft), M08 reads them with `filter.states = [Reassigning]`; nothing in M05 changes.
### 4.9 Cook prep summary and mark ready (UR-K1, [BKL] C-05, C-06)
4.9.1 `GetPrepSummary(cook, date)` returns for a date: number of meals to cook (orders in Scheduled, Ready and later states), the day's menu reference, diet notes aggregated **by diet tag ID and by allergen ID** (counts) with the free text kept per order, per-order allergy lines identified by order number only, the pickup time or window from rule `pickup.window` (owner M08; none if NotSet), and a separate count of orders in PendingHold (M05-P12).
4.9.2 It is available after order generation (DEC-057 "cook prep summary available after order generation") and no earlier than `cook.prep_summary_time` for notifications (value Pending, G-29).
4.9.3 A cook sees **no address, phone or member name**; only counts and diet notes (NFR-04). A cook sees only their own orders (ownership policy).
4.9.4 The summary is provisional while any order for the date is PendingHold or the generation run is not Completed; it says so. Changes after `cook.prep_summary_time` (for example an order moving to NotScheduled or Reassigning) are visible through `OrderStateChanged`; M13 decides notification.
4.9.5 `MarkReady` is one tap (transition 6). A cook who does not mark ready does not block the rider (transition 7).

### 4.10 Availability summary pushed to M04 (DEC-050, module-breakdown 3)
4.10.1 M05 calls `M04.SetAvailabilitySummary` (signature owned by M04) with, per cook and date over a horizon (technical setting): `maximum`, `remainingNew`, `band` and `capacitySet`. **M05 maps remaining slots to the band (M05-P27):** Full when `remainingNew` is zero or no capacity is set; Limited when `remainingNew` is above zero and `remainingNew` x 10000 is at most `capacity.low_threshold_bps` x `maximum`; Open otherwise. If the threshold is NotSet there is no Limited band (Open or Full only). M04 stores and shows the band; it never calls M05. Cook leave days are merged by M04 from M03, not by M05.
4.10.2 Per M05-P9, a change (reserve, release, capacity change, exception, move) records the cook in a changed set in the same transaction; job `m05.push-availability` drains it and calls M04. A failed push is retried; persistent failure publishes `JobRunFailed`. The summary is advisory: the authoritative check is the atomic reservation (4.2.3).
4.10.3 `GetAvailability(cook, dates[])` returns, per date: `capacitySet`, `maximum`, `reserved`, `excepted`, `replacementUsed`, `remainingNew`, `remainingForReplacement` (M05-P29), `band`. It is exact (not the pushed summary) and is used by M11 candidate search, M06 and M15.

### 4.11 Access and audit
4.11.1 Ownership: a cook acts on their own capacity and orders; Ops on all; M06, M07, M08, M11, M12, M13 and M15 through the operation table in 7.1 and the transition table in 4.8. Field-level access: the `Delivery` projection (address, phone, pickup point) is returned only to M08, Ops and the owning rider path; a cook never receives address or phone.
4.11.2 Audited through `AuditService`: capacity changes, overrides, reservations and releases (summary entry per call), exceptions, every order transition by a human, every manual run.

### 4.12 Rules and configuration used
Through `ConfigService`: `skip.cutoff` (owner M07; read for the freeze and the generation guard), `leave.min_notice_days` (owner to be named in the M01 catalogue, audit item 24; enforced at M03), `pickup.window` (owner M08), and M05's own keys in 6.4. `CalendarService` for every working-day question; `Clock` for every instant; `Idempotency` for `Reserve`, `Release`, exceptions, moves and transitions; `Jobs`, `AuditService`, `EventPublisher`, `Translations` as in M01 section 7.1.

## 5. Workflows

### 5.1 Cook sets capacity (happy path)
1. Cook opens Capacity; sees default and the next dates with reserved counts.
2. Cook sets the default or an override for a date.
3. System checks the date is after today and the new value is at least the reserved count (4.1.4).
4. One transaction: row updated, audit entry, changed-cook mark.
5. M04's summary follows through the push job.

**Exceptions:** value below reserved count (rejected, shows reserved per date); past date (rejected); not the owning cook (rejected).

### 5.2 Atomic reservation (called by M06)
1. M06 calls `ReserveBatch` inside its checkout transaction with every date of every member's period.
2. Per date, the checks of 4.2.2; locks in (cook, date) order; conditional updates.
3. All succeed: reservations created, `SlotsReserved` written to the outbox, changed-cook marks written, result returned. Any date fails: the whole batch fails, nothing is held, failures listed.
4. If M06's transaction rolls back later, M05's rows roll back with it (architecture 9.1).

**Exceptions:** same key repeated (stored result); same key, different content (conflict); capacity not set; cook on leave; date after cutoff.

### 5.3 Daily generation and hold (cycle view, P4, 9.2)
1. After the cutoff and at `order.generation_time`, the M05 job generates orders for the next working day (PendingHold; Reassigning where the cook is unavailable).
2. M06's hold job requests the M09 hold for each PendingHold order and moves it to Scheduled or NotScheduled (4.7).
3. The cook's prep summary is available (provisional until step 2 completes).
4. M08 builds tasks from Scheduled orders.
5. Cook marks ready; rider picks up and delivers; M08 moves the order and charges through M09.

### 5.4 Skip or pause after generation
M07 calls `MarkDateException`. Before the order exists M05 marks the reservation and raises excepted; the order is then never generated. After generation the call is refused `OrderAlreadyGenerated`, unless M07 passes `orderPolicy = ApplyToOrder` (sick-day or Ops path, with `sickDayGrant` for an order already Ready), in which case M05 moves the order to Skipped. M05 returns the order reference and `holdMayExist`; M07 then calls M09 `CreditSkip`.

### 5.5 Cook becomes unavailable
M03 publishes the event; M11 lists the affected meals (`ListReservations`), marks each (`MarkDateException(CookUnavailable, ApplyToOrder)`: existing orders become Reassigning), reads `GetAvailability` (`remainingForReplacement`) and M04 for candidates, and for the cook that accepts calls `MoveMeal`. M11 then calls M09 `ReplaceHold` and `TransitionOrder(HoldPlaced)` (or `HoldFailed`). If none accepts: `MarkDateException(Unresolved, ApplyToOrder)` (order Cancelled, reason NoReplacement), then M09 `ReleaseHold(CANCELLED)` and `PostCompensation` (DEC-017).

### 5.6 Renewal window
M06 calls `Reserve(kind=Tentative)` at the window opening. On renewal M06 calls `ConfirmReservations`. At the window close the M05 expiry job releases the rest.

### 5.7 Cook changes (called by M06, DEC-023)
In one transaction M06 releases the old cook's slots from the next working day (`Release`, CookChanged; dates with a live order are returned as kept and stay with the old cook, because a subscription has one held reservation per date) and then reserves the new cook's remaining dates (`Reserve`). If the new reservation fails the whole transaction rolls back and the old cook stays.

### 5.8 Member leaves or subscription ends
M06 calls `Release(fromDate, MemberLeft or SubscriptionEnded)`. Dates with live orders are kept and returned (M05-P16).

### 5.9 Order generation failure
A failing item is listed, no order, `OrderGenerationFailed`; the run continues. A failing run publishes `JobRunFailed` (M01); Ops are alerted by M13; the run can be re-run for the same date.

## 6. Data entities and key constraints

### 6.1 Entities owned by M05
Conceptual, not table definitions.

| Entity | Key fields | Constraints |
|---|---|---|
| CookCapacity | cook, default maximum, updated by/at | One per cook |
| CapacityDay | cook, service date, maximum, override flag, reserved, excepted, replacement used, version | Unique (cook, date); see 6.2 |
| SlotReservation | ID, cook, service date, subscription reference, member reference, kind (Firm, Tentative, Replacement), expiry date (Tentative), exception kind (none, Skip, Pause, CookUnavailable, Unresolved), moved-to pointer, address override, snapshot (4.4.2, schema 2), status (Held, Released, Consumed), created/updated | Unique (subscription, date) among Held reservations of kind Firm or Tentative (a Replacement reservation of the same subscription and date coexists with the original at another cook, and exists only when the original is marked CookUnavailable); snapshot immutable except through `UpdateSnapshot`, `SetDateAddress`, `ConfirmReservations`, `MoveMeal` |
| DailyOrder | ID, cook, service date, reservation, subscription, snapshot copy, **pickup point (address, location, contact name and phone, note; flag PickupPointMissing)**, price, menu reference, flags (menuMissing, PickupPointMissing), state, **orderSeq**, version | Unique (subscription, service date) among non-Cancelled; state only by valid transition |
| OrderEvent | ID, order, event, from, to, actor, role, device, occurred-at, received-at, reason, correlation ID, idempotency key | Insert-only; unique idempotency key per order |
| GenerationRecord | service date, status, counts, errors, started/ended | One current per date; kept per run |
| ChangedCook | cook, marked at | Drained by the push job |

### 6.2 Invariants the database must enforce
Matches architecture 8.2 where it applies to M05.
1. CapacityDay: reserved >= 0 and reserved <= maximum.
2. excepted >= 0 and excepted <= reserved; replacement used >= 0.
3. reserved minus excepted plus replacement used <= maximum.
4. One held Firm or Tentative reservation per (subscription, service date); an order has exactly one cook and one service date per subscription and date (architecture 8.2 (4)).
5. Order state changes follow the table in 4.8 and each writes an order event (architecture 8.2 (7)).
6. Order events are insert-only for the application role.
7. An idempotency key is unique per scope (reserve, transition).
8. No order exists for a reservation with a Skip or Pause mark made before generation.
9. A Replacement reservation exists only for a (subscription, date) whose Firm reservation is marked CookUnavailable and carries a `movedTo` pointer; at most one per (subscription, date).
10. `orderSeq` of an order increases by exactly one per order event.

### 6.3 Events published
Events carry references and the facts listed below, never copies of other modules' data. No consumer's state changes because of an event (DEC-050). All carry `eventId` and `occurredAt`.

| Event | When | Payload | Main consumers | Note |
|---|---|---|---|---|
| `SlotsReserved` | A reservation set is committed | `subscriptionRef`, `cook`, `dates[]`, `kind` | M13, M15 | In module-breakdown section 5 |
| `SlotsReleased` | Slots returned (release, tentative expiry) | `subscriptionRef`, `cook`, `dates[]`, `reason` | M13, M15 | Same |
| `OrderGenerated` | An order is created (state PendingHold or Reassigning) | `orderRef`, `subscriptionRef`, `cook`, `serviceDate`, `state`, `orderSeq` (1), `flags[]` | M08 (must not act yet), M13, M15 | **Consumers must treat it as "exists", not "ready to deliver"** (4.7.5) |
| `OrderStateChanged` | Any transition, including those inside `MarkDateException` and `MoveMeal` | `orderRef`, `subscriptionRef`, `cook`, `serviceDate`, `fromState`, `toState`, `event`, `orderSeq`, `orderEventId`, `reasonCode?`, `occurredAt`, `receivedAt` | M08, M13, M15 | M08 builds tasks on a change to Scheduled. Per-order sequence (M05-P26) |
| `CapacityLow` | 4.2.9 | `cook`, `date`, `remainingNew`, `maximum`, `thresholdBps` | M13, M15 | |
| `OrderGenerationFailed` | A run or an item failed | `scope` (run or item), `date`, `runId`, `subscriptionRef?`, `reasonCode` | M13, M15 | |
| `OrderFlagged` | A flag (`MenuMissing`, `PickupPointMissing`) set on an order | `orderRef`, `flag`, `cook`, `serviceDate` | M13, M15 | **New**, Proposed (M05-P14, M05-P22) |

M05 publishes no `OutForDelivery`, `RiderAssigned` or `LowBalanceWarning` event.

### 6.4 Rules owned by M05
Keys are provisional. Values are Pending; none is set here. Added to M01's catalogue (spec 4.1.9) on approval. The catalogue already lists `order.generation_time` and `cook.prep_summary_time` as M05/M08. **Unit convention:** a rule that is a percentage is stored as integer **basis points** (10000 = 100 per cent) and its key ends in `_bps`.

| Key | Type | Initial value | Value status | Source |
|---|---|---|---|---|
| `order.generation_time` | time of day | none | Pending | DEC-057, G-29 |
| `cook.prep_summary_time` | time of day | none | Pending | DEC-057, G-29 |
| `capacity.low_threshold_bps` | integer basis points of the maximum | none | Pending | **New**, OR-02, [REF] Gap 15. Renamed from `capacity.low_threshold_percent` (audit item 28). Drives `CapacityLow` and the Limited band |

`launchCritical`: `order.generation_time`, `cook.prep_summary_time` and `capacity.low_threshold_bps`. Read-only use of `skip.cutoff` (M07), `leave.min_notice_days` (M03), `pickup.window` (M08). Technical settings (capacity upper limit, availability horizon, push interval, page sizes) are deployment configuration (M01-P8).

## 7. Interfaces

### 7.1 Provided (called by other modules)
All writing operations take an idempotency `key` and take part in the caller's unit of work when called from M06 checkout. Error codes are in 7.1.2; "Busy" is Transient, all others Permanent. Items marked "per date" are returned as lists; a refusal of a multi-date write leaves nothing changed.

#### 7.1.1 Operation table
| Operation | Parameters | Returns | Error codes | Allowed callers | Status |
|---|---|---|---|---|---|
| `Reserve` | `cook, dates[], subscriptionRef, snapshot, key, kind` (Firm, or Tentative with `expiresOn`) | reservationRef per date, or Failed with reason per date (Full, NotWorkingDay, CookUnavailable, TooLate, CapacityNotSet) | RuleNotSet, DuplicateReservation, InvalidRequest, IdempotencyConflict, Busy | M06 | Changed: `kind`. Replacement not callable (M05-P20) |
| `ReserveBatch` | `requests[], key` (each as `Reserve`) | as `Reserve`, whole batch | as `Reserve` | M06 | New (M05-P2) |
| `ConfirmReservations` | `subscriptionRef, dates[], snapshot, key` | confirmedDates | NoReservation, NotTentative, TentativeExpired, IdempotencyConflict | M06 | New |
| `Release` | `subscriptionRef, fromDate, reason, key` (SubscriptionEnded, MemberLeft, CookChanged, TentativeExpired) | releasedDates, keptDates with orderRef and state | InvalidReason, IdempotencyConflict, Busy | M06 (reasons except TentativeExpired); M05 expiry job | Parameters specified |
| `MarkDateException` | `subscriptionRef, dates[], kind, reason, key, orderPolicy = RefuseIfOrder or ApplyToOrder, sickDayGrant = false` | per date: previousMark, orderRef, cook, pricePaise, previousOrderState, orderState, holdMayExist | OrderAlreadyGenerated, OrderReadyNeedsGrant, OrderTooAdvanced, OrderTerminal, DateAlreadyMarked, GrantNotAllowed, KindNotAllowedForCaller, NoReservation, IdempotencyConflict, Busy | M07 (Skip, Pause), M11 (CookUnavailable, Unresolved) | Changed (M05-P10, P19). Kind `None` does not exist; clearing is `ClearDateException` |
| `ClearDateException` | `subscriptionRef, dates[], key` | clearedDates | OrderAlreadyGenerated, KindNotClearable, NoReservation, CallerNotAllowed, IdempotencyConflict | M07 only (M05-P33) | New |
| `SetDateAddress` | `subscriptionRef, date, address (snapshot or RevertToDefault), key` | reservation updated; orderRef and orderState if changed | NoReservation, DateExcepted, OrderTooAdvanced, OrderTerminal, InvalidAddress, IdempotencyConflict | M07 | Parameters specified |
| `UpdateSnapshot` | `subscriptionRef, fromDate, patch, key` | updatedDates | ForbiddenField, InvalidPatch, IdempotencyConflict | M06 | New |
| `GetReservation` | `subscriptionRef, date` | reserved (yes or no), reservationRef, kind, cook, mark, movedTo, address, orderRef, orderState | none | M07, M06, M11, M15 | New (M05-P18) |
| `ListReservations` | `cook?, dates[], includeExcepted = false, page` | rows as in 4.3.11 | InvalidRequest | M11, M15 | New. Replaces M11's `ListAffectedMeals` |
| `MoveMeal` | `subscriptionRef, date, newCook, newPrice (paise, price version ref), key` | replacementReservationRef, orderRef, orderState | CapacityGone, NewCookUnavailable, SameCook, NoReservation, NotMarkedCookUnavailable, MealNoLongerAffected, InvalidOrderState, IdempotencyConflict, Busy | M11 | New (M05-P20). Replaces M11's `MoveMeal` draft semantics |
| `GetAvailability` | `cook, dates[]` | per date: capacitySet, maximum, reserved, excepted, replacementUsed, remainingNew, remainingForReplacement, band | none | M11, M06, M15 | Changed (M05-P29) |
| `GetOrder` | `orderRef` | order with snapshot copy, pickup point, price, menu reference, flags, state, orderSeq, mark, last event | OrderNotFound | M06, M07, M08, M11, M12, M15 | In breakdown |
| `ListOrders` | `date, filter {states[], cooks[], subscriptionRef?, updatedAfter?}, projection (Hold, Delivery, Summary), page` | per order: orderRef, state, orderSeq, cook, serviceDate, subscriptionRef, memberRef; `Hold` adds price snapshot; `Delivery` adds pickup point (address, location, contact name and phone, note), address snapshot (address text, location, contact name, phone, drop instruction), consolidation key, flags; `Summary` adds cook ref and flags only. Default `states` = Scheduled, Ready, PickedUp, OutForDelivery | InvalidFilter, NotAllowedProjection | M06 (Hold), M08 (Delivery), M11 and M15 (Summary) | New (M05-P21) |
| `ListOrdersByState` | `date, state, page` = `ListOrders(date, {states = [state]}, Hold, page)` | as `ListOrders` | as `ListOrders` | M06 | Alias |
| `ListOrdersForDate` | `date, page` = `ListOrders(date, {all states}, Summary, page)` | as `ListOrders` | as `ListOrders` | M15 | Alias |
| `GetOrderEventHistory` | `orderRef, afterEventId?, limit?` | events in event-ID order (4.8.8) | OrderNotFound, UnknownEventId | M12, M15 | New (M05-P24) |
| `GetGenerationStatus` | `date` | NotRun, Running, Completed, CompletedWithErrors, counts | none | M06, M15 | New |
| `ListExpectedMeals` | `date, page` | reservations that would produce an order (memberRef, subscriptionRef, price, cook), excluding marks | none | M06 (low-balance warning) | New |
| `ListUpcomingMealRecipients` | `businessDate, page` | memberRefs and subscriptionRefs with a Firm live reservation and no mark; no address or diet | none | M13 | New, **FDE-Default, DEC-062 (X-19 ruled): assumes this, pending client validation**; read-only (M05-P28) |
| `TransitionOrder` | `order, event, payload, actor, occurredAt, key, expectedState?, override = false, reason?` | new state, orderSeq, orderEventId | OrderNotFound, InvalidTransition (current state), StateMismatch (current state), TerminalWins (recorded state), CallerNotAllowed, OverrideNotAllowedForEvent, ReasonRequired, IdempotencyConflict, Busy | M06, M08, M11 (events per 4.8), M15 (override), cook app (MarkReady) | Changed (M05-P25) |
| `GenerateOrders` | `date` | run summary | NotBeforeCutoff, NotWorkingDay, RuleNotSet, RunInProgress | M01 `Jobs` (M05's own job), Ops manual run | In breakdown |
| `GetPrepSummary`, `GetCookOrders` | `cook, date` | per 4.9 | NotOwner | Cook app, Ops | New |
| Cook use cases | `SetCapacityDefault(cook, max)`, `SetCapacityOverride(cook, date, max)`, `ClearCapacityOverride(cook, date)` | updated row | BelowReserved (with reserved count per date), PastDate, NotOwner | Cook app, Ops | Screens (not module-to-module) |

#### 7.1.2 Error codes
| Class | Codes |
|---|---|
| Transient (retry with the same key) | `Busy` (lock or serialisation timeout) |
| Permanent: request content | InvalidRequest, InvalidFilter, InvalidPatch, ForbiddenField, InvalidAddress, InvalidReason, NotAllowedProjection, IdempotencyConflict, RuleNotSet, ReasonRequired |
| Permanent: caller | CallerNotAllowed, KindNotAllowedForCaller, GrantNotAllowed, OverrideNotAllowedForEvent, NotOwner |
| Permanent: state | OrderAlreadyGenerated, OrderReadyNeedsGrant, OrderTooAdvanced, OrderTerminal, DateAlreadyMarked, DateExcepted, DuplicateReservation, NoReservation, NotTentative, TentativeExpired, KindNotClearable, InvalidTransition, StateMismatch, TerminalWins, InvalidOrderState, NotMarkedCookUnavailable, MealNoLongerAffected, CapacityGone, NewCookUnavailable, SameCook, OrderNotFound, UnknownEventId, NotBeforeCutoff, NotWorkingDay, RunInProgress, BelowReserved, PastDate |

#### 7.1.3 Order list contents for M08 (audit item 5)
The `Delivery` projection carries, per order: kitchen pickup point (address text, location, pickup contact name and phone, pickup note) copied from `M03.GetCook` (full) at generation; member's address snapshot (address text, location, contact name, contact phone, drop instruction); consolidation key (cook plus address, DEC-029); `orderSeq`, state and flags. It is the only M05 output that contains address and phone and is restricted by role (4.11.1).

### 7.2 Called by M05
M04 (`GetMenu(cook, date)`; `SetAvailabilitySummary`, a push, signature owned by M04), M03 (`IsCookAvailable(cook, date)`; **`GetCook(cook)` full subset**, M05-P22, M03-P12), M01 (`ConfigService`, `CalendarService`, `Clock`, `AuditService`, `EventPublisher`, `Idempotency`, `Jobs`, `Translations`, auth ports). **Not M02, M06, M07, M08, M09, M11, M12, M13, M14, M15** (module-breakdown 1.1, DEC-050). The M01 boundary check (M01 AC-22) fails the build on a call from M05 to M06 or M09.

### 7.3 Screens (cook app; admin app shell by M15)
Cook: capacity (default, overrides, reserved counts), tomorrow's orders with prep summary, mark ready. Ops (read, through M15): capacity and reservations by cook and date, orders by state, generation run history (M01 job history). All in English and Hindi. Layouts belong to a later plan.

### 7.4 External adapters
None. Maps, payment and notification providers are not touched.

## 8. Non-functional requirements

Targets are **Proposed** (architecture 12). Sizing basis: **assumes** 50 cooks and 2,000 subscribers, pending client validation (DEC-001): about 2,000 orders a day and about 40 per cook.

| Attribute | Target (Proposed) | Requirement |
|---|---|---|
| Capacity correctness | 0 over-allocations in concurrency tests (AC-01..AC-07) | BR-05, NFR-02, S1 |
| Reservation latency | One period reservation (about 22 dates) under 500 ms at the 95th percentile | architecture 12 |
| Group reservation | A group of 6 members on 6 cooks, 22 dates each, completes in one transaction without deadlock | architecture P1 |
| Order generation | One date (about 2,000 orders) in under 5 minutes; re-runnable | architecture 12, FR-16 |
| Transition | A valid transition is one conditional update plus one event row | P3 |
| Audit | Every capacity change, exception, manual transition and manual run audited in the same transaction | NFR-03 |
| Data protection | Cooks never see address or phone; snapshot access by role and ownership | NFR-04 |
| Availability | Generation and the hold step visible to Ops; late or failed runs raised | architecture 12, A8 |
| Language | Every M05 screen and error in English and Hindi | NFR-07 |
| Independence from provider outage | Generation and transitions need no external provider | architecture 10 |

## 9. Open gaps

| ID | Gap | Effect on this spec |
|---|---|---|
| G-06 | Capacity by diet type (Q11) | One number per date; reservation carries notes only |
| G-20 | Festival days when many cooks are unavailable | No special handling; `CapacityLow` and M11 only |
| G-28 | Cook lowers capacity or takes leave after reservation | Assumed by DEC-054 (4.1.4, 4.3.4); leave-notice value Pending (Q26) |
| G-29 | Daily timeline: generation, prep summary, pickup times; same-day redirect | Times are rules (6.4); redirect limit is M07's |
| G-31 | Slot release on skip, pause, leave | Assumed by DEC-055 (4.3.2); client to confirm resale (Q29) |
| G-32 | Renewal window and first claim | Assumed by DEC-056 (4.3.6); window value Pending (Q30) |
| G-37 | Holiday changed after reservation (M01) | Reserved slots on a date that becomes a holiday: no automatic effect; generation skips non-working days |
| R-05 | Whole-period reservation blocks cooks from reducing capacity | Mitigated by DEC-054, DEC-055 |
| G-27 | Retention of address and phone snapshots | Snapshot retention open |
| **NEW-M05-1** | Hold request location: no module may call M09 from the generation path except M06, M07, M08 | M05-P6; documented in M06-P2; report as a design note, not a contradiction |
| **NEW-M05-2** | Subscribing across a cook's booked leave days | 4.3.4 refuses such dates; customer must pick another cook or period; policy needs client |
| **NEW-M05-3** | A retry of a NotScheduled order after a top-up before prep summary time | Not supported (terminal); client to say if wanted |
| **NEW-M05-4** | Delivered synced after Ops cancelled (terminal state race) | Rejected by terminal-wins; Ops must repair by hand through M09 and M12 |
| **NEW-M05-5** | Cook has no menu for a date with orders | Order flagged `MenuMissing`; Ops policy (M04 interplay) needed |
| **NEW-M05-7** | The original cook becomes available again after a CookUnavailable mark (leave cancelled) | No clear operation (M05-P33); M11 closes the case by `MoveMeal` or Unresolved; client or FDE to say if the mark should be undoable |
| **NEW-M05-6** | New subscriptions after the freeze (starting tomorrow after 18:00) | Refused (M05-P4); the earliest start date is therefore two working days away |
| X-10 | [BKL] estimates low | Re-estimate M05 after Approval; scope exceeds C-04..O-07 |
| X-NEW-3 | architecture P3 state list differs from section 4.8 | M05-P5 |
| Q11, Q24, Q26, Q27, Q29, Q30 | Open | |

## 10. Acceptance criteria

Each is testable. "Fixed clock" means the test supplies `Clock`. Tests run against a real PostgreSQL. M03, M04 are stubs unless stated.

| ID | Criterion | Covers |
|---|---|---|
| AC-01 | **Concurrency, last slot.** A cook date with one slot left and 50 parallel `Reserve` calls from different subscriptions: exactly one succeeds, 49 fail Full, reserved equals the maximum | 4.2.3, S1 |
| AC-02 | **Concurrency, many.** A date with capacity 40 and 200 parallel reservations: exactly 40 succeed; reserved never exceeds 40 at any time (sampled) | 4.2.3, 6.2 (1) |
| AC-03 | **All or nothing.** A 22-date reservation where one date is full: no slot of any date is held; the failure lists exactly that date; reserved counts of the other 21 dates are unchanged | 4.2.1 |
| AC-04 | **Group batch.** `ReserveBatch` over 6 members and 6 cooks fails whole when one member's cook is full; no slot held. Two opposite-order group batches submitted in parallel complete without deadlock, each whole or not at all | M05-P2 |
| AC-05 | **Constraint is the last defence.** A direct update that sets reserved above maximum, or below zero, fails at the database even when application code is bypassed | 6.2 (1) |
| AC-06 | **Lowering vs reserving.** A concurrent `SetCapacityOverride` (lower) and `Reserve` on one date: either the reservation commits and the lowering is rejected with the reserved count, or the lowering commits and the reservation respects the new maximum; reserved never exceeds the maximum | 4.1.4, DEC-054 |
| AC-07 | Default change: refused when any existing future row without override would fall below its reserved count, with all offending dates listed; rows with an override are unaffected; applied when all pass | M05-P1 |
| AC-08 | Reserve refuses a Saturday, a public holiday (calendar), a date at or after its cutoff (fixed clock around 18:00 IST and the IST midnight), a date on which the cook is unavailable (stub), and a cook with no capacity set; each with its reason | 4.2.2, 4.2.4, M05-P4 |
| AC-09 | `skip.cutoff` NotSet: `Reserve` and `GenerateOrders` refuse | 4.2.4, 4.6.2, M01-P3 |
| AC-10 | Same key and request repeated: one reservation set; same key with a different request: conflict | 4.2.6 |
| AC-11 | `Release` returns slots for dates on or after the date, keeps dates with a non-terminal order and returns them; `SlotsReleased` published | 4.3.1, M05-P16 |
| AC-12 | Skip or Pause exception: the slot stays held, reserved unchanged, excepted raised; a new subscription cannot take it (Full), but a Replacement reservation succeeds up to (reserved minus excepted plus replacement used) < maximum and not beyond | 4.3.2, 4.3.5, M05-P8 |
| AC-13 | Tentative reservations count toward reserved; `ConfirmReservations` makes them Firm with the new price snapshot; the expiry job releases unconfirmed ones after the expiry date and they become reservable | 4.2.8, 4.3.6 |
| AC-14 | `GenerateOrders` for a date: creates one order per Firm reservation without a Skip or Pause mark; none for Tentative; none for a Saturday or holiday; orders carry the snapshot, price, address override and menu reference | 4.6.3, BR-16 |
| AC-15 | A cook unavailable on the date: orders are created in Reassigning; a missing menu: order created with the flag and `OrderFlagged` published | 4.6.3, M05-P14 |
| AC-16 | Re-running `GenerateOrders` for a date produces no new or changed orders; running after fixing a failed item adds only that order; two simultaneous runs of one date: one runs | 4.6.4, M01 4.5.14 |
| AC-17 | `GenerateOrders` before the cutoff instant is refused and publishes `OrderGenerationFailed` | 4.6.2, M05-P7 |
| AC-18 | A price change in M04 after reservation leaves the order's price unchanged; `UpdateSnapshot` changes address for future dates without orders and does not change orders already generated | 4.4.4, 4.3.9, DEC-012 |
| AC-19 | **State machine, table-driven.** Every (from, event) pair outside the table in 4.8 is rejected and changes nothing; every pair in the table succeeds for an allowed caller and is rejected for any other caller | 4.8, [BKL] O-05 |
| AC-20 | Every valid transition writes one order event with actor, role, occurred-at, received-at, reason; the application role cannot update or delete order events | 4.8.2, 6.2 (6) |
| AC-21 | Terminal wins: Delivered after Cancelled is rejected with the recorded state; the same Delivered command repeated returns the stored result; two parallel conflicting terminal commands: exactly one wins | 4.8.3, M05-P15 |
| AC-22 | A rider's occurred-at older than received-at is stored as both; the order event keeps both | 4.8.2 |
| AC-23 | **Skip versus generation race.** `MarkDateException` and `GenerateOrders` run in parallel for one reservation: afterwards either no order exists or the order is Skipped, never an active order for a skipped date | 4.5.3, 6.2 (8) |
| AC-24 | **Integration with M06 and M09.** `HoldPlaced` moves PendingHold to Scheduled; `HoldFailed` to NotScheduled and the slot stays reserved; a skip arriving between the hold and the transition results in no money held (M09 AC-14) and the order Skipped | 4.5.4, 4.7 |
| AC-25 | `GetPrepSummary` counts Scheduled and later orders, lists diet notes and allergy lines by order number only, shows PendingHold separately and marks itself provisional until the hold step completes; it contains no address, phone or name | 4.9, M05-P12 |
| AC-26 | MarkReady by the owning cook succeeds from Scheduled; by another cook is rejected; a rider PickedUp from Scheduled succeeds | 4.9.5, 4.8 |
| AC-27 | The push job writes the availability summary to a fake M04 after a change; a failing M04 leaves the changed mark and retries; a reservation never fails because M04 fails | 4.10, M05-P9 |
| AC-28 | `CapacityLow` is published when remaining falls to or below `capacity.low_threshold_bps`; none when `capacity.low_threshold_bps` is NotSet; the launch-readiness report lists the rule | 4.2.9 |
| AC-29 | Generating about 2,000 orders across 50 cooks completes in under 5 minutes in staging-like data | Section 8 |
| AC-30 | The module-boundary check fails the build if M05 calls M06, M07, M09 or any module outside its call list (M01 AC-22) | 7.2, DEC-050 |
| AC-31 | Every M05 screen string renders in English and Hindi | NFR-07 |
| AC-32 | A reservation made around the IST date change with a fixed clock uses the IST business date for every cutoff and generation decision | M01 4.2.6 |
| AC-33 | `GetReservation(subscriptionRef, date)` returns reserved, cook, mark, address and the order reference and state when an order exists; no reservation returns `reserved = no` | 4.3.10, M05-P18 |
| AC-34 | `MarkDateException(Skip)` on a date with an order and the default policy is refused whole with `OrderAlreadyGenerated`, listing order references and states, changing nothing (also when only one of several dates has an order) | 4.3.3, M05-P19 |
| AC-35 | **Table-driven.** `MarkDateException(Skip or Pause, ApplyToOrder)` moves PendingHold, Scheduled and Reassigning orders to Skipped; Ready is refused `OrderReadyNeedsGrant` without and accepted with `sickDayGrant` from an Ops actor; the grant from a non-Ops actor is `GrantNotAllowed`; PickedUp and OutForDelivery give `OrderTooAdvanced`; terminal states give `OrderTerminal`; the result states `holdMayExist` | 4.3.3 |
| AC-36 | `ClearDateException` clears Skip and Pause before generation and restores `excepted`; with an order it is refused `OrderAlreadyGenerated`; for CookUnavailable or Unresolved `KindNotClearable`; kind `None` does not exist; only M07 may call it (M05-P33) | 4.3.7 |
| AC-37 | `SetDateAddress` changes the address of one date on the reservation and on an order in PendingHold to Reassigning; `RevertToDefault` restores the base address; refused with `OrderTooAdvanced` from PickedUp, `DateExcepted` for a skipped date | 4.3.8 |
| AC-38 | **MoveMeal.** After `MarkDateException(CookUnavailable)`, `MoveMeal` creates the Replacement reservation, raises replacement used at the new cook, leaves reserved unchanged, moves a Reassigning order to PendingHold with new cook, price and pickup point, and publishes `OrderStateChanged`; `CapacityGone`, `NewCookUnavailable`, `MealNoLongerAffected` (meal skipped meanwhile) and `NotMarkedCookUnavailable` are returned as stated; two parallel `MoveMeal` calls for the last replacement slot: exactly one succeeds | 4.3.5, M05-P20 |
| AC-39 | `MarkDateException(Unresolved, ApplyToOrder)` cancels an existing order with reason NoReplacement and makes generation produce no order when none exists | 4.3.3 |
| AC-40 | `ListReservations` omits Skip, Pause, Unresolved and moved rows unless `includeExcepted`, includes CookUnavailable rows not yet moved, carries price, tag IDs, allergen IDs and address, and covers all cooks when `cook` is omitted | 4.3.11 |
| AC-41 | `GetAvailability` returns `remainingNew` and `remainingForReplacement`; with a skipped held slot `remainingForReplacement` is greater than `remainingNew` by one | 4.10.3, M05-P29 |
| AC-42 | `ListOrders` with projection `Delivery` returns pickup point (address, contact), address snapshot with contact and drop instruction and the consolidation key; with the default filter it omits Reassigning orders, which appear when asked for by state; the `Hold` projection contains no address; a cook cannot call it | 7.1.3, 4.8.9, M05-P21, P22 |
| AC-43 | `GetOrderEventHistory` returns events in event-ID order with occurredAt and receivedAt; with `afterEventId` only later events; unknown ID gives `UnknownEventId` | 4.8.8 |
| AC-44 | `TransitionOrder` with a wrong `expectedState` returns `StateMismatch` and changes nothing; `override = true` without reason gives `ReasonRequired`, from a non-Ops actor `CallerNotAllowed`, for an event not marked gives `OverrideNotAllowedForEvent`; a valid override is audited | 4.8.4, 4.8.5, M05-P25 |
| AC-45 | `orderSeq` of an order is 1 at generation and rises by exactly 1 per transition with no gap; every `OrderStateChanged` carries it and the order event ID | 4.8.7, M05-P26 |
| AC-46 | A snapshot with diet tag IDs and allergen IDs is copied to the order; `GetPrepSummary` counts per tag ID and allergen ID and still shows no address, phone or name; `UpdateSnapshot` can change the IDs for future dates | 4.4.2, 4.9.1, M05-P23 |
| AC-47 | The pushed summary has band Full at zero remaining, Limited at or below `capacity.low_threshold_bps` of the maximum, otherwise Open; with the threshold NotSet no Limited band | 4.10.1, M05-P27 |
| AC-48 | `ListUpcomingMealRecipients(D)` returns exactly the members with a Firm live reservation and no mark on D, and contains no address or diet data | M05-P28 |
| AC-49 | Generation for a moved meal creates the order at the new cook from the Replacement reservation, in PendingHold, with that cook's pickup point; an unmoved CookUnavailable meal creates a Reassigning order | 4.6.3, M05-P30 |
| AC-50 | Generation reads `M03.GetCook` once per cook and copies the pickup point; with M03 failing the order is created with `PickupPointMissing` and `OrderFlagged` is published | 4.6.3, M05-P22 |
| AC-51 | A caller using a kind it does not own (M07 with CookUnavailable, M11 with Skip) is refused `KindNotAllowedForCaller` | 4.3.3 |
| AC-52 | The `MarkDateException` result for a date with an order contains `orderRef`, `cook`, `pricePaise` (equal to the order's price snapshot), `previousOrderState`, `orderState` and `holdMayExist`; for a date without an order none of the order fields is present | 4.3.3, M05-P32 |
| AC-53 | `ClearDateException` by a caller other than M07 is `CallerNotAllowed`; there is no operation that clears a CookUnavailable or Unresolved mark: after a CookUnavailable mark the date ends only by `MoveMeal` or an Unresolved mark, and an Unresolved mark rejects every later mark except a repeat of itself | 4.3.7, M05-P33 |
| AC-54 | An order that moves Scheduled to Reassigning publishes `OrderStateChanged(toState = Reassigning)`; `ListOrders` with the default filter no longer returns it; after `MoveMeal`, `HoldPlaced` it returns again with the new cook and pickup point and `OrderStateChanged(toState = Scheduled)` is published | 4.8.9, M05-P34 |
| AC-55 | **Replacement sequence.** With a fake M11: `ListReservations`, `MarkDateException(CookUnavailable, ApplyToOrder)`, `GetAvailability`, `MoveMeal` run in that order for a meal with an order and for a meal without one, ending in `PendingHold` (order) or a Replacement reservation used by generation (no order); the no-replacement path `MarkDateException(Unresolved, ApplyToOrder)` cancels the order (reason NoReplacement) or closes the reservation so that generation makes no order, and returns `holdMayExist` | 4.3.12, M05-P35 |

## 11. Traceability

| Source or requirement | Spec section | Acceptance |
|---|---|---|
| FR-12, DEC-015, [BKL] C-04 | 4.1, 5.1 | AC-06, AC-07 |
| FR-17, BR-05, NFR-02, DEC-016, [BKL] O-03, architecture P1 | 4.2 | AC-01..AC-05, AC-08..AC-10 |
| DEC-054 (G-28) | 4.1.4, 4.3.4 | AC-06, AC-07 |
| DEC-055 (G-31) | 4.3.1, 4.3.2, 4.3.5 | AC-11, AC-12 |
| DEC-056 (G-32) | 4.2.8, 4.3.6 | AC-13 |
| FR-16, BR-16, DEC-018, [BKL] O-01, architecture P4 | 4.6 | AC-14..AC-17, AC-32 |
| DEC-051, DEC-052 | 4.7, 4.8 | AC-24 |
| [BKL] O-05, architecture P3 | 4.8 | AC-19..AC-22 |
| [BKL] O-07 (edge cases) | 10 | AC-08, AC-16, AC-17, AC-23, AC-32 |
| UR-K1, [BKL] C-05, C-06 | 4.9 | AC-25, AC-26 |
| DEC-050, module-breakdown 3 (M04 push) | 4.10, 7.2 | AC-27, AC-30 |
| BR-06, DEC-017, DEC-040 | 4.3.4, 4.3.5, 4.8 | AC-12, AC-15, AC-19 |
| OR-02 capacity risk | 4.2.9 | AC-28 |
| NFR-04 | 4.4.3, 4.9.3 | AC-25 |
| Audit items 2, 5, 6, 10, 12, 14, 16, 17, 19, 26, 28 | 4.3.3 to 4.3.12, 4.6.3, 4.8, 4.10, 6.3, 6.4, 7.1 | AC-33..AC-55 |
| M05-P18..P35 | 3.2 | AC-33..AC-55 |

[BKL] coverage: C-04 (4.1), C-05 (4.9), C-06 (4.9.5), O-01 (4.6), O-03 (4.2), O-05 (4.8), O-07 (section 10). Not in [BKL]: tentative and replacement reservations, release, exceptions, hold-step support, snapshot updates, availability push, order events (X-10).

Notes for the registers (not edited here): **X-NEW-3** architecture P3 lists Paused and Reassigned as states and has no PendingHold or NotScheduled; section 4.8 differs (M05-P5).

## 12. Approval

| Item | State |
|---|---|
| FDE review | **Pending. Stop here for review** |
| M05-P1..P35 | Proposed; to be approved, changed or rejected by the FDE |
| New and changed operations (7.1) | Proposed; update module-breakdown section 3 on approval |
| New event `OrderFlagged` | Proposed; add to module-breakdown section 5 |
| New rule `capacity.low_threshold_bps` | Proposed; add to M01 catalogue (4.1.9) |
| Order state list (4.8) | Proposed; replaces architecture P3 list on approval |
| New gaps NEW-M05-1..7; conflict X-NEW-3 | To be added to the registers (provisional IDs) |
| Client validation | Not started. Every flagged item above is unvalidated |
| After approval | Update `docs/05-traceability/matrix.md`; record decisions; update module-breakdown M05 scope; then M06 |

### Changes after cross-spec audit (2026-12-17)
Source: `_cross-spec-audit.md`. All additions are Proposed (M05-P18..P31); none is a decision, and nothing is client-validated.
- **Item 2 (M07):** `GetReservation`; `MarkDateException` with `orderPolicy`, `sickDayGrant`, whole-call atomicity and the refusal codes `OrderAlreadyGenerated`, `OrderReadyNeedsGrant`, `OrderTooAdvanced`, `OrderTerminal`; kind `None` removed; `ClearDateException` refusal rules; `SetDateAddress` signature and refusals; skip is no event of `TransitionOrder`.
- **Item 5 (M08):** `ListOrders` with projections; pickup point and contact on the order from `M03.GetCook` (edge M05 to M03 `GetCook` added to 7.2); address snapshot with contact and drop instruction; consolidation key; Reassigning orders exposed only by explicit state filter, with a Proposed recommendation that M08 creates no deliverable task for them.
- **Item 6 (M11):** one protocol, `MoveMeal`; `Reserve(kind=Replacement)` made internal; `ListReservations` replaces `ListAffectedMeals`; `GetAvailability` returns replacement-eligible slots; `Unresolved` handling and the cancel path; state names Reassigning then PendingHold; M11 calls `MarkDateException(CookUnavailable)`.
- **Item 10 (M13):** `ListUpcomingMealRecipients`, **FDE-Default, DEC-062 (X-19 ruled): assumes this, pending client validation**.
- **Item 12:** M05 maps slots to Open, Limited, Full; threshold key `capacity.low_threshold_bps`.
- **Item 14:** structured diet tag IDs and allergen IDs in the snapshot.
- **Item 16:** `GetOrderEventHistory`. **Item 17:** `ListOrdersForDate` alias; `expectedState`, `override`, `reason` on `TransitionOrder`.
- **Item 19:** `orderSeq` and full event payloads. **Item 26:** `OutForDelivery` marked optional.
- **Item 28:** rule renamed `capacity.low_threshold_bps` (basis points).
- **Item 21 (edges):** M13 to M05 read and M05 to M03 `GetCook` need adding to module-breakdown 1.1 (M13 edge **Proposed, pending X-19**).
- Acceptance criteria AC-33..AC-51 and the traceability rows were added; AC-28 renamed key.

### Phase 1 provider alignment (2026-12-17, second pass)
All additions are Proposed (M05-P32..P35); none is a decision and nothing is client-validated. M05 makes no call to M06, M07, M08, M09, M11, M12, M13, M14 or M15.
- **Item 2 (M07):** result of `MarkDateException` carries `cook` and `pricePaise` (M05-P32, so M07 can supply the amount to M09); refusal-versus-apply summary in 4.3.3; clearing rule per kind, M07 only, none for CookUnavailable or Unresolved (M05-P33, NEW-M05-7); NotScheduled takes a mark without a transition (4.8 row 5).
- **Item 5 (M08):** only Scheduled and later orders are handed to M08; `OrderStateChanged(toState = Reassigning)` lets M08 hold or cancel an existing task (M05-P34).
- **Item 6 (M11):** one call sequence and a name map from the M11 draft (`ListAffectedMeals`, `Reassigned`, `TransitionOrder(NoReplacement)`) to M05 (4.3.12, M05-P35).
- **Items 12, 14, 16, 17, 19, 28:** already in 4.3 to 4.10, 6.3, 6.4, 7.1 (M05-P24..P27); verified, not changed.
- Acceptance criteria AC-52..AC-55 added.
