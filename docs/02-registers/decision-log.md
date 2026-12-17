# Decision Log

Status: **User-Decision** = decided by the FDE in session. **FDE-Default** = Claude's recommendation accepted by the user as a working default. **No entry here is client-validated yet** ("Client validated" = N). FDE-Defaults feed `questions-for-client.md`.

Date of all entries below: 2026-12-17 (analysis session).

## User decisions

| ID | Module | Decision | Resolves | Status | Client validated |
|---|---|---|---|---|---|
| DEC-001 | M01 | Launch scale: 50 cooks, 2,000 subscribers (reading "fifty" as cooks) | X-01 | User-Decision | N |
| DEC-002 | M01 | Customer, Cook, Admin = responsive web apps. Rider = PWA with offline-first | X-07 | User-Decision | N |
| DEC-003 | M01 | Stack: React + NestJS + PostgreSQL (modular monolith) | D-10 | User-Decision | N |
| DEC-004 | M02 | Phone OTP login for all roles | | User-Decision | N |
| DEC-005 | M02 | Roles: Customer, Cook, Rider, Ops, Finance | | User-Decision | N |
| DEC-006 | M02 | English + Hindi at launch, extensible | | User-Decision | N |
| DEC-007 | M02 | Cooks/riders onboarded with ops approval; documents required (list pending) | | User-Decision | N |
| DEC-008 | M03 | Cook reports unavailability in app, or books leave in advance | G-08 | User-Decision | N |
| DEC-009 | M03 | Customer picks the cook; ranking only orders the list | G-13 | User-Decision | N |
| DEC-010 | M03 | Ops pauses/deactivates cooks manually | | User-Decision | N |
| DEC-011 | M04 | One fixed menu per day; customer receives it (no dish choice) | | User-Decision | N |
| DEC-012 | M04 | Price changes apply to future subscription periods only | BR-08 | User-Decision | N |
| DEC-013 | M04 | Pricing unit = per-meal price set by cook | | User-Decision | N |
| DEC-014 | M04 | Lunch only at launch | | User-Decision | N |
| DEC-015 | M05 | Capacity = max meals/day + per-date override | G-06 | User-Decision | N |
| DEC-016 | M05 | Slots reserved at subscription for the whole period | G-06 | User-Decision | N |
| DEC-017 | M05 | No replacement available -> refund the meal + compensation | X-03 | User-Decision | N |
| DEC-018 | M05 | Working days Mon-Fri minus public holidays (admin holiday calendar) | | User-Decision | N |
| DEC-019 | M06 | Group = container of independent member subscriptions (own cook, menu, price, schedule) | G-01, X-04 | User-Decision (accepted recommendation) | N |
| DEC-020 | M06 | Group payment: one payer OR each member pays; payer recorded separately; payments allocated per member | G-02 | User-Decision | N |
| DEC-048 | M06 | Group subscriptions are in launch scope (decided 2026-12-17, after the project specification draft). Client still to confirm (Q7) | X-04 | User-Decision | N |
| DEC-049 | M08/M10 | M10 Containers is merged into M08, which becomes **Delivery & Containers**. The ID M10 is retired and not reused; other IDs are not renumbered. Module count is 14 active (M01..M09, M11..M15). Reason: M08 and M10 depended on each other, share the rider PWA and actors, and M10 was a small leaf | | User-Decision | N |
| DEC-050 | M01 | Module dependency rules: (1) a dependency exists only where one module calls another; domain events never create a dependency; (2) M05 is a lower layer: M06 and M07 call M05, M05 never calls them (reservations carry subscription, member, address and price snapshot); (3) shared read data is pushed down into M04 (M05 pushes availability, M14 pushes rating summary), M04 never calls M05 or M14; (4) M06 calls M14 for the trial check, M14 does not call M06; (5) M08 calls M09 to charge a delivered meal, M09 calls no business module. The dependency graph must stay acyclic. Resolves cycles found in module-breakdown.md | | User-Decision | N |
| DEC-051 | M09 | Wallet model: when an order is generated (after the cutoff) the meal price is **held** from the customer's wallet; the hold converts to a charge on delivery and is released if the meal is skipped in time, fails through Dabba's or the rider's fault, or is replaced. Chosen at gap review, 2026-12-17. Reinterprets DEC-027: an in-time skip means no order and no hold; "skip credit" only applies to holds released after the fact. Low-balance and period-end rules still open (G-25) | G-25, X-11 | User-Decision | N |
| DEC-052 | M09 | Low balance: the customer is warned before the cutoff if the wallet will not cover tomorrow's hold. If it still cannot cover the hold at order generation, the meal is not scheduled (no cook purchase), the customer is notified, and the slot stays reserved for the period. No negative balance at launch. Chosen at gap review, 2026-12-17 | G-25 | User-Decision | N |

## FDE defaults (needs client validation)

| ID | Module | Default | Gap | Status | Client validated |
|---|---|---|---|---|---|
| DEC-021 | M06 | Member leaves: only their subscription closes; unused eligible balance calculated; payer notified; settlement tracked separately; Dabba not liable for member-to-member settlement at launch (legal/client check) | G-03 | FDE-Default | N |
| DEC-022 | M06 | Group has a common default address; per-member override allowed | G-05 | FDE-Default | N |
| DEC-023 | M06 | Cook change allowed for future days only, subject to capacity reservation; remaining balance carries over | | FDE-Default | N |
| DEC-024 | M06 | Monthly term aligned to calendar month; mid-month start prorated by remaining working days | | FDE-Default | N |
| DEC-025 | M07 | Skip/pause/redirect cutoff configurable; default previous working day 18:00 | G-07 | FDE-Default | N |
| DEC-026 | M07 | Sick-day exception: one same-day skip per month at ops discretion; Dabba absorbs cook cost; after cutoff customer is charged | G-07 | FDE-Default | N |
| DEC-027 | M07 | Skipped meal -> refund as wallet credit; no period extension | G-07 | FDE-Default | N |
| DEC-028 | M07 | Pause: min 1 working day, max 30 days | | FDE-Default | N |
| DEC-029 | M08 | Multi-pickup routes with configurable stop limit; ops assigns riders manually at launch | G-09 | FDE-Default | N |
| DEC-030 | M08 | Proof of delivery: timestamp + optional photo + reception-handoff note | G-09 | FDE-Default | N |
| DEC-031 | M08 | Failed delivery: customer charged unless fault is Dabba's or rider's; reason recorded | G-09 | FDE-Default | N |
| DEC-032 | M08 | Offline sync: client-generated event IDs, idempotent; visible pending/synced; terminal states win conflicts. Risk: PWA background sync limits on iOS | G-09 | FDE-Default | N |
| DEC-033 | M09 | Prepaid wallet, charged per **delivered** meal | X-02 | FDE-Default | N |
| DEC-034 | M09 | Cook payout weekly on delivered meals; commission = configurable flat %, deducted at payout | G-11 | FDE-Default | N |
| DEC-035 | M09 | Refunds to wallet by default; to source on request/exit; formula = paid - consumed value | G-11 | FDE-Default | N |
| DEC-036 | M09 | Failed/duplicate payments: idempotency keys; duplicates auto-refunded | G-11 | FDE-Default | N |
| DEC-037 | M09 | Double-entry append-only ledger; daily reconciliation | G-11 | FDE-Default | N |
| DEC-038 | M09 | Build order: payments/wallet before subscription checkout | X-05 | FDE-Default | N |
| DEC-039 | M08 (was M10) | Steel boxes: tracking only, no deposit at launch; overdue flag after N days; loss charge pending | G-10 | FDE-Default | N |
| DEC-040 | M11 | Replacement: auto-search compatible cook with capacity; price <= original auto-accepted; higher needs customer approval; cook accepts/declines in time limit; then ops | G-08 | FDE-Default | N |
| DEC-041 | M12 | Complaint: photo, ops investigates, assigns fault, approves compensation; no automatic charge-back; compensation tiers configurable | G-12 | FDE-Default | N |
| DEC-042 | M13 | Channels: web push, SMS, WhatsApp; ops alerts in console with acknowledge/escalate | G-15 | FDE-Default | N |
| DEC-043 | M14 | Trial: one per verified phone + device/address checks; length configurable | G-14 | FDE-Default | N |
| DEC-044 | M14 | Referral: wallet credit to referrer after friend's first paid period; amount pending | G-14 | FDE-Default | N |
| DEC-045 | M14 | Ratings only for delivered meals; minimum rating count before affecting ranking | G-13 | FDE-Default | N |
| DEC-046 | M15 | Live "today" dashboard, finance exports, cook/capacity/delivery reports | | FDE-Default | N |
| DEC-047 | M01/M15 | Business rules (cutoffs, commission %, trial/referral settings, compensation tiers, holiday calendar) stored as versioned, effective-dated, audited runtime configuration; Ops edits them through a console screen without a developer release | G-16 | FDE-Default | N |
| DEC-053 | M09/M06 | Top-up and period end: a subscription is paid at its period price (calendar month, prorated at start, DEC-024) and credited to the wallet. Unused balance carries over while the subscription stays active (as DEC-023). On subscription end or member exit the unused balance is refunded to wallet or source on request (DEC-035). No expiry at launch (expiry may be regulated, G-17). Delegated to FDE recommendation at gap review, 2026-12-17 | G-25 | FDE-Default | N |
| DEC-054 | M05/M03 | Capacity after reservation: a cook cannot lower capacity for a date below the count already reserved; the request is rejected and shows the reserved count. Planned leave needs a minimum notice (configurable rule, value Pending). Leave or same-day unavailability on dates with reserved slots opens replacement cases (DEC-040) | G-28 | FDE-Default | N |
| DEC-055 | M05/M07 | Slot release: slots of a skipped or paused date stay held for the subscriber's period and are not sold to new subscribers; on that date they may be used by replacement cases (M11). When a subscription ends or a member leaves, slots for remaining dates return to the pool. No period extension (DEC-027) | G-31 | FDE-Default | N |
| DEC-056 | M06/M05/M04 | Renewal: manual at launch, no auto-debit. A renewal window opens a configurable number of working days before period end (value Pending). Existing subscribers have first claim on the same slots until it closes; unclaimed slots then open to new customers. A changed cook price applies at renewal (DEC-012). Auto-renew is later | G-32 | FDE-Default | N |
| DEC-057 | M07/M05/M08 | Cutoff and timeline: skip, pause and redirect use the DEC-025 cutoff by default. A same-day redirect is possible only at Ops discretion before a configurable route-freeze time (value Pending) and if the new address fits the planned route, like the sick-day exception (DEC-026). Order freeze = cutoff; cook prep summary available after order generation; pickup window and delivery deadline are configurable rules whose values come from field work (G-26) | G-29 | FDE-Default | N |
| DEC-058 | M08 | Steel boxes are tracked as a count per customer (issued minus returned) and per issuing cook, not by individual box ID, at launch. Individual IDs can be added later. Reason: simpler for riders working offline | G-10 | FDE-Default | N |
| DEC-059 | M02 | One account per verified phone. One account may hold several roles (for example cook and customer) with a role switch. A phone change is Ops-assisted verification; wallet, subscriptions and trial history stay on the account and the change is flagged for trial-abuse review. Each cook and rider has their own phone number at launch (no shared logins) | G-35 | FDE-Default | N |
| DEC-060 | M03/M09 | Cook payout destination (bank or UPI) is owned by M09. M03 calls M09 `SetPayeeDetails(cookUser, details, key)` and `GetPayeeStatus(cookUser)`; edge M03 to M09 added (acyclic: M09 calls only M01 and M02). M03 never stores raw details. Rejected: M09 owns the whole screen and M03 only links to it | X-14; audit item 1 | FDE-Default (recommended by Claude, accepted by the FDE 2026-12-17) | No |
| DEC-061 | M06/M14 | A free trial is claimed **by call**: M06 calls `M14.CheckTrialEligibility(user, key, Claim)` inside its checkout transaction and M14 records the claim and publishes `TrialStarted` in that transaction; Preview mode records nothing. M14 does not learn of a trial from `SubscriptionActivated`; it consumes that event only to qualify referrals on a paid period. Trial checkout stays provisional until G-14/G-35 are settled (M06-P13). Rejected: claim by event | X-31; audit item 9 | FDE-Default (recommended by Claude, accepted by the FDE 2026-12-17) | No |
| DEC-062 | M13/M02/M05 | M13 may make three read-only queries and no command: M02 `ResolveRecipient` (and batch), M02 `ListUsersByRole` (Customer refused), M05 `ListUpcomingMealRecipients`. Edges M13 to M02 and M13 to M05 added as read-only. Rejected: remap M13 to `GetProfile` and `ListExpectedMeals`, which expose more data than M13 needs | X-19; audit item 10 | FDE-Default (recommended by Claude, accepted by the FDE 2026-12-17) | No |
| DEC-063 | M07/M09 | Sick-day absorbed cost (DEC-026): **M07 supplies the amount**, computed from its sick-day rule and the order's price snapshot. M09 posts it as a cost-absorbed entry and validates it does not exceed the order's cook share; M09 does not decide it. Sequence: M07 calls `CreditSkip` (release hold), then M09's cost-absorbed post. Rejected: M09 computing the amount | Audit item 3 | FDE-Default (recommended by Claude, accepted by the FDE 2026-12-17) | No |
| DEC-064 | M08/M09 | Failed delivery where the **cook** is at fault (DEC-031 names only Dabba and rider): the customer is **not** charged; the hold is released with a distinct reason `COOK_FAULT`. Dabba absorbs the cost for now; recovery from the cook happens only after an M12 investigation (BR-13, DEC-041), never automatically. Extends DEC-031 (BR-04, BR-12). Rejected: charging the customer, or an automatic cook charge | Audit item 4; DEC-031 | FDE-Default (recommended by Claude, accepted by the FDE 2026-12-17) | No |

## Still Pending (no decision)
cutoff time and compensation amounts; commission %; payout details; GST and wallet regulation; cook/rider document list; rider employment model; referral amount; box loss charge.
