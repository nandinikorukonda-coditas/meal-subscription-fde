# Module Spec: M11 Cook Replacement

Status: **Draft** (written 2026-12-17, awaiting FDE review). Not Approved. Not client-validated. No application code may be written from this spec until it is Approved (CLAUDE.md rule 4).
Depends on (calls): M05, M03, M04, M09, M01 (DEC-050, `module-breakdown.md` 1.1; M01 is the foundation every module calls). Nothing calls M11 except the front ends and M15 (reads and Ops actions). Events from M11 create no dependency.
Roles: Cook (accepts or declines offers), Customer (the member whose meal is affected; approves a higher price), Ops (fallback, manual open, unresolved decisions), Finance (reads audit and postings only).
Sources: [CALL] 00:02:14, 00:02:27; [REF]; [BKL] O-04, O-06. Registers in `docs/02-registers/`. Parent documents: `module-breakdown.md` section 3 (M11), 4 (O15), 4.1, 5; `architecture.md` (P1, P3, P8, 9.3); M01 spec (`docs/04-specs/M01-platform-foundation.md`).

## 0. How to read this spec

### 0.1 Flagging convention
Every User-Decision or FDE-Default this spec relies on is written "**assumes X, pending client validation (DEC-nnn)**". Nothing in the decision log is client-validated.

### 0.2 Status labels used inside this spec
| Label | Meaning here |
|---|---|
| (DEC-nnn) with the flag | Taken from the decision log, status as in section 3.1 |
| **Proposed (M11-Pn)** | A design choice made in this spec that no source or decision states. It is **not** a decision until the FDE approves this spec. Listed in section 3.2 |
| Pending | Needs a client or FDE answer. Behaviour is configurable or provisional |
| **Needed (see 7.2)** | An operation of another module that this spec relies on and that is not named, or differs, in `module-breakdown.md` section 3 |

### 0.3 What this spec does not contain
No code, no table definitions, no API contracts, no screen layouts, no provider names.

## 1. Purpose and responsibility

When a cook cannot cook, M11 finds another cook, keeps the promise of a lunch (BR-06), or fails safely with a refund and compensation (DEC-017). It is a **time-boxed workflow** (architecture P8): a case per affected meal, offers with timers, a customer approval when the replacement costs more, an Ops fallback, and a final "unresolved" outcome.

**In scope**
- Finding affected meals when a cook becomes unavailable (leave, same-day report, Ops pause or deactivation).
- Compatible-cook search: diet and allergens, capacity, menu for the date, price, reach.
- Offers to cooks with a time limit; accept or decline; expiry run by the worker.
- Customer approval when the replacement price is above the original (DEC-040).
- Ops fallback (OR-03): manual offer, manual assignment, mark unresolved.
- The unresolved outcome: refund of the meal and compensation requested from M09 (DEC-017).
- Case history, audit and events.

**Not here**
- Cook leave records and cook status (M03), including `leave.min_notice_days`.
- Slot arithmetic and orders (M05): M11 asks M05 to move a meal.
- Posting money (M09): M11 requests a hold change, a hold release and a compensation posting.
- Menu and price data (M04). Cook search ranking (M04, M14 inputs).
- Complaints and fault-based compensation (M12). Unresolved-case compensation is not a complaint.
- Festival days when many cooks are out (G-20): no special handling.
- Notification delivery (M13). M11 publishes events.

## 2. Requirements covered

| ID | Requirement | Source | Status | How M11 covers it |
|---|---|---|---|---|
| FR-15 | Automatic cook replacement | CALL 00:02:14, 00:02:27 | Confirmed-Client (need) | 4.2..4.5, workflows 5.1..5.5 |
| FR-14 (flow part) | Cook marks unavailable or books leave; replacement flow | CALL 00:02:14 | Confirmed-Client (need) | 4.1 (what opens a case); M03 owns the leave record |
| BR-06 | Lunch guaranteed every working day | CALL 00:02:04 | Confirmed-Client | Purpose; 4.6 for the failure path |
| OR-03 | Ops fallback when no cook accepts | BKL O-06 | FDE-Default | 4.5 |
| UR-K2 | Cook accepts or declines reassignment in a time limit | DEC-040 | FDE-Default | 4.4 |
| BR-05 (supporting) | Never assign beyond capacity | CALL 00:01:51 | Confirmed-Client | 4.3.3, 4.4.2: capacity only through M05 |
| BR-12, BR-13 (supporting) | Fault-based compensation; no automatic charge-back | CALL 00:03:36; REF Gap 12 | Confirmed-Client; FDE-Default | 4.6.4: compensation is a Dabba cost; no charge to the cook |
| BR-04 (supporting) | Customer pays only for what they get | CALL 00:01:19 | Confirmed-Client | 4.2.4 (lower price), 4.6 |
| BR-16 (supporting) | Working days | DEC-018 | User-Decision | 4.1.3 |
| NFR-07 (supporting) | English and Hindi | DEC-006 | User-Decision | All cook, customer and Ops text |
| NFR-03 (supporting) | Audit of orders and overrides | [REF] 7.1 | Proposed | 4.8 |
| NFR-10 (supporting) | Rules as runtime configuration | DEC-047 | FDE-Default | 4.9 |

Backlog covered: O-04 "Cook-cancel auto-reassignment" (4.1..4.4), O-06 "Reassignment accept/decline and ops fallback" (4.4, 4.5). Not in [BKL]: customer approval for a higher price (DEC-040, X-10), unresolved outcome with money (4.6), timers and sweeper (4.7), scan job (4.1).

## 3. Decisions relied on

### 3.1 Decision-log items
| DEC | Decision (short) | Status | Flag | Used in |
|---|---|---|---|---|
| DEC-040 | Auto-search a compatible cook with capacity; price at or below original auto-accepted; higher needs customer approval; cook accepts or declines in a time limit; then Ops | FDE-Default | **assumes** this, pending client validation | Whole spec |
| DEC-017 | No replacement available: refund the meal plus compensation | User-Decision | **assumes** this, pending client validation | 4.6 |
| DEC-008 | Cook reports unavailability in the app, or books leave in advance | User-Decision | **assumes** this, pending client validation | 4.1 |
| DEC-054 | A cook cannot lower capacity below reserved count; planned leave needs minimum notice (rule, Pending); leave or same-day unavailability on reserved dates opens replacement cases | FDE-Default | **assumes** this, pending client validation | 4.1 |
| DEC-055 | Slots of a skipped or paused date stay held and are not resold; on that date they may be used by replacement cases (M05 `GetAvailability.remainingForReplacement`) | FDE-Default | **assumes** this, pending client validation | 4.2.1, 4.3.3 |
| DEC-051 | Hold at order generation; released if the meal is replaced (M09 `ReplaceHold`) or cancelled | User-Decision | **assumes** this, pending client validation (Q23) | 4.4.4, 4.6 |
| DEC-052 | A hold that fails for lack of funds leaves the order NotScheduled (no meal to cook) | User-Decision | **assumes** this, pending client validation | 4.4.2, M11-P18 |
| DEC-010 | Ops pauses or deactivates cooks manually | User-Decision | **assumes** this, pending client validation | 4.1.1 |
| DEC-011 | One fixed menu per day, no dish choice | User-Decision | **assumes** this, pending client validation | 4.2.4: the customer receives the replacement cook's menu of the day |
| DEC-009 | Customer picks the cook; ranking only orders the list | User-Decision | **assumes** this, pending client validation | 4.3 (order from M04) |
| DEC-012 | Price changes apply to future periods only | User-Decision | **assumes** this, pending client validation | 4.2.4: replacement price is the candidate's price on the date |
| DEC-016 | Slots reserved for the whole period | User-Decision | **assumes** this, pending client validation | 4.1 (reservations are what is affected) |
| DEC-018 | Working days | User-Decision | **assumes** this, pending client validation | 4.1.3 |
| DEC-019 | Meals and orders are member-level | User-Decision | **assumes** this, pending client validation | 4.1.2 |
| DEC-047 | Rules as runtime configuration | FDE-Default | **assumes** this, pending client validation | 4.9 |
| DEC-050 | Dependency rules; M11 calls M05, M03, M04, M09 | User-Decision | **assumes** these rules, pending client validation | Section 7 |
| DEC-001 | 50 cooks, 2,000 subscribers | User-Decision | **assumes** this scale, pending client validation | Section 8 |

### 3.2 Decisions made inside this spec (Proposed, for the FDE to approve or change)
None is in the decision log. They keep the spec complete.

| ID | Proposal | Reason |
|---|---|---|
| M11-P1 | A **case** is one affected meal (one reservation on one date for one member). Offers to the same candidate cook for the same date are shown together to the cook but answered one by one | Meals differ in diet, price and state, so each needs its own outcome. A cook out for a day may affect about 40 meals (architecture 1.1) |
| M11-P2 | Cases are found by a **pull**: the job `m11.scan` asks M05 (`ListReservations`) and M03 (`GetUnavailableDates`); the M03 events `CookUnavailable`, `CookLeaveBooked`, `CookStatusChanged`, `CookLeaveCancelled` (M03 names) only trigger an earlier scan. The M05 events `OrderGenerated` (state Reassigning) and `OrderStateChanged` (M05 names) may also trigger a re-check. Correctness never depends on an event | DEC-050 and M01 4.5.5: events are notifications, not a channel for state change. architecture 9.3 draws "event -> M11 opens cases"; see conflict E1 |
| M11-P3 | Candidates are taken in the order **M04 `SearchCooks(location, filters, forDate = D, paging)` returns them** (M04 owns ranking and new-cook exposure, DEC-009; ordering as of D, audit item 30), with two groups: first all candidates priced **at or below** the original price, then the higher-priced ones, cheapest first | The price rule of DEC-040 needs an order to ask in. Ranking is not decided here |
| M11-P4 | **One active offer per case**, sequential. Maximum offers per case is a rule (`replacement.max_offers`, Pending) | Avoids two cooks accepting the same meal. Cost: slower than parallel offers; time limit and `replacement.final_decision_time` bound it |
| M11-P5 | When only higher-priced candidates remain, the **customer is asked once** to approve a price ceiling (the cheapest higher price). A yes covers later candidates at or below that ceiling. The customer is asked **before** the cook is offered, never after the cook accepts. If the customer declines or does not answer, higher-priced candidates are dropped and the case is escalated | Avoids holding a cook's slot while waiting for the customer. A single ask limits the customer's burden. DEC-040 names the approval but not its timing |
| M11-P6 | When the replacement is **cheaper**, the customer is charged the replacement's price (the price snapshot moves with the meal). When equal, no change | BR-04. DEC-040 "auto-accepted" does not say what the customer pays |
| M11-P7 | A higher price is never waived by Ops: without customer approval Ops cannot assign a higher-priced cook. Who pays the difference if the customer refuses is not offered (Q12) | DEC-040 requires customer approval; Q12 asks who pays extra and is open |
| M11-P8 | A case opens when the date is within `replacement.lead_working_days` working days ahead. The scan job moves the horizon forward each day | A long leave (or a deactivated cook, DEC-010) must not open hundreds of cases on day one. Value Pending |
| M11-P9 | At `replacement.final_decision_time` on the meal date, every case still not resolved becomes **Unresolved** automatically (refund plus compensation). If the compensation rule is NotSet the case stays Escalated and an alert says so | Holding customers in limbo past lunch is worse. DEC-017 defines the outcome. Value Pending |
| M11-P10 | Ops fallback has three actions: manual offer to a chosen cook, **manual assignment** (the cook agreed by phone; Ops records it), and mark Unresolved. Manual assignment still passes capacity (M05), allergen and diet checks and the price rule | BKL O-06 says only "alert ops". Ops needs concrete actions |
| M11-P11 | The compensation for an unresolved case is a rule owned by M11, `replacement.unresolved_compensation` (money, Pending), not a row of M12's `compensation.tiers` | DEC-017 says "compensation" without an amount; DEC-041 tiers belong to complaints. See conflict E3 |
| M11-P12 | If the cook becomes available again (leave cancelled, status restored) before a replacement is **accepted**, the case is Cancelled and offers are withdrawn. An accepted replacement stays. M05 has no operation that clears a CookUnavailable mark (`ClearDateException` refuses it, `KindNotClearable`), so the M05 mark and a Reassigning order stay until Ops acts (NEW-M11-8) | A replacement already confirmed with another cook and customer must not flip |
| M11-P13 | A skip or pause by the member (M07) on an affected date cancels the case (the meal is no longer needed). M05 lets M07's Skip or Pause replace M11's CookUnavailable mark (M05 4.3.3); M11 learns it from the scan (the row leaves `ListReservations`), from `GetReservation`, or from `MealNoLongerAffected` / `DateAlreadyMarked` on its next M05 call | The slot stays held (DEC-055); no replacement needed |
| M11-P14 | Compatibility fails **closed**: M04 `CheckMenuCompatibility` answering anything other than `Compatible` (`Incompatible`, `Unknown` for no published day, or the errors `UnknownCook`, `UnknownTag`) means not compatible. A menu day whose allergen declaration is `NoneDeclared` is accepted as declared (M04 returns it as `declaredNone`; the cook declared it) | Allergy risk (FR-06). Cost: fewer candidates |
| M11-P15 | New events: `ReplacementCaseOpened`, `ReplacementApprovalRequested`, `ReplacementEscalated`, `ReplacementCancelled` | OR-03 and the customer approval need Ops and customer notifications; module-breakdown 5 has three events only |
| M11-P16 | New rules owned by M11 (4.9): `replacement.customer_approval_time_limit`, `replacement.max_offers`, `replacement.lead_working_days`, `replacement.final_decision_time`, `replacement.unresolved_compensation` | Times and amounts are rules (architecture P4, P5) |
| M11-P17 | An offer expires at the earlier of (offered at + `replacement.offer_time_limit`) and `replacement.final_decision_time` of the meal date | An offer must not outlive the decision time |
| M11-P18 | **Hold failure after the move.** M05's protocol moves the meal first (`MoveMeal`, order in `PendingHold`) and then M09 `ReplaceHold`. If `ReplaceHold` returns `InsufficientFunds` (a result, not an error), M11 calls `TransitionOrder(HoldFailed)` (order NotScheduled, DEC-052), calls `ReleaseHold(orderRef, CANCELLED, key)` for any earlier hold that `ReplaceHold` left Placed, and the case is Resolved (the replacement cook is booked; the customer is notified by M09's `HoldFailed` event). The customer wallet is pre-checked with `GetBalance` (advisory) to make this rare | M05 4.3.12 fixes the order of calls; nothing in M05 or M09 lets M11 undo a move (NEW-M11-9) |
| M11-P19 | **M03 reason codes map to decisions** (4.1.1): every unavailable reason except `NotWorkingDay` opens a case; `NotWorkingDay` opens none | Audit item 13 |
| M11-P20 | **The case opening writes to M05.** Opening a case calls `MarkDateException(CookUnavailable, ApplyToOrder)` (M05 4.3.4), so that the order (if any) is `Reassigning` and `MoveMeal` is allowed later | M05 4.3.4 and 4.3.12 step 2 |

**On approval,** the FDE should record M11-P1..P20 as decisions.

## 4. Business rules

### 4.1 What opens a case (FR-14, FR-15, DEC-008, DEC-054)
**Assumes** cooks report unavailability or book leave, Ops can pause or deactivate cooks, and leave or same-day unavailability on dates with reserved slots opens replacement cases, pending client validation (DEC-008, DEC-010, DEC-054).

4.1.1 **Causes (audit item 13, M11-P19).** A cook is **not available** on date D when M03 says so: `IsCookAvailable(cook, D)` is false (or `GetUnavailableDates` lists D) with the primary `reason` from M03's single list (M03-P17; precedence NotWorkingDay, Deactivated, Paused, NotActive, LeaveBooked, SameDayUnavailable). M11 maps each code:

| M03 reason | M11 decision | Case `cause` |
|---|---|---|
| `LeaveBooked` | Open a case | LeaveBooked |
| `SameDayUnavailable` | Open a case | SameDayUnavailable |
| `Paused` | Open a case (DEC-010) | Paused |
| `Deactivated` | Open a case (DEC-010) | Deactivated |
| `NotActive` (not Active on that date: Draft, Submitted, Rejected, not yet activated) | Open a case (the cook cannot cook the reserved meal) | NotActive |
| `NotWorkingDay` | **No case.** M11 only scans working days; if M03 returns it for a date the calendar called a working day, the run records a discrepancy and opens nothing | none |

An Ops-opened case (4.1.5) has cause OpsManual. When M03 lists several `reasons`, the primary `reason` decides the cause. For a **candidate** cook any reason (including `NotWorkingDay`) means not available (4.2.1). The former M11 names StatusPaused, StatusDeactivated and the retired M03 names OnLeave and SameDayReport are not used.
4.1.2 **Affected meals.** For a cook and dates, M05 `ListReservations(cook?, dates[], includeExcepted = false, page)` returns the Held reservations that are not marked Skip, Pause or Unresolved and not already moved; rows marked CookUnavailable and not yet moved are included (M05 4.3.11). Per row: `reservationRef`, `subscriptionRef`, `memberRef`, `date`, `mark`, `orderRef`, `orderState`, price snapshot, `dietTagIds`, `allergenIds`, diet notes text, address text and location. Each row gets one case (M11-P1). A meal may have an order already (generated after the cutoff, DEC-051; or generated as `Reassigning`, M05 4.6.3) or only a reservation (a future date). M11 handles both; the difference is in 4.4.4 and 4.6.
4.1.3 **Horizon (M11-P8).** Only dates D that are working days (`CalendarService.isWorkingDay`) and not later than `CalendarService.addWorkingDays(today, replacement.lead_working_days)` are processed. `replacement.lead_working_days` is **Pending** and launch-critical; with it NotSet the scan processes only today and the next working day and records "rule not set" in the run.
4.1.4 **Scan job (M11-P2).** `m11.scan` runs through `Jobs` at a schedule (technical setting; its time of day is a rule left to the FDE) and on demand when a trigger event arrives or Ops opens a case. For the dates in the horizon it calls M05 `ListReservations(dates[])` with `cook` omitted (all cooks, paged), groups the rows by cook, asks M03 `GetUnavailableDates(cook, from, to)` once per cook, and calls `OpenCase` for the unavailable dates (4.1.1). **Opening a case** (`OpenCase`, M11-P20) calls M05 `MarkDateException(subscriptionRef, [date], CookUnavailable, reason = cause, key, orderPolicy = ApplyToOrder)`: a reservation is marked and an existing order moves to `Reassigning` (M05 4.3.4, 4.3.12 step 2). Outcomes: success (the same mark repeated is a success), then the case is created; `DateAlreadyMarked` (the member skipped or paused meanwhile, or Unresolved) or `NoReservation`: no case; `OrderTooAdvanced` (PickedUp or OutForDelivery) or `OrderTerminal`: no case, and the run records an alert for Ops; `Busy`: retried with the same key. Idempotent per (reservation, date): an open or resolved case is not created twice. Re-runnable after a fix (M01 4.5.11). A failed or late run publishes `JobRunFailed` or `JobRunLate` through M01.
4.1.5 **Manual open.** Ops can open a case for a cook and dates (`OpenCase`) when the cook phones in. It uses the same path (including the M05 mark) and is audited (override). The cook must be unavailable per M03 on the date; otherwise it is refused "cook is available".
4.1.6 **Cancelled by recovery (M11-P12, P13).** Before every step and in each scan, M11 re-reads the facts: M03 `IsCookAvailable` and M05 `GetReservation(subscriptionRef, date)` (`mark`, `movedTo`, `orderState`). If the cook is available again, or the mark is now Skip, Pause or Unresolved, or the meal is no longer affected, the case becomes Cancelled, active offers are Withdrawn, and `ReplacementCancelled` is published. An already Resolved case is not reopened. M05 offers no way to clear the CookUnavailable mark after a cook recovers (NEW-M11-8).
4.1.7 **Cook leave rule.** The minimum notice for planned leave and the cook's inability to lower capacity are M03/M05 rules (DEC-054, `leave.min_notice_days`). M11 only reacts to the result.

### 4.2 Compatibility and price (DEC-040, FR-06, BR-07)
4.2.1 A candidate cook C is **compatible** for a meal on date D only if all hold:
1. C is not the original cook and has no earlier Declined, Expired or Failed offer on this case.
2. C is available on D: M03 `IsCookAvailable(C, D)` is true (any reason code means not available).
3. C has a slot for a replacement on D: M05 `GetAvailability(C, [D])` returns `capacitySet` true and `remainingForReplacement` greater than zero (this includes held slots of skipped or paused dates, DEC-055). The check is advisory; the atomic check is `MoveMeal`.
4. C's menu for D is compatible with the meal: M04 `CheckMenuCompatibility(C, D, {requiredDietTagIds = the meal's dietTagIds, excludedAllergenTagIds = the meal's allergenIds})` returns `Compatible` (audit item 14; anything else fails, M11-P14). The IDs are those M05 carries in the reservation snapshot (`dietTagIds[]`, `allergenIds[]`, M05 4.4.2; M04 names the second set `excludedAllergenTagIds`; both are M02 catalogue tag IDs). **Free-text diet notes are not matched** (M04-P20); they are shown to the cook as information (NEW-M11-7).
5. C is within reach of the delivery address: M04 `SearchCooks(location, filters, forDate = D, paging)` returned C. `location` is the meal's address location (or address text) from `ListReservations`; `filters` carry the same two ID sets; `forDate` is D (M04 evaluates price, listing window and ordering as of D; audit item 30, nothing is missing). M11 pages through the result. The radius and service area are M04's (G-26). M04 errors `DiscoveryNotConfigured`, `LocationUnresolved` or an empty result with `outsideServiceArea` mean no candidates: the case is escalated (4.5.1) with that reason. M04's availability label in the result is advisory and is ignored (step 3 decides).
4.2.2 Capacity by diet type is not modelled (Q11).
4.2.3 **Price.** Original price = the meal's price snapshot (`ListReservations`). Replacement price = the `price` of C in the `SearchCooks` result (amount and price version ID as of D); it is re-read with M04 `GetPrice(C, D)` when the offer is created and again at acceptance, and the value passed to `MoveMeal` is the one read at acceptance. Compare in integer paise. At or below the original: **no customer approval** (**assumes** DEC-040, pending client validation). Above: customer approval needed (4.4.3).
4.2.4 **What the customer pays and gets.** The customer receives C's fixed menu of the day (DEC-011). The meal's price snapshot becomes the replacement price: lower, the customer pays the lower price; higher and approved, the higher price (**Proposed M11-P6**). The difference for a meal that already has a hold is handled by M09 (4.4.4).
4.2.5 **Order of asking (M11-P3).** Candidates are evaluated lazily each time the next offer is needed (so availability is fresh): first the group priced at or below the original, in the order returned by `SearchCooks(..., forDate = D)` (deterministic, ties by cook ID, M04 AC-34); then, only if the customer has approved (4.4.3), higher-priced candidates at or below the approved ceiling, cheapest first.

### 4.3 Offers (UR-K2, BKL O-06)
4.3.1 One **active offer** per case (M11-P4). An offer holds: case, candidate cook, price, expiry instant, state.
4.3.2 **Offer states:** Offered, Accepting (the cook's acceptance is being processed, 4.4.2), Accepted, Declined, Expired, Withdrawn (case closed another way), Failed (capacity gone, new cook unavailable, meal no longer needed).
4.3.3 **Capacity.** An offer does not hold capacity. Capacity is taken only at acceptance, atomically, by M05 `MoveMeal` (architecture P1, BR-05). If M05 refuses `CapacityGone` the offer becomes Failed (CapacityGone) and the next candidate is tried. Slots of skipped or paused dates may be used (`remainingForReplacement`, **assumes** DEC-055, pending client validation).
4.3.4 **Time limit.** `replacement.offer_time_limit` (duration, **Pending**, DEC-040). The expiry instant is stored (M11-P17). The worker expires offers (4.7). A response after expiry is refused with "offer expired".
4.3.5 **Cook view.** The cook sees, per offer: date, the meal count shown together for the same date, price, diet and allergen notes, and the expiry time. The cook does not see the customer's name or address. The cook can accept or decline each offer.
4.3.6 **Maximum offers.** `replacement.max_offers` (count, **Pending**). Reaching it escalates the case (4.5). NotSet: no limit other than candidates and the decision time.

### 4.4 Responses and approval

**4.4.1 Cook declines or offer expires:** the offer is closed, the case returns to Open, and the next candidate is evaluated immediately (inline, and by the sweeper if that step fails).

**4.4.2 Cook accepts (price at or below original, or approved).** This is M05's one replacement protocol (M05 4.3.12 step 4, M05-P35). Steps, with the same idempotency keys on every retry:
1. In M11's own transaction: lock the offer and case; the offer must be Offered and not expired; the case must be Open or Offered; the meal must still be affected (re-read with `GetReservation` and `IsCookAvailable`, 4.1.6). The offer becomes **Accepting** (a conditional change from Offered, so that expiry cannot also win, 4.7.3).
2. M05 `MoveMeal(subscriptionRef, date, newCook, newPrice, key)`, where `newPrice` is the paise amount and the M04 price version ID read at acceptance. M05 atomically takes the replacement slot at the new cook, creates the Replacement reservation, keeps the original reservation held and excepted at the old cook (it is freed only by M05 `Release`), and, if an order exists, moves it to the new cook in state **`PendingHold`** (M05 transition 12). Result: `replacementReservationRef`, `orderRef`, `orderState` (`PendingHold`, or none for a reservation-only meal). Refusals: `CapacityGone` or `NewCookUnavailable`: offer Failed with that reason, next candidate; `MealNoLongerAffected`: case Cancelled (4.1.6); `SameCook`, `NotMarkedCookUnavailable`, `NoReservation`, `InvalidOrderState`: offer Failed, case flagged for Ops (a defect or a race); `Busy`: retried.
3. If `orderRef` is returned: M09 `ReplaceHold(orderRef, member, newCook, newAmountPaise, key)` (4.4.4). Result `Placed`: M05 `TransitionOrder(orderRef, HoldPlaced, ..., actor M11, key)`, the order is `Scheduled`. Result `InsufficientFunds(shortfall)`: M11-P18 (`TransitionOrder(HoldFailed)`, `ReleaseHold(CANCELLED)` for any earlier hold; the order is `NotScheduled`). `AlreadyResolved(state)`: the case is flagged for Ops. If no `orderRef` is returned (reservation only), M09 and `TransitionOrder` are not called.
4. In M11's transaction: offer Accepted; case Resolved (with the replacement reservation ref and order ref); other offers Withdrawn; audit entry; outbox event `ReplacementAccepted`.
The steps cross three modules. A failure after step 2 is never left half-done: the offer stays Accepting and the sweeper (4.7.2) re-runs the remaining steps with the same keys until each returns its stored result (assumes M05 and M09 are idempotent per key, as their specs state; whether M05 calls can join M11's unit of work is not stated by M05, NEW-M11-9).

**4.4.3 Customer approval (price above original; M11-P5).** When no candidate at or below the original remains and a higher-priced compatible candidate exists, the case state becomes AwaitingCustomer, an Approval is created with the **ceiling price** (the cheapest higher price) and an expiry (`replacement.customer_approval_time_limit`, **Pending**), and `ReplacementApprovalRequested` is published. The customer sees: the replacement cook's public name and the menu of the day, the new price and the difference. The customer approves or declines (`RespondToApproval`). For a meal that has an order, M09 `GetBalance(member wallet)` is read (advisory, no lock): if the available balance plus the old hold cannot cover the new amount the customer is told and can top up before the limit. Approved: case returns to Open with the ceiling recorded; higher-priced candidates at or below the ceiling can now be offered. Declined or expired: higher-priced candidates are dropped and the case is escalated (4.5). **Assumes** DEC-040, pending client validation (approval for a higher price). Who bears the difference if the customer refuses is open (G-08, Q12); M11 does not offer Dabba absorption (M11-P7).

**4.4.4 Money on acceptance.**
- Meal with an **order** (M05 returned `orderRef`; audit item 7): M09 `ReplaceHold(orderRef, member, newCook, newAmountPaise, key)` after `MoveMeal`. M09 releases the old hold and takes the new one for the new cook in one posting; with no earlier Placed hold (an order generated as `Reassigning` has none) it acts as `PlaceHold`; `InsufficientFunds` leaves the old hold untouched (M11-P18). `ReleaseHold(REPLACED)` is not callable and M11 never calls it. `member` is the `memberRef` of the meal. The hold converts to a charge on delivery by M08/M09 as normal (**assumes** DEC-051, pending client validation). M11 then moves the order out of `PendingHold` with `TransitionOrder(HoldPlaced)`.
- Meal with **only a reservation** (future date; `MoveMeal` returns no order): no money moves and no M09 call is made; the hold is taken at order generation at the new price snapshot (DEC-051, DEC-052).
M11 never writes balances (O3). Amounts are M09's.

### 4.5 Escalation and Ops fallback (OR-03, BKL O-06)
4.5.1 A case is **Escalated** when: no compatible candidate remains; `replacement.max_offers` is reached; the customer declined or did not answer an approval; or Ops calls `EscalateCase`. `ReplacementEscalated` is published (Ops alert through M13).
4.5.2 Ops sees escalated cases with the meal, the date, the history of offers, and the time left to `replacement.final_decision_time`.
4.5.3 Ops actions (M11-P10), each audited as an override with a reason:
- **Manual offer** to a chosen cook: creates an offer in the normal flow (timer, accept or decline).
- **Manual assignment**: Ops records that the chosen cook agreed (phone). M11 runs the acceptance path of 4.4.2 without a cook response. Capacity (M05) and allergen/diet checks still apply; they cannot be overridden. A higher price still needs the customer's approval (M11-P7).
- **Mark Unresolved** (4.6) with a reason.
4.5.4 An Escalated case that is not resolved by `replacement.final_decision_time` becomes Unresolved automatically (M11-P9) if the compensation rule is set; otherwise it stays Escalated and raises an alert "rule not set".

### 4.6 Unresolved: refund and compensation (DEC-017)
**Assumes** no replacement means refund of the meal plus compensation, pending client validation (DEC-017).

4.6.1 This is M05's one no-replacement call (M05 4.3.12 step 5, M05-P35; audit items 6, 7). Steps, with the same keys on every retry (a failure part-way is re-run by the sweeper, 4.7.2):
1. M05 `MarkDateException(subscriptionRef, [date], Unresolved, reason, key, orderPolicy = ApplyToOrder)`. This **one call** closes the meal for both cases: an existing order moves to `Cancelled` with reason NoReplacement (no delivery), and a reservation with no order is closed so that no order and no hold will be created. It is allowed over M11's own CookUnavailable mark. The slot stays held with the original cook (DEC-055). M11 does not call `TransitionOrder(NoReplacement)` (Ops may, through M15 only). The result gives `orderRef` and `holdMayExist`. A refusal `DateAlreadyMarked` (the member skipped or paused meanwhile) cancels the case (4.1.6); `OrderTooAdvanced` or `OrderTerminal` leaves the case Escalated with an alert for Ops.
2. If `holdMayExist` is true: M09 `ReleaseHold(orderRef, CANCELLED, key)`. Results `Released(amount)`, `ReleasedNoFunds` and `AlreadyResolved(state)` are all accepted as done. If `holdMayExist` is false (no order, or the order was NotScheduled) M09 is not called for a release. "Refund of the meal" therefore means: the customer is not charged for it (nothing was converted); no wallet value is lost (DEC-053).
3. M09 `PostCompensation(member, parts{mealRefundPaise = 0, creditPaise = the amount}, refs{orderRef?, caseRef, cook = the original cook}, faultShares = none, no cookRecovery, ruleVersionId, key)`. The `creditPaise` is `replacement.unresolved_compensation` as of D (M11's own rule, M11-P11), credited to the member's wallet (DEC-035) with Dabba bearing the cost. M09 allows M11 only the credit part, with `caseRef`; a meal refund or a cook recovery from M11 is `RequesterNotAllowed`, and M11 never sends one. **Assumes** compensation is a cost of Dabba, with **no automatic charge to the cook** (BR-13); any later fault review and recovery is M12's, with an investigation reference (M09-P29).
4. Case Unresolved; audit; `ReplacementUnresolved` published (customer and Ops notified through M13).
M11 does not call `CreditSkip` (that is M07's) and does not call `ReleaseHold(REPLACED)`.
4.6.2 **If the compensation rule is NotSet** the unresolved step is **refused** (fail closed, M01-P3) and the case stays Escalated with an alert. The launch-readiness report lists the rule.
4.6.3 The amount is **Pending** (Q13, G-12). The module spec does not set it.

### 4.7 Timers and the worker (architecture P8)
4.7.1 All timers are run by the worker through `Jobs`; no human and no open browser is needed. Each offer and each approval enqueues a delayed job at its expiry (`Jobs.enqueue(name, delay)`).
4.7.2 A **sweeper** job `m11.sweep` runs every minute (technical setting) and processes, idempotently: offers and approvals past expiry; Open cases without an active offer (stalled); offers stuck in Accepting and unresolved-step sequences that stopped part-way (re-run with the same keys, 4.4.2, 4.6.1); cases past `replacement.final_decision_time` (4.5.4, 4.6). The sweeper is the safety net if a delayed job is lost.
4.7.3 Expiry processing is a conditional state change (Offered to Expired only if still Offered; an offer in Accepting is never expired). A concurrent acceptance and expiry produce exactly one result, never both (test AC-14).
4.7.4 Time comes only from `Clock` (M01 4.2.6). Offer and approval durations are elapsed clock time, not working hours (see NEW-M11-3).

### 4.8 Audit and records
`AuditService.record` entries in the same transaction as: case opened, offer created, accepted, declined, expired, customer approval, escalation, manual offer, manual assignment, unresolved posting, cancellation. Categories: orders, override (Ops actions), money (the M09 request references). A case keeps the full history (offers with times and outcomes) for Ops and for M12 evidence. Customer addresses and names are not copied into audit entries (M01 4.3.4).

### 4.9 Rules M11 owns or uses
Values through `ConfigService`, read as of the meal date D (as the rule in force on that date). The version ID is stored on the case or offer (M01 4.1.6).

| Key | Type | Initial value | Value status | Note |
|---|---|---|---|---|
| `replacement.offer_time_limit` | duration | none | Pending (DEC-040) | In M01 catalogue. `launchCritical` |
| `replacement.customer_approval_time_limit` | duration | none | Pending | **New**, Proposed (M11-P16) |
| `replacement.max_offers` | count | none | Pending | **New**, Proposed |
| `replacement.lead_working_days` | count | none | Pending | **New**, Proposed. `launchCritical` |
| `replacement.final_decision_time` | time of day | none | Pending | **New**, Proposed. `launchCritical`. Must be before the pickup window (`pickup.window`, M08) |
| `replacement.unresolved_compensation` | money (paise) | none | Pending (DEC-017, Q13, G-12) | **New**, Proposed. `moneyAffecting` |
| `leave.min_notice_days` | count | none | Pending (DEC-054, G-28) | Owned by M03/M05; M11 does not read it |

## 5. Workflows

### 5.1 A cook becomes unavailable (happy path, same-day, price at or below original)
1. The cook reports unavailability, or leave starts (M03). M03 publishes `CookUnavailable`.
2. The event triggers an early `m11.scan` (M11-P2). The scan asks M05 `ListReservations` for reserved meals, asks M03 `GetUnavailableDates`, and for each meal opens a case: M05 `MarkDateException(CookUnavailable, ApplyToOrder)` (an existing order becomes `Reassigning`), then the case (`ReplacementCaseOpened`).
3. For each case M11 evaluates candidates (4.2: `SearchCooks`, `IsCookAvailable`, `GetAvailability.remainingForReplacement`, `CheckMenuCompatibility`) and creates an offer to the first compatible candidate. `ReplacementOffered` is published (M13 notifies the cook).
4. The cook accepts. M05 `MoveMeal` (order now `PendingHold`), M09 `ReplaceHold`, M05 `TransitionOrder(HoldPlaced)` (order `Scheduled`), then the case is Resolved (4.4.2). `ReplacementAccepted` is published (M13 notifies the customer).
5. M08 acts on M05's `OrderStateChanged` (toState Scheduled) at the new cook (M05-P34); M08 is not called.

| Exception | Result |
|---|---|
| Event lost or late | The scheduled scan finds the same meals |
| Cook responds after expiry | Refused "offer expired" |
| Cook accepts, capacity gone (`CapacityGone`) | Offer Failed; next candidate |
| Hold change returns `InsufficientFunds` after the move | M11-P18: `TransitionOrder(HoldFailed)`, old hold released, order NotScheduled, case Resolved; customer told by M09's `HoldFailed` event |
| Member skipped meanwhile (`MealNoLongerAffected`, `DateAlreadyMarked`) | Case Cancelled |
| No compatible candidate | Escalated at once |

### 5.2 Future-dated leave
Same as 5.1 but the meals have reservations only. Cases open (and the M05 mark is written) when D enters the horizon (`replacement.lead_working_days`). Acceptance calls `MoveMeal` only (no order is returned); no M09 call and no `TransitionOrder`; the hold is taken later at the replacement's price.

### 5.3 Higher price needs the customer
1. No candidate at or below the original remains.
2. The customer is asked to approve a ceiling (4.4.3), `ReplacementApprovalRequested`.
3. Approved: the offer to the higher-priced cook proceeds (timer, accept, 4.4.2). Declined or expired: escalate.

### 5.4 Cook declines or ignores an offer
Offer Declined or Expired (by the sweeper or the delayed job). The case returns to Open; the next candidate is tried immediately; `replacement.max_offers` and the decision time bound the chain.

### 5.5 Escalation and Ops
Ops sees the escalated case, tries a manual offer or a manual assignment, or marks Unresolved (4.5.3). If nothing happens by the final decision time the case becomes Unresolved (4.5.4).

### 5.6 Unresolved outcome
As 4.6: M05 `MarkDateException(Unresolved, ApplyToOrder)` (one call, order Cancelled or reservation closed), M09 `ReleaseHold(CANCELLED)` only if `holdMayExist`, M09 `PostCompensation` (credit part), case closed, customer and Ops notified.

### 5.7 Cook available again or meal no longer needed
The scan or a pre-action check finds the cook available or the meal skipped or paused. Case Cancelled, offers Withdrawn, `ReplacementCancelled`. A Resolved case is unchanged.

### 5.8 Daily jobs
`m11.scan`, `m11.sweep`. Both through M01 `Jobs`, idempotent, with run history visible to Ops.

## 6. Data entities and key constraints

### 6.1 Entities owned by M11
Conceptual.

| Entity | Key fields | Constraints |
|---|---|---|
| ReplacementCase | ID, reservation ref, subscription ref, member ref, date (M05 identifies the meal by subscription ref and date), original cook, cause (LeaveBooked, SameDayUnavailable, Paused, Deactivated, NotActive, OpsManual; the M03 reason codes, 4.1.1), original price (paise), meal requirements (`dietTagIds[]`, `allergenIds[]` copied at opening; no address or name), original order ref (if any), state (Open, Offered, AwaitingCustomer, Escalated, Resolved, Unresolved, Cancelled), approved price ceiling, resolution (new cook, price and price version ID, replacement reservation ref, order ref, resolved by, at), compensation posting ref (Unresolved), rule version IDs, created at | One open case per (reservation, date); terminal states Resolved, Unresolved, Cancelled never reopened |
| Offer | ID, case, candidate cook, price (paise, price version ID), offered at, expires at, state (Offered, Accepting, Accepted, Declined, Expired, Withdrawn, Failed), reason (for example CapacityGone, NewCookUnavailable), responded at, rule version ID | At most one Offered or Accepting per case; unique key per cook response |
| CustomerApproval | case, ceiling price, difference, requested at, expires at, state (Requested, Approved, Declined, Expired), responded at | One Requested per case |
| CaseEvent | case, time, kind, actor, detail | Insert-only history |

### 6.2 Invariants the database must enforce
1. At most one open case per (reservation, date).
2. At most one active (Offered or Accepting) offer per case.
3. A case in a terminal state is not changed.
4. An offer is Accepted at most once, and only if its case moves to Resolved in the same transaction.
5. Idempotency keys unique per scope (cook response, customer response, Ops actions).
6. No physical delete of cases, offers, history (audit).

### 6.3 Events published
| Event | When | Consumers | Note |
|---|---|---|---|
| `ReplacementOffered` | Offer created | M13, M15 | In module-breakdown 5 |
| `ReplacementAccepted` | Case resolved with a replacement | M13, M15 | In module-breakdown 5 |
| `ReplacementUnresolved` | Case unresolved | M13, M15 | In module-breakdown 5 |
| `ReplacementCaseOpened` | Case opened | M15 | **New**, Proposed |
| `ReplacementApprovalRequested` | Customer asked | M13 | **New**, Proposed |
| `ReplacementEscalated` | Escalated | M13, M15 | **New**, Proposed |
| `ReplacementCancelled` | Case cancelled | M13, M15 | **New**, Proposed |

Events are notifications only. M05 moves the meal because M11 **calls** M05; M09 posts because M11 **calls** M09 (DEC-050, M01 4.5.5). M11 publishes its events under the names above and consumes no event for state change; the events it may use as hints are M03's (`CookUnavailable`, `CookLeaveBooked`, `CookStatusChanged`, `CookLeaveCancelled`) and M05's `OrderGenerated` and `OrderStateChanged`, by their published names.

## 7. Interfaces

### 7.1 Provided
| Operation | Purpose | Notes |
|---|---|---|
| `OpenCase(cook, dates, cause, key)` | Open cases for affected meals (scan job, Ops) | module-breakdown name |
| `RespondToOffer(offer, accept or decline, key)` | Cook answer | module-breakdown name. Caller must be the offered cook (`OwnershipPolicy`) |
| `EscalateCase(case, reason)` | Move a case to Ops (system and Ops) | module-breakdown name |
| `RespondToApproval(case, approve or decline, key)` | Customer approval | **Needed**; caller must be the member |
| `OfferTo(case, cook)`, `AssignReplacement(case, cook, note)`, `MarkUnresolved(case, reason)` | Ops fallback | **Needed** |
| `ListCases(filters)`, `ListOffersForCook(cook)`, `GetCaseForMeal(subscriptionRef, date)` | Ops queue, cook inbox, customer and M15 reads (the meal is identified as M05 does, M05-P10) | **Needed** (read) |

### 7.2 Assumed interfaces of other modules (called by M11)
Aligned to the provider specs as written on 2026-12-17 (M05 7.1.1 and 4.3.12, M09 7.1.1, M03 7.1.1, M04 7.1.1): operation names, parameters, results and error codes below are the providers', not M11's drafts. M11 adds nothing to any provider; what a provider lacks is an open item (NEW-M11-7..9).

**M01 (specified):** `ConfigService`, `CalendarService` (`isWorkingDay`, `addWorkingDays`), `Clock`, `AuditService`, `EventPublisher`, `Idempotency.run`, `Jobs` (`register`, `schedule`, `enqueue` with delay), `Translations`, `PermissionChecker`, `OwnershipPolicy`.

**M05**
| M05 operation (caller M11) | Used for | Notes |
|---|---|---|
| `ListReservations(cook?, dates[], includeExcepted = false, page)` | Find affected meals; the scan (4.1.2, 4.1.4) | Replaces M11's draft `ListAffectedMeals` (M05 4.3.11). Rows carry `memberRef`, price snapshot, `dietTagIds`, `allergenIds`, address text and location, `mark`, `movedTo`, `orderRef`, `orderState` |
| `MarkDateException(subscriptionRef, dates[], CookUnavailable, reason, key, ApplyToOrder)` | Open a case (4.1.4); order becomes `Reassigning` | M05 4.3.4, 4.3.12 step 2. Refusals handled: DateAlreadyMarked, NoReservation, OrderTooAdvanced, OrderTerminal, Busy |
| `GetAvailability(cook, dates[])` | Candidate slot check (4.2.1 step 3) | `remainingForReplacement` greater than zero; includes held slots of skipped or paused dates (DEC-055, M05-P29). Advisory |
| `MoveMeal(subscriptionRef, date, newCook, newPrice, key)` | Acceptance (4.4.2) | Returns `replacementReservationRef`, `orderRef`, `orderState` (`PendingHold` or none). Refusals: CapacityGone, NewCookUnavailable, SameCook, NoReservation, NotMarkedCookUnavailable, MealNoLongerAffected, InvalidOrderState, IdempotencyConflict, Busy. The original reservation stays held and excepted (it is not released by the move) |
| `TransitionOrder(order, HoldPlaced or HoldFailed, payload, actor, occurredAt, key)` | After M09 `ReplaceHold` (4.4.2, M11-P18) | M05 transitions 3 and 4 (callers M06 and M11). M11 never sends `NoReplacement`, `Reassigned` or a skip through it |
| `MarkDateException(subscriptionRef, [date], Unresolved, reason, key, ApplyToOrder)` | No replacement (4.6.1) | One call: order Cancelled (NoReplacement) or reservation closed. Returns `orderRef`, `holdMayExist`. M11 does not call `TransitionOrder(NoReplacement)` (M05 4.3.12 step 5) |
| `GetReservation(subscriptionRef, date)` | Pre-action re-check (4.1.6) | `mark`, `movedTo`, `orderRef`, `orderState`, effective address |
| `GetOrder(order)` | State check before actions | In M05 7.1.1 |
| Order generation | M05 generates an order for a reservation of an unavailable cook, or marked CookUnavailable and not moved, in state `Reassigning` (M05 4.6.3), so that M11 resolves it | Confirmed in the M05 spec (was an assumption) |

State names are M05's: `Reassigning`, `PendingHold`, `Scheduled`, `NotScheduled`, `Cancelled`. There is no state "Reassigned".

**M03:** `IsCookAvailable(cook, date)` returning `available`, the primary `reason` and `reasons[]` from M03's single list (`NotActive`, `Paused`, `Deactivated`, `LeaveBooked`, `SameDayUnavailable`, `NotWorkingDay`; M03-P17; mapping in 4.1.1); `GetUnavailableDates(cook, from, to)` for the scan; `GetCook(cook, Public)` (public name, status). M11 does not call M03 for leave creation. Both availability operations list M11 as an allowed caller.

**M04:** `SearchCooks(location, filters, forDate, paging)` as M04 writes it (ordered as of `forDate`, with price and price version ID; does not exclude cooks on leave, M11 checks M03); `CheckMenuCompatibility(cook, date, {requiredDietTagIds[], excludedAllergenTagIds[]})` returning Compatible, Incompatible or Unknown; `GetMenu(cook, date)` (display for the customer approval); `GetPrice(cook, onDate)` returning `amountPaise` and `priceVersionId`. M04's availability label is advisory only; the atomic check is M05. No capability is missing for the audit items 14 and 30.

**M09**
| M09 operation (caller M11) | Used for | Notes |
|---|---|---|
| `ReplaceHold(orderRef, member, newCook, newAmountPaise, key)` | Replacement of an order's hold after `MoveMeal` (4.4.4) | Result `Placed`, `InsufficientFunds(shortfallPaise)` (a result, nothing changed) or `AlreadyResolved(state)`; errors InvalidAmount, IdempotencyConflict, Busy. Replaces M11's draft `ReplaceHold(order, newAmount)`. `ReleaseHold(REPLACED)` is not callable |
| `ReleaseHold(orderRef, CANCELLED, key)` | No replacement (4.6.1 step 2) and the old hold in M11-P18 | Result `Released`, `ReleasedNoFunds`, `AlreadyResolved`; errors InvalidReason, RequesterNotAllowed, IdempotencyConflict, Busy. Replaces the draft `CreditSkip(order, NoReplacement)` (that operation is M07's, reasons SICK_DAY and OPS_GRANT only) |
| `PostCompensation(member, parts{mealRefundPaise, creditPaise}, refs{orderRef?, complaintRef?, caseRef?, cook?, rider?}, faultShares[], cookRecovery?, ruleVersionId, key)` | Compensation for an unresolved case (4.6.1 step 3) | M11 passes `creditPaise` with `caseRef` only; no meal refund, no recovery (else `RequesterNotAllowed`). M09 builds the lines. Replaces the draft named posting kind |
| `GetBalance(account)` | Advisory check before a higher price (4.4.3, M11-P18) | M11 read only, no `forUpdate` |

M09 error classes (M09 7.1.2): Transient `Busy`, `ProviderUnavailable`, `StorageUnavailable` are retried with the same key; every other code is Permanent, is not retried, and stops the step (the case is flagged for Ops or the offer Failed as 4.4.2 says).

M11 **does not call M02, M06, M07, M08, M12 or M13**. Customer diet needs come from the M05 snapshot; recipients of notifications are resolved by M13 from event references.

### 7.3 Called by
Cook app (offers), customer app (approval, case status), admin app (Ops), M15 (reads).

### 7.4 Screens
Cook: offers inbox with expiry. Customer: approval request. Admin: case list, history, manual actions, final-decision countdown. English and Hindi. M15 hosts the shell.

### 7.5 External adapters
None.

## 8. Non-functional requirements
Targets are **Proposed** (architecture 12). Basis: **assumes** 50 cooks and 2,000 subscribers, pending client validation (DEC-001): one cook out for a day may affect about 40 meals.

| Attribute | Target | Requirement |
|---|---|---|
| Capacity | 0 over-allocations when many cases are accepted at once (concurrency test on one candidate with few slots) | BR-05 |
| Timer reliability | An expiry is processed within 2 minutes of its due time; a worker restart loses no timer (sweeper) | architecture P8 |
| Single outcome | An offer is accepted at most once; acceptance and expiry never both succeed | 4.7.3 |
| Case creation | Idempotent: re-running the scan creates no duplicate case | 4.1.4 |
| Search time | A candidate evaluation for one meal completes in under 2 seconds at p95 | NFR-05 |
| Fail closed | Unset rule means no action that depends on it, never a default | M01-P3 |
| Audit | Every transition has an entry in the same transaction | NFR-03 |
| Language | English and Hindi, including offers and approvals | NFR-07 |
| Same-day speed | From the cook's report to the first offer within 5 minutes (event hint path) | BR-06 |

## 9. Open gaps

| ID | Gap | Effect on this spec |
|---|---|---|
| G-08 | Approval and price-difference policy (Q12) | 4.4.3: customer approves; who pays if refused is not offered (M11-P7) |
| G-20 | Festival days when many cooks are out | No special handling; unresolved count visible to Ops |
| G-28 | Cook lowers capacity or takes leave after reservation (DEC-054) | Followed; leave notice rule is M03/M05's, Pending |
| G-31 | Slot release on skip, pause | DEC-055 used: held slots serve replacements |
| G-12 / Q13 | Compensation amounts | `replacement.unresolved_compensation` Pending |
| G-26 | Service area and radius | Radius belongs to M04 search |
| G-29 | Daily timeline | `replacement.final_decision_time` and offer times Pending |
| Q11 | Capacity by diet type | Not modelled |
| X-11 / G-25 | Wallet semantics | Resolved by DEC-051 for this spec; client to confirm (Q23) |
| **NEW-M11-1** | Replacement price lower than original: does the customer pay the lower price (M11-P6) or the original? Does Dabba or the cook keep the difference | Customer pays the lower price assumed |
| **NEW-M11-2** | What is paid to the replacement cook and to the original cook for a replaced meal; whether the original cook is paid anything for a same-day cancellation | M09's rule; M11 only supplies the cause and cooks |
| **NEW-M11-3** | Offers sent at night or at weekends: do timers run in clock time or only in working hours; a cook's "do not disturb" times | Clock time assumed (4.7.4) |
| **NEW-M11-4** | A cook deactivated or paused by Ops for a long period: do the remaining months of reserved meals all become cases (horizon) or should the subscriber be offered a cook change (M06)? | Horizon opens cases gradually (M11-P8); M06 is not called |
| **NEW-M11-5** | Whether the customer can refuse a lower or equal-priced replacement and get a refund instead | Not allowed at launch (DEC-040 "auto-accepted"); the member can still skip within the cutoff (M07) |
| **NEW-M11-6** | Compensation for an unresolved case: fixed amount versus M12 tiers; who bears the cost | M11-P11: own rule; Dabba cost; no charge to cook |
| **NEW-M11-7** | Diet notes in free text (Jain, allergy text) are in the M05 snapshot but M04 `CheckMenuCompatibility` matches ID sets only, so a customer whose requirement exists only as free text is not protected by the automatic check (audit item 14) | Notes shown to the cook as information; a decision is needed on whether such meals need Ops review before an offer |
| **NEW-M11-8** | M05 has no operation to clear a CookUnavailable mark (`ClearDateException` is for Skip and Pause, M07 only). After a cook recovers (M11-P12) or a case is Cancelled, the mark and a Reassigning order stay | Interim: Ops through M15 override. Provider change is for the M05 owner |
| **NEW-M11-9** | M05 7.1 says its operations join the caller's unit of work only for M06 checkout; M09 4.1.7 names M11's replacement step. The acceptance sequence `MoveMeal`, `ReplaceHold`, `TransitionOrder` therefore cannot be made atomic by M11, and M05 and M09 offer no undo of a move | Idempotent retry with the same keys by the sweeper (4.4.2); M11-P18 for the funds failure. Ask the M05 and M09 owners whether a joint unit of work is intended |

Conflicts and discrepancies found while writing:
- **E1.** architecture 9.3 and P6 say a `CookUnavailable` event makes M11 open cases; DEC-050 and M01 4.5.5 say events never cause state change elsewhere. Reconciled by M11-P2 (pull; event is a hint).
- **E2.** [BKL] O-04 mentions "reassign, and notify"; notification delivery is M13 (events). M11 publishes `ReplacementAccepted` and does not notify.
- **E3.** DEC-017 "compensation" and DEC-041 "compensation tiers configurable" (M12): which amount applies to an unresolved replacement is not stated (NEW-M11-6).
- **E4.** (Resolved by M05.) The module-breakdown M05 operations did not include an atomic move or a listing of affected meals; M05 now provides `MoveMeal` and `ListReservations`, and M11 uses them as M05 defines them (M05 4.3.12). M11's draft semantics (a move that releases the original, state "Reassigned", `ListAffectedMeals`, `TransitionOrder(NoReplacement)`) were dropped (audit item 6).
- **E5.** module-breakdown 3 (M11) does not list the customer-approval and Ops-fallback operations; 7.1 adds them.
- **E6.** M05 pushes availability to M04 (summary) while M11 needs replacement-eligible slots; only `GetAvailability.remainingForReplacement` of M05 carries them, so M11 calls M05 directly.
- **E7.** M11's draft used `CreditSkip(order, NoReplacement)` and a named Compensation posting; M09 provides `ReleaseHold(CANCELLED)` and `PostCompensation` instead (audit item 7). Resolved by adopting M09's operations.
- **E8.** M03 spec reason codes (`LeaveBooked`, `SameDayUnavailable`) differ from the former names in M11 and M05 drafts (`OnLeave`, `SameDayReport`, `StatusPaused`, `StatusDeactivated`). M11 follows M03's list (audit item 13).

## 10. Acceptance criteria

Each is testable. "Fixed clock" means the test supplies `Clock`. Tests run against a real PostgreSQL. M05, M03, M04, M09 may be test doubles that obey 7.2 (the providers' operation names, results and error codes). Fixture: working days Mon-Fri; cook A reserved for member M (snapshot `dietTagIds` = [NoOnionGarlic], `allergenIds` = [Peanut]) for Wednesday 2027-01-13, subscription S, original price 12000 paise (Rs 120); `replacement.offer_time_limit` 30 minutes.

| ID | Criterion | Covers |
|---|---|---|
| AC-01 | When M03 reports cook A unavailable on 2027-01-13, `m11.scan` takes the rows of M05 `ListReservations` (none for skipped, paused or Unresolved marks) and for each calls `MarkDateException(CookUnavailable, ApplyToOrder)` then opens one case; an existing order is now `Reassigning`; running the scan twice opens no duplicate case and the repeated mark is a success | 4.1.2, 4.1.4, M11-P1, M11-P20 |
| AC-02 | With events disabled in the test harness the scheduled scan opens the same cases; with the event enabled they open earlier | M11-P2 |
| AC-03 | Dates beyond `replacement.lead_working_days` and non-working days open no case; with the rule NotSet only today and the next working day are processed and the run records "rule not set" | 4.1.3, M11-P8 |
| AC-04 | M11 calls `SearchCooks` with `forDate` = 2027-01-13; candidates are offered in the order returned; candidates priced at or below 12000 come before higher-priced ones whatever their search order; a `DiscoveryNotConfigured` or `LocationUnresolved` answer escalates the case | M11-P3, 4.2.5, 4.2.1 |
| AC-05 | A candidate with `remainingForReplacement` of 0, `CheckMenuCompatibility` answering `Incompatible` (peanut allergen, or missing the NoOnionGarlic tag), `Unknown` (no published day), or an error `UnknownTag`, or a candidate for which `IsCookAvailable` returns any reason, is not offered | 4.2.1, M11-P14 |
| AC-06 | A held slot of a skipped date of candidate B shows in `remainingForReplacement` and can be used by `MoveMeal`; an ordinary full date (`remainingForReplacement` 0) cannot | DEC-055, 4.3.3 |
| AC-07 | An offer at 12000 or below creates no customer approval; the cook accepts and M11 calls, in this order with fixed keys, M05 `MoveMeal` (order now `PendingHold`), M09 `ReplaceHold(orderRef, member, newCook, newAmountPaise, key)` (`Placed`), M05 `TransitionOrder(HoldPlaced)` (order `Scheduled`); then the case is Resolved, the audit entry is written and `ReplacementAccepted` is published. A failure after `MoveMeal` leaves the offer Accepting and the sweeper completes the remaining calls with the same keys without a second move or hold | 4.4.2 |
| AC-08 | Replacement price 10000: `MoveMeal` is called with 10000 and its price version ID and `ReplaceHold` with `newAmountPaise` 10000; price 12000: both 12000 | M11-P6, 4.4.4 |
| AC-09 | Reservation-only meal (future date): acceptance calls `MoveMeal`, which returns no order; no M09 call and no `TransitionOrder` is made | 4.4.4 |
| AC-10 | The cook declines: the offer is Declined and the next candidate is offered in the same step; `replacement.max_offers` reached: the case is Escalated | 4.4.1, 4.5.1 |
| AC-11 | An offer not answered within 30 minutes of the fixed clock becomes Expired by the worker with no human action; a response after expiry is refused | 4.3.4, 4.7 |
| AC-12 | An offer made at 17:50 on the meal date with `replacement.final_decision_time` 18:00 expires at 18:00, not 18:20 | M11-P17 |
| AC-13 | A worker restart between an offer and its delayed job: the sweeper expires the offer within 2 minutes | 4.7.2 |
| AC-14 | Concurrency: acceptance and expiry sent at the same instant produce exactly one outcome (an offer in Accepting is never expired); two cooks answering offers for the same meal (after an earlier offer was withdrawn) cannot both be Accepted | 4.7.3, 6.2 |
| AC-15 | The candidate's last slot taken elsewhere between offer and acceptance: `MoveMeal` refuses `CapacityGone`, the offer is Failed CapacityGone, the next candidate is tried, no over-allocation exists | 4.3.3, BR-05 |
| AC-16 | Only a higher-priced candidate (15000) remains: the case is AwaitingCustomer, `ReplacementApprovalRequested` is published with the ceiling 15000, and **no offer** exists until the customer approves | 4.4.3, M11-P5 |
| AC-17 | Customer approves 15000: a candidate at 15000 or below is offered; one at 16000 is not. Customer declines or the approval limit passes: the case is Escalated and higher-priced candidates are dropped | 4.4.3 |
| AC-18 | For a meal with an order, a wallet that cannot cover the 3000 difference (per `GetBalance`): the customer is told before approving; if funds are still short at acceptance, `ReplaceHold` returns `InsufficientFunds` (a result, nothing changed in M09) and M11 calls `TransitionOrder(HoldFailed)` (order `NotScheduled`) and `ReleaseHold(orderRef, CANCELLED, key)` for the earlier hold, and the case is Resolved | 4.4.3, 4.4.2, M11-P18 |
| AC-19 | Ops manual assignment of a cook: capacity and allergen checks still apply and cannot be overridden; a higher price without customer approval is refused; a valid assignment resolves the case and is audited as an override | 4.5.3, M11-P7, M11-P10 |
| AC-20 | Ops manual offer follows the normal timer and response flow | 4.5.3 |
| AC-21 | Mark Unresolved for a meal with an order: exactly these calls in order: M05 `MarkDateException(Unresolved, ApplyToOrder)` (order `Cancelled`, reason NoReplacement; `holdMayExist` true), M09 `ReleaseHold(orderRef, CANCELLED, key)`, M09 `PostCompensation` with `creditPaise` = the rule amount, `refs.caseRef`, no meal refund, no recovery, the rule version ID; then case Unresolved and `ReplacementUnresolved`. No `TransitionOrder(NoReplacement)`, `CreditSkip` or `ReleaseHold(REPLACED)` call is made. A failure part-way is completed by the sweeper with the same keys, and a repeat posts the compensation once | 4.6.1 |
| AC-22 | Unresolved for a reservation-only meal: M05 `MarkDateException(Unresolved, ApplyToOrder)` returns no `orderRef` and `holdMayExist` false; no `ReleaseHold` call; `PostCompensation` is called; the later order generation creates no order and no hold for that date | 4.6.1, DEC-053 |
| AC-23 | With `replacement.unresolved_compensation` NotSet the unresolved step is refused, the case stays Escalated and an alert is raised; setting the rule and re-running resolves it | 4.6.2, M11-P9 |
| AC-24 | At `replacement.final_decision_time` an Escalated case becomes Unresolved automatically; before that time it does not | M11-P9, 4.5.4 |
| AC-25 | The cook becomes available again before acceptance: the case is Cancelled and the offer Withdrawn (the M05 mark is not cleared, NEW-M11-8); after acceptance the case stays Resolved | M11-P12, 4.1.6 |
| AC-26 | The member skips the date (M07, which replaces M11's mark) while an offer is Offered: the case is Cancelled; a late acceptance by the cook calls `MoveMeal`, which refuses `MealNoLongerAffected`, and no hold or order change results | M11-P13, 4.4.2 |
| AC-27 | A cook cannot respond to an offer of another cook; a customer cannot approve another member's case | 7.1 |
| AC-28 | Static check: M11 calls only M05, M03, M04, M09 and M01; the only M05 operations are `ListReservations`, `GetReservation`, `MarkDateException`, `GetAvailability`, `MoveMeal`, `TransitionOrder` (HoldPlaced, HoldFailed only) and `GetOrder`; the only M09 operations are `ReplaceHold`, `ReleaseHold(CANCELLED)`, `PostCompensation` and `GetBalance`; no direct clock; no rule read outside `ConfigService`; no money written; no call to M02, M06, M07, M08, M12 | DEC-050, M01 4.8.5 |
| AC-29 | Every state change of a case has an audit entry in the same transaction; no entry contains a customer's address or name | 4.8, M01 4.3.4 |
| AC-30 | Every user-visible string of M11 (offers, approvals, errors) exists in English and Hindi | NFR-07 |
| AC-31 | M03 reason mapping (audit item 13): with `IsCookAvailable` or `GetUnavailableDates` returning `LeaveBooked`, `SameDayUnavailable`, `Paused`, `Deactivated` or `NotActive`, a case opens with that cause; with `NotWorkingDay` no case opens and the run records a discrepancy; for a candidate every reason code means not available; the names OnLeave, SameDayReport, StatusPaused, StatusDeactivated are not accepted | 4.1.1, M11-P19 |
| AC-32 | Opening a case: `MarkDateException` refusing `DateAlreadyMarked` or `NoReservation` opens no case; `OrderTooAdvanced` or `OrderTerminal` opens no case and records an alert for Ops; `Busy` is retried with the same key and opens one case | 4.1.4, M11-P20 |
| AC-33 | After `MoveMeal` returns `orderState` `PendingHold`, no M11 call, state or text uses "Reassigned"; the order states seen by M11 are only `Reassigning`, `PendingHold`, `Scheduled`, `NotScheduled`, `Cancelled` | 4.4.2, 7.2 |
| AC-34 | `CheckMenuCompatibility` is called with the meal's `dietTagIds` as `requiredDietTagIds` and its `allergenIds` as `excludedAllergenTagIds` (IDs only, no text); a meal with only free-text notes and no IDs is checked on the empty sets and its notes are shown to the cook | 4.2.1, NEW-M11-7 |

## 11. Traceability

| Source or requirement | Spec section | Acceptance |
|---|---|---|
| FR-15, BKL O-04 | 4.1, 4.2, 4.3, 5.1 | AC-01..09 |
| FR-14 (flow), DEC-008, DEC-054 | 4.1 | AC-01..03, 25 |
| UR-K2, BKL O-06, DEC-040 | 4.3, 4.4 | AC-10..15 |
| OR-03 | 4.5 | AC-19, 20, 24 |
| DEC-040 (price rule, approval) | 4.2.3, 4.4.3 | AC-04, 07, 08, 16..18 |
| DEC-017, BR-13 | 4.6 | AC-21..23 |
| DEC-055 | 4.3.3 | AC-06 |
| DEC-051, DEC-053 | 4.4.4, 4.6 | AC-07..09, 21, 22 |
| BR-05 | 4.3.3 | AC-14, 15 |
| architecture P8 (timers) | 4.7 | AC-11..14 |
| DEC-050 | Section 7 | AC-02, 28 |
| NFR-03 | 4.8 | AC-29 |
| NFR-07 | All | AC-30 |
| Audit item 6 (M05 protocol), item 7 (M09 operations) | 4.1.4, 4.4.2, 4.4.4, 4.6.1, 7.2 | AC-01, 07..09, 18, 21, 22, 26, 28, 33 |
| Audit item 13 (M03 reason codes) | 4.1.1 | AC-31, 32 |
| Audit items 14, 30 (M04 check and search) | 4.2.1, 4.2.3 | AC-04, 05, 34 |

[BKL] coverage: O-04 (4.1..4.4), O-06 (4.3, 4.5). Not in [BKL]: customer approval, unresolved outcome with money, timers and sweeper, scan job (X-10).

## 12. Approval

| Item | State |
|---|---|
| FDE review | **Pending. Stop here for review** |
| M11-P1..P20 | Proposed; to be approved, changed or rejected by the FDE (P18..P20 added in the Phase 2 alignment) |
| New events (6.3), new rules (4.9), new operations (7.1) | Proposed; add to module-breakdown sections 3 and 5 and the M01 catalogue on approval |
| Calls to other modules (7.2) | Aligned to the M05, M09, M03 and M04 specs as written 2026-12-17; open provider-side items NEW-M11-7..9 |
| New gaps NEW-M11-1..9; conflicts E1..E8 | To be added to the registers by the FDE |
| Client validation | Not started. Every flagged item above is unvalidated |
| After approval | Update `docs/05-traceability/matrix.md`; record decisions; update module-breakdown M11 scope |

### Changes after cross-spec audit (2026-12-17, Phase 2)
All additions are Proposed (M11-P18..P20, NEW-M11-7..9); no status was upgraded and nothing is client-validated.
- **Item 6 (M05):** M05's one replacement protocol adopted (M05 4.3.12, M05-P35): `ListReservations`, `MarkDateException(CookUnavailable, ApplyToOrder)` at case opening, `GetAvailability.remainingForReplacement`, `MoveMeal` (order then `PendingHold`), M09 `ReplaceHold`, `TransitionOrder(HoldPlaced|HoldFailed)`; no replacement: one `MarkDateException(Unresolved, ApplyToOrder)`. Dropped `ListAffectedMeals`, `TransitionOrder(NoReplacement)` and the state "Reassigned". Sections 3.1, 4.1, 4.2, 4.4, 4.6, 5, 7.2, AC-01, 07..09, 21, 22, 26, 28, 33. M03 events and M05 events used by their published names (M11-P2, 6.3).
- **Item 7 (M09):** `ReplaceHold(orderRef, member, newCook, newAmountPaise, key)` for a replacement; `ReleaseHold(orderRef, CANCELLED, key)` only if `holdMayExist`; `PostCompensation` credit part only with `caseRef`. Dropped `CreditSkip(order, NoReplacement)` and any `ReleaseHold(REPLACED)`. `InsufficientFunds` handled as a result (M11-P18). Sections 4.4.4, 4.6.1, 7.2, AC-18, 21, 22, 28.
- **Item 13 (M03):** reason codes `NotActive`, `Paused`, `Deactivated`, `LeaveBooked`, `SameDayUnavailable`, `NotWorkingDay` mapped in 4.1.1 (M11-P19); AC-31.
- **Item 14 (M04):** compatibility through `CheckMenuCompatibility` with the snapshot's tag ID sets (M11-P14); free text open (NEW-M11-7). Sections 4.2.1, 7.2, AC-05, 34.
- **Item 30 (M04):** `SearchCooks(location, filters, forDate, paging)` is used as M04 now writes it (`forDate` = meal date); no capability is missing. Sections 4.2.1, 4.2.3, M11-P3, AC-04.
