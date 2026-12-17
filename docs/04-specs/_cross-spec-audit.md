# Cross-spec consistency audit (14 draft specs)

Written 2026-12-17 by an independent read-only audit of M01..M09, M11..M15. Not a source of truth: where this differs from a spec, the spec is what is written; this file lists where specs disagree with each other. **Items 1, 9 and 10 (the three rulings) were resolved on 2026-12-17 (DEC-060, DEC-061, DEC-062, FDE-Default, pending client validation); all other items are still unfixed.** Registers X-14..X-27 and G-40..G-75 cover the decisions behind many items.

Provider rule of thumb for fixes: M05 and M09 are lower layers, so callers (M06, M07, M08, M11, M12, M13, M14, M15) should be aligned to the providers' signatures, except where an FDE ruling is needed (marked **Ruling**).

## Fix status (2026-12-17, end of Phase 1 and 2)
Reported fixed by the spec editors (not yet independently re-audited): items 1-20, 22, 23, 26-30 (item 11 incl. the M04 follow-up); item 21 partly (module-breakdown 1.1 has the DEC-060 and DEC-062 edges; M15 command edges E1..E6 are Proposed in M15 7.2 only). **Not done:** item 24 (rule ownership catalogue in M01), item 25 check, M01 `FileStorage` callers (G-105). New findings from the fixes are in G-93..G-107 and X-32..X-36. Rulings made: DEC-060..064. Next: an independent re-audit of all 14 specs.

## Blocking (two specs cannot both be implemented)
1. **RESOLVED (DEC-060). M03 vs M09, payee details. Ruling (X-14).** M09 owns the destination, M03 calls M09; both specs now provide and call the two operations. Original finding:  M03 calls `M09.SetPayeeDetails` / `GetPayeeStatus`; M09 provides neither and says an M03 call is forbidden. Either add both to M09 section 7.1 (new edge M03 to M09) or drop M03's calls and let M09 own the screen. Also fix M09 4.9.3.
2. **M07 vs M05, date exceptions.** M07 uses `MarkDateException(reservation, kind)` with kind `None` to clear and expects refusal `OrderAlreadyGenerated`; M05 has `MarkDateException(subscriptionRef, dates[], kind, reason, key)` with kinds Skip, Pause, CookUnavailable, a separate `ClearDateException`, and applies a skip to an existing order instead of refusing. M07 calls `TransitionOrder(order, Skip)` but M05's table has no such event. M07 needs a lookup by (subscription, date); M05 has none. `SetDateAddress` signatures differ. Fix: align M07 to M05; M05 to define skip-after-generation and a sick-day grant flag.
3. **M07 vs M09, sick-day and late skip.** M07 calls `CreditSkip(order, reason, ruleVersionIds, key)` and `ChargeDelivered(order, LateSkipCharged)`; M09 has `CreditSkip(orderRef, key)` (release hold only), `ChargeLateSkip(orderRef, key)`, and expects M07 to request `Post(COST_ABSORBED)`. Fix: M07 calls `CreditSkip` then `Post`, and `ChargeLateSkip`. Settle who decides the absorbed amount.
4. **M08 vs M09, delivery charge and release.** M08 calls `ChargeDelivered(order, outcome, effectiveTime, businessDate, key)` and `CreditSkip(order, FailedNotCharged)` with fault party incl. Cook; M09 has `ChargeDelivered(orderRef, deliveredAt, key)`, `ChargeFailedDelivery`, `ReleaseHold(orderRef, reason, key)` with reasons DABBA_FAULT, RIDER_FAULT, REPLACED, CANCELLED (no cook fault). M08 also wants transient/permanent error classes. Fix: align M08 to M09; add a cook-fault reason or mapping; define error classes.
5. **M08 vs M05 (and M03), order feed and pickup point.** M08 calls `M05.ListOrders(date, filter)` (M05 has `ListOrdersByState`) and needs the kitchen pickup address on the order; M05's snapshot and order carry none and M05 does not list `M03.GetCook`. M08 creates Held tasks for Reassigning orders; M05 hands orders over only when Scheduled. Fix: M05 adds pickup point and a list operation; decide on Held tasks.
6. **M11 vs M05, replacement protocol.** M11 calls `ListAffectedMeals`, `MoveMeal` (atomic), `TransitionOrder(NoReplacement)`, `MarkDateException(Unresolved)`; M05 has `ListReservations`, `Reserve(kind=Replacement)` + `Release` + `TransitionOrder`, event `Cancel`, and kinds Skip/Pause/CookUnavailable. M05 says M11 calls `MarkDateException(CookUnavailable)`; M11 does not. `GetAvailability` has no replacement-eligible slots. State names: M11 "Reassigned" vs M05 Reassigning then PendingHold. Fix: one agreed replacement protocol, using M05's names.
7. **M11 vs M09, replacement hold.** M11 calls `ReplaceHold` and `CreditSkip(order, NoReplacement)`; M09 expects `ReleaseHold(REPLACED)` + `PlaceHold` and `ReleaseHold(CANCELLED)`. Fix: M11 to M09's names.
8. **Compensation and referral credit (M09 vs M11, M12, M14).** M09 offers `Post(reason, lines, refs, key)` with the caller supplying lines; M12, M11, M14 expect named operations (`PostCompensation`, referral credit) that build lines internally. Fix: M09 adds reason-coded operations and states how a cook recovery line is expressed.
9. **RESOLVED (DEC-061: claim by call). M06 vs M14, trial claim. Ruling.** M06 4.11.1 aligned to M14-P1. Original finding:  M14 expects `CheckTrialEligibility(user, key, Claim)` inside the checkout transaction and publishes `TrialStarted` from it; M06 only previews and refuses trial items, saying M14 learns of a trial from `SubscriptionActivated`. Decide claim by call or by event.
10. **RESOLVED (DEC-062: add the queries). M13 vs M02/M05, read queries. Ruling (X-19).** M02-P19 and M05-P28 provide them; module-breakdown 1.1 lists the read edges. Original finding:  M13 calls `ResolveRecipient`, `ListUsersByRole`, `ListUpcomingMealRecipients`; none exists (M02 `GetProfile`, M05 `ListExpectedMeals` instead). Add them or remap.
11. **M04 vs M14, rating summary.** Payloads differ (M04: average, count, eligible, newCook, as-of; M14: visible count, average, showAverage, isUnrated, rankingScore, summaryVersion). "New cook" is defined nowhere. Pick one payload; define new cook once.

## Should-fix
12. M05 pushes remaining slots; M04 stores Open/Limited/Full; the Limited threshold is defined nowhere.
13. M03 availability reason codes (NotActive, Paused, Deactivated, OnLeave, SameDayReport, NotWorkingDay) vs M11's expected (LeaveBooked, SameDayUnavailable, StatusPaused, StatusDeactivated).
14. M05 snapshot carries diet notes as text; M11 and M04 `CheckMenuCompatibility` need structured tag and allergen IDs.
15. M07 calls `GetGroupView` as the member; M06 built `GetSubscription` and `FindActiveSubscription` for M07 and M07 never uses them.
16. M12 calls `M08.GetDeliveryEvidence` (M08 has `GetTasksForOrder`) and `M05.GetOrderEventHistory` (M05 returns events inside `GetOrder`; "events after ID x" missing).
17. M15 names (`ListOrdersForDate`, `ListOpenCases`, an Ops outcome operation) differ from the providers (`ListOrdersByState`, `ListCases`, `CorrectTask`); `expectedState` and override parameters missing on `TransitionOrder`, `AssignRider`, `AssignReplacement`; M09 has no export operation in section 7.1.
18. M13's "full catalogue" omits about 25 events other modules declare for it (for example `HoldFailed`, `HoldReleased`, `PayoutFailed`, `TaskLate`, `RouteChanged`, `RiderStale`, `FailedDeliveryUnreviewed`, `LateRequestSubmitted`, `ReplacementEscalated`, `MenuMissing`, `OrderFlagged`, `RenewalWindowOpened`, `SettlementStatusChanged`, `PhoneChanged`).
19. Event name or producer mismatches: `LowBalanceWarning` (M13 expects M09, M06 publishes); `RiderAssigned` (expected) vs `RouteAssigned` (published); `PayoutRunCompleted` has no per-cook payload; `OrderStateChanged` needs a per-order sequence.
20. Lateness: M08 publishes `TaskLate`, M13 raises Late pickup/delivery independently from the same rules and never consumes `TaskLate`. Per O10, M13 alone should own lateness alerting.
21. Edges not in module-breakdown 1.1: M03 to M09, M13 to M02 and M05, M15 override and export commands to M05, M08, M09, M11; M01 omitted from the M06, M08, M11, M14 rows. State that M01 is implicit for all and update 1.1 and DEC-050 text.
22. Rule `group.visibility`: M02 says owner M06; M06 does not list it among its keys.
23. Event consumer lists: M14 consumes `MemberLeft` but M06 lists only M13, M15; M12 consumes none of the M08 events M08 lists it for; `SubscriptionActivated` needs trial-or-paid and activation business date.

## Minor
24. Rule ownership: `leave.min_notice_days` (M03 vs "M03/M05"), `redirect.route_freeze_time`, `pickup.window`, `delivery.deadline`: name one owner in the M01 catalogue.
25. M02 `GetProfile` caller list incomplete (M08, M15, M04 also call).
26. M08 never sends `OutForDelivery`; M05 defines it. Mark optional.
27. M09 `GetHold` and `ReleaseHold` list callers that never call them.
28. Units: `trial.length_days` is working days (M14) vs "days or meals" (M06); "percent" keys typed as basis points (M05, M09).
29. M06 calls `GetBalance` as a locked read; M09 offers no lock semantics.
30. M04 `SearchCooks` has no date parameter; M11 expects an ordered list for a date.

## Checked and clean
- No cycle in the declared call graph (traced every edge). M05, M04, M09 make no forbidden upward calls.
- No rule key defined twice with different types or meanings (except item 22 and ownership in item 24).
- Order state names consistent across M05, M07, M08, M12, except M11 (item 6).
- Every FDE-Default and User-Decision row in each spec's decision table carries "assumes ... pending client validation"; no Pending or Proposed item stated as Confirmed-Client; no names of people; no application code. Body text was not checked sentence by sentence.
