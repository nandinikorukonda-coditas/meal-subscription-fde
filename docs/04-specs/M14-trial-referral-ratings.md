# Module Spec: M14 Trial, Referral and Ratings

Status: **Draft** (written 2026-12-17, awaiting FDE review). Not Approved. Not client-validated. No application code may be written from this spec until it is Approved (CLAUDE.md rule 4). **Section 4.2 (trial) is provisional** until G-35 is settled with the client (module-breakdown M14 readiness).
Depends on (calls): M02 (`GetVerifiedIdentity`, `GetAddresses`), M09 (`PostCredit`, reason REFERRAL_CREDIT), M04 (`SetRatingSummary`, push only), M01 (module-breakdown 1.1, DEC-050). Called by: M06 (`CheckTrialEligibility`, claim by call, DEC-061). M14 does **not** call M06 or M08: it learns of a first paid period and of delivered meals through events (never of a trial start: DEC-061). M06 calls M14, never the reverse.
Roles: Customer (rates meals, refers friends, sees own trial status), Ops (reviews eligibility hits, moderates ratings, releases a trial claim), Cook (reads own rating summary), Finance (read-only list of referral rewards).
Sources: [CALL] 00:03:21..36 (trial, referral), 00:03:53 (ratings); [REF] Gaps 13, 14; [BKL] S-09 only. Registers in `docs/02-registers/`. Parent documents: `module-breakdown.md` section 3 (M14), 4 (O8), 4.1, 5; `architecture.md` (P5, P6, P11, 5.3); `M01-platform-foundation.md` (4.1, 4.5, 7.1).

## 0. How to read this spec

### 0.1 Flagging convention
Every User-Decision or FDE-Default this spec relies on is written "**assumes X, pending client validation (DEC-nnn)**". Nothing in the decision log is client-validated.

### 0.2 Status labels used inside this spec
| Label | Meaning here |
|---|---|
| (DEC-nnn) with the flag | Taken from the decision log, status as shown in section 3 |
| **Proposed (M14-Pn)** | A design choice made in this spec that no source or decision states. It is **not** a decision. It becomes one only when the FDE approves this spec. Listed in section 3.2 |
| Pending | Needs a client or FDE answer. Behaviour is made configurable (a named rule) or provisional |
| NEW-M14-n | A gap found while writing this spec. Provisional ID; the FDE registers it (section 9) |

### 0.3 What this spec does not contain
No code, tables, API contracts, screen layouts, provider names. No reward amount, trial length or rating threshold: these are Pending rules (4.1). Numbers in acceptance criteria are test data.

## 1. Purpose and responsibility

M14 holds the growth and trust mechanics: one free trial per person, a referral reward, and ratings that feed the cook list fairly.

1. **Trial eligibility** (FR-23, BR-11). M06 asks M14 at checkout whether a customer may take a free trial. M14 checks identity keys (verified phone, device, address), blocks, or sends a hit to Ops review, and records the claim.
2. **Referral** (FR-24). A customer has a referral code; a friend who joins with it earns the referrer a wallet credit after the friend's first paid period. M14 decides when it is due and supplies the amount; M09 builds the ledger lines (`PostCredit`).
3. **Ratings** (FR-27, BR-14). A customer rates a delivered meal. M14 keeps the cook's summary and computes a **ranking input** that M04 uses to order the cook list. The customer still chooses the cook (**assumes** DEC-009).
4. **Ops tools.** Review queue for eligibility hits, rating moderation, release of a trial claim.

**In scope:** the three mechanics, their rules, the Ops review screens, and the push of the rating summary to M04.

**Not here:**
- Wallet postings (M09). The trial subscription itself, its meals and who pays for them (M06, M05, M09; NEW-M14-1).
- List rendering, filters and display of ratings (M04, O8).
- Issue reporting. [BKL] S-11 "Rating and issue reporting" is placed in M12 by module-breakdown 2.1; **its ratings half is this module's `SubmitRating`**. There is no other task for it; ratings and referral processing have no [BKL] task at all (module-breakdown 2.2, X-10).
- Phone change handling in M02 (G-35). M14 only reacts to it.

## 2. Requirements covered

| ID | Requirement | Source | Status | How M14 covers it |
|---|---|---|---|---|
| FR-23 | Free trial, one per person | CALL 00:03:21..36 | Confirmed-Client | 4.2 |
| BR-11 | One free trial per person | CALL 00:03:36 | Confirmed-Client | 4.2 |
| FR-24 | Referral reward | CALL 00:03:21 | Confirmed-Client (reward undecided) | 4.3 |
| FR-27 | Ratings; fair exposure for new cooks | CALL 00:03:53 | Confirmed-Client (principle) | 4.4, 4.5 |
| BR-14 | Good cooks get more orders; new cooks get a chance | CALL 00:03:53 | Confirmed-Client | 4.5 |
| NFR-03 (supporting) | Audit of overrides and money-adjacent actions | [REF] 7.1 | Proposed | 4.7.3 |
| NFR-04 (supporting) | Protect personal data | [REF] 7.1 | Proposed | 4.2.4 (keys stored as hashes) |
| NFR-07 (supporting) | English and Hindi | DEC-006 | User-Decision | 4.7.5 |

Project success criterion S5 ("a second free trial for the same person is blocked", `project-specification.md` section 13) is covered by AC-01 to AC-05. [BKL] S-09 ("Block repeat trials", 8 hours, depends on D-06 and S-04) is covered by 4.2; it is the only [BKL] task for this module.

## 3. Decisions relied on

### 3.1 Decision-log items
| DEC | Decision (short) | Status | Flag | Used in |
|---|---|---|---|---|
| DEC-043 | One trial per verified phone with device and address checks; length configurable | FDE-Default | **assumes** this, pending client validation | 4.2 |
| DEC-044 | Referral: wallet credit to the referrer after the friend's first paid period; amount pending | FDE-Default | **assumes** this, pending client validation | 4.3 |
| DEC-045 | Ratings only for delivered meals; minimum rating count before affecting ranking | FDE-Default | **assumes** this, pending client validation | 4.4, 4.5 |
| DEC-009 | Customer picks the cook; ranking only orders the list | User-Decision | **assumes** this, pending client validation | 4.5 |
| DEC-059 | One account per verified phone; multi-role; Ops-assisted phone change flagged for trial-abuse review | FDE-Default | **assumes** this, pending client validation | 4.2.7 (provisional, G-35) |
| DEC-061 | Trial is claimed by call: M06 calls `CheckTrialEligibility(user, key, Claim)` in its checkout transaction; M14 records the claim and publishes `TrialStarted` there | FDE-Default | **assumes** this, pending client validation | 4.2.2, 4.2.5, 4.7.2 (M14 never learns of a trial from `SubscriptionActivated`) |
| DEC-019, DEC-020 | Group = independent member subscriptions; payer separate | User-Decision | **assumes** these, pending client validation | Each group member is a person with their own trial and ratings; a payer's payment does not make the payer the trial holder |
| DEC-056 | Manual renewal; changed price at renewal | FDE-Default | **assumes** this, pending client validation | "First paid period" means the member's first paid period, not a renewal (G-32) |
| DEC-047 | Rules as versioned, effective-dated, audited runtime configuration edited by Ops | FDE-Default | **assumes** this, pending client validation | 4.1 |
| DEC-005 | Roles Customer, Cook, Rider, Ops, Finance | User-Decision | **assumes** these roles, pending client validation | Access (4.7) |
| DEC-006 | English and Hindi | User-Decision | **assumes** both languages, pending client validation | 4.7.5 |
| DEC-050 | Dependency rules | User-Decision | **assumes** these rules, pending client validation | Section 7 |

### 3.2 Decisions made inside this spec (Proposed, for the FDE to approve or change)
None is in the decision log.

| ID | Proposal | Reason |
|---|---|---|
| M14-P1 | `CheckTrialEligibility` is **check and claim**: called by M06 inside its checkout transaction with an idempotency key, it records the claim in the same transaction. It also has a preview mode that records nothing. **Kept as claim by call; assumes DEC-061 (FDE-Default), pending client validation** | The trial must be claimed exactly when the subscription is created, or two simultaneous checkouts could both pass. Differs from module-breakdown 3, which names only the check. M06 4.11.1 now matches |
| M14-P2 | A hit on an identity key (phone, device, address) held by **another account's active claim** gives Block, Review or Allow according to the rule `eligibility.key_policy`, one action per key kind and use (trial, referral). The strictest action wins. Starting positions to propose to the client: phone Block, device Review, address Review | DEC-043 says phone plus device and address checks but not the action; P11 says "blocks or sends to Ops review". Shared flats and shared devices cause false positives (P11), so device and address are not blocks by default |
| M14-P3 | Identity keys are stored as **keyed one-way hashes**; raw phone, device and address values are read from M02 at check time and not kept by M14 | Data minimisation (NFR-04). Ops sees which key kind matched and which accounts, not raw values |
| M14-P4 | A Review outcome creates a review case; Ops approves (one-time pass for that account) or rejects (account blocked from trials). The customer is told "under review" and may subscribe without a trial meanwhile | [REF]/module-breakdown: "Ops review of hits". Details Proposed |
| M14-P5 | Ops may release a trial claim (reason required, audited) so the same account can claim again, for example when Dabba cancelled the trial before any meal | Without it a Dabba-side failure burns the customer's only trial |
| M14-P6 | Trial length is read as the number of **working days** (meal days) from the rule `trial.length_days`. The unit is **working days, not calendar days and not meals**. M06, which reads the same key, **must use the same unit** (counting with its `CalendarService`, for example `addWorkingDays`) | Meals are only delivered on working days (BR-16); calendar days would give weekend-dependent trials. M06 4.11.2 still says "days or meals"; audit item 28. The unit is open with the client (NEW-M14-2) |
| M14-P7 | Each Customer has one opaque referral code, created on first request. A friend records it once, before their first paid period | Simplest tracking; no source gives a mechanism |
| M14-P8 | The referral reward becomes due when the friend's first paid period has been activated **and** the friend has had `referral.reward_after_delivered_meals` delivered meals since. With value 0 it is due at activation | DEC-044 says "after the friend's first paid period" without defining the moment; a delivered-meals gate limits reward-then-refund abuse. Value Pending (NEW-M14-4) |
| M14-P9 | The reward amount is read as of the business date of the friend's first paid period activation, and the rule version ID is stored | The referrer's expectation is set when the friend pays (architecture P5) |
| M14-P10 | A rating is 1 to 5 stars with optional comment; one per delivered order; not editable; only by the member who received the meal; within `rating.window_days` of the delivery business date | Source says only "ratings on delivered meals". Scale, comment and window are Proposed (NEW-M14-7) |
| M14-P11 | Comments are visible to Ops only, never to cooks or other customers. Cooks see only count and average | Protects customers and avoids retaliation |
| M14-P12 | Ops may hide a rating (reason required, audited). A hidden rating is excluded from every summary and can be restored | Minimal manipulation control (G-13); no automatic detection at launch |
| M14-P13 | The **ranking input** is one integer `rankingScore` per cook (average in hundredths of a star). A cook with fewer than `rating.min_count` visible ratings is **Unrated** and gets the score defined by the rule `ranking.unrated_score` (Platform average, or a fixed value). No other ranking factor at launch | G-13 lists factors as open. DEC-045 mentions only ratings; BR-14 asks that new cooks are not buried |
| M14-P18 | **"New cook" is defined here, once, and nowhere else (audit item 11).** A cook is **New** from the business date of the first activation (`firstActivationDate` in `CookApproved`, M03-P19) until `rating.new_cook_days` calendar days after it (the date `firstActivationDate + rating.new_cook_days` is the first day the cook is no longer New). The flag is `isNew` in the summary; M04 and every other module only display it. It does not change `rankingScore`; BR-14 is served by the Unrated score (M14-P13). Rule key `rating.new_cook_days`, **Proposed default 30**, an unvalidated starting value, not a decision | Audit item 11: M04 and M14 must not each define it. M03 supplies the date; M14 owns the window |
| M14-P19 | **One rating summary payload, defined by M14 as producer** (4.5.1, 4.5.3), pushed with the operation `SetRatingSummary(cook, summary)`. M04 adopts it (audit item 11). Fields: `visibleCount`, `averageRating`, `showAverage`, `isUnrated`, `isNew`, `rankingScore`, `summaryVersion`, `asOf` | Audit item 11. Supersedes the shape M04 drafted (`eligible`, `isNew`, no `rankingScore`); see 7.5 for the mapping |
| M14-P14 | The rateable meals are held in an M14 read model built from `Delivered` events. A rating for an order not yet in the model is refused with "try again shortly" | M14 may not call M05 or M08 (DEC-050). Eventual consistency is acceptable |
| M14-P15 | M14 pushes the summary to M04 with a monotonic `summaryVersion`; M04 ignores a version not newer than the one it holds | Makes repeated or out-of-order pushes harmless |
| M14-P16 | Ops-facing screens (review queue, rating moderation) are M14's, hosted in the admin shell (O9) | Ownership rule O9 |
| M14-P17 | New events: `EligibilityReviewRequested`, `ReferralRewardFailed`. New rule keys listed in 4.1 | M13 needs a trigger for Ops alerts (M13 spec) |

On approval, the FDE should record M14-P1..P19 as decisions.

## 4. Business rules

### 4.1 Rules owned by M14 (read only through `ConfigService`)
Each key is added to the M01 catalogue (M01 4.1.9) on approval. A caller that reads NotSet refuses the action (M01-P3). The first three exist in the catalogue today.

| Key | Type | Initial value | Value status | Launch-critical | Money-affecting | Source |
|---|---|---|---|---|---|---|
| `trial.length_days` | count, **unit: working days** (M14-P6); M06 must use the same unit (audit item 28) | none | Pending | yes | no | DEC-043, Q14 |
| `referral.reward_amount` | money (paise) | none | Pending | yes | yes | DEC-044, Q14 |
| `rating.min_count` | count | none | Pending | yes | no | DEC-045, Q16 |
| `eligibility.key_policy` | table: key kind (phone, device, address) by use (trial, referral) to action (Block, Review, Allow) | none | Pending (starting positions suggested to the client: phone Block, device Review, address Review for trial; device Review, address Allow for referral, M14-P2) | yes | no | DEC-043, G-14 |
| `referral.reward_after_delivered_meals` | count (0 allowed) | none | Pending | yes | yes | M14-P8, NEW-M14-4 |
| `rating.window_days` | count | none | Pending | yes | no | M14-P10 |
| `ranking.unrated_score` | structured: mode (PlatformAverage or Fixed), fixed value in hundredths of a star | none | Pending | yes | no | M14-P13, G-13 |
| `rating.new_cook_days` | count, calendar days | 30 | **Proposed** (starting value, not client-validated; Ops may edit) | no (if NotSet, `isNew` is false for every cook) | no | M14-P18, audit item 11 |

Editor role: **assumes** Ops may edit every rule, no approval step, pending client validation (DEC-047, G-16, Q20). The referral amount is money-affecting; who may edit it is part of Q20.

### 4.2 Trial (PROVISIONAL: depends on G-35 and NEW-M14-1)
**Assumes** one trial per verified phone with device and address checks, length configurable, pending client validation (DEC-043).

4.2.1 **Who is the person.** The account (one account per verified phone, **assumes** DEC-059, pending client validation). Each group member is a separate account and can claim their own trial (**assumes** DEC-019).
4.2.2 **Operation** `CheckTrialEligibility(user, key, mode)` where mode is Preview or Claim (M14-P1). Outcomes: **Eligible** (with trial length in **working days** and the rule version ID), **Blocked** (reason: AlreadyUsed, KeyHit with matched kinds), **UnderReview** (review case ID), **AlreadyClaimed** (a repeat of the same key returns the first answer).
4.2.3 **Always blocked:** the account already has an active claim (AlreadyUsed). This is not a rule.
4.2.4 **Key check.** M14 reads from M02 the verified phone and the device IDs seen for the account (`GetVerifiedIdentity(user)`, M02 4.6.8) and the addresses (M02 `GetAddresses`). It normalises each (the normalisation function is part of M14's design, not specified here beyond "stable for trivial spelling and spacing differences"), computes keyed hashes (M14-P3) and looks for the same hash on an **active claim of a different account**. The action for each hit comes from `eligibility.key_policy` for use Trial; the strictest wins (Block over Review over Allow).
4.2.5 **Claim.** In Claim mode and outcome Eligible, M14 writes the claim (account, claim time and business date, length granted, rule version ID, M06's key), stores the account's keys, and publishes `TrialStarted`, all in the caller's transaction. If M06's transaction rolls back, the claim rolls back. **Assumes** claim by call, pending client validation (DEC-061): this call is the only way a claim is made. M14 never creates or infers a claim from `SubscriptionActivated`, whatever its payload says.
4.2.6 **Length.** Read from `trial.length_days` as of the claim business date and stored with the claim. A later rule change does not alter an active trial.
4.2.7 **Phone change (provisional, G-35, DEC-059).** M02 publishes `PhoneChanged` when Ops changes an account's phone (M02 6.3; account reference only). M14 reads the new phone with `GetVerifiedIdentity`, adds the new phone key to the account's key set (old keys are kept) and opens an informational review case "phone changed" for Ops, as DEC-059 asks. The account's own claim history stays with the account, so a phone change cannot buy a second trial. A recycled number that matches an old key of another account is a KeyHit under 4.2.4 (false positive; Ops review).
4.2.8 **Review cases (M14-P4).** A case lists matched key kinds and the other account references. Ops may **Approve** (a one-time pass, consumed by the next Claim of that account) or **Reject** (the account cannot claim a trial; the customer sees a message to contact support). Every decision needs a reason and is audited. `EligibilityReviewRequested` is published when a case opens.
4.2.9 **Release (M14-P5).** Ops releases an active claim with a reason; its keys stop counting against others; the account may claim again. Audited.
4.2.10 **Mechanics outside M14.** What the trial subscription contains, which cook, who funds the trial meals and what happens when it ends are M06, M05 and M09 questions (NEW-M14-1). M14 supplies only the decision, the length and the record.

### 4.3 Referral
**Assumes** a wallet credit to the referrer after the friend's first paid period, amount pending, pending client validation (DEC-044).

4.3.1 **Code.** `GetMyReferralCode` returns the Customer's opaque code, creating it on first request (M14-P7).
4.3.2 **Recording.** `RecordReferral(friend, code)` is called by the Customer app after the friend's phone is verified (M02 and M06 do not call it). Refused when: the code is unknown; referrer and friend are the same account; the friend already has a recorded referral; the friend already has a paid period (M14 knows it from events, 4.3.4). Keys of referrer and friend are compared under `eligibility.key_policy` for use Referral: Block refuses; Review stores the referral as UnderReview; Allow records it.
4.3.3 **States.** Recorded, UnderReview, Qualified, RewardDue, Rewarded, Rejected, Lapsed, RewardFailed. Review cases for referrals use the same Ops queue as 4.2.8; Approve moves UnderReview to Recorded, Reject to Rejected.
4.3.4 **Qualifying.** M14 consumes `SubscriptionActivated` **only for this purpose** (DEC-061; it is never used to learn that a trial started). The fields M14 needs from M06's event are listed exactly in 7.5: `memberRef`, `subscriptionRef`, `periodRef`, `isTrial` (bool) and `activationBusinessDate` (date). When `isTrial` is false and the friend has no first paid period yet, M14 records the first paid period (activation business date, subscription reference) and moves Recorded to Qualified. When `isTrial` is true, M14 ignores the event. When `isTrial` or `activationBusinessDate` is missing, M14 does not qualify and logs the event for engineers (fail safe). The reward amount is read now as of that business date and stored with its version ID (M14-P9). M14 does not rely on M06's `firstPaid` flag; it keeps its own FirstPaidPeriod record (6.1).
4.3.5 **Due.** With `referral.reward_after_delivered_meals` = 0 the reward is due at qualification; otherwise M14 counts the friend's `Delivered` events since qualification and the reward is due at the threshold. If the friend's subscription ends or the friend leaves before it is due (`SubscriptionEnded`, `MemberLeft`), the referral is Lapsed and no reward is paid. From `MemberLeft` M14 needs the **member reference** only (the member who left); from `SubscriptionEnded` the member reference and subscription reference. Both are matched to the friend's referral. M06 6.3 lists only M13 and M15 as consumers of `MemberLeft`: M06 must add M14 (audit item 23).
4.3.6 **Posting.** When due, M14 calls M09 `PostCredit(reason = REFERRAL_CREDIT, member = referrer, amountPaise = the stored amount, refs{referralRef = referral ID}, ruleVersionId = the stored reward rule version ID, key = referral:<ID>)` (M09 4.2.1, 7.1). M14 supplies the amount and references only; **M09 builds the ledger lines** (debit PROMOTION_EXPENSE, credit MEMBER_WALLET) and M14 builds none. M09 returns `postingId`, stored as the posting reference. Success: Rewarded, event `ReferralRewarded`. Failure follows M09's error classes (M09-P22, 4.5.13): **Transient** (`Busy`, `ProviderUnavailable`, `StorageUnavailable`): state RewardFailed with the code, retried by a job with the same key; after the technical retry limit `ReferralRewardFailed` is published for Ops. **Permanent** (`InvalidAmount`, `InvalidReason`, `RequesterNotAllowed`, `IdempotencyConflict`): state RewardFailed with the code, **not retried**, `ReferralRewardFailed` published at once for Ops. One reward per referral is guaranteed by the idempotency key and a unique constraint.
4.3.7 **Not decided:** a limit on rewards per referrer, any benefit for the friend, whether referral credit may be refunded or expires (NEW-M14-5, G-17).
4.3.8 The reward is not a trial feature: a friend who took a trial and never paid earns nothing.

### 4.4 Ratings
**Assumes** ratings only for delivered meals and a minimum rating count before ranking is affected, pending client validation (DEC-045).

4.4.1 **Rateable meals** are recorded from `Delivered` events (M14-P14): order reference, member user reference, cook reference, delivery business date, delivery time. An order with `DeliveryFailed` or no `Delivered` event is not rateable. A duplicate event changes nothing (M01 4.5.3).
4.4.2 **Submitting** `SubmitRating(order, stars, comment, key)`: the caller must be the member of the order; the order must be rateable; the delivery business date plus `rating.window_days` must not have passed (as of today); no rating may exist for the order; stars 1 to 5. Idempotent by key.
4.4.3 **After saving**, in the same transaction, M14 updates the cook's summary and pushes it to M04 (4.5.3), and publishes `RatingSubmitted`.
4.4.4 **No edit, no delete by the customer** (M14-P10). Ops may hide or restore a rating with a reason (M14-P12). Hiding updates the summary and pushes it.
4.4.5 A rating is about the cook who cooked the delivered meal (a replacement cook if M11 reassigned the meal).
4.4.6 **Visibility.** Comments: Ops only. Cooks: count and average. Customers: whatever M04 renders from the summary.
4.4.7 Whether a payer or other group member may rate is not allowed: only the member who received the meal (**assumes** DEC-020; G-30 open).

### 4.5 Ranking input and the push to M04
4.5.1 **Summary per cook (the one payload, M14-P19).** M14 computes the count of visible ratings, the sum of stars, and the average in hundredths (sum times 100 divided by count, rounded to the nearest with halves up). The payload fields, exactly:

| Field | Type | Meaning |
|---|---|---|
| `visibleCount` | integer, 0 or more | Number of visible (not hidden) ratings |
| `averageRating` | integer hundredths of a star, 100 to 500; null when `visibleCount` is 0 | The average as computed above. Present when the count is above 0, but a consumer may display it only when `showAverage` is true |
| `showAverage` | boolean | `visibleCount` is at least `rating.min_count` (DEC-045). The only gate for displaying `averageRating` |
| `isUnrated` | boolean | Always the opposite of `showAverage` |
| `isNew` | boolean | "New cook" per M14-P18; computed only by M14; display only |
| `rankingScore` | integer, 0 to 500 (hundredths of a star) | 4.5.2. Used by M04 to order the list |
| `summaryVersion` | integer, 1 or more, strictly increasing per cook | Incremented by M14 on every change to any other field |
| `asOf` | date-time | When M14 computed the summary |

The push carries `cook` (Cook ID) next to the summary (4.5.3).
4.5.2 **`rankingScore`.** Rated cook: the average in hundredths. Unrated cook: per `ranking.unrated_score`: Fixed gives the fixed value; PlatformAverage gives the mean of the averages of all Rated cooks, rounded the same way, and if no cook is Rated yet every Unrated cook gets 0, so the list is not differentiated by rating (M04 orders ties). Only ratings affect the score at launch (M14-P13; other factors, NEW-M14-6).
4.5.3 **Push** `SetRatingSummary(cook, summary)` to M04 (allowed call, DEC-050); `summary` is the payload of 4.5.1 and contains `summaryVersion`. Result `Applied` or `IgnoredStale` (a version not greater than the stored one; not an error and not retried). Errors from M04: `NotPermitted`, `UnknownCook`, `InvalidPayload`; `UnknownCook` is retried like a failed push (the cook may not have reached M04 yet), the others are engineer-visible. M04 stores it for listing only and never reads M14. A new cook gets an Unrated summary (`visibleCount` 0, `averageRating` null, `isNew` true) when `CookApproved` arrives, so that M04 never depends on a missing row; M14 stores the cook's `firstActivationDate` from the event.
4.5.4 **Daily job** (`Jobs`, idempotent per business date): recompute the platform average and push the Unrated cooks whose score changed, and the cooks whose `isNew` changed because the window of `rating.new_cook_days` ended. A change of `rating.min_count` or `ranking.unrated_score` (event `RuleChanged`), like a change of `rating.new_cook_days`, takes effect at the next run for the new effective date.
4.5.5 **DEC-009.** The summary never filters or hides a cook; it only gives an order. Customers can still choose any listed cook.
4.5.6 **Anti-manipulation (G-13).** Structural only: delivered orders, one rating per order, only the meal's member, Ops hide. A distribution report is in M15. No automatic detection at launch (NEW-M14-6).

### 4.6 Access and screens
4.6.1 Role checks go through the M01 ports. M14 registers an `OwnershipPolicy` (ratings, referrals and trial records belong to their customer).
4.6.2 Ops sees review cases, referrals, ratings (with comments) and the key-match explanation. Finance sees referral rewards read-only. A Cook sees the own summary only.
4.6.3 Customers see: whether they are eligible (preview), their trial status, their referral code and the state of their referrals, and their own ratings.

### 4.7 Events, audit, language
4.7.1 **Published:** `TrialStarted`, `ReferralRewarded`, `RatingSubmitted` (module-breakdown 3, 5), and **new, Proposed:** `EligibilityReviewRequested`, `ReferralRewardFailed`. Payloads carry IDs and role-tagged user references only (for example the referrer's reference so M13 can address them), never raw identity values.
4.7.2 **Consumed (own state only):** `SubscriptionActivated` (M06; **only** to qualify a referral on a paid period, 4.3.4, never to learn a trial started, DEC-061), `SubscriptionEnded`, `MemberLeft` (M06; to lapse a referral, 4.3.5); `Delivered` (M08); `CookApproved` (M03; carries `cookId`, `userId`, `firstActivationDate`); `PhoneChanged` (M02, 4.2.7); `RuleChanged` (M01). Exact fields M14 needs are in 7.5. An event never changes another module's state; M14's own calls to M09 and M04 are declared dependencies and are made under idempotency keys.
4.7.3 **Audit** (same transaction): review decisions, trial release, rating hide or restore, referral reward posting. Categories: **override** for review decisions, release and rating hide; **money** for the reward posting reference. M01 has no growth category (4.3.2 of M01).
4.7.4 `UserRegistered` (M02) is not consumed at launch: identity values are read on demand. The catalogue's consumer entry for M14 can be dropped or kept for later.
4.7.5 All screens, errors and notification-facing labels in English and Hindi (M01 `Translations`). Comments are user data, not translated (G-34).

## 5. Workflows

### 5.1 Trial at checkout (happy path)
1. Customer reaches checkout; the offer screen uses **Preview** ("you can take a free trial of N working days").
2. Customer confirms. M06 starts its checkout transaction and calls `CheckTrialEligibility(user, key, Claim)`.
3. M14 checks the always-blocked rule, reads the keys, finds no hit, writes the claim and `TrialStarted`, returns Eligible with the length.
4. M06 completes the trial subscription (reservation through M05, money through M09) in the same transaction.
5. M13 (from events) confirms to the customer.

| Exception | Result |
|---|---|
| Account already has an active claim | Blocked (AlreadyUsed); M06 offers a normal paid subscription |
| Phone-key hit with action Block | Blocked; message directs to support |
| Device or address hit with action Review | UnderReview; case opened; `EligibilityReviewRequested`; M06 offers a paid subscription meanwhile |
| Any rule NotSet (`trial.length_days`, `eligibility.key_policy`) | Refused; the trial is not offered; the launch-readiness report lists the rule |
| M06 transaction rolls back after M14 returned Eligible | The claim rolls back with it |
| Same key repeated (double click) | Same answer, one claim |
| Two checkouts at once for the same account, or for two accounts sharing a key | One claim succeeds; the other is Blocked or UnderReview |
| M02 read fails | Refused with retry; never "Eligible by default" |

### 5.2 Ops resolves a review case
Ops opens the queue (oldest first), sees matched key kinds and the other accounts, decides Approve or Reject with a reason. Approve: one-time pass; customer can retry checkout. Reject: account barred from trials. Case Closed; audit entry; M13 informs the customer.

### 5.3 Ops releases a trial claim
Ops finds the account, enters a reason, confirms. Claim Released; keys stop counting; audit entry. The account may claim again.

### 5.4 Referral
1. Customer A opens "Refer a friend" and shares the code.
2. Friend B joins, verifies their phone, enters the code in the Customer app; `RecordReferral` runs the checks of 4.3.2.
3. B pays a first period; M06's `SubscriptionActivated` (`isTrial` false) reaches M14; the referral becomes Qualified and the reward amount is fixed.
4. When due (4.3.5), M14 calls M09 `PostCredit(REFERRAL_CREDIT, ...)` for A (4.3.6); state Rewarded; `ReferralRewarded`; M13 tells A.

| Exception | Result |
|---|---|
| Friend already paid before recording | Refused |
| Referrer equals friend, or key policy says Block | Refused |
| Key policy says Review | UnderReview until Ops decides |
| Friend leaves before due | Lapsed, no reward |
| `referral.reward_amount` NotSet when the friend qualifies | The referral stays Recorded; Qualified is set only when the amount can be read; Ops sees it in the queue (the launch-readiness report prevents this before go-live) |
| `PostCredit` returns a Transient error (`Busy`, `ProviderUnavailable`, `StorageUnavailable`) | RewardFailed, retried with the same key; `ReferralRewardFailed` after the limit |
| `PostCredit` returns a Permanent error (`InvalidAmount`, `InvalidReason`, `RequesterNotAllowed`, `IdempotencyConflict`) | RewardFailed, not retried; `ReferralRewardFailed` at once |
| Activation event for the friend has `isTrial` true | Ignored for the referral; no claim is made (DEC-061) |
| Same event twice | Dropped (M01 4.5.3) |

### 5.5 Rating
1. After a meal is Delivered, the customer sees "Rate this meal".
2. Customer submits stars and optional comment.
3. M14 checks 4.4.2, saves, updates the summary, pushes to M04, publishes `RatingSubmitted`.

| Exception | Result |
|---|---|
| Order not yet known to M14 | "Try again shortly" |
| Window passed | Refused |
| Already rated | Refused |
| Not the order's member | Refused |
| M04 push fails | The rating and summary commit anyway; the push is retried (idempotent by version); a failure is visible to engineers |

### 5.6 Ops hides a rating
Ops opens the rating, enters a reason, hides it. Summary recalculated and pushed. Restoring reverses it. Both audited.

### 5.7 Daily ranking refresh
A job per business date recomputes the platform average and pushes changed Unrated summaries. Re-running the same date changes nothing.

## 6. Data entities and key constraints

### 6.1 Entities owned by M14
Conceptual, not table definitions.

| Entity | Key fields | Constraints |
|---|---|---|
| EligibilityKey | account ref, kind (phone, device, address), keyed hash, first seen, source, active flag | Hash only; never raw values. Never deleted by the application |
| TrialClaim | ID, account ref, state (Active, Released), claimed at and business date, length granted, rule version ID, caller key, release info | At most one Active claim per account; unique caller key |
| TrialCheck | ID, account, mode, outcome, matched kinds, time | Append-only log |
| ReviewCase | ID, kind (TrialHit, ReferralHit, PhoneChange), account, other account refs, matched kinds, state, decided by, at, reason | Decision needs reason; closed cases immutable |
| TrialPass | account, case, used flag | One unused pass per account |
| ReferralCode | user ref, code | Unique code; one per user |
| Referral | ID, referrer ref, friend ref, code, state, recorded at, qualified business date, qualifying subscription ref, delivered meals since qualification, reward amount (paise), reward rule version ID, M09 `postingId`, attempts, last error code and class (Transient or Permanent) | Unique on friend; referrer not equal friend; unique reward per referral |
| FirstPaidPeriod | member ref, activation business date, subscription ref | One per member |
| RateableMeal | order ref, member ref, cook ref, delivery business date, delivered at | Unique on order; built from events only |
| Rating | ID, order ref, member ref, cook ref, stars, comment, created at, visible flag, hidden by, at, reason | Unique on order; stars 1 to 5; stars, order, member immutable |
| CookRatingSummary | cook ref, first activation date, visible count, sum, average (hundredths), showAverage, isUnrated, isNew, rankingScore, summaryVersion, last pushed version | Version only increases; payload fields as 4.5.1 |

### 6.2 Invariants the database must enforce
1. At most one Active trial claim per account.
2. One rating per order; one referral per friend; one reward per referral.
3. Summary version is monotonic.
4. Key rows and TrialCheck rows are not updated or deleted by the application role.
5. A referral reward amount is stored with the rule version ID that produced it.

### 6.3 Events published
| Event | When | Main consumers | Note |
|---|---|---|---|
| `TrialStarted` | Claim committed | M13, M15 | In module-breakdown 5 |
| `ReferralRewarded` | Reward posted | M13, M15 | Same |
| `RatingSubmitted` | Rating saved | M13, M15 | Same |
| `EligibilityReviewRequested` | Review case opened | M13, M15 | **New**, Proposed |
| `ReferralRewardFailed` | Retry limit reached | M13, M15 | **New**, Proposed |

## 7. Interfaces

### 7.1 Provided
| Interface | Operations | Called by |
|---|---|---|
| Trial | `CheckTrialEligibility(user, key, mode)` (module-breakdown 3; claim semantics added, M14-P1); `GetMyTrial`; Ops: `ListReviewCases`, `DecideReviewCase`, `ReleaseTrial` | M06 (check); apps and Ops screens |
| Referral | `GetMyReferralCode`, `RecordReferral(friend, code)` (module-breakdown 3), `ListMyReferrals` | Customer app via the API (not M02 or M06) |
| Ratings | `SubmitRating(order, stars, comment, key)` (module-breakdown 3), `GetMyRatingSummary` (Cook), Ops: `ListRatings`, `HideRating`, `RestoreRating` | Customer app, Cook app, Ops screens |
| `OwnershipPolicy` registration | records belong to their customer | M01 ports |
| Reads | lists and summaries for M15 (read only) | M15 |

### 7.2 Called by M14
Matches module-breakdown 1.1: M02, M09, M04, M01.
| Module | Used for |
|---|---|
| M02 | `GetVerifiedIdentity` (verified phone, device IDs), `GetAddresses`, profile display for Ops |
| M09 | `PostCredit(REFERRAL_CREDIT, ...)`: credit the referrer's wallet (4.3.6). M14 supplies the amount; M09 builds the lines |
| M04 | `SetRatingSummary(cook, summary)` (push, never read back; 4.5.3) |
| M01 | `ConfigService`, `Clock`, `AuditService`, `EventPublisher`, `Idempotency`, `Jobs`, `Translations`, auth ports (exact names as M01 7.1) |

### 7.3 Screens (admin shell by M15; customer and cook parts in their apps)
Ops: eligibility review queue and case detail, referral list, rating moderation, trial release. Customer: trial offer and status, referral code and status, rate-a-meal. Cook: own rating summary. Finance: referral rewards (read only). English and Hindi. Layouts belong to a later plan.

### 7.4 External adapters
None.

### 7.5 Assumed interfaces and events of other modules
The FDE should cross-check each line against the other specs.

| Module | Needed by M14 | In breakdown? | Detail |
|---|---|---|---|
| M02 | `GetVerifiedIdentity(user)` (verified phone, device IDs with first and last seen, phone-change history), `GetAddresses`, `GetProfile` | M02 4.6.8, 7.1 (`GetVerifiedIdentity` is new there, M02-P15) | Matches M02 as written |
| M02 | `PhoneChanged` on Ops-assisted phone change | M02 6.3 (new there, M02-P15; consumers M14, M13, M15) | Account reference only; M14 then reads `GetVerifiedIdentity` |
| M06 | Calls `CheckTrialEligibility(user, key, Claim)` inside its checkout transaction, with a stable key | yes (name); **claim semantics are new**; M06 4.11.1 assumes DEC-061 | M06 must treat UnderReview and Blocked as "offer a paid subscription". M06 refuses trial items at launch (M06-P13), so only Preview is called until lifted |
| M06 | `SubscriptionActivated`: the **exact fields M14 needs** (audit item 23) | yes (event). M06 6.3 / 4.4 list subscription, member, cook, period and a first-paid flag; **`isTrial` and `activationBusinessDate` are missing there** | `memberRef` (user ref of the member whose subscription it is), `subscriptionRef` (ID), `periodRef` (ID), `isTrial` (boolean: true for a trial period, false for a paid period), `activationBusinessDate` (date, the business date of activation from `Clock`). M14 uses it only to qualify a referral (4.3.4), never for a trial (DEC-061). `cook` and `firstPaid` are not needed |
| M06 | `SubscriptionEnded` | yes (consumer M14 listed in M06 6.3) | `memberRef`, `subscriptionRef` |
| M06 | `MemberLeft` | **M06 6.3 lists only M13, M15; M14 must be added** (audit item 23). M06 4.8.3 payload: member, group, settlement record | `memberRef` only (and `subscriptionRef` if M06 includes it); M14 does not read the settlement record |
| M06 | `trial.length_days` unit | M06 4.11.2 says "days or meals" | M06 must read the key in **working days**, the unit of M14-P6 (audit item 28) |
| M08 | `Delivered` payload | yes (event; M08 6.3 lists M14); **fields needed** | Order ID, member user ref, cook ref, delivery business date, delivered occurred-at |
| M03 | `CookApproved` payload | M03-P19 | `cookId`, `userId`, `firstActivationDate` (business date); the input of "new cook" (M14-P18) |
| M04 | `SetRatingSummary(cook, summary)`; result `Applied` or `IgnoredStale`; errors `NotPermitted`, `UnknownCook`, `InvalidPayload` | yes (name); M04 4.7.3 drafted a different payload (`eligible`, no `rankingScore`, no `showAverage`, no `isUnrated`). **M14 is the producer; the payload in 4.5.1 is the one** (M14-P19) | Mapping from M04's draft: `eligible` = `showAverage`; `isNew` kept (defined only here, M14-P18); `rankingScore`, `showAverage`, `isUnrated` required. M04 adopts it and drops NEW-M04-10. M04 ignores a version not greater than the stored one |
| M09 | `PostCredit(reason, member, amountPaise, refs{referralRef}, ruleVersionId, key)` returning `postingId`; errors InvalidReason, InvalidAmount, RequesterNotAllowed, IdempotencyConflict, Busy; transient and permanent classes (M09-P22) | M09 4.2.1, 7.1 (new there) | Matches M09 as written; the reason code at launch is only REFERRAL_CREDIT, requester M14. M09 decides accounts and builds lines |
| M01 | Rule keys in 4.1 added to the catalogue; `RuleChanged` payload with key and effective date | partly | |
| M13, M15 | Consume M14 events; role-tagged user references in payloads | n/a | |

## 8. Non-functional requirements
Targets are **Proposed** (no client number). Sizing: **assumes** 50 cooks and 2,000 subscribers, pending client validation (DEC-001): a few trial checks and ratings per day on average, a morning peak of ratings after delivery.

| Attribute | Target (Proposed) | Requirement |
|---|---|---|
| Trial correctness | 0 double claims in a concurrency test (50 parallel claims, one account; and two accounts sharing a Block key) | S5, BR-11 |
| Trial check | 95th percentile under 1 second | NFR-05 |
| Reward correctness | Exactly one reward per referral under repeated events and retries | FIN-10 spirit |
| Summary freshness | M04 holds a new summary within seconds of a rating, never an older one over a newer | M14-P15 |
| Privacy | No raw phone, device or address in M14 tables, logs or events | NFR-04 |
| Audit | Review decisions, release, hide and restore audited in the same transaction | NFR-03 |
| Language | All screens and errors in English and Hindi | NFR-07 |
| Constraint | React, NestJS, PostgreSQL, modular monolith (**assumes** DEC-002, 003, pending client validation) | NFR-09 |

## 9. Open gaps

| ID | Gap | Effect on this spec |
|---|---|---|
| G-14 | Identity rule, trial length, reward amount (Q14) | Rules `eligibility.key_policy`, `trial.length_days`, `referral.reward_amount`; values Pending |
| G-13 | Ranking factors, minimum sample, anti-manipulation (Q16) | Only ratings; `rating.min_count`, `ranking.unrated_score` Pending; structural controls only |
| G-35 | Phone change, multi-role, shared phones (Q33) | Section 4.2 provisional; 4.2.7 assumes DEC-059 |
| G-32 | Renewal and price timing (Q30) | "First paid period" excludes renewals (3.1) |
| G-30 | What a payer may see | Payer cannot rate, refer on behalf or see a member's trial |
| G-27 | Data protection and retention | Keys are hashes; retention configurable later |
| G-17 | Wallet and prepaid regulation | Referral credit is a wallet credit under M09's rules |
| G-16 / Q20 | Who edits money rules | Referral amount editor open |
| X-10 | [BKL] estimates low | S-09 (8 hours) covers trial blocking only; referral and ratings have no task |
| D-06 ([BKL]) | "Set commission, trial, referral" decision task | Not done; values Pending |
| **NEW-M14-1** | Trial mechanics and cost: what is free (N working days of meals?), who funds the cook's pay and commission for trial meals, whether the wallet is held, which cook, what happens at the end | Assumed: M14 supplies eligibility and length only; M06, M05, M09 specs must define the rest. FDE and client |
| **NEW-M14-2** | Unit of `trial.length_days` (working or calendar days) | Assumed working days (M14-P6); M06 must read the key in the same unit (audit item 28). Client |
| **NEW-M14-8** | Length of the "new cook" window (`rating.new_cook_days`) and whether new cooks need a ranking boost beyond the Unrated score | Proposed default 30 calendar days, label only (M14-P18). Client (extends Q16) |
| **NEW-M14-3** | False positives: shared flats, groups, shared devices and recycled numbers against trial and referral | Assumed: phone Block, device and address Review (starting positions); Ops review. Client (extends Q14) |
| **NEW-M14-4** | When the referral reward is due, and exposure to reward-then-refund | Assumed: rule `referral.reward_after_delivered_meals`, value Pending. Client |
| **NEW-M14-5** | Referral limits per referrer; any benefit for the friend; is referral credit refundable, withdrawable, expiring | Not defined. Client and finance (G-17) |
| **NEW-M14-6** | Ranking factors beyond ratings (reliability, complaints, cancellations) and anti-manipulation | Assumed: ratings only; Ops hide; M15 report. Client (extends Q16) |
| **NEW-M14-7** | Rating scale, comments, window and visibility | Assumed 1 to 5 stars, optional comment visible to Ops only, window rule Pending. FDE and client |

## 10. Acceptance criteria

Each is testable. "Fixed clock" means the test supplies `Clock`. Tests run against a real PostgreSQL. M02, M04, M06, M08, M09 are replaced by fakes honouring the interfaces in 7.5. Values are test data, not proposals.

| ID | Criterion | Covers |
|---|---|---|
| AC-01 | **Success criterion S5.** Account A claims a trial. A second Claim by account A is Blocked (AlreadyUsed) | 4.2.3, S5 |
| AC-02 | With `eligibility.key_policy` phone = Block: an account whose phone key matches another account's active claim is Blocked on Claim and nothing is written. With phone = Review it is UnderReview and a case exists | 4.2.4, 4.2.8 |
| AC-03 | Device and address hits follow the policy table; with both Review and one Block, the outcome is Block (strictest wins) | 4.2.4 |
| AC-04 | 50 parallel Claims for one account produce one claim and one `TrialStarted`; two accounts sharing a Block key claiming at once produce one claim | 8, M14-P1 |
| AC-05 | A rollback of the caller's transaction after a successful Claim leaves no claim, no keys and no `TrialStarted` | M14-P1 |
| AC-06 | Preview writes nothing; a repeated Claim with the same key returns the first answer | 4.2.2 |
| AC-07 | With `trial.length_days` or `eligibility.key_policy` NotSet, Claim and Preview are refused and the launch-readiness report lists the rule | M01-P3, M01 AC-10 |
| AC-08 | Trial length is stored with the claim; a later rule change does not alter it | 4.2.6 |
| AC-09 | Ops Approve gives a one-time pass consumed by the next Claim; Reject blocks the account; both need a reason and write an audit entry | 4.2.8 |
| AC-10 | Release lets the same account claim again; its old keys no longer count against others; audited | 4.2.9 |
| AC-11 | Phone-change event: the new key is added, old keys kept, an informational case opens; a phone change does not allow a second claim for the same account | 4.2.7 |
| AC-12 | No raw phone, device or address value appears in M14 tables, events, logs or audit entries (sentinel scan) | M14-P3, M01 AC-27 |
| AC-13 | Referral: self-referral, a second referral for the same friend and a referral after a paid period are refused | 4.3.2 |
| AC-14 | A `SubscriptionActivated` for the friend with `isTrial` false and `activationBusinessDate` 2027-01-31 qualifies the referral and stores amount and rule version ID; one with `isTrial` true does not qualify and creates no trial claim; one missing `isTrial` does not qualify | 4.3.4, DEC-061 |
| AC-15 | Rule versions: reward V1 effective 2027-01-01, V2 effective 2027-02-01; friend's first paid period activated 2027-01-31, reward posted 2027-02-10 uses V1 | M14-P9 |
| AC-16 | With the delivered-meals gate at 3: no reward after 2 `Delivered` events; one reward after the third; with the friend's `SubscriptionEnded` before the third, the referral is Lapsed | 4.3.5 |
| AC-17 | The same activation, `Delivered` event or retry delivered twice produces exactly one M09 `PostCredit(REFERRAL_CREDIT, referrer, amount, refs{referralRef}, ruleVersionId, key = referral:<ID>)` request (same key) and one `ReferralRewarded`; M14 writes no ledger lines | 4.3.6, M01 AC-16, AC-18 |
| AC-18 | A fake M09 returning `Busy` keeps the referral RewardFailed and retried with the same key; at the retry limit `ReferralRewardFailed` is published once. A fake returning `InvalidAmount` (Permanent) is not retried and `ReferralRewardFailed` is published at once | 4.3.6 |
| AC-19 | A rating is accepted only for the order's member, on a rateable order, inside the window, once; a rating for an order with `DeliveryFailed`, another customer's order, or no `Delivered` event is refused | 4.4.2 |
| AC-20 | A rating committed after a duplicated `Delivered` event is accepted once; a rating before the event arrives is refused with "try again shortly" | M14-P14 |
| AC-21 | Summary maths: ratings 5, 4, 4 give count 3, sum 13, average 433 hundredths; with `rating.min_count` 3 `showAverage` is true and rankingScore 433, with 4 it is false, `isUnrated` is true and rankingScore follows `ranking.unrated_score`. `averageRating` is an integer, null for count 0; `isUnrated` equals not `showAverage` in every case | 4.5.1, 4.5.2 |
| AC-22 | PlatformAverage: three Rated cooks with averages 400, 450, 350 give Unrated cooks the score 400; with no Rated cook, every Unrated cook scores 0 | 4.5.2 |
| AC-23 | A hidden rating leaves every summary and push; restoring brings it back; both audited with a reason | 4.4.4, M14-P12 |
| AC-24 | M04 fake receives `SetRatingSummary` pushes out of order (`summaryVersion` 5 then 4); it keeps version 5 and returns `IgnoredStale` for 4, which M14 does not retry. A failing push leaves the rating committed and is retried | M14-P15, 5.5, 4.5.3 |
| AC-25 | `CookApproved` (with `firstActivationDate`) creates an Unrated summary (count 0, `averageRating` null, `isNew` true) pushed to M04; the daily job re-run for one business date changes nothing | 4.5.3, 4.5.4 |
| AC-26 | Comments are returned to Ops only; a Cook sees count and average and no comment or rater identity | 4.4.6, M14-P11 |
| AC-27 | M14 has no code path that calls M06, M08, M05 or M03; the boundary check passes with only M02, M09, M04, M01 as call targets; no module imports M14 except M06 (calling `CheckTrialEligibility`) | DEC-050, M01 AC-22 |
| AC-28 | Every M14 screen and error renders in English and Hindi | 4.7.5, M01 AC-21 |
| AC-29 | Review decisions, release, hide and restore have audit entries in the same transaction (forced rollback test) | 4.7.3 |
| AC-30 | **Rating payload (audit item 11).** The push to the M04 fake has exactly the fields `visibleCount` (integer), `averageRating` (integer or null), `showAverage`, `isUnrated`, `isNew` (booleans), `rankingScore` (integer), `summaryVersion` (integer), `asOf` (date-time), plus `cook`; `summaryVersion` rises by at least 1 on every change | 4.5.1, M14-P19 |
| AC-31 | **New cook.** With `rating.new_cook_days` 30 and `firstActivationDate` 2027-03-01, `isNew` is true on 2027-03-30 and false on 2027-03-31 (the daily job pushes the change once); with the rule NotSet `isNew` is false; no other field depends on `isNew` | 4.5.4, M14-P18 |
| AC-32 | **Units.** With `trial.length_days` 5 and a claim on a Friday, the granted length returned and stored is 5 working days (the number 5, unit working days); the Eligible answer states the unit | 4.2.2, M14-P6 |
| AC-33 | **Event inputs.** A `MemberLeft` event with only `memberRef` Lapses the friend's Recorded referral and no reward is posted; a `SubscriptionActivated` with `isTrial` true for any member creates no `TrialClaim` and no `TrialStarted` | 4.3.5, 4.2.5, DEC-061 |

## 11. Traceability

| Source or requirement | Spec section | Acceptance |
|---|---|---|
| FR-23, BR-11, S5, [BKL] S-09, DEC-043 | 4.2, 5.1-5.3 | AC-01..12 |
| FR-24, DEC-044 | 4.3, 5.4 | AC-13..18 |
| FR-27, BR-14, DEC-045, DEC-009 | 4.4, 4.5, 5.5-5.7 | AC-19..26, AC-30, 31 |
| DEC-061 | 4.2.5, 4.3.4, 4.7.2 | AC-04, 05, 14, 33 |
| Audit items 8, 11, 23, 28 | 4.3.4-4.3.6, 4.5, 7.2, 7.5, 13 | AC-14, 17, 18, 30..33 |
| P11 | 4.2.4, 4.3.2 | AC-02, 03, 12 |
| DEC-059, G-35 | 4.2.7 | AC-11 |
| DEC-047, P5 | 4.1 | AC-07, 08, 15 |
| DEC-050 | 4.7.2, 7.2 | AC-27 |
| NFR-03, 04, 07 | 4.7, 8 | AC-12, 28, 29 |

[BKL] coverage: S-09 only (4.2). Not in [BKL]: referral processing, ratings, ranking input, review queue, key hashing (X-10).

## 12. Approval

| Item | State |
|---|---|
| FDE review | **Pending. Stop here for review** |
| M14-P1..P19 | Proposed (P1 assumes DEC-061, FDE-Default); to be approved, changed or rejected by the FDE |
| New rule keys `eligibility.key_policy`, `referral.reward_after_delivered_meals`, `rating.window_days`, `ranking.unrated_score`, `rating.new_cook_days` (Proposed default 30) | Proposed; add to the M01 catalogue on approval |
| New events `EligibilityReviewRequested`, `ReferralRewardFailed` | Proposed; add to module-breakdown section 5 |
| Interface differences (claim semantics, the M14-defined rating payload that M04 must adopt, M06 event fields and consumer list) | To be confirmed against the M04 and M06 specs as they are finally written. M02 (`GetVerifiedIdentity`, `PhoneChanged`) and M09 (`PostCredit`) already match |
| New gaps NEW-M14-1..8 | To be registered by the FDE |
| Client validation | Not started. Every flagged item above is unvalidated |
| Trial section 4.2 | Provisional until G-35 is settled |
| After approval | Record decisions; update `docs/05-traceability/matrix.md`; module-breakdown M14 interface and event lists |

## 13. Audit response (cross-spec audit, Phase 2)

| Audit item | Change in this spec | Where |
|---|---|---|
| 8 | The referral credit calls M09 `PostCredit(REFERRAL_CREDIT, member, amountPaise, refs{referralRef}, ruleVersionId, key)`. M14 supplies the amount and references; M09 builds the lines; M14 builds none. M09 error classes drive retry. Was: an unnamed "credit the wallet" call | 4.3.6, 5.4, 7.2, 7.5, AC-17, AC-18 |
| 11 | M14 defines the one rating summary payload with types and the push `SetRatingSummary(cook, summary)`; "new cook" defined once (M14-P18, rule `rating.new_cook_days`, Proposed default 30). Was: `SetRatingSummary(cook, summary, summaryVersion)` with a payload that differed from M04's draft | 4.1, 4.5, 7.5, AC-30, AC-31 |
| 23 | Exact fields M14 needs from `SubscriptionActivated` (`memberRef`, `subscriptionRef`, `periodRef`, `isTrial`, `activationBusinessDate`), `SubscriptionEnded` and `MemberLeft` (`memberRef`); M06 must list M14 as a `MemberLeft` consumer. `SubscriptionActivated` is consumed only to qualify referrals (DEC-061) | 4.3.4, 4.3.5, 4.7.2, 7.5, AC-14, AC-33 |
| 28 | `trial.length_days` is in working days; M06 must use the same unit | 3.2 (M14-P6), 4.1, 7.5, AC-32 |
| M02 alignment | Device IDs through `GetVerifiedIdentity`; event is `PhoneChanged` (was "provisional name") | 4.2.4, 4.2.7, 7.5 |
