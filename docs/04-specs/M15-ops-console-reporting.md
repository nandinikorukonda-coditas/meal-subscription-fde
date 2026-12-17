# Module Spec: M15 Ops Console and Reporting

Status: **Draft** (written 2026-12-17, awaiting FDE review). Not Approved. Not client-validated. No application code may be written from this spec until it is Approved (CLAUDE.md rule 4).
Depends on: M01 (shared services). Consumes events from every module and **reads** from the owning modules' query interfaces. The only state-changing calls M15 makes are manual overrides (M05 `TransitionOrder`, M08 `AssignRider` and `CorrectTask`, M11 `AssignReplacement`), the M09 `ExportData` request, and the M13 inbox actions (`Acknowledge`, `Resolve`, `Escalate`); all go through the owners' interfaces (4.4, 4.5, 4.8). These edges are not in module-breakdown 1.1 and are listed as **Proposed** in 7.2 (audit item 21). No business module calls M15 (DEC-050, module-breakdown 1.1).
Roles: Ops (dashboard, alerts, overrides, operations reports), Finance (money dashboard, finance exports, money reports, money alerts), engineers (the S1 minimal host, 4.2.6). Customer, Cook and Rider use their own apps, not this console.
Sources: [CALL] 00:04:08, 00:04:17, 00:04:37; [REF] section 6 (Reporting), Gap 15; [BKL] M-01, M-02, M-04 (M-03 is M13's, M13-P1). Registers in `docs/02-registers/`. Parent documents: `module-breakdown.md` section 3 (M15), 4 (O9, O10), 4.1, 5; `architecture.md` (P6, P9, 10, 14); `M01-platform-foundation.md` (4.3, 4.6, 7.3); `M13-notifications-alerts.md`; gap-tracker G-38.

## 0. How to read this spec

### 0.1 Flagging convention
Every User-Decision or FDE-Default this spec relies on is written "**assumes X, pending client validation (DEC-nnn)**". Nothing in the decision log is client-validated.

### 0.2 Status labels used inside this spec
| Label | Meaning here |
|---|---|
| (DEC-nnn) with the flag | Taken from the decision log, status as shown in section 3 |
| **Proposed (M15-Pn)** | A design choice made in this spec that no source or decision states. It is **not** a decision. It becomes one only when the FDE approves this spec. Listed in section 3.2 |
| Pending | Needs a client or FDE answer |
| NEW-M15-n | A gap found while writing this spec. Provisional ID; the FDE registers it (section 9) |

### 0.3 What this spec does not contain
No code, tables, API contracts, screen layouts, chart designs, provider names. The report and dashboard contents in 4.3 and 4.6 are **Proposed in full**: no source says which numbers Ops and Finance need (DEC-046 gives only the headings). They are listed so the client can correct them.

## 1. Purpose and responsibility

M15 is the control room for Ops and Finance. It does six things:

1. **Admin app shell and role-based navigation** (FR-28, [BKL] M-01): login, role-aware menu, language switch, the place where every module's admin screens appear.
2. **Live "today" dashboard** (FR-28, FR-30 Ops view, [BKL] M-02, DEC-046): meals, cooks, riders, exceptions, delivery progress, built from **read models fed by events**.
3. **Alert inbox screen** (FR-29 view, OR-02): a screen over M13's alerts. M15 shows alerts and never creates one (M13-P1, O10).
4. **Manual override** (UR-O1, OR-03 view, [BKL] M-04): Ops reassigns a rider or a meal or corrects an order, **only through the owning module's interface**, with a reason and an audit trail.
5. **Reports** (FR-34, DEC-046): cook, capacity, delivery and other reports, on screen and as downloads.
6. **Finance exports** (DEC-046, INT-07): a Finance page to request and download exports whose content M09 defines.

**In scope:** the five items above, the read models and report facts, the navigation registry, the override desk, the saved views.

**Not here (O9):**
- Screens that edit a module's own data: rules, calendar, audit viewer and job history (M01), cook approvals (M03), rider and user admin (M02), boxes and routes (M08), replacement cases (M11), complaints (M12), trials, referrals, rating moderation (M14), money (M09). M15 hosts them in the shell; the owners build them.
- The alert engine, priorities, escalation (M13).
- Business logic of any kind, and any definition of "late" (M15-P7).
- Customer, Cook and Rider apps.

## 2. Requirements covered

| ID | Requirement | Source | Status | How M15 covers it |
|---|---|---|---|---|
| FR-28 | Ops console: dashboard, manual reassign and override, approvals | CALL 00:04:37; [BKL] M-02..06 | Confirmed-Client (need) | 4.2, 4.3, 4.5 |
| FR-29 (view) | Proactive alerts before the customer calls | CALL 00:04:08 | Confirmed-Client | 4.4 (inbox screen; engine is M13) |
| FR-30 (Ops view) | Customer-visible meal status through delivery | [BKL] S-10 | Proposed | 4.3 (order status panel) |
| FR-34 | Reports and analytics | REF section 6 | FDE-Default | 4.6 |
| UR-O1 | Ops: early visibility, reassign, override, approve compensation | [REF] | see requirements register | 4.3, 4.5 (compensation approval is M12's screen, hosted here) |
| OR-02 | Alerts: cook cancel, late pickup or delivery, capacity risk, failed payment, box overdue | REF Gap 15 | FDE-Default | 4.3, 4.4 |
| OR-03 (view) | Ops fallback when no cook accepts reassignment | [BKL] O-06 | FDE-Default | 4.3 (open cases), 4.5 (manual assignment) |
| NFR-03 (supporting) | Audit of overrides | [REF] 7.1 | Proposed | 4.5.5 |
| NFR-04 (supporting) | Protect personal data | [REF] 7.1 | Proposed | 4.7 |
| NFR-07 (supporting) | English and Hindi | DEC-006 | User-Decision | 4.2.4 |
| INT-07 (consumer) | Finance export | architecture 10 | Proposed | 4.8 |

Project success criterion S6 is shown to users here (AC-09). **Hours (draft only):** [BKL] M-01, M-02, M-04 are 26 hours after M-03 moves to M13 (M13-P1); reports, exports, read models and overrides across modules have no task (X-10).

## 3. Decisions relied on

### 3.1 Decision-log items
| DEC | Decision (short) | Status | Flag | Used in |
|---|---|---|---|---|
| DEC-046 | Live "today" dashboard, finance exports, cook, capacity and delivery reports | FDE-Default | **assumes** this, pending client validation | 4.3, 4.6, 4.8 |
| DEC-042 | Ops alerts in the console with acknowledge and escalate | FDE-Default | **assumes** this, pending client validation | 4.4 |
| DEC-047 | Rules as versioned, effective-dated, audited runtime configuration edited by Ops | FDE-Default | **assumes** this, pending client validation | 4.2 (rule screens are M01's, hosted here) |
| DEC-050 | Dependency rules; events never create a dependency or change state elsewhere | User-Decision | **assumes** these rules, pending client validation | 4.1, 4.5, section 7 |
| DEC-005 | Roles Customer, Cook, Rider, Ops, Finance | User-Decision | **assumes** these roles, pending client validation | 4.2.3 |
| DEC-002 | Admin = responsive web app | User-Decision | **assumes** this, pending client validation | 4.2.4 |
| DEC-006 | English and Hindi | User-Decision | **assumes** both languages, pending client validation | 4.2.4 |
| DEC-029 | Ops assigns riders manually at launch | FDE-Default | **assumes** this, pending client validation | Override 4.5.2 (rider assignment) |
| DEC-040 | Replacement: after the cook time limit, Ops | FDE-Default | **assumes** this, pending client validation | Override 4.5.2 (manual cook) |
| DEC-032 | Offline sync; terminal states win | FDE-Default | **assumes** this, pending client validation | Out-of-order handling (4.3.5) |
| DEC-049 | M10 merged into M08 | User-Decision | **assumes** this, pending client validation | Box data from M08 |

### 3.2 Decisions made inside this spec (Proposed, for the FDE to approve or change)
None is in the decision log.

| ID | Proposal | Reason |
|---|---|---|
| M15-P1 | The admin shell is owned by M15, and its **first increment** (login through M02's authentication, role guard, navigation registry, language switch) is built in S1 as the "minimal admin host" that M01 spec 7.3 assumes. This is the recommended choice for G-38 and is **the FDE's decision**; the alternative is to restate the S1 exit criterion at API level | S1 needs Ops to change a rule in staging (M01 AC-23); [BKL] M-01 is planned in S5. One shell avoids building two |
| M15-P2 | Navigation is built from a **registry**: each module declares its admin screens (label key in both languages, route, roles allowed, section, order, owner). M15 builds the menu from the declarations; M15 does not import module screens by name. **Hiding a menu entry is not security**: every owning module's API checks roles itself | Lets modules add screens without editing M15 |
| M15-P3 | Ops sees operations; Finance sees money; some entries are visible to both (alerts, reports by role) (architecture 11) | Matches the architecture security table |
| M15-P4 | Dashboard content D1 to D6 (4.3.2) and the refresh by polling at a technical interval (no server push at launch) | DEC-046 gives only the heading; polling is the simplest that meets "live" at this scale |
| M15-P5 | Read models hold **references and counters**, not names or other personal data. Names are resolved at display time through batched read queries of the owners | Avoids copying other modules' data (module-breakdown 5, NFR-04) |
| M15-P6 | Read models tolerate repeated and out-of-order events using a per-order sequence and the terminal-state rule; a **resync job** compares counts with the owners' queries and repairs drift, recording the drift as a metric | At-least-once delivery (M01 4.5.1); read models can drift and must be repairable without replaying events |
| M15-P7 | "Late" on the dashboard is the set of open **M13 alerts** of the late types. M15 has no lateness rule of its own | One definition of lateness (M13-P6) |
| M15-P8 | The alert inbox is a thin screen over M13's operations (`ListAlerts`, `GetAlert`, `CountAlerts`, `Acknowledge`, `Resolve`, `Escalate`). M13 owns the engine, data and audience rules; M15 owns the inbox screen (X-27, M13-P1, M13-P2) | M13-P1 |
| M15-P9 | The override desk offers four actions, each routed to the **module that owns the decision**: rider assignment to M08 `AssignRider`; assigning a given cook to a replacement case to M11 `AssignReplacement`; correcting a task outcome (picked up, delivered, failed) to M08 `CorrectTask`; cancelling an order or marking it Ready to M05 `TransitionOrder(override = true)`. M15 passes a reason and, where the owner accepts it, the state the user saw (`expectedState`); the owner may refuse. M15 writes an audit entry for the **request** and another for the **outcome** | Ownership rules O1, O2, O11, O15. Pickup, delivery and failure outcomes trigger money through M08 to M09, so they cannot be forced in M05 |
| M15-P10 | Report catalogue R1 to R8 (4.6), shown on screen and downloadable as CSV, with saved views per user | Proposed contents (0.3) |
| M15-P11 | Finance exports: **M09 owns the content, kinds, format and the export file** (M09 `ExportData` writes it to the `exports` area and returns a file reference, M09-P24); M15 owns the page, the request log, the signed download link (through M01 `FileStorage`) and the audit. M15 **does not write the export file** and receives no data set. A new `exports` area is requested from M01 (M01 4.6.2 lists three areas) | INT-07 is assigned to M09 in module-breakdown 6; DEC-046 gives finance exports to M15 |
| M15-P12 | Reports and exports contain user and cook **references** and amounts, not phone numbers or addresses; every export request is audited; downloads use short-lived signed links | NFR-04 |
| M15-P13 | Refresh interval, staleness threshold, report date-range limit, export file retention, read-model retention are **technical settings** (M01-P8), not business rules | Keeps the Ops rule screen to business meaning |
| M15-P14 | M15 owns **no business rule** at launch | Follows from M15-P7 and P5 |
| M15-P15 | The dashboard shows one business date at a time: today by default; a past date is read from the report facts, read-only | History belongs to reports |

On approval, the FDE should record M15-P1..P15 as decisions and answer G-38.

## 4. Business rules

### 4.1 Boundary and dependencies (DEC-050)
4.1.1 **Reads.** M15 reads through the owners' query operations (7.5). Reading is not calling a command. M15 never writes another module's data.
4.1.2 **Writes** exist only in 4.5 (overrides), through the owner's interface, one request at a time, with the acting Ops user's identity passed through.
4.1.3 **Events.** M15 consumes events to build read models and report facts (4.3.4). Consuming an event changes only M15's own data. M15 publishes **no events**.
4.1.4 **No business logic.** M15 computes counts, ratios and groupings for display. It does not decide eligibility, lateness, fault, money or any state of another module.
4.1.5 **No module calls M15.** Front-end composition (a module's screen shown inside the shell) is done through the navigation registry (M15-P2), not a code dependency of that module on M15.

### 4.2 Admin shell and navigation (BKL M-01)
**Assumes** the admin app is a responsive web app, pending client validation (DEC-002).

4.2.1 **Login** uses the M01 `Authenticator` port implemented by M02 (phone OTP, **assumes** DEC-004). Only users holding Ops or Finance can enter the admin app; all others are refused.
4.2.2 **Navigation registry (M15-P2).** Each entry: id, label (English, Hindi), route, roles allowed (any of), section, sort order, owning module, optional badge source (for example open alerts). The menu shows only entries the user's roles allow, in the user's language. Entries are declared in code by each module; a build check fails if an entry has no Hindi label (M01-P7).
4.2.3 **Sections and roles (all Proposed).**
| Section | Content (owner) | Ops | Finance |
|---|---|---|---|
| Today | Dashboard (M15) | operations tiles | money tiles |
| Alerts | Inbox (M13 data, M15 screen) | yes | money alerts |
| Overrides | Override desk (M15) | yes | no |
| Orders and deliveries | Routes, assignments, rider issues, boxes (M08) | yes | no |
| Cooks | Onboarding, status, leave (M03); replacement cases (M11) | yes | no |
| People | Users, roles, riders (M02) | yes | no |
| Complaints | Complaint queue, compensation (M12) | yes | read decisions |
| Growth | Eligibility review, referrals, rating moderation (M14) | yes | referral rewards read |
| Money | Ledger views, payouts, reconciliation, wallets (M09) | no (summary tiles only) | yes |
| Reports | R1..R8 (M15) | by report | by report |
| Finance exports | (M15 page, M09 content) | no | yes |
| Notifications | Log, template registrations, escalation contacts (M13) | yes | no |
| Settings | Rules, calendar, audit, job history, launch-readiness (M01) | yes | audit (money) and rules as editor roles allow (Q20) |
4.2.4 **Language and form.** English and Hindi for every label, error and report heading; the locale is the user's stored locale (M02) and can be switched in the shell. Times shown in IST with the business date. Responsive layout for laptop and phone (DEC-002).
4.2.5 **Session.** Role changes take effect at next login or token refresh as M02 decides; the shell shows the signed-in user and role, and a support correlation ID on errors.
4.2.6 **S1 minimal host (G-38, M15-P1).** If the FDE accepts M15-P1, the S1 build contains: login (4.2.1), role guard, the registry (4.2.2) with M01's screens registered (rules, calendar, audit, job history, launch-readiness), the language switch. Nothing else of M15 is needed in S1. If the FDE chooses the alternative, M01's S1 criterion is API-level and this section is built in S5. **Pending FDE decision.**

### 4.3 Live "today" dashboard (BKL M-02, DEC-046)
**Assumes** a live "today" dashboard, pending client validation (DEC-046).

4.3.1 The dashboard shows one **business date** (today by `Clock` by default; M15-P15). All times in IST. Every tile shows an **as of** time (the last event it processed) and a warning when the lag exceeds the technical staleness threshold.
4.3.2 **Content (Proposed, M15-P4).**
| Block | Shows | Fed by |
|---|---|---|
| D1 Meals | Orders for the date by state (generated, skipped, ready, picked up, delivered, failed, cancelled), progress against the total expected | `OrderGenerated`, `OrderStateChanged`, `MealSkipped`, `PickedUp`, `Delivered`, `DeliveryFailed` |
| D2 Cooks | Cooks with orders, cooks unavailable today, ready count against total per cook, capacity-risk flags, replacement cases open | `CookUnavailable`, `CookLeaveBooked`, `CookStatusChanged`, `CapacityLow`, `OrderStateChanged`, `ReplacementOffered`, `ReplacementAccepted`, `ReplacementUnresolved` |
| D3 Riders and delivery | Riders with tasks, tasks done against total, rider issues, unsynced aged, sync rejections | `TaskCreated`, `RouteAssigned`, `RouteChanged`, `PickedUp`, `Delivered`, `DeliveryFailed`, `RiderIssueReported`, `SyncRejected`, `UnsyncedCommandsAged` |
| D4 Exceptions | Open alerts by priority and type (including Late pickup and Late delivery, M15-P7), open and overdue complaints, boxes overdue, order generation or job problems | M13 `AlertRaised`, `AlertAcknowledged`, `AlertResolved`, `AlertEscalated`; `ComplaintRaised`, `ComplaintResolved`, `ComplaintOverdue`; `BoxOverdue`, `BoxLost`; `JobRunFailed`, `JobRunLate`, `OrderGenerationFailed` |
| D5 Daily cycle | Last status of the daily jobs (order generation and others) | M01 job run history (read), the job events |
| D6 Money (Finance; Ops sees counts only) | Payments received and failed, refunds, compensation approved, payout run status, reconciliation status | `PaymentReceived`, `PaymentFailed`, `RefundIssued`, `WalletCredited`, `HoldFailed`, `PayoutRunCompleted`, `PayoutFailed`, `ReconciliationMismatch`, `OrderCharged` (count only); M12 `CompensationApproved` |
4.3.3 **Drill-down.** Each tile links to the owning module's screen, filtered. M15 itself provides one detail panel: **order status** (FR-30, Ops view): the current state and timeline of one order, read from M05 `GetOrder` and `GetOrderEventHistory` (order events, with `afterEventId` for paging) and M08 `GetTasksForOrder` (task facts). M08 `GetOrderStatus` is the customer's read and refuses a caller who does not own the order (M08 AC-28), so the panel does not use it (NEW-M15-9).
4.3.4 **Read models** are M15's own tables of references and counters (M15-P5): per order (state, last sequence, cook ref, rider ref, business date, timestamps), per cook per date, per rider per date, per exception counter, per money counter. Names of cooks and riders are resolved at display time by batched owner queries (7.5); customer names appear only in drill-down screens of the owners.
4.3.5 **Repeats and order.** A repeated event changes nothing (M01 4.5.3). An event with a per-order sequence not newer than the stored one is ignored; where sequence is absent a terminal state (Delivered, Failed, Cancelled) wins over a later non-terminal event (**assumes** DEC-032, pending client validation).
4.3.6 **Resync (M15-P6).** A job (`Jobs`, idempotent per business date) compares per-state order counts of the read model with M05's `ListOrdersForDate(date, page)` (M05's alias of `ListOrders(date, all states, Summary, page)`) for today at a technical interval and for yesterday once, corrects differences, and records the drift count as a metric (M01 4.9.4). It publishes nothing. Alerts about drift go to engineers through monitoring.
4.3.7 **Refresh** is by polling at a technical interval. No push at launch.
4.3.8 **Access.** Ops sees D1 to D5 and D6 counts. Finance sees D6 and the money alert counts in D4. A user never sees a tile their role excludes.

### 4.4 Alert inbox screen (M13-P1, O10)
4.4.1 The inbox lists alerts from M13's `ListAlerts` with filters (priority, type, status, age, audience), shows the alert detail and history, and offers Acknowledge, Resolve and Escalate through M13's operations. A navigation badge shows `CountAlerts` for the user's audience.
4.4.1a **Ownership (X-27).** M13 owns the alert engine, alert data, audience and escalation; M15 owns only the inbox screen and the badge. `Acknowledge`, `Resolve` and `Escalate` are called through the API as the signed-in Ops or Finance user (M13-P2: only the inbox calls them); M15 adds no logic and no state of its own.
4.4.2 M15 raises, edits, merges or closes no alert itself. Deep links go to the owning module's screen using the subject reference in the alert.
4.4.3 Inbox actions are authorised by M13 (audience role), not by M15.

### 4.5 Manual override (BKL M-04, UR-O1)
**Assumes** Ops assigns riders manually and the Ops fallback after replacement offers, pending client validation (DEC-029, DEC-040).

4.5.1 **Principle.** An override is a request to the owning module to do something it already knows how to do, by an Ops user, with a reason. The owner validates, executes, writes its own audit entry in its own transaction and returns the result. M15 never writes the data and never bypasses an owner rule (M15-P9).
4.5.2 **Override catalogue (Proposed).**
| Id | Action | Owner and operation | Notes |
|---|---|---|---|
| OV-1 | Assign or reassign a rider to a route (Ops picks the route from the order or task) | M08 `AssignRider(route, rider)` | DEC-029. M08 checks the rider is active and records history |
| OV-2 | Assign a given cook to a replacement case when offers failed or Ops chooses | M11 `AssignReplacement(case, cook, note)` | After DEC-040's time limit, Ops decides. M11 does the `MoveMeal`, `ReplaceHold` and its own rules |
| OV-3 | Correct a task outcome: Delivered, Failed or Cancelled on behalf of the rider | M08 `CorrectTask(task, outcome, reason)` | M08 decides delivery (O2) and triggers the charge or release through M09; refused by M08 once a ChargeRequest is Posted (M08-P9) |
| OV-4 | Cancel an order (reason code OpsCancelled), or mark it Ready on behalf of the cook | M05 `TransitionOrder(order, event, payload, actor = Ops user, occurredAt, key, expectedState, override = true, reason)`, events Cancel and MarkReady only | M05 accepts overrides only for events marked "Override" in its 4.8 table and only from role Ops (4.8.5). Events PickedUp, Delivered, DeliveryFailed are **never** sent by M15: they go through OV-3 and M08. CookUnavailable is not offered (it needs an M11 case) |
Not offered here: sick-day skip exceptions (M07 screen), cook status changes (M03 screen), any money change (M09 screens, Finance). M15 offers no override on the ledger, ever.
4.5.3 **Request content.** Action, target reference, new value, reason code and free-text reason (both mandatory), the actor (Ops user), and `expectedState` (what the user saw). How each owner receives it: M05 `TransitionOrder` takes `expectedState` and returns `StateMismatch` (with the current state) or `TerminalWins`; M08 `AssignRider` and `CorrectTask` and M11 `AssignReplacement` list **no** `expectedState` parameter in their specs as written today, so M15 passes it only where the owner's spec defines it and otherwise relies on the owner's own state checks (NEW-M15-8). M15 shows the owner's refusal code and reason. Owner error codes are mapped on screen as: M05 `StateMismatch`, `TerminalWins`, `InvalidTransition`, `OverrideNotAllowedForEvent`, `ReasonRequired`, `CallerNotAllowed` are Permanent, shown, not retried; `Busy` is Transient and is retried with the same key (4.5.6).
4.5.4 **Confirmation.** The user sees what will be asked and confirms; there is no bulk override at launch (one target per request).
4.5.5 **Audit (NFR-03).** Two `AuditService` entries, category **override**, in separate transactions, sharing the correlation ID: **requested** (before calling the owner) and **outcome** (accepted, rejected with reason, or failed). The owner writes its own entry for its change. Entries hold references and the reason, no personal data.
4.5.6 **Failure.** If the owner call fails (a Transient code such as `Busy`) or times out, M15 records "unknown outcome", the screen tells the user to check the owner's record, and a retry with the same idempotency key (M01 `Idempotency`, scope `override`) is safe.
4.5.7 **Who.** Ops only. Finance cannot override operations (Q20 may change roles).
4.5.8 **History.** An Ops user and Finance can list override requests with outcome (read only).

### 4.6 Reports (FR-34, DEC-046)
**Assumes** cook, capacity and delivery reports and finance exports, pending client validation (DEC-046). Report contents below are **Proposed**.

4.6.1 **Common rules.** Parameters: a business-date range (limit is a technical setting) and filters. Output: on-screen table and CSV. All dates are business dates in IST. Reports read M15's report facts (daily facts built from events and the same resync as 4.3.6) and, where noted, owners' queries. No phone numbers or addresses; references only (M15-P12). Role access is per report.
4.6.2 **Catalogue (M15-P10).**
| Id | Report | Measures (starting list) | Audience |
|---|---|---|---|
| R1 | Cook | Meals scheduled, delivered, failed, skipped; days unavailable; replacement cases and outcomes; complaints and cook fault share; rating count and average | Ops |
| R2 | Capacity | Per cook per date: capacity, reserved, ordered, delivered, utilisation; days at capacity-risk | Ops |
| R3 | Delivery | Delivered, failed (by reason code), late pickup and late delivery alerts, rider issues, rejected syncs, boxes overdue and lost, by date, cook, rider | Ops |
| R4 | Alerts and response | Alerts by type and priority, time to acknowledge, escalations, unresolved | Ops (money types also Finance) |
| R5 | Complaints | By issue type, tier, outcome, fault shares, compensation amounts | Ops (amounts: Finance) |
| R6 | Growth | Trials started, blocked and reviewed, referrals by state and rewards, rating distribution | Ops |
| R7 | Subscriptions | Activations, changes, ends, member exits, by date | Ops |
| R8 | Notifications | Sent, delivered, failed, undeliverable by channel and template (from M13's log) | Ops |
4.6.3 **Saved views (M15-P10).** A user can save a named set of filters for the dashboard and each report. Views are private to the user at launch.
4.6.4 **Consistency.** A report shows its data cut-off time. Counts in reports for a past date come from the facts; a resync (4.3.6) corrects them for the previous day.
4.6.5 **Reports that need an owner's numbers** (for example amounts) show them as M09 or M12 emitted them in events or returned by queries; M15 never recalculates money.
4.6.6 **Audit.** Running a report is not audited; downloading a CSV is (4.7.3).

### 4.7 Privacy, access, audit
4.7.1 Role checks go through the M01 `PermissionChecker` at M15's own endpoints; owner endpoints check again.
4.7.2 Read models and facts hold references, counters and amounts that producers emit; no phone, address or free text (M15-P5, M15-P12). A drill-down to personal data happens on the owner's screen under the owner's access rules.
4.7.3 `AuditService` entries (category **override** for overrides; **money** for finance export requests and downloads; **orders** for operations CSV downloads): who, what, filter or reference, time. No file contents.
4.7.4 Retention of read models, facts and export files is a technical setting; deletion on request is open (G-27).

### 4.8 Finance exports (INT-07, M15-P11)
**Assumes** finance exports, pending client validation (DEC-046). Format and fields: open, "ask Finance" (architecture 10, Q-new in section 9).

4.8.1 **Ownership (X-25 stays open; M09-P24).** M09 defines export kinds, periods, columns and format, generates the data **and writes the file** to the `exports` area. M15 hosts the page, records each request, and obtains the signed link from M01 `FileStorage` using the file reference M09 returns. M15 never receives the data set and never writes the export file.
4.8.2 **Flow.** Finance picks a kind and period; M15 creates an `ExportRun` with a unique request ID and calls M09 `ExportData(kind, period, requestId)`. M09 returns status (Ready or Pending), `requestId`, a file reference in the `exports` area, row count and generated-at. M15 records the run (who, kind, period, time, status, row count, file reference) and audits the request (4.7.3). For a Pending result M15 polls M09 `GetExportStatus(requestId)` (named by M09 as a later operation, M09 7.1.1). On Ready, a download request makes M15 ask `FileStorage.getSignedUrl(file reference)` for a short-lived link and audit the download. The export is **re-runnable**: the same request ID returns the same file reference (M09 AC-41), never a duplicate side effect. M09 errors: `PeriodInvalid`, `PeriodTooLarge`, `NotAllowed`, `IdempotencyConflict` are Permanent and shown; `StorageUnavailable` is Transient and retried with the same request ID.
4.8.3 **Content rules.** No secrets in files; user and cook references only (architecture 10; M15-P12).
4.8.4 **Kinds** are whatever M09 offers. M09 7.1.1 today lists `LEDGER_LINES`, `PAYMENTS`, `PAYOUT_RUNS`, `REFUNDS`, `MONTH_END`; the period is a from and to accounting date. M15 shows these and no others; the format is M09's (open, "ask Finance").
4.8.5 Only Finance can request or download (Ops: no).

## 5. Workflows

### 5.1 Ops opens the console
Login with phone OTP (M02) as Ops. The shell builds the menu from the registry for the Ops role in the user's language. The "Today" page shows D1 to D6 for today with "as of" times; the badge shows open alerts. Polling refreshes tiles.

| Exception | Result |
|---|---|
| User has no Ops or Finance role | Refused at login to the admin app |
| Read model lagging beyond threshold | Tile shows a stale warning; the rest still shows |
| An owner's name query fails | References shown without names; no failure of the page |

### 5.2 Ops responds to an exception
Ops sees a Late delivery alert in D4 or the inbox, follows the link to the order status panel (4.3.3), acknowledges the alert (M13), and if needed opens the override desk (5.3).

### 5.3 Ops overrides
1. Ops selects an action (for example OV-1) from the order or task, enters reason code and text.
2. M15 shows the request and `expectedState`; Ops confirms.
3. M15 writes the **requested** audit entry, calls the owner's operation, receives accepted or refused, writes the **outcome** entry.
4. The screen shows the owner's result. The change appears on the dashboard when the owner's events arrive.

| Exception | Result |
|---|---|
| Reason missing | Rejected before any call |
| Not an Ops user | Rejected, security log line |
| Owner refuses (stale state, not allowed) | Reason shown; outcome entry says Rejected |
| Owner times out | "Unknown outcome"; a retry uses the same key |
| Two Ops users override the same target | The second is refused by the owner's optimistic check |

### 5.4 Reading a report
Ops or Finance selects a report, sets dates and filters, sees the table with data cut-off time, optionally saves the view and downloads CSV (audited).

### 5.5 Finance export
Finance selects kind and period; 4.8.2 runs (M09 writes the file, M15 shows the run and, on Ready, a signed link obtained from `FileStorage`); the request and download are audited.

| Exception | Result |
|---|---|
| M09 returns Pending | The run shows Pending; M15 polls `GetExportStatus` |
| `PeriodInvalid`, `PeriodTooLarge`, `NotAllowed` | Shown to Finance, run marked Rejected, no retry |
| `StorageUnavailable` or timeout | Run marked Unknown; a retry reuses the same request ID |
| Link expired | A new signed link is requested for the same file reference; the download is audited again |

### 5.6 Resync
The job compares counts with owners, corrects the read model, records drift; a persistent drift above the technical threshold is a monitoring alert to engineers (M01 4.9.3).

### 5.7 A module adds a screen
The module declares a registry entry (4.2.2) with both labels; the build checks; the menu shows it for the allowed roles. No M15 change.

## 6. Data entities and key constraints

### 6.1 Entities owned by M15
Conceptual, not table definitions.

| Entity | Key fields | Constraints |
|---|---|---|
| TodayOrderView | order ref, business date, state, last sequence, cook ref, rider ref, timestamps | One per order; sequence never decreases |
| CookDayView, RiderDayView | cook or rider ref, business date, counters, flags | One per ref and date |
| ExceptionCounter, MoneyCounter | key, business date, counts or amounts as emitted | Derived; rebuildable |
| ReportFact | report id, business date, dimension refs, measures | Append or upsert by (event ID, fact) so repeats do not double count |
| SavedView | user ref, target (dashboard or report id), name, filters | Private to the user |
| OverrideRequest | ID, actor, role, action id, target refs, new value, reason code and text, expectedState, requested at, outcome, owner result reference, correlation ID, idempotency key | Insert-only apart from the outcome fields written once |
| ExportRun | ID, kind, period, requested by, requested at, status (Pending, Ready, Rejected, Unknown), row count, file reference (as returned by M09; M15 holds no file contents), generated-at, request ID | Unique request ID |
| NavigationEntry | declared in code, not stored | Build check for Hindi labels |

### 6.2 Invariants
1. A repeated event does not change a read model or a fact (M01 4.5.3).
2. An override request has a non-empty reason and an Ops actor.
3. An override is never executed without a stored request.
4. An export request ID is unique.

### 6.3 Events published
None. M15 is a consumer and a screen layer (M15-P14 and 4.1.3).

## 7. Interfaces

### 7.1 Provided
| Interface | Operations | Called by |
|---|---|---|
| Dashboard | `GetToday(businessDate)`, `GetOrderStatusPanel(order)`, `GetTileDetailLinks` | Admin app |
| Overrides | `RequestOverride(action, target, value, reason, expectedState, key)`, `ListOverrideRequests` | Ops screens |
| Reports | `RunReport(id, params)`, `DownloadReport(id, params)`, `ListSavedViews`, `SaveView` | Admin app |
| Finance exports | `RequestExport(kind, period)`, `ListExports`, `GetExportLink(runId)` (signed link through `FileStorage`) | Finance screens |
| Navigation | `GetMenu(user)` (from the registry) | Admin app |
No business module calls M15.

### 7.2 Called by M15
Declared in module-breakdown 3 as "All modules' interfaces and events (read), `AuditService`". Specifically:
| Target | Kind | Used for |
|---|---|---|
| M01 | services | `ConfigService` (none at launch), `Clock`, `AuditService`, `Idempotency`, `Jobs` (resync, run-history read), `FileStorage` (`exports` area), `Translations`, auth ports, health and metrics hook |
| M13 | read and UI-action | `ListAlerts`, `GetAlert`, `CountAlerts` (read); the inbox screen calls `Acknowledge`, `Resolve`, `Escalate` as the signed-in user (X-27, M13-P2) |
| M05, M08, M03, M02, M11, M12, M14, M09 | **read** queries (7.5) | Names, counts, order status panel, resync |
| M01 `FileStorage` | service | `getSignedUrl` and `exists` on the file reference M09 returns (4.8.2) |

**Command edges (all Proposed, audit item 21; none is in module-breakdown 1.1, which is not edited here).** The FDE should rule on them when approving this spec and then update module-breakdown 1.1:
| # | Edge | Operation, exactly | Used for | Status |
|---|---|---|---|---|
| E1 | M15 to M05 | `TransitionOrder(order, event, payload, actor, occurredAt, key, expectedState, override = true, reason)`; events Cancel, MarkReady only | OV-4 | **Proposed** (M05 lists M15 as an allowed caller, 7.1.1) |
| E2 | M15 to M08 | `AssignRider(route, rider)` | OV-1 | **Proposed** |
| E3 | M15 to M08 | `CorrectTask(task, outcome, reason)` | OV-3 | **Proposed** |
| E4 | M15 to M11 | `AssignReplacement(case, cook, note)` | OV-2 | **Proposed** |
| E5 | M15 to M09 | `ExportData(kind, period, requestId)` and, for Pending, `GetExportStatus(requestId)` | 4.8 | **Proposed** (M09 lists M15's export command as a caller) |
| E6 | M15 to M13 | `Acknowledge`, `Resolve`, `Escalate` | 4.4 | **Proposed** (M13 7.1 lists the inbox hosted by M15) |
Owners write their own audit entries and publish their own events; M15 publishes nothing.

### 7.3 Screens
The admin shell, Today, Alerts inbox, Override desk, Reports, Finance exports, Saved views. Screens of other modules are **hosted**, not built, here (4.2.3). English and Hindi. Layouts belong to a later plan.

### 7.4 External adapters
None. Files go through the M01 `FileStorage` port.

### 7.5 Assumed interfaces and events of other modules
Written against the provider specs as they stand on 2026-12-17 (names are the providers' exact names; M15's draft names `ListOpenCases` and an unnamed Ops outcome operation were replaced). "In breakdown" means named in module-breakdown 3 or 5.

| Module | Needed by M15 | In breakdown? | Detail |
|---|---|---|---|
| M01 | `FileStorage` area `exports`; `getSignedUrl`, `exists` called by M15 (M01 7.1 lists M03, M08, M12 as callers; M09 and M15 are to be added) | **no** (areas: documents, evidence, media) | Private, signed, short retention; M09 writes, M15 links |
| M01 | Registry contract for navigation; minimal host in S1 | n/a | G-38, M15-P1 |
| M01 | `Jobs.runHistory` read | yes | D5 |
| M05 | `ListOrdersForDate(date, page)` = `ListOrders(date, all states, Summary, page)` (M05 alias; Summary adds cook ref and flags) | **no**, in M05 7.1.1 | Resync. Rider ref is not in the Summary projection, so the resync counts states and cooks only (NEW-M15-10) |
| M05 | `GetAvailability(cook, dates)`, `GetOrder`, `GetOrderEventHistory(orderRef, afterEventId?, limit?)`, `GetGenerationStatus(date)` | yes (first two); last two **no**, in M05 7.1.1 | R2, order status panel, D5 |
| M05 | `OrderGenerated` and `OrderStateChanged` (`orderRef`, `cook`, `serviceDate`, `fromState`, `toState`, `event`, `orderSeq`, `orderEventId`, `reasonCode?`) | yes (events); `orderSeq` published (M05-P26) | 4.3.5. M15 keys business date on `serviceDate` |
| M05 | `TransitionOrder(order, event, payload, actor, occurredAt, key, expectedState?, override = false, reason?)`; errors OrderNotFound, InvalidTransition, StateMismatch, TerminalWins, CallerNotAllowed, OverrideNotAllowedForEvent, ReasonRequired, IdempotencyConflict, Busy | yes (name); override parameters in M05 (M05-P25) | OV-4 (E1) |
| M08 | `AssignRider(route, rider)` | yes (name) | OV-1 (E2). No `expectedState`, actor or reason parameter in M08 7.1 today (NEW-M15-8) |
| M08 | `CorrectTask(task, outcome, reason)` | **no**, in M08 7.1 as "Needed" | OV-3 (E3). Charge or release through M09 is M08's (M08 4.10) |
| M08 | `GetTasksForOrder(order)`, `ListOverdueBoxes()` | `ListOverdueBoxes` yes; `GetTasksForOrder` **no** | Status panel, D3, R3. `GetRiderDay` is the rider's own download and `GetOrderStatus` is the customer's read; neither is used (NEW-M15-9). No Ops list of tasks for a date or a rider's day exists (NEW-M15-10) |
| M08 | Events: `TaskCreated`, `PickedUp`, `Delivered`, `DeliveryFailed`, `RiderIssueReported`, `SyncRejected`, `UnsyncedCommandsAged`, `RouteAssigned`, `RouteChanged` | yes (first seven); last two **new** in M08 | D3 |
| M11 | `AssignReplacement(case, cook, note)`; `ListCases(filters)` | **no** (`OpenCase`, `RespondToOffer`, `EscalateCase` only), in M11 7.1 as "Needed" | OV-2 (E4), D2 |
| M03 | `ListActiveCooks`, `GetCook` (names, batched) | yes | D2 names. M11 7.2 says it does not need `ListActiveCooks`; M15 does |
| M02 | Batched display names for users and riders; `Authenticator` | partly | 4.3.4 |
| M09 | `ExportData(kind, period, requestId)` returning status, `requestId`, file reference in the `exports` area, row count, generatedAt; `GetExportStatus(requestId)` for Pending; errors PeriodInvalid, PeriodTooLarge, NotAllowed, IdempotencyConflict, StorageUnavailable (Transient) | **no**, in M09 7.1.1 (M09-P24) | 4.8 (E5). Returns no data rows |
| M09 | Events with amounts as M09's own facts: `PaymentReceived`, `PaymentFailed`, `WalletCredited`, `OrderCharged`, `RefundIssued`, `HoldFailed`, `PayoutRunCompleted` (per-cook items), `PayoutFailed`, `ReconciliationMismatch` | yes (first six events and `ReconciliationMismatch`); `HoldFailed`, `PayoutFailed` **new** | D6, R5 |
| M09 | `GetBalance`, `GetHold`, `GetPayeeStatus` (read) | yes / new | Optional drill-down only; not required |
| M12, M14 | List operations and events as in their specs | yes | R5, R6, D4 |
| M13 | `ListAlerts(filters)`, `GetAlert`, `CountAlerts`, `Acknowledge`, `Resolve`, `Escalate`; events `AlertRaised`, `AlertAcknowledged`, `AlertEscalated`, `AlertResolved`, `NotificationUndeliverable` | **new** (M13 spec) | 4.4, D4, R4, R8 (E6) |
| All producers | Role-tagged references in payloads (cook, rider, member) | **no** | Read-model keys |

## 8. Non-functional requirements
Targets are **Proposed** (no client number). Sizing: **assumes** 50 cooks and 2,000 subscribers, pending client validation (DEC-001): about 2,000 orders a day. Users: **Assumption** (no source) that the console has tens of concurrent users, not hundreds.

| Attribute | Target (Proposed) | Requirement |
|---|---|---|
| Freshness | 95th percentile under 30 seconds from event commit to tile | FR-28 |
| Dashboard load | 95th percentile under 2 seconds at 2,000 orders | FR-28 |
| Read-model correctness | Resync finds zero drift in a clean test run; a seeded drift is corrected | M15-P6 |
| Report run | 95th percentile under 30 seconds for 31 days at launch scale | FR-34 |
| Export | A finance export for a month completes within 5 minutes and is re-runnable | INT-07 |
| Override | Request recorded before the owner call; both audit entries always written | NFR-03 |
| Privacy | No phone, address or free text in read models, facts, logs or audit | NFR-04 |
| Language | Every label, heading, error in English and Hindi | NFR-07 |
| Isolation | A slow or failing owner query degrades one tile, not the page; M15 outage does not affect any business operation | A7 (architecture) |
| Constraint | React, NestJS, PostgreSQL, modular monolith; admin as responsive web app (**assumes** DEC-002, 003, pending client validation) | NFR-09 |

## 9. Open gaps

| ID | Gap | Effect on this spec |
|---|---|---|
| G-15 | Alert owner, priority, escalation (Q19) | Engine is M13's; M15 shows alerts |
| G-29 | Daily timeline and times | Dashboard "late" comes from M13 alerts that use rules with Pending values |
| G-38 | Admin shell sequencing: S1 needs a minimal admin host | 4.2.6, M15-P1: **FDE decision pending** |
| G-16 / Q20 | Who edits rules; Finance versus Ops | Navigation by role (4.2.3) assumes Ops edits all rules |
| G-27 | Retention and deletion of personal data | Technical retention settings; no personal data in read models |
| G-30 | What a payer sees | Not relevant to the console; payers have no console access |
| X-10 | [BKL] estimates low | M-01, M-02, M-04 are 26 draft hours; reports, exports, read models, override routing, resync have no task |
| O10 | Alert engine ownership | Resolved by M13-P1 on approval of the M13 spec; M15 owns only the inbox screen |
| **NEW-M15-1** | Which numbers Ops and Finance actually want on the dashboard and in reports | Proposed D1 to D6 and R1 to R8. Client and Ops (new question) |
| **NEW-M15-2** | Finance export file format (INT-07, "ask Finance"); kinds are now M09's five (4.8.4) | M09 defines and writes the file; M15 hosts page and link. Finance |
| **NEW-M15-3** | Ops needs to find a customer, subscription or group by phone or name; no module owns a cross-module search or an Ops view of subscriptions and groups (M06 screens are customer-facing) | Not specified. FDE to assign (M02 user search, M06 admin view) |
| **NEW-M15-4** | Whether Finance should see operational detail or Ops money detail | Assumed separation of architecture 11 (M15-P3). Client (Q20) |
| **NEW-M15-5** | Whether override actions need a second approver or a limit | Assumed none; audit only. Client |
| **NEW-M15-6** | Report cut-off time and historical changes (a report for a past date after a late sync) | Resync for yesterday only; older data may differ slightly. FDE |
| **NEW-M15-7** | Conflict: module-breakdown 6 maps INT-07 to M09 only; DEC-046 gives finance exports to M15 | Reconciled by M15-P11 (M09 content and file, M15 page and signed link; X-25 stays open). FDE to confirm |
| **NEW-M15-8** | M08 `AssignRider` and `CorrectTask` and M11 `AssignReplacement` carry no `expectedState`, actor or request key in their specs as written (M05 `TransitionOrder` does) | M15 cannot give the optimistic check (4.5.3) for OV-1..OV-3 until the owners add it, or the FDE accepts the owners' own state checks only. Route to M08 and M11 |
| **NEW-M15-9** | M08 `GetOrderStatus` refuses a non-owner caller; M08 has no Ops read of one order's status | Panel uses `GetTasksForOrder` and M05 reads (4.3.3). Confirm `GetTasksForOrder` allows role Ops |
| **NEW-M15-10** | No Ops read of tasks for a date or a rider's day (M08 `GetRiderDay` is rider-only); M05 `ListOrdersForDate` has no rider ref | D3 and the rider side of R3 are built from events only; resync cannot repair rider counts. FDE to ask M08 for an Ops list |

## 10. Acceptance criteria

Each is testable. "Fixed clock" means the test supplies `Clock`. Tests run against a real PostgreSQL. Other modules are replaced by fakes honouring 7.5. Values are test data, not proposals.

| ID | Criterion | Covers |
|---|---|---|
| AC-01 | A user with no Ops or Finance role cannot enter the admin app; an Ops user sees the Ops menu; a Finance user sees the Finance menu; both in English and Hindi | 4.2.1, 4.2.3 |
| AC-02 | A registry entry without a Hindi label fails the build; a module adding an entry appears in the menu for the allowed roles with no M15 change | 4.2.2, 5.7 |
| AC-03 | Hiding is not security: calling an owner endpoint directly with a role not allowed is refused by the owner | M15-P2 |
| AC-04 | S1 host (if M15-P1 is accepted): login, role guard, registry with M01's screens, language switch work in staging; Ops can open the Rules screen | 4.2.6, M01 AC-23 |
| AC-05 | Feeding the fake events of a day (generation, state changes, picked up, delivered, failed, skip) produces dashboard counts equal to the independently computed expected counts for D1 to D3 | 4.3.2 |
| AC-06 | The same event delivered 3 times and a stale event (sequence not newer) leave read models unchanged; where no sequence exists a late non-terminal event does not undo a terminal state | 4.3.5 |
| AC-07 | A seeded drift (read model differs from the fake M05 list) is corrected by the resync job and recorded as a metric; running it again changes nothing | 4.3.6 |
| AC-08 | Each tile shows an as-of time; with the processing delayed beyond the threshold a stale warning appears | 4.3.1 |
| AC-09 | **Success criterion S6 (screen side).** A seeded cook cancellation, a late pickup, a capacity-risk and a failed payment appear as open alerts in D4 and in the inbox with the right priority and audience, before any customer event | 4.3.2, 4.4 |
| AC-10 | Late pickup and Late delivery counts on the dashboard equal the open M13 alerts of those types; M15 contains no lateness rule | M15-P7 |
| AC-11 | Finance sees D6 and no operational tiles; Ops sees D1 to D5 and D6 counts only | 4.3.8, 4.2.3 |
| AC-12 | The order status panel shows state and timeline from M08 and M05 and resolves names by batched queries; a failing name query leaves references shown | 4.3.3, 5.1 |
| AC-13 | Read models, facts, logs and audit entries contain no phone number, address or free text (sentinel scan) | 4.7.2, M01 AC-27 |
| AC-14 | The inbox lists, filters, acknowledges, resolves and escalates through M13's operations; an Ops user outside an alert's audience cannot act on it; M15 contains no code creating alerts | 4.4 |
| AC-15 | Each override action calls only the owner's operation named in 4.5.2 (OV-1 M08 `AssignRider`, OV-2 M11 `AssignReplacement`, OV-3 M08 `CorrectTask`, OV-4 M05 `TransitionOrder` with `override = true`) with the actor, reason and idempotency key, and `expectedState` where the owner defines it; a fake recording the calls shows exactly those operations and no other; there is no code path from M15 writing another module's tables | 4.5.1, 4.1.2, 7.2 |
| AC-16 | An override without a reason, or by a non-Ops user, is refused before any owner call | 4.5.3, 4.5.7 |
| AC-17 | For an accepted override, two audit entries (requested, outcome) exist with one correlation ID; for a refused one, both exist and the outcome says Rejected with the owner's reason | 4.5.5 |
| AC-18 | A forced owner timeout records "unknown outcome"; a retry with the same key does not execute twice | 4.5.6 |
| AC-19 | Two Ops overriding the same target: one is accepted, the other refused by the owner's check | 5.3 |
| AC-20 | An override that marks a delivery on behalf of the rider results in M08 `CorrectTask` (not M05 `TransitionOrder`) being called and the M09 charge happening through M08 (checked with fakes); M15 sending `TransitionOrder` with event PickedUp, Delivered or DeliveryFailed is a test failure | M15-P9, O2, 4.5.2 |
| AC-21 | No override operation exists for the ledger or any wallet | 4.5.2 |
| AC-22 | Each report R1 to R8, for a seeded day, returns the expected measures to the unit, shows the data cut-off time, and respects role audience | 4.6 |
| AC-23 | A date range above the technical limit is refused with a message; CSV download works and creates an audit entry; the CSV contains no phone number or address | 4.6.1, 4.7.3 |
| AC-24 | Saved views are visible only to their owner and restore the filters | 4.6.3 |
| AC-25 | A finance export request by Finance calls M09 `ExportData(kind, period, requestId)`; the fake returns a file reference and row count and no data rows; M15 stores the run, never writes a file itself, obtains a signed expiring link from `FileStorage` for the returned reference, and audits request and download; the same request ID returns the same run and reference; Ops cannot request or download | 4.8 |
| AC-26 | Export files contain no secrets and no phone numbers or addresses | 4.8.3, M15-P12 |
| AC-27 | M15 publishes no events and no business module imports M15; the boundary check passes with M15 calling only the targets in 7.2; no direct clock use | DEC-050, M01 AC-22 |
| AC-28 | A slow or failing owner query affects only its tile; with M15 stopped, a business operation (a subscription checkout test) still succeeds | Section 8 |
| AC-29 | Every M15 label, heading, error and report column in English and Hindi; times in IST; money as INR with Indian grouping | 4.2.4, M01 AC-21 |
| AC-30 | An OV-4 request for event Delivered, PickedUp, DeliveryFailed or CookUnavailable is refused by M15 before any call; a Cancel with stale `expectedState` gets M05 `StateMismatch` (shown with the current state), and a Cancel on a Delivered order gets `TerminalWins`; both write the outcome entry Rejected | 4.5.2, 4.5.3 |
| AC-31 | An M09 `Pending` export is polled through `GetExportStatus` until Ready; `PeriodTooLarge` is shown and not retried; `StorageUnavailable` is retried with the same request ID and produces one run | 4.8.2, 5.5 |
| AC-32 | The M13 inbox actions run as the signed-in user: an Ops user outside the alert's audience gets M13's refusal; M15 holds no alert state apart from display filters and the badge count | 4.4.1a, X-27 |
| AC-33 | The call recorder shows M15 calling only the operations in 7.2 (read operations in 7.5 and command edges E1 to E6); any other command call to M05, M08, M09, M11 or M13 fails the boundary check | 7.2, DEC-050 |

## 11. Traceability

| Source or requirement | Spec section | Acceptance |
|---|---|---|
| FR-28, [CALL] 00:04:37, [BKL] M-01 | 4.2 | AC-01..04 |
| FR-28, [BKL] M-02, DEC-046 | 4.3 | AC-05..12 |
| FR-29 (view), OR-02, S6, DEC-042 | 4.4, 4.3.2 | AC-09, 10, 14 |
| FR-30 (Ops view) | 4.3.3 | AC-12 |
| UR-O1, OR-03, [BKL] M-04, DEC-029, DEC-040 | 4.5, 5.3 | AC-15..21, AC-30 |
| FR-34, DEC-046 | 4.6 | AC-22..24 |
| INT-07, DEC-046 | 4.8 | AC-25, 26, 31 |
| X-27, O10 (inbox) | 4.4 | AC-14, AC-32 |
| NFR-03 | 4.5.5, 4.7.3 | AC-17, 23, 25 |
| NFR-04 | 4.7 | AC-13, 23, 26 |
| NFR-07 | 4.2.4 | AC-01, 29 |
| DEC-050, audit item 21 | 4.1, 7.2 | AC-15, 27, 33 |
| G-38, M01 7.3 | 4.2.6 | AC-04 |

[BKL] coverage: M-01 (4.2), M-02 (4.3), M-03 (**moved to M13**), M-04 (4.5). Not in [BKL]: reports, finance exports, saved views, read-model resync, navigation registry, override routing across owners (X-10).

## 12. Approval

| Item | State |
|---|---|
| FDE review | **Pending. Stop here for review** |
| M15-P1..P15 | Proposed; to be approved, changed or rejected by the FDE |
| G-38 | FDE decision needed: M15-P1 (shell first increment in S1) or an API-level S1 criterion |
| O10 | Resolved together with the M13 spec (M13-P1); update module-breakdown 3 (M15 "Backlog" M-01, M-02, M-04) |
| New storage area `exports` | Proposed; request to M01 |
| Interface differences in 7.5 | Aligned to the M05, M09, M13 specs as written; M08 and M11 names used as listed in their 7.1, parameters open (NEW-M15-8) |
| Command edges E1 to E6 (7.2) | **Proposed**; not in module-breakdown 1.1; FDE to rule |
| New gaps NEW-M15-1..10 | To be registered by the FDE |
| Client validation | Not started. Every flagged item above is unvalidated |
| After approval | Record decisions; update `docs/05-traceability/matrix.md`; module-breakdown M15 and M13 scope and hours |

## 13. Changes in response to the cross-spec audit (2026-12-17)
All changes are **Proposed**; none is a decision and nothing is client-validated.
- **Item 17:** names aligned to the providers: `ListOpenCases` is now `ListCases(filters)` (M11); the unnamed Ops outcome operation is M08 `CorrectTask(task, outcome, reason)`; `ListOrdersForDate` is kept because M05 7.1.1 defines it as an alias of `ListOrders(date, all states, Summary, page)`; `TransitionOrder` is called with `override = true`, `reason`, `expectedState` and only the events M05 allows an override for (4.5.2, OV-4); M11 manual resolution is `AssignReplacement(case, cook, note)` (OV-2); M09 export is `ExportData(kind, period, requestId)` with `GetExportStatus`, and M09 returns a file reference, not data. M15-P11, 4.8, 6.1, 7.5, AC-25 changed. M08 and M11 do not define `expectedState` for their operations (NEW-M15-8). X-25 stays open.
- **Item 21:** command edges E1 to E6 listed in 7.2 as Proposed; module-breakdown not edited.
- **Item 16 and related M15 points:** status panel reads M05 `GetOrderEventHistory` and M08 `GetTasksForOrder` (4.3.3); rider-assigned event is `RouteAssigned`; D6 uses M09's published event names; inbox ownership follows M13 (X-27, 4.4.1a).
- **New:** AC-30..AC-33, NEW-M15-8..10.
