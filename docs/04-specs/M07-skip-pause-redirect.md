# Module Spec: M07 Skip, Pause and Redirect

Status: **Draft** (written 2026-12-17, awaiting FDE review). Not Approved. Not client-validated. No application code may be written from this spec until it is Approved (CLAUDE.md rule 4).
Depends on (calls): M01, M05, M06, M09 (DEC-050, `module-breakdown.md` 1.1). From M05: `GetReservation`, `MarkDateException`, `ClearDateException`, `SetDateAddress`. From M06: `GetSubscription`, `FindActiveSubscription`. From M09: `CreditSkip`, `PostCostAbsorbed`, `ChargeLateSkip`. M07 consumes no events. Nothing calls M07 except the front ends and M15 (read and override). Events from M07 create no dependency.
Roles: Customer (acting as the member whose subscription it is), Ops (late-request decisions, requests on behalf of a customer), Finance (reads audit only). Payer: no action rights (section 4.1.8, G-30).
Sources: [CALL] 00:00:44, 00:01:06, 00:01:09, 00:01:19; [REF]; [BKL] S-06, S-07, S-08, O-02. Registers in `docs/02-registers/`. Parent documents: `module-breakdown.md` section 3 (M07), 4, 4.1, 5; `architecture.md` (P3, P4, P5, P10, 9.2); M01 spec (`docs/04-specs/M01-platform-foundation.md`).

## 0. How to read this spec

### 0.1 Flagging convention
Every User-Decision or FDE-Default this spec relies on is written "**assumes X, pending client validation (DEC-nnn)**". Nothing in the decision log is client-validated.

### 0.2 Status labels used inside this spec
| Label | Meaning here |
|---|---|
| (DEC-nnn) with the flag | Taken from the decision log, status as in section 3.1 |
| **Proposed (M07-Pn)** | A design choice made in this spec that no source or decision states. It is **not** a decision until the FDE approves this spec. Listed in section 3.2 |
| Pending | Needs a client or FDE answer. Behaviour is configurable or provisional |
| **Needed (see 7.2)** | An operation of another module that this spec relies on and that is not named, or differs, in `module-breakdown.md` section 3 |

### 0.3 What this spec does not contain
No code, no table definitions, no API contracts, no screen layouts, no provider names.

## 1. Purpose and responsibility

M07 lets a member change one day's meal, or a run of days, **inside the cutoff**: skip a day, pause for a period, redirect a day's meal to another address. It decides whether the request is in time, records it with the rule version that applied, and asks M05 to carry the change and M09 to carry any money effect.

**In scope**
- Request intake and eligibility for skip, pause, redirect against the cutoff, read from the rule in force (architecture P5).
- Cancelling a change before the cutoff (including resuming early from a pause).
- Pause limits (minimum and maximum length).
- Late requests (after the cutoff): the Ops queue, the sick-day exception (DEC-026) and the late redirect (DEC-057).
- The money effect of each case, requested from M09. M07 computes one amount only, the absorbed sick-day cost (DEC-063, M07-P14); M09 posts and validates it.
- The record of every accepted request: who, when, which dates, which rule versions.

**Not here**
- Slot ownership, capacity, order generation, order states (M05). M07 asks; M05 decides what is physically possible.
- Ledger entries, holds, charges, refunds (M09). M07 requests one of M09's named operations.
- The values of rules (section 4.8; most are FDE-Default or Pending).
- Cook-side cancellations (M11). Cook leave (M03).
- Moving a delivery task on a route (M08 reads the changed order).
- Permanent address change, default address (M02, M06). A redirect changes one date only.
- Notification delivery (M13). M07 publishes events.
- Group-level actions: every change is member-level (DEC-019, architecture P10).

## 2. Requirements covered

| ID | Requirement | Source | Status | How M07 covers it |
|---|---|---|---|---|
| FR-03 | Skip a day | CALL 00:00:44; BKL S-06 | Confirmed-Client | 4.2, workflow 5.1 |
| FR-04 | Pause and resume for holidays | CALL 00:00:44; BKL S-07 | Confirmed-Client | 4.3, 5.2, 5.3 |
| FR-05 | Redirect today's meal to another address | CALL 00:00:44; BKL S-08 | Confirmed-Client | 4.4, 5.4, 5.7 |
| BR-01 | Skip/pause/redirect allowed if told in time | CALL 00:00:44 | Confirmed-Client (value pending) | 4.1 (cutoff) |
| BR-02 | Cutoff exists because cooks buy ingredients early | CALL 00:01:06 | Confirmed-Client | Rationale for 4.1.7 (clearing is also cut off) and 4.5 |
| BR-03 | Cutoff not very strict; sick-day exception | CALL 00:01:09 | Confirmed-Client (principle) | 4.5 |
| UR-C1 | Customer: skip, pause, redirect (M07 part) | [REF]; BKL S-06..S-08 | Confirmed-Client (need) | Sections 4, 7.1 |
| BR-04 (supporting) | Customer pays only for what they get | CALL 00:01:19 | Confirmed-Client | 4.6 money table |
| FIN-05 (supporting) | Refunds for skips | BKL P-04 | FDE-Default | 4.6: only holds released after the fact are credited; posting is M09's |
| BR-16 (supporting) | Working days | DEC-018 | User-Decision | Eligibility and cutoff arithmetic through `CalendarService` |
| NFR-10 (supporting) | Rules are runtime configuration | DEC-047 | FDE-Default | 4.1.4, 4.8 |
| NFR-03 (supporting) | Audit of orders and overrides | [REF] 7.1 | Proposed | 4.9 |
| NFR-07 (supporting) | English and Hindi | DEC-006 | User-Decision | Every message and screen string |

Backlog: S-06 (skip with cutoff), S-07 (pause and resume), S-08 (redirect), O-02 (cutoff enforcement). Not in [BKL]: the late-request Ops queue, cancellation of a change, the pause-end job, the cutoff query for the screens (X-10).

## 3. Decisions relied on

### 3.1 Decision-log items
| DEC | Decision (short) | Status | Flag | Used in |
|---|---|---|---|---|
| DEC-025 | Cutoff configurable; default previous working day 18:00 | FDE-Default | **assumes** this, pending client validation | 4.1.3, 4.8 |
| DEC-026 | Sick-day exception: one same-day skip a month at Ops discretion; Dabba absorbs cook cost; after cutoff customer is charged | FDE-Default | **assumes** this, pending client validation | 4.5, 4.6 |
| DEC-027 | Skipped meal credited to wallet, no period extension | FDE-Default | **assumes** this, pending client validation; reinterpreted by DEC-051 | 4.6 |
| DEC-028 | Pause min 1 working day, max 30 days | FDE-Default | **assumes** this, pending client validation | 4.3 |
| DEC-051 | Hold at order generation; an in-time skip means no order and no hold; credit only for holds released after the fact | User-Decision | **assumes** this, pending client validation (Q23) | 4.6 |
| DEC-055 | A skipped or paused date's slot stays held and is not resold; replacement cases may use it | FDE-Default | **assumes** this, pending client validation | 4.7 |
| DEC-057 | Redirect uses the same cutoff; same-day redirect at Ops discretion before a route-freeze time and if the address fits the planned route | FDE-Default | **assumes** this, pending client validation | 4.4, 4.5 |
| DEC-018 | Working days Mon-Fri minus public holidays | User-Decision | **assumes** this, pending client validation | 4.1 |
| DEC-019 | Skips, pauses, redirects are member-level | User-Decision | **assumes** this, pending client validation | 4.1.1 |
| DEC-047 | Rules are versioned, effective-dated runtime configuration | FDE-Default | **assumes** this, pending client validation | 4.1.4 |
| DEC-050 | Dependency rules; M07 calls M05, M06, M09, M01 | User-Decision | **assumes** these rules, pending client validation | Section 7 |
| DEC-063 | M07 supplies the absorbed sick-day amount; M09 only posts (`PostCostAbsorbed`) and validates. Order: `CreditSkip` then `PostCostAbsorbed` | FDE-Default | **assumes** this, pending client validation | 4.5.2, 4.6, 7.2 (audit item 3) |
| DEC-053 | Unused balance carries over while subscription active; no period extension | FDE-Default | **assumes** this, pending client validation | 4.6 (in-time skip leaves the value in the wallet) |
| DEC-016 | Slots reserved for whole period | User-Decision | **assumes** this, pending client validation | 4.1.2 (only reserved dates can be changed) |

### 3.2 Decisions made inside this spec (Proposed, for the FDE to approve or change)
None is in the decision log. They keep the spec complete.

| ID | Proposal | Reason |
|---|---|---|
| M07-P1 | The cutoff, pause limits and route-freeze values are read **as of the target meal date**, not as of the request date. The rule version ID is stored with the request | Order generation reads rules as of the date generated (architecture P4). Using the same date keeps "cutoff" and "order freeze" consistent. An accepted request is never revoked by a later rule change |
| M07-P2 | The window is closed **at** the cutoff instant: accepted only if `Clock.now()` is before it | A boundary must be defined to be testable. Cost: a request at exactly 18:00:00 is late |
| M07-P3 | At most one active change per (subscription, date): a date cannot be skipped and redirected, or be in two pauses, at once. To change, cancel first | Removes ordering ambiguity between marks held by M05. Cost: one more step for the customer |
| M07-P4 | A skip is one date per request. A pause is a date range. A request that contains any date that is not eligible is rejected **whole**, with the earliest allowed start shown | Predictable result; no partial pause the customer did not ask for |
| M07-P5 | The customer can cancel a skip, a redirect or the unelapsed part of a pause (resume), but only for dates whose cutoff has not passed (clearing a mark also changes what the cook buys) | S-07 says "pause and resume" but no rule exists. BR-02 gives the reason for the same cutoff |
| M07-P6 | A pause may only cover dates for which the member holds reservations. A pause adjacent to or overlapping another pause of the same subscription is merged and the merged length must respect `pause.max_days` | Stops a 30-day limit being avoided by chaining. Reservations beyond the period do not exist until renewal (G-32) |
| M07-P7 | A request after the cutoff is not rejected outright. It becomes a **late request** waiting for Ops (status AwaitingOps). Ops can also enter a late request on behalf of a customer. The sick-day exception applies only to the **current business date** (DEC-026 says "same-day") | DEC-026 and DEC-057 give the decision to Ops. The system needs a queue so the decision is recorded and audited |
| M07-P8 | If the monthly sick-day allowance is used up, Ops may still grant a **late skip, charged**: the meal is not delivered, the hold converts to a charge | DEC-026 says "after cutoff the customer is charged". A delivery that will be refused anyway is cheaper not to cook-and-ship. Interpretation not stated by any source (NEW-M07-1) |
| M07-P9 | The sick-day allowance is counted per member and per calendar month of the meal date, counting granted exceptions only | DEC-026 says "a month" without a unit of counting |
| M07-P10 | A redirect carries a full address snapshot (address text, contact, drop instruction) supplied in the request. M07 checks it is complete (shared validation schema) and does not validate it against M02 or the service area. A redirect has no fee | M07 has no call to M02 (DEC-050 list). G-22 is open on price; no source asks for a fee. See conflict note C1 in section 9 |
| M07-P11 | `PauseStarted` is published when a pause is **accepted**, `PauseEnded` when the last paused date has passed (daily job) or the pause is cancelled early | Gives M13 and M15 usable events; no source defines the moment |
| M07-P12 | Only the member can act on a subscription. The payer cannot skip, pause or redirect for a member. Ops can act on behalf | Group privacy and payer rights are open (G-30). Conservative default |
| M07-P13 | Late requests not decided by the end of the meal's business date become Expired (daily job) | A queue must not hold dead items |
| M07-P14 | **Absorbed amount rule (DEC-063).** The amount M07 supplies to `PostCostAbsorbed` is `pricePaise` (from the M05 result) multiplied by the rule `sickday.absorbed_share_bps` (integer basis points, M09-P25), rounded down to whole paise. Value **Pending**, no initial value; `launchCritical` if sick-day grants are wanted at launch. If NotSet, an *Absorbed* grant is refused (fail closed, M01-P3) | DEC-063 makes M07 decide the amount but gives no formula; G-07 and Q4 are open (who bears the ingredient cost). Added after audit item 3 |
| M07-P15 | **Derived keys.** Each M05 and M09 call in one request uses a key derived from the request's idempotency key and the call name (for example `<key>:mark`, `<key>:credit`, `<key>:absorb`, `<key>:charge`), so a retry repeats each call with the same key and has one effect | M05 and M09 operations are idempotent per key; the same key cannot be reused for different calls. Added after audit items 2, 3 |

**On approval,** the FDE should record M07-P1..P15 as decisions.

## 4. Business rules

### 4.1 Common rules (all three change types)

**4.1.1 Level.** A change belongs to one (subscription, business date) pair, that is, to one member (DEC-019, architecture P10). **Assumes** member-level handling, pending client validation (DEC-019).

**4.1.2 Eligible dates.** A target date D is eligible only if all hold:
1. D is a working day (`CalendarService.isWorkingDay`, BR-16; **assumes** DEC-018, pending client validation).
2. The subscription is active and the member holds a reservation for D. M07 learns this from M06 (`GetSubscription(subscriptionRef)`: member, cook, current period, status) and M05 (`GetReservation(subscriptionRef, date)`: `reserved`, `mark`, `orderRef`, `orderState`; 7.2). **Assumes** slots are reserved for the whole period, pending client validation (DEC-016).
3. D has no other active change (M07-P3).
4. The window is open (4.1.3), or the late-request path applies (4.5).

**4.1.3 Cutoff.** The rule `skip.cutoff` is a pair: *n working days before* and *time of day (IST)*. **Assumes** n = 1 and 18:00, pending client validation (DEC-025). The cutoff instant for D is: the date `CalendarService.addWorkingDays(D, -n)` at the time of day, IST. Examples: D = Monday gives the previous Friday 18:00; with a holiday on Wednesday, D = Thursday gives Tuesday 18:00. The window is open if `Clock.now()` is **before** the cutoff instant (**Proposed M07-P2**). The same cutoff applies to skip, pause, redirect and to their cancellation (DEC-057 says skip, pause and redirect share DEC-025; M07-P5 extends it to cancellation).

**4.1.4 Rule version (M07-P1).** All rules in 4.8 are read with `ConfigService.get(key, D)` and the version ID is stored on the request (M01 4.1.6, architecture P5). A request accepted under version V stays valid if the rule later changes. A request that cannot be judged because the rule is NotSet is refused (fail closed, M01-P3).

**4.1.5 Order of checks.** Authorisation (4.1.8), eligible date (4.1.2), rule read, window, type-specific rules, then the action. The first failure is returned with a machine code and a translation key (English and Hindi).

**4.1.6 Atomic action.** An accepted request, the call to M05, any call to M09, the stored request, the audit entry and the outbox event happen in **one database transaction**. If M05 or M09 refuses, nothing is stored and the customer sees the reason. This follows architecture 9.1 (one transaction across modules by interface, not by shared tables).

**4.1.7 Clearing is cut off as well (M07-P5).** Cancelling a skip, cancelling a redirect and resuming early from a pause are accepted only while the window for each affected date is open. After that the date stays as it is. Reason: BR-02, the cook buys ingredients from the order count.

**4.1.8 Who may act.** The member whose subscription it is (checked through M06 `GetSubscription(subscriptionRef)`: the returned member is the caller; where a screen has no subscription reference, `FindActiveSubscription(member, date)` finds it; audit item 15) and Ops on behalf of a customer (audited as an override). **Proposed (M07-P12):** the payer cannot act for a member. Pending G-30. `PermissionChecker` and `OwnershipPolicy` (M01 4.4.4) are used. M07 registers ownership of its own requests.

**4.1.9 Idempotency.** Every request carries a client-generated key. `Idempotency.run(scope "m07.change", key, fingerprint, action)` ensures a retry after a lost response returns the first result and never creates a second change (M01 4.5.6). Same key with different content is a conflict error.

**4.1.10 Race with order generation.** The window can close while a request is in flight. The only authority for "an order already exists" is M05. `MarkDateException` (default `orderPolicy = RefuseIfOrder`) and `ClearDateException` are refused `OrderAlreadyGenerated` when the order for D exists; `SetDateAddress` is refused `OrderTooAdvanced` (PickedUp, OutForDelivery) or `OrderTerminal` (M05 4.3.3, 4.3.7, 4.3.8). M07 maps each refusal to "too late" and, if the member wants, offers the late-request path. Therefore `order.generation_time` (M05) must not be earlier than the cutoff time of day (cross-field check owned by M05/M01, listed in section 9).

### 4.2 Skip (FR-03)
4.2.1 A skip applies to one date D (M07-P4). In time: eligible date, window open, no other change on D.
4.2.2 M07 calls M05 `MarkDateException(subscriptionRef, [D], Skip, reason, key)` with the default `orderPolicy = RefuseIfOrder` and `sickDayGrant = false` (M05 4.3.3). M05 then generates **no order** for D (the order is not created). Because no order exists, **no hold is taken** (**assumes** DEC-051, pending client validation). M07 does **not** call M09 for an in-time skip.
4.2.3 The slot stays held for the subscriber and is not resold; it may be used by M11 replacement cases for that date (**assumes** DEC-055, pending client validation). There is **no period extension** (DEC-027).
4.2.4 A skip on a date inside an active replacement case (M11) is accepted if the window is open; M05 closes the meal. Nothing in M07 calls M11.
4.2.5 The member can cancel the skip while the window is open (4.1.7). M05 `ClearDateException(subscriptionRef, [D], key)` clears it (M05 4.3.7; kind `None` does not exist in M05). M05 refuses it `OrderAlreadyGenerated` if an order exists.

### 4.3 Pause (FR-04)
4.3.1 A pause is an inclusive range of dates start..end. The system expands it to the **working dates with reservations** in that range (`CalendarService.listWorkingDays`); each is looked up with M05 `GetReservation(subscriptionRef, date)` (reserved, mark, order) and then all are marked in one call, M05 `MarkDateException(subscriptionRef, dates[], Pause, reason, key)` (default `RefuseIfOrder`; M05 is all or nothing over `dates`), in the one transaction.
4.3.2 **Length rule.** **Assumes** minimum 1 working day and maximum 30 days, pending client validation (DEC-028). Minimum: the range must contain at least `pause.min_working_days` working dates (`workingDaysBetween`). Maximum: `end - start + 1` calendar days must not exceed `pause.max_days`. A range of Saturday and Sunday only has zero working days and is rejected.
4.3.3 **Start.** Every expanded date must have its window open. If the first date is already past its cutoff, the request is rejected and the earliest allowed start date is returned (M07-P4).
4.3.4 **Reserved dates only (M07-P6).** Dates without a reservation (after the period end, before renewal, G-32) cannot be paused. The request is rejected and the last reservable date is shown. The member pauses again after renewal.
4.3.5 **Adjacent pauses (M07-P6).** A new pause that overlaps or touches an existing pause of the same subscription is merged with it; the merged range must satisfy 4.3.2. Overlap with a skip or redirect fails under M07-P3.
4.3.6 **Money.** Same as skip: no orders, no holds, no credit, no extension (4.6).
4.3.7 **Resume early (M07-P5).** The member picks a resume date. All paused dates from that date on whose window is open are cleared through M05 `ClearDateException(subscriptionRef, dates[], key)`; the pause range is shortened. If the earliest clearable date is later than the requested resume date, the request is rejected and shows it.
4.3.8 **Pause end.** A daily job `m07.pause-close` (through `Jobs`, idempotent per business date) publishes `PauseEnded` for each pause whose last date has passed (M07-P11). Resumption itself needs no action: after the last paused date M05 simply generates orders again.

### 4.4 Redirect (FR-05)
4.4.1 A redirect applies to one date D and sends that date's meal to another address. It is not a change of the default address (M02, M06).
4.4.2 In time: eligible date, window open, address snapshot present and complete (**Proposed M07-P10**). M07 calls M05 `SetDateAddress(subscriptionRef, D, addressSnapshot, key)`. The snapshot holds address text, location if geocoded, contact name, contact phone and drop instruction (M05 4.3.8). The snapshot travels with the reservation; M08 reads the order and never calls M06 (DEC-050).
4.4.3 The member can cancel the redirect while the window is open; M05 `SetDateAddress(subscriptionRef, D, RevertToDefault, key)` restores the reservation's own base address. M05 refuses `SetDateAddress` for a skipped or paused date (`DateExcepted`); this is why a redirect and a skip on one date exclude each other (M07-P3).
4.4.4 **Same-day (late) redirect** is not self-service. See 4.5.
4.4.5 No fee (**Proposed M07-P10**; G-22, Q4).
4.4.6 Whether the new address is inside the service area or whether the one-off address can be geocoded is **not checked here** (G-26). M08 reports a problem at route building.

### 4.5 Late requests and Ops exceptions (BR-03)
4.5.1 **Late request.** A request after the cutoff, for a date that is otherwise eligible, is stored as status AwaitingOps with the type the member asked for (SickDaySkip or LateRedirect), the reason text and the requested outcome, and `LateRequestSubmitted` is published so M13 can alert Ops (**Proposed M07-P7**). Ops can also create a late request on behalf of a customer (a phone call), with the same flow. M07 never accepts a late request without an Ops decision.
4.5.2 **Sick-day skip (DEC-026).** Eligible only if D is the current business date (M07-P7). Decision by Ops through `GrantSickDayException(request, outcome, reason)`. Common steps for both outcomes (audit item 2):
1. M07 calls M05 `MarkDateException(subscriptionRef, [D], Skip, reason, key, orderPolicy = ApplyToOrder, sickDayGrant = true)`. M05 honours `sickDayGrant` only for an Ops actor (else `GrantNotAllowed`) and audits it. If no order exists yet, the reservation is marked and no order will be generated (the result has no order fields). If an order exists, M05 moves it to Skipped from PendingHold, Scheduled, Reassigning or (with the grant) Ready; a NotScheduled order takes the mark and stays NotScheduled. M07 never calls `TransitionOrder` for a skip (M05-P19).
2. The result per date gives `orderRef`, `cook`, `pricePaise`, `previousOrderState`, `orderState` and `holdMayExist` (M05-P32). M07 uses them for the money step. M05 may refuse `OrderTooAdvanced` (PickedUp, OutForDelivery), `OrderTerminal`, `GrantNotAllowed`, `DateAlreadyMarked` (4.5.5).

Outcomes:
- **Allowance left** (granted exceptions for this member in the calendar month of D are fewer than `sickday.max_per_month`; **assumes** 1, pending client validation, DEC-026): outcome *Absorbed*. If `holdMayExist` is true, M07 calls M09 `CreditSkip(orderRef, SICK_DAY, key)` and, when the result is `Released(amountPaise)`, then `PostCostAbsorbed(orderRef, cook, amountPaise absorbed, SICK_DAY, ruleVersionIds[], key)`. **Assumes** DEC-063 (FDE-Default), pending client validation: **M07 computes the absorbed amount** (M07-P14: `pricePaise` times `sickday.absorbed_share_bps`, rounded down); M09 only posts and validates it. The order of the two calls is fixed: release first, then absorb. If `CreditSkip` returns `ReleasedNoFunds` (no hold was ever placed, for example a PendingHold order before the hold step), M07 does **not** call `PostCostAbsorbed`: M09 would refuse it `AmountExceedsOrder` (M09-P30), no cook cost is absorbed for a meal never held, and the request is Accepted with absorbed amount 0. If `holdMayExist` is false or no order exists, M07 makes no M09 call. Who bears the ingredient cost is open (G-07, Q4).
- **Allowance used up:** Ops may grant *Charged* (**Proposed M07-P8**): the meal is not delivered, M07 calls M05 as in step 1, then M09 `ChargeLateSkip(orderRef, key)` (result `Charged(amountPaise, postingId, referenceDate)`). Charged needs an order with a held amount; if there is none (`holdMayExist` false, or M09 answers `NoHold`) the grant is refused, the whole transaction rolls back and the request stays AwaitingOps (NEW-M07-6). Ops may also decline.
- Either way Ops enters a reason; the grant is audited as an override.
- **M09 errors (M09-P22).** Transient (`Busy`, `ProviderUnavailable`, `StorageUnavailable`): M07 retries the call with the **same derived key** a bounded number of times, then rolls back and shows "try again". Permanent (`NoHold`, `AlreadyResolved(state)`, `AmountExceedsOrder`, `CookMismatch`, `DuplicateForOrder`, `InvalidAmount`, `InvalidReason`, `RequesterNotAllowed`): no retry; the whole transaction rolls back (including the M05 mark) and Ops sees the code. `CreditSkip` returning `AlreadyResolved` means the hold was already charged or released otherwise: nothing is changed.
4.5.3 **Late redirect (DEC-057).** Ops may grant a redirect after the cutoff only if `Clock.now()` is before the `redirect.route_freeze_time` of D (rule read as of D) and Ops confirms, with a note, that the new address fits the planned route. **M07 cannot verify route fit** (it has no call to M08). The confirmation is Ops attestation recorded on the request. If the rule is NotSet (Pending today) late redirects are refused (fail closed). Operation: `GrantLateRedirect` (Needed; section 7.1).
4.5.4 **Decline.** Ops declines with a reason; status Declined; `LateRequestDeclined` is published. The meal proceeds as normal and is charged on delivery as usual.
4.5.5 M05 is the final judge of whether the order can still change. A refusal by M05 (`OrderTooAdvanced`, `OrderTerminal`, `GrantNotAllowed`, `DateAlreadyMarked`, `NoReservation`, or for a late redirect `OrderTooAdvanced`, `OrderTerminal`, `DateExcepted`, `InvalidAddress`) leaves the request AwaitingOps with the code shown to Ops; nothing is posted. A `Busy` refusal is retried as in 4.5.2.
4.5.6 **Expiry (M07-P13).** AwaitingOps requests for a date that has ended become Expired (daily job `m07.late-expire`).

### 4.6 Money effect (requested from M09; M07 computes only the absorbed sick-day amount, DEC-063)

| Case | Order exists? | Hold exists? | M07 asks M09 | Result |
|---|---|---|---|---|
| In-time skip or pause | No (never generated) | No | Nothing | Wallet unchanged; value stays in wallet (DEC-053) |
| In-time redirect | Yes, later | Yes, normal | Nothing | Normal flow, charged on delivery |
| Sick-day skip, allowance left, hold exists | Yes | Yes | `CreditSkip(orderRef, SICK_DAY, key)` then `PostCostAbsorbed(orderRef, cook, amountPaise, SICK_DAY, ruleVersionIds[], key)` | Hold released to wallet; Dabba bears the cook cost in the amount M07 computed (M07-P14, **assumes** DEC-063, pending client validation) |
| Sick-day skip, allowance left, no hold (`ReleasedNoFunds`) or no order | Yes or no | No | `CreditSkip` only if `holdMayExist`; no `PostCostAbsorbed` | Nothing absorbed, nothing charged (M09-P30) |
| Sick-day skip, allowance used, granted as Charged | Yes | Yes | `ChargeLateSkip(orderRef, key)` | Hold becomes a charge; meal not delivered; cook payment rule is M09's (G-07) |
| Late redirect granted | Yes | Yes | Nothing | Normal flow |
| Late request declined or expired | Yes | Yes | Nothing | Normal flow |

The in-time cases show why **X-11 is resolved by DEC-051 for M07**: DEC-027 "refund as wallet credit" only has money to credit when a hold exists, which is after the cutoff. Accounts, ledger lines and the bound on the amount are M09's; the only amount M07 decides is the absorbed sick-day cost (DEC-063, M07-P14). M07 passes the rule version IDs and a reason code and stores the returned posting references. **Assumes** DEC-051, pending client validation (Q23). If the client rejects the hold model, this table changes.

### 4.7 Slots (G-31)
M07 never releases a slot. Slots of skipped, paused and redirected dates stay held (DEC-055). Release on subscription end or member exit is M06/M05.

### 4.8 Rules M07 owns
Values are read through `ConfigService`. M07 adds one key (`sickday.absorbed_share_bps`, **Proposed**, M07-P14; to be added to the M01 4.1.9 catalogue on approval) and uses these:

| Key | Type | Initial value | Value status | Note |
|---|---|---|---|---|
| `skip.cutoff` | working days before + time of day | 1, 18:00 | FDE-Default (**assumes** DEC-025, pending client validation) | `launchCritical` |
| `sickday.max_per_month` | count | 1 | FDE-Default (**assumes** DEC-026, pending client validation) | |
| `pause.min_working_days`, `pause.max_days` | count | 1, 30 | FDE-Default (**assumes** DEC-028, pending client validation) | `pause.max_days` is calendar days. Cross-field: min working days not above max days |
| `sickday.absorbed_share_bps` | integer basis points of the order price | none | Pending (**Proposed** key, M07-P14; DEC-063, G-07, Q4) | `launchCritical` if sick-day grants are wanted at launch. Cross-field: at most 10000 (M09 refuses above the hold amount, `AmountExceedsOrder`) |
| `redirect.route_freeze_time` | time of day | none | Pending (DEC-057, G-29) | Owner proposed: M07 (it decides eligibility); M08 reads it for 4.4 of M08. M01 catalogue lists "M07/M08". `launchCritical` only if late redirects are wanted at launch |

Cross-field requirements for other owners: `order.generation_time` not before the cutoff time of day; `redirect.route_freeze_time` not before the cutoff time of day (listed in section 9).

### 4.9 Records and audit
4.9.1 Each accepted, declined, cancelled and expired request is kept (type, member, subscription, dates, requester, requested at (UTC) and business date, cutoff instant computed, rule version IDs, status, decision fields, money effect, the absorbed amount M07 computed and the M09 posting references returned by `CreditSkip`, `PostCostAbsorbed` or `ChargeLateSkip`).
4.9.2 `AuditService.record` entry per accepted request, Ops decision, cancellation. Category: orders for member requests; override for Ops actions. Entries hold references, not the full redirect address (M01 4.3.4).
4.9.3 Rejected self-service attempts (not in time, not eligible) are **not stored**; they are logged with the correlation ID.

## 5. Workflows

### 5.1 Skip in time (happy path)
1. Member opens the day, sees "last time to change: <cutoff instant>" (`GetChangeWindow`, 7.1).
2. Member skips D. API sends request with a client key.
3. M07 checks authorisation (M06), eligibility, reads `skip.cutoff` as of D, checks the window.
4. One transaction: M05 `MarkDateException(subscriptionRef, [D], Skip, reason, key)`, request stored with rule version, audit entry, `MealSkipped` event.
5. Member sees the date as skipped. No money moved.

| Exception | Result |
|---|---|
| Window closed | Offer the late-request path (4.5); nothing changed |
| D not a working day or no reservation | Rejected "not a meal day" |
| D already skipped, paused or redirected | Rejected; cancel the existing change first (M07-P3) |
| `skip.cutoff` NotSet | Refused (fail closed) |
| M05 refuses `OrderAlreadyGenerated` (default `RefuseIfOrder`) | Treated as window closed; nothing stored |
| Same key repeated | First result returned |
| Subscription ended | Rejected |

### 5.2 Pause
As 5.1 but with a range, expanded per 4.3. All dates are marked in one transaction or none. `PauseStarted` is published. Exceptions: length below minimum or above maximum; any date past cutoff (earliest allowed start returned); date without reservation; overlap with a skip or redirect.

### 5.3 Cancel a change or resume early
Member selects the change and dates. Window checked per date (4.1.7). M05 `ClearDateException` clears the marks (refused `OrderAlreadyGenerated` if an order exists: the date stays marked), request updated or Cancelled, `ChangeCancelled` published (`PauseEnded` if a pause ends early). Dates past their cutoff stay marked; the member is told which.

### 5.4 Redirect in time
As 5.1 with an address snapshot; M05 `SetDateAddress(subscriptionRef, D, snapshot, key)` (a skipped or paused date is refused `DateExcepted`, an advanced order `OrderTooAdvanced`); `MealRedirected` published.

### 5.5 Sick-day skip, allowance left
1. Member (or Ops by phone) submits a late request for today.
2. Stored AwaitingOps; `LateRequestSubmitted` published; Ops alert via M13.
3. Ops opens the queue (M15 hosts the inbox; M07 owns the data) and grants with a reason.
4. M07 counts granted exceptions this month; allowance left, outcome Absorbed.
5. One transaction: M05 `MarkDateException(subscriptionRef, [D], Skip, reason, key, ApplyToOrder, sickDayGrant = true)` (the order moves to Skipped inside M05); if `holdMayExist`, M09 `CreditSkip(orderRef, SICK_DAY, key)`, then, if it returned `Released(amount)`, M09 `PostCostAbsorbed(orderRef, cook, absorbedAmount, SICK_DAY, ruleVersionIds[], key)` with the amount M07 computed (M07-P14); request Accepted with money effect and posting references; audit entry (override); `MealSkipped`.
Exceptions: M05 refuses (`OrderTooAdvanced`, `OrderTerminal`, `GrantNotAllowed`) -> request stays AwaitingOps with the code; `sickday.absorbed_share_bps` NotSet -> Absorbed grant refused; `CreditSkip` returns `ReleasedNoFunds` -> no `PostCostAbsorbed`, amount 0; M09 permanent error (for example `AmountExceedsOrder`, `AlreadyResolved`) -> whole transaction rolls back including the M05 mark, Ops sees the code; M09 transient error -> retry with the same derived key, then roll back; request not today -> not eligible; Ops declines -> 4.5.4.

### 5.6 Sick-day skip, allowance used
Same as 5.5 up to step 4; the screen shows "allowance used". Ops may grant *Charged* (M07-P8) or decline. On Charged: M05 `MarkDateException(... ApplyToOrder, sickDayGrant = true)`, M09 `ChargeLateSkip(orderRef, key)`, `MealSkipped` with outcome Charged. If there is no held amount (`NoHold`), the grant is refused and everything rolls back (NEW-M07-6).

### 5.7 Late redirect
Ops opens a late redirect request, confirms the route fit with a note, grants. Checks: before `redirect.route_freeze_time` of D; address snapshot complete. M05 `SetDateAddress(subscriptionRef, D, snapshot, key)` (an order in PendingHold to Reassigning takes the address; PickedUp or later is refused `OrderTooAdvanced`). `MealRedirected`. M08 picks up the changed order address on its next order refresh.

### 5.8 Daily jobs
`m07.pause-close`: publishes `PauseEnded` for pauses ended. `m07.late-expire`: expires stale late requests. Both registered with `Jobs`, idempotent per business date, run history visible to Ops (M01 4.5).

### 5.9 Window query
`GetChangeWindow(subscription, dates)` returns for each date the cutoff instant and whether the window is open, or "not set". Read-only; used by the customer app and Ops.

## 6. Data entities and key constraints

### 6.1 Entities owned by M07
Conceptual.

| Entity | Key fields | Constraints |
|---|---|---|
| ChangeRequest | ID, type (Skip, Pause, Redirect, SickDaySkip, LateRedirect), member ref, subscription ref, requester (user and role), requested at (UTC), business date of request, status (Accepted, AwaitingOps, Declined, Cancelled, Expired), reason, outcome (None, Absorbed, Charged), absorbed amount (paise, computed by M07), M09 posting refs (release, absorbed cost, late charge), M05 result (`orderRef`, `cook`, `pricePaise`, `previousOrderState`, `orderState`), rule version IDs (cutoff, pause limits, sick-day, route-freeze, as used), cutoff instant, decision (by, at, reason, route-fit note), idempotency key | Unique idempotency key per scope; rule version IDs mandatory on Accepted; decision fields mandatory when decided by Ops |
| ChangeDate | request, business date, state (Marked, Cleared), address snapshot (Redirect only), cleared at | At most one Marked row per (subscription, date) (M07-P3); a date is a working day with a reservation when created |
| (derived) SickDayUsage | per member per month | Count of Accepted SickDaySkip requests; not stored separately |

Address snapshots are personal data: kept in M07 only as needed for the audit of what was asked; deleted per retention rules (G-27).

### 6.2 Invariants the database must enforce
1. At most one active (Marked) ChangeDate per (subscription, business date).
2. A request in a final status (Accepted, Declined, Cancelled, Expired) is never reopened; a correction is a new request.
3. An idempotency key is unique per scope.
4. No physical delete of requests (audit).

### 6.3 Events published
| Event | When | Consumers | Note |
|---|---|---|---|
| `MealSkipped` | In-time skip accepted; late skip granted | M13, M15 (module-breakdown 5 also lists M08; M08 builds from M05 by pulling and does not consume it, M08-P14) | In module-breakdown section 5. Payload: `subscriptionRef`, `date`, `outcome` (None, Absorbed, Charged), `orderRef?`, `occurredAt` |
| `PauseStarted` | Pause accepted (M07-P11) | M08, M13, M15 | In section 5 |
| `PauseEnded` | Last paused date passed, or pause ended early | M08, M13, M15 | In section 5 |
| `MealRedirected` | Redirect accepted or late redirect granted | M08, M13, M15 | In section 5 |
| `LateRequestSubmitted` | Late request stored AwaitingOps | M13, M15 | **New**, Proposed (not in module-breakdown 5) |
| `LateRequestDeclined` | Ops declines | M13 | **New**, Proposed |
| `ChangeCancelled` | A change cancelled before cutoff | M13, M15 | **New**, Proposed |

Events are notifications only. M08 learns of a changed order by reading M05; no module's state is changed because M07 published (DEC-050, M01 4.5.5).

## 7. Interfaces

### 7.1 Provided (called by front ends and M15)
| Operation | Purpose | Notes |
|---|---|---|
| `RequestSkip(subscription, date, key)` | In-time skip; or late request if the window is closed | module-breakdown name |
| `RequestPause(subscription, start, end, key)` | In-time pause | module-breakdown name |
| `RequestRedirect(subscription, date, addressSnapshot, key)` | In-time redirect; or late request | module-breakdown name |
| `GrantSickDayException(request, outcome, reason)` | Ops decision on a SickDaySkip | module-breakdown name; outcome Absorbed or Charged. Ops role required (M05 honours `sickDayGrant` for Ops only) |
| `GrantLateRedirect(request, routeFitNote, reason)` | Ops decision on a LateRedirect | **Needed**: not in module-breakdown section 3 |
| `DeclineLateRequest(request, reason)` | Ops declines | **Needed** |
| `CancelChange(request, dates, key)` | Cancel a skip, redirect or the rest of a pause | **Needed** |
| `GetChangeWindow(subscription, dates)` | Cutoff and open/closed per date | **Needed** (read) |
| `ListChanges(filters)`, `ListLateRequests` | Customer view; Ops queue; M15 | **Needed** (read) |

### 7.2 Interfaces of other modules (called by M07)
Aligned to the provider specs as written (audit items 2, 3, 15): M05 sections 4.3.3, 4.3.7, 4.3.8, 4.3.10, 7.1.1; M06 section 7 (M06-P12); M09 sections 4.2.1, 4.5.4, 4.5.6, 4.5.13, 4.5.14, 7.1.1, 7.1.2. Providers win: M07 adapts to their names. Where the module-breakdown differs, the provider spec is the reference.

**M01 (specified):** `ConfigService.get`, `CalendarService` (`isWorkingDay`, `addWorkingDays`, `workingDaysBetween`, `listWorkingDays`, `previousWorkingDay`), `Clock.now()` and `businessDate()`, `AuditService.record`, `EventPublisher.publish`, `Idempotency.run`, `Jobs.register/schedule`, `Translations`, `PermissionChecker`, `OwnershipPolicy`. All named as in M01 spec 7.1.

**M05** (all take a key, join M07's unit of work, are idempotent per key; `Busy` is Transient, all other codes Permanent)
| Operation | Used for | Result and refusals M07 handles |
|---|---|---|
| `GetReservation(subscriptionRef, date)` | Eligibility, current mark, order presence; pause expansion (one call per date) | `reserved`, `reservationRef`, `kind`, `cook`, `mark`, `movedTo`, `address`, `orderRef`, `orderState`. No reservation is `reserved = no`, not an error |
| `MarkDateException(subscriptionRef, dates[], kind, reason, key, orderPolicy = RefuseIfOrder, sickDayGrant = false)` | Kind **Skip** (in time and sick-day) and **Pause** only. In time: defaults. Sick-day or Ops path: `orderPolicy = ApplyToOrder`, `sickDayGrant = true` | Per date: `previousMark`, `orderRef`, `cook`, `pricePaise`, `previousOrderState`, `orderState`, `holdMayExist`. Refusals: `OrderAlreadyGenerated` (maps to "too late"), `OrderReadyNeedsGrant` (cannot occur with the grant), `OrderTooAdvanced`, `OrderTerminal`, `DateAlreadyMarked`, `GrantNotAllowed`, `KindNotAllowedForCaller`, `NoReservation`, `IdempotencyConflict`, `Busy`. All or nothing over `dates`. A Skip or Pause may replace a CookUnavailable mark (4.2.4). Marked dates produce no order and no hold; the slot stays held (DEC-055) |
| `ClearDateException(subscriptionRef, dates[], key)` | Cancel a skip or resume early (Skip and Pause marks only; M07 is the only caller) | `clearedDates`. Refusals: `OrderAlreadyGenerated`, `KindNotClearable`, `NoReservation`, `CallerNotAllowed`, `IdempotencyConflict`, `Busy`. A date with no mark is a no-op success. There is no kind `None` |
| `SetDateAddress(subscriptionRef, date, address, key)` | `address` is a snapshot (address text, location if geocoded, contact name, contact phone, drop instruction) or `RevertToDefault` | Refusals: `NoReservation`, `DateExcepted`, `OrderTooAdvanced`, `OrderTerminal`, `InvalidAddress`, `IdempotencyConflict`. M07 decides the time limit |
| Generation rule | M05 generates no order for a Skip or Pause mark | |

M07 never calls `TransitionOrder` for a skip: a skip is not an event of M05's table (M05-P19). M07 does not call `GetOrder` or `ListReservations` (M11 and M15 callers only).

**M06** (M06-P12)
| Operation | Used for |
|---|---|
| `GetSubscription(subscriptionRef)` | Member, cook, current period, status: authorisation (the caller is the member) and "subscription active" |
| `FindActiveSubscription(member, date)` | The subscription reference when a screen or Ops lookup has the member and date only |

M07 does not call `GetGroupView` (that is the customer-app view; audit item 15). No other M06 call.

**M09** (M07 is the requester; M09 joins M07's unit of work, M09-P23)
| Operation | Used for | Result and errors M07 handles |
|---|---|---|
| `CreditSkip(orderRef, reason, key)` | Reason `SICK_DAY` (Absorbed) or `OPS_GRANT`. Releases the hold only; posts no cost | `Released(amountPaise)`, `ReleasedNoFunds` (no hold: M07 then skips `PostCostAbsorbed`), `AlreadyResolved(state)` (Permanent). Errors: `InvalidReason`, `RequesterNotAllowed`, `IdempotencyConflict`, `Busy` |
| `PostCostAbsorbed(orderRef, cook, amountPaise, cause, ruleVersionIds[], key)` | After `CreditSkip`, `cause` `SICK_DAY` or `OPS_DECISION`. **M07 supplies `amountPaise`** (**FDE-Default, DEC-063**, assumes this, pending client validation; M07-P14); `cook` and the price come from the M05 result | `postingId`. Errors: `NoHold`, `CookMismatch`, `AmountExceedsOrder`, `DuplicateForOrder`, `InvalidAmount`, `RequesterNotAllowed`, `IdempotencyConflict`, `Busy` |
| `ChargeLateSkip(orderRef, key)` | Charged outcome (M07-P8): hold converted to a charge, meal not delivered | `Charged(amountPaise, postingId, referenceDate)` or `AlreadyResolved(state)`. Errors as `ChargeDelivered`: `NoHold`, `RequesterNotAllowed`, `IdempotencyConflict`, `Busy` |

Error classes (M09-P22): Transient `Busy`, `ProviderUnavailable`, `StorageUnavailable`: retry with the same key. Permanent (all others): no retry, roll back, show the code. Name map (M09-P28): the earlier drafts `CreditSkip(order, SickDayAbsorbed, ruleVersionIds, key)` and `ChargeDelivered(order, LateSkipCharged)` no longer exist in M07.

### 7.3 Called by
Front ends (customer app, admin app), M15 (reads and Ops actions). No business module calls M07.

### 7.4 Screens
Customer app: skip, pause, redirect, cancel, "last time to change". Admin app: late-request queue with decision actions (M15 hosts the inbox, M07 owns the data and use cases). English and Hindi.

### 7.5 External adapters
None.

## 8. Non-functional requirements
Targets are **Proposed** (architecture 12). Basis: **assumes** 2,000 subscribers, pending client validation (DEC-001).

| Attribute | Target | Requirement |
|---|---|---|
| Cutoff correctness | 0 requests accepted at or after the cutoff instant in boundary tests, including IST midnight, weekends and holidays | BR-01, BR-02 |
| Evening peak | Many requests arrive just before 18:00. Interactive response p95 under 500 ms with 200 requests in one minute | NFR-05 |
| Atomicity | No request stored without its M05 effect, and no M05 effect without the stored request | 4.1.6 |
| Idempotency | A retried request has one effect | 4.1.9 |
| Audit | Every accepted request and Ops decision has an entry in the same transaction | NFR-03 |
| Language | English and Hindi for all text including errors | NFR-07 |
| Fail closed | NotSet rule means refusal, never a default | M01-P3 |

## 9. Open gaps

| ID | Gap | Effect on this spec |
|---|---|---|
| G-07 | Cutoff value; who pays the cook's ingredient cost (Q4) | 4.3.2, 4.5.2: FDE-Default values; payment of cook cost is M09's |
| G-22 | Redirect price; sick-day cost | M07-P10 (no fee); 4.5.2 delegates amounts to M09 |
| G-29 | Daily timeline; same-day redirect | DEC-057 followed; `redirect.route_freeze_time` Pending; late redirects refused until set |
| G-31 | Slot release on skip, pause | 4.7 follows DEC-055 |
| X-11 / G-25 | Wallet semantics | Resolved by DEC-051 for this spec (4.6); client to confirm (Q23) |
| G-26 | Service area, redirect address validity | 4.4.6: not checked here |
| G-30 | What a payer may see or do | M07-P12: payer cannot act |
| G-32 | Renewal | 4.3.4: pauses stop at the reserved period end |
| Q4, Q23, Q27, Q28, Q29 | Cutoff and cook cost; wallet; timeline; group privacy; slot release | Open |
| **NEW-M07-1** | After the sick-day allowance is used, what does Dabba do for a skip request after the cutoff: refuse and deliver, or accept and charge | M07-P8 assumes Ops may grant a charged late skip |
| **NEW-M07-2** | Is there a cumulative limit of paused days per period, so that two 30-day pauses cannot empty a monthly subscription | Only merge-and-limit of adjacent pauses (M07-P6) |
| **NEW-M07-3** | Sick-day exception for tomorrow's meal when the member falls ill after the cutoff the evening before | M07-P7 limits it to the current business date |
| **NEW-M07-4** | Redirect to an address outside the service area or one that cannot be geocoded | 4.4.6: not checked |
| **NEW-M07-6** | A sick-day grant (*Absorbed* or *Charged*) for an order that has no hold yet (PendingHold before M06's hold step, or NotScheduled): *Absorbed* gives amount 0 (M09-P30); *Charged* cannot be posted (`NoHold`). Is a late skip then free, or refused, or does the hold step run first | Charged grant refused and rolled back; Absorbed grants with amount 0. **Proposed**; FDE to rule |
| **NEW-M07-7** | The formula and value of the absorbed sick-day amount (`sickday.absorbed_share_bps`): the whole order price, the cook's share, or a fixed sum; whether ingredient cost is included | M07-P14 Proposed formula; value Pending (G-07, Q4, DEC-063) |
| **NEW-M07-5** | Cross-field rule owners: `order.generation_time` and `redirect.route_freeze_time` must not be before the cutoff time of day | Needs a rule-definition check in M01/M05 |

Conflicts and discrepancies found while writing (also in the report to the FDE):
- **C1.** M07 needs an address for a redirect, but M07 has no call to M02 (DEC-050 list). Accepted here: the address snapshot travels in the request (M07-P10). The alternative is to add M02 to M07's call list (acyclic: M02 calls only M01). FDE to decide.
- **C2.** DEC-026 reads "after cutoff customer is charged" without saying whether the meal is then delivered. Treated by M07-P8; Q4 should settle it.
- **C3.** `module-breakdown` 3 lists `MarkDateException(reservation, kind)` with no clear operation. Resolved by aligning to M05: `ClearDateException` exists and kind `None` does not (audit item 2).
- **C4.** M01 4.1.9 lists `redirect.route_freeze_time` owner as "M07/M08". This spec assigns owner M07.
- **C5.** DEC-027 (credit a skipped meal) versus DEC-051 (no order and no hold on an in-time skip): resolved by DEC-051 for money; wording of DEC-027 should be updated in the decision log by the FDE.

## 10. Acceptance criteria

Each is testable. "Fixed clock" means the test supplies `Clock`. Tests run against a real PostgreSQL. M05, M06 and M09 may be test doubles that obey the contracts in 7.2. Fixture: Mon-Fri working days; subscription S for member A with reservations for all working days of January 2027; `skip.cutoff` = 1 working day, 18:00 (initial seed). IST 18:00 = 12:30 UTC.

| ID | Criterion | Covers |
|---|---|---|
| AC-01 | Skip of Monday 2027-01-11 with the clock at Friday 2027-01-08 12:29 UTC is accepted. At 12:30 UTC it is not accepted and the late-request path is offered (nothing changed in M05) | 4.1.3, M07-P2 |
| AC-02 | With a holiday on Wednesday 2027-01-13, a skip of Thursday 2027-01-14 has cutoff Tuesday 2027-01-12 18:00 IST | 4.1.3 |
| AC-03 | An accepted in-time skip results in one M05 `MarkDateException(subscriptionRef, [D], Skip, reason, key)` call (default `RefuseIfOrder`, `sickDayGrant = false`), no M09 call, a stored request holding the `skip.cutoff` version ID that applied, one audit entry and one `MealSkipped` event, in one transaction. A forced failure in the M05 call stores nothing | 4.1.6, 4.2.2, 4.9 |
| AC-04 | Ops schedules a new cutoff effective 2027-02-01. A skip for 2027-01-29 made on 2027-01-20 is judged with the old version; one for 2027-02-02 with the new; each request stores its own version ID. After the change, the earlier accepted request remains valid | M07-P1, 4.1.4 |
| AC-05 | With `skip.cutoff` NotSet the request is refused with a "rule not set" error; nothing is changed | 4.1.4 |
| AC-06 | Skip of a Saturday, of a holiday, or of a date with no reservation is rejected with distinct codes | 4.1.2 |
| AC-07 | Skipping an already skipped date, or redirecting a skipped date, is rejected; after `CancelChange` the second action is accepted | M07-P3 |
| AC-08 | The same request key sent 20 times in parallel yields one change and identical responses; the same key with a different date returns a conflict | 4.1.9 |
| AC-09 | A caller who is only the payer, or another member, is rejected; Ops acting on behalf is accepted and audited as an override | 4.1.8, M07-P12 |
| AC-10 | Race: M05 refuses `MarkDateException` with `OrderAlreadyGenerated` (or `ClearDateException` with `OrderAlreadyGenerated`, or `SetDateAddress` with `OrderTooAdvanced`) although the cutoff check passed; M07 stores nothing and returns "too late" | 4.1.10 |
| AC-11 | Pause Monday 2027-01-11 to Friday 2027-01-15 marks 5 dates; 1 working day passes the minimum; a Saturday-Sunday-only range is rejected (zero working days) | 4.3.1, 4.3.2 |
| AC-12 | A 30-day pause is accepted, a 31-day pause is rejected. Changing `pause.max_days` to 21 effective a future date rejects a 30-day pause for dates from then | 4.3.2, 4.8 |
| AC-13 | A pause whose first date is past its cutoff is rejected as a whole, returning the earliest allowed start; no date is marked | 4.3.3, M07-P4 |
| AC-14 | A pause running past the last reserved date is rejected and returns the last reservable date | 4.3.4, M07-P6 |
| AC-15 | A second pause adjacent to an existing one is merged; if the merged length exceeds the maximum it is rejected | 4.3.5, M07-P6 |
| AC-16 | Resume early: with the clock before the cutoff of Wednesday, a resume from Wednesday calls M05 `ClearDateException` for Wednesday onwards; with the clock after, the earliest clearable date is shown and nothing is cleared for the earlier ones | 4.3.7, 4.1.7 |
| AC-17 | `PauseStarted` is published at acceptance; the daily job publishes `PauseEnded` once per ended pause, and a second run of the job for the same business date publishes none | 4.3.8, M07-P11 |
| AC-18 | A redirect in time calls M05 `SetDateAddress(subscriptionRef, D, snapshot, key)` and publishes `MealRedirected`; an incomplete snapshot is rejected; cancelling calls `SetDateAddress(..., RevertToDefault, key)`; a date already skipped is refused by M05 `DateExcepted` and M07 reports it | 4.4 |
| AC-19 | A late redirect before `redirect.route_freeze_time` is granted by Ops with a route-fit note and applied; the same request after the freeze time, or with the rule NotSet, is refused; a grant without a route-fit note is refused | 4.5.3 |
| AC-20 | A request after the cutoff creates an AwaitingOps request, publishes `LateRequestSubmitted`, and changes nothing in M05 or M09 until Ops decides | 4.5.1, M07-P7 |
| AC-21 | Sick-day grant with allowance 1 and no earlier grant this month, order Scheduled, price 15000 paise, `sickday.absorbed_share_bps` 10000: M05 `MarkDateException(Skip, ApplyToOrder, sickDayGrant = true)` (no `TransitionOrder` call), then M09 `CreditSkip(orderRef, SICK_DAY, key)`, then `PostCostAbsorbed(orderRef, cook, 15000, SICK_DAY, ruleVersionIds, key)` in that order; outcome Absorbed, both posting references stored, one audit entry, `MealSkipped`; a forced M09 failure (permanent) rolls everything back including the M05 mark | 4.5.2, 4.6 |
| AC-22 | A second sick-day request in the same month cannot be granted as Absorbed; granted as Charged it calls M09 `ChargeLateSkip(orderRef, key)` and neither `CreditSkip` nor `PostCostAbsorbed`; in the next calendar month the allowance is available again | 4.5.2, M07-P8, M07-P9 |
| AC-23 | A sick-day request for a date other than the current business date is not eligible | M07-P7 |
| AC-24 | Declined and Expired late requests change nothing in M05 or M09; `LateRequestDeclined` is published; the expiry job is idempotent | 4.5.4, 4.5.6 |
| AC-25 | If M05 refuses `MarkDateException` (`OrderTooAdvanced` for an order already picked up, or `OrderTerminal`), the request stays AwaitingOps with the code and nothing is posted to M09 | 4.5.5 |
| AC-26 | No M09 call is made for any in-time skip, pause or redirect (test doubles record zero calls) | 4.6 |
| AC-27 | A static check finds no direct system-clock use, no rule read except through `ConfigService`, no working-day arithmetic outside `CalendarService`, no call outside the call list M01, M05, M06, M09, and none to `TransitionOrder`, `GetGroupView`, `GetOrder`, `ListReservations`, kind `None`, `ChargeDelivered` or `Post` | M01 4.8.5, DEC-050 |
| AC-28 | Every user-visible string and error of M07 exists in English and Hindi | NFR-07 |
| AC-29 | `GetChangeWindow` returns the same cutoff instant that a request uses; for NotSet it returns "not set" | 5.9 |
| AC-30 | Absorbed amount (DEC-063): with price 15000 paise and `sickday.absorbed_share_bps` 5000 M07 passes `amountPaise` 7500 to `PostCostAbsorbed`; with 3333 bps it passes 4999 (rounded down); M09 is never asked to compute it. With the rule NotSet an *Absorbed* grant is refused and nothing is changed | 4.5.2, M07-P14 |
| AC-31 | `CreditSkip` returns `ReleasedNoFunds` (order was PendingHold with no hold): M07 makes no `PostCostAbsorbed` call, the request is Accepted with absorbed amount 0 and no cost posting reference. A *Charged* grant for the same order gets `NoHold` from `ChargeLateSkip`: the transaction rolls back and the request stays AwaitingOps | 4.5.2, M09-P30, NEW-M07-6 |
| AC-32 | Permanent M09 errors (`AmountExceedsOrder`, `AlreadyResolved`, `CookMismatch`, `DuplicateForOrder`) roll back the M05 mark and the request, with the code shown to Ops. A transient `Busy` is retried with the same derived key and the retry has one effect; after the bounded retries the transaction rolls back | 4.5.2, M09-P22, M07-P15 |
| AC-33 | A sick-day grant by a non-Ops actor is refused (M05 `GrantNotAllowed`) and nothing is posted. A sick-day grant where no order exists yet marks the reservation, makes no M09 call and counts against the allowance | 4.5.2 |
| AC-34 | Authorisation uses M06 `GetSubscription(subscriptionRef)` (caller equals the returned member) and `FindActiveSubscription(member, date)` for lookups; the test doubles record no `GetGroupView` call | 4.1.8, audit item 15 |
| AC-35 | Eligibility uses M05 `GetReservation(subscriptionRef, date)`: `reserved = no` gives "not a meal day"; a pause over 5 dates makes 5 lookups and one `MarkDateException(dates[], Pause)` call | 4.1.2, 4.3.1 |

## 11. Traceability

| Source or requirement | Spec section | Acceptance |
|---|---|---|
| FR-03, BKL S-06 | 4.2, 5.1 | AC-01..10 |
| FR-04, BKL S-07 | 4.3, 5.2, 5.3 | AC-11..17 |
| FR-05, BKL S-08 | 4.4, 5.4, 5.7 | AC-18, 19 |
| BR-01, BR-02, BKL O-02 | 4.1, 4.8 | AC-01, 02, 04, 05, 29 |
| BR-03, DEC-026 | 4.5 | AC-20..25 |
| DEC-025, 028, 057 | 4.1.3, 4.3, 4.5.3, 4.8 | AC-01, 12, 19 |
| DEC-027, 051, 053 | 4.6 | AC-03, 21, 22, 26 |
| DEC-063 (absorbed amount), M09 error classes | 4.5.2, 4.6, 7.2 | AC-21, 30, 31, 32 |
| DEC-055 | 4.2.3, 4.7 | AC-03 (no release call) |
| DEC-050, M01 4.8.5 | Section 7 | AC-27, 34, 35 |
| NFR-03 | 4.9 | AC-03, 09, 21 |
| NFR-07 | All | AC-28 |

[BKL] coverage: S-06 (4.2), S-07 (4.3), S-08 (4.4), O-02 (4.1). Not in [BKL]: late-request queue (4.5), cancellation (M07-P5), daily jobs (5.8), window query (5.9) (X-10).

## 12. Approval

| Item | State |
|---|---|
| FDE review | **Pending. Stop here for review** |
| M07-P1..P15 | Proposed; to be approved, changed or rejected by the FDE |
| New events `LateRequestSubmitted`, `LateRequestDeclined`, `ChangeCancelled` | Proposed; add to module-breakdown section 5 on approval |
| New operations `GrantLateRedirect`, `DeclineLateRequest`, `CancelChange`, `GetChangeWindow`, `ListChanges` | Proposed; add to module-breakdown section 3 on approval |
| Interfaces of other modules (7.2) | Aligned to the M05, M06 and M09 specs as written on 2026-12-17 (section 13) |
| New gaps NEW-M07-1..7; conflicts C1..C5 | To be added to the registers by the FDE |
| Client validation | Not started. Every flagged item above is unvalidated |
| After approval | Update `docs/05-traceability/matrix.md`; record decisions; then M08 and M11 cross-checks |

## 13. Cross-spec audit response (Phase 2, 2026-12-17)
Source: `_cross-spec-audit.md`. Providers win; nothing here upgrades a status.

| Audit item | Change in this spec |
|---|---|
| 2 (M07 vs M05) | Calls now `MarkDateException(subscriptionRef, dates[], kind, reason, key, orderPolicy, sickDayGrant)` with kinds Skip and Pause only, and `ClearDateException`; kind `None` and `TransitionOrder(order, Skip)` removed (4.2.2, 4.2.5, 4.3.1, 4.3.7, 4.5.2, 7.2). Skip after generation uses `ApplyToOrder` with `sickDayGrant = true` on the Ops path; in time the default `RefuseIfOrder` gives `OrderAlreadyGenerated` (4.1.10). Lookup by (subscription, date) is `GetReservation` (4.1.2, 7.2). `SetDateAddress(subscriptionRef, date, address or RevertToDefault, key)` (4.4, 7.2). M05 result fields `cook`, `pricePaise`, `holdMayExist` feed the M09 calls |
| 3 (M07 vs M09) | `CreditSkip(orderRef, reason, key)` then `PostCostAbsorbed(orderRef, cook, amountPaise, cause, ruleVersionIds[], key)` with M07 computing the amount (DEC-063, M07-P14, FDE-Default, pending client validation); `ChargeLateSkip(orderRef, key)`; `ReleasedNoFunds` and `AmountExceedsOrder` handled (M09-P30); transient and permanent error classes (4.5.2, 4.6, 7.2). `ChargeDelivered(order, LateSkipCharged)` and a reason-and-rule-version `CreditSkip` removed |
| 15 (M07 vs M06) | M07 uses M06 `GetSubscription` and `FindActiveSubscription`; `GetGroupView` is no longer called (4.1.2, 4.1.8, 7.2) |
| Events | M07 consumes none. `MealSkipped` consumers corrected: M08 pulls from M05 (M08-P14) and does not consume it; payload stated (6.3) |
| New | M07-P14, M07-P15, rule `sickday.absorbed_share_bps`, NEW-M07-6, NEW-M07-7, AC-30..35. Existing AC IDs kept; AC-03, 10, 16, 18, 21, 22, 25, 27 reworded in place |
