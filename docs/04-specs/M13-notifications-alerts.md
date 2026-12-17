# Module Spec: M13 Notification and Alerts

Status: **Draft** (written 2026-12-17, awaiting FDE review). Not Approved. Not client-validated. No application code may be written from this spec until it is Approved (CLAUDE.md rule 4).
Depends on: M01 (shared services). Consumes events from every module, as the producers publish them (M05 `OrderStateChanged` with `orderSeq`; M06 `LowBalanceWarning`; M08 `RouteAssigned`; M09 `HoldFailed`, `HoldReleased`, `PayoutRunCompleted` with per-cook items, `PayoutFailed`; see 4.2 and 7.5). **Reads** (query only) from M02 and M05 (4.1.3, 7.2; DEC-062). M13 changes no state in any business module (DEC-050). No business module calls M13. Lateness alerting is M13's alone and does not depend on M08 `TaskLate` (M13-P20).
Roles: Customer, Cook, Rider (receive notifications and manage channel preferences); Ops and Finance (receive, acknowledge, resolve and escalate alerts; Ops edits alert settings); engineers (provider onboarding, template registration).
Sources: [CALL] 00:04:08 (alerts before the customer calls), [REF] Gap 15, section 14 of architecture; [BKL] N-01..N-03 and M-03 (see 4.1.2). Registers in `docs/02-registers/`. Parent documents: `module-breakdown.md` section 3 (M13), 4 (O9, O10), 4.1, 5; `architecture.md` (P6, 10, 14); `technology-stack.md` (T16, T17, 3.4, 6.3, 6.6); `M01-platform-foundation.md` (4.5, 4.7, 6.3, 7.1).

## 0. How to read this spec

### 0.1 Flagging convention
Every User-Decision or FDE-Default this spec relies on is written "**assumes X, pending client validation (DEC-nnn)**". Nothing in the decision log is client-validated.

### 0.2 Status labels used inside this spec
| Label | Meaning here |
|---|---|
| (DEC-nnn) with the flag | Taken from the decision log, status as shown in section 3 |
| **Proposed (M13-Pn)** | A design choice made in this spec that no source or decision states. It is **not** a decision. It becomes one only when the FDE approves this spec. Listed in section 3.2 |
| Pending | Needs a client or FDE answer. Behaviour is made configurable (a named rule) or provisional |
| NEW-M13-n | A gap found while writing this spec. Provisional ID; the FDE registers it (section 9) |

### 0.3 What this spec does not contain
No code, tables, API contracts, screen layouts, provider names. Providers appear only as ports: web push, SMS, WhatsApp. No message text (templates are written later, in English and Hindi). **Priorities, timeouts and channel orders in 4.6 and 4.3 are starting proposals for the client (Q19); no value is seeded.**

## 1. Purpose and responsibility

M13 tells the right person at the right time, so Ops knows before the customer calls (FR-29, OR-01). It does four things:

1. **Notifications to people** (customers, cooks, riders, payers) over web push, SMS and WhatsApp, in the recipient's language, with templates, a delivery log, retry and fallback (FR-33, INT-03).
2. **Ops alerts** for Ops and Finance: generation from events and from time-based watches, priority, acknowledge, resolve, escalate (OR-02, DEC-042).
3. **Time-based triggers** that no event carries: cutoff reminders, "late pickup" and "late delivery" watches, escalation timers.
4. **A record** of what was sent, to whom, on which channel, and what happened.

**In scope:** channel ports and adapters, templates and their provider registrations, per-user channel preference and consent, the notification log, the alert engine (types, priority, lifecycle, escalation), alert read operations for the console, event consumption for all of the above.

**Not here:**
- Business decisions of any kind. M13 never decides that a meal is late by looking into a business module's data; it keeps its own small watch state fed by events (4.6.3).
- The alert **inbox screen**, the console shell and dashboards (M15). Resolved here, see 4.1.2.
- OTP SMS for login (M02, INT-04). See M13-P13.
- Message content written by cooks (not translated, G-34).
- System alerts for engineers (job failed, parked event, webhook failing): these go to monitoring (architecture 14, M01 4.9). `JobRunFailed` and `JobRunLate` reach **Ops** through M13 as M01 4.5.12 says.

## 2. Requirements covered

| ID | Requirement | Source | Status | How M13 covers it |
|---|---|---|---|---|
| FR-29 | Proactive alerts before the customer calls | CALL 00:04:08 | Confirmed-Client | 4.6 |
| FR-33 | Notifications (push, SMS, WhatsApp) | [BKL] N-01..03 | FDE-Default | 4.3, 4.4 |
| OR-01 | Replace WhatsApp coordination with workflows and alerts | CALL 00:04:08 | Confirmed-Client | 4.2, 4.6 |
| OR-02 | Alerts: cook cancel, late pickup or delivery, capacity risk, failed payment, box overdue | REF Gap 15 | FDE-Default | 4.6.2 (alert types) |
| INT-03 | SMS, push, WhatsApp with per-channel retry, configurable fallback, delivery log | architecture 10 | Proposed | 4.4, 7.4 |
| NFR-07 (supporting) | English and Hindi | [BKL] I-06; DEC-006 | User-Decision | 4.3.5 |
| NFR-04 (supporting) | Protect personal data | [REF] 7.1 | Proposed | 4.8 |
| NFR-03 (supporting) | Audit | [REF] 7.1 | Proposed | 4.8.2 |

Project success criterion S6 ("Ops sees cook cancellation, late pickup or delivery, capacity risk and failed payment as alerts before the customer reports them", `project-specification.md` section 13) is covered by AC-10 to AC-14.

## 3. Decisions relied on

### 3.1 Decision-log items
| DEC | Decision (short) | Status | Flag | Used in |
|---|---|---|---|---|
| DEC-042 | Channels web push, SMS, WhatsApp; ops alerts in the console with acknowledge and escalate | FDE-Default | **assumes** this, pending client validation | Whole spec |
| DEC-006 | English and Hindi at launch, extensible | User-Decision | **assumes** both languages, pending client validation | 4.3.5 |
| DEC-047 | Rules as versioned, effective-dated, audited runtime configuration edited by Ops | FDE-Default | **assumes** this, pending client validation | 4.7 |
| DEC-050 | Dependency rules; events never create a dependency or change state elsewhere | User-Decision | **assumes** these rules, pending client validation | 4.1.1, section 7 |
| DEC-005 | Roles Customer, Cook, Rider, Ops, Finance | User-Decision | **assumes** these roles, pending client validation | Alert audience, escalation (no other roles exist) |
| DEC-025 | Cutoff default previous working day 18:00, configurable | FDE-Default | **assumes** this, pending client validation | Cutoff reminder (4.5.1) |
| DEC-052 | Low balance: warn before the cutoff; if the hold fails the meal is not scheduled and the customer is notified | User-Decision | **assumes** this, pending client validation | Customer notifications (4.2) |
| DEC-021 | Member leaves: payer notified | FDE-Default | **assumes** this, pending client validation | Payer routing (4.3.6) |
| DEC-040 | Replacement offers with a time limit; customer approval for a higher price | FDE-Default | **assumes** this, pending client validation | Cook and customer notifications (4.2) |
| DEC-057 | Pickup window and delivery deadline are configurable rules; values from field work | FDE-Default | **assumes** this, pending client validation | Late watches (4.6.3) |
| DEC-054 | Leave on reserved dates opens replacement cases | FDE-Default | **assumes** this, pending client validation | Cook-leave alert (4.2) |
| DEC-049 | M10 merged into M08 | User-Decision | **assumes** this, pending client validation | Box events come from M08 |
| DEC-062 | M13 makes three read-only queries (M02 `ResolveRecipient`, `ListUsersByRole`; M05 `ListUpcomingMealRecipients`) | FDE-Default | **assumes** this, pending client validation | 4.1.3, 7.2 |
| DEC-064 | Failed delivery with cook fault: customer not charged, hold released (COOK_FAULT) | FDE-Default | **assumes** this, pending client validation | `DeliveryFailed`, `HoldReleased`, `OrderCharged` notices (4.2) |

### 3.2 Decisions made inside this spec (Proposed, for the FDE to approve or change)
None is in the decision log.

| ID | Proposal | Reason |
|---|---|---|
| M13-P1 | **Resolves ownership point O10 (module-breakdown 4).** M13 owns the ops alert **engine** (generation, priority, lifecycle, acknowledge, escalate, the alert data). M15 owns only the **inbox screen and its navigation badge**. [BKL] M-03 "Proactive alerts engine" (12 draft hours) moves from M15 to M13: M13 draft hours 21 to 33, M15 38 to 26 (X-10: both are low estimates). **Approval of this spec resolves O10** | DEC-042 and module-breakdown 3 assign alerts to M13; [BKL] groups M-03 under the Ops Console. One owner avoids two engines |
| M13-P2 | Business modules never call M13. `Notify` and `RaiseAlert` (listed under "Provides" in module-breakdown 3) are **internal** use cases run by M13's event consumers and jobs. `Acknowledge`, `Resolve`, `Escalate` are called only by the alert inbox (Ops and Finance users through the API) | Module-breakdown 1.1 and DEC-050: M13 is never called by business modules. Differs from the list in module-breakdown 3 |
| M13-P3 | M13 makes **three read-only queries** and no command: M02 `ResolveRecipient(userRef)`, M02 `ListUsersByRole(role)`, M05 `ListUpcomingMealRecipients(businessDate)` (4.1.3). They are "reads" in the sense of module-breakdown 1.1 ("M13 and M15 consume events or read"). **Flagged for the FDE** because the instruction "M13 never calls business modules" admits no reads. Fallback if reads are refused: events carry contact data (personal data in the outbox, rejected for NFR-04) or M02 and M05 publish directory events (changes their specs) | Phone numbers and locale must not travel in events (module-breakdown 5: events carry references only). Cutoff reminders need the list of people with a meal tomorrow |
| M13-P4 | Events that should reach a person carry **role-tagged user references** (for example member, cook, rider, payer) and producer-owned facts (dates, reason codes, amounts). M13 addresses and renders from those only | Keeps M13 from calling anyone to find out who to tell |
| M13-P5 | The event-to-output mapping (4.2) is Proposed in full, including starting priorities | Nothing in the sources maps events to messages or priorities (G-15) |
| M13-P6 | Late pickup and late delivery are detected by M13's own **watch list** built from M05 `OrderStateChanged` and compared with the rules `pickup.window` and `delivery.deadline` (4.6.3). Superseded in detail by M13-P20 | Lateness is the absence of an event; no module owns the clock for it |
| M13-P7 | Alert priorities Urgent, High, Normal, Info; lifecycle Open, Acknowledged, Resolved; one open alert per (type, subject); repeat triggers count occurrences | Smallest model that gives "acknowledge and escalate" |
| M13-P8 | Alert type settings, escalation steps and the channel plan are **rules** owned by M13 (4.7), editable by Ops. Values Pending | G-15: owner, priority, escalation open |
| M13-P9 | Template text lives in M01 translation resources (changed by release, English and Hindi both required, M01-P7). Provider template registrations (SMS, WhatsApp) are data kept by M13 | WhatsApp and SMS text must be pre-approved (R-08, R-11), so Ops-editable text would not help |
| M13-P10 | Message language is the recipient's interface locale (M02 stores it); fallback English, logged. Cook-written text is inserted unchanged | G-34 is open; this follows DEC-006 (Assumption pending Q32) |
| M13-P11 | Messages never contain OTPs, payment details or full addresses; the log keeps template key, locale and non-personal parameters, not phone numbers or full text | NFR-04 |
| M13-P12 | Two categories: **Essential** (the user needs it to receive or pay for a meal) and **Service**. A user can switch channels off but not all channels for Essential | Prevents a customer silently losing cutoff or cook-cancellation notices |
| M13-P13 | OTP SMS is **not** carried by M13. M02 uses its own sender port; the same SMS provider account may be shared at deployment. Module-breakdown 3 (M02: "SMS adapter through M13 or a port") is read as "a port". See conflict in section 9 | M13 may not be called by business modules (DEC-050) |
| M13-P14 | New events published by M13: `AlertRaised`, `AlertAcknowledged`, `AlertEscalated`, `AlertResolved`, `NotificationUndeliverable` | M15 builds the live dashboard from events (P6) |
| M13-P15 | A status notification (for example "on the way") is dropped if a later milestone for the same order has already been notified | Out-of-order or late events must not confuse customers (M01 4.5.1: at-least-once) |
| M13-P16 | Escalation contacts are Ops users designated in M13 (a list of user references edited by Ops, audited), because DEC-005 has no manager role | G-15 asks for an escalation path |
| M13-P17 | The cutoff reminder runs at a time of day set by a rule (`notify.cutoff_reminder_time`), for the next working day | Simplest; risk that it drifts from the cutoff rule (4.5.2) |
| M13-P18 | Time-based checks run at a technical interval (Proposed 5 minutes), not a business rule | M01-P8 |
| M13-P19 | The catalogue in 4.2 lists **every** event any other spec names M13 as a consumer of (86), each with a notification treatment and an alert treatment or an explicit "none" with reason. Producers' event names and payloads are used exactly as published (audit items 18, 19) | Audit item 18: the earlier list omitted about 25 events |
| M13-P20 | **M13 alone owns lateness alerting (O10, X-27, audit item 20).** It does not depend on M08's `TaskLate`, does not subscribe for any effect and works the same if M08 keeps, limits or removes it. Watches use M05 `OrderStateChanged` states and `orderSeq` | Two lateness detectors from the same rules would double-alert; M08 is removing or limiting `TaskLate` |
| M13-P21 | The cook prep-summary notice is sent on the first `OrderStateChanged` to Scheduled per cook and `serviceDate`, not on `OrderGenerated` (PendingHold is not yet a meal, M05 4.7.5) | No "prep summary ready" event exists (NEW-M13-10) |
| M13-P22 | Where a producer's payload lacks a recipient reference, M13 sends nothing and counts it "unaddressable"; it never reads to find the person (M13-P4) | NEW-M13-8 |

On approval, the FDE should record M13-P1..P22 as decisions. M13-P1 settles O10; update module-breakdown 3 and 8 and 2.1.

## 4. Business rules

### 4.1 Boundary

4.1.1 **M13 changes nothing in any business module.** Its inputs are events, three read queries (4.1.3), M01 services and provider webhooks. Its outputs are messages, its own alert data, and events. No business module imports M13. Operations used by humans (acknowledge, list, preferences) are API routes of M13 called by the apps, not by module code.
4.1.2 **O10 resolution (M13-P1).** The alert engine and alert data are M13's. The inbox screen is hosted by M15 and calls M13's read and action operations. M15 shows alerts; it never creates one.
4.1.3 **Read queries (M13-P3, DEC-062: FDE-Default, assumes this, pending client validation).** Signatures are those of the providers (M02 4.16, M05-P28).
| Query | From | Returns | Used for |
|---|---|---|---|
| `ResolveRecipient(user)` and batch `ResolveRecipients(users[])` | M02 | `exists`, `accountStatus`, `locale`, `verifiedPhone`, `roles[{role, status}]`; error `UnknownUser` (batch: `BatchTooLarge`) | Language, SMS and WhatsApp number, whether the user still exists |
| `ListUsersByRole(role, status = Active, paging)` | M02 | page of `{user, locale}`; refuses Customer (`RoleNotListable`) | Alert audience and escalation (Ops, Finance, never Customers) |
| `ListUpcomingMealRecipients(businessDate, page)` | M05 | member and subscription references with a Firm live reservation and no mark on the date; no address or diet | Cutoff reminder |
Phone numbers are read at send time and never stored by M13.
4.1.4 **Addressing from events (M13-P4).** For each event type the mapping in 4.2 names which role-tagged reference in the payload receives which notification. An event lacking the reference produces no notification and a logged "unaddressable" counter that engineers see; it never triggers a read to find the person.

### 4.2 Event consumption (the complete catalogue, M13-P5, M13-P19)
Built from the "Main consumers" column of every other spec's published-events table (audit item 18); 86 events from 14 producers. All starting priorities, recipients and treatments are **Proposed**. "Cat." is the notification category (E = Essential, S = Service). "Alert" gives the type, starting priority and audience; "auto" says what resolves it, "manual" means only a person resolves it. Payloads are quoted as the producer publishes them; "needs ref" marks a reference M13 requires that the producer's spec does not state (NEW-M13-8, AC-35). Every event is consumed idempotently (M01 4.5.3). Events published for M15 only (`ReplacementCaseOpened`, `ClockDriftFlagged`) are not consumed.

| Event (producer; payload as published) | Notification to people (recipient, category) | Ops alert (type, priority, audience, resolution) |
|---|---|---|
| `RuleChanged` (M01) | none (Ops event) | Rule changed: Info; Ops, plus Finance if the rule is money-affecting |
| `HolidayChanged` (M01) | none | Calendar changed: Normal; Ops; manual. Text says dependent reservations are not adjusted automatically (G-37) |
| `JobRunFailed`, `JobRunLate` (M01) | none | Job failed or late: Urgent; Ops; manual (no success event, 7.5) |
| `UserRegistered`, `RoleChanged` (M02) | none (no recipient need; M14 and M15 act on them) | none |
| `RiderActivated` (M02) | Rider: activated (S) | none |
| `RiderStatusChanged` (M02) | Rider: paused, resumed or deactivated (E) | none (Ops made the change) |
| `RiderDocumentExpired` (M02) | Rider: document expired (E) | Rider document expired: Normal; Ops; manual |
| `PhoneChanged` (M02) | none. Security notices go through M02's own `OtpSender` port (M02-P6); M13 holds no old number | none |
| `DietPreferencesChanged` (M02, user ID only) | none (made by the customer; M06 consumes it) | none |
| `UserStatusChanged` (M02) | User: account suspended or reinstated (S) | none |
| `CookApproved` (M03: `cookId`, `userId`, `firstActivationDate`) | Cook: approved (S), addressed by `userId` | Closes the "Cook awaiting approval" alert for that cook (auto) |
| `CookSubmittedForApproval` (M03) | none (the cook submitted it) | Cook awaiting approval: Normal; Ops; auto on `CookApproved` for the cook, else manual |
| `CookStatusChanged` (M03: cook, old and new status, effective from, to) | Cook: status changed (E); needs user ref | none (Ops made the change) |
| `CookUnavailable` (M03: cook, report, business date) | Cook: report received (S); needs user ref | Cook cancelled today: Urgent; Ops; manual (M11 events do not close it) |
| `CookLeaveBooked` (M03: cook, leave, first and last date, notice overridden) | Cook: leave recorded (S); needs user ref | Cook leave on reserved dates: Normal; Ops; manual |
| `CookLeaveCancelled` (M03) | Cook: leave cancelled (S); needs user ref | none |
| `CookDocumentExpired` (M03) | Cook: document expired (E); needs user ref | Cook document expired: Normal; Ops; manual |
| `MenuPublished`, `PriceChanged` (M04) | none (a menu or price change is not a message to anyone) | none |
| `MenuMissing` (M04; needs cook ref and due date) | Cook: please publish the menu (E); needs user ref | Menu missing: High; Ops; subject (cook, date); auto on `MenuPublished` for that cook and date |
| `SlotsReserved`, `SlotsReleased` (M05: `subscriptionRef`, `cook`, `dates[]`, `kind` or `reason`) | none (customers are told by M06 and M07 events; no member reference here) | none |
| `CapacityLow` (M05: `cook`, `date`, `remainingNew`, `maximum`, `thresholdBps`) | none | Capacity risk: High; Ops; subject (cook, date); manual |
| `OrderGenerated` (M05: `orderRef`, `subscriptionRef`, `cook`, `serviceDate`, `state`, `orderSeq`, `flags[]`) | none (state is PendingHold or Reassigning: not yet a meal, M05 4.7.5) | none. Creates the watch record (4.6.3) |
| `OrderStateChanged` (M05: `orderRef`, `subscriptionRef`, `cook`, `serviceDate`, `fromState`, `toState`, `event`, `orderSeq`, `orderEventId`, `reasonCode?`, `occurredAt`, `receivedAt`) | Cook: prep summary ready, on the first change to Scheduled **per cook and `serviceDate`** (E; M13-P21, NEW-M13-10). Cook: order cancelled, when `toState` is Cancelled and `fromState` was Scheduled or Ready (E). No customer notice from this event: no member reference (NEW-M13-8) | none directly. Arms, updates and closes the watches by state and `orderSeq` (4.6.3); auto-resolves Late pickup and Late delivery (4.6.4) |
| `OrderGenerationFailed` (M05: `scope`, `date`, `runId`, `subscriptionRef?`, `reasonCode`) | none | Order generation failed: Urgent; Ops; manual |
| `OrderFlagged` (M05: `orderRef`, `flag` in MenuMissing or PickupPointMissing, `cook`, `serviceDate`) | none (the cook is told by `MenuMissing`; a missing pickup point is Ops work) | Order flagged: High; Ops; subject (order, flag); manual |
| `SubscriptionActivated` (M06: first-paid flag, activation date, member) | Customer: confirmation (S); Cook: new subscriber (S; needs cook ref) | none |
| `SubscriptionChanged` (M06) | Customer (S); old and new cook (S; need cook refs) | none |
| `MemberInvited` (M06) | none. The invitee has no account, so there is no recipient reference and a phone number may not travel in an event (NEW-M13-9) | none |
| `GroupCreated` (M06) | none (the creator just did it) | none |
| `GroupChanged` (M06: payer or address changed) | Members (S); old and new payer (S) (**assumes** G-30 default: payer hears only of payer changes); needs member refs | none |
| `MemberLeft` (M06: member, group, settlement record reference) | **Payer** and member (E) (**assumes** DEC-021, pending client validation); needs payer ref | none |
| `SettlementStatusChanged` (M06) | Payer and member: settlement status (S); needs refs | none |
| `RenewalWindowOpened` (M06) | Customer: renew now, slots open to others after the window (E) | none |
| `LowBalanceWarning` (M06: `member`, `shortfall`, `forDate`) | Member: top up before the cutoff (E) (DEC-052). Payer not told (G-30, NEW-M13-4) | none |
| `SubscriptionEnded` (M06) | Customer (S); Cook (S; needs cook ref) | none |
| `MealSkipped` (M07: outcome None, Absorbed, Charged) | Customer: confirmation with outcome (S); Cook (S); need refs | none |
| `PauseStarted`, `PauseEnded` (M07) | Customer: confirmation (S); Cook (S); need refs | none |
| `MealRedirected` (M07) | Customer: confirmation (S); Rider if changed after assignment (E); need refs | none |
| `LateRequestSubmitted` (M07; needs request ref, member, date, type) | Customer: request received, Ops will decide (S) | Late request awaiting Ops: High; Ops; manual (auto on `LateRequestDeclined` for the request) |
| `LateRequestDeclined` (M07) | Customer: declined, the meal is charged as usual (E) | Closes the late-request alert (auto) |
| `ChangeCancelled` (M07) | Customer: change cancelled (S) | none |
| `TaskCreated` (M08) | none (not a recipient event; the watch is fed by M05, 4.6.3) | none |
| `RouteAssigned` (M08; replaces the expected `RiderAssigned`; needs rider, route, date) | Rider: route assigned (E); previous rider told on reassignment (E; needs previous rider ref) | none |
| `RouteChanged` (M08; reason; needs rider, route) | Rider: route changed (E) | none |
| `PickedUp` (M08) | Customer: on the way (S); needs member ref | none (the watch closes from M05's `OrderStateChanged`) |
| `Delivered` (M08) | Customer: delivered (S); needs member ref | none (the watch closes from M05's `OrderStateChanged`) |
| `DeliveryFailed` (M08: reason code; needs member ref and fault party) | Customer: could not deliver (E). Wording is neutral; charge or no charge follows from `OrderCharged` or `HoldReleased` (**assumes** DEC-064, pending client validation) | Delivery failed: High; Ops; manual |
| `TaskLate` (M08) | **not consumed.** M13 detects lateness itself (M13-P20, 4.6.3). No notification | none. Ignored by design; counted for engineers |
| `RiderIssueReported` (M08) | none | Rider issue: High; Ops; manual |
| `RiderStale` (M08) | none | Rider not syncing: High; Ops; subject rider; manual |
| `SyncRejected`, `UnsyncedCommandsAged` (M08) | none | Sync problem: High; Ops; manual |
| `ChargeRequestFailed` (M08) | none | Charge request failed: High; Finance and Ops; manual |
| `FailedDeliveryUnreviewed` (M08) | none | Failed delivery unreviewed: High; Ops; manual |
| `BoxOverdue` (M08) | Customer: reminder (S) | Box overdue: Normal; Ops; manual |
| `BoxLost` (M08) | none | Box lost: High; Ops; manual |
| `PaymentReceived` (M09: `payer`, `amountPaise`, `allocated`) | Payer: receipt (S) | none |
| `PaymentFailed` (M09: `payer`, `reasonCode`) | Payer (E) | Failed payment: High; Finance and Ops; manual |
| `WalletCredited` (M09: `member`, `amountPaise`, `reason`, `payer?`) | Member: credit (S) **only** for COMPENSATION_CUSTOMER and REVERSAL. None for PAYMENT_ALLOCATED (`PaymentReceived` covers it) and REFERRAL_CREDIT (`ReferralRewarded` covers it) | none |
| `OrderCharged` (M09: `outcome`, `member`) | Member (E) only for FAILED_DELIVERY_CHARGED ("charged for the failed delivery"). None for DELIVERED (the delivered notice covers it) or LATE_SKIP_CHARGED (`MealSkipped` outcome Charged covers it) | none |
| `HoldFailed` (M09: `orderRef`, `member`, `shortfallPaise`, `forDate`) | Member: meal not scheduled, balance short, slot kept (E) (DEC-052) | Meals not scheduled for low balance: Info; Ops; one per `forDate`, occurrences counted; manual |
| `HoldReleased` (M09: `orderRef`, `member`, `amountPaise`, `reason`, `postingId`) | Member (E) for COOK_FAULT, DABBA_FAULT, RIDER_FAULT ("you were not charged", **assumes** DEC-064, pending client validation) and CANCELLED (amount returned). None for SICK_DAY and OPS_GRANT (`MealSkipped` covers it) or REPLACED (internal) | none |
| `RefundIssued` (M09: `kind`, `member?`, `payer`, `amountPaise`) | Payer (E) | none |
| `PayoutRunCompleted` (M09: `runId`, `weekEnding`, `status`, `totals`, `items[{cook, ..., status, payoutRef?}]`) | Each cook whose item status is Settled: payout and statement ready (S), dedupe per (cook, `runId`). None for Failed (`PayoutFailed` covers it), Held or Carried (Finance's decision; Finance may ask for a notice) | Payout run: Info; Finance, when `status` is Settled; **High; Finance** when PartiallyFailed; manual |
| `PayoutFailed` (M09: `runId`, `cook`, `netPaise`, `reasonCode`) | Cook: payout could not be completed (E); no bank detail in the text | Payout failed: High; Finance; subject (run, cook); manual |
| `ReconciliationMismatch` (M09) | none | Reconciliation mismatch: Urgent; Finance and Ops; manual |
| `ReplacementOffered` (M11; needs cook ref, deadline) | Cook: offer with deadline (E) | none |
| `ReplacementApprovalRequested` (M11; needs customer ref, case) | Customer: approval needed for a higher price (E) | none |
| `ReplacementAccepted` (M11) | Customer: new cook (E); Cook (S) | Closes the replacement-escalated alert for the case (auto) |
| `ReplacementUnresolved` (M11) | Customer: refund and compensation coming (E) | Replacement unresolved: Urgent; Ops; manual. Closes the escalated alert for the case |
| `ReplacementEscalated` (M11) | none | Replacement escalated: Urgent; Ops; subject case; auto on `ReplacementAccepted`, `ReplacementUnresolved` or `ReplacementCancelled` for the case |
| `ReplacementCancelled` (M11) | Cook: offer withdrawn, if an offer was open (S; needs cook ref) | Closes the escalated alert (auto) |
| `ComplaintRaised` (M12) | Customer: received (S) | Complaint raised: Normal; Ops. **Urgent if issue type Quality or safety**; manual |
| `ComplaintResolved`, `CompensationApproved` (M12) | Customer (S) | none |
| `ComplaintOverdue` (M12) | none | Complaint overdue: High; Ops; manual |
| `TrialStarted` (M14) | Customer (S) | none |
| `ReferralRewarded` (M14: referrer reference) | Referrer (S) | none |
| `RatingSubmitted` (M14) | none (feedback, not a message) | none |
| `EligibilityReviewRequested` (M14) | Customer: under review (S) | Eligibility review: Normal; Ops; manual |
| `ReferralRewardFailed` (M14) | none | Referral reward failed: Normal; Ops; manual |

Events M13 still needs that **no producer publishes**: an optional `JobRunSucceeded` (M01). The earlier needs "low-balance warning" (now M06 `LowBalanceWarning`), "meal not scheduled" (now M09 `HoldFailed`), "rider assigned" (now M08 `RouteAssigned`) and "per-cook payout reference" (now in M09 `PayoutRunCompleted.items`) are met by published events.

### 4.3 Notifications to people

4.3.1 **Template.** Key, category (E or S), audience role, bound event type(s), parameter list, channels allowed, **dedupe scope**: per event (default) or per recipient and business date (for the cook prep summary, M13-P21). Template text for each locale lives in the translation resources (M13-P9). Adding a template needs a release.
4.3.2 **Provider registration.** For SMS and WhatsApp, M13 holds per (template, channel, locale) the provider's template ID and approval state (Pending, Approved, Rejected). A channel with no Approved registration for the template is unusable for it, and the next channel in the plan is tried. If only the Hindi registration is missing, the English one may be used and the fallback is logged (M13-P10). Registration lead times: R-08 (WhatsApp), R-11 (SMS).
4.3.3 **Channel plan** (rule `notify.channel_plan`, 4.7): per category and audience role, an ordered list of channels. Starting positions for the client: Essential: WhatsApp, then SMS, then web push; Service: web push, then WhatsApp. Web push is a convenience channel because many customers will not install or allow it (technology-stack 3.4); SMS and WhatsApp carry what matters. If WhatsApp approval is late the launch continues with SMS and web push (technology-stack 6.3).
4.3.4 **Preferences and consent.** Each user may switch a channel on or off (not all channels for Essential, M13-P12). WhatsApp and SMS need recorded consent (state, source, time) before the first message; web push needs a subscription registered from the user's device. Regulatory detail is to be verified (NEW-M13-2). Roles Cook and Rider are given channels by Ops at onboarding with their consent recorded by Ops (NEW-M13-2).
4.3.5 **Language (M13-P10, G-34).** Locale from `ResolveRecipient`; if the user has none, English. A fallback is logged. All fixed text exists in English and Hindi (M01-P7). Cook-written text (dish name) is passed as data and never translated.
4.3.6 **Groups and payers (G-30, M13-P4).** A member receives notices about their own meals, skips and deliveries. The payer, when different from the member, receives only payment notices and the member-left notice (**assumes** DEC-021, pending client validation). What else a payer may see is open (G-30); the default is that they receive nothing else.
4.3.7 **Contents.** No OTP, bank or card detail, full address or other person's phone number. Order and cook names are avoided where the event does not carry them; "your cook" style text is used (M13-P4, M13-P11).
4.3.8 **No duplicates.** The send key is (event ID, template key, recipient) or, for per-day templates, (template key, recipient, business date). A repeated event or retry sends once (M01 `Idempotency`, scope `notify`).
4.3.9 **Stale status (M13-P15).** M13 keeps, per order, the last seen state and `orderSeq` from M05 `OrderStateChanged` and the last notified milestone. A customer status notification (from M08 `PickedUp`, `Delivered`, `DeliveryFailed`) for a milestone earlier than the order's recorded state is dropped, and an `OrderStateChanged` with a lower or equal `orderSeq` is ignored.
4.3.10 **Quiet hours** and rate limits to people are not defined (NEW-M13-3); none are applied at launch except provider throttling (4.4.5).

### 4.4 Delivery log, retry and fallback
4.4.1 Each notification has a record per recipient: template, category, locale, event reference, state, and one **attempt** per channel try (channel, provider message ID, state Queued, Sent, Delivered, Failed, error code, times). Phone numbers and full text are not stored (M13-P11).
4.4.2 **Retry:** a failed attempt is retried on the same channel with back-off up to a technical limit (M01-P8; counts and delays are deployment settings, not rules).
4.4.3 **Fallback:** when a channel is unusable (no consent, no subscription, no approved registration, provider rejects, retries exhausted), the next channel in the plan is tried. For Essential notifications a missing delivery receipt within a technical wait also triggers the next channel where the channel gives receipts.
4.4.4 **Undeliverable:** when all channels fail, the notification is Undeliverable, `NotificationUndeliverable` is published and, for Essential notifications to a cook or rider, a High alert "notification undeliverable" is raised for Ops (manual resolve).
4.4.5 **Provider limits:** sending is throttled to provider limits; a burst (for example 2,000 cutoff reminders) is queued, not dropped.
4.4.6 **Receipts:** provider delivery reports arrive at signed, idempotent webhook endpoints owned by M13 (architecture 10). An unsigned or repeated receipt changes nothing.
4.4.7 A provider outage never blocks event consumption or business modules: sending degrades; the event is already committed in its producer.
4.4.8 The log is readable by Ops (to answer "did the customer get it"); retention is configurable (G-27).

### 4.5 Time-based notifications
4.5.1 **Cutoff reminder** ([BKL] N-02, **assumes** DEC-025). A job on each working day, at the time in rule `notify.cutoff_reminder_time` (IST), takes the next working day D (`CalendarService`), asks M05 `ListUpcomingMealRecipients(D, page)` (all pages) and sends the "cutoff reminder" template (Essential) to each member. It is idempotent per (member, D) (M01 4.5.11). The list is the members with a Firm live reservation and no mark; it is not filtered by balance, so a member also warned by `LowBalanceWarning` may get both notices (different templates).
4.5.2 **Risk.** The reminder time is independent of the cutoff rule `skip.cutoff` (M07). If Ops moves the cutoff and not the reminder, the reminder may arrive after the cutoff. The job reads `skip.cutoff` only to publish an Ops alert (Normal, "reminder time is not before the cutoff") when it detects this; it never changes either rule. Cutoff computation is M07's (7.5).
4.5.3 The low-balance warning (DEC-052) is published by **M06** as `LowBalanceWarning(member, shortfall, forDate)` (M06 4.6.3), not by M09. M13 only delivers it. If M06's job finds the member still short at generation, M09 `HoldFailed` triggers the "meal not scheduled" notice (4.2).

### 4.6 Ops alerts

#### 4.6.1 Lifecycle (M13-P7)
States: **Open**, **Acknowledged** (by a user, with time and optional note), **Resolved** (by a user with a note, or automatically when a closing event or condition arrives). Priority: **Urgent, High, Normal, Info**. Info items are shown in a feed and need no acknowledgement and have no escalation.
4.6.2 **Alert types and dedupe.** Types are the "Ops alert" column of 4.2 plus those below. One open alert exists per (type, subject), where the subject is the entity in the event (order, cook, job name and business date, payment, case). A repeat trigger on an open alert increments its occurrence count and last-seen time; after Resolved a new trigger creates a new alert. An alert holds references and facts, never copies of other modules' data, so the console deep-links to the owning module's screen.
4.6.3 **Watches (M13-P6, M13-P20).** M13 alone owns lateness alerting (O10, X-27, audit item 20). It keeps, per order, a watch with the milestones Pickup and Delivery, fed **only** by M05 `OrderStateChanged` (and `OrderGenerated` to create the record). M13 does **not** depend on M08's `TaskLate`: it neither subscribes for any effect nor needs M08's `m08.lateness-check` job, and behaves identically if M08 keeps, limits or removes `TaskLate` (**Proposed, M13-P20**). Per order, the latest event wins by `orderSeq`: an event whose `orderSeq` is not greater than the stored one changes nothing (M05 6.2 item 10).
- **Armed** while the order's state is Scheduled, Ready, PickedUp or OutForDelivery. Pickup is open in Scheduled and Ready; Delivery is open in Scheduled, Ready, PickedUp and OutForDelivery.
- **Disarmed** (watch closed, alert auto-resolved) in Delivered, Failed, Cancelled, Skipped and NotScheduled. PendingHold and Reassigning do not arm it; a return to Scheduled after Reassigning re-arms it (a reassignment reopens the watch).
- At each check interval (M13-P18): **Late pickup** (Urgent, Ops) if now (`Clock`) is later than the end of rule `pickup.window` on `serviceDate` and Pickup is open; **Late delivery** (Urgent, Ops) if now is later than rule `delivery.deadline` on `serviceDate` and Delivery is open.
- If a rule is NotSet that watch does not run and an Ops alert (High, "watch disabled: rule not set") is raised once per business date and rule; the launch-readiness report lists the rule (M01 5.10).
- `pickup.window` and `delivery.deadline` are listed in M01 as M05/M08 and owned by M08 (M08 7.2, M05 4.x); values are Pending (G-26, G-29). M08 publishes no per-task pickup time, so the rule applies to every order.
- Subject of an alert is the order reference, so one open alert exists per (type, order).
4.6.4 **Auto-resolution.** Late pickup resolves on `OrderStateChanged` to PickedUp or any later or terminal state; Late delivery on Delivered, Failed, Cancelled or Skipped; others are manual unless the table in 4.2 says otherwise. An auto-resolution is recorded with the event that caused it.
4.6.5 **Audience.** Each type has audience roles (Ops, Finance, or both). Users see only alerts for their role. Acknowledge by any one audience user acknowledges for all.
4.6.6 **Notification of Ops.** A new Open alert appears in the inbox and is sent as web push to the audience users who have a subscription. Urgent and High alerts follow the escalation steps below if not acknowledged.
4.6.7 **Escalation.** The rule `alert.escalation_steps` (4.7) lists, per priority, ordered steps: after how many minutes unacknowledged, and the action: re-send in console and push, message the audience role on a channel (SMS or WhatsApp), or message the **escalation contacts** (M13-P16) on a channel. The escalation contacts are Ops users designated in M13 by Ops (audited). Manual `Escalate` by a user runs the next step immediately, with a note. Each step writes an entry in the alert's history and publishes `AlertEscalated`. Escalation stops at Acknowledged or Resolved. Who is on duty, and hours outside which nobody watches, are open (NEW-M13-1, G-15).
4.6.8 **Alert history.** Every state change, acknowledgement, escalation, resolution (with user and time) is an append-only entry. This answers "who knew and when".
4.6.9 **Noise control.** The inbox can group by type and filter by priority, status, age and audience (M15 renders; M13 provides filters and counts). No automatic suppression at launch; the type settings (4.7) can set a type to Info or disable it.

### 4.7 Rules owned by M13 (read only through `ConfigService`)
Each key is added to the M01 catalogue on approval. All values Pending (G-15, Q19, R-08, R-11). A caller that reads NotSet refuses the action (M01-P3): a NotSet channel plan means no notification is sent and the failure is visible; a NotSet alert type setting means the alert is raised as High (a deliberate, documented exception so that nothing is silently lost, recorded in the alert) and the launch-readiness report lists the rule.

| Key | Type | Initial value | Value status | Launch-critical | Source |
|---|---|---|---|---|---|
| `alert.type_settings` | table: alert type to priority, audience roles, enabled | none | Pending (4.2 gives starting positions) | yes | G-15, Q19 |
| `alert.escalation_steps` | table: priority to ordered steps (minutes unacknowledged, action, channel) | none | Pending | yes | G-15, Q19 |
| `notify.channel_plan` | table: category and audience role to ordered channels | none | Pending (4.3.3 gives starting positions) | yes | DEC-042, INT-03 |
| `notify.cutoff_reminder_time` | time of day (IST) | none | Pending | yes | M13-P17, DEC-025 |

Editor role: **assumes** Ops edits every rule, no approval step, pending client validation (DEC-047, G-16, Q20).

### 4.8 Privacy, audit, events
4.8.1 No personal data in events M13 publishes (references only). Logs and audit hold no phone numbers or message text (NFR-04, AC-22).
4.8.2 Alert history and the notification log are M13's own append-only records. Changes to M13's rules are audited by M01. Edits to the escalation-contact list use `AuditService` (category **override**).
4.8.3 **Events published (M13-P14):** `AlertRaised`, `AlertAcknowledged`, `AlertEscalated`, `AlertResolved`, `NotificationUndeliverable`. Payloads: alert or notification ID, type, priority, subject reference, role audience. Consumers: M15 (dashboard counts, live view).

## 5. Workflows

### 5.1 Event to customer notification (happy path)
1. An event is delivered (at least once). M01 drops a repeat.
2. M13 finds templates bound to the event, resolves the recipient from the payload reference, then `ResolveRecipient` (locale, phone).
3. It checks consent and preferences, picks the first usable channel from the plan, renders the template in the locale, sends.
4. It writes the attempt; a provider receipt later updates the state.

| Exception | Result |
|---|---|
| Payload lacks the recipient reference | Counted "unaddressable"; nothing sent |
| `ResolveRecipient` fails | The event handler fails and is retried by M01 (4.5.4); after the limit the event parks and engineers are alerted |
| User inactive or deleted | Skipped, logged |
| No usable channel | Undeliverable (4.4.4) |
| Repeat event | One notification (4.3.8) |
| Stale milestone | Dropped (4.3.9) |
| Template missing Hindi text | Cannot happen: the build fails (M01-P7) |

### 5.2 Event to Ops alert
Event arrives, the type setting is read, an Open alert is created or its count incremented, `AlertRaised` is published, web push goes to the audience. Escalation timers start (Urgent and High).

### 5.3 Ops handles an alert
Inbox lists Open alerts by priority and age. Ops opens one, follows the deep link to the owning module's screen, acknowledges (with a note), later resolves (or the closing event resolves it). Manual `Escalate` is available at any time before Resolved.

### 5.4 Escalation
A check finds an Open Urgent alert unacknowledged past the step time; it sends the step's action, writes history, publishes `AlertEscalated`. The next step waits for its own time. Acknowledge or Resolve stops it.

### 5.5 Watch for lateness
`OrderStateChanged` to Scheduled arms the Pickup and Delivery milestones. A change to PickedUp closes the first. At each interval an overdue milestone raises Late pickup or Late delivery; a later `OrderStateChanged` to Delivered or Failed resolves Late delivery automatically. `TaskLate` plays no part (M13-P20).

### 5.6 Cutoff reminder job
At the configured time on a working day the job reads recipients from M05, sends the reminder to each, records a run in M01's job history. A failed or late run publishes `JobRunFailed` or `JobRunLate` (M01).

### 5.7 Provider receipt
A signed webhook arrives; the signature and the message ID are checked; the attempt state changes; a repeated receipt changes nothing.

### 5.8 Registering a channel
A customer allows web push or confirms WhatsApp or SMS consent in the app; M13 stores the subscription or consent. For a cook or rider Ops records consent at onboarding.

### 5.9 Ops edits alert settings
Through the M01 Rules screen (the keys in 4.7). Effective from a future date (M01-P1). Open alerts keep the priority they were raised with.

## 6. Data entities and key constraints

### 6.1 Entities owned by M13
Conceptual, not table definitions.

| Entity | Key fields | Constraints |
|---|---|---|
| Template | key, category, audience role, bound event types, parameters, channels allowed, dedupe scope | Defined in code; text in translation resources |
| TemplateRegistration | template key, channel, locale, provider template ID, approval state | Unique (template, channel, locale) |
| ChannelPreference | user ref, channel, enabled | One per user and channel |
| ChannelConsent | user ref, channel, state, source, time | Append-only history |
| PushSubscription | user ref, device reference, endpoint reference, state | Endpoint secrets stored per T17 handling |
| Notification | ID, template, category, recipient ref, locale, event reference, send key, state, created at | Unique send key |
| DeliveryAttempt | notification, channel, provider message ID, state, error code, times, attempt number | Append-only |
| OrderMilestoneWatch | order ref, `serviceDate`, cook ref, last seen state, last seen `orderSeq`, pickup state, delivery state, last notified milestone, updated at | One per order; `orderSeq` only moves forward |
| Alert | ID, type, subject ref, priority, audience roles, state, occurrences, first and last seen, escalation level | Unique (type, subject) among non-Resolved |
| AlertHistory | alert, kind (raised, count, acknowledged, escalated, resolved), user or event reference, note, time | Append-only |
| EscalationContact | user ref, added by, at | Edits audited |

### 6.2 Invariants the database must enforce
1. One non-Resolved alert per (type, subject).
2. A send key is unique (no duplicate notification).
3. Alert history and delivery attempts are insert-only for the application role.
4. One watch per order.

### 6.3 Events published
| Event | When | Main consumers | Note |
|---|---|---|---|
| `AlertRaised`, `AlertAcknowledged`, `AlertEscalated`, `AlertResolved` | Alert lifecycle | M15 | **New**, Proposed (M13-P14). Not in module-breakdown section 5 |
| `NotificationUndeliverable` | All channels failed | M15 | **New**, Proposed |

## 7. Interfaces

### 7.1 Provided
| Interface | Operations | Called by |
|---|---|---|
| Alerts (module-breakdown 3: `Acknowledge`, `Escalate`) | `ListAlerts(filters)`, `GetAlert`, `CountAlerts`, `Acknowledge`, `Resolve`, `Escalate`, `ListEscalationContacts`, `SetEscalationContacts` | Alert inbox in the admin shell (hosted by M15), through the API |
| Preferences | `RegisterPushSubscription`, `RemovePushSubscription`, `GetMyChannelPreferences`, `SetMyChannelPreferences`, `RecordConsent` | Customer, Cook, Rider apps; Ops for cook and rider consent |
| Notification log | `GetNotificationLog(filters)` | Ops screens |
| Template registration | `ListTemplateRegistrations`, `SetTemplateRegistration` | Ops and engineers |
| Webhooks | provider delivery receipts (signed, idempotent) | Providers |
| `Notify`, `RaiseAlert` | **internal** to M13 (M13-P2) | Event consumers and jobs inside M13 only |

### 7.2 Called by M13
No business module is **called**. Read queries only (M13-P3, DEC-062: **assumes** this, pending client validation): M02 `ResolveRecipient` (and batch `ResolveRecipients`), M02 `ListUsersByRole(role, status, paging)` and M05 `ListUpcomingMealRecipients(businessDate, page)`. M13 calls no M08, M09 or M11 operation, and reads no order, hold or payout data: it works from their events. M01 services as in M01 7.1: `ConfigService`, `CalendarService`, `Clock`, `AuditService`, `EventPublisher` (subscription and publishing), `Idempotency`, `Jobs`, `Translations`, auth ports, health and metrics hook.

### 7.3 Screens
The alert inbox (list, filters, detail, acknowledge, resolve, escalate; priority badge) is a screen **hosted by M15** and backed by 7.1. M13 owns: notification log screen, channel preference screens (in each app), template registration screen, escalation-contact screen. English and Hindi. Layouts belong to a later plan.

### 7.4 External adapters (ports owned by M13)
Web push (T17: open Web Push protocol), SMS (T15 provider class), WhatsApp business API (T16). All Proposed; no provider is selected. Each has: send, receive delivery receipt, error classification. Fakes exist for tests. Failure handling per architecture 10 (per-channel retry, configurable fallback order, delivery log).

### 7.5 Interfaces and events of other modules, as the producers publish them
Checked on 2026-12-17 against the other specs as written. "Needs" means a field M13 requires that the producer's spec does not state (NEW-M13-8).

| Module | Used by M13 | State | Detail |
|---|---|---|---|
| M02 | `ResolveRecipient(user)` returns `exists`, `accountStatus`, `locale`, `verifiedPhone`, `roles[{role, status}]`; error `UnknownUser`. `ResolveRecipients(users[])` batch (error `BatchTooLarge`) | M02-P19, DEC-062 (FDE-Default: assumes this, pending client validation) | Read only. Locale per user is M02's (M01 4.7.2) |
| M02 | `ListUsersByRole(role, status = Active, paging)` returns a page of `{user, locale}`; refuses Customer (`RoleNotListable`) | Same | Audience and escalation. Cutoff reminders never use it (Customers are not listable) |
| M05 | `ListUpcomingMealRecipients(businessDate, page)` returns member and subscription references with a Firm live reservation and no mark | M05-P28, DEC-062 | Read only. It does not exclude NotScheduled orders; see 4.5.1 |
| M05 | `OrderStateChanged`: `orderRef`, `subscriptionRef`, `cook`, `serviceDate`, `fromState`, `toState`, `event`, `orderSeq`, `orderEventId`, `reasonCode?`, `occurredAt`, `receivedAt`. States: PendingHold, Scheduled, NotScheduled, Skipped, Reassigning, Ready, PickedUp, OutForDelivery (optional, not sent at launch), Delivered, Failed, Cancelled. `orderSeq` rises by one per order event (M05 6.2 item 10) | Published (M05 6.3) | A contract test pins M13's mapping to this list. No member reference (NEW-M13-8) |
| M05 | `OrderGenerated` (`orderRef`, `subscriptionRef`, `cook`, `serviceDate`, `state`, `orderSeq`, `flags[]`); `CapacityLow` (`cook`, `date`, `remainingNew`, `maximum`, `thresholdBps`); `OrderGenerationFailed` (`scope`, `date`, `runId`, `subscriptionRef?`, `reasonCode`); `OrderFlagged` (`orderRef`, `flag`, `cook`, `serviceDate`); `SlotsReserved`, `SlotsReleased` | Published | M05 publishes no `OutForDelivery`, `RiderAssigned` or `LowBalanceWarning` event |
| M06 | `LowBalanceWarning(member, shortfall, forDate)`, once per member and date, before the cutoff (M06 4.6.3) | Published by **M06**, Proposed | M13 decides channel and wording. Payer is not told (G-30) |
| M06 | `MemberLeft` (member, group, settlement record reference); `SubscriptionActivated` (first-paid or trial flag, activation date, member); `RenewalWindowOpened`, `SettlementStatusChanged`, `GroupChanged`, `MemberInvited`, `SubscriptionChanged`, `SubscriptionEnded`, `GroupCreated` | Published | Needs: payer reference in `MemberLeft`; cook reference in `SubscriptionActivated` and `SubscriptionChanged`; payload of the others (NEW-M13-8) |
| M07 | `MealSkipped` (outcome None, Absorbed or Charged), `PauseStarted`, `PauseEnded`, `MealRedirected`, `LateRequestSubmitted`, `LateRequestDeclined`, `ChangeCancelled` | Published (the last three Proposed) | Needs: member reference, request reference, date, request type |
| M07 | Cutoff instant for a date (rule `skip.cutoff`) | Rule | M13 only warns when the reminder is late (4.5.2) |
| M08 | `RouteAssigned`, `RouteChanged` (M08 4.3.3) replace the expected `RiderAssigned` | Published, Proposed | Needs: rider reference, route reference, date; previous rider on reassignment |
| M08 | `PickedUp`, `Delivered`, `DeliveryFailed` (reason code), `RiderIssueReported`, `SyncRejected`, `UnsyncedCommandsAged`, `BoxOverdue`, `BoxLost`, `RiderStale`, `ChargeRequestFailed`, `FailedDeliveryUnreviewed`, `TaskCreated` | Published | Needs: member reference, order reference, fault party on the customer-facing three |
| M08 | `TaskLate` | Published, Proposed | **Not consumed** (M13-P20, audit item 20, O10, X-27) |
| M09 | `HoldFailed` (`orderRef`, `member`, `shortfallPaise`, `forDate`); `HoldReleased` (`orderRef`, `member`, `amountPaise`, `reason` in SICK_DAY, OPS_GRANT, DABBA_FAULT, RIDER_FAULT, COOK_FAULT, CANCELLED, REPLACED, `postingId`); `PayoutFailed` (`runId`, `cook`, `netPaise`, `reasonCode`) | Published, Proposed | Replaces the old "meal not scheduled" need. Amounts may appear in message text; bank or card detail never (M13-P11) |
| M09 | `PaymentReceived` (`payer`, `amountPaise`, `allocated`); `PaymentFailed` (`payer`, `reasonCode`); `WalletCredited` (`member`, `amountPaise`, `reason`, `payer?`); `OrderCharged` (`orderRef`, `member`, `cook`, `amountPaise`, `outcome`); `RefundIssued` (`kind`, `member?`, `payer`, `amountPaise`); `ReconciliationMismatch` | Published | |
| M09 | `PayoutRunCompleted` (`runId`, `weekEnding`, `status`, `totals`, `items[{cook, grossPaise, commissionPaise, netPaise, status, payoutRef?}]`) | Published (M09-P26) | The per-cook list M13 needed is present. No further need |
| M03 | `CookApproved` (`cookId`, `userId`, `firstActivationDate`), `CookStatusChanged`, `CookUnavailable` (cook, report, date), `CookLeaveBooked`, `CookLeaveCancelled`, `CookSubmittedForApproval`, `CookDocumentExpired` | Published | The cook's user reference is needed for addressing: `CookApproved` has `userId`; the others carry the cook ID only (NEW-M13-8) |
| M04 | `MenuPublished`, `PriceChanged`, `MenuMissing` | Published | Needs: cook reference and date in `MenuMissing` |
| M11 | `ReplacementOffered`, `ReplacementApprovalRequested`, `ReplacementAccepted`, `ReplacementUnresolved`, `ReplacementEscalated`, `ReplacementCancelled` | Published | Needs: cook reference and response deadline in `ReplacementOffered`; customer reference in `ReplacementApprovalRequested`; case reference in all |
| M12, M14 | `ComplaintRaised` (issue type), `ComplaintResolved`, `CompensationApproved`, `ComplaintOverdue`; `TrialStarted`, `ReferralRewarded` (referrer reference), `RatingSubmitted`, `EligibilityReviewRequested`, `ReferralRewardFailed` | Published | Needs: customer reference and issue type in M12 events |
| M01 | `RuleChanged` (rule key, owning module, money-affecting flag, effective date, version ID), `HolidayChanged`, `JobRunFailed`, `JobRunLate`; optional `JobRunSucceeded` | `JobRunSucceeded` **not published** | Without it job alerts are manual |
| All producers | Role-tagged user references and producer-owned facts in every event that reaches a person (4.1.4, M13-P4) | Not yet stated by most producers | NEW-M13-8 |
| M15 | Reads alerts and consumes M13's events | n/a | Inbox calls 7.1 |

## 8. Non-functional requirements
Targets are **Proposed** (no client number). Sizing: **assumes** 50 cooks and 2,000 subscribers, pending client validation (DEC-001): about 2,000 customer notifications at the cutoff reminder in a short burst, and a few thousand status messages across the delivery window.

| Attribute | Target (Proposed) | Requirement |
|---|---|---|
| Event to inbox | 95th percentile under 60 seconds from commit of the producer's event for event-driven alerts | FR-29, S6 |
| Watch alerts | Raised within one check interval (Proposed 5 minutes) of the deadline | S6 |
| Event to provider | Notification handed to the provider within 60 seconds at 95th percentile outside bursts | FR-33 |
| No duplicates | 100 deliveries of one event send one message per recipient | AC-04 |
| No loss | An event consumed once leads to a notification, an Undeliverable record, or a logged reason | OR-01 |
| Escalation timing | A step fires within one check interval of its time | G-15 |
| Burst | 2,000 messages queued and throttled without loss | 4.4.5 |
| Privacy | No phone number, full text or OTP in logs, audit or events | NFR-04 |
| Language | All fixed text in English and Hindi | NFR-07 |
| Isolation | A provider outage does not stop event consumption by other subscribers or any business operation | A7 (architecture) |
| Constraint | React, NestJS, PostgreSQL, modular monolith (**assumes** DEC-002, 003, pending client validation) | NFR-09 |

## 9. Open gaps

| ID | Gap | Effect on this spec |
|---|---|---|
| G-15 | Alert owner, priority, escalation (Q19) | M13 is the owner (M13-P1); priorities and steps are rules with Pending values (4.7) |
| G-34 | Language of notifications and cook content (Q32) | Recipient locale assumed (M13-P10) |
| R-08 | WhatsApp approval lead time | Registration data (4.3.2); SMS plus web push fallback |
| R-11 | SMS registration lead time | Same; shared with M02 login |
| G-26, G-29 | Pickup window, delivery deadline, daily timeline | Late watches depend on rules with Pending values |
| G-30 | What a payer may see | Payer gets payment and exit notices only (4.3.6) |
| G-27 | Retention of logs and personal data | Log retention configurable |
| G-37 | Holiday change after reservation | `HolidayChanged` alert only informs Ops |
| X-10 | [BKL] estimates low | N-01..N-03 plus M-03 are 33 draft hours for a wider scope |
| O10 | Alert engine ownership | Proposed resolution M13-P1 |
| **NEW-M13-1** | Who is on duty, hours of operation, who is the escalation contact, what happens when nobody is watching | Assumed: escalation steps and contacts as rules and data; no schedule. Client (extends Q19) |
| **NEW-M13-2** | Consent and regulatory rules for SMS and WhatsApp (template registration, opt-in, time-of-day limits), and who records consent for cooks and riders | To verify; assumed consent recorded in M13. Client and provider |
| **NEW-M13-3** | Quiet hours and message frequency limits | None applied. Client |
| **NEW-M13-4** | Whether a payer or other member should be told about a group member's skips, balance or deliveries | Assumed: no (G-30). Client |
| **NEW-M13-5** | Conflict: module-breakdown 3 (M02 "SMS adapter through M13 or a port") versus DEC-050 and breakdown 1.1 (M13 never called by business modules) | Resolved by M13-P13 on approval. FDE |
| **NEW-M13-6** | M13 reads M02 and M05 (M13-P3) although the instruction says M13 never calls business modules | Ruled: reads only, DEC-062 (FDE-Default: assumes this, pending client validation) |
| **NEW-M13-7** | Cutoff reminder time can drift from the cutoff rule (4.5.2) | Alert plus launch checklist. FDE |
| **NEW-M13-8** | Producers' payloads do not carry the recipient references M13 needs (M13-P4): `OrderStateChanged` has `subscriptionRef` and `cook` but no member; `PickedUp`, `Delivered`, `DeliveryFailed`, `RouteAssigned`, `RouteChanged`, `MemberLeft` (payer), `SubscriptionActivated` (cook), `GroupChanged`, `SettlementStatusChanged`, `ReplacementOffered`, `ReplacementApprovalRequested`, `ReplacementEscalated`, `ReplacementCancelled`, `LateRequestSubmitted`, `LateRequestDeclined`, `MenuMissing`, `ComplaintRaised`, `ComplaintOverdue`, `ComplaintResolved`, `CompensationApproved` have payloads not stated in the producer spec (4.2 column 1 lists what M13 needs). Until the producers publish them, those rows send no notification and count "unaddressable" (AC-35). Producers (Proposed) | Customer notices on order milestones and several alerts depend on it. FDE to route to producers |
| **NEW-M13-9** | `MemberInvited` is addressed to a phone number with no account, so M13 has no user reference to resolve. No invite message is sent by M13 (phone numbers must not travel in events, NFR-04) | Inviter shares the invitation in the app; client to say whether an SMS invitation is wanted (would need M06 and M02 changes) |
| **NEW-M13-10** | No event says "cook prep summary ready". M13-P21 uses the first `OrderStateChanged` to Scheduled per cook and `serviceDate`; the summary may then be incomplete when read. Rule `cook.prep_summary_time` (M05/M08, DEC-057) would be the right trigger | Proposed; FDE to rule whether M13 runs a time-based job on that rule instead |
| **NEW-M13-11** | M08 still lists `TaskLate` (M08 4.12, `m08.lateness-check`). M13 ignores it (M13-P20). If M08 keeps it, two components compute lateness from the same rules; if M08 removes it, nothing here changes | Coordinator to confirm M08 limits or removes `TaskLate` (X-27, O10) |
| R-new | If the alert time rules are never set, `alert.type_settings` NotSet raises everything as High: noise | Launch-readiness report blocks go-live |

## 10. Acceptance criteria

Each is testable. "Fixed clock" means the test supplies `Clock`. Tests run against a real PostgreSQL. Channel adapters, M02 and M05 reads are replaced by fakes honouring 7.4 and 7.5. Values are test data, not proposals.

| ID | Criterion | Covers |
|---|---|---|
| AC-01 | For every event name in module-breakdown section 5 plus every event in 4.2 (including M01's `HolidayChanged`, `JobRunFailed`, `JobRunLate`), a test publishes the event with the producer's published payload and verifies the mapped outputs exist (or that none is expected, and that the reason code or counter is recorded) | 4.2 |
| AC-02 | A customer event with a member reference produces one notification in the member's locale (English and Hindi cases), on the first channel of the plan | 4.3, 5.1 |
| AC-03 | Hindi text is present for every template; a template added without Hindi fails the build; a recipient with no locale gets English and a logged fallback | 4.3.5, M01-P7 |
| AC-04 | The same event delivered 100 times (and concurrently) sends one notification per recipient and raises one alert | 4.3.8, 6.2, M01 AC-16 |
| AC-05 | The cook prep-summary notification is sent once per cook per business date although 40 `OrderStateChanged` events to Scheduled arrive for that cook and `serviceDate`; an `OrderGenerated` alone sends nothing to the cook | 4.2, 4.3.1, M13-P21 |
| AC-06 | A failed send is retried to the technical limit, then falls back to the next channel in the plan; when all fail the notification is Undeliverable, `NotificationUndeliverable` is published, and an Essential cook notification raises a High alert | 4.4 |
| AC-07 | A channel with no consent, no subscription, or no Approved registration is skipped; with only the Hindi registration missing the English template is used and logged | 4.3.2, 4.3.4 |
| AC-08 | A provider receipt with a bad signature changes nothing; a repeated valid receipt changes nothing; a valid one updates the attempt | 4.4.6 |
| AC-09 | A stale status ("on the way" after the order is recorded Delivered, by `orderSeq` and state) is dropped | 4.3.9 |
| AC-10 | **Success criterion S6.** A seeded cook cancellation (`CookUnavailable`) creates an Urgent Ops alert visible in the inbox read within the Proposed time | 4.6, S6 |
| AC-11 | With `pickup.window` set and an order whose last `OrderStateChanged` is Scheduled or Ready at one minute after the window end on its `serviceDate`, a Late pickup alert exists at the next check; after `OrderStateChanged` to PickedUp it is Resolved with the causing event recorded. No `TaskLate` event is involved | 4.6.3, 4.6.4, M13-P20 |
| AC-12 | With `delivery.deadline` set, an order still in Scheduled, Ready, PickedUp or OutForDelivery after it raises Late delivery; `OrderStateChanged` to Delivered or Failed resolves it automatically; `DeliveryFailed` raises the delivery-failed alert. No `TaskLate` event is involved | 4.6.3, M13-P20 |
| AC-13 | `CapacityLow` and `PaymentFailed` events raise the alerts with the audiences in 4.2 (Finance and Ops for payment); `CapacityLow` raises one alert per (cook, date) | S6, 4.2 |
| AC-14 | If `pickup.window` (or `delivery.deadline`) is NotSet the corresponding watch does not run and one High "watch disabled" alert is raised per business date and rule | 4.6.3 |
| AC-15 | One open alert per (type, subject): a second trigger increments the count and does not duplicate; after Resolved a new trigger creates a new alert | 4.6.2, 6.2 |
| AC-16 | Acknowledge by one audience user stops escalation for all; a user outside the audience cannot list or acknowledge the alert | 4.6.5, 4.6.7 |
| AC-17 | An Urgent alert unacknowledged past step 1 time triggers the step action once; past step 2 triggers step 2; Acknowledge stops further steps; manual Escalate runs the next step at once; each writes history and publishes `AlertEscalated` | 4.6.7 |
| AC-18 | Alert history and delivery attempts cannot be updated or deleted by the application role | 6.2 |
| AC-19 | With `alert.type_settings` NotSet for a type, the alert is raised as High and says so; the launch-readiness report lists the rule | 4.7 |
| AC-20 | Cutoff reminder: with fixed clock, working day, rule set, fake M05 returning 3 members, 3 reminders are sent once; re-running the job for the same business date sends none; a failed run publishes `JobRunFailed` | 4.5.1 |
| AC-21 | Reminder time later than the cutoff raises the Normal alert in 4.5.2 and changes no rule | 4.5.2 |
| AC-22 | A scan of logs, audit, events and the notification log after a run with sentinel values finds no phone number, OTP, full message text or full address | 4.8.1, M13-P11 |
| AC-23 | A static boundary check finds no business-module call from M13, only the three read queries in 7.2, and no business module importing M13; M13 does not read the system clock directly or any rule except through `ConfigService` | DEC-050, M01 AC-22 |
| AC-24 | A payer who is not the member receives the payment and member-left notices and no skip or delivery notice | 4.3.6 |
| AC-25 | An Essential notification cannot be left with all channels switched off | M13-P12 |
| AC-26 | A burst of 2,000 queued notifications under a throttled fake provider is delivered in full, none dropped | 4.4.5 |
| AC-27 | The provider outage test: with all fake providers failing, event consumption by another subscriber and the producer's operation are unaffected | 4.4.7 |
| AC-28 | `AlertRaised`, `AlertAcknowledged`, `AlertEscalated`, `AlertResolved` exist if and only if the change committed and carry references only | 6.3, M01 AC-16 |
| AC-29 | **Catalogue completeness (audit item 18).** A test lists the event names in every producer spec's published-events table whose consumers include M13 (loaded from a fixture mirroring those tables) and asserts each has a row in 4.2 and a handler or an explicit "none" entry; an event name in the fixture with no row fails the build | 4.2, M13-P19 |
| AC-30 | **Producer names (audit item 19).** `LowBalanceWarning(member, shortfall, forDate)` from M06 produces one Essential customer notice to the member for that date, no alert; `HoldFailed` for an order produces one Essential notice "meal not scheduled, short by the shortfall" and counts into one Info alert per `forDate`; no subscription to `RiderAssigned` exists and `RouteAssigned` produces the rider notice | 4.2, 7.5 |
| AC-31 | **Per-cook payout.** A `PayoutRunCompleted` with three items (Settled, Failed, Held) produces one "payout and statement ready" notice to the Settled cook only, none for the Failed cook (its notice comes from `PayoutFailed`) and none for the Held cook; status PartiallyFailed raises a High Finance alert; redelivery sends nothing new (dedupe per cook and `runId`) | 4.2, 4.3.8 |
| AC-32 | **Order sequence.** `OrderStateChanged` events for one order delivered as `orderSeq` 3, 2, 4 (out of order) leave the watch in the state of 4; an event with `orderSeq` not greater than the stored value changes nothing and raises nothing; a "on the way" notice arriving after the order is recorded Delivered is dropped | 4.3.9, 4.6.3 |
| AC-33 | **No dependency on `TaskLate` (audit item 20).** With M08 publishing no `TaskLate` at all, AC-11 and AC-12 still pass; with `TaskLate` published for the same order, no alert, notification or watch change results and the delivery counter "ignored by design" increases | 4.6.3, M13-P20 |
| AC-34 | **Hold released and charged.** `HoldReleased` with reason COOK_FAULT, DABBA_FAULT or RIDER_FAULT produces one customer notice "not charged"; SICK_DAY, OPS_GRANT and REPLACED produce none; CANCELLED produces the refund notice. `OrderCharged` with outcome FAILED_DELIVERY_CHARGED produces the "charged for failed delivery" notice and DELIVERED produces none (assumes DEC-064, pending client validation) | 4.2 |
| AC-35 | **Unaddressable payloads.** For each event in 4.2 marked "needs ref" (NEW-M13-8), an event lacking the reference produces no notification and increments the "unaddressable" counter; none triggers a read | 4.1.4, 4.2 |

## 11. Traceability

| Source or requirement | Spec section | Acceptance |
|---|---|---|
| FR-29, [CALL] 00:04:08, S6, DEC-042 | 4.6, 5.2-5.5 | AC-10..17 |
| FR-33, INT-03, [BKL] N-01 | 4.3, 4.4, 7.4 | AC-02..09, 26, 27 |
| [BKL] N-02 | 4.2, 4.5 | AC-01, 20, 21 |
| [BKL] N-03 | 4.2 | AC-01, AC-05 |
| [BKL] M-03 | 4.1.2, 4.6 | AC-10..19 |
| OR-01, OR-02 | 4.2, 4.6 | AC-01, 10..13 |
| NFR-07, DEC-006 | 4.3.5 | AC-03 |
| NFR-04 | 4.3.7, 4.8 | AC-22 |
| DEC-050 | 4.1, 7.2 | AC-23 |
| G-15, G-34, R-08, R-11 | 4.7, 9 | AC-19 |
| O10 | 4.1.2, M13-P1 | n/a (documentation; approval resolves it) |
| Audit items 18, 19 | 4.2, 7.5 | AC-01, 29..32, 34, 35 |
| Audit item 20 | 4.6.3, M13-P20 | AC-11, 12, 33 |
| DEC-062, audit item 10 | 4.1.3, 7.2 | AC-23 |

[BKL] coverage: N-01 (4.3, 4.4, 7.4), N-02 and N-03 (4.2, 4.5), M-03 (4.6, moved from M15). Not in [BKL]: template registrations, consent, watch list, escalation rules, notification log screen, webhook receipts (X-10).

## 12. Approval

| Item | State |
|---|---|
| FDE review | **Pending. Stop here for review** |
| M13-P1..P22 | Proposed; to be approved, changed or rejected by the FDE |
| **O10** | Settled by approval of this spec: M13 owns the engine, M15 owns the inbox screen only (M13-P1). Update module-breakdown 3, 4 (O10), 8 and 2.1 (M-03, hours) |
| M13-P3 read queries | Ruled, DEC-062 (NEW-M13-6); pending client validation |
| New rule keys `alert.type_settings`, `alert.escalation_steps`, `notify.channel_plan`, `notify.cutoff_reminder_time` | Proposed; add to the M01 catalogue |
| New events `AlertRaised`, `AlertAcknowledged`, `AlertEscalated`, `AlertResolved`, `NotificationUndeliverable` | Proposed; add to module-breakdown section 5 |
| New gaps NEW-M13-1..11; question additions | To be registered by the FDE |
| Client validation | Not started. Every flagged item above is unvalidated |
| After approval | Record decisions; update `docs/05-traceability/matrix.md`; then M15 (written after this spec) |

## 13. Audit response and changes (Phase 2 alignment, 2026-12-17)

| Audit item | Fix | Where |
|---|---|---|
| 18 (catalogue omitted about 25 events) | The catalogue was rebuilt from every other spec's published-events table and "Main consumers" column that names M13 (86 events in 14 producers). Every event now has a row with a notification treatment and an alert treatment, or an explicit "none" with the reason. Events added: `HoldFailed`, `HoldReleased`, `PayoutFailed`, `RouteAssigned`, `RouteChanged`, `RiderStale`, `ChargeRequestFailed`, `FailedDeliveryUnreviewed`, `LateRequestSubmitted`, `LateRequestDeclined`, `ChangeCancelled`, `ReplacementApprovalRequested`, `ReplacementEscalated`, `ReplacementCancelled`, `MenuMissing`, `OrderFlagged`, `RenewalWindowOpened`, `LowBalanceWarning`, `SettlementStatusChanged`, `MemberInvited`, `GroupChanged`, `PhoneChanged`, `RiderStatusChanged`, `RiderDocumentExpired`, `DietPreferencesChanged`, `UserStatusChanged`, `CookLeaveCancelled`, `CookSubmittedForApproval`, `CookDocumentExpired`, `TaskLate` (not consumed, see item 20) | 4.2, M13-P19, AC-01, AC-29 |
| 19 (names and producers) | `LowBalanceWarning` is M06's (`LowBalanceWarning(member, shortfall, forDate)`); `RiderAssigned` replaced by M08's `RouteAssigned`; `PayoutRunCompleted` per-cook list used as M09 publishes it (`items[{cook, ..., status, payoutRef?}]`), plus `PayoutFailed`; `OrderStateChanged` used with M05's published payload including `orderSeq`; "meal not scheduled" comes from M09 `HoldFailed` | 4.2, 4.3.9, 4.5.3, 4.6.3, 7.5, AC-09, AC-30..32 |
| 20 (lateness) | M13 alone owns lateness alerting (O10, X-27). It detects Late pickup and Late delivery from M05 `OrderStateChanged` and the rules `pickup.window` and `delivery.deadline`. It does not depend on `TaskLate`: if M08 keeps, limits or removes it, M13 behaves the same. **Proposed (M13-P20)** | 3.2, 4.2, 4.6.3, 5.5, 7.5, AC-11, AC-12, AC-33 |
| 10 (DEC-062, already resolved) | Read queries kept; signatures aligned to M02 and M05 as written (`ResolveRecipient`, `ListUsersByRole(role, status, paging)`, `ListUpcomingMealRecipients(businessDate, page)`) | 4.1.3, 7.2 |

Other changes: the cook prep-summary trigger moved from `OrderGenerated` (state PendingHold, not a meal yet, M05 4.7.5) to the first `OrderStateChanged` to Scheduled per cook and date (M13-P21, NEW-M13-10); the optional per-task pickup time in `TaskCreated` was removed (M08 publishes none); the "closes the cook-cancelled alert when all cases resolved" idea was removed (no producer event carries it).

Old names removed from the live text: `RiderAssigned` (was the expected M08 event), `LowBalanceWarning` attributed to M09, "meal not scheduled" event from M05 or M09, `PayoutRunCompleted` "needs per-cook references".
