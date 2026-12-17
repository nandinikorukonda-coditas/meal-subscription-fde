# Module Spec: M12 Complaint and Compensation

Status: **Draft** (written 2026-12-17, awaiting FDE review). Not Approved. Not client-validated. No application code may be written from this spec until it is Approved (CLAUDE.md rule 4).
Depends on (calls): M08 (`GetTasksForOrder`), M09 (`PostCompensation`), M05 (`GetOrder`, `GetOrderEventHistory`), M01, M02 (module-breakdown 1.1, DEC-050). M12 never calls `ReleaseHold` (audit item 27). Called by: no business module. Starts no workflow from events and consumes no M05, M08 or M09 event at launch (4.8.3).
Roles: Customer (raises and follows a complaint about a meal they received), Ops (investigates, assigns fault, approves compensation), Finance (read-only view of compensation decisions). Cook and Rider have no access at launch (M12-P11).
Sources: [CALL] 00:03:36, 00:03:53; [REF] Gap 12, 9.5; [BKL] P-05, M-05, S-11 (issue half only). Registers in `docs/02-registers/`. Parent documents: `module-breakdown.md` section 3 (M12), sections 4 (O3, O4, O9), 4.1, 5; `architecture.md` (P2, P3, P5, P9, 8.3, 9.5); `M01-platform-foundation.md` (sections 4, 7.1).

## 0. How to read this spec

### 0.1 Flagging convention
Every User-Decision or FDE-Default this spec relies on is written "**assumes X, pending client validation (DEC-nnn)**". Nothing in the decision log is client-validated.

### 0.2 Status labels used inside this spec
| Label | Meaning here |
|---|---|
| (DEC-nnn) with the flag | Taken from the decision log, status as shown in section 3 |
| **Proposed (M12-Pn)** | A design choice made in this spec that no source or decision states. It is **not** a decision. It becomes one only when the FDE approves this spec. Listed together in section 3.2 |
| Pending | Needs a client or FDE answer. Behaviour is made configurable (a named rule) or provisional |
| NEW-M12-n | A gap found while writing this spec. Provisional ID; the FDE registers it in `gap-tracker.md` (section 9) |

### 0.3 What this spec does not contain
No code, no table definitions, no API contracts, no screen layouts, no provider or product names. Technology is named only where `technology-stack.md` proposes it. Compensation amounts are **not** in this spec: they are Pending and live in a rule (4.1). Numbers used in acceptance criteria are test data, not proposals.

## 1. Purpose and responsibility

M12 makes the answer to "the meal was late, wrong or missing" fair, evidenced and traceable. It does five things:

1. **Intake.** A customer (or Ops on the customer's behalf) reports an issue with a delivered meal, with photo evidence where the issue type needs it (FR-25, FR-26).
2. **Evidence.** The order's event history (from M05) and the delivery evidence (from M08) are attached automatically, by reference, so a complaint is traceable to meal, cook, rider, time and evidence (success criterion S7).
3. **Investigation and fault.** Ops investigates, records what the cook, rider or customer said, and assigns fault between cook, rider and Dabba (BR-12).
4. **Compensation.** Ops selects a **compensation tier** (a configurable rule, DEC-041). M12 computes the amount and asks M09 to post it. Dabba pays the customer first; nothing is charged to a cook or rider unless a separate, explicit Ops approval exists and a rule allows it (BR-13, 4.6).
5. **Record.** Every step is an append-only history entry; decisions are audited and publish events (`ComplaintRaised`, `ComplaintResolved`, `CompensationApproved`).

**In scope:** the customer intake form's complaint half, the Ops complaint queue and detail screens, the compensation approval screen ([BKL] M-05).

**Not here:**
- Ledger entries and balances (M09, O3). M12 decides the amount (O4); M09 posts it.
- Ratings. [BKL] S-11 "Rating and issue reporting" mixes two modules; **the ratings half belongs to M14** (`SubmitRating`). The customer app may show both on one screen; they call two modules.
- Capture of rider delay and delivery proof (M08). Failed-delivery fault attribution (M08, DEC-031).
- Refund plus compensation when a cook cannot be replaced (M11 to M09, DEC-017). See NEW-M12-7 for the shared-tier question.
- Automatic charge-back to a cook or rider (excluded, BR-13).
- Sending messages (M13, from M12's events). Dashboards and reports (M15).

## 2. Requirements covered

| ID | Requirement | Source | Status | How M12 covers it |
|---|---|---|---|---|
| FR-25 | Compensation for late, wrong or missing food | CALL 00:03:36 | Confirmed-Client | 4.2 (issue types), 4.5 (tiers) |
| FR-26 | Complaint workflow: evidence, investigation, fault | REF Gap 12 | FDE-Default | 4.2-4.4, workflows 5.1-5.6 |
| BR-12 | The party at fault bears the compensation cost, fairly | CALL 00:03:36, 00:03:53 | Confirmed-Client | 4.4 (fault shares), 4.6 (who bears the cost) |
| BR-13 | No automatic charge to cook or rider without investigation | REF Gap 12 | FDE-Default | 4.6 |
| FIN-06 | Compensation entries with fault share | [BKL] P-05 | FDE-Default | 4.5, 4.6 (request to M09 carries fault shares) |
| UR-O1 (compensation part) | Ops: early visibility, approve compensation | [REF] | see requirements register | 5.3-5.5, section 7.3 |
| NFR-03 (supporting) | Audit of money, orders, overrides | [REF] 7.1 | Proposed | 4.8.1 |
| NFR-07 (supporting) | English and Hindi | [BKL] I-06; DEC-006 | User-Decision | 4.7.4 |
| NFR-04 (supporting) | Protect personal data (evidence photos) | [REF] 7.1 | Proposed | 4.7 |
| INT-05 (consumer) | Object storage for photos | architecture 10 | Proposed | `evidence` area of the M01 `FileStorage` port, 4.3 |

Project success criterion S7 ("a complaint can be traced to meal, cook, rider, time and evidence; no automatic charge-back", `project-specification.md` section 13) is covered by AC-01, AC-02 and AC-21.

## 3. Decisions relied on

### 3.1 Decision-log items
| DEC | Decision (short) | Status | Flag | Used in |
|---|---|---|---|---|
| DEC-041 | Complaint: photo, Ops investigates, assigns fault, approves compensation; no automatic charge-back; compensation tiers configurable | FDE-Default | **assumes** this, pending client validation | Whole spec |
| DEC-017 | No replacement available leads to refund plus compensation | User-Decision | **assumes** this, pending client validation | Boundary only (section 1, NEW-M12-7) |
| DEC-031 | Failed delivery charged unless fault is Dabba's or the rider's | FDE-Default | **assumes** this, pending client validation | Boundary: failed-delivery disputes are outside M12 (NEW-M12-2) |
| DEC-064 | Failed delivery with cook fault: customer not charged, M08 calls `ReleaseHold(COOK_FAULT)`, Dabba absorbs; cook recovery only after M12 investigation (BR-13) | FDE-Default | **assumes** this, pending client validation | Boundary: the release is M08's; M12 never calls `ReleaseHold`; recovery only through `PostCompensation` `cookRecovery` (4.6.8, NEW-M12-9) |
| DEC-051 | Meal price is held at order generation and charged on delivery | User-Decision | **assumes** this, pending client validation | A delivered meal has been charged; a meal refund inside a compensation reverses part of that charge (4.5) |
| DEC-035 | Refunds to wallet by default | FDE-Default | **assumes** this, pending client validation | Compensation is credited to the member's wallet (4.6.2) |
| DEC-020 | Payment allocated per member; wallet per member | User-Decision | **assumes** this, pending client validation | Compensation goes to the wallet of the member who received the meal |
| DEC-030 | Proof of delivery: timestamp, optional photo, handoff note | FDE-Default | **assumes** this, pending client validation | Delivery evidence read from M08 (4.3) |
| DEC-032 | Offline sync; terminal states win | FDE-Default | **assumes** this, pending client validation | Event times: occurred-at versus received-at in the order history (4.3.3) |
| DEC-037 | Double-entry append-only ledger | FDE-Default | **assumes** this, pending client validation | Corrections are reversing postings by M09 (4.6.6) |
| DEC-047 | Rules as versioned, effective-dated, audited runtime configuration edited by Ops | FDE-Default | **assumes** this, pending client validation | Section 4.1 |
| DEC-005 | Roles Customer, Cook, Rider, Ops, Finance | User-Decision | **assumes** these roles, pending client validation | Access (4.7) |
| DEC-006 | English and Hindi | User-Decision | **assumes** both languages, pending client validation | 4.7.4 |
| DEC-050 | Dependency rules | User-Decision | **assumes** these rules, pending client validation | Section 7: calls and no event-driven state change |

### 3.2 Decisions made inside this spec (Proposed, for the FDE to approve or change)
None is in the decision log.

| ID | Proposal | Reason |
|---|---|---|
| M12-P1 | Complaint states: Raised, InReview, AwaitingCustomer, FaultAssigned, Resolved. Resolved has an outcome: Compensated, NotUpheld, Withdrawn. Every transition writes a history entry | Gives Ops a queue and the customer a status; DEC-041 gives only the steps |
| M12-P2 | One complaint per order; it may name several issue types. A second complaint for the same order is refused | Stops duplicate compensation for one meal. Cost: a new problem found later on the same order cannot be filed (NEW-M12-6) |
| M12-P3 | Only orders in state Delivered can be complained about at launch | Failed-delivery charge disputes need M08's fault attribution and are not specified (NEW-M12-2) |
| M12-P4 | Issue types: Late, Wrong meal, Missing item or meal, Quality or safety, Other. A photo is **required** for Wrong, Missing and Quality or safety, **optional** for Late and Other. The list is defined in code; changing it needs a release | Late, wrong and missing come from [CALL] 00:03:36 and [BKL] S-11. Quality or safety and Other are added so that allergy, hygiene and everything else have a path. Lateness is evidenced by order events, not a photo |
| M12-P5 | A complaint may be raised only within `complaint.window_hours` after the Delivered event's occurred-at time (a rule) | Prevents stale claims. Value Pending (NEW-M12-3) |
| M12-P6 | Order history is attached **by reference** (order ID plus the last order-event ID at the moment of intake), not copied. Evidence photos of the complaint are stored in M12's own `evidence` area files. Delivery evidence is read from M08 on demand | Order events are immutable (architecture P3), so a reference is as stable as a copy and does not duplicate another module's data (module-breakdown section 5) |
| M12-P7 | Fault is recorded as shares in basis points between **Cook**, **Rider** and **Dabba**, summing to 10,000. A complaint with no fault found is resolved NotUpheld, not assigned | BR-12 says "fairly"; [BKL] D-05 asks for the cook-rider split. Goodwill compensation is Dabba at 100% |
| M12-P8 | A compensation tier is chosen from the rule `compensation.tiers`. Ops cannot type a free amount. The tiers are read **as of the business date the complaint was raised**, and the rule version ID is stored with the decision | Keeps amounts a rule (DEC-041) and stops a later rule change from altering the promise the customer saw. Cost: an exceptional amount needs a tier defined first |
| M12-P9 | The customer is made whole by Dabba first. Recovering a share from a cook is a **separate** line that needs the rule `compensation.recovery_mode` = OnApproval **and** an explicit per-decision Ops approval of that amount. Starting position suggested for the client: Off (Dabba bears all cost). Recovery from a rider is not available at launch | Reconciles [BKL] P-05 ("charge the at-fault party") with BR-13 and DEC-041 (no automatic charge-back) and R-06 (cook attrition). See conflict NEW-M12-1 |
| M12-P10 | Approving compensation and asking M09 to post it happen in **one transaction** with an idempotency key. If M09 refuses, nothing is saved and Ops sees the reason | Avoids a decision with no money movement and the reverse |
| M12-P11 | Finance has read-only access to decisions (not to evidence photos). Cook and Rider have no access. Ops records what a cook or rider said as a **party statement** | Fairness without giving cooks and riders a screen; their right of reply is open (NEW-M12-5) |
| M12-P12 | No reopen and no revoke at launch. A mistaken compensation is corrected by Finance through a reversing posting in M09, outside M12 | Smallest correct scope (NEW-M12-6) |
| M12-P13 | Ops may raise a complaint **on behalf of** a customer (for example after a phone call); the record shows who did it | Customers will phone; the rule "evidence required" still applies |
| M12-P14 | A daily job publishes `ComplaintOverdue` for complaints open longer than `complaint.review_target_hours`. If the rule is NotSet the job does nothing (no alerts) | Ops visibility without a number the client has not given. This is the one place a NotSet rule means "feature off" instead of "refuse"; the rule is not launch-critical |
| M12-P15 | A complaint that names Quality or safety publishes `ComplaintRaised` with that issue type so M13 can raise it at a higher priority. Handling of serious incidents (illness, allergic reaction) happens outside the system (NEW-M12-8) | The system cannot own a food-safety response |
| M12-P16 | The customer may withdraw a complaint before it is Resolved. A withdrawn complaint cannot be filed again for that order | Consistent with M12-P2 |

On approval, the FDE should record M12-P1..P16 as decisions.

## 4. Business rules

### 4.1 Rules owned by M12 (read only through `ConfigService`)
Each key is added to the M01 rule catalogue (M01 4.1.9) on approval. "Launch-critical" means the M01 launch-readiness report (M01 5.10) lists it while NotSet. Values are **never** defaulted in code (M01-P3): a caller that reads NotSet refuses the action.

| Key | Type | Initial value | Value status | Launch-critical | Money-affecting | Source |
|---|---|---|---|---|---|---|
| `compensation.tiers` | table (4.5.1) | none | Pending | yes | yes | DEC-041, G-12, Q13 |
| `compensation.recovery_mode` | enumeration: Off, OnApproval | none | Pending (starting position suggested to the client: Off, M12-P9) | yes | yes | M12-P9, NEW-M12-1 |
| `complaint.window_hours` | duration | none | Pending | yes | no | M12-P5, NEW-M12-3 |
| `complaint.review_target_hours` | duration | none | Pending | no (NotSet disables overdue alerts, M12-P14) | no | M12-P14, NEW-M12-3 |

Editor role: **assumes** Ops may edit every rule with no approval step, pending client validation (DEC-047, G-16, Q20). Whether Finance should edit `compensation.tiers` and `compensation.recovery_mode` is open (Q20).

### 4.2 Intake
4.2.1 **Who may raise.** The Customer who is the **member** the order was for (the meal receiver). A group payer who is not the member cannot raise a complaint about another member's meal (**assumes** DEC-020; what a payer may see is open, G-30). Ops may raise on a customer's behalf (M12-P13).
4.2.2 **Which orders.** An order in state Delivered (state from M05 `GetOrder`, M12-P3) whose Delivered event occurred-at time (the `occurredAt` of the event with `to` = Delivered in M05 `GetOrderEventHistory`) is within `complaint.window_hours` of now (`Clock`), with the rule read as of today's business date. If the rule is NotSet the intake is refused with a message that complaints are not open yet.
4.2.3 **One per order.** If a complaint (any state) already exists for the order, intake is refused and the existing complaint is shown (M12-P2, M12-P16).
4.2.4 **Issue types and evidence** per M12-P4. At least one issue type is required. A description (free text) is optional except for Other, where it is required. Maximum text length and number and size of photos are technical settings, not rules (M01-P8). Photos pass the upload checks of the `FileStorage` port (M01 4.6.4); a rejected file returns a localized error and nothing else is saved.
4.2.5 **Missing required photo.** If an issue type requires a photo and none is attached, intake is refused with a field message.
4.2.6 **Idempotent intake.** The submission carries an idempotency key (M01 `Idempotency`, scope `complaint`); a repeated tap or retry returns the same complaint.
4.2.7 **At intake M12 records** (by reading, not copying): the order reference, the member reference, the cook reference of the order, the rider reference from the M08 task facts (`GetTasksForOrder`) if one exists, the order's business date, and the history reference (4.3.2). It publishes `ComplaintRaised` in the same transaction.

### 4.3 Evidence
4.3.1 Customer photos and Ops attachments are stored in the `evidence` area of `FileStorage`, linked to the complaint. Access is by short-lived signed URL, asked for only after M12 checks the caller's role and ownership through the M01 auth ports (M01 4.6.3).
4.3.2 **Order history by reference (M12-P6).** At intake M12 calls M05 `GetOrderEventHistory(orderRef)` and stores the order ID and the `eventId` of the last event seen. Ops sees the history through M05 on demand (`GetOrderEventHistory(orderRef, afterEventId = stored ID)` returns the later events), with events after that point visibly marked "after the complaint was raised". M12 never edits or copies an order event.
4.3.3 The history shows, per event, who, role, device, occurred-at, received-at and reason (architecture P3). For an offline rider, occurred-at and received-at can differ widely (**assumes** DEC-032); Ops decisions use occurred-at, and the screen shows both.
4.3.4 **Delivery evidence** is read from M08 on demand with `GetTasksForOrder(order)` (task facts, proof, issue reports, command times): proof of delivery (timestamp, optional photo, handoff note, **assumes** DEC-030), rider issue reports linked to the order, and the failed or retried attempts. M08 returns file keys; M12 asks `FileStorage` for signed URLs after its own permission check (Ops only).
4.3.5 Photos and evidence are visible to Ops and to the Customer who raised the complaint (own photos only). Finance, Cook and Rider cannot view photos (M12-P11).
4.3.6 Evidence retention and deletion on request are open (G-27). Nothing is deleted by M12.

### 4.4 Investigation and fault
4.4.1 **Taking a complaint.** An Ops user starts review (Raised to InReview); the record shows who. Another Ops user may take it over; every change of handler is a history entry.
4.4.2 **Asking the customer for more.** Ops may set AwaitingCustomer with a question; the customer can add text and photos. Returning to InReview is a history entry. Time spent awaiting the customer still counts toward `complaint.review_target_hours` (simplest; Proposed, part of M12-P14).
4.4.3 **Party statements (M12-P11).** Ops records what the cook, the rider or the customer said: party, text, how it was obtained (phone, message, in person), who recorded it, when. Statements are append-only.
4.4.4 **Fault assignment** (`AssignFault`). Ops records shares in basis points for Cook, Rider and Dabba summing to 10,000, with a rationale (required text). Cook and Rider shares require that the order has a cook and a rider reference respectively (the rider reference comes from M08). Assigning again before resolution creates a new version; earlier versions are kept, marked superseded.
4.4.5 **Outcome NotUpheld.** Ops may resolve with no fault and no compensation, with a reason (required). The customer is told through `ComplaintResolved` (M13).
4.4.6 Fault assignment is required before compensation approval. Fault assignment alone never moves money and never triggers a charge (BR-13).
4.4.7 **Customer history is not automated.** M12 does not block repeat complainers; Ops sees the customer's earlier complaints in the detail screen. Abuse controls are open (NEW-M12-4).

### 4.5 Compensation tiers and calculation
**Assumes** compensation tiers are configurable and Ops approves each compensation, pending client validation (DEC-041).

4.5.1 **Tier table** (`compensation.tiers`): rows of: tier key, name in English and Hindi, **meal refund share** (basis points of the meal price, 0 to 10,000), **additional credit** (integer paise, 0 or more), the set of issue types the tier may be used for, active flag. Rule validation (M01 4.1.8): at least one active row; keys unique; shares within range; a row must give a total above zero for any price above zero (M09 refuses a zero total, `InvalidAmount`). The meaning is defined here; the values are Pending (Q13).
4.5.2 **Meal price** is the price snapshot of the order, read from M05 `GetOrder` (integer paise). M12 does not read M09 for it; M09 bounds the refund by the amount actually charged (4.5.6).
4.5.3 **Amount** = meal refund + additional credit, where meal refund = the meal price times the tier's share, rounded to the nearest paisa with halves rounded up. All integer arithmetic; no floating point.
4.5.4 **Selection.** Ops selects one active tier applicable to at least one of the complaint's issue types. Ops cannot enter a free amount (M12-P8). The screen shows the computed amount before approval.
4.5.5 **Rule version.** The tiers are read as of the business date on which the complaint was raised; the version ID is stored with the decision (architecture P5, M01 4.1.6). A tier change made later does not alter an existing decision or a pending complaint.
4.5.6 **Refund cap.** M12 decides every amount; M09 only enforces bounds (M09-P21). The meal refunds already posted for the order plus this one cannot exceed the amount actually charged, and a meal refund needs an order whose hold is Converted (charged). M09 refuses with `MealRefundExceedsCharged` (or `OrderRequired` when no order reference is passed); a refusal is shown to Ops and nothing is saved (4.6.1). An order whose hold was released (4.6.8) has no charge, so only a tier with a meal refund share of 0 (credit only) can be used for it.
4.5.7 **Who is paid.** The wallet of the member who received the meal, as a wallet credit (**assumes** DEC-035, DEC-020). A refund to the original payment source is M09's refund flow and is not requested by M12.

### 4.6 Approval, posting and recovery
**Assumes** no automatic charge-back (DEC-041, BR-13), pending client validation.

4.6.1 **Approval** (`ApproveCompensation`): preconditions are InReview or FaultAssigned with a current fault assignment, a selected tier, and Ops role. In **one transaction** (M12-P10): write the decision (tier, rule version ID, computed amounts, approver, time), call M09 `PostCompensation` (4.6.2) with the key `complaint:<ID>:decision:<n>` inside this unit of work (M09 joins the caller's unit, M09 4.1.7), set the complaint Resolved/Compensated, write the audit entry, and write the events `CompensationApproved` and `ComplaintResolved`. If M09 refuses or fails, everything rolls back and Ops sees the reason.
4.6.2 **What M09 is asked to do.** One call: `PostCompensation(member, parts{mealRefundPaise, creditPaise}, refs{orderRef, complaintRef, cook, rider?}, faultShares[{party, bps}], cookRecovery?{cook, amountPaise}, ruleVersionId, key)`, result `postingId`. `member` is the meal receiver; `mealRefundPaise` and `creditPaise` are the two amounts M12 computed in 4.5.3; `refs.complaintRef` is always the complaint ID; `faultShares` lists the parties with a non-zero share (Cook, Rider, Dabba; value spelling Proposed, M09 does not enumerate it), summing to 10,000; `ruleVersionId` is the tier rule version (4.5.5). M09 builds all ledger lines itself (credit wallet, debit REFUNDS_AND_COMPENSATION, and the cook's payable only for a recovery line). **M12 builds no ledger line and names no account** (O3); M12 decides every amount, M09 only enforces its bounds (M09-P21). Result codes handled: Transient (`Busy`, `ProviderUnavailable`, `StorageUnavailable`) are retried with the same key; Permanent (`InvalidAmount`, `FaultSharesInvalid`, `OrderRequired`, `MealRefundExceedsCharged`, `CookRecoveryInvalid`, `RequesterNotAllowed`, `IdempotencyConflict`) are not retried, roll back the approval and are shown to Ops (M09-P22). M12 does **not** call `ReleaseHold` (audit item 27).
4.6.3 **The fault shares** are always stored and passed to M09 as references, so cost by cook and by rider can be reported. A share by itself does **not** move money. With recovery Off, Dabba bears the whole cost and BR-12 is met in reporting terms only (Pending, NEW-M12-1). A NotSet recovery rule blocks approval (4.6.4).
4.6.4 **Recovery from a cook (M12-P9).** The rule `compensation.recovery_mode` is launch-critical; while NotSet, approval is refused. With **Off**, no recovery line exists. With **OnApproval**, the approval screen offers an optional recovery line for the Cook share: Ops enters an amount no greater than the Cook's share of the total, with a reason; the amount is the `cookRecovery{cook, amountPaise}` parameter of the same `PostCompensation` call, with `cook` equal to the order's cook (the cook's earnings payable is debited by M09, never by M12). The Cook's share of the total is the total times the Cook's basis points divided by 10,000, rounded down (integer arithmetic). M09 accepts a `cookRecovery` only from M12, only with `refs.complaintRef` set to this complaint (the investigation record, M09-P29), and not above the total; else `CookRecoveryInvalid`. M09 does not read `compensation.recovery_mode`: M12 alone enforces the rule, so with Off M12 never sends the parameter. Without that explicit line, nothing is recovered, so nothing is ever automatic.
4.6.5 **Rider recovery.** Not available at launch. The rider employment and pay model is undecided (G-19); there is no rider earnings account to charge.
4.6.6 **Corrections.** M12 has no reopen or revoke (M12-P12). Finance corrects through M09 (reversing posting that references the original, DEC-037). The complaint stays Resolved; Finance's action is audited by M09.
4.6.7 Posting is idempotent on the key above (M01 `Idempotency`, scope `compensation`): a repeated approval returns the first result; M09 returns `IdempotencyConflict` for the same key with different content.
4.6.8 **Cook-fault failed delivery (DEC-064, FDE-Default; assumes this, pending client validation).** When M08 records a failed delivery with cook fault it calls M09 `ReleaseHold(orderRef, COOK_FAULT, key)`: the customer is not charged and Dabba absorbs the cost. That release is **already done** before any M12 activity and M12 never calls `ReleaseHold`. A cook-fault order is in a failed state, not Delivered, so M12 cannot take a complaint on it at launch (M12-P3, NEW-M12-2). Recovering the cost from the cook after an investigation is allowed only through `PostCompensation` with an explicit `cookRecovery` line and `refs.complaintRef` (BR-13); no other path debits the cook. M09 requires a total above zero for that call and has no recovery-only operation, so a recovery needs an investigation record and a customer compensation to ride on. Whether M12 should open such investigations is open (NEW-M12-9, Proposed).

### 4.7 Access, privacy, language
4.7.1 Role checks go through the M01 ports (`PermissionChecker`). M12 registers an `OwnershipPolicy` so a Customer sees only complaints they raised.
4.7.2 Ops sees all complaints and evidence. Finance sees decisions, amounts, fault shares and tier, not photos or free text.
4.7.3 Evidence photos can show homes and people. They are in the private `evidence` area, never in logs or audit entries (NFR-04). Audit entries hold references to files, not content (M01 4.3.4).
4.7.4 All screens, errors and tier names in English and Hindi (M01 `Translations`; build fails on a missing Hindi key, M01-P7). Text typed by a customer or Ops is data and is not translated (G-34).

### 4.8 Audit and events
4.8.1 `AuditService` entries (same transaction as the change): category **money** for compensation approval and recovery lines; category **orders** for intake, fault assignment, outcome, handler change, withdrawal. M01's category list (M01 4.3.2) has no complaints category; these two are used unless the FDE asks M01 to add one.
4.8.2 **Events published** (references only, never copies): `ComplaintRaised` (complaint ID, order ID, issue types, role-tagged user references for member, cook and rider, business date), `ComplaintResolved` (complaint ID, outcome, member reference), `CompensationApproved` (complaint ID, decision ID, member reference; amount as M12's own fact), and **new, Proposed:** `ComplaintOverdue` (complaint ID, age band). Role-tagged references let M13 address people without calling M12 (M13 spec 4.1.4).
4.8.3 M12 consumes no events at launch: none of M05 (`OrderStateChanged`, `OrderGenerated`), M08 (`PickedUp`, `Delivered`, `DeliveryFailed`, `RiderIssueReported`, `TaskCreated`, and the others) or M09 (`WalletCredited`, `OrderCharged`, `HoldReleased`). The catalogue (module-breakdown 5) and M08 spec 6.3 list M12 as a consumer of four M08 events; this spec reads M08 (`GetTasksForOrder`) and M05 (`GetOrderEventHistory`) on demand instead, because the evidence must reflect the truth at decision time and a missed or duplicated event must not change a complaint. Both lists should drop M12 as a consumer (M08 spec 6.3 to change; reported). If M12 later consumes an event it uses the producer's published name and payload.
4.8.4 Events never change state in another module (DEC-050). Every effect on money is a call to M09 (4.6).

## 5. Workflows

### 5.1 Customer raises a complaint (happy path)
1. Customer opens a delivered meal and chooses "Report an issue" (the same screen offers "Rate this meal", which is M14).
2. Picks one or more issue types, adds text and photos as the types require.
3. System checks: role and ownership (4.2.1); order Delivered (M05); within window (rule, 4.2.2); no existing complaint (4.2.3); photo rules (4.2.5); idempotency (4.2.6).
4. One transaction: complaint saved with references (4.2.7), photos stored, history entry, audit entry, `ComplaintRaised` event.
5. Customer sees "Received" with the complaint status. M13 (from the event) confirms to the customer and alerts Ops.

**Exceptions:**
| Case | Result |
|---|---|
| Order not Delivered (for example Failed, or still in progress) | Refused: not a complaint case at launch (M12-P3) |
| Window rule NotSet | Refused with "not open yet"; the launch-readiness report lists the rule (M01 5.10) |
| Window passed | Refused; the message says Ops may still raise on behalf (Ops decides; a late complaint accepted by Ops is recorded as such) |
| Caller is a payer, not the member | Refused (4.2.1) |
| Complaint already exists | Refused; existing complaint shown |
| Required photo missing or upload rejected | Field error in the user's language; nothing saved |
| M05 or M08 read fails | Intake refused with a retry message; the customer is never shown a partial complaint |
| Duplicate submission | Same complaint returned |

### 5.2 Ops raises on a customer's behalf
Ops searches the order, selects the customer, and fills the same form. The record shows "raised by Ops" with the Ops user and how it was received (phone, message). The same rules apply; Ops may accept a complaint outside the window with a reason (history entry).

### 5.3 Ops investigates
1. Queue shows Raised complaints oldest first, with issue types, age and a Quality or safety marker.
2. Ops starts review; the detail screen shows complaint text and photos, the order timeline (M05), delivery evidence (M08), cook and rider, and the customer's earlier complaints.
3. Ops records party statements, asks the customer for more if needed (AwaitingCustomer).
4. Ops assigns fault (5.4) or resolves NotUpheld (5.6).

### 5.4 Assign fault
Ops enters shares for Cook, Rider and Dabba summing to 10,000 and a rationale. Saved as a new version; complaint state FaultAssigned; history and audit entry. Rejected: shares not summing to 10,000; a share above zero for a party that has no reference on the order; no rationale.

### 5.5 Approve compensation
1. From FaultAssigned (or InReview with a fault assignment) Ops opens "Compensation".
2. Screen lists the tiers applicable to the complaint's issue types, read as of the raised date, with the computed amount per tier.
3. Ops selects a tier. If `compensation.recovery_mode` = OnApproval, Ops may add a recovery line for the Cook share (4.6.4).
4. Ops confirms. 4.6.1 runs in one transaction.
5. Customer sees the outcome and credit; M13 notifies from `CompensationApproved` and `ComplaintResolved`.

**Exceptions:**
| Case | Result |
|---|---|
| `compensation.tiers` NotSet or no tier applicable | Approval refused; Ops may resolve NotUpheld or wait for the rule |
| `compensation.recovery_mode` NotSet | Approval refused (4.6.4) |
| M09 refuses (for example `MealRefundExceedsCharged`, `CookRecoveryInvalid`, `FaultSharesInvalid`) | All rolled back; reason shown; complaint stays FaultAssigned. A Transient code (`Busy`, `ProviderUnavailable`, `StorageUnavailable`) is retried with the same key first |
| Double click or retry | Idempotent; one posting |
| Two Ops users approve at once | One succeeds; the other is told the complaint is already Resolved |
| Approver lacks Ops role | Refused; security log line |

### 5.6 Resolve NotUpheld
Ops chooses NotUpheld with a reason; state Resolved; `ComplaintResolved` event; audit entry. No fault, no money.

### 5.7 Customer withdraws
Allowed in Raised, InReview, AwaitingCustomer. State Resolved/Withdrawn; history entry. No new complaint for that order (M12-P16).

### 5.8 Overdue job
A daily job (`Jobs`, idempotent per business date) finds complaints open longer than `complaint.review_target_hours` as of today and publishes one `ComplaintOverdue` per complaint per age band. If the rule is NotSet, the run records "disabled" and publishes nothing (M12-P14).

## 6. Data entities and key constraints

### 6.1 Entities owned by M12
Conceptual, not table definitions.

| Entity | Key fields | Constraints |
|---|---|---|
| Complaint | ID, order ref, member ref, cook ref, rider ref (optional), order business date, raised at (UTC) and business date, raised by (user, role, on-behalf flag, channel), issue types, description, state, outcome, assigned Ops user, window rule version ID, history reference (order ID, last order-event ID, captured at) | Unique on order ref. State and outcome follow 4.4 and 4.6. Immutable once Resolved except history |
| ComplaintHistory | complaint, from state, to state, actor, role, time, reason | Append-only |
| EvidenceItem | ID, complaint, file key (`evidence` area), content type, size, added by (role), added at, kind (customer photo, Ops attachment) | Never updated or deleted by the application |
| PartyStatement | ID, complaint, party (Cook, Rider, Customer, Other), text, how obtained, recorded by, at | Append-only |
| FaultAssignment | ID, complaint, version, cook share, rider share, dabba share (basis points), rationale, assigned by, at, superseded flag | Shares sum to 10,000; one non-superseded version per complaint |
| CompensationDecision | ID, complaint, tier key, rule version ID, meal price (paise), meal refund share, meal refund (paise), additional credit (paise), total (paise), recovery lines (party Cook, amount, reason), approved by, at, M09 posting reference, idempotency key | At most one per complaint; total equals the 4.5.3 formula; recovery amount at most the Cook share of the total; immutable |

### 6.2 Invariants the database must enforce
1. One complaint per order.
2. Fault shares of a non-superseded assignment sum to 10,000.
3. At most one compensation decision per complaint; unique idempotency key.
4. History, evidence and statements are insert-only for the application role.
5. A Resolved complaint cannot be changed; only history entries may be added.

### 6.3 Events published
| Event | When | Main consumers | Note |
|---|---|---|---|
| `ComplaintRaised` | Intake committed | M13, M15 | In module-breakdown section 5 |
| `ComplaintResolved` | Outcome set | M13, M15 | Same |
| `CompensationApproved` | Decision committed | M13, M15 | Same |
| `ComplaintOverdue` | Open beyond target | M13, M15 | **New**, Proposed. Add to module-breakdown section 5 on approval |

## 7. Interfaces

### 7.1 Provided
| Interface | Operations | Called by |
|---|---|---|
| `RaiseComplaint` | customer or Ops on behalf; order, issue types, text, files, idempotency key | Customer app, Ops screens (through the API) |
| `AddComplaintInfo` | customer adds text or photos while AwaitingCustomer (Proposed) | Customer app |
| `WithdrawComplaint` | Proposed | Customer app |
| `StartReview`, `RequestCustomerInfo`, `AddPartyStatement`, `AssignFault`, `ResolveNotUpheld` | Ops use cases (`AssignFault` is in module-breakdown 3; the rest Proposed) | Ops screens |
| `ApproveCompensation` | in module-breakdown 3 | Ops screens |
| `GetComplaint`, `ListComplaints`, `ListMyComplaints`, `GetCompensationOptions(complaint)` | read, with filters (state, age, issue type, cook, date). Proposed | Customer app, Ops screens, M15 (read) |
| `OwnershipPolicy` registration | complaint belongs to its member | M01 ports |

No business module calls M12 (M13 and M15 only consume events or read; M15 may read lists).

### 7.2 Called by M12
Matches module-breakdown 1.1: M08, M09, M05, M01, M02. `ConfigService`, `Clock`, `AuditService`, `EventPublisher`, `Idempotency`, `Jobs`, `FileStorage`, `Translations` and the auth ports are used exactly as in M01 7.1.
| Module | Used for |
|---|---|
| M05 | `GetOrder` (state, member, cook, price snapshot); `GetOrderEventHistory` (event history, Delivered occurred-at) |
| M08 | `GetTasksForOrder` (delivery evidence and rider reference for an order) |
| M09 | `PostCompensation` only (compensation and the optional cook recovery line). Never `ReleaseHold`, `Post` or any other posting operation |
| M02 | Display data for the member (Ops screen); role and ownership through the M01 ports |
| M01 | As above; `CalendarService` is not used (window is in hours) |

### 7.3 Screens (hosted in the admin app, shell by M15; the customer part in the Customer app)
Customer: "Report an issue" form and "My complaints" status. Ops: complaint queue, complaint detail with evidence and order timeline, fault form, compensation form ([BKL] M-05). Finance: read-only decision list. All in English and Hindi. Layouts belong to a later plan.

### 7.4 External adapters
Object storage through the M01 port only. No payment, notification or maps adapter.

### 7.5 Assumed interfaces and events of other modules
Each line was aligned to the provider spec as written on 2026-12-17 (audit items 8, 16, 23). "In breakdown" means named in module-breakdown section 3 or 5.

| Module | Needed by M12 | In breakdown? | Detail |
|---|---|---|---|
| M05 | `GetOrder(orderRef)` | yes | Provided by M05 (M05 7.1): order with state, member reference, cook, price snapshot (integer paise), service date. M12 uses state, member, cook, price, service date. Delivered occurred-at comes from the history operation below
| M05 | `GetOrderEventHistory(orderRef, afterEventId?, limit?)` | no (M05-P24) | Provided by M05 (M05 4.8.8): events in event-ID order with `eventId`, `event`, `from`, `to`, `actor`, `role`, `device`, `occurredAt`, `receivedAt`, `reason`; errors `OrderNotFound`, `UnknownEventId`
| M08 | `GetTasksForOrder(order)` | no | Named by M08 (M08 7.1, 7.3): task facts (rider reference), proof items (timestamp, handoff type and note, file keys), linked rider issue reports, failed or retried attempts, command times. Read only, Ops access checked by M12. **Assumes** the rider reference is in the task facts (to confirm against M08 section 4 once final)
| M09 | `PostCompensation(member, parts{mealRefundPaise, creditPaise}, refs{orderRef?, complaintRef?, caseRef?, cook?, rider?}, faultShares[{party, bps}], cookRecovery?{cook, amountPaise}, ruleVersionId, key)` | **differs**: breakdown names `Post(lines, key)` and `Refund` | Provided by M09 (M09 4.2.1, 7.1.1); result `postingId`; errors `InvalidAmount`, `FaultSharesInvalid`, `OrderRequired`, `MealRefundExceedsCharged`, `CookRecoveryInvalid`, `RequesterNotAllowed`, `IdempotencyConflict`, `Busy` plus Transient `ProviderUnavailable`, `StorageUnavailable`. M09 builds the lines; M12 decides amounts; `cookRecovery` needs `refs.complaintRef` (M09-P29). Event `WalletCredited` (reason COMPENSATION_CUSTOMER) is M09's and M12 does not consume it
| M09 | `Reverse` (Finance only) | no | Finance corrects a posting without M12 (4.6.6); M12 does not call it |
| M02 | `GetProfile`, role and ownership through the M01 auth ports | yes | Display name of the member for Ops |
| M01 | `FileStorage` area `evidence`; categories **money** and **orders** in `AuditService`; rule keys in 4.1 added to the catalogue | partly | M01 spec 4.6.2 already lists `evidence` |
| Events from M05, M08, M09 | none consumed (4.8.3) | catalogue and M08 spec 6.3 list M12 as consumer of `PickedUp`, `Delivered`, `DeliveryFailed`, `RiderIssueReported` | Both lists can drop M12 |
| Event payloads to M13/M15 | role-tagged user references in M12's events | n/a | Requested from M13's side too (M13 spec 7.5) |

## 8. Non-functional requirements
Targets are **Proposed** (no number from the client). Sizing basis: **assumes** 50 cooks and 2,000 subscribers, pending client validation (DEC-001); complaints are a small share of 2,000 meals a day, so volume is low and correctness matters more than speed.

| Attribute | Target (Proposed) | Requirement |
|---|---|---|
| Intake | 95th percentile under 3 seconds including up to the technical maximum of photos on mobile data | NFR-06 spirit |
| Evidence integrity | No update or delete of history, evidence or statements by the application role; history is a reference, never a copy | NFR-03, S7 |
| Decision correctness | Approval and posting commit together or not at all (AC-14); one posting per decision under 50 parallel approvals | FIN-06, DEC-036 spirit |
| Audit | Every fault assignment, outcome and approval has an entry in the same transaction | NFR-03 |
| Privacy | Photos private, signed short-lived access; no personal data in logs or audit | NFR-04 |
| Language | All screens, errors and tier names in English and Hindi | NFR-07 |
| Availability | Intake works when M13 is down (notifications are event-driven and delayed, not blocking) | A7 (architecture) |
| Constraint | React, NestJS, PostgreSQL, modular monolith (**assumes** DEC-002, 003, pending client validation) | NFR-09 |

## 9. Open gaps

| ID | Gap | Effect on this spec |
|---|---|---|
| G-12 | Compensation amounts and fault-split rules (Q13) | `compensation.tiers` Pending, structure fixed (4.5.1); fault shares recorded (M12-P7) |
| R-06 | Cook attrition from charge-backs | M12-P9: recovery off unless a rule and an explicit approval exist |
| G-16 / Q20 | Who edits compensation tiers; second approver | 4.1: Ops edits; no four-eyes (architecture 11 lists it as a candidate, not assumed) |
| G-17, G-33 | Wallet and prepaid regulation | Compensation is a wallet credit; M09's rules apply |
| G-19 | Rider employment and pay | No rider recovery (4.6.5) |
| G-27 | Retention of photos and complaint data | Nothing deleted; retention configurable later |
| G-30 | What a payer may see of a member | Payer cannot raise or see complaints (assumption in 4.2.1) |
| G-34 | Language of user-written text | Not translated (4.7.4) |
| X-10 | [BKL] estimates low | Re-estimate after Approval: P-05, M-05, S-11 (issue half) are 24 draft hours for a wider scope |
| **NEW-M12-1** | [BKL] P-05 says "charge the at-fault party"; DEC-041, BR-13 and R-06 say no automatic charge-back. Is any recovery from cook or rider allowed after investigation? | Assumed: fault shares recorded; Dabba pays first; recovery from a cook only with `compensation.recovery_mode` = OnApproval and an explicit Ops line; none from riders. Client to answer (extend Q13) |
| **NEW-M12-2** | Complaints on orders that are not Delivered, and disputes of a failed-delivery charge (DEC-031); includes cook-fault failed deliveries released by M08 (DEC-064) | Assumed: not handled by M12; Ops resolves through M08 and M09. FDE or Ops to decide |
| **NEW-M12-3** | Time limit to complain after delivery; Ops response target | Assumed: rules `complaint.window_hours`, `complaint.review_target_hours`, values Pending. Client or Ops |
| **NEW-M12-4** | Abuse by repeat complainers | Assumed: no automatic control; Ops sees history; M15 report (M15 spec). Client or Ops |
| **NEW-M12-5** | Right of reply and visibility of the outcome for cook and rider | Assumed: Ops records party statements; cooks and riders have no screen. Client |
| **NEW-M12-6** | Reopen, second complaint on an order, and revoking a compensation | Assumed: none at launch; Finance corrects through M09 reversal. FDE |
| **NEW-M12-7** | Which amount rule drives DEC-017 (refund plus compensation when no replacement)? M11 does not call M12 | Not defined. Option: M11 reads a tier flagged for that use through `ConfigService` (reading rules is allowed for all modules). FDE to settle with the M11 spec |
| **NEW-M12-8** | Serious incidents (illness, allergic reaction): who responds, and what legal duties exist | Assumed: Ops handles outside the system; complaint flagged Quality or safety. Client or legal |
| **NEW-M12-9** | **Proposed.** Cost recovery from a cook after a cook-fault failed delivery (DEC-064, BR-13). M09 `PostCompensation` needs a total above zero and has no recovery-only operation; M12 takes no complaint on a non-Delivered order (M12-P3) | Not supported at launch: recovery only rides on a customer compensation for a Delivered order. FDE to decide whether M12 opens Ops-initiated investigations on failed orders, and whether M09 needs a recovery-only posting (provider change, not made here) |
| **NEW-M12-10** | **Proposed.** `GetTasksForOrder` result shape is not yet defined in M08 (names only: task facts, proof, issues, command times); fault-share party values are not enumerated in M09 | M12 assumes the rider reference is in the task facts and the party values Cook, Rider, Dabba. Confirm in the final M08 and M09 specs |

## 10. Acceptance criteria

Each is testable. "Fixed clock" means the test supplies `Clock`. Tests run against a real PostgreSQL. M05, M08, M09 are replaced by fakes honouring the interfaces in 7.5. Money figures are test data, not proposals.

| ID | Criterion | Covers |
|---|---|---|
| AC-01 | **Success criterion S7.** For a seeded delivered order with a complaint, Ops can open one screen that shows the meal, cook, rider, the order timeline with occurred-at and received-at, the delivery evidence and the customer's photos | 4.3, S7 |
| AC-02 | After a fault assignment and an approval, the `PostCompensation` call carries no `cookRecovery` and the cook's payable is unchanged, unless `compensation.recovery_mode` = OnApproval **and** the approval carried an explicit recovery line; there is never a rider line. With Off, an approval request containing a recovery line is rejected by M12 before M09 is called | 4.6, BR-13, S7 |
| AC-03 | A customer who is the order's member can raise a complaint on a Delivered order inside the window. A payer who is not the member, another customer, a Cook and a Rider are all refused | 4.2.1, 4.7.1 |
| AC-04 | Orders in states other than Delivered are refused | M12-P3 |
| AC-05 | With the fixed clock, a complaint is accepted at window minus one minute and refused at window plus one minute (using the Delivered occurred-at time). With `complaint.window_hours` NotSet, intake is refused and the launch-readiness report lists the rule | 4.2.2, M01 AC-10 |
| AC-06 | A second complaint for the same order, including one after Withdrawn, is refused; two simultaneous submissions create one | 4.2.3, 6.2 |
| AC-07 | Wrong, Missing and Quality or safety without a photo are refused with a field error in English and in Hindi; Late without a photo is accepted; Other without text is refused | 4.2.4, 4.2.5 |
| AC-08 | A disallowed file type or oversize photo is rejected and the complaint is not created | 4.2.4, M01 AC-20 |
| AC-09 | Repeating the same intake with the same idempotency key returns the same complaint and stores photos once | 4.2.6 |
| AC-10 | The stored history reference equals the order ID and last event ID at intake; events added afterwards are shown marked "after the complaint"; the earlier events are unchanged | 4.3.2 |
| AC-11 | Photos are reachable only through short-lived signed URLs, only for Ops and for the customer's own photos; Finance, Cook and Rider get a refusal | 4.3.5, 4.7.2 |
| AC-12 | Fault shares that do not sum to 10,000, or a Rider share for an order with no rider reference, are rejected; a second assignment keeps the first as superseded and exactly one is current | 4.4.4, 6.2 |
| AC-13 | Approval without a current fault assignment is refused. NotUpheld needs no fault assignment but needs a reason | 4.4.6, 5.6 |
| AC-14 | A forced permanent failure in `PostCompensation` rolls back the decision, the state change, the audit entry and the events; a forced failure after the posting call rolls back the posting request too | 4.6.1, M12-P10 |
| AC-15 | Tier calculation: price 20,000 paise with a tier of 5,000 basis points and credit 1,500 paise gives meal refund 10,000 and total 11,500; price 3,333 paise with 5,000 basis points gives 1,667 (halves up). No floating point in the stored values | 4.5.3 |
| AC-16 | Rule versions: tiers V1 effective 2027-01-01 and V2 effective 2027-02-01; a complaint raised 2027-01-31 and approved 2027-02-03 is computed with V1 and stores V1's version ID | 4.5.5, M12-P8 |
| AC-17 | Ops cannot enter a free amount or pick a tier not applicable to any of the complaint's issue types; with `compensation.tiers` NotSet, approval is refused | 4.5.4, 5.5 |
| AC-18 | M09 returning `MealRefundExceedsCharged` (earlier meal refunds for the order plus this one above the amount charged) leaves the complaint FaultAssigned with a visible reason and no data changed | 4.5.6 |
| AC-19 | 50 parallel approvals of one complaint produce exactly one decision and one posting; the same idempotency key returns the first result | 4.6.7, 6.2 |
| AC-20 | With `compensation.recovery_mode` NotSet, approval is refused. With OnApproval, a recovery line above the Cook's share of the total (total times Cook basis points divided by 10,000, rounded down) is rejected by M12; a recovery for a cook other than the order's cook, or without `refs.complaintRef`, would be `CookRecoveryInvalid` from M09 | 4.6.4 |
| AC-21 | An attempt to update or delete a history, evidence or statement row, or to change a Resolved complaint, fails at the database for the application role | 6.2, S7 |
| AC-22 | Audit entries exist for intake, fault assignment, outcome and approval, written in the same transaction (forced rollback test), category money for approval and orders for the rest; no photo content or contact details appear in any audit entry or log (sentinel scan) | 4.8.1, M01 AC-27 |
| AC-23 | `ComplaintRaised`, `ComplaintResolved`, `CompensationApproved` exist if and only if their changes committed; payloads hold references only; duplicates delivered to a sample subscriber change its state once | 4.8.2, M01 AC-16 |
| AC-24 | With `complaint.review_target_hours` NotSet the overdue job records "disabled" and publishes nothing; when set, one `ComplaintOverdue` per complaint per age band; re-running the same business date adds none | M12-P14, 5.8 |
| AC-25 | Ops on-behalf intake records the Ops user and channel; a late complaint accepted by Ops carries a reason | 5.2, M12-P13 |
| AC-26 | Withdrawal is allowed in Raised, InReview and AwaitingCustomer and refused once Resolved | 5.7 |
| AC-27 | Every M12 screen and error renders in English and Hindi; money shows as INR with Indian digit grouping; tier names show in the user's language | 4.7.4, M01 AC-21 |
| AC-28 | A static boundary check finds M12 calls only to M08 (`GetTasksForOrder`), M09 (`PostCompensation` only; no `ReleaseHold`, `Post` or ledger line construction), M05 (`GetOrder`, `GetOrderEventHistory`), M01, M02, no module imports M12 internals, no direct clock use, and rule values read only through `ConfigService` | DEC-050, M01 AC-22 |
| AC-29 | **Call shape (audit item 8).** With M09 faked per its interface, approval of a tier with 20,000 paise price, 5,000 bps share and 1,500 credit sends one `PostCompensation` with `parts{mealRefundPaise 10000, creditPaise 1500}`, `refs{orderRef, complaintRef = the complaint ID, cook, rider}`, `faultShares` of non-zero parties summing to 10,000, `ruleVersionId` = stored tier version, key `complaint:<ID>:decision:1`, and no `cookRecovery`; no other M09 operation is called | 4.6.2, M09 AC-33 |
| AC-30 | With OnApproval and an Ops recovery line of the Cook share, the same call carries `cookRecovery{cook = order's cook, amountPaise}` and `refs.complaintRef`; a fake M09 returning `CookRecoveryInvalid` rolls the approval back and Ops sees the reason; a Transient `Busy` is retried with the same key and gives one decision | 4.6.4, M09 AC-47 |
| AC-31 | **Evidence calls (audit item 16).** Intake and the detail screen call M05 `GetOrderEventHistory` (with `afterEventId` for later events; `UnknownEventId` and `OrderNotFound` shown as errors) and M08 `GetTasksForOrder`; the Delivered occurred-at used for the window is the `occurredAt` of the history event with `to` = Delivered; no other M05 or M08 operation is called for evidence | 4.2.2, 4.3.2, 4.3.4 |
| AC-32 | **Events (audit item 23).** M12 has no subscription to any M05, M08 or M09 event: a Delivered, DeliveryFailed, RiderIssueReported, OrderStateChanged, WalletCredited or HoldReleased event delivered to the bus creates and changes no complaint | 4.8.3 |
| AC-33 | **Cook-fault order (DEC-064).** For an order whose hold was released with COOK_FAULT (failed state), intake is refused as not Delivered; M12 makes no `ReleaseHold` call anywhere; for a Delivered-order complaint on a cook-fault-released hold (not expected) a meal refund share above 0 is shown as refused by M09 (`MealRefundExceedsCharged` or `OrderRequired`) | 4.6.8, M12-P3 |

## 11. Traceability

| Source or requirement | Spec section | Acceptance |
|---|---|---|
| FR-25, [CALL] 00:03:36 | 4.2, 4.5 | AC-03..09, 15..17 |
| FR-26, [REF] Gap 12, DEC-041 | 4.2-4.4, 5.1-5.6 | AC-01, 10..13 |
| BR-12, [CALL] 00:03:36, 00:03:53 | 4.4.4, 4.6.3 | AC-12 |
| BR-13, S7, DEC-064 | 4.6, 4.6.8 | AC-02, 20, 30, 33 |
| FIN-06, [BKL] P-05 | 4.5, 4.6, 7.5 | AC-14..20, 29, 30 |
| UR-O1, [BKL] M-05 | 5.3-5.5, 7.3 | AC-01, 17 |
| [BKL] S-11 | Issue half 4.2; **ratings half is M14** | AC-03..09 |
| NFR-03 | 4.8.1 | AC-21, 22 |
| NFR-04 | 4.3, 4.7 | AC-11, 22 |
| NFR-07, DEC-006 | 4.7.4 | AC-07, 27 |
| DEC-047, P5 | 4.1, 4.5.5 | AC-05, 16, 20 |
| DEC-050 | 4.8.3-4.8.4, 7.2 | AC-28, 31, 32 |
| G-12, Q13 | 4.1, 4.5.1 | AC-17 |

[BKL] coverage: P-05 (4.5, 4.6; scope narrowed by NEW-M12-1), M-05 (screens 7.3, workflow 5.3-5.5), S-11 (issue half only). Not in [BKL]: party statements, fault versions, overdue job, Ops on-behalf intake (X-10).

## 12. Approval

| Item | State |
|---|---|
| FDE review | **Pending. Stop here for review** |
| M12-P1..P16 | Proposed; to be approved, changed or rejected by the FDE |
| New rule keys `compensation.tiers` (exists), `compensation.recovery_mode`, `complaint.window_hours`, `complaint.review_target_hours` | Proposed; add the new three to the M01 catalogue on approval |
| New event `ComplaintOverdue` | Proposed; add to module-breakdown section 5 on approval |
| New gaps NEW-M12-1..10; conflict NEW-M12-1 (P-05 versus BR-13) | To be registered by the FDE |
| Client validation | Not started. Every flagged item above is unvalidated |
| After approval | Record decisions; update `docs/05-traceability/matrix.md`; module-breakdown M12 interface list and event list |

## 13. Audit response (Phase 2 alignment to M05, M08, M09; 2026-12-17)
All changes are Proposed unless they quote a decision; nothing is client-validated.
- **Item 8 (M12 vs M09):** M12 calls M09 `PostCompensation(member, parts, refs, faultShares in basis points, cookRecovery?, ruleVersionId, key)` and builds no ledger line (4.6.2, 7.2, 7.5). `refs.complaintRef` is always passed; `cookRecovery` only after an investigation with the complaint ref, else M09 returns `CookRecoveryInvalid` (4.6.4, M09-P29). M12 decides every amount, M09 only enforces bounds (M09-P21; 4.5.6). M12 does not call `ReleaseHold` (audit item 27; 4.6.2, 4.6.8, AC-28, AC-33). DEC-064 path added (4.6.8, NEW-M12-9). Tests AC-02, 14, 18, 20, 29, 30, 33.
- **Item 16:** M05 `GetOrderEventHistory(orderRef, afterEventId?, limit?)` and `GetOrder`; M08 `GetTasksForOrder` (4.2.2, 4.3.2, 4.3.4, 7.5). The draft name `GetDeliveryEvidence` is retired. Tests AC-31. Old: M09 charged amount as price fallback removed (4.5.2).
- **Item 23:** M12 consumes no M05, M08 or M09 event and says which (4.8.3); M08 spec 6.3 and the module-breakdown list should drop M12 as a consumer. Test AC-32.
