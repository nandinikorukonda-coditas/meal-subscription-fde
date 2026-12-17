# Module Spec: M08 Delivery and Container Management

Status: **Draft** (written 2026-12-17, awaiting FDE review). Not Approved. Not client-validated. No application code may be written from this spec until it is Approved (CLAUDE.md rule 4). The rider-app packaging also depends on technical validation V1 (`technology-stack.md` section 9, G-24).
Includes: the former M10 Container Management, merged by DEC-049. The ID M10 is retired. Box tracking is self-contained in section 4.13 and its own workflows, entities and acceptance criteria (marked "Box").
Depends on (calls): M05, M02, M09, M01, maps adapter (DEC-050, `module-breakdown.md` 1.1). **M08 does not call M06.** Nothing calls M08 except the front ends, M12 (reads) and M15 (reads and Ops actions). Events from M08 create no dependency. M08 calls M09 only through `ChargeDelivered`, `ChargeFailedDelivery` and `ReleaseHold`, and M05 through `ListOrders` (projection `Delivery`), `GetOrder` and `TransitionOrder`, exactly as the M05 and M09 specs name them (audit items 4, 5).
Roles: Rider (rider PWA), Ops (routes, assignment, fault confirmation, corrections, box administration), Cook (read only: pickup information and the box balance of own boxes), Customer (read only: own meal status). Finance: none.
Sources: [CALL] 00:02:44, 00:03:12; [REF] 2.4, Gap 5, 9, 10; [BKL] R-01..R-08, S-10, M-09. Registers in `docs/02-registers/`. Parent documents: `module-breakdown.md` section 3 (M08), 4, 4.1, 5; `architecture.md` (P3, P7, 5.3, 9.2, 10, 11); `technology-stack.md` (3.3, 6.5); M01 spec (`docs/04-specs/M01-platform-foundation.md`).

## 0. How to read this spec

### 0.1 Flagging convention
Every User-Decision or FDE-Default this spec relies on is written "**assumes X, pending client validation (DEC-nnn)**". Nothing in the decision log is client-validated.

### 0.2 Status labels used inside this spec
| Label | Meaning here |
|---|---|
| (DEC-nnn) with the flag | Taken from the decision log, status as in section 3.1 |
| **Proposed (M08-Pn)** | A design choice made in this spec that no source or decision states. It is **not** a decision until the FDE approves this spec. Listed in section 3.2 |
| Pending | Needs a client or FDE answer. Behaviour is configurable or provisional |
| **Needed (see 7.2)** | An operation of another module that this spec relies on and that is not named, or differs, in `module-breakdown.md` section 3 |

### 0.3 What this spec does not contain
No code, no table definitions, no API contracts, no screen layouts, no provider names. Technology appears only where `technology-stack.md` already proposes it, as Proposed.

## 1. Purpose and responsibility

M08 gets meals from kitchens to customers, including when the rider has no network, and gets the steel boxes back.

**In scope**
- Delivery tasks generated from M05's orders; stops, routes and the stop limit; manual rider assignment by Ops.
- The rider PWA's server side: day download, command submission, offline sync protocol with pending/synced/rejected states, conflict handling, clock handling.
- Pickup and delivery marking, proof of delivery, drop instructions, rider issue reports.
- Failed deliveries: reason, fault, and the charge or release request to M09.
- The charge request to M09 for a delivered meal.
- Customer-facing meal status (status only, no live location, A-09).
- Supplying the delivery facts that M13 needs for lateness alerts (4.12). M08 does **not** detect lateness (audit item 20, O10, X-27; **Proposed M08-P20**).
- **Steel box tracking** (section 4.13): issue, return, counts per customer and issuing cook, overdue flag, loss record, inventory view.

**Not here**
- The order, its states and its transitions (M05). M08 requests transitions through `TransitionOrder`.
- Money: the charge amount, hold, refund, cook payment (M09). M08 supplies facts and requests.
- Who is at fault beyond the input given here, complaint outcome, compensation (M12, BR-12, BR-13).
- Skip, pause, redirect decisions (M07). M08 reads their effect from the order.
- Replacement of a cook (M11). M08 reads the changed order.
- Rider identity, activation, documents (M02). Rider pay and employment model (not discussed, G-19).
- Box deposit, penalty and loss charge (not at launch, DEC-039).
- Live GPS (A-09), route optimisation (technology-stack 6.5, DEC-029).
- Notification delivery (M13).

## 2. Requirements covered

| ID | Requirement | Source | Status | How M08 covers it |
|---|---|---|---|---|
| FR-18 | Multi-kitchen pickup and drop before lunch | CALL 00:02:44 | Confirmed-Client | 4.1, 4.2 |
| FR-19 | Rider app offline with later sync | CALL 00:02:44, 00:03:12 | Confirmed-Client (need) | 4.5, 4.6 |
| FR-20 | Proof of delivery | REF 2.4; BKL R-04 | FDE-Default | 4.7 |
| FR-21 | Reception-handoff drop instructions | CALL 00:02:44; BKL R-05 | Confirmed-Client | 4.7 |
| FR-22 | Steel box tracking | CALL 00:02:44; BKL R-06 | Confirmed-Client (need) | 4.13 |
| FR-30 | Customer sees meal status through delivery | BKL S-10 | Proposed | 4.11 |
| NFR-01 | Rider app offline-first; idempotent sync | CALL; REF 7.1 | Confirmed-Client (need) | 4.5, 4.6 |
| UR-R1 | Rider: multi-kitchen route, offline, pending/synced state, handoff notes, issue reporting | [REF]; BKL R-01..R-07 | Confirmed-Client (need) | 4.4, 4.5, 4.9 |
| OR-02 | Alerts: late pickup/delivery, box overdue. M13 alone raises late pickup and delivery; M08 supplies delivery facts (4.12) and the box overdue event (4.13.6) | REF Gap 15 | FDE-Default | 4.12, 4.13.6 |
| OR-04 | Daily cycle (delivery part) | REF 9.5 | Proposed | 4.1, 5.1 |
| INT-02 | Maps/routing | architecture 10 | Proposed | 4.2.6 (geocoding adapter only) |
| FIN-05 (supporting) | Refunds for failed deliveries | BKL P-04 | FDE-Default | 4.8, 4.10: M08 requests; M09 posts |
| BR-04 (supporting) | Customer pays only for what they get | CALL 00:01:19 | Confirmed-Client | 4.8.4 |
| NFR-06 (supporting) | Simple, mobile-first, low data | A-05 | Assumption | 4.4.5 |
| NFR-07 (supporting) | English and Hindi | DEC-006 | User-Decision | All rider and Ops text |
| NFR-03 (supporting) | Audit | [REF] 7.1 | Proposed | 4.14 |

Backlog covered: R-01 (4.4), R-02 (4.2), R-03 (4.5), R-04 (4.7), R-05 (4.7), R-06 (4.13), R-07 (4.9), R-08 (4.3), S-10 (4.11), M-09 (4.13.7). Not in [BKL]: charge-request handling and retry (4.10), failed-delivery review (4.8), order-change refresh (4.1.4), delivery facts for M13 lateness alerts (4.12), clock handling (4.6), box handback and collection stops, derived-balance and FIFO rules (4.13). See X-10.

## 3. Decisions relied on

### 3.1 Decision-log items
| DEC | Decision (short) | Status | Flag | Used in |
|---|---|---|---|---|
| DEC-029 | Multi-pickup routes with a stop limit; Ops assigns riders manually at launch | FDE-Default | **assumes** this, pending client validation | 4.2, 4.3 |
| DEC-030 | Proof: timestamp + optional photo + reception-handoff note | FDE-Default | **assumes** this, pending client validation | 4.7 |
| DEC-031 | Failed delivery: customer charged unless fault is Dabba's or the rider's; reason recorded | FDE-Default | **assumes** this, pending client validation | 4.8 |
| DEC-064 | Failed delivery with cook fault: customer not charged; `ReleaseHold(COOK_FAULT)`; Dabba absorbs; cook recovery only after an M12 investigation (BR-13). Extends DEC-031, which is silent on the cook | FDE-Default | **assumes** this, pending client validation | 4.8.4, 4.10 |
| DEC-032 | Offline sync: client-generated event IDs, idempotent; visible pending/synced; terminal states win | FDE-Default | **assumes** this, pending client validation | 4.5, 4.6 |
| DEC-039 | Steel boxes: tracking only, no deposit; overdue flag after N days; loss charge pending | FDE-Default | **assumes** this, pending client validation | 4.13 |
| DEC-058 | Boxes tracked as a count per customer and per issuing cook, not by individual ID | FDE-Default | **assumes** this, pending client validation | 4.13 |
| DEC-049 | M10 merged into M08 | User-Decision | **assumes** this, pending client validation | Whole spec |
| DEC-002 | Rider app is an offline-first PWA | User-Decision | **assumes** this, pending client validation | 4.4, 4.5 |
| DEC-033 | Wallet charged per delivered meal | FDE-Default | **assumes** this, pending client validation | 4.10 |
| DEC-051 | Hold at order generation; converts on delivery; released if fails by Dabba's or rider's fault | User-Decision | **assumes** this, pending client validation (Q23) | 4.8, 4.10 |
| DEC-057 | Cook prep summary after generation; pickup window and delivery deadline are rules | FDE-Default | **assumes** this, pending client validation | 4.12 |
| DEC-050 | Dependency rules: M08 calls M05, M02, M09; not M06; order carries address and group consolidation key | User-Decision | **assumes** these rules, pending client validation | Section 7 |
| DEC-019, DEC-020 | Group: independent member subscriptions; payer separate | User-Decision | **assumes** these, pending client validation | 4.2.3 (consolidation), 4.13 (box per member) |
| DEC-018 | Working days | User-Decision | **assumes** this, pending client validation | 4.1, 4.13.6 |
| DEC-047 | Rules as runtime configuration | FDE-Default | **assumes** this, pending client validation | 4.15 |
| DEC-001 | 50 cooks, 2,000 subscribers | User-Decision | **assumes** this scale, pending client validation | Section 8 |

### 3.2 Decisions made inside this spec (Proposed, for the FDE to approve or change)
None is in the decision log. They keep this spec complete.

| ID | Proposal | Reason |
|---|---|---|
| M08-P1 | The system builds **draft routes**: one draft per kitchen holding that kitchen's drops, split when the stop limit would be exceeded. Ops merges, splits and re-orders stops by hand. No optimisation | [BKL] R-02 "route generation" with DEC-029 manual assignment and technology-stack 6.5 (no routing SDK). Gives a starting point, not a plan |
| M08-P2 | The stop limit counts **every stop** (pickup and drop stops, after consolidation). Exceeding it needs an Ops override with a reason, audited | DEC-029 says only "stop limit". Counting all stops reflects rider workload. Cost: Ops decides on the day |
| M08-P3 | **Facts beat plans.** If a task was reassigned while the original rider was offline and no terminal state is recorded yet, the original rider's Delivered or Failed is accepted (flagged OutOfAssignment). The **first valid terminal command wins**; the later one is Rejected (TerminalAlreadyRecorded). Cancelled by order change is terminal, so later rider commands are Rejected | architecture P7 says a reassigned task gives Rejected. A physical delivery that the server then ignores loses the only evidence. DEC-032 "terminal states win" is kept. See conflict D1 |
| M08-P4 | A Delivered command on a task with no PickedUp is accepted with an **implied pickup** at the same time, flagged PickupNotMarked | Offline, riders forget steps. Rejecting the delivery loses a real fact |
| M08-P5 | Delivered requires a structured **handoff type** (handed to customer, left at reception, left at door); the free-text note is optional; photo is optional (DEC-030) | DEC-030 says "reception-handoff note"; a fixed choice is faster than typing and gives complaint evidence (M12) |
| M08-P6 | The **effective time** of a command is its device time **corrected by the clock offset measured at sync**. If the absolute offset is within `sync.clock_drift_tolerance` the raw device time is used. If beyond, the corrected time is used and the command is flagged ClockDrift for Ops | architecture P7 says "flagging large differences". It does not say which time then counts. The correction uses the time the device sent the batch, not the command age, so long offline periods are harmless |
| M08-P7 | A failed delivery creates a provisional fault from a reason-to-fault table. The charge or the release is requested **only after Ops confirms the fault**. Unconfirmed failures are listed and alerted | DEC-031 makes money depend on fault, which a rider cannot decide. Cost: holds stay until Ops acts |
| M08-P8 | A failure caused by the **cook** (meal not ready, wrong or damaged meal) is **not charged** to the customer. **Now covered by DEC-064 (FDE-Default, pending client validation)**: `ReleaseHold(COOK_FAULT)`; this row stays only as the origin of NEW-M08-1 | DEC-031 names only Dabba and rider. Charging for a cook's failure contradicts BR-04. See NEW-M08-1 |
| M08-P9 | A Rejected command is **kept with its payload** and listed for Ops. The only way to change a terminal state is an explicit audited **Ops correction**, allowed only before the charge or release for that task has been posted | Otherwise a rejection destroys evidence; after posting, changes belong to M12/M09 |
| M08-P10 | The charge or release request is **stored by M08 in the same transaction as the delivery fact** and sent to M09 after commit, with a retry job. A failure of M09 never stops a delivery being recorded | Delivery marking must not depend on a downstream call (architecture 10). Retries are safe because M09 is idempotent by key |
| M08-P11 | The boxes balance is **derived from insert-only movements**. A return that exceeds the balance is accepted and flagged (UnmatchedReturn), never rejected. Overdue is measured in **working days** with the oldest issued boxes matched first (FIFO) | Riders sync in any order, so a return can arrive before the issue it matches. Calendar days would flag every weekend |
| M08-P12 | Ops can add a **box collection stop** to a route (no meal), for customers with outstanding boxes and no deliveries | A paused or ended subscription still holds boxes. No other path exists |
| M08-P13 | At a kitchen stop the rider can record **boxes handed back to the cook**. The inventory view derives "with riders" from it | [BKL] M-09 shows boxes "with cooks, riders, customers". DEC-058 counts only per customer. Handback is the minimum for "with riders" |
| M08-P14 | M08 builds its tasks by **pulling** from M05 (scheduled job and refresh), never because an event arrived. M05 and M07 events only trigger an earlier refresh | DEC-050 and M01 4.5.5: events are notifications, correctness cannot depend on them. See conflict D4 |
| M08-P15 | Rider local data is minimal (day's route, customer first name, phone for calling, address, drop instruction). Local data is cleared at logout or day end **only when no command is unsynced**; otherwise the rider is warned and nothing is cleared | architecture 11 (rider device); NFR-01 |
| M08-P16 | New events: `RouteAssigned`, `RouteChanged`, `RiderStale`, `ClockDriftFlagged`, `ChargeRequestFailed`, `FailedDeliveryUnreviewed` (`TaskLate` withdrawn, M08-P20) | OR-02 needs alerts for stuck work; the module-breakdown list has none of these. `RouteAssigned` is the published name (M13 expects `RiderAssigned`, audit item 19) |
| M08-P17 | New rules owned by M08 (4.15): `delivery.task_generation_time`, `sync.clock_drift_tolerance`, `sync.unsynced_alert_age`, `rider.stale_after`, `delivery.failed_reason_fault_map`, `delivery.failed_review_alert_after`, `box.overdue_check_time` | Every time and threshold is a rule (architecture P4, P5). All values Pending |
| M08-P18 | The customer meal status shows only what the server has recorded and states "last updated at"; it never shows device-local state | Rider offline periods would otherwise show wrong certainty |
| M08-P19 | A rider may only act on tasks that were at some point assigned to that rider (assignment history) | Ownership check for the PWA without blocking P3 |
| M08-P20 | **Lateness is alerted by M13 only.** M08 has no lateness job and publishes no `TaskLate`. It publishes the facts M13 needs (4.12). The customer status still shows a delayed flag computed on read (4.11) | Audit item 20; module-breakdown O10; X-27. Removes duplicate alerts |
| M08-P21 | **No task for an order that is not yet deliverable.** M08 lists only Scheduled and later orders (M05-P34). On `OrderStateChanged(toState = Reassigning)` it **holds** a task it already built (state Held, flag AwaitingReassignment, off the rider's route, route Changed); on Skipped or Cancelled it cancels the task. The Held-task-for-Reassigning-order design of the first draft is withdrawn | Audit item 5; M05-P34 (itself Proposed) |
| M08-P22 | `GetTasksForOrder` is kept as M08's name for the M12 evidence read; its content is fixed in 7.1 (M12 expects the name `GetDeliveryEvidence`) | Audit item 16 |
| M08-P23 | M08 never sends M05 event `OutForDelivery`; "on the way" is derived from PickedUp (4.7.1) | Audit item 26; M05 marks that event optional |

**On approval,** the FDE should record M08-P1..P23 as decisions.

## 4. Business rules

### 4.1 Task generation and order refresh

**4.1.1 Source.** M08 never creates an order. A **delivery task** exists for each M05 order that is deliverable (state Scheduled or later, M05-P34). The order carries what M08 needs, through the `Delivery` projection of `ListOrders` and `GetOrder`: cook, **kitchen pickup point** (address, location, pickup contact name and phone, note, copied by M05 from M03 at generation and at `MoveMeal`, M05-P22), member, address snapshot (address text, location, contact name and phone, drop instruction), group consolidation key, flags, `orderSeq`. M08 does not call M03 or M06 (DEC-050). The price is not needed (M09 holds it).

**4.1.2 Job.** `m08.generate-tasks` (through `Jobs`) runs on a working day at `delivery.task_generation_time` (Pending, M08-P17) for the next delivery date D = `CalendarService.nextWorkingDay(today)` and on demand ("generate now" by Ops). It calls `M05.ListOrders(D, filter {default states: Scheduled, Ready, PickedUp, OutForDelivery}, projection = Delivery, page)` (paged) and creates one task per order not yet having a task. Idempotent per (order, business date). Re-runnable after a fix (M01 4.5.11). A failed or late run publishes `JobRunFailed` / `JobRunLate` through M01. Event `TaskCreated` per task. Orders still PendingHold when the job runs are not listed; they get a task at a later refresh (4.1.4) once M05 reports them Scheduled. The job time must be after M05's `order.generation_time` and the hold step (M05 4.7.3).

**4.1.3 Orders that are not delivered.** M05 hands M08 only Scheduled and later orders (M05-P34), so orders in PendingHold, Skipped, Cancelled or Reassigning get **no task** (**Proposed M08-P21**; the first draft's Held task for Reassigning orders is withdrawn). A task already built for an order that then moves to Reassigning is held or cancelled by the refresh (4.1.4). An order with flag `PickupPointMissing` (M05-P22) or without an address gets a task in state Held, flagged DataMissing, for Ops.

**4.1.4 Order refresh (M08-P14, M08-P21).** A job `m08.order-refresh` runs at an interval during the delivery day (technical setting), at route publication, and when a rider downloads or syncs. It creates tasks for orders that became Scheduled after the main job (`ListOrders` with `filter.updatedAfter`), and compares each non-terminal task with the M05 order (`GetOrder`): state, cook, pickup point, address snapshot, `orderSeq` (a lower `orderSeq` than already seen is ignored). `OrderStateChanged` (including `toState` Scheduled, Reassigning, Skipped, Cancelled), `OrderGenerated`, `MealSkipped`, `MealRedirected` and replacement events may **trigger an earlier run** for that order but are never the only path:
- Order cancelled or skipped: the task becomes Cancelled (terminal) and the route is marked Changed.
- Order moves to Reassigning (`OrderStateChanged(toState = Reassigning)`): the existing task is **held** (state Held, flag AwaitingReassignment), removed from the rider's route and the route marked Changed. A rider command for it that arrives later is Rejected (InvalidTransition from M05, or TaskCancelled if it was cancelled meanwhile). A task already PickedUp is not held (M05 does not move such an order to Reassigning).
- Order back to Scheduled at a new cook after `MoveMeal`: the Held task is Cancelled, and a new task with the new pickup point is created and added to the new kitchen's route (route Changed). If the order ends Cancelled or Skipped while the task is Held, the task is Cancelled.
- Address changed (redirect): the drop stop address is updated; route marked Changed; if a rider already downloaded the route the change is delivered on the next sync.
- Order state shows delivered or failed by another path: the task state is not overwritten (terminal wins).
`RouteChanged` is published with the reason.

### 4.2 Routes and stops (FR-18, BKL R-02)
4.2.1 A **stop** is a pickup stop (one kitchen), a drop stop (one address, one or more orders) or a box collection stop (M08-P12). A **route** is an ordered list of stops for one rider and one delivery date.
4.2.2 **Pickup:** one pickup stop per kitchen per route; a kitchen may appear on several routes (different riders, different orders).
4.2.3 **Consolidation:** orders with the same group consolidation key (same cook, same address; architecture P10) share one drop stop. Orders for different cooks never share a pickup. **Assumes** DEC-029, pending client validation.
4.2.4 **Drafts (M08-P1).** Ops triggers or the generation job creates draft routes: one per kitchen, split so that no draft exceeds the stop limit. Ops merges, splits, adds and re-orders stops. The system does not optimise the sequence. Straight-line distances from geocodes may be shown if available (4.2.6).
4.2.5 **Stop limit (M08-P2).** Rule `route.stop_limit` (count, **Pending**, DEC-029). A route with more stops than the limit can be saved only with an Ops override reason, recorded. If the rule is NotSet no limit is enforced and the draft generator uses one draft per kitchen without splitting; the launch-readiness report lists the rule.
4.2.6 **Geocoding.** Through the maps adapter port (INT-02, technology-stack 6.5): geocode drop addresses lacking coordinates and cache the result on the stop (M08 data). Failure is not blocking: Ops routes manually (architecture 10). No route optimisation, no embedded map; the rider opens the destination in the phone's own map application by link.
4.2.7 **Route states:** Draft, Assigned (rider chosen), Published (visible to the rider), InProgress (first command received), Completed (all tasks terminal), Cancelled. A Published route can be edited; every edit sets Changed and a new route version (4.4.2).
4.2.8 **Late additions:** a task created after publication is added to its kitchen's route or to a new draft and flagged "added after publication" for Ops.

### 4.3 Rider assignment (BKL R-08, DEC-029)
4.3.1 Ops assigns a rider to a route (`AssignRider`). **Assumes** manual assignment at launch, pending client validation (DEC-029).
4.3.2 The rider must be an active rider according to M02 (**Needed**, 7.2). Rider employment model and pay are out of scope (G-19).
4.3.3 Reassignment is allowed at any time before Completed. It records an assignment history row; the previous rider's later commands are judged by 4.5.7. `RouteAssigned` is published (payload: route, rider, delivery date, route version, previous rider if any; M13 notifies the rider). The name stays `RouteAssigned`; M13 expects `RiderAssigned` and must consume `RouteAssigned` (audit item 19).
4.3.4 A rider may hold several routes on one date. No overlap rule at launch.

### 4.4 Rider day and rider app (FR-19, UR-R1, BKL R-01)
4.4.1 **Day download** (`GetRiderDay`): for the authenticated rider and a business date: published routes with route version, stops in order, items (order references), meal counts per pickup, drop addresses with drop instruction and contact name and phone, kitchen pickup point and contact, outstanding boxes to collect per drop (4.13.5), the pickup window and delivery deadline, and the server time. The rider app stores it locally (IndexedDB, technology-stack 3.3).
4.4.2 **Route version.** Every Published edit increments the route version. The device sends the version it holds with each batch; the server returns changes (new, changed or cancelled tasks) with the response.
4.4.3 **Offline-first.** After one morning download the whole day's work is usable with no network. Every action is saved locally first as a command (4.5.1). Commands persist across app restart and device restart.
4.4.4 **Sync triggers.** On app open, when connectivity returns while the app is open, on a manual "sync now", and by background sync where the browser supports it. The design does not rely on background sync (architecture P7, technology-stack 3.3). The result of the iOS spike (V1, G-24) decides the packaging; failure reopens DEC-002.
4.4.5 **Rider interface.** Large controls, English and Hindi, few taps (NFR-06, NFR-07, A-05). Each command shows Pending, Synced or Rejected; a Rejected one shows the reason and stays visible until the rider acknowledges it. A visible count of unsynced commands is always shown.
4.4.6 **Local data (M08-P15).** The device holds only what 4.4.1 lists. It is cleared at logout or day end only when no command is Pending; otherwise the rider is warned and nothing is cleared. Storage persistence is requested; unsynced commands are the highest-value data (technology-stack 3.3).
4.4.7 **Updates.** A new app release is installed on next open, never mid-route (architecture 13).
4.4.8 **Privacy.** Customer phone and address are visible only on the assigned rider's published routes; Ops can end a rider's session through M02 (stolen phone, architecture 11). Remote wipe of an offline device is not possible (NEW-M08-8).

### 4.5 Command protocol and sync (DEC-032, architecture P7, NFR-01)
**Assumes** client-generated event IDs, idempotent sync, visible pending/synced state and terminal states win, pending client validation (DEC-032).

4.5.1 **Command.** Created on the device: `clientCommandId` (globally unique, generated on the device), device ID, a per-device sequence number, type, target (task, stop or box context), payload, `deviceTime`, the route version held. Types: PickedUp, Delivered, Failed, Note, PhotoAttached, IssueReport, BoxIssued, BoxReturned, BoxHandback, BoxCollected (the same as BoxReturned at a collection stop).
4.5.2 **Batch.** `SubmitCommands(rider, batch)`: the batch holds the commands in sequence order, the device time **at send** and a device status (pending count, age of the oldest pending command, app version). An empty batch is a valid heartbeat.
4.5.3 **Per-command processing.** Each command runs inside `Idempotency.run(scope "m08.rider-command", key = clientCommandId, fingerprint = content hash, action)` (M01 4.5.6): the first call applies and stores the result; a repeat with the same content returns the stored result without applying again; the same ID with different content is Rejected (IdConflict) and logged as an anomaly. Commands in a batch are processed in sequence order. A gap in sequence numbers does not delay later commands.
4.5.4 **Results.** Each command gets exactly one of: **Synced** (applied, or a duplicate acknowledged), **Rejected** with a reason code and translation key, or **Retry** (transient server fault; nothing stored; the device keeps the command Pending and tries again). The device shows Pending until it has a Synced or Rejected answer.
4.5.5 **Rejection reasons** (initial list): TaskNotFound, NotYourTask (never assigned to this rider, M08-P19), TerminalAlreadyRecorded, TaskCancelled, OrderCancelled, InvalidTransition (M05 refused), IdConflict, PhotoRejected (type or size, M01 4.6.4), DeviceTimeImplausible (4.6.4). A Rejected command is **kept with its payload**, listed for Ops, and publishes `SyncRejected` (M08-P9).
4.5.6 **Terminal states.** Task states Delivered, Failed and Cancelled are terminal. After a terminal state only evidence is accepted: PhotoAttached, Note, IssueReport, box commands for that stop. Any other command is Rejected (TerminalAlreadyRecorded or TaskCancelled). **Assumes** DEC-032, pending client validation.
4.5.7 **Conflict matrix.**

| Situation while the rider was offline | Outcome |
|---|---|
| Rider A acts on a task Ops reassigned to rider B; no terminal state yet | A's Delivered or Failed is **accepted**, flagged OutOfAssignment, Ops alerted; B's later terminal command is Rejected (M08-P3). Non-terminal commands from A are accepted |
| B already recorded a terminal state | A's command Rejected (TerminalAlreadyRecorded), kept for Ops |
| Task Cancelled by an order change | Any rider command except evidence Rejected (TaskCancelled); kept; Ops alerted so that a physically delivered meal can be resolved by Ops correction (M08-P9) |
| Rider marks Delivered without PickedUp | Accepted with implied pickup (M08-P4) |
| Duplicate PickedUp | Synced (duplicate), no second effect |
| Order already Delivered/Failed in M05 by an Ops correction | Rider command Rejected (InvalidTransition) |
| Photo arrives after the delivery | Accepted as evidence on the task |

4.5.8 **M05 is the authority for the order.** Applying PickedUp, Delivered or Failed includes a call to M05 `TransitionOrder(order, event, payload, actor, occurredAt = effective time, key, expectedState?)` with event PickedUp, Delivered or DeliveryFailed (the DeliveryFailed payload carries the reason code and the provisional fault party, 4.8.3). The key is derived from `clientCommandId`. If M05 refuses with `InvalidTransition`, `StateMismatch` or `TerminalWins`, the command is Rejected (InvalidTransition) and nothing else is stored; `Busy` (M05 Transient) gives Retry (4.5.4); other codes (`OrderNotFound`, `CallerNotAllowed`) are Rejected and logged as anomalies.
4.5.9 **Unsynced aging.** The server cannot see commands that never arrive. It detects (a) a batch whose oldest command is older than `sync.unsynced_alert_age` (device status or `deviceTime`) and publishes `UnsyncedCommandsAged`; (b) a rider with a Published, InProgress route who has not synced for `rider.stale_after` and publishes `RiderStale` (job `m08.stale-riders`). Both thresholds are rules, **Pending**; with NotSet the checks are skipped and the job run records "rule not set".
4.5.10 **Ordering and payout.** Delivery time, not sync time, decides the order of events, the weekly payout week and the day a meal is charged (proposed in architecture P7; **Proposed, pending FDE ruling G-90, M09-P27**, not decided). M08 therefore passes its effective time to M09 as `deliveredAt` or `failedAt` and passes **no business date**: M09 derives the reference date from that time (4.10, 7.2). The alternative (sync time) would only change which instant M08 passes. M08 still derives business dates for its own box movements and events (4.6.3).

### 4.6 Time (architecture P7, C7)
4.6.1 The server stores per command: device time, receipt time (`Clock.now()`), offset measured at the batch (receipt time minus device time at send), effective time, and flags.
4.6.2 Effective time (M08-P6): within tolerance (`sync.clock_drift_tolerance`, Pending) the raw device time; beyond it, device time plus the offset. Beyond tolerance publishes `ClockDriftFlagged` once per rider per day and marks the commands ClockDrift.
4.6.3 The business date of an event is `Clock.businessDateOf(effective time)`. A meal delivered on Monday and synced on Tuesday belongs to Monday.
4.6.4 An effective time more than a configurable margin (technical setting) in the future of the receipt time, or earlier than the start of the rider's route date, makes the command Rejected (DeviceTimeImplausible).
4.6.5 If the tolerance rule is NotSet the raw device time is used and all commands carry the flag "tolerance not set"; this is listed in the launch-readiness report.

### 4.7 Pickup, delivery, proof (FR-20, FR-21, BKL R-04, R-05)
4.7.1 **Pickup.** The rider marks a pickup stop picked up (all orders) or marks individual orders; a missing meal is reported by IssueReport (MealMissing). Effect: task PickedUp; M05 `TransitionOrder(order, PickedUp)` for each order (4.5.8). M08 maps "on the way" in the customer status to PickedUp (4.11). **M08 never sends the M05 event `OutForDelivery`** (M05 marks it optional, M05 4.8 row 8; **Proposed M08-P23**); M05 accepts Delivered and DeliveryFailed from PickedUp. If the FDE wants a separate "out for delivery" step, M08 would add a rider command and send it.
4.7.2 **Delivery proof (DEC-030).** A Delivered command carries: effective timestamp (4.6), handoff type (**Proposed M08-P5**), optional free-text note, optional photo. **Assumes** timestamp plus optional photo plus reception-handoff note, pending client validation (DEC-030). A delivery is valid without a photo.
4.7.3 **Photo.** A separate command (PhotoAttached) with its own client ID, uploaded when connectivity allows, linked to the task. Stored through `FileStorage` area `evidence`, signed access only (M01 4.6). Compressed on the device. A rejected photo does not affect the delivery.
4.7.4 **Drop instructions.** The stop shows the order's drop instruction (for example "reception only, do not go past reception") from the address snapshot.
4.7.5 **Effect of Delivered.** In one transaction: task Delivered, M05 `TransitionOrder(order, Delivered)`, proof stored, a ChargeRequest of kind ChargeDelivered (4.10), audit entry (category orders), outbox event `Delivered`. The charge itself is requested after commit.
4.7.6 **Box fields** at a drop: optional issued and returned counts (4.13.3).

### 4.8 Failed delivery (DEC-031, G-09)
**Assumes** a failed delivery is charged unless the fault is Dabba's or the rider's, pending client validation (DEC-031), and **assumes** a cook-caused failure is not charged either, pending client validation (DEC-064).

4.8.1 The rider marks Failed with a reason from a fixed list (initial list: CustomerUnavailable, CustomerRefused, WrongAddress, NoAccess, KitchenNotReady, MealMissingOrDamaged, RiderProblem, Other), optional note and photo.
4.8.2 Effect: task Failed (terminal), M05 `TransitionOrder(order, DeliveryFailed)` with payload reason code and the provisional fault party (M05 has no later update of the fault, NEW-M08-10), `DeliveryFailed` event (Ops alert via M13).
4.8.3 **Provisional fault.** From the rule `delivery.failed_reason_fault_map` (reason to fault party: Customer, Cook, Rider, Dabba, Unknown). The rule is **Pending**; NotSet means every failure is provisionally Unknown. A starting table for the FDE and client, **Proposed** and not seeded: CustomerUnavailable, CustomerRefused, WrongAddress map to Customer; KitchenNotReady, MealMissingOrDamaged to Cook; RiderProblem to Rider; NoAccess, Other to Unknown.
4.8.4 **Ops confirmation (M08-P7).** Ops opens the unconfirmed failures, sets the fault (mandatory reason if different from provisional), and confirms. Then M08 stores a ChargeRequest, mapped by confirmed fault party:

| Confirmed fault | M09 call | Effect |
|---|---|---|
| Customer | `ChargeFailedDelivery(orderRef, failedAt = effective time, key)` | Customer charged (DEC-031) |
| Dabba | `ReleaseHold(orderRef, DABBA_FAULT, key)` | Not charged |
| Rider | `ReleaseHold(orderRef, RIDER_FAULT, key)` | Not charged |
| Cook | `ReleaseHold(orderRef, COOK_FAULT, key)` | Not charged; Dabba absorbs; no cook earnings; cook recovery only after an M12 investigation (BR-13). **Assumes** this, pending client validation (DEC-064) |

M08 posts no cost, no cook debit and no compensation; M12 and M09 decide any recovery (BR-12, BR-13). Unknown cannot be confirmed; Ops must choose.
4.8.5 Until confirmation the hold remains. A job `m08.failed-review` publishes `FailedDeliveryUnreviewed` for failures unconfirmed after `delivery.failed_review_alert_after` (rule, Pending).
4.8.6 The disposition of the food after a failed delivery is not specified (NEW-M08-2).
4.8.7 Disputes after posting go to M12 (complaints). M08 does not reverse a posted charge (M08-P9).

### 4.9 Rider issue reports (BKL R-07)
Types: KitchenLate, KitchenClosed, MealMissing, CustomerUnavailable, NoAccess, AddressProblem, VehicleProblem, Other; free text, optional photo; linked to a stop or task; evidence time as 4.6. An issue report changes no task state. It publishes `RiderIssueReported` (Ops alert). It is part of the order's evidence (M12 reads it).

### 4.10 Charge and release requests to M09 (FR-20, DEC-033, DEC-051, DEC-064)
4.10.1 A **ChargeRequest** is a row owned by M08 written in the **same transaction** as the delivery fact (Delivered) or after the Ops confirmation (Failed) (M08-P10). It holds order ref, **kind** (ChargeDelivered, ChargeFailedDelivery, ReleaseHold), for ReleaseHold the reason (DABBA_FAULT, RIDER_FAULT, COOK_FAULT), the confirmed fault party, the effective time (sent as `deliveredAt` or `failedAt`), rule version IDs used (fault map), status (Pending, Posted, Failed), M09 result and posting reference, attempts, error code. There is no outcome or business-date field to send: M09's operations take neither (M09-P28).
4.10.2 Sending: right after commit, and by the job `m08.charge-requests` which retries Pending rows with back-off. The idempotency key is derived from the order and kind so a repeat never posts twice (M09 is idempotent by key). **Assumes** DEC-033, DEC-051 and DEC-064, pending client validation. The calls are exactly `ChargeDelivered(orderRef, deliveredAt, key)`, `ChargeFailedDelivery(orderRef, failedAt, key)` and `ReleaseHold(orderRef, reason, key)` (M09 7.1).
4.10.3 **Error classes (M09-P22, M09 7.1.2).** A **Transient** answer (`Busy`, `ProviderUnavailable`, `StorageUnavailable`) leaves the row Pending and is retried with the **same key**; it never rolls back or blocks the delivery fact. Any **Permanent** answer (for example `NoHold`, `AlreadyResolved(state)`, `InvalidReason`, `RequesterNotAllowed`, `IdempotencyConflict`) sets the row Failed, publishes `ChargeRequestFailed` (Ops alert, Finance visible; payload includes the M09 code and state) and is **never retried**; it is never silently dropped. M08 shows `AlreadyResolved` to Ops as a reconciliation case (terminal states win, DEC-032). A repeat with the same key that M09 answers with the stored result counts as Posted.
4.10.4 M08 decides **nothing** about the amount (O3, O4). It passes the order reference, the event time and, for a release, the fault reason.

### 4.11 Customer-facing meal status (FR-30, BKL S-10, A-09)
4.11.1 `GetOrderStatus(order)` returns: a status key (Scheduled, Being prepared or Ready, On the way (M05 state PickedUp or OutForDelivery), Delivered, Not delivered, Skipped), the time of the last server-recorded change, the expected deadline (`delivery.deadline`), a delayed flag after the deadline computed on read (display only; it raises no alert, 4.12), delivered time, and a generic customer-safe reason for not delivered. No rider position, no rider phone (A-09, M08-P18).
4.11.2 Built from M05's order state and M08's task facts. Only the customer who owns the order may read it (M05 order owner through `OwnershipPolicy`). Group members see their own orders only (G-30 open for the payer).
4.11.3 When the rider has no network the status lags; the screen shows "updated at" (M08-P18).

### 4.12 Lateness: facts for M13 (OR-02)
**Proposed (M08-P20), pending FDE ruling:** M13 alone owns lateness alerting (module-breakdown O10, X-27, audit item 20). M08 runs **no lateness job** and publishes **no `TaskLate`** event. M08 supplies the facts M13 compares with the rules `pickup.window` and `delivery.deadline` (both Pending, DEC-057, G-26, G-29):
- `TaskCreated` carries task ref, order ref, delivery date, cook, kitchen (pickup stop) and route reference if any;
- `PickedUp` and `Delivered` carry task ref, order ref, cook and the **effective time** (4.6); `DeliveryFailed` the same plus reason code;
- `RouteAssigned` and `RouteChanged` (6.3) tell M13 which tasks are covered.
M13 also reads the order state from M05 (M08 moves it through `TransitionOrder`, DEC-062). M08 does not read `pickup.window` for any alert; it shows the window and deadline to the rider (4.4.1) and uses the deadline for the customer's delayed flag (4.11). Sync-related alerts (`RiderStale`, `UnsyncedCommandsAged`, `SyncRejected`) stay with M08 because only M08 can see them; they are not lateness of a meal.

### 4.13 Container (steel box) tracking (FR-22, DEC-039, DEC-058; former M10)
**Assumes** tracking only, no deposit, overdue flag after N days, loss charge pending, pending client validation (DEC-039). **Assumes** a count per customer and per issuing cook, not individual IDs, pending client validation (DEC-058). This decision settles the conflict between individual box IDs ([REF] Gap 10) and a count per customer ([BKL] R-06) in favour of the count (G-10).

**4.13.1 Unit of tracking.** A **balance** is the number of boxes outstanding for one pair (customer, issuing cook). The customer is the member whose order the box was issued for (M08 never knows the group, DEC-050). The issuing cook is the cook of the order at the time of issue (a replacement cook owns the boxes of the replaced meal).
4.13.2 **Movements** (insert-only, never edited): Issue (+), Return (-), Lost (-, by Ops), OpsAdjust (+ or -, by Ops with reason), Handback (boxes handed back to a cook at a kitchen stop, informational, M08-P13). Each movement has: customer, cook, quantity (positive integer), type, source (rider command or Ops), task/stop reference, effective time and business date, client command ID (idempotency).
4.13.3 **Recording by the rider.** At a drop with Delivered the rider records boxes issued (default prefilled 1; one meal per subscription per day, A-08) and boxes returned. At a box collection stop the rider records boxes returned. At a kitchen pickup stop the rider may record boxes handed back. These are commands in the sync protocol (4.5) and idempotent by `clientCommandId`. **Issue is accepted only together with a Delivered task or on Ops entry**; a failed delivery issues no box.
4.13.4 **Balance (derived).** Balance(customer, cook) = sum of Issue - Return - Lost + OpsAdjust. A balance may go negative when a Return syncs before the Issue it matches (M08-P11); the movement is accepted and flagged UnmatchedReturn for Ops. Balances are recalculated from movements in effective-time order; a late-arriving movement never needs a rejection.
4.13.5 **Visibility.** The rider sees, per drop, the outstanding boxes of that customer by cook (to collect). Ops sees the inventory view (4.13.7). The cook sees the balances of boxes issued for the cook (read only). The customer's own view of boxes is not specified (not asked in sources).
4.13.6 **Overdue (OR-02).** Boxes outstanding are matched FIFO: Returns and Lost consume the oldest unmatched Issues of the pair first. An unmatched Issue is **overdue** when the number of working days **after** its issue business date up to and including today (`CalendarService.listWorkingDays(issueDate + 1, today)`) is **greater than** `box.overdue_days` (**Pending**, DEC-039, G-10). The daily job `m08.box-overdue` (time `box.overdue_check_time`, Pending) creates an open BoxOverdueFlag per (customer, cook) when overdue boxes exist and publishes `BoxOverdue` **once per flag**; the flag closes itself when the overdue boxes are matched or lost. If `box.overdue_days` is NotSet no flags are created. Working days, not calendar days, so a weekend alone never flags a box (M08-P11).
4.13.7 **Inventory view (BKL M-09).** For Ops, by cook and by customer: boxes outstanding with customers, overdue, lost, unmatched returns, and "with riders" (returned by customers and not yet handed back at a kitchen: Return minus Handback per cook). "With cooks" stock is **not tracked**: the stock a cook owns is not known (NEW-M08-3). `ListOverdueBoxes` serves M15.
4.13.8 **Loss (DEC-039).** Ops records Lost for a count with a reason. It removes the boxes from the balance, publishes `BoxLost`, and **posts nothing** (loss charge Pending; no deposit; M09 box-charge account is reserved and unused, architecture P2). When a loss charge is decided later it is a new M09 request.
4.13.9 **Collection stops (M08-P12).** Ops can create a collection stop for a customer with a balance and add it to a route. The rider records the return there. Needed for paused, ended or unsubscribed customers. Collection at the end of a subscription is not otherwise triggered (NEW-M08-4).
4.13.10 **What boxes do not do:** no deposit, no penalty, no charge, no block of any order or subscription at launch.

### 4.14 Audit and records
`AuditService.record` entries (same transaction): route assignment and reassignment; stop-limit override; Ops fault confirmation; Ops correction of a task; rider command rejections; ChargeRequest creation and result; box Lost and OpsAdjust. Category: orders, override. Delivery photos and customer data are not copied into audit entries (M01 4.3.4).

### 4.15 Rules M08 owns or uses
Values through `ConfigService` as of the delivery date; the version ID is stored with each decision (M01 4.1.6). All new keys are Proposed additions to the M01 4.1.9 catalogue (M08-P17).

| Key | Type | Initial value | Value status | Note |
|---|---|---|---|---|
| `route.stop_limit` | count | none | Pending (DEC-029) | In M01 catalogue |
| `box.overdue_days` | count | none | Pending (DEC-039, G-10) | In M01 catalogue; unit proposed as working days |
| `pickup.window` | window (time of day) | none | Pending (DEC-057, G-26, G-29) | In M01 catalogue. M08 only displays it; M13 alerts on it (4.12) |
| `delivery.deadline` | time of day | none | Pending (DEC-057, G-26) | In M01 catalogue. M08 displays it and uses it for the status delayed flag; M13 alerts on it (4.12) |
| `delivery.task_generation_time` | time of day | none | Pending | **New**, Proposed. Not before M05's `order.generation_time` |
| `sync.clock_drift_tolerance` | duration | none | Pending | **New**, Proposed. NotSet: raw device time, flagged |
| `sync.unsynced_alert_age` | duration | none | Pending | **New**, Proposed |
| `rider.stale_after` | duration | none | Pending | **New**, Proposed |
| `delivery.failed_reason_fault_map` | table | none | Pending; 4.8.3 table Proposed | **New**, Proposed. NotSet: all failures provisional Unknown |
| `delivery.failed_review_alert_after` | duration | none | Pending | **New**, Proposed |
| `box.overdue_check_time` | time of day | none | Pending | **New**, Proposed |

`redirect.route_freeze_time` is read here only to decide when address changes stop being applied to Published routes without Ops action (value Pending; owner M07). Launch-critical: `route.stop_limit` (if routes are to be capped), `delivery.deadline`, `pickup.window`, `delivery.failed_reason_fault_map`, `delivery.task_generation_time` (Ops decision).

## 5. Workflows

### 5.1 Tasks and routes (happy path)
1. After orders are generated for D, `m08.generate-tasks` creates tasks (4.1.2).
2. Draft routes are created per kitchen (M08-P1). Ops merges, splits, reorders; stop limit checked (4.2.5).
3. Ops assigns a rider (M02 active check) and publishes. `RouteAssigned` is published.
4. Until delivery, `m08.order-refresh` keeps tasks in step with M05 (4.1.4).

| Exception | Result |
|---|---|
| No orders for D | Empty run recorded; no routes |
| Order generation failed (M05 `OrderGenerationFailed`) | M08 task job finds no orders; run record shows 0; Ops alerted by M05's event |
| Order without kitchen pickup point (flag `PickupPointMissing`) or address data | Task created in state Held, flagged DataMissing for Ops |
| Order moves to Reassigning after a task exists | Task held and removed from the route (4.1.4); no task is built for Reassigning orders |
| Geocode failure | Stop without coordinates; Ops routes manually |
| Route exceeds the stop limit | Override reason required |
| Inactive rider | Assignment rejected |

### 5.2 Rider works offline and syncs (happy path)
1. Rider opens the app online, downloads the day (4.4.1).
2. Offline, the rider marks pickups and deliveries. Each action is saved as a command and shows Pending.
3. Connectivity returns or the app is opened. The app sends a batch.
4. The server processes each command (4.5.3): applies, calls M05, writes proof and ChargeRequest, replies Synced or Rejected.
5. The device updates each command's state. The response includes route changes.
6. After commit, ChargeRequests are sent to M09 (4.10).

| Exception | Result |
|---|---|
| Connection drops mid-batch | Commands without an answer stay Pending and are resent; duplicates are harmless |
| Server fault on one command | Retry; others continue |
| Phone restarts | Commands persist; sync on next open |
| Rider logs out with Pending commands | Warned; local data kept (M08-P15) |
| Clock off by hours | Corrected time used; flagged (4.6) |

### 5.3 Conflict while offline
Handled by the matrix in 4.5.7. Ops sees each rejected command with payload in the rejected list, and can apply an Ops correction (5.9).

### 5.4 Failed delivery and Ops review
Rider marks Failed with reason. Server records, provisional fault from the map, `DeliveryFailed` published. Ops reviews, confirms fault, ChargeRequest stored and sent: `ChargeFailedDelivery` for Customer, `ReleaseHold` with DABBA_FAULT, RIDER_FAULT or COOK_FAULT otherwise (4.8.4). M09 Transient errors are retried with the same key; Permanent ones end as Failed with `ChargeRequestFailed` (4.10.3).

### 5.5 Rider issue
Rider reports an issue (online or queued). `RiderIssueReported`. Ops reacts through the console (M15); M08 has no reply channel to the rider at launch.

### 5.6 Order changes after tasks exist
Skip by Ops exception, redirect, replacement (Reassigning, then Scheduled at the new cook): handled by the refresh in 4.1.4.

### 5.7 Box issue and return (Box)
1. At a drop the app shows outstanding boxes for the customer by cook.
2. Rider records issued and returned counts with the Delivered command (or on a collection stop).
3. Server stores movements idempotently, updates the derived balance.
4. Daily job flags overdue boxes (4.13.6). `BoxOverdue` is published once per flag.

| Exception | Result |
|---|---|
| Return larger than balance | Accepted, UnmatchedReturn flagged |
| Duplicate command | Synced, one movement |
| Failed delivery | No issue accepted |
| Customer returns boxes with no delivery | Collection stop or OpsAdjust |

### 5.8 Box loss and adjustment (Box)
Ops records Lost or OpsAdjust with a reason. Balance recalculated. `BoxLost` published. No money posted.

### 5.9 Ops correction of a task
Ops opens a task (typically a Rejected command), enters a reason, and sets the outcome (Delivered or Failed or Cancelled). Allowed only if no ChargeRequest for the task has been Posted (M08-P9). Audited (override). If the correction needs a charge, 4.10 applies. After posting, use M12/M09.

### 5.10 Daily jobs
`m08.generate-tasks`, `m08.order-refresh`, `m08.charge-requests`, `m08.stale-riders`, `m08.failed-review`, `m08.box-overdue`. All through M01 `Jobs`, idempotent per business date, run history visible to Ops.

## 6. Data entities and key constraints

### 6.1 Entities owned by M08
Conceptual.

| Entity | Key fields | Constraints |
|---|---|---|
| DeliveryTask | order ref, business date, last seen `orderSeq`, state (Held, Planned, Assigned, PickedUp, Delivered, Failed, Cancelled), pickup stop, drop stop, flags (OutOfAssignment, PickupNotMarked, DataMissing, AwaitingReassignment) | One active task per order; Delivered, Failed, Cancelled terminal (changed only by audited Ops correction before posting) |
| Route | ID, delivery date, rider, state, version, stop count, override reason | One active assignment per route; version increments on Published edits |
| Stop | route, sequence, type (Pickup, Drop, BoxCollection), location snapshot, coordinates (cached), items | Pickup stop per kitchen per route; drop stop per consolidation key |
| Assignment | route, rider, assigned by/at, ended at | History kept; task commands are checked against history |
| RiderCommand | clientCommandId, rider, device, sequence, type, target, payload, device time, receipt time, offset, effective time, result (Synced, Rejected), reason, flags | Unique clientCommandId; payload retained even when Rejected |
| ProofItem | task, handoff type, note, photo ref (area `evidence`), effective time | Photo optional |
| IssueReport | rider, task/stop, type, text, photo ref, effective time | Insert-only |
| FailureReview | task, reason, provisional fault, confirmed fault, confirmed by/at, reason for change | One per Failed task; confirmed fault never Unknown |
| ChargeRequest | order, kind (ChargeDelivered, ChargeFailedDelivery, ReleaseHold), release reason, confirmed fault, effective time, rule version IDs, status, M09 result and posting ref, error code, attempts, key | Unique per order (one resolution per order; a Pending row is replaced only by an audited Ops correction) |
| DeviceStatus | rider, device, last sync, pending count, oldest pending age, app version | Latest row per device |
| BoxMovement | customer, cook, type, quantity, source, task/stop ref, effective time and business date, client command ID, reason | Insert-only; quantity positive; unique client command ID |
| BoxBalance | customer, cook, outstanding | Derived; rebuilt from movements; mismatch with movements is an error |
| BoxOverdueFlag | customer, cook, opened, closed, oldest overdue issue date | At most one open per (customer, cook) |

### 6.2 Invariants the database must enforce
1. A client command ID is unique per scope (architecture 8.2 item 3).
2. A task in a terminal state is not updated except by the audited correction path.
3. A ChargeRequest is unique per order; a posting or release for an order is requested once.
4. Box movements are insert-only; the derived balance equals the sum of movements.
5. A route's stop count is within the limit unless an override reason exists.
6. At most one open overdue flag per (customer, cook).

### 6.3 Events published
| Event | When | Main consumers | Note |
|---|---|---|---|
| `TaskCreated` | Task generated | M13, M15 | In module-breakdown 5. Payload: task ref, order ref, delivery date, cook, kitchen, route ref (4.12) |
| `PickedUp` | Pickup recorded | M05 (via call, not event), M12, M13, M15 | In module-breakdown 5. Event is a notification only. Payload: task, order, cook, effective time |
| `Delivered` | Delivery recorded | M12, M13, M14, M15 | In module-breakdown 5. M14 learns of delivered meals here. Payload: task, order, cook, effective time |
| `DeliveryFailed` | Failure recorded | M12, M13, M15 | In module-breakdown 5. Payload: task, order, cook, effective time, reason code |
| `RiderIssueReported` | Issue stored | M12, M13, M15 | In module-breakdown 5 |
| `SyncRejected` | A command Rejected | M13, M15 | In module-breakdown 5 |
| `UnsyncedCommandsAged` | 4.5.9 (a) | M13, M15 | In module-breakdown 5 |
| `BoxOverdue`, `BoxLost` | 4.13.6, 4.13.8 | M13, M15 | In module-breakdown 5 |
| `RouteAssigned`, `RouteChanged` | Assignment; Published edit or refresh change | M13, M15 | **New**, Proposed. `RouteAssigned` is not renamed; M13 expects `RiderAssigned` (audit item 19) |
| `RiderStale` | 4.5.9 (b) | M13, M15 | **New**, Proposed |
| `ClockDriftFlagged` | 4.6.2 | M15 | **New**, Proposed |
| `ChargeRequestFailed` | 4.10.3 | M13, M15 | **New**, Proposed |
| `FailedDeliveryUnreviewed` | 4.8.5 | M13, M15 | **New**, Proposed |

M08 publishes no `TaskLate` (M08-P20) and no event named for the M05 `OutForDelivery`. Events are notifications only. M05 changes the order because M08 **calls** `TransitionOrder`; M09 posts because M08 **calls** M09. No event causes a state change in another module (DEC-050, M01 4.5.5).

## 7. Interfaces

### 7.1 Provided
| Operation | Purpose | Notes |
|---|---|---|
| `GetRiderDay(rider, date)` | Day download | module-breakdown name |
| `SubmitCommands(rider, batch)` | Sync | module-breakdown name |
| `AssignRider(route, rider)` | Ops assignment | module-breakdown name |
| `GetOrderStatus(order)` | Customer status | module-breakdown name |
| `RecordBoxIssue`, `RecordBoxReturn` | Box movements (rider commands call these; Ops use) | module-breakdown names |
| `ListOverdueBoxes()` | Overdue list | module-breakdown name; used by M15 |
| `GenerateDraftRoutes(date)`, `EditRoute`, `PublishRoute` | Ops route building | **Needed**, not in breakdown |
| `ConfirmFault(task, fault, reason)`, `ListFailures` | Ops review | **Needed** |
| `CorrectTask(task, outcome, reason)`, `ListRejectedCommands` | Ops correction | **Needed** |
| `RecordBoxLoss`, `AdjustBox`, `GetBoxInventory`, `CreateCollectionStop` | Box administration | **Needed** |
| `GetTasksForOrder(order)` | M12 evidence read (M08-P22). M12's draft names it `GetDeliveryEvidence(order)`; **M08 keeps its own name** and M12 adapts (audit item 16). Read only; Ops role checked through `PermissionChecker`; M12 enforces its own access | **Needed** (M12 calls M08). Returns, for every task ever linked to the order (the active one and Cancelled ones after a replacement or redirect), **Proposed**: task state history with effective, device and receipt times; assignment history (rider refs, OutOfAssignment flag); proof items (effective time, handoff type, note, photo file keys in area `evidence`, not signed links); linked rider issue reports (type, text, time, photo keys); failure reason, provisional and confirmed fault, who confirmed and when; failed or retried attempts as the Rejected and Synced commands for the task (type, result, reason, times, clock flags); flags (PickupNotMarked, ClockDrift, OutOfAssignment). It returns no customer phone or address copy and no rider position |

### 7.2 Assumed interfaces of other modules (called by M08)
Names below are those of the M05 and M09 specs as written now (M05 7.1, M09 7.1; audit items 4, 5); providers win. M02 is written earlier.

**M01 (specified):** `ConfigService`, `CalendarService` (`nextWorkingDay`, `listWorkingDays`), `Clock` (`now`, `businessDate`, `businessDateOf`), `AuditService`, `EventPublisher`, `Idempotency.run`, `Jobs`, `FileStorage` (`put`, `getSignedUrl`, `exists`, area `evidence`), `Translations`, `PermissionChecker`, `OwnershipPolicy`. M08 registers ownership: a rider owns a route and its tasks while or after assigned; a customer owns the order status read.

**M05**
| Needed | Behaviour required by M08 |
|---|---|
| `ListOrders(date, filter {states[], cooks[], updatedAfter?}, projection = Delivery, page)` | The one M05 order list (M05-P21; `ListOrdersByState` and `ListOrdersForDate` are aliases M08 does not use). Default `states` = Scheduled, Ready, PickedUp, OutForDelivery. Per order: orderRef, state, `orderSeq`, cook, serviceDate, subscriptionRef, memberRef; **pickup point** (address, location, pickup contact name and phone, note: M05-P22, copied from M03 so M08 has no edge to M03, conflict D3 resolved); **address snapshot** (address text, location, contact name, phone, drop instruction); **consolidation key**; flags (`PickupPointMissing`, `MenuMissing`). Errors `InvalidFilter`, `NotAllowedProjection`. M08 never asks for Reassigning orders (M05-P34) |
| `GetOrder(order)` | Same content for one order (`orderRef` errors `OrderNotFound`); used by the refresh comparison with `orderSeq` |
| `TransitionOrder(order, event, payload, actor, occurredAt, key, expectedState?)` | Events used: PickedUp, Delivered, DeliveryFailed (payload: reason code, provisional fault party). `occurredAt` is M08's effective time. M08 does **not** send `OutForDelivery` (optional in M05 4.8 row 8; **Proposed M08-P23**); "on the way" is derived from PickedUp. Errors: `InvalidTransition`, `StateMismatch`, `TerminalWins` (Permanent: command Rejected), `Busy` (Transient: Retry), `OrderNotFound`, `CallerNotAllowed` (Permanent). Idempotent per key (4.5.8) |
| Order state names (M05 4.8) | PendingHold, Scheduled, Ready, PickedUp, OutForDelivery, Delivered, Failed, Skipped, Cancelled, Reassigning, NotScheduled. M08 acts on Scheduled and later; Reassigning, Skipped and Cancelled only through the refresh (4.1.4) |
| Events from M05 (`OrderGenerated`, `OrderStateChanged` with `orderSeq`) | Used only as triggers for an earlier refresh (M08-P14, M08-P21): `toState` Scheduled (create task), Reassigning (hold task), Skipped, Cancelled (cancel task). Never the only path |

**M02**
| Needed | Behaviour required by M08 |
|---|---|
| `GetProfile(user)` | Display name and phone of a customer (for the rider) and of a rider; whether a rider is active. M08 minimises: customer first name and phone only |
| `ListActiveRiders()` | **Needed**, not in breakdown (`ActivateRider` is provided). Needed for assignment |
| Session revoke | Ops uses M02 (not called by M08) |

**M09**
| Needed | Behaviour required by M08 |
|---|---|
| `ChargeDelivered(orderRef, deliveredAt, key)` | Delivered meal. `deliveredAt` = M08 effective time. No `outcome`, no `businessDate` (M09-P28). Converts the hold to a charge; result `Charged(amountPaise, postingId, referenceDate)` or `AlreadyResolved(state)`; errors `NoHold`, `RequesterNotAllowed`, `IdempotencyConflict`, `Busy`. M09 derives the reference date and payout week from `deliveredAt` (**Proposed, pending FDE ruling G-90, M09-P27**) |
| `ChargeFailedDelivery(orderRef, failedAt, key)` | Failed delivery with Customer fault only (DEC-031). Same results and errors |
| `ReleaseHold(orderRef, reason, key)` | reason DABBA_FAULT, RIDER_FAULT or COOK_FAULT (M08; COOK_FAULT FDE-Default, DEC-064, pending client validation). Result `Released(amountPaise)`, `ReleasedNoFunds` or `AlreadyResolved(state)`; errors `InvalidReason`, `RequesterNotAllowed`, `IdempotencyConflict`, `Busy`. Posts no cost line. Fault-party mapping: Dabba to DABBA_FAULT, Rider to RIDER_FAULT, Cook to COOK_FAULT (4.8.4) |
| Error classes (M09 7.1.2, M09-P22) | Transient (retry, same key): `Busy`, `ProviderUnavailable`, `StorageUnavailable`. Everything else Permanent: row Failed, no retry (4.10.3) |

**Maps adapter:** `Geocoder` port (INT-02), failure tolerated.

M08 **does not call M06, M03, M04, M07 or M11**.

### 7.3 Called by
Rider PWA, admin app (Ops), cook app (read), customer app (status read), M12 (`GetTasksForOrder`, proof and history; M12 drafts it as `GetDeliveryEvidence`), M15 (reads).

### 7.4 Screens
Rider PWA (day, stops, commands, sync state, box fields, issue report, "sync now"). Admin: route builder and assignment, rejected commands, failure review, box inventory and overdue list, route and sync status board, job history. Customer: meal status. Cook: pickup information, own box balances. English and Hindi. M15 hosts the shell.

### 7.5 External adapters
Maps geocoding (INT-02) only. Object storage through the M01 port. No payment, SMS or push adapters.

## 8. Non-functional requirements
Targets are **Proposed** (architecture 12). Basis: **assumes** 50 cooks and 2,000 subscribers, pending client validation (DEC-001): at most about 2,000 tasks a day. The number of riders and stops per rider is unknown (G-19).

| Attribute | Target | Requirement |
|---|---|---|
| Offline | A full day's work needs no network after one download; commands persist across app and device restart | NFR-01 |
| Sync visibility | Every command shows Pending, Synced or Rejected | NFR-01 |
| Idempotency | Any command resent any number of times has one effect | DEC-032 |
| Delivery marking independent of money | A delivery is recorded even if M09 is down | 4.10, architecture 10 |
| Sync latency | A batch of 50 commands answered within 5 seconds at p95 on mobile data | NFR-06 |
| Morning peak | 2,000 tasks assigned and published within the pre-lunch window with Ops editing live | NFR-05 |
| Data minimum | Rider device holds only the day's data (4.4.6) | NFR-04 |
| Evidence | Photos in a private area, signed links only | architecture 8.3 |
| Language | English and Hindi in the rider app, Ops screens and errors | NFR-07 |
| Stuck work visible | Stale riders, aged unsynced commands, rejected commands, unreviewed failures, failed charge requests raised as events; late pickup and delivery are M13's (4.12) | OR-02 |
| iOS | Spike V1 and a field test (including the no-network basement) before build is final | G-24, R-04 |

## 9. Open gaps

| ID | Gap | Effect on this spec |
|---|---|---|
| G-24 | PWA offline limits on iOS | 4.4.4: sync on open and manual; spike V1; fallback reopens DEC-002 |
| G-19 | Rider employment model, pay, route limits | Out of scope; stop limit is a rule; sizing unknown |
| G-26 | Service area and delivery window | `pickup.window`, `delivery.deadline` Pending |
| G-29 | Daily timeline | All times are rules; Pending |
| G-09 | Failed-delivery policy, route limits | 4.8 FDE-Default; stop limit Pending |
| G-10 | Deposit, penalty, loss charge, overdue days; box IDs vs counts | 4.13: count chosen (DEC-058); no money; `box.overdue_days` Pending |
| G-27 | Retention of photos, personal data | Evidence retention open; configurable |
| G-30 | Group privacy | Status read by order owner only |
| R-04 | iOS background sync risk | See G-24 |
| Q15, Q17, Q24, Q27, Q31 | Box rules; rider model and failed-delivery policy; service area and time; timeline; live map | Open |
| G-90 | Delivery time versus sync time as the charge date | 4.5.10: M08 passes its effective time; M09 derives the date. **Proposed, pending FDE ruling** (M09-P27) |
| **NEW-M08-1** | DEC-031 does not say what happens when the **cook** is at fault. Literal reading charges the customer | Covered by DEC-064 (FDE-Default, `ReleaseHold(COOK_FAULT)`), pending client validation |
| **NEW-M08-2** | Disposition of food after a failed delivery (return, discard, rider keeps); cost | Not handled; reason and photo recorded |
| **NEW-M08-3** | Box ownership and stock: who buys the boxes (Dabba or cook), opening stock per cook, whether boxes are physically returned to the issuing cook | Cook-side stock not tracked (4.13.7) |
| **NEW-M08-4** | Box collection at subscription end or a long pause: who triggers it | Ops creates collection stops manually (M08-P12) |
| **NEW-M08-5** | Reason-to-fault table, who confirms fault, and how quickly | `delivery.failed_reason_fault_map` Pending; Ops confirms |
| **NEW-M08-6** | Stop-limit meaning (all stops or drops), hard or soft limit | M08-P2: all stops, override with reason |
| **NEW-M08-7** | Acceptable clock drift and whether device time may be trusted for payout week | `sync.clock_drift_tolerance` Pending; corrected time used |
| **NEW-M08-8** | Lost or stolen rider phone with unsynced commands; shared phones | Session revoke (M02) only; no remote wipe offline |
| **NEW-M08-9** | Whether photo or handoff type should be mandatory for some drops (for example reception drops) | Photo optional (DEC-030); handoff type required (M08-P5) |
| **NEW-M08-10** | M05 `TransitionOrder(DeliveryFailed)` takes the fault party in its payload, but M08 knows only a provisional fault at that moment (Ops confirms later, M08-P7). M05 has no operation to update the fault afterwards | M08 sends the provisional fault; the confirmed fault lives in M08 and in the M09 call. FDE to rule whether M05 needs the confirmed fault |

Conflicts and discrepancies found while writing:
- **D1.** architecture P7 says a task reassigned or cancelled while the rider is offline gives Rejected. M08-P3 accepts a terminal fact for a reassigned (not cancelled) task. FDE to decide.
- **D2.** DEC-031 omits the cook (NEW-M08-1); extended by DEC-064.
- **D3.** The pickup stop needs the kitchen address and contact, but M08 does not call M03 (DEC-050 list). **Resolved by M05-P22:** M05 copies the kitchen pickup point from M03 onto the order and returns it in the `Delivery` projection.
- **D4.** architecture P6 and module-breakdown 5 list M08 as a consumer of `OrderGenerated` and describe tasks created "from orders"; DEC-050 and M01 4.5.5 say events never cause state change elsewhere. Reconciled by M08-P14 (pull, events only hint).
- **D5.** M09 was listed with `ChargeDelivered(order)` and `CreditSkip`; M08's first draft needed outcomes and a hold release with fault. **Resolved by M09 (M09-P28):** `ChargeDelivered`, `ChargeFailedDelivery`, `ReleaseHold`; M08 adapted (4.10).
- **D6.** [BKL] M-09 shows boxes "with cooks, riders, customers", but DEC-058 tracks per customer only. M08-P13 adds handback; cook stock stays untracked.
- **D7.** M01 catalogue lists `redirect.route_freeze_time` as M07/M08; assigned to M07 (see M07 spec C4). M08 only reads it.
- **D8.** [BKL] R-03 (16 hrs) and R-06 (10 hrs) are far below the scope here (X-10).
- **D9.** The module-breakdown event list has `UnsyncedCommandsAged`, but the server cannot see commands that never arrive; 4.5.9 defines what is detectable.

## 10. Acceptance criteria

Each is testable. "Fixed clock" means the test supplies `Clock`. Tests run against a real PostgreSQL. M05, M02, M09 may be test doubles that obey 7.2. Rider-side criteria marked **(device)** run on real devices, including iOS and a no-network location (V1). Fixture: working days Mon-Fri; delivery date Monday 2027-01-11.

| ID | Criterion | Covers |
|---|---|---|
| AC-01 | `m08.generate-tasks` for 2027-01-11 calls `M05.ListOrders(D, default filter, Delivery)` and creates one task per deliverable (Scheduled or later) order, none for skipped, cancelled, PendingHold or Reassigning orders; an order with flag `PickupPointMissing` gets a Held task flagged DataMissing; running it twice creates no duplicate; a run after a fix creates only the missing tasks | 4.1.2, 4.1.3 |
| AC-02 | Two orders with the same cook and consolidation key share one drop stop; two orders of different cooks at one address have separate pickup stops | 4.2.2, 4.2.3 |
| AC-03 | Draft routes: orders from 3 kitchens give 3 drafts; with `route.stop_limit` 8 a kitchen with 14 stops is split into drafts of at most 8 | M08-P1, 4.2.4 |
| AC-04 | Saving a route with 9 stops under limit 8 requires an override reason; the audit entry exists; with the rule NotSet no limit is applied | 4.2.5 |
| AC-05 | Assigning a rider that M02 reports inactive is rejected; reassigning records history and publishes `RouteAssigned` | 4.3 |
| AC-06 | Refresh: an order cancelled by M05 becomes a Cancelled task; a redirected address updates the stop and publishes `RouteChanged`; a cook change (order back to Scheduled at a new cook) cancels the old task and pickup line and creates a new task with the new pickup point; all without any M08 call to M06 or an event being required (the test runs with events disabled) | 4.1.4, M08-P14 |
| AC-07 | Static check: M08 calls only M05, M02, M09, M01 and the maps adapter; no call to M06; no direct clock; no rule read outside `ConfigService`; no money written | DEC-050, M01 4.8.5 |
| AC-08 | **(device)** After one download and airplane mode, a rider completes a 20-task day; every command shows Pending; commands survive app and device restart | 4.4.3, NFR-01 |
| AC-09 | **(device)** On reconnection or app open, all commands sync in sequence order and change to Synced; "sync now" works with no background sync (tested on iOS) | 4.4.4, 4.5.2 |
| AC-10 | The same `clientCommandId` sent 5 times, including concurrently, applies once, and every reply is Synced with the first result; the same ID with different content is Rejected IdConflict and logged | 4.5.3 |
| AC-11 | A command for a task never assigned to the rider is Rejected NotYourTask | M08-P19 |
| AC-12 | A server fault on one command in a batch returns Retry for it, Synced for the others, and the retried command applies once | 4.5.4 |
| AC-13 | Delivered recorded; a later Failed for the same task is Rejected TerminalAlreadyRecorded, stored with payload, `SyncRejected` published; photo and note after the Delivered are accepted | 4.5.6 |
| AC-14 | Task cancelled by order change while the rider is offline; the rider's Delivered is Rejected TaskCancelled and appears in the Ops rejected list with its payload | 4.5.7 |
| AC-15 | Task reassigned from A to B, no terminal yet: A's Delivered is accepted, flagged OutOfAssignment, and B's later Delivered is Rejected; reversed order of arrival gives the reverse result | M08-P3 |
| AC-16 | Delivered with no PickedUp is accepted, with PickedUp implied at the same effective time and flagged | M08-P4 |
| AC-17 | M05 refuses the transition (`InvalidTransition`, `StateMismatch` or `TerminalWins`): the command is Rejected InvalidTransition and no proof or ChargeRequest is stored; M05 `Busy` gives Retry and the retried command applies once | 4.5.8 |
| AC-18 | Clock: server time 09:00, batch sent with device time 08:50, tolerance 5 minutes: commands get effective time corrected by +10 minutes and flagged; `ClockDriftFlagged` is published once; with device time 08:58 the raw time is used | 4.6.2, M08-P6 |
| AC-19 | A meal marked delivered at 12:40 IST on 2027-01-11 and synced at 08:00 on 2027-01-12 is sent to M09 as `ChargeDelivered(orderRef, deliveredAt = 2027-01-11 12:40 IST, key)` with no business-date or outcome parameter; M08's own events and box movements carry business date 2027-01-11 (**Proposed**, pending FDE ruling G-90) | 4.6.3, 4.5.10 |
| AC-20 | Delivered requires a handoff type; missing is rejected by validation; photo missing is accepted; a photo of the wrong type or oversize is PhotoRejected and the delivery stays Synced | 4.7 |
| AC-21 | Delivered stores proof, task state, M05 transition, ChargeRequest, audit entry and event in one transaction; forcing a failure after the proof insert rolls back all of them | 4.7.5 |
| AC-22 | M09 returns Transient `Busy`, `ProviderUnavailable` or `StorageUnavailable` (test double): the Delivered command is still Synced; the ChargeRequest stays Pending; the retry job calls `ChargeDelivered` again with the **same key** and it takes effect once after recovery | 4.10.2, 4.10.3, M08-P10 |
| AC-23 | A Permanent M09 answer (for example `NoHold`, or `AlreadyResolved(Released)`) sets the ChargeRequest Failed, publishes `ChargeRequestFailed` once with the M09 code, and the job never calls M09 again for it | 4.10.3 |
| AC-24 | Failed with reason CustomerUnavailable and the map set: provisional Customer; no M09 call exists until Ops confirms; on confirmation M09 receives `ChargeFailedDelivery(orderRef, failedAt, key)`; if Ops confirms Rider instead, M09 receives `ReleaseHold(orderRef, RIDER_FAULT, key)` and no charge | 4.8.4 |
| AC-25 | Map NotSet: provisional fault is Unknown and Ops cannot confirm Unknown; a cook-caused failure confirmed as Cook sends `ReleaseHold(orderRef, COOK_FAULT, key)`, never a charge, and M08 sends no cook debit or cost posting (DEC-064, pending client validation) | 4.8.3, 4.8.4 |
| AC-26 | An unconfirmed failure older than `delivery.failed_review_alert_after` publishes `FailedDeliveryUnreviewed` once | 4.8.5 |
| AC-27 | Ops correction of a task before posting changes the outcome with a reason and audit entry; after posting it is refused | 5.9, M08-P9 |
| AC-28 | `GetOrderStatus` returns the right status key and last-recorded time for each state, flags delayed after `delivery.deadline`, exposes no rider position, and refuses a caller who does not own the order | 4.11 |
| AC-29 | Lateness (**Proposed**, M08-P20): M08 has no lateness job and publishes no `TaskLate`, with the rules set or NotSet; `TaskCreated`, `PickedUp`, `Delivered` and `DeliveryFailed` carry the payload fields in 6.3 (task, order, cook, kitchen, effective time) so that M13 can detect late work; `GetOrderStatus` shows the delayed flag after the deadline and publishes nothing | 4.12, 4.11 |
| AC-30 | A rider with a Published route and no sync for longer than `rider.stale_after` publishes `RiderStale`; a batch with commands older than `sync.unsynced_alert_age` publishes `UnsyncedCommandsAged` | 4.5.9 |
| AC-31 | **(device)** Logout with Pending commands shows a warning and keeps data; with none Pending local data is cleared; the device holds no data beyond 4.4.1 | M08-P15 |
| AC-32 | Every M08 screen, rider app string and error exists in English and Hindi | NFR-07 |
| AC-33 | A route published with a new version: the rider's next sync returns the changed items, and the device shows them | 4.4.2 |
| AC-34 | A task exists for a Scheduled order; M05 publishes `OrderStateChanged(toState = Reassigning)` (or the event is lost and the refresh runs): the task becomes Held with flag AwaitingReassignment, leaves the route, `RouteChanged` is published and a later rider command for it is Rejected; after `MoveMeal` the order returns to Scheduled at a new cook and the Held task is Cancelled and a new task with the new pickup point exists; no task is ever created for an order listed only as Reassigning | 4.1.4, M08-P21, M05-P34 |
| AC-35 | `GetTasksForOrder(order)` called by Ops through M12 returns the fields listed in 7.1 (state history with times, assignment history, proof items with file keys, issue reports, failure reason and faults, accepted and rejected commands, flags), includes Cancelled tasks of the order, contains no customer phone or address and no signed link; a non-Ops caller is refused | 7.1, M08-P22 |
| AC-36 | Static and table-driven check of M09 calls: only `ChargeDelivered(orderRef, deliveredAt, key)`, `ChargeFailedDelivery(orderRef, failedAt, key)` and `ReleaseHold(orderRef, reason, key)` are called; no call has an `outcome` or `businessDate` parameter; confirmed fault Customer, Dabba, Rider and Cook map to ChargeFailedDelivery, DABBA_FAULT, RIDER_FAULT and COOK_FAULT in that order | 4.8.4, 4.10, M09-P28 |
| AC-37 | A full pickup and delivery sends M05 only PickedUp then Delivered (no `OutForDelivery`); `GetOrderStatus` shows "On the way" after PickedUp; assigning a route publishes `RouteAssigned` (never `RiderAssigned`) with route, rider, date and version | 4.7.1, 4.3.3, M08-P23 |
| Box-01 | A Delivered command with 1 box issued creates an Issue movement and balance 1 for (customer, cook); the same command resent creates one movement | 4.13.3 |
| Box-02 | Balances are separate per cook: 1 box issued by cook X and 1 by cook Y to one customer give two balances | 4.13.1 |
| Box-03 | Issue 1 on Monday, Return 1 and Issue 1 on Tuesday: balance 1, the open Issue is Tuesday's | 4.13.4, 4.13.6 |
| Box-04 | Return processed before its Issue: balance -1 flagged UnmatchedReturn; when the Issue arrives the balance is 0 and the flag clears | M08-P11 |
| Box-05 | A box issued with a Failed task is not accepted | 4.13.3 |
| Box-06 | Overdue, `box.overdue_days` 3, Issue on Monday 2027-01-04, no return: Thursday count is 3 (Tue, Wed, Thu), not overdue; Friday count is 4, overdue; the job on Friday opens one flag and publishes `BoxOverdue` once; the job on Saturday and Monday publishes none; a return on Monday closes the flag; with a holiday on Wednesday the count on Friday is 3 and not overdue | 4.13.6 |
| Box-07 | FIFO: Issues on Mon and Tue, one Return on Wednesday matches Monday's Issue; the overdue clock for the remaining box runs from Tuesday | 4.13.6 |
| Box-08 | `box.overdue_days` NotSet creates no flags | 4.13.6 |
| Box-09 | Ops Lost for 1 box reduces the balance, publishes `BoxLost`, and the M09 test double records zero calls | 4.13.8 |
| Box-10 | A handback of 2 at a kitchen stop moves 2 from "with riders" in the inventory; the inventory view totals equal the sum of movements | 4.13.7 |
| Box-11 | A collection stop returns boxes for a customer with no deliveries; the balance falls | 4.13.9 |
| Box-12 | The cook sees balances only for boxes issued by that cook; a rider sees outstanding boxes only for customers on the route | 4.13.5 |
| Box-13 | Deleting or editing a movement is refused; the derived balance equals the sum of movements after rebuilding | 6.2 |

## 11. Traceability

| Source or requirement | Spec section | Acceptance |
|---|---|---|
| FR-18, BKL R-02, DEC-029 | 4.1, 4.2, 4.3 | AC-01..06, 34, 37 |
| FR-19, NFR-01, DEC-032, DEC-002, BKL R-01, R-03 | 4.4, 4.5, 4.6 | AC-08..19, 33 |
| FR-20, DEC-030, BKL R-04 | 4.7 | AC-16, 20, 21 |
| FR-21, BKL R-05 | 4.7.4 | AC-20 (instruction shown), AC-08 |
| DEC-031, DEC-051, DEC-033, DEC-064 | 4.8, 4.10 | AC-22..27, 36 |
| Audit item 16 (M12 evidence) | 7.1 | AC-35 |
| BKL R-07 | 4.9 | AC-13 (evidence), AC-30 |
| FR-22, DEC-039, DEC-058, BKL R-06, M-09 | 4.13 | Box-01..13 |
| FR-30, BKL S-10, A-09 | 4.11 | AC-28 |
| OR-02 | 4.12 (facts for M13), 4.13.6, 4.5.9 | AC-26, 29, 30, Box-06 |
| DEC-050 | Section 7 | AC-06, 07 |
| NFR-03 | 4.14 | AC-04, 21, 27 |
| NFR-07 | All | AC-32 |
| architecture P7 | 4.5, 4.6 | AC-08..19 |

[BKL] coverage: R-01 (4.4), R-02 (4.2), R-03 (4.5), R-04 (4.7), R-05 (4.7.4), R-06 (4.13), R-07 (4.9), R-08 (4.3), S-10 (4.11), M-09 (4.13.7). Not in [BKL]: charge-request handling, failure review, delivery facts for M13 lateness alerts, order refresh, clock handling, box handback, collection stops (X-10).

## 12. Approval

| Item | State |
|---|---|
| FDE review | **Pending. Stop here for review** |
| M08-P1..P23 | Proposed; to be approved, changed or rejected by the FDE. M08-P8 is now covered by DEC-064 (FDE-Default). M08-P20 (M13 alone alerts lateness) and the G-90 charge-date basis need an FDE ruling |
| New events (6.3), new rules (4.15), new operations (7.1) | Proposed; add to module-breakdown sections 3 and 5 and the M01 catalogue on approval |
| Needed from other modules (7.2) | Aligned to the M05 and M09 specs as written (Phase 2); M02 to be cross-checked |
| New gaps NEW-M08-1..10; conflicts D1..D9 | To be added to the registers by the FDE |
| Technical validation V1 (rider PWA on real devices) | Required before the packaging is final (G-24) |
| Client validation | Not started. Every flagged item above is unvalidated |
| After approval | Update `docs/05-traceability/matrix.md`; record decisions; update module-breakdown M08 scope |

## 13. Audit responses (cross-spec audit, Phase 2)

All changes are aligned to the M05 and M09 specs as written; nothing is client-validated.
- **Item 4 (M09):** calls renamed to `ChargeDelivered(orderRef, deliveredAt, key)`, `ChargeFailedDelivery(orderRef, failedAt, key)`, `ReleaseHold(orderRef, reason, key)`; `outcome` and `businessDate` removed; fault mapping Customer to charge, Dabba, Rider, Cook to DABBA_FAULT, RIDER_FAULT, COOK_FAULT (DEC-064); retry by M09 Transient versus Permanent classes (4.8.4, 4.10, 7.2, AC-22..25, 36). Charge date basis **Proposed, pending FDE ruling G-90** (4.5.10, M09-P27).
- **Item 5 (M05, M03):** `ListOrders(..., projection = Delivery)` named as M05-P21; pickup point from the order (M05-P22); only Scheduled and later orders; Held task for Reassigning orders withdrawn, existing tasks held or cancelled on `OrderStateChanged(toState = Reassigning)` (M05-P34, M08-P21; 4.1, 7.2, AC-01, 34).
- **Item 16 (M12):** `GetTasksForOrder` kept (M08-P22); returned evidence listed in 7.1 (AC-35). M12 expects `GetDeliveryEvidence`.
- **Item 19:** `RouteAssigned` kept with payload (4.3.3, 6.3); M13 expects `RiderAssigned`.
- **Item 20:** M08 lateness detection and `TaskLate` removed; facts for M13 in 4.12 (**Proposed M08-P20**, AC-29).
- **Item 26:** M08 never sends `OutForDelivery` (**Proposed M08-P23**, 4.7.1, AC-37).
