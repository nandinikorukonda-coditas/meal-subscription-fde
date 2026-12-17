# Module Spec: M09 Payments and Financial Management

Status: **Draft** (written 2026-12-17, awaiting FDE review). Not Approved. Not client-validated. No application code may be written from this spec until it is Approved (CLAUDE.md rule 4).
Depends on: M01, M02 (DEC-050). M09 calls no business module. A payment-provider adapter (INT-01) sits behind a port. Called by M03 (payee details only, **FDE-Default, DEC-060 (X-14 ruled): assumes this, pending client validation**), M06, M07, M08, M11, M12, M14 and M15 (export, read) (section 7.1). M05 never calls M09 (DEC-050).
Roles: Customer, Payer (a Customer acting as payer), Cook (reads own earnings and statements), Finance (all money screens, payout release, refund approval, reversal), Ops (read-only wallet view for support), engineers (provider adapter, monitoring).
Sources: [CALL] 00:00:44, 00:01:19, 00:02:27, 00:03:21, 00:04:17; [REF] 2, 5.1, 7.1, Gaps 2, 3, 11; [BKL] P-01..P-04, P-06..P-08, S-12, C-08, M-08. Registers in `docs/02-registers/`. Parent documents: `module-breakdown.md` section 3 (M09) and sections 4, 4.1, 5, 6, 7; `architecture.md` (P2, P5, P9, 8.2, 9.1, 9.4, 10); `technology-stack.md` (T14, 6.1); M01 spec (`M01-platform-foundation.md`).

## 0. How to read this spec

### 0.1 Flagging convention
Every User-Decision or FDE-Default this spec relies on is written "**assumes X, pending client validation (DEC-nnn)**". Nothing in the decision log is client-validated.

### 0.2 Status labels used inside this spec
| Label | Meaning here |
|---|---|
| (DEC-nnn) with the flag | Taken from the decision log, status as shown in section 3 |
| **Proposed (M09-Pn)** | A design choice made in this spec that no source or decision states. It is **not** a decision. It becomes one only when the FDE approves this spec. Listed in section 3.2 |
| Pending | Needs a client or FDE answer. Behaviour is made configurable or provisional |

### 0.3 What this spec does not contain
No code, no table definitions, no API contracts, no screen layouts, no provider or product names. The provider is named only as a role ("payment provider"); T14 in `technology-stack.md` is Proposed and the legal structure of the flow is unknown (G-33).

### 0.4 Notation
Postings use debit (D) and credit (C). Each line is signed (debit positive, credit negative) so that a posting sums to zero. A liability account (wallet, payable) has a natural credit balance, shown to users as a positive amount owed. All amounts are integer paise in INR (M01 spec 6.4).

## 1. Purpose and responsibility

M09 is the only module that writes money (module-breakdown O3, architecture P2). It does eight things:

1. **Ledger.** A double-entry, append-only record of every rupee, with accounts, postings, reasons and references.
2. **Wallet.** One wallet per member (DEC-020), with an available part and a held part (DEC-051, DEC-052).
3. **Payments in.** Start a payment with the payment provider, receive its webhook idempotently, handle failed and duplicate payments (DEC-036), and allocate a payment to member wallets with the payer recorded separately (DEC-020).
4. **Meal money.** Hold a meal's price at order generation, convert the hold to the cook's earnings on delivery, release it when the meal is skipped in time, fails by Dabba's or the rider's fault, or is replaced (DEC-051).
5. **Money out.** Refunds, weekly cook payouts with the flat commission deducted at payout (DEC-034), payout statements.
6. **Exit amount.** The amount a leaving member may recover (DEC-035, DEC-053).
7. **Control.** Daily reconciliation, month-end report, finance exports and screens (FIN-04, FIN-09, [BKL] P-08, M-08).
8. **Views.** Wallet and statement views for customers, earnings and payout views for cooks.

**In scope:** everything above, including the Finance screens (rule ownership O9: M09 owns screens that edit M09 data).

**Not here:**
- Deciding that a meal was delivered (M08), skipped (M07), replaced (M11), or who is at fault and how much compensation (M12). M09 posts what those modules request, within the posting templates of section 4.2.
- The group and subscription (M06), capacity and orders (M05). The cook's bank or UPI **capture** screen is owned here per DEC-060 (FDE-Default, assumes this, pending client validation; 4.9, X-14 ruled).
- Rider pay (G-19): no rider account exists at launch.
- Tax invoices and tax rules (G-17). Section 4.12 provides a wallet statement only.
- Notification delivery (M13).

## 2. Requirements covered

| ID | Requirement | Source | Status | How M09 covers it |
|---|---|---|---|---|
| FIN-01 | Advance payments | [CALL] 00:00:44; [BKL] P-01, P-03 | Confirmed-Client | 4.4, 5.1 |
| FIN-02 | Weekly cook payouts | [CALL] 00:02:27; BR-09 | Confirmed-Client | 4.8, 5.8 |
| FIN-03 | Commission per meal (BR-10; rate Pending) | [CALL] 00:03:21; [BKL] P-06 | Confirmed-Client (rate pending) | 4.8.2 |
| FIN-04 | Month-end reconciliation to the rupee | [CALL] 00:04:17 | Confirmed-Client | 4.10, 4.11 |
| FIN-05 | Refunds for skips and failed deliveries | [BKL] P-04 | FDE-Default | 4.5.4, 4.6 |
| FIN-06 | Compensation entries with fault share (M12 decides; M09 posts) | [BKL] P-05 | FDE-Default | 4.2 (COMPENSATION_CUSTOMER) |
| FIN-07 | Member-level allocation of group payments | [REF] Gap 2 | User-Decision | 4.4.4 |
| FIN-08 | Double-entry append-only ledger | [BKL] P-02 | FDE-Default | 4.1, 4.2, 6.2 |
| FIN-09 | Daily ledger-versus-provider reconciliation | [BKL] P-08 | FDE-Default | 4.10 |
| FIN-10 | Failed and duplicate payment handling | [REF] Gap 11 | FDE-Default | 4.4.5 |
| FIN-11 | Tax (GST) and prepaid-balance regulation | G-17 | Pending | Not designed; 4.12, section 9 |
| FR-31 | Customer wallet, refunds, invoices | [BKL] S-12 | FDE-Default | 4.12 |
| FR-02 (money part) | Monthly subscription paid in advance | [CALL] 00:00:44 | Confirmed-Client | 4.4 (payment into wallet) |
| FR-09 (allocation) | Payer separate; per-member allocation | [REF] Gap 2 | User-Decision | 4.4.4 |
| BR-04 | Customer pays only for what they get | [CALL] 00:01:19 | Confirmed-Client | 4.5 |
| BR-09 | Cooks paid weekly | [CALL] 00:02:27 | Confirmed-Client | 4.8 |
| BR-10 | Commission on every meal | [CALL] 00:03:21 | Confirmed-Client (rate pending) | 4.8.2 |
| BR-15 | Leaving member's refund goes via payer; settlement tracked separately (settlement status is M06's) | [REF] Gap 3 | FDE-Default | 4.7 |
| NFR-03 | Audit log for money | [REF] 7.1; [BKL] F-07 | Proposed | 4.1.9 |
| UR-F1 | Finance: balanced books across advances, refunds, payouts | requirements.md | see register | 4.10, 4.11, 7.3 |
| UR-K1 (earnings) | Cook earnings | [BKL] C-08 | see register | 4.8.5 |
| INT-01 | Payment provider incl. refunds and payouts | architecture 10 | Proposed | 4.4, 4.8, 7.4 |
| INT-06 | Cook bank or UPI details to the provider | architecture 10 | Proposed | 4.9 (disputed ownership) |
| INT-07 | Finance export | architecture 10 | Proposed | 4.11 |

Project success criteria S4 (ledger balances, mismatch flagged) and S8 (customer charged only for delivered meals, except as the failed-delivery and late-skip rules say) are covered by AC-05, AC-06, AC-16 and AC-12 to AC-14.

## 3. Decisions relied on

### 3.1 Decision-log items
| DEC | Decision (short) | Status | Flag | Used in |
|---|---|---|---|---|
| DEC-001 | 50 cooks, 2,000 subscribers | User-Decision | **assumes** this scale, pending client validation | Section 8 sizing |
| DEC-005 | Roles Customer, Cook, Rider, Ops, Finance | User-Decision | **assumes** these roles, pending client validation | Access rules, 7.3 |
| DEC-017 | No replacement: refund the meal plus compensation | User-Decision | **assumes** this, pending client validation | ReleaseHold reasons; compensation posting requested by M11 |
| DEC-018 | Working days Mon-Fri minus public holidays | User-Decision | **assumes** this, pending client validation | Payout run date through `CalendarService` |
| DEC-020 | Group payment: one payer or each member pays; payer recorded separately; allocated per member | User-Decision | **assumes** this, pending client validation | 4.4.4, wallet per member |
| DEC-026 | Sick-day exception: Dabba absorbs the cook cost; a later skip is charged | FDE-Default | **assumes** this, pending client validation | COST_ABSORBED, ChargeLateSkip (4.5.5, 4.5.6) |
| DEC-027 | Skipped meal credited to wallet, no period extension | FDE-Default | **assumes** this as reinterpreted by DEC-051, pending client validation | CreditSkip (4.5.4) |
| DEC-031 | Failed delivery charged unless fault is Dabba's or the rider's | FDE-Default | **assumes** this, pending client validation | ChargeFailedDelivery, ReleaseHold (4.5) |
| DEC-033 | Prepaid wallet, charged per **delivered** meal | FDE-Default | **assumes** this, pending client validation | Whole of 4.5 |
| DEC-034 | Weekly payout on delivered meals; flat configurable commission deducted at payout | FDE-Default | **assumes** this, pending client validation | 4.8 |
| DEC-035 | Refunds to wallet by default; to source on request or exit; formula paid minus consumed | FDE-Default | **assumes** this, pending client validation | 4.6, 4.7 |
| DEC-036 | Failed and duplicate payments: idempotency keys; duplicates auto-refunded | FDE-Default | **assumes** this, pending client validation | 4.4.5 |
| DEC-037 | Double-entry append-only ledger; daily reconciliation | FDE-Default | **assumes** this, pending client validation | 4.1, 4.10 |
| DEC-038 | Payments and wallet before subscription checkout | FDE-Default | **assumes** this, pending client validation | Payment is a stand-alone flow (4.4); M09 never needs a subscription |
| DEC-039 | Boxes: tracking only, no deposit at launch; loss charge pending | FDE-Default | **assumes** this, pending client validation | BOX_CHARGES account reserved, unused |
| DEC-041 | Compensation tiers configurable; no automatic charge-back | FDE-Default | **assumes** this, pending client validation | M12 decides amounts; M09 posts only on request |
| DEC-044 | Referral: wallet credit after friend's first paid period | FDE-Default | **assumes** this, pending client validation | REFERRAL_CREDIT posting requested by M14 |
| DEC-047 | Rules are versioned, effective-dated, audited runtime configuration | FDE-Default | **assumes** this, pending client validation | Section 6.4 |
| DEC-050 | Dependency rules; M09 calls no business module; events never create a dependency | User-Decision | **assumes** these rules, pending client validation | Section 7, X-NEW-1, X-NEW-2 |
| DEC-051 | Wallet model: hold at order generation, convert on delivery, release if skipped in time, Dabba or rider fault, or replaced | User-Decision | **assumes** this, pending client validation (Q23) | Whole of 4.5; resolves X-11, G-25 for design purposes |
| DEC-052 | Low balance: warn before cutoff; if still short at generation the meal is not scheduled; slot stays reserved; no negative balance | User-Decision | **assumes** this, pending client validation (Q23) | 4.5.3, 4.5.8, invariant 6.2 (7) |
| DEC-053 | Period price paid into wallet; carry-over while active; refund on end or exit on request; no expiry | FDE-Default | **assumes** this, pending client validation (Q23) | 4.4, 4.7 |

### 3.2 Decisions made inside this spec (Proposed, for the FDE to approve or change)
These have no source. None is in the decision log.

| ID | Proposal | Reason |
|---|---|---|
| M09-P1 | **Hold requests come from outside M09.** M09 exposes `PlaceHold` and `ReleaseHold`; it never reads M05 orders and never subscribes to `OrderGenerated`. Who calls `PlaceHold` each day is decided in the M05 and M06 specs (M06-P2) | DEC-050: M09 calls no business module; M05 may not call M09; events cannot cause a state change |
| M09-P2 | Operations beyond module-breakdown section 3: `PlaceHold`, `ReplaceHold`, `ReleaseHold`, `ChargeFailedDelivery`, `ChargeLateSkip`, `PostCostAbsorbed`, `PostCompensation`, `PostCredit`, `CheckCoverage`, `StartPayment`, `GetHold`, `Reverse`, `ExportData`, `SetPayeeDetails`, `GetPayeeStatus`, plus Finance and customer use cases (section 7.1) | DEC-051 needs hold operations; DEC-031 and DEC-026 need a charge without delivery; the audit (items 1, 3, 4, 7, 8, 17) needs the typed postings, export and payee operations |
| M09-P3 | **Typed posting operations only.** Other modules cannot post arbitrary lines. Every posting names a **reason** with a fixed template of allowed accounts and directions (4.2). Modules request through **named operations** that carry amounts and references, never lines: `PostCostAbsorbed`, `PostCompensation`, `PostCredit` (4.2.1) and the hold and charge operations. M09 builds the ledger lines itself and rejects a request whose requester module is not allowed for that reason. The draft `Post(reason, lines, refs, key)` is withdrawn for module callers (Finance `Reverse` and adjustments remain) | Keeps O3 enforceable: modules request, M09 posts (audit item 8) |
| M09-P4 | **Cached wallet balance.** Each wallet account has a cached available and held balance updated in the same transaction as the posting, by a conditional update that refuses to go below zero. Reconciliation compares the cache with the sum of ledger lines | Serialises concurrent holds on one wallet; enforces "no negative balance" (DEC-052) in the database. Architecture P2 allows a rebuilt cache |
| M09-P5 | **Accounting date.** A posting's accounting date is the business date of the moment it is posted. It is never back-dated. The delivery business date (from the rider's event time, [REF]/architecture P7) is a reference on the posting and decides the cook payout week, not the accounting date | A month's books never change after the month ends; a late-synced delivery lands in the current month and the current-or-next payout |
| M09-P6 | **Commission rounding and basis.** Commission per meal = price x rate (basis points), rounded half up to the paise; cook earns price minus commission. Commission is computed per meal at payout, using the rule version in force on the **delivery business date**, stamped on the payout item. The customer pays the listed price with nothing added | Source gives only "flat % deducted at payout" (DEC-034); Q5 asks the same question of the client |
| M09-P7 | **Payout is two steps.** `RunPayout` prepares a run and statements; a Finance user **releases** it for payment. One releasing Finance user, no second approver | Architecture 9.4 says "marks the run for payment". Whether a second approver is needed is Q20 |
| M09-P8 | **Refund to source needs Finance approval** (except the automatic duplicate-payment refund of DEC-036) | Money leaves the platform; small launch scale makes a human check affordable |
| M09-P9 | **Refundable to source = min(available balance, net paid in)**, where net paid in = allocations received minus meals charged minus amounts already refunded to source. Compensation and referral credits are therefore **not** refundable to source. A source refund is split across the payers who paid, in proportion to their net paid in | DEC-035 says "paid minus consumed"; credits were never paid. Consumption is attributed to paid funds first (simple, no per-lot tracking) |
| M09-P10 | **Unallocated payer funds** stay in the payer's clearing account until allocated or refunded to source on the payer's request. No automatic return | No source covers a payment made with no checkout following |
| M09-P11 | **Payout destination ownership.** M09 owns the cook's payout destination (a provider beneficiary reference with a masked display), captured through `SetPayeeDetails` and verified by Finance. M03 keeps profile and approval and **calls M09** (`SetPayeeDetails`, `GetPayeeStatus`): a new edge M03 to M09 that is acyclic (M09 calls only M01 and M02). **FDE-Default, DEC-060 (X-14 ruled): assumes this, pending client validation** (audit item 1) | M09 may not call M03 (DEC-050), yet payout needs the destination. Conflicts with module-breakdown M03 "Owns bank/UPI details" (X-NEW-1) |
| M09-P12 | **Late-synced delivery after a payout week closed** is paid in the next run; the payout item keeps its delivery date. Closed runs are never reopened | Append-only ledger; no back-dated postings (M09-P5) |
| M09-P13 | A cook's earnings payable may go negative (fault deductions exceed earnings). The negative amount carries to the next run; no payout item is created; Finance sees it on the payout screen | No source; avoids silent clawback from a cook (BR-13) |
| M09-P14 | Reserved account types not in architecture P2: PROMOTION_EXPENSE (referral credit, DEC-044), PROVIDER_UNMATCHED (provider events that match no payment), COOK_PAYOUT_CLEARING, REFUND_CLEARING | Needed to keep every posting balanced and to keep in-flight money visible |
| M09-P15 | **Reversal.** `Reverse(postingId, reason, key)` by Finance: posts the exact negative of the original, referencing it; a posting can be reversed once; refused if it would take a wallet below zero | Architecture P2 requires correction by reversing posting |
| M09-P16 | Ops has a **read-only support view** of a member's wallet (available, held, recent holds), not of the ledger | Customer support; Finance sees money, Ops sees operations (architecture 11) |
| M09-P17 | A monthly **wallet statement** replaces the "monthly invoice" of [BKL] S-12 until tax rules are known (G-17) | Tax invoice content is unknown |
| M09-P18 | **Payee operations.** `SetPayeeDetails(cookUser, details, key, cookRef?)` and `GetPayeeStatus(cookUser)` (4.9). Same two operations back M09's own cook-app screen. **FDE-Default, DEC-060 (X-14 ruled): assumes this, pending client validation** | Audit item 1; M03 spec M03-P5 |
| M09-P19 | **Hold identity and replacement.** A hold is per order but may be replaced: `ReplaceHold(orderRef, member, newCook, newAmount, key)` releases the Placed hold (reason REPLACED) and places a new hold for the new cook and amount in one transaction; if the new amount cannot be covered nothing changes. `ReleaseHold(REPLACED)` is not callable alone | Audit item 7. Chosen over `ReleaseHold(REPLACED)` plus `PlaceHold` because the draft rule "a hold resolves once, `PlaceHold` on a resolved order returns AlreadyResolved" would block `PlaceHold` after a replacement release, and the two-step form leaves a window with money unheld |
| M09-P20 | **Release reasons.** `ReleaseHold` reasons: DABBA_FAULT, RIDER_FAULT, CANCELLED (no replacement, DEC-017) and **COOK_FAULT**. **COOK_FAULT is FDE-Default, DEC-064 (assumes this, pending client validation):** DEC-031 says a failed delivery is charged unless the fault is Dabba's or the rider's and does not mention the cook; read literally the customer would be charged for a cook-caused failure. This spec proposes that the customer is not charged and the cook is not paid (BR-04; same as M08-P8, NEW-M08-1). If the FDE rules otherwise, only the COOK_FAULT reason and the M08 mapping change. `CreditSkip` reasons: SICK_DAY, OPS_GRANT. A release posts no cost line; cost Dabba bears is a separate `PostCostAbsorbed` | Audit items 3, 4 |
| M09-P21 | **Who decides amounts.** The requesting module decides every amount (M12 the compensation and any cook recovery, M14 the referral credit); M09 only enforces bounds: meal refund at most the amount charged for that order; fault shares sum to 10000 basis points. **Absorbed cost (COST_ABSORBED): FDE-Default, DEC-063 (assumes this, pending client validation):** the caller **M07 supplies `amountPaise`, computed from its sick-day rule** (DEC-026; amount rule G-07, Q4 open); M09 posts it and validates it against the order's hold amount (above zero, at most the hold amount, once per order). Alternative if the FDE rules otherwise: M09 derives the amount from a rule it owns (for example `sickday.absorbed_bps` of the price); `PostCostAbsorbed` would then drop `amountPaise` | Audit items 3, 8 |
| M09-P22 | **Error classes.** Transient: `Busy`, `ProviderUnavailable`, `StorageUnavailable`; callers retry with the same key. Permanent: all others (7.1.2); callers do not retry and roll back their unit of work | Audit item 4 (M08) |
| M09-P23 | **Unit of work and locked read.** M09 operations join the caller's unit of work when the caller supplies one (M06 checkout, M07 request, M11 replacement). `GetBalance(account, forUpdate = true)` takes a row lock on the wallet until the unit of work ends and is refused `NoUnitOfWork` outside one. It serialises against concurrent holds and allocations on that wallet; it does **not** earmark funds, so two concurrent checkouts both see the same balance (an M06 matter). What M09 offers instead: `PlaceHold` checks coverage and debits **atomically** (M09-P4), so a hold is never placed without funds, and `CheckCoverage` is a non-locking read | Audit item 29 |
| M09-P24 | **Export.** `ExportData(kind, period, requestId)` produces a file in the FileStorage area `exports` (an M01 addition asked for by M15) and returns a reference. Finance only. M15 lists the runs and obtains the signed link itself from M01 `FileStorage` using the returned reference; M09 does not return the data set to M15 | Audit item 17 |
| M09-P25 | **Units.** Percentage rules are integer basis points. The provisional key `payout.commission_percent` is renamed `payout.commission_bps` and every percentage rule key ends in `_bps` (also M05 `capacity.low_threshold_bps`). Fault shares in `PostCompensation` are basis points summing to 10000. `trial.length_days` and other non-percentage units are not M09's | Audit item 28 |
| M09-P26 | **Event payloads** are as in 6.3, including a per-cook list in `PayoutRunCompleted`. M09 does not publish `LowBalanceWarning` (M06 does, from `CheckCoverage`) | Audit item 19 |
| M09-P27 | **Delivery date versus sync date (G-90). Proposed, pending FDE ruling.** The **reference (charge) business date** of a charge, and so the payout week, follows the **event time** the caller passes (`deliveredAt`, `failedAt`; the rider's device time as accepted by M08), through `Clock.businessDateOf`, not the time the event reached the server. The **accounting date** is always the posting date (M09-P5). A meal delivered Monday and synced Tuesday has reference date Monday and accounting date Tuesday. The alternative (sync time) would only change which instant the caller passes | Audit item 4; gap G-90; M08 4.6.3 already derives its business date from the effective time |
| M09-P28 | **Name map from caller drafts to M09 operations** (4.5.14). M08 `ChargeDelivered(order, outcome, effectiveTime, businessDate, key)`: outcome Delivered is `ChargeDelivered(orderRef, deliveredAt = effectiveTime, key)`, outcome FailedCharged is `ChargeFailedDelivery(orderRef, failedAt = effectiveTime, key)`; `businessDate` is derived by M09 and not passed. M08 `CreditSkip(order, FailedNotCharged, faultParty)` is `ReleaseHold(orderRef, reason = fault party, key)`. M07 `CreditSkip(order, SickDayAbsorbed)` is `CreditSkip(orderRef, SICK_DAY, key)` followed by `PostCostAbsorbed`; M07 `ChargeDelivered(order, LateSkipCharged)` is `ChargeLateSkip(orderRef, key)`. M11 `CreditSkip(order, NoReplacement)` is `ReleaseHold(orderRef, CANCELLED, key)`. M11 `ReplaceHold(order, newAmount)` gains `member` and `newCook` | Audit items 3, 4, 7 |
| M09-P29 | **Cook recovery needs an investigation reference.** A `cookRecovery` line in `PostCompensation` is accepted only from M12 and only with `refs.complaintRef` (the investigation record, DEC-041); otherwise `CookRecoveryInvalid`. M09 does not read M12's rule `compensation.recovery_mode`. No operation ever debits a cook automatically (BR-13) | Audit item 8 |
| M09-P30 | **`PostCostAbsorbed` after a release with no funds.** If `CreditSkip` returned `ReleasedNoFunds` the hold amount is zero, so `PostCostAbsorbed` for that order is refused `AmountExceedsOrder`: no cook cost is absorbed for a meal that was never held (NotScheduled, DEC-052). M07 passes the `pricePaise` and `cook` it read from M05 `MarkDateException` | Audit item 3; keeps the bound well defined |

**On approval,** the FDE should record M09-P1..P30 as decisions. T14 (payment provider choice) is Proposed and is "decide before M09 spec" in `technology-stack.md` section 2; this spec stays provider-neutral and lists the capabilities the provider must have (7.4), which are the V5 validation.

## 4. Business rules

### 4.1 Ledger (FIN-08, architecture P2)
**Assumes** a double-entry append-only ledger with daily reconciliation, pending client validation (DEC-037).

4.1.1 A **posting** is a set of lines that sum to zero, with one currency (INR). Lines and postings are inserted, never updated or deleted. The database rejects an unbalanced posting at commit.
4.1.2 Every posting carries: ID, reason (4.2), idempotency key (unique), accounting date (M09-P5), instant (from `Clock`), reference business date (for example delivery date), references (order, subscription, payment, hold, complaint, payout run, refund), actor (user ID or job name) and role, the IDs of rule versions applied (architecture P5, M01 4.1.6), and for a reversal the ID of the posting it reverses.
4.1.3 A mistake is corrected only by a reversing posting (M09-P15). Nothing else changes history.
4.1.4 Balances are derived from lines. The cached wallet balance (M09-P4) is an optimisation that must always equal the sum of its lines; reconciliation proves it (4.10).
4.1.5 No module writes a balance or a line; they call M09 (module-breakdown O3, M01 4.8.5).
4.1.6 Every posting is audited through `AuditService` in the same transaction, category "money" (NFR-03, M01 4.3.3).
4.1.7 Posting operations take part in the **caller's unit of work** when the caller supplies one: M06 checkout (architecture 9.1), M07's request transaction, M11's replacement step (M09-P23). M09 does not commit on its own in that case, so reservation, wallet check and subscription (or request, exception and credit) commit or roll back together. Outside such a transaction each M09 operation commits its own transaction.

### 4.2 Accounts, posting reasons and templates
**Accounts (M09-P14 for those marked +).** Scope: S = singleton, M = per member, P = per payer user, C = per cook.

| Account type | Scope | Natural side | Meaning |
|---|---|---|---|
| PROVIDER_CLEARING | S | asset | Money with, or due from, the payment provider |
| PAYER_CLEARING | P | liability | Money received from a payer and not yet allocated to a member wallet (R-02) |
| MEMBER_WALLET | M | liability | The member's available balance (DEC-020) |
| MEMBER_WALLET_HELD | M | liability | Part of the member's balance held for a generated order (DEC-051) |
| COOK_EARNINGS_PAYABLE | C | liability | Owed to the cook, gross of commission, until a payout run |
| COOK_PAYOUT_CLEARING + | S | liability | Net amounts committed to a payout run and not yet confirmed by the provider |
| COMMISSION_REVENUE | S | revenue | Dabba's commission, recognised at payout (DEC-034) |
| REFUND_CLEARING + | S | liability | Refunds to source requested and not yet confirmed by the provider |
| REFUNDS_AND_COMPENSATION | S | expense | Refunds and compensation that Dabba bears (architecture P2) |
| PLATFORM_LOSS_ABSORPTION | S | expense | Costs Dabba absorbs on request (sick-day cook cost, DEC-026), reason COST_ABSORBED |
| PROMOTION_EXPENSE + | S | expense | Referral credit (DEC-044) |
| PROVIDER_UNMATCHED + | S | asset/liability | Provider events that match no payment; cleared by Finance |
| BOX_CHARGES | S | revenue | Reserved, **not used at launch** (DEC-039) |

**Posting reasons and templates.** "Requester" is the module or role allowed to cause the posting. Any other requester is rejected (M09-P3). Amounts are always positive in the request.

| Reason | Debit | Credit | Requester | Notes |
|---|---|---|---|---|
| PAYMENT_RECEIVED | PROVIDER_CLEARING | PAYER_CLEARING (payer) | M09 (webhook) | Provider captured payment |
| PAYMENT_ALLOCATED | PAYER_CLEARING (payer) | MEMBER_WALLET (one line per member) | M09 (plan), M06 (`AllocatePayment`) | Payer stays on the posting (DEC-020) |
| HOLD_PLACED | MEMBER_WALLET | MEMBER_WALLET_HELD | M06 (`PlaceHold`), M11 (`ReplaceHold` when the order had no Placed hold) | Amount = price snapshot of the order |
| CHARGE_DELIVERED | MEMBER_WALLET_HELD | COOK_EARNINGS_PAYABLE (cook) | M08 (`ChargeDelivered`) | Reference delivery date |
| CHARGE_FAILED_DELIVERY | MEMBER_WALLET_HELD | COOK_EARNINGS_PAYABLE (cook) | M08 (`ChargeFailedDelivery`) | Customer-fault failure only (DEC-031) |
| CHARGE_LATE_SKIP | MEMBER_WALLET_HELD | COOK_EARNINGS_PAYABLE (cook) | M07 (`ChargeLateSkip`) | DEC-026 "later skip is charged" |
| HOLD_RELEASED_SKIP | MEMBER_WALLET_HELD | MEMBER_WALLET | M07 (`CreditSkip`) | DEC-027 as reinterpreted |
| HOLD_RELEASED_DABBA_FAULT / RIDER_FAULT / COOK_FAULT / CANCELLED | MEMBER_WALLET_HELD | MEMBER_WALLET | M08 (the three faults), M11 (CANCELLED) through `ReleaseHold` | Reason code kept for reports. No cost line is posted by the release |
| HOLD_REPLACED | MEMBER_WALLET_HELD (old amount), then MEMBER_WALLET for the new HOLD_PLACED | MEMBER_WALLET, then MEMBER_WALLET_HELD | M11 (`ReplaceHold`) | One transaction; the new hold is for the new cook |
| COST_ABSORBED | PLATFORM_LOSS_ABSORPTION | COOK_EARNINGS_PAYABLE (cook) | M07 (`PostCostAbsorbed`) | DEC-026; amount decided by M07 (G-07, Q4); bounded by M09 (4.2.1) |
| COMPENSATION_CUSTOMER | REFUNDS_AND_COMPENSATION (Dabba bears) and, only if a cook recovery line is passed, COOK_EARNINGS_PAYABLE (cook) | MEMBER_WALLET | M12 (all parts), M11 (credit part only) through `PostCompensation` | Lines built by M09 (4.2.1); fault shares stored as references |
| REFERRAL_CREDIT | PROMOTION_EXPENSE | MEMBER_WALLET (referrer) | M14 (`PostCredit`) | DEC-044 |
| REFUND_TO_SOURCE_REQUESTED | MEMBER_WALLET or PAYER_CLEARING | REFUND_CLEARING | M09 (`Refund`) | After Finance approval (M09-P8) |
| REFUND_TO_SOURCE_SETTLED | REFUND_CLEARING | PROVIDER_CLEARING | M09 (webhook) | Provider confirms |
| PAYMENT_DUPLICATE_REFUND | PAYER_CLEARING | REFUND_CLEARING | M09 (automatic) | Then REFUND_TO_SOURCE_SETTLED |
| PAYOUT_PREPARED | COOK_EARNINGS_PAYABLE (gross of the run) | COMMISSION_REVENUE (commission), COOK_PAYOUT_CLEARING (net) | M09 (`RunPayout`) | One posting per cook per run |
| PAYOUT_SETTLED | COOK_PAYOUT_CLEARING | PROVIDER_CLEARING | M09 (webhook) | |
| PAYOUT_FAILED | Reversal of PAYOUT_PREPARED net part: COOK_PAYOUT_CLEARING | COOK_EARNINGS_PAYABLE | M09 | Commission posting stays until Finance reverses (4.8.6) |
| REVERSAL | Negative of the original | | Finance (`Reverse`) | M09-P15 |
| RECON_ADJUSTMENT | Finance-chosen, within allowed pairs | | Finance | Only to clear PROVIDER_UNMATCHED or a proven provider difference |
| OPENING_BALANCE | PROVIDER_CLEARING or a Finance-named account | MEMBER_WALLET / PAYER_CLEARING | Finance | Only for pilot transition (G-36); not otherwise used |

#### 4.2.1 Typed posting operations (M09-P3, M09-P21)
Callers pass amounts and references; M09 builds the lines. All amounts are positive integer paise. Every one is idempotent by key, joins the caller's unit of work, is audited, and takes the rule version IDs the requester applied (stored on the posting).

- **`PostCostAbsorbed(orderRef, cook, amountPaise, cause, ruleVersionIds[], key)`.** Requester M07 only. Lines: debit PLATFORM_LOSS_ABSORPTION, credit COOK_EARNINGS_PAYABLE (cook). `cause`: SICK_DAY or OPS_DECISION. **The requester (M07) decides the amount, computed from its sick-day rule (FDE-Default, DEC-063, assumes this, pending client validation; M09-P21)**; M09 posts and checks: a hold record exists for the order (`NoHold`), the cook equals the hold's cook (`CookMismatch`), the amount is above zero and at most the hold amount (`AmountExceedsOrder`), and no earlier COST_ABSORBED exists for the order (`DuplicateForOrder`). A hold released with no funds has amount zero (M09-P30). **Assumes** the sick-day cost is borne by Dabba, pending client validation (DEC-026).
- **`PostCompensation(member, parts{mealRefundPaise, creditPaise}, refs{orderRef?, complaintRef?, caseRef?, cook?, rider?}, faultShares[{party, bps}], cookRecovery?{cook, amountPaise}, ruleVersionId, key)`.** Requesters: M12 (any part) and M11 (`creditPaise` only, with `caseRef`; no meal refund, no recovery). Lines: credit MEMBER_WALLET for meal refund plus credit; debit REFUNDS_AND_COMPENSATION for the total less the recovery; debit COOK_EARNINGS_PAYABLE (cook) for the recovery amount, when given. Checks: total above zero (`InvalidAmount`); fault shares, if given, sum to 10000 bps (`FaultSharesInvalid`); a meal refund needs `orderRef` (`OrderRequired`) whose hold is Converted, and the meal refunds already posted for that order plus this one may not exceed the amount charged (`MealRefundExceedsCharged`); a cook recovery needs the requester M12, `refs.complaintRef` (M09-P29), the cook to be the order's cook, and may not exceed the total, else `CookRecoveryInvalid`; M11 passing a recovery or meal refund gets `RequesterNotAllowed`. **A fault share by itself moves no money** (DEC-041, BR-13): only an explicit `cookRecovery` line debits the cook, and whether it may be used is M12's rule (M09 does not read it). Fault shares are stored as references for cost-by-cook and cost-by-rider reports. Event `WalletCredited`. Compensation is not refundable to source (M09-P9).
- **`PostCredit(reason, member, amountPaise, refs, ruleVersionId, key)`.** The allowed reasons are a closed list; at launch only REFERRAL_CREDIT, requester M14 (`refs.referralRef`); any other reason `InvalidReason`. Lines: debit PROMOTION_EXPENSE, credit MEMBER_WALLET. Event `WalletCredited`.
- `Post` with caller-supplied lines is not available to modules. Finance-only postings (`Reverse`, RECON_ADJUSTMENT, OPENING_BALANCE) stay as in 4.2.

### 4.3 Wallet
4.3.1 One wallet per member: `MEMBER_WALLET` (available) and `MEMBER_WALLET_HELD` (held). An individual customer is a member too (M06-P1), so the model is uniform.
4.3.2 **Assumes** no negative balance at launch, pending client validation (DEC-052): available and held are never below zero, enforced by the database (invariant 6.2 (7)).
4.3.3 **Assumes** no wallet expiry at launch, pending client validation (DEC-053); expiry may be required by regulation (G-17, R-03). A balance cap, minimum top-up or KYC limit may also be required (G-17, G-33) and is **not** designed; if the client or legal advice requires one it is added as a rule.
4.3.4 `GetBalance` for a wallet returns available and held together. "Total" is shown as available plus held and labelled so the customer sees both.
4.3.5 Wallet funds are credited only by PAYMENT_ALLOCATED, a hold release, COMPENSATION_CUSTOMER, REFERRAL_CREDIT, OPENING_BALANCE or a reversal. They are debited only by HOLD_PLACED, a source refund request or a reversal.

### 4.4 Payments in (FIN-01, FIN-10)
**Assumes** payments are built before checkout, pending client validation (DEC-038); the prepaid wallet, pending client validation (DEC-033).

4.4.1 **Start.** `StartPayment(payer, amount, allocationPlan?, purpose, key)` creates a payment record (Initiated) and asks the provider port for a hosted-checkout reference. The provider collects the instrument; card data never reaches Dabba (architecture 8.3, Proposed). The key makes a repeated start return the same payment. `purpose` is informational (top-up, subscription checkout).
4.4.2 **Webhook.** Provider events arrive at a public, signed, rate-limited endpoint. The signature is verified; the provider event ID is the idempotency key (scope `m09.webhook`), so a replay does nothing. Processing is in one transaction with the posting. An event whose payment is unknown is stored and posted to nothing; it appears in reconciliation as unmatched (M09-P14).
4.4.3 **Captured.** On a captured payment: posting PAYMENT_RECEIVED; event `PaymentReceived`. If `allocationPlan` is present it is applied at once (4.4.4).
4.4.4 **Allocation (DEC-020, FIN-07).** **Assumes** payment is allocated per member with the payer recorded separately, pending client validation (DEC-020). `AllocatePayment(payer, allocations[{member, amount}], key)` moves money from the payer's clearing account to member wallets in one posting; the payer ID is on the posting. The sum of allocations cannot exceed the payer's unallocated balance. A payment by a member for themselves has payer = member and is allocated automatically when no plan is given (M09-P10 covers the rest: with no plan and a different payer, funds wait). A payer need not be a member (REF Gap 2). Event `WalletCredited` per member.
4.4.5 **Failed and duplicate (DEC-036).** **Assumes** idempotency keys and automatic refund of duplicates, pending client validation (DEC-036).
 - A failed or expired payment posts nothing; event `PaymentFailed` (OR-02 alert source).
 - A repeated webhook (same provider event ID) is dropped.
 - A **duplicate payment** is a second captured provider payment against the same payment record. The second is posted (PAYMENT_RECEIVED) and refunded in full to its source automatically (PAYMENT_DUPLICATE_REFUND then REFUND_TO_SOURCE_SETTLED); event `RefundIssued` with reason "duplicate". It is never allocated.
 - A payment received after the payer's checkout failed stays in the payer's clearing account (architecture 9.1 step 4).
4.4.6 **Late or missing webhook.** The daily reconciliation (4.10) detects a provider payment with no ledger posting and a ledger payment the provider does not know. M09 never posts a payment from anything but a verified provider event or a Finance RECON_ADJUSTMENT.
4.4.7 Amounts: integer paise. Minimum and maximum payment sizes are not set (G-17, G-33).

### 4.5 Meal money: hold, charge, release (DEC-051, DEC-052, DEC-033)
**Assumes** the meal price is held when the order is generated, converted to a charge on delivery, and released if the meal is skipped in time, fails through Dabba's or the rider's fault, or is replaced, pending client validation (DEC-051, Q23).

4.5.1 **Hold record.** Each order has at most one hold record with state Placed, Converted or Released and an amount equal to the order's price snapshot. The record is created by `PlaceHold` or, if a release arrives first, as a Released record without funds (4.5.7).
4.5.2 **PlaceHold(orderRef, member, cook, amount, serviceDate, key).** If the member's available balance is at least the amount: posting HOLD_PLACED, hold Placed, result `Placed`. Otherwise no posting, no hold, result `InsufficientFunds` with the shortfall, and event `HoldFailed`. A repeat with the same key returns the stored result. A repeat for an order already Converted or Released returns `AlreadyResolved` with that state. Concurrent holds on one wallet are serialised (M09-P4): of two holds that together exceed the balance, exactly one succeeds.
4.5.3 **Low balance (DEC-052).** **Assumes** the customer is warned before the cutoff when the wallet will not cover tomorrow's hold; if still short at generation the meal is not scheduled, the customer is notified (`HoldFailed`), and the slot stays reserved for the period, pending client validation (DEC-052). M09 supplies `CheckCoverage(items[{member, amount, forDate}])`, which returns the shortfalls. The warning job and its time are M06's (M06 4.6); M09 does not know orders.
4.5.4 **Release on skip.** `CreditSkip(orderRef, reason, key)`, requester M07 only, reason SICK_DAY or OPS_GRANT (kept for reports). A Placed hold is released: posting HOLD_RELEASED_SKIP, hold Released, result `Released(amount)`. If no hold exists the call records a Released hold with no funds, result `ReleasedNoFunds` (4.5.7). If the hold is already Converted or Released differently, `AlreadyResolved(state)`. This is the reinterpretation of DEC-027: an in-time skip means no order and no hold. Event `HoldReleased`. `CreditSkip` never posts a cost: M07 separately requests `PostCostAbsorbed` where DEC-026 applies (4.5.10).
4.5.5 **Charge on delivery.** `ChargeDelivered(orderRef, deliveredAt, key)`: the Placed hold becomes Converted; posting CHARGE_DELIVERED moves the amount to the cook's earnings payable. `deliveredAt` is the rider's event time; M09 derives the **reference (delivery) business date** with `Clock.businessDateOf(deliveredAt)`; it decides the payout week (M09-P5, architecture P7). **Proposed, pending FDE ruling (G-90, M09-P27):** this is the event time, not the sync time; the accounting date stays the posting date. M08's `effectiveTime` is passed as `deliveredAt`, and M08 does not pass an outcome or a business date (M09-P28). Result `Charged(amount, postingId, referenceDate)`. Event `OrderCharged` (outcome DELIVERED). Rejections: no hold record at all `NoHold`; a Released hold `AlreadyResolved(Released)`; a different Converted result `AlreadyResolved(Converted)`; M08 shows these to Ops (terminal states win, DEC-032).
4.5.6 **Charge without delivery.** `ChargeFailedDelivery(orderRef, failedAt, key)`, requester M08, for a failed delivery that is **not** Dabba's, the rider's or the cook's fault (customer fault, DEC-031; reference date is the business date of `failedAt`). `ChargeLateSkip(orderRef, key)`, requester M07, for a skip after the cutoff that the rule says is charged (DEC-026; reference date is the hold's service date). Same effect and results as 4.5.5 with their own reason code (CHARGE_FAILED_DELIVERY, CHARGE_LATE_SKIP) and outcome (FAILED_DELIVERY_CHARGED, LATE_SKIP_CHARGED) on `OrderCharged`. **Assumes** the cook is paid the normal earnings in both cases (the meal was bought and cooked); this is not in any source and goes to Q4/Q13 context (NEW-M09-5). M07 maps its draft `ChargeDelivered(order, LateSkipCharged)` to `ChargeLateSkip`.
4.5.7 **Release for faults and cancellation.** `ReleaseHold(orderRef, reason, key)` with reason DABBA_FAULT, RIDER_FAULT or COOK_FAULT (requester M08, a failed delivery not charged to the customer) or CANCELLED (requester M11, an order cancelled with no replacement, DEC-017). Any other reason or requester is `InvalidReason` or `RequesterNotAllowed`. COOK_FAULT means the customer is not charged and the cook earns nothing for the meal. The release itself posts no cost line (no cook payment, no Dabba cost): paying the cook anything for such a meal would be a separate request that no module makes at launch (NEW-M09-8). M08 maps the fault party Cook to COOK_FAULT. If no hold exists yet the call records a Released hold with no funds (`ReleasedNoFunds`), so a later `PlaceHold` for the order returns `AlreadyResolved` and places nothing (closes the race between a skip or cancellation and the daily hold step). REPLACED is not a callable reason (`ReplaceHold`, 4.5.9).
4.5.8 **A hold resolves once.** Converted and Released are final for that hold. A second, different resolution is rejected with `AlreadyResolved(state)`; the same resolution repeated is idempotent. A `ReplaceHold` ends a hold as Released(REPLACED) and starts a new hold for the same order; only the latest hold of an order can be charged or released.
4.5.9 **Replacement (DEC-040).** `ReplaceHold(orderRef, member, newCook, newAmountPaise, key)`, requester M11, called after M05 `MoveMeal`. In one transaction: the Placed hold (if any) is released (HOLD_REPLACED) and a new hold is placed for `newCook` at `newAmountPaise`. If the member's available balance, counting the released amount, is below the new amount the result is `InsufficientFunds(shortfall)` and **nothing changes** (the old hold stays Placed; M11 decides: customer approval or cancel). If the order had no Placed hold (it was generated as Reassigning) the call acts as `PlaceHold`. If the order's hold is already Converted or Released for another reason, `AlreadyResolved(state)`. A higher price needs customer approval by M11's rule. M09 holds no knowledge of cases. The unit of work is M11's.
4.5.10 **Cost Dabba bears (DEC-026).** A sick-day skip releases the hold (`CreditSkip`) and, separately and in the same unit of work, M07 requests `PostCostAbsorbed` for the cook's cost; **M07 decides the amount** by its rule (G-07, Q4) and M09 bounds it (4.2.1). A Dabba or rider fault on a failed delivery releases the hold; compensation to the customer is a separate `PostCompensation` requested by M12. Amounts are decided by M07 and M12 (G-07, G-12, G-22), never by M09.
4.5.13 **Error classes (M09-P22).** Transient (retry with the same key): `Busy`, `ProviderUnavailable`, `StorageUnavailable`. Permanent (do not retry; the caller rolls back its unit of work and shows the reason): all other codes in 7.1.2, including `NoHold`, `AlreadyResolved`, `InvalidReason`, `RequesterNotAllowed`. `InsufficientFunds` is a normal result of `PlaceHold` and `ReplaceHold`, not an error; it is not retried until the wallet is topped up.
4.5.14 **Name map and cook fault (M09-P20, M09-P27, M09-P28).** Failed delivery by fault party: Customer is `ChargeFailedDelivery`; Dabba, Rider or Cook is `ReleaseHold` with the matching reason. The Cook row is **FDE-Default, DEC-064** (extends DEC-031, which is silent on the cook; assumes this, pending client validation). Replacement: `ReplaceHold` (the only call; `ReleaseHold(REPLACED)` is never called alone). No replacement: `ReleaseHold(CANCELLED)` then `PostCompensation`. Sick-day: `CreditSkip` then `PostCostAbsorbed`; late charged skip: `ChargeLateSkip`.
4.5.11 Hold amount is the price **snapshot** carried by the order, not a fresh price (DEC-012, module-breakdown O7).
4.5.12 Trial meals (DEC-043) and who bears their cost are not covered (NEW-M09-4). `PlaceHold` rejects a zero amount.

### 4.6 Refunds (DEC-035)
**Assumes** refunds go to the wallet by default and to the source on request or exit, pending client validation (DEC-035).

4.6.1 A refund **to wallet** is not a separate operation: it is a hold release (4.5.4, 4.5.7) or a compensation credit (4.2). A charged meal reversed later (for example after a complaint) is made whole by COMPENSATION_CUSTOMER requested by M12.
4.6.2 **Refund to source.** `Refund(request, key)` with kind EXIT_TO_SOURCE, ON_REQUEST_TO_SOURCE or UNALLOCATED_TO_SOURCE. Created as Requested; Finance approves (M09-P8); on approval posting REFUND_TO_SOURCE_REQUESTED and a provider refund; on provider confirmation REFUND_TO_SOURCE_SETTLED and event `RefundIssued`. A provider failure leaves the request Failed and the posting reversed (REVERSAL), so the money returns to the wallet.
4.6.3 The amount is limited by M09-P9: refundable to source = min(available balance, net paid in). A request above it is rejected with the limit.
4.6.4 Source: each payer who paid into the wallet gets a proportional share of net paid in (M09-P9). Refunds to the original instrument are bound by provider rules (time windows, partial refunds, instrument types) that are unknown (NEW-M09-3, G-33).
4.6.5 Held amounts are never refundable until their hold resolves.

### 4.7 Exit amount (DEC-021, DEC-035, DEC-053, BR-15)
**Assumes** the unused eligible balance is computed when a member leaves, pending client validation (DEC-021); refunded to wallet or source on request, pending client validation (DEC-053).

4.7.1 `ComputeExitAmount(member, subscriptionRef, asOf)` is read-only. It returns: available, held, net paid in, charged to date, refunded to source to date, **refundable to wallet** (= available; it is already in the wallet), and **refundable to source** (M09-P9), plus the per-payer split of the source figure. `subscriptionRef` is carried for traceability only; M09 does not know subscriptions.
4.7.2 It is a snapshot. Holds still Placed at that time resolve later; any residual is available to claim afterwards by a further request. M09 never marks anything "settled between people"; settlement among members is M06's status and Dabba makes no transfer between members (architecture P10, [REF] 5.1).
4.7.3 "Refund goes via payer" (BR-15): a source refund goes to the instrument of each payer who funded the wallet, not to the leaving member unless they paid.

### 4.8 Cook earnings, commission and weekly payout (DEC-034, BR-09, BR-10)
**Assumes** weekly payout on delivered meals with a flat configurable commission deducted at payout, pending client validation (DEC-034).

4.8.1 **Earnings.** A cook's earnings are the CHARGE_* postings crediting COOK_EARNINGS_PAYABLE, each tied to an order and a delivery date, less deductions posted to the same account (the cook's share of a COMPENSATION_CUSTOMER posting) and plus COST_ABSORBED credits.
4.8.2 **Commission.** Rule `payout.commission_bps` (basis points), read through `ConfigService.get(key, deliveryDate)` for each meal's delivery date; the rule version ID is stored on the payout item (M09-P6). If the rule is NotSet for any meal date, `RunPayout` refuses the whole run (M01-P3, fail closed). Commission is not applied to deductions or COST_ABSORBED credits.
4.8.3 **Payout week.** Rule `payout.week_start_weekday` and `payout.run_weekday` (both Pending). A run covers earnings with a delivery date up to the end of the week and not yet in any run (M09-P12). If the run weekday is not a working day, the run moves to the next working day through `CalendarService.nextWorkingDay`.
4.8.4 **RunPayout(weekEnding, key)** is a job (M01 `Jobs`), idempotent per (cook, week): per cook one `PAYOUT_PREPARED` posting, one payout item per order (order ID, delivery date, price, commission, net, rule version), and a **statement**. A cook whose net is zero or negative gets no payout (M09-P13). A cook with no verified payout destination (4.9) is left in the run as Held with that reason and carried over.
4.8.5 **Statement (C-08).** Meals delivered (count, gross), commission, deductions with reasons and references, cost-absorbed credits, net, payout date. A cook reads only their own (ownership policy).
4.8.6 **Release and settlement (M09-P7).** Run states: Prepared -> Released (Finance) -> Submitted (provider payouts created) -> Settled or PartiallyFailed. On provider confirmation: PAYOUT_SETTLED, event `PayoutRunCompleted`. On a per-cook provider failure: PAYOUT_FAILED returns the net to the cook's payable, event `PayoutFailed`, and the cook is carried into the next run. The commission posting is not reversed automatically; Finance decides (Reverse).
4.8.7 Whether payout should wait for open complaints on a meal is not defined (NEW-M09-2); at launch a delivered meal is paid in the next run regardless, and a later compensation is deducted from a later run (DEC-041, BR-13).
4.8.8 Rider pay does not exist in M09 (G-19).

### 4.9 Payout destination (INT-06)
4.9.1 **M09-P11, M09-P18; FDE-Default, DEC-060 (X-14 ruled): assumes this, pending client validation.** M09 stores, per cook, a provider beneficiary reference, a masked display (last digits only), the verification status (NotProvided, Provided, Verified, Failed) and who verified. Raw bank or UPI details are passed to the provider adapter and not stored by Dabba where the provider supports tokenisation (architecture 8.3, Proposed); otherwise they are encrypted at rest and shown only to Finance.
4.9.2 **`SetPayeeDetails(cookUser, details, key, cookRef?)`** where `details` is either bank (account number, IFSC, account-holder name) or UPI ID. It validates the format, registers the beneficiary with the provider port and returns `Provided` (masked display), or `InvalidDetails` with the failing fields. Changing the details resets a Verified status to Provided and puts the change on Finance's verification list. **`GetPayeeStatus(cookUser)`** returns the status, the masked display, `updatedAt`, `verifiedAt`; never the raw values. M09 keys the destination by the cook's user ID; `cookRef` (M03 cook ID) is passed once if it differs from the user ID, so that payout items for a cook (hold records carry the cook ref) find the destination. Callers: M03 (onboarding screen and Ops display; **new edge M03 to M09, FDE-Default, DEC-060 (X-14 ruled): assumes this, pending client validation**) and M09's own cook-app screen for later changes (the cook, own record only); `GetPayeeStatus` is also read by Finance and M15. Finance verifies before the first payout (architecture 10, INT-06); a cook without a Verified destination is Held in the run (4.8.4).
4.9.3 **Ruling X-14 (DEC-060, FDE-Default: assumes this, pending client validation).** M09 owns the payout destination and **M03 calls M09** (`SetPayeeDetails`, `GetPayeeStatus`). The edge M03 to M09 is acyclic (M09 calls only M01 and M02) and is added to module-breakdown 1.1. M09's own cook-app screen serves later changes. Making M09 call M03 is forbidden by DEC-050. The rejected alternative (M09 owns the whole screen and M03 only links to it) is recorded in DEC-060.

### 4.10 Reconciliation (FIN-09, [BKL] P-08)
**Assumes** daily reconciliation, pending client validation (DEC-037).

4.10.1 `Reconcile(businessDate)` is a job at rule `reconciliation.run_time` (Pending), re-runnable. Each run creates a **ReconciliationRun** record; earlier runs for the date are kept.
4.10.2 **Provider checks.** Compare the provider's settlement data for the date with the ledger by provider reference: captured payments, refunds, payouts. Result per item: Matched, AmountMismatch, MissingInLedger, MissingAtProvider, Unmatched (provider event with no payment).
4.10.3 **Internal checks (always).** (a) Every posting sums to zero. (b) Cached wallet and payable balances equal the sum of lines. (c) The sum of Placed holds for a member equals their MEMBER_WALLET_HELD balance. (d) No wallet below zero. (e) Every Converted hold has exactly one earnings credit; every Released hold exactly one release. (f) COOK_EARNINGS_PAYABLE per cook equals payout items not yet in a run plus carried amounts. (g) The sum of all accounts is zero.
4.10.4 Any failure: run status Mismatch, event `ReconciliationMismatch` (OR-02, FIN-09), shown to Finance. M09 never fixes a mismatch silently; Finance posts RECON_ADJUSTMENT or Reverse with a reason.
4.10.5 Provider data format and delivery are provider facts (V5, 7.4).

### 4.11 Month-end report and exports (FIN-04, INT-07, [BKL] P-08, M-08)
4.11.1 The month-end report is a view over postings by accounting date: opening balance per account type, movements by reason, closing balance, with the latest reconciliation status for each day of the month. Opening plus movements equals closing for every account type. Because accounting dates are never back-dated (M09-P5), a finished month does not change.
4.11.2 **`ExportData(kind, period, requestId)`** (M09-P24). Kinds: LEDGER_LINES, PAYMENTS, PAYOUT_RUNS, REFUNDS, MONTH_END. `period` is a from and to accounting date. The result is a re-runnable file written to the FileStorage area `exports` (private, signed URL, short retention; the area is to be added to M01, asked for by M15), returned as a file reference with row count and generation time; the same `requestId` returns the same result. Files contain no secrets and no raw bank or UPI values. The format is not specified; ask Finance (INT-07, technology-stack 6.7). Finance only (`NotAllowed` otherwise); M15's export command and the M09 Finance screen call it.
4.11.3 Finance screens: payments, ledger explorer, wallet lookup, refund approvals, payout runs, reconciliation status, exports (section 7.3).

### 4.12 Customer and cook views (FR-31, UR-K1)
4.12.1 **Wallet view.** Available, held, upcoming holds (orders with Placed hold), recent entries. **Statement:** per calendar month: opening, credits by kind (payments, releases, compensation, referral), holds, charges, closing, in English and Hindi. It is a statement, not a tax invoice (M09-P17, G-17).
4.12.2 **Visibility.** A member sees their own wallet. What a payer sees of a member's wallet and what members see of each other is M06's rule (G-30, O14); M09 returns data only to callers that the permission port allows.
4.12.3 **Cook view.** Own earnings, statements, next payout date, payout destination status.
4.12.4 Ops support view (M09-P16): available, held, recent holds with order references. Finance sees everything.

### 4.13 Access and audit (NFR-03, NFR-04)
4.13.1 Customers act on their own wallet; cooks see their own earnings; Finance sees and acts on all money; Ops reads the support view only (DEC-005).
4.13.2 Finance-only actions: payout release, refund approval, reversal, reconciliation adjustment, payout destination verification, exports. Each writes an audit entry with a mandatory reason where it changes money.
4.13.3 No OTPs, tokens, full bank or UPI numbers or provider secrets in logs or audit (M01 4.3.4). Provider webhook payloads are stored redacted.

### 4.14 Rules and configuration used
Rules read through `ConfigService` (M01 spec 4.1): `payout.commission_bps`, and M09's own keys in 6.4. M09 uses `CalendarService` for the payout run date, `Clock` for all instants, `Idempotency` for every money operation (4.1, 5), `Jobs` for payout and reconciliation, `AuditService` for every posting, `EventPublisher` for every event, `FileStorage` for exports and statements (optional), `Translations` for customer-visible text.

## 5. Workflows

### 5.1 Top-up and payment (happy path, individual)
1. Customer asks to add an amount; customer app calls `StartPayment(payer=member, amount, key)`.
2. The provider checkout completes; the webhook is verified and processed: PAYMENT_RECEIVED then automatic PAYMENT_ALLOCATED to the member; events `PaymentReceived`, `WalletCredited`.
3. The wallet shows the new available balance.

**Exceptions:** payment fails or expires (`PaymentFailed`, no posting); webhook arrives twice (dropped); webhook never arrives (reconciliation flags it, 4.10); a second capture for the same payment record (duplicate, auto-refunded, 4.4.5); signature invalid (rejected, security log).

### 5.2 Group payment
Payer calls `StartPayment(payer, amount, allocationPlan=[member, amount]...)` (through M06). On capture, PAYMENT_ALLOCATED splits the amount over member wallets. Without a plan the funds wait in the payer's clearing account until M06 (or the payer's screen) calls `AllocatePayment`. Over-allocation is rejected.

### 5.3 Checkout funds check (called by M06)
Inside M06's checkout transaction, M06 calls a plain `GetBalance(wallet)` (no `forUpdate`; M06 4.4.3) and compares the result with the period price. A plain read neither locks nor earmarks funds, so two parallel checkouts for one member both see the full balance; the atomic guard is `PlaceHold` (M09-P4, M09-P23). `forUpdate = true` stays available inside a unit of work but no caller uses it at present. Outside a unit of work `forUpdate` is refused `NoUnitOfWork`; a non-locking check uses `CheckCoverage`. M09 posts nothing at checkout (DEC-053: the money is already in the wallet; holds start at order generation).

### 5.4 Daily hold, charge and release (cycle view)
1. After the cutoff, M05 generates orders in state PendingHold (M05 spec). M06's hold job calls `PlaceHold` for each (M06-P2). Success: hold Placed. Failure: `InsufficientFunds`, event `HoldFailed`, M06 tells M05 to mark the order NotScheduled.
2. A member skips in time: no order, no hold (nothing for M09).
3. A skip is accepted after generation (sick-day exception): M07 calls `CreditSkip(orderRef, SICK_DAY or OPS_GRANT, key)` and, where DEC-026 applies, `PostCostAbsorbed`, in its own unit of work. A skip that is charged: `ChargeLateSkip`.
4. Delivery: M08 calls `ChargeDelivered`. Hold -> Converted; cook earnings increase.
5. Failure: M08 calls `ChargeFailedDelivery` (customer fault) or `ReleaseHold(DABBA_FAULT, RIDER_FAULT or COOK_FAULT)`.
6. Cook unavailable and replaced: M11 calls `ReplaceHold` (new cook, new amount) after M05 `MoveMeal`. No replacement: M11 calls `ReleaseHold(CANCELLED)` and `PostCompensation` (DEC-017).

### 5.5 Refund to source on exit or request
Member or M06 requests; M09 computes the limit (4.6.3); request Requested; Finance approves; provider refund; on confirmation `RefundIssued`. If the provider rejects, the request is Failed, the posting reversed, Finance notified.

### 5.6 Weekly payout
1. Job `RunPayout` runs on the run date, computes items and statements, posts PAYOUT_PREPARED per cook. Status Prepared; Finance sees it on the payout screen. No event is published at this step (`PayoutRunCompleted` comes at step 2).
2. Finance reviews and releases. Provider payouts are created; confirmations post PAYOUT_SETTLED. `PayoutRunCompleted` is published when all items are Settled or Failed.
3. Cooks see their statement.

**Exceptions:** commission NotSet (run refused; Ops/Finance alert via `JobRunFailed`); cook with no verified destination (Held, carried); net not positive (no item, carried); provider failure for one cook (that item Failed, others proceed).

### 5.7 Daily reconciliation
Job runs after the provider's settlement data is available (rule time). Provider and internal checks run (4.10). Finance sees status; mismatches publish `ReconciliationMismatch`.

### 5.8 Reversal by Finance
Finance selects a posting, enters a reason, confirms. M09 posts the negative, links it, audits it. Refused if already reversed, or if a wallet would go below zero, or if the posting is itself a reversal.

### 5.9 Wallet low-balance coverage check (supports M06)
M06's warning job gives `CheckCoverage` the expected holds for the next working day; M09 returns the members whose available balance is below their amount. M06 publishes the warning event (M06 4.6).

## 6. Data entities and key constraints

### 6.1 Entities owned by M09
Conceptual, not table definitions.

| Entity | Key fields | Constraints |
|---|---|---|
| Account | ID, type, owner reference (member, payer, cook or none), currency | Unique (type, owner); currency INR |
| Posting | ID, reason, idempotency key, accounting date, instant, reference date, refs, actor, role, rule version IDs, reverses ID | Insert-only; key unique; sums to zero at commit; reverses ID unique |
| PostingLine | posting ID, account, signed amount | Insert-only; account type allowed for the reason |
| WalletBalance (cache, M09-P4) | member, available, held, version | available >= 0, held >= 0; equals sum of lines (checked in reconciliation) |
| Payment | ID, payer, amount, status, provider references, intent reference, plan, purpose, created | Unique provider reference; at most one Captured per intent apart from duplicates flagged |
| ProviderEvent | provider event ID, type, payload (redacted), received, processed | Unique provider event ID |
| Allocation | posting ID, payer, member, amount | Sum per payment <= captured amount |
| Hold | order reference, member, cook, amount, state, placed/resolved instants, resolution reason | One per order; state moves only Placed -> Converted or Released; amount > 0 unless a Released record with no funds |
| Refund | ID, kind, member or payer, amount, status, approver, provider reference | Amount <= refundable limit at approval |
| PayoutDestination | cook, beneficiary reference, masked display, status, verified by/at | One current per cook |
| PayoutRun | ID, week ending, status, rule version, released by/at | Unique (week ending, attempt); an order appears in at most one run |
| PayoutItem | run, cook, order, delivery date, price, commission, net, rule version ID, status | Unique order across runs |
| PayoutStatement | run, cook, totals, deductions list | One per (run, cook) |
| ReconciliationRun | ID, business date, status, items, checked at | Append-only |
| ReconciliationItem | run, kind, references, difference | |

### 6.2 Invariants the database must enforce
Matches architecture 8.2 where it applies to M09.
1. Every posting sums to zero (deferred check at commit).
2. Postings and lines are insert-only for the application role.
3. A posting idempotency key is unique; a provider event ID is unique.
4. A posting is reversed at most once.
5. A hold resolves once (state and uniqueness per order).
6. An order's earnings appear in at most one payout run.
7. Wallet available and held are never negative.
8. Only the allowed account types appear in a posting of a given reason.
9. A posting has one currency.

### 6.3 Events published
Payloads carry references to other modules' data and M09's own facts (amounts, postings). No consumer's state changes because of an event (DEC-050). All carry `eventId` and `occurredAt`. Amounts are integer paise.

| Event | When | Payload | Main consumers | Note |
|---|---|---|---|---|
| `PaymentReceived` | Provider captured a payment | `paymentId`, `payer`, `amountPaise`, `providerRef`, `postingId`, `allocated` (yes or no) | M06, M13, M15 | In module-breakdown section 5 |
| `PaymentFailed` | Payment failed or expired | `paymentId`, `payer`, `reasonCode` | M13, M15 | Same |
| `WalletCredited` | Wallet credited (allocation, compensation, referral, reversal) | `member`, `amountPaise`, `reason` (PAYMENT_ALLOCATED, COMPENSATION_CUSTOMER, REFERRAL_CREDIT, REVERSAL), `postingId`, `payer?` | M13, M06 | Same. Hold releases publish `HoldReleased` instead |
| `OrderCharged` | Hold converted to a charge | `orderRef`, `member`, `cook`, `amountPaise`, `outcome` (DELIVERED, FAILED_DELIVERY_CHARGED, LATE_SKIP_CHARGED), `referenceDate`, `postingId` | M13, M15 | Same |
| `RefundIssued` | A source refund settled, or a duplicate refunded | `refundId`, `kind` (EXIT_TO_SOURCE, ON_REQUEST_TO_SOURCE, UNALLOCATED_TO_SOURCE, DUPLICATE), `member?`, `payer`, `amountPaise` | M13, M15 | Same |
| `PayoutRunCompleted` | All items of a run Settled or Failed | `runId`, `weekEnding`, `status` (Settled or PartiallyFailed), `totals{grossPaise, commissionPaise, netPaise}`, `items[{cook, grossPaise, commissionPaise, netPaise, status (Settled, Failed, Held, Carried), payoutRef?}]` | M13, M15 | Same. **Per-cook payload added (M09-P26)** |
| `ReconciliationMismatch` | A run found a difference | `runId`, `businessDate`, `counts per item kind` | M13, M15 | Same |
| `HoldFailed` | `PlaceHold` or `ReplaceHold` found insufficient funds (DEC-052) | `orderRef`, `member`, `shortfallPaise`, `forDate` | M13, M15 | **New**, Proposed. Customer notification source |
| `HoldReleased` | A hold released (skip, fault, replaced, cancelled) | `orderRef`, `member`, `amountPaise`, `reason` (SICK_DAY, OPS_GRANT, DABBA_FAULT, RIDER_FAULT, COOK_FAULT, CANCELLED, REPLACED), `postingId` | M13, M15 | **New**, Proposed |
| `PayoutFailed` | A cook's payout failed at the provider | `runId`, `cook`, `netPaise`, `reasonCode` | M13, M15 | **New**, Proposed |

M09 does not publish `LowBalanceWarning`; M06 does, using `CheckCoverage`.

### 6.4 Rules owned by M09
Keys are provisional. Values are never set in this spec; values are Pending unless stated. Added to M01's catalogue (spec 4.1.9) on approval. **Unit convention:** a rule that is a percentage is stored as integer **basis points** (10000 = 100 per cent) and its key ends in `_bps`.

| Key | Type | Initial value | Value status | Source |
|---|---|---|---|---|
| `payout.commission_bps` | integer basis points of the meal price | none | Pending | DEC-034, BR-10, G-11, Q5. Renamed from the provisional `payout.commission_percent` (audit item 28) |
| `payout.week_start_weekday` | weekday | none | Pending | **New**, DEC-034 (weekly, no day given) |
| `payout.run_weekday` | weekday | none | Pending | **New** |
| `reconciliation.run_time` | time of day | none | Pending | **New**, FIN-09 |

`launchCritical`: commission, run weekday, week start (payout cannot run without them). Reconciliation time is launch-critical for S4.
Technical settings (provider timeouts, retry counts, webhook limits) are deployment configuration, not rules (M01-P8).

## 7. Interfaces

Operations are named as in module-breakdown section 3 where one exists. Signatures are conceptual; every money operation takes an idempotency key `key` and runs through `Idempotency.run`.

### 7.1 Provided (called by other modules)
Operations are named as in module-breakdown section 3 where one exists. Signatures are conceptual; every money operation takes an idempotency key `key` and runs through `Idempotency.run`. Amounts are paise. Error codes and classes are in 7.1.2.

#### 7.1.1 Operation table
| Operation | Parameters | Returns | Error codes | Allowed callers | Status |
|---|---|---|---|---|---|
| `PlaceHold` | `orderRef, member, cook, amountPaise, serviceDate, key` | `Placed`, or `InsufficientFunds(shortfallPaise)` (event `HoldFailed`), or `AlreadyResolved(state)` | InvalidAmount, IdempotencyConflict, Busy | M06 (daily hold step) | New (M09-P2) |
| `ReplaceHold` | `orderRef, member, newCook, newAmountPaise, key` | `Placed`, or `InsufficientFunds(shortfallPaise)` with nothing changed, or `AlreadyResolved(state)` | InvalidAmount, IdempotencyConflict, Busy | M11 | New (M09-P19). Replaces M11's draft `ReplaceHold(order, newAmount)` |
| `ReleaseHold` | `orderRef, reason (DABBA_FAULT, RIDER_FAULT, COOK_FAULT, CANCELLED), key` | `Released(amountPaise)`, `ReleasedNoFunds`, or `AlreadyResolved(state)` | InvalidReason, RequesterNotAllowed, IdempotencyConflict, Busy | M08 (the three faults; COOK_FAULT **FDE-Default, DEC-064**), M11 (CANCELLED). **M12 does not call it** (audit item 27) | New (M09-P20). `ReleaseHold(REPLACED)` is not callable (use `ReplaceHold`) |
| `CreditSkip` | `orderRef, reason (SICK_DAY, OPS_GRANT), key` | `Released(amountPaise)`, `ReleasedNoFunds`, or `AlreadyResolved(state)` | InvalidReason, RequesterNotAllowed, IdempotencyConflict, Busy | M07 | Changed: `reason`; releases the hold only, posts no cost |
| `ChargeDelivered` | `orderRef, deliveredAt, key` | `Charged(amountPaise, postingId, referenceDate)` or `AlreadyResolved(state)` | NoHold, RequesterNotAllowed, IdempotencyConflict, Busy | M08 | In breakdown; `deliveredAt` added (= M08's `effectiveTime`). No `outcome` or `businessDate` parameter: M09 derives the reference date from the event time (**Proposed, pending FDE ruling**, G-90, M09-P27). Errors are Transient only for `Busy`, `StorageUnavailable` (M09-P22) |
| `ChargeFailedDelivery` | `orderRef, failedAt, key` | as `ChargeDelivered` | as `ChargeDelivered` | M08 | New |
| `ChargeLateSkip` | `orderRef, key` | as `ChargeDelivered` | as `ChargeDelivered` | M07 | New |
| `PostCostAbsorbed` | `orderRef, cook, amountPaise, cause (SICK_DAY, OPS_DECISION), ruleVersionIds[], key` | `postingId` | NoHold, CookMismatch, AmountExceedsOrder, DuplicateForOrder, InvalidAmount, RequesterNotAllowed, IdempotencyConflict, Busy | M07 | New (4.2.1). **FDE-Default, DEC-063 (M09-P21), pending client validation:** `amountPaise` is supplied by M07 from its sick-day rule; M09 validates against the hold amount. Called after `CreditSkip` in M07's unit of work |
| `PostCompensation` | `member, parts{mealRefundPaise, creditPaise}, refs{orderRef?, complaintRef?, caseRef?, cook?, rider?}, faultShares[{party, bps}], cookRecovery?{cook, amountPaise}, ruleVersionId, key` | `postingId` | InvalidAmount, FaultSharesInvalid, OrderRequired, MealRefundExceedsCharged, CookRecoveryInvalid, RequesterNotAllowed, IdempotencyConflict, Busy | M12 (all parts), M11 (credit part only) | New (4.2.1). `cookRecovery` only from M12 with `refs.complaintRef` (M09-P29); no automatic charge to a cook (BR-13, DEC-041) |
| `PostCredit` | `reason (REFERRAL_CREDIT), member, amountPaise, refs{referralRef}, ruleVersionId, key` | `postingId` | InvalidReason, InvalidAmount, RequesterNotAllowed, IdempotencyConflict, Busy | M14 | New (4.2.1) |
| `GetBalance` | `account` (member wallet, payer clearing or cook payable), `forUpdate = false` | wallet: available and held; others: balance | NoUnitOfWork (when `forUpdate` is used outside a unit of work), NotAllowed, UnknownAccount | M06 (checkout, plain read, no `forUpdate`), M11 (read), customer, cook and Ops screens, M15 (read) | In breakdown; `forUpdate` added (M09-P23) |
| `CheckCoverage` | `items[{member, amountPaise, forDate}]` | shortfalls (members whose available balance is below the amount) | InvalidAmount | M06 | New |
| `AllocatePayment` | `payer, allocations[{member, amountPaise}], key` | `postingId` | AllocationExceedsUnallocated, UnknownMember, IdempotencyConflict, Busy | M06 | In breakdown; parameters specified |
| `StartPayment` | `payer, amountPaise, allocationPlan?, purpose, key` | checkout reference | InvalidAmount, ProviderUnavailable (Transient), IdempotencyConflict | M06, customer app | New |
| `Refund` | `request (kind EXIT_TO_SOURCE, ON_REQUEST_TO_SOURCE, UNALLOCATED_TO_SOURCE), key` | refund request ID (status Requested) | RefundAboveLimit (limit), NotAllowed, IdempotencyConflict | M06 (exit), customer app (own request), Finance | In breakdown |
| `ComputeExitAmount` | `member, subscriptionRef, asOf` | figures in 4.7.1 | UnknownMember | M06 | Changed: owner and `asOf` passed |
| `GetHold` | `orderRef` | state, amountPaise, cook, resolution reason | NoHold | **No business module calls it at launch.** Used by the M09 Ops support view and optionally M15 (read). M07, M08, M11, M12 removed from the draft list (audit item 27) | New |
| `Reverse` | `postingId, reason, key` | reversing `postingId` | AlreadyReversed, WouldGoNegative, NotAllowed | Finance (screen only) | New (M09-P15) |
| `RunPayout` | `weekEnding, key` | run ID, status | RuleNotSet, RunInProgress, NotAllowed | M01 `Jobs`, Finance (manual) | In breakdown |
| `Reconcile` | `businessDate` | run ID, status | NotAllowed | M01 `Jobs`, Finance (manual) | In breakdown |
| `ExportData` | `kind (LEDGER_LINES, PAYMENTS, PAYOUT_RUNS, REFUNDS, MONTH_END), period (from, to accounting dates), requestId` | status (Ready or Pending), `requestId`, file reference in the exports area, row count, generatedAt | PeriodInvalid, PeriodTooLarge, NotAllowed, IdempotencyConflict, StorageUnavailable (Transient) | Finance, through the M09 screen and M15's export command | New (M09-P24). A later `GetExportStatus(requestId)` returns the same fields for a Pending request |
| `SetPayeeDetails` | `cookUser, details (bank: account number, IFSC, holder name; or UPI ID), key, cookRef?` | `Provided` with masked display | InvalidDetails (fields), NotACook, ProviderUnavailable (Transient), IdempotencyConflict | M03 (**FDE-Default, DEC-060 (X-14 ruled): assumes this, pending client validation**), the cook (own record, M09 screen) | New (M09-P18) |
| `GetPayeeStatus` | `cookUser` | status (NotProvided, Provided, Verified, Failed), masked display, updatedAt, verifiedAt | NotACook | M03 (**FDE-Default, DEC-060 (X-14 ruled): assumes this, pending client validation**), M15 (read), Finance | New (M09-P18) |

`Post(lines)` is withdrawn for modules (M09-P3). **Use cases for people (not module-to-module):** customer: wallet view, statement, request refund; payer: view payments and allocations, allocate; cook: earnings, statement, register payout destination; Finance: all screens in 7.3 (including approve refund, release payout, verify destination, adjust); Ops: support view.

Inbound, not an operation: provider webhooks (4.4.2).

#### 7.1.2 Error codes
| Class | Codes |
|---|---|
| Transient (retry with the same key) | `Busy` (lock or serialisation timeout), `ProviderUnavailable`, `StorageUnavailable` |
| Permanent: request content | InvalidAmount, InvalidReason, InvalidDetails, FaultSharesInvalid, PeriodInvalid, PeriodTooLarge, IdempotencyConflict, UnknownAccount, UnknownMember, NotACook |
| Permanent: caller | RequesterNotAllowed, NotAllowed, NoUnitOfWork |
| Permanent: state | NoHold, AlreadyResolved (carries the state), CookMismatch, AmountExceedsOrder, DuplicateForOrder, OrderRequired, MealRefundExceedsCharged, CookRecoveryInvalid, AllocationExceedsUnallocated, RefundAboveLimit (carries the limit), AlreadyReversed, WouldGoNegative, RuleNotSet, RunInProgress |
| Normal result, not an error | `InsufficientFunds` (with shortfall) from `PlaceHold` and `ReplaceHold`; `ReleasedNoFunds` |

A caller retries a Transient code with the same key and rolls back its own unit of work on any Permanent code.

### 7.2 Called by M09
M01 (`ConfigService`, `CalendarService`, `AuditService`, `Clock`, `EventPublisher`, `Idempotency`, `Jobs`, `FileStorage`, `Translations`, auth ports) and M02 (identity: payer and cook identity, role, contact for the provider checkout), as in module-breakdown section 1.1. **No business module.** The payment provider through the port in 7.4.

### 7.3 Screens (admin app, shell by M15; cook and customer apps)
Finance: payments list and detail, ledger explorer, wallet lookup, refund approvals, payout runs (prepare, release, status), payout destination verification, reconciliation status, exports, month-end report. Customer: wallet and statement, top-up, refund request, payer allocation. Cook: earnings, statement, payout destination. Ops: wallet support view. All in English and Hindi (NFR-07). Layouts belong to a later plan.

### 7.4 External adapters (INT-01, INT-06, INT-07)
`PaymentProviderPort` (Proposed): create hosted payment, verify and parse webhook, create refund, create payout, register and verify beneficiary, fetch settlement data. In-memory fake for tests. The real provider is not chosen (T14). Required capabilities, to be proved in validation V5: UPI and card collection into a platform balance, idempotent create, signed webhooks, refunds (full and partial), split settlement or payouts, settlement reports (technology-stack 6.1). Whether any of this is legal for Dabba as structured is **unknown** (G-33, R-03) and may change section 4.3 and 4.4.

## 8. Non-functional requirements

Targets are **Proposed** (architecture 12). Sizing basis: **assumes** 50 cooks and 2,000 subscribers, pending client validation (DEC-001): about 2,000 holds, charges or releases a day and about 200,000 ledger lines a month.

| Attribute | Target (Proposed) | Requirement |
|---|---|---|
| Ledger correctness | 100 per cent of postings balanced (database-enforced); daily reconciliation differences zero or alerted | FIN-04, FIN-08, S4 |
| Wallet correctness | Zero negative wallets under concurrent holds | DEC-052 |
| Idempotency | Any money operation or webhook repeated any number of times has one effect | FIN-10, DEC-036 |
| Hold step | One day's holds (about 2,000) complete in under 5 minutes, re-runnable | architecture 12 |
| Webhook handling | Acknowledged within provider limits; processed once; failure visible to engineers within minutes | M01 4.9.3 |
| Audit | Every posting and every Finance action has an audit entry in the same transaction | NFR-03 |
| Data protection | No card data; destination details tokenised where possible; no secrets in logs | NFR-04 |
| Recovery | Data loss at most 15 minutes; restore within 4 hours | M01 section 8 |
| Language | Every customer, cook and Finance screen and error in English and Hindi | NFR-07 |
| Provider outage | Delivery and order generation do not depend on a live provider call; holds and charges are database-only | architecture 10 |

## 9. Open gaps

| ID | Gap | Effect on this spec |
|---|---|---|
| G-11 | Commission %, payout basis, refund formula (Q5, Q6) | Rule `payout.commission_bps` Pending; refund formula per DEC-035 as M09-P9 |
| G-17 | GST and prepaid-wallet regulation (Q8) | No tax invoice; wallet may need caps, expiry or KYC; not designed |
| G-33 | Legal structure of collecting for cooks, holding balances, split settlement (Q31) | Provider choice open; section 4.3, 4.4 may change; hard gate before real money (implementation-plan) |
| G-19 | Rider employment model and pay | No rider account |
| G-25 / X-11 | Wallet semantics | Decided for design by DEC-051..053; client confirmation Q23 outstanding |
| G-36 | Pilot transition (opening balances) | OPENING_BALANCE reason reserved |
| G-07, G-22 | Who bears the cook's ingredient cost for a late skip or sick day (Q4) | M09 posts only what M07 requests |
| G-12 | Compensation amounts and fault split (Q13) | M09 posts only what M12 requests |
| G-14 | Trial economics | See NEW-M09-4 |
| R-02 | Money held for others (payer clearing, wallets) | PAYER_CLEARING is a liability; legal check |
| R-03 | Prepaid wallet regulation | As G-17 |
| R-07 | Reconciliation errors repeat | 4.10 |
| R-12 | Provider onboarding lead time | Critical path for S2; sandbox first |
| **NEW-M09-1** | Cook payout destination owner (M03 versus M09) | 4.9, M09-P11, X-NEW-1 |
| **NEW-M09-2** | Payout week boundaries; run weekday; whether open complaints delay payout | Rules Pending (6.4); 4.8.7 |
| **NEW-M09-3** | Source-refund mechanics: instrument, provider time limits, partial refunds | 4.6.4 |
| **NEW-M09-4** | Who funds free-trial meals and whether the cook is paid for them | Not designed; 4.5.12 |
| **NEW-M09-5** | Cook payment when a failed delivery or late skip is charged to the customer | 4.5.6 assumes normal earnings |
| **NEW-M09-6** | Refundability of compensation and referral credit to source | M09-P9 says not refundable |
| **NEW-M09-7** | Cook earnings negative after deductions: recovery policy | M09-P13 carries it forward |
| X-10 | [BKL] estimates low | Re-estimate M09 after Approval; scope is wider than P-01..P-08 |
| X-NEW-1, X-NEW-2 | See section 11 notes | Registers to be updated by the FDE |
| Q5, Q6, Q8, Q20, Q23, Q31 | Open | |

## 10. Acceptance criteria

Each is testable. "Fixed clock" means the test supplies `Clock`; the payment provider is the in-memory fake; tests run against a real PostgreSQL.

| ID | Criterion | Covers |
|---|---|---|
| AC-01 | A posting whose lines do not sum to zero is rejected by the database even when the application check is bypassed; a balanced posting commits | 4.1.1, 6.2 (1) |
| AC-02 | The application role cannot update or delete a posting or line | 4.1.1, 6.2 (2) |
| AC-03 | Two postings with the same idempotency key: the second returns the first result and writes nothing; the same key with a different fingerprint returns a conflict | 4.1.2, 6.2 (3) |
| AC-04 | Reversing a posting writes the exact negative, links it, is audited; a second reversal and a reversal that would take a wallet below zero are rejected | M09-P15, 6.2 (4) |
| AC-05 | After a mixed day of payments, allocations, holds, charges, releases, refunds and one payout, the sum of all accounts is zero and the cached wallet balances equal the sum of their lines; a deliberately corrupted cache is detected by `Reconcile` and `ReconciliationMismatch` is published | 4.10.3, S4 |
| AC-06 | A posting of a reason using an account type outside its template, or requested by a module not allowed for that reason, is rejected (for example M05 requesting COMPENSATION_CUSTOMER) | M09-P3, 6.2 (8) |
| AC-07 | `StartPayment` repeated with one key returns one payment; the captured webhook posts PAYMENT_RECEIVED and, for a self-payment, PAYMENT_ALLOCATED; the wallet shows the amount | 4.4.1-4.4.4 |
| AC-08 | 50 identical webhooks in parallel post once; a webhook with a bad signature posts nothing | 4.4.2, FIN-10 |
| AC-09 | A second captured payment against the same payment record is posted and fully refunded to source automatically, never allocated; `RefundIssued` (duplicate) is published | 4.4.5, DEC-036 |
| AC-10 | A group payment with a plan splits across three member wallets in one posting with the payer on it; an allocation above the payer's unallocated balance is rejected; funds with no plan wait in the payer's clearing account | 4.4.4, 5.2, FIN-07 |
| AC-11 | `PlaceHold` with sufficient funds moves available to held and records a Placed hold; with insufficient funds it posts nothing, returns the shortfall and publishes `HoldFailed` | 4.5.2, DEC-052 |
| AC-12 | `ChargeDelivered` converts the hold exactly once; a repeat is idempotent; a later `CreditSkip` or `ReleaseHold` on the same order is rejected with the state; the customer is charged the hold amount and the cook's earnings increase by the same amount | 4.5.5, 4.5.8, S8 |
| AC-13 | `CreditSkip` and each `ReleaseHold` reason return the held amount to available, once; the reason is stored | 4.5.4, 4.5.7 |
| AC-14 | A release before any hold creates a Released record with no funds, and a later `PlaceHold` for the order returns `AlreadyResolved` and moves no money (run in both orders and in parallel) | 4.5.7 |
| AC-15 | **Concurrency.** A wallet with funds for one meal and two parallel `PlaceHold` calls for different orders: exactly one succeeds, the wallet never goes below zero. 200 parallel holds across 100 wallets give the expected set of successes | M09-P4, 6.2 (7) |
| AC-16 | A customer is charged only for delivered meals except the failed-delivery and late-skip charges; across a scenario of delivered, skipped, Dabba-fault failure, rider-fault failure, customer-fault failure and replacement, the wallet movements match the rules in 4.5 | S8, BR-04 |
| AC-17 | `CheckCoverage` returns exactly the members whose available balance is below their expected hold | 4.5.3 |
| AC-18 | `Refund` to source: above the limit (M09-P9) rejected; within the limit needs Finance approval; on approval the wallet decreases and REFUND_CLEARING increases; on provider confirmation it clears to PROVIDER_CLEARING; on provider failure the posting is reversed and the wallet restored | 4.6, M09-P8 |
| AC-19 | `ComputeExitAmount` for a wallet with paid 3,000, charged 1,000, compensation credit 100, one Placed hold of 100: available is the correct figure, refundable to source is min(available, net paid in) and excludes the credit, and the per-payer split sums to it | 4.7.1, M09-P9 |
| AC-20 | `RunPayout` for a week: one PAYOUT_PREPARED posting per cook, commission per meal rounded half up with the rule version of each delivery date, items sum to the posting, statement totals match; re-running the week creates nothing new | 4.8, M09-P6 |
| AC-21 | `payout.commission_bps` NotSet for any meal date: `RunPayout` is refused and `JobRunFailed` is published; no posting | 4.8.2, M01-P3 |
| AC-22 | A meal whose delivery was synced after its week's run closed appears in the next run with its original delivery date; closed runs are unchanged | M09-P12 |
| AC-23 | A cook with an unverified destination is Held and carried; a cook with a negative net gets no item and the negative carries; fault deductions appear on the statement with reasons | 4.8.4, M09-P13 |
| AC-24 | Run release by Finance only; a Prepared run does not move money; provider confirmation posts PAYOUT_SETTLED; a provider failure for one cook leaves others settled and publishes `PayoutFailed` | M09-P7, 4.8.6 |
| AC-25 | Reconciliation with a provider fake: a matched day is Matched; a payment missing in the ledger, a ledger payment missing at the provider, an amount difference and an unmatched provider event are each reported; each publishes `ReconciliationMismatch`; a re-run keeps history | 4.10 |
| AC-26 | The month-end report: opening plus movements equals closing for every account type; a posting made after month end does not change that month | 4.11.1, M09-P5, FIN-04 |
| AC-27 | A cook sees only their own earnings and statement; Ops sees the wallet support view but not the ledger; a Customer sees only their own wallet | 4.13, DEC-005 |
| AC-28 | Every posting and Finance action has an audit entry in the same transaction; a forced audit failure rolls back the posting; a log scan finds none of the seeded sentinel bank or UPI values | NFR-03, 4.13.3 |
| AC-29 | The boundary check fails the build if M09 imports a business module, or if any module other than M09 writes a ledger table | 7.2, M01 AC-22 |
| AC-30 | Every customer-visible and Finance screen string renders in English and Hindi; money shows as INR with Indian digit grouping | NFR-07 |
| AC-31 | Within M06's checkout transaction, a forced failure after `GetBalance` rolls everything back and leaves the wallet unchanged | 4.1.7, 5.3 |
| AC-32 | `SetPayeeDetails` with valid bank details returns `Provided` with a masked display; invalid IFSC or UPI gives `InvalidDetails` naming the field; a change after Verified resets to Provided; `GetPayeeStatus` never returns raw values; a sentinel value appears in no log, audit entry or table readable by M03 (**FDE-Default, DEC-060 (X-14 ruled): assumes this, pending client validation**) | 4.9, M09-P18 |
| AC-33 | `PostCompensation` builds the lines itself: credit wallet for meal refund plus credit, debit REFUNDS_AND_COMPENSATION, and debit the cook only with an explicit `cookRecovery`; a meal refund above the amount charged for the order (including earlier refunds) is `MealRefundExceedsCharged`; fault shares not summing to 10000 bps are `FaultSharesInvalid`; M11 passing a meal refund or recovery is `RequesterNotAllowed`; a fault share alone moves no money | 4.2.1, M09-P21 |
| AC-34 | `PostCredit(REFERRAL_CREDIT)` credits the referrer once per key; another reason or another requester is rejected; `PostCostAbsorbed` above the hold amount is `AmountExceedsOrder`, a second one for the order `DuplicateForOrder`, a wrong cook `CookMismatch` | 4.2.1 |
| AC-35 | `ReleaseHold` accepts DABBA_FAULT, RIDER_FAULT, COOK_FAULT from M08 and CANCELLED from M11 only; each returns the held amount once, stores the reason, publishes `HoldReleased`, posts no cost line; REPLACED is refused as `InvalidReason`; M12 calling it is `RequesterNotAllowed` | 4.5.7, M09-P20 |
| AC-36 | `ReplaceHold` releases the old hold and places the new one for the new cook in one transaction; with insufficient funds nothing changes and the old hold stays Placed; with no earlier Placed hold it acts as `PlaceHold`; charging afterwards credits the **new** cook | 4.5.9, M09-P19 |
| AC-37 | `CreditSkip` with SICK_DAY and OPS_GRANT releases the hold; with no hold it returns `ReleasedNoFunds` and a later `PlaceHold` is `AlreadyResolved`; it posts no cost; `ChargeLateSkip` and `ChargeFailedDelivery` convert the hold with their own outcome on `OrderCharged` | 4.5.4, 4.5.6 |
| AC-38 | `ChargeDelivered` derives the reference date from `deliveredAt` with the IST business date; a charge with no hold record is `NoHold`; with a Released hold `AlreadyResolved(Released)` | 4.5.5 |
| AC-39 | Error classes: a forced lock timeout returns `Busy` and a retry with the same key succeeds with one effect; every Permanent code is returned unchanged on retry and never retried by the caller contract | 4.5.13, M09-P22 |
| AC-40 | `GetBalance(forUpdate = true)` inside a unit of work blocks a concurrent `PlaceHold` on the same wallet until the unit ends; outside a unit it returns `NoUnitOfWork`; the plain read never blocks | M09-P23 |
| AC-41 | `ExportData` for each kind and period returns a file reference in the exports area with a row count; the same `requestId` returns the same file; a non-Finance caller is `NotAllowed`; the file contains no raw bank or UPI value | 4.11.2, M09-P24 |
| AC-42 | `PayoutRunCompleted` carries one entry per cook with gross, commission, net and status; `PayoutFailed` carries run, cook and net; each M09 event payload matches 6.3 | 6.3, M09-P26 |
| AC-43 | `payout.commission_bps` is read as integer basis points (for example 1500 is 15 per cent); the old key name is not read | 6.4, M09-P25 |
| AC-44 | **Delivery date.** `ChargeDelivered(orderRef, deliveredAt = Monday 21:00 IST)` posted on Tuesday (fixed clock): `referenceDate` is Monday, the posting's accounting date is Tuesday, and the payout item falls in Monday's payout week; the same holds for `ChargeFailedDelivery(failedAt)`. The operations have no `businessDate` or `outcome` parameter | 4.5.5, M09-P27, M09-P28 |
| AC-45 | **COOK_FAULT (FDE-Default, DEC-064).** `ReleaseHold(COOK_FAULT)` from M08 returns the held amount, posts no earnings to the cook and no cost line, and stores the reason; a later `ChargeDelivered` on that order is `AlreadyResolved(Released)`. `ChargeFailedDelivery` is used only for customer-fault failures; M11 or M12 calling `ReleaseHold(COOK_FAULT)` is `RequesterNotAllowed` | 4.5.7, 4.5.14, M09-P20 |
| AC-46 | **Absorbed amount (FDE-Default, DEC-063).** M07 calls `CreditSkip(SICK_DAY)` then `PostCostAbsorbed(amountPaise)` in one unit of work: with an amount at or below the hold amount the posting debits PLATFORM_LOSS_ABSORPTION and credits the cook's payable; M09 never computes the amount (a call without `amountPaise` is `InvalidAmount`); after `CreditSkip` returned `ReleasedNoFunds`, `PostCostAbsorbed` is `AmountExceedsOrder` | 4.2.1, 4.5.10, M09-P21, M09-P30 |
| AC-47 | A `PostCompensation` with `cookRecovery` and no `refs.complaintRef`, or from M11, is `CookRecoveryInvalid` or `RequesterNotAllowed`; with `complaintRef` from M12 the cook's payable is debited by exactly the recovery amount; fault shares alone never debit the cook | 4.2.1, M09-P29 |
| AC-48 | Error-class table: each operation in 7.1.1 returns only codes listed for it; `Busy`, `ProviderUnavailable`, `StorageUnavailable` are the only Transient codes and the retry with the same key has one effect; `PlaceHold` and `ReplaceHold` return `InsufficientFunds` as a result, never as an error | 7.1.2, M09-P22 |
| AC-49 | `PlaceHold` is atomic with its coverage check (no hold without funds, AC-15); `GetBalance(forUpdate = true)` locks but does not earmark; `ExportData` returns a file reference that M15 can turn into a signed link through `FileStorage`, and returns no data rows to the caller | M09-P23, M09-P24 |

## 11. Traceability

| Source or requirement | Spec section | Acceptance |
|---|---|---|
| FIN-08, DEC-037, [BKL] P-02 | 4.1, 4.2, 6.2 | AC-01..06 |
| FIN-01, FIN-10, DEC-036, [BKL] P-01, P-03 | 4.4, 5.1, 5.2 | AC-07..10 |
| FIN-07, DEC-020 | 4.4.4 | AC-10 |
| BR-04, DEC-033, DEC-051, DEC-052, [BKL] P-04 | 4.5 | AC-11..17 |
| FIN-05, DEC-035, DEC-053 | 4.6, 4.7 | AC-18, AC-19 |
| FIN-02, FIN-03, BR-09, BR-10, DEC-034, [BKL] P-06, P-07, C-08 | 4.8, 4.9 | AC-20..24 |
| FIN-09, FIN-04, [BKL] P-08, M-08 | 4.10, 4.11 | AC-05, AC-25, AC-26 |
| FR-31, [BKL] S-12 | 4.12 | AC-27, AC-30 |
| NFR-03 | 4.1.6, 4.13 | AC-28 |
| DEC-050 | 7.2, X-NEW-1 | AC-29 |
| UR-F1 | 4.10, 4.11 | AC-05, AC-26 |
| Audit items 1, 3, 4, 7, 8, 17, 19, 27, 28, 29 | 4.2.1, 4.5, 4.5.14, 4.9, 4.11.2, 6.3, 6.4, 7.1 | AC-32..AC-49 |
| M09-P18..P30 | 3.2 | AC-32..AC-49 |

[BKL] coverage: P-01 (4.4, 7.4), P-02 (4.1, 4.2), P-03 (4.4, 4.3; note: [BKL] says "balance per subscription", this spec keeps balance **per member** because DEC-020 and DEC-023, DEC-053 carry a balance across subscriptions: logged as X-NEW-2), P-04 (4.5, 4.6), P-06 (4.8.2), P-07 (4.8), P-08 (4.10, 4.11), S-12 (4.12), C-08 (4.8.5), M-08 (7.3). P-05 compensation is **posted** by M09 (4.2) and **decided** by M12. Not in [BKL]: hold and low-balance operations, payer allocation, duplicate-payment refund, exit amount, payout release and destination, reversal, reconciliation internals, statements (X-10).

**Notes for the registers (not edited here):**
- **X-NEW-1.** module-breakdown M03 "owns bank/UPI details" and INT-06 "M03, M09" against M09's call list (M01, M02 only): M09 cannot read the destination. Proposed M09-P11.
- **X-NEW-2.** [BKL] P-03 "track balance per subscription" against DEC-020 (wallet per member) and DEC-023, DEC-053 (balance carries over). This spec follows the decisions.

## 12. Approval

| Item | State |
|---|---|
| FDE review | **Pending. Stop here for review** |
| M09-P1..P30 | Proposed; to be approved, changed or rejected by the FDE. **Ruled (FDE-Default, pending client validation):** M09-P21 (DEC-063), M09-P20 COOK_FAULT (DEC-064). **Still pending FDE ruling:** M09-P27 (delivery time versus sync time) |
| New operations `PlaceHold`, `ReplaceHold`, `ReleaseHold`, `ChargeFailedDelivery`, `ChargeLateSkip`, `PostCostAbsorbed`, `PostCompensation`, `PostCredit`, `CheckCoverage`, `StartPayment`, `GetHold`, `Reverse`, `ExportData`, `SetPayeeDetails`, `GetPayeeStatus`; changed `Post` (withdrawn for modules), `ChargeDelivered`, `CreditSkip`, `GetBalance`, `ComputeExitAmount` | Proposed; update module-breakdown sections 3 and 5 on approval |
| New events `HoldFailed`, `HoldReleased`, `PayoutFailed` | Proposed; add to module-breakdown section 5 |
| New rules `payout.week_start_weekday`, `payout.run_weekday`, `reconciliation.run_time`; renamed `payout.commission_bps` | Proposed; add to M01 catalogue (4.1.9) |
| New gaps NEW-M09-1..7; conflicts X-NEW-1, X-NEW-2 | To be added to the registers (provisional IDs) |
| Technology item T14 (payment provider) | Proposed; settled after G-33 and V5 |
| Client validation | Not started. Every flagged item above is unvalidated |
| After approval | Update `docs/05-traceability/matrix.md`; record decisions; update module-breakdown M09 scope; then M05 |

### Changes after cross-spec audit (2026-12-17)
Source: `_cross-spec-audit.md`. All additions are Proposed (M09-P18..P26); none is a decision and nothing is client-validated.
- **Item 1 (M03):** `SetPayeeDetails` and `GetPayeeStatus` added; new edge M03 to M09 stated as **FDE-Default, DEC-060 (X-14 ruled): assumes this, pending client validation**; 4.9.3 rewritten with both options.
- **Items 3, 4 (M07, M08):** `CreditSkip(orderRef, reason, key)` released only; `ChargeDelivered(orderRef, deliveredAt, key)` (no outcome or business date); `ChargeFailedDelivery(orderRef, failedAt, key)`; `ChargeLateSkip`; `ReleaseHold` reasons DABBA_FAULT, RIDER_FAULT, **COOK_FAULT**, CANCELLED; `PostCostAbsorbed` with the amount decided by M07 and bounded by M09; transient and permanent error classes with a code list.
- **Item 7 (M11):** `ReplaceHold(orderRef, member, newCook, newAmount, key)` chosen; `ReleaseHold(REPLACED)` not callable alone.
- **Item 8 (M11, M12, M14):** `PostCompensation` (with fault shares, optional cook recovery line, meal-refund bound) and `PostCredit` (REFERRAL_CREDIT) build the lines internally; `Post(lines)` withdrawn for modules.
- **Item 17:** `ExportData` (kind, period, requestId) with a file reference in the exports area.
- **Item 19:** event payloads defined, per-cook list in `PayoutRunCompleted`; `LowBalanceWarning` stated as M06's.
- **Item 27:** `GetHold` callers cut to none at launch (Ops view, optional M15); `ReleaseHold` callers cut to M08 and M11.
- **Item 28:** `payout.commission_bps` renamed `payout.commission_bps` (basis points).
- **Item 29:** `GetBalance(account, forUpdate)` with unit-of-work semantics; no earmarking stated.
- **Item 21 (edges):** M03 to M09 (Proposed, pending X-14) and M15 to M09 (export) need adding to module-breakdown 1.1.
- Acceptance criteria AC-32..AC-43 and traceability rows added; AC-21 uses the renamed key.

### Phase 1 provider alignment (2026-12-17, second pass)
All additions are Proposed (M09-P27..P30); none is a decision and nothing is client-validated. M09 calls no business module.
- **Item 3 (M07):** absorbed amount supplied by M07 and validated by M09, **FDE-Default, DEC-063** (M09-P21); `ReleasedNoFunds` bound (M09-P30). `CreditSkip` releases only; `ChargeLateSkip` and `PostCostAbsorbed` unchanged.
- **Item 4 (M08):** name map from M08's draft (M09-P28, 4.5.14); delivery time versus sync time as the charge date, **Proposed, pending FDE ruling** (G-90, M09-P27); COOK_FAULT is **FDE-Default, DEC-064** (extends DEC-031, silent on the cook; M09-P20); error classes confirmed (M09-P22).
- **Item 7 (M11):** `ReplaceHold` for replacement, `ReleaseHold(CANCELLED)` for no replacement; template row corrected (M11 calls `ReplaceHold`, not `PlaceHold`).
- **Item 8 (M12):** cook recovery needs M12 and a complaint reference (M09-P29).
- **Items 17, 28, 29:** `ExportData` and the signed link split with M15 (M09-P24); unit sentence repaired (M09-P25); atomic `PlaceHold` check stated next to the lock (M09-P23).
- Acceptance criteria AC-44..AC-49 added.
