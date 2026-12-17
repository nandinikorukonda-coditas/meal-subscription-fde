# Module Spec: M03 Cook Management

Status: **Draft** (written 2026-12-17, awaiting FDE review). Not Approved. Not client-validated. No application code may be written from this spec until it is Approved (CLAUDE.md rule 4).
Depends on: M02 and M01 (module-breakdown 1.1), plus **M09** for the cook's payout details (**FDE-Default** (DEC-060, X-14 ruled): assumes this, pending client validation; new edge M03 to M09 not yet in module-breakdown 1.1; M03-P5, X-M03-1). M03 calls no other module (DEC-050). M03 uses M01 `ConfigService`, `CalendarService`, `AuditService`, `Clock`, `EventPublisher`, `Idempotency`, `Jobs`, `FileStorage`, `Translations` and the auth ports exactly as named in the M01 spec section 7.1.
Roles: Cook (own profile, onboarding, leave, unavailability), Ops (approval, status, leave on behalf, document verification), Finance (sees payout details only through M09). Customers see only the public kitchen subset, through M04.
Sources: [CALL] 00:02:14, 00:02:27, 00:03:53, [REF] 6, 7.1, 9.4, [BKL] C-01, C-07, M-06 (cook half), I-04 (cook half, see X-M03-3). Registers in `docs/02-registers/`. Parent documents: `module-breakdown.md` section 3 (M03), 4, 4.1, 5, 6; `architecture.md` (P8, 8.3, 9.3, 10); M01 spec; M02 spec.

## 0. How to read this spec

### 0.1 Flagging convention
Every User-Decision or FDE-Default this spec relies on is written "**assumes X, pending client validation (DEC-nnn)**". Nothing in the decision log is client-validated.

### 0.2 Status labels used inside this spec
| Label | Meaning here |
|---|---|
| (DEC-nnn) with the flag | Taken from the decision log, status as shown in section 3.1 |
| **Proposed (M03-Pn)** | A design choice made in this spec that no source or decision states. **Not a decision.** It becomes one only when the FDE approves this spec. Listed in section 3.2 |
| Pending | Needs a client or FDE answer. Behaviour is configurable or provisional |

### 0.3 What this spec does not contain
No code, no table definitions, no API contracts, no screen layouts, no provider or product names.

### 0.4 Terms
Glossary terms are used as defined. Terms added for this spec (Proposed glossary additions, section 12): **Leave** (a booked range of dates on which a Cook will not cook, booked in advance), **Same-day report** (a Cook's "cannot cook today" report for the current business date), **Unavailability** (the umbrella for Leave, Same-day report, and Ops pause or deactivation: any date on which the Cook cannot be assigned meals), **Kitchen** (the Cook's cooking place and its public and private details).

## 1. Purpose and responsibility

M03 manages the cook as a business partner. It does five things:

1. **Onboarding and approval** (DEC-007): kitchen profile, food types and allergens handled, documents, payout details capture, Ops review and approval (FR-32 cook part, OR-05 cook part, [BKL] I-04 cook half, M-06 cook half).
2. **Cook status**: Draft, Submitted, Active, Paused, Deactivated, Rejected, changed by Ops (DEC-010), mirrored to the Cook role in M02.
3. **Availability**: planned Leave booked in advance, same-day "cannot cook today" reports ([BKL] C-07, FR-14, DEC-008), and the rule that sets the minimum notice for Leave.
4. **The trigger for replacement**: M03 publishes events when a Cook becomes unavailable; M11 reacts (BR-06, architecture P8). M03 never searches for or contacts replacement cooks.
5. **The cook app shell** ([BKL] C-01): simple, mobile-first, low-data, English and Hindi (NFR-06, NFR-07).

**In scope:** everything above, including the Ops cook-approvals screen (ownership rule O9).

**Not here:**
- Menu and price (M04); capacity and slot arithmetic (M05, including the rule that a Cook cannot lower capacity below the reserved count, DEC-054); ratings logic (M14); payouts and the payout-details **record** (M09, M03-P5); replacement cases (M11).
- The Cook's **account**, sign-in, sessions and Cook role record (M02). M03 sets the status of the Cook role through `SetRoleStatus`.
- Rider onboarding and approval (M02).
- Ranking or exposure of cooks (M14, M04; M03 does not rank, ownership rule O8).

## 2. Requirements covered

| ID | Requirement | Source | Status | How M03 covers it |
|---|---|---|---|---|
| FR-14 | Cook marks unavailable or books advance leave | CALL 00:02:14 | Confirmed-Client (need) | Section 4.4 to 4.6; flow part (replacement) is M11 |
| FR-32 (cook part) | Cook approval, pause, deactivation | BKL M-06 | User-Decision | Sections 4.2, 4.3 |
| OR-05 (cook part) | Cook onboarding with documents and Ops approval | BKL I-04 | User-Decision | Sections 4.1 to 4.3 |
| UR-K1 (profile, unavailability) | Cook profile; mark unavailable | requirements.md | User-specific | Sections 4.1, 4.5, 4.6, 4.9 |
| INT-05 | Object storage for documents and photos | architecture 10 | Proposed | Uses the M01 `FileStorage` port, areas `documents` and `media` (4.7) |
| INT-06 (data capture) | Cook bank or UPI details | architecture 10 | Proposed | Captured in onboarding, **stored by M09** (4.8, M03-P5) |
| NFR-06 | Cook app simple, mobile-first, low-data | BKL C-01; A-05 | Assumption | Section 4.9 |
| NFR-07 | English and Hindi, extensible | BKL I-06; DEC-006 | User-Decision | Section 4.10 |
| NFR-04 (baseline) | Protect personal and payment data | REF 7.1; architecture 8.3 | Proposed | Sections 4.7, 4.8, 4.11 |
| NFR-05 (sizing) | 50 cooks | DEC-001 | User-Decision | Section 8 |
| BR-06 (supporting) | Lunch guaranteed every working day | CALL 00:02:04 | Confirmed-Client | M03 supplies the trigger events and `IsCookAvailable` |
| BR-14, FR-27 (supporting) | New cooks get a chance | CALL 00:03:53 | Confirmed-Client | `CookApproved` event and activation date are the "new cook" input for M14 (7.1) |
| NFR-03 (supporting) | Audit | REF 7.1 | Proposed | Categories `cook-status` and `identity` (4.11) |

[BKL] coverage: C-01 (4.9), C-07 (4.4 to 4.6), M-06 cook half (4.3), I-04 cook half (4.1, 4.2, 4.7, 4.8). Not in [BKL]: document verification workflow, Ops-on-behalf leave, kitchen change review, document expiry (X-10 widened).

## 3. Decisions relied on

### 3.1 Decision-log items
| DEC | Decision (short) | Status | Flag | Used in |
|---|---|---|---|---|
| DEC-001 | 50 cooks, 2,000 subscribers | User-Decision | **assumes** this scale, pending client validation | Section 8 |
| DEC-002 | Customer, Cook, Admin web apps; Rider PWA | User-Decision | **assumes** this, pending client validation | Cook app is a responsive web app, not offline-first (4.9.5) |
| DEC-005 | Roles Customer, Cook, Rider, Ops, Finance | User-Decision | **assumes** these roles, pending client validation | Section 4.3, 7 |
| DEC-006 | English + Hindi at launch | User-Decision | **assumes** both languages, pending client validation | Section 4.10 |
| DEC-007 | Cooks and riders onboarded with Ops approval; documents required (list Pending) | User-Decision | **assumes** this, pending client validation | Section 4.2, 4.7 |
| DEC-008 | Cook reports unavailability in the app, or books leave in advance | User-Decision | **assumes** this, pending client validation | Sections 4.4 to 4.6 |
| DEC-009 | Customer picks the cook; ranking only orders the list | User-Decision | **assumes** this, pending client validation | M03 does not rank (1) |
| DEC-010 | Ops pauses or deactivates cooks manually | User-Decision | **assumes** this, pending client validation | Section 4.3 |
| DEC-018 | Working days Mon-Fri minus public holidays | User-Decision | **assumes** this, pending client validation | Leave notice counted in working days (4.4.3), same-day report only on a working day (4.5.2) |
| DEC-040 | Replacement: auto-search, price rule, time limit, then Ops | FDE-Default | **assumes** this, pending client validation | M11's flow; M03 supplies the trigger (4.6) |
| DEC-047 | Rules as versioned, effective-dated, audited runtime configuration | FDE-Default | **assumes** this, pending client validation | M03 rule keys (4.12) |
| DEC-050 | Dependency rules; graph acyclic; events never create a dependency | User-Decision | **assumes** these rules, pending client validation | Section 7; M03-P5, M03-P9 |
| DEC-054 | Cook cannot lower capacity below the reserved count; planned leave needs a minimum notice (configurable, value Pending); leave on reserved dates opens replacement cases | FDE-Default | **assumes** this, pending client validation | The notice rule is M03's (4.4.3); the capacity part is M05's |
| DEC-059 | One account per verified phone; several roles with role switch; each cook has their own phone | FDE-Default | **assumes** this, pending client validation | A Cook may also be a Customer (4.2.8); no shared logins |

### 3.2 Decisions made inside this spec (Proposed, for the FDE to approve or change)
These have no source. None is in the decision log.

| ID | Proposal | Reason and cost |
|---|---|---|
| M03-P1 | **Cook status model:** Draft (onboarding in progress), Submitted (awaiting review), Active, Paused, Deactivated, Rejected. Ops review outcomes: **Approve**, **Return for changes** (back to Draft with a reason), **Reject** (terminal unless Ops **reopens** it to Draft). Pause and Deactivate have an effective business date (today or later) and Pause an optional end date; Ops resumes a Cook by action | DEC-007 and DEC-010 name approval, pause and deactivation but no states. Cost: a Paused Cook with no end date stays paused until Ops acts |
| M03-P2 | **Two kinds of unavailability set by the Cook**: **Leave** (a date range booked in advance, subject to the minimum-notice rule) and a **Same-day report** (current business date only, no notice rule, cannot be withdrawn by the Cook). **Ops may book Leave or a Same-day report on a Cook's behalf**, overriding notice, with a reason, audited | DEC-008 names both ways without detail. A same-day report cannot be refused on notice grounds because it reports a fact. Non-withdrawal avoids a cook un-reporting after M11 has already acted. Cost: Ops handles mistakes |
| M03-P3 | The minimum notice (rule `leave.min_notice_days`) is counted in **working days** between the business date of booking and the first Leave date, using `CalendarService`; the value 0 is allowed and means "no minimum"; a NotSet rule makes **Leave booking refuse** (fail closed, M01-P3) but never blocks a Same-day report | The catalogue (M01 4.1.9) names the key as a count without a unit. Working days follow DEC-018 |
| M03-P4 | **Approval preconditions:** kitchen profile complete; every mandatory document type of the rule as of the approval date has a **Verified, non-expired** document; the approving Ops user is not the Cook's own Account (M02-P2). Payout details are **not** a precondition (Pending, NEW-M03-5) | [BKL] I-04 lists "approval status" with documents and bank or UPI. Whether payout details gate approval is unstated; M09 gates the first payout instead |
| M03-P5 | **Payout details are stored and owned by M09** (the payout destination: X-14 position that M09 owns it), entered through the Cook's onboarding screen. M03 calls M09 `SetPayeeDetails(cookUser, details, key)` and `GetPayeeStatus(cookUser)`. **FDE-Default, DEC-060 (X-14 ruled): assumes this, pending client validation**; M09's spec provides exactly these two operations. If the FDE rules the other way (M09 owns the screen), M03 drops the calls and the Payout step in 4.8 | module-breakdown 3 gives M03 "bank or UPI details" as owned data, but M09 must read them and **M09 may call no business module** (DEC-050 rule 5). Making M09 call M03 is forbidden; making M03 call M09 is acyclic (M09 calls only M01 and M02). **Requires adding M03 to M09's callers in module-breakdown 1.1.** Conflict X-M03-1 |
| M03-P6 | Cook-authored text (kitchen name, description, pickup note, leave reason note) is stored as a **localized text value** (English and optional Hindi) and displayed in the viewer's language with fallback; the Cook app asks for English and offers Hindi | G-34 (language of cook-authored content) is open. This keeps both answers possible without a schema change. Cost: an extra optional field |
| M03-P7 | **Customer-facing kitchen data is limited** to kitchen name, description, locality, food types, allergens handled, photos. The full kitchen address and pickup note are visible to Ops and are passed to M05 for the order and then to M08 for the Rider; never to customers | Cooks work from home (A-05 context); privacy (NFR-04). Cost: customers see locality only |
| M03-P8 | **Document model** as in M02 (4.10.4): one record per upload, Submitted, Verified or Rejected, expiry date for expiry-tracked types, supersede not delete, Ops may upload on a Cook's behalf, every signed-URL issuance audited. A daily job publishes `CookDocumentExpired`; **no automatic status change** | Parallel to M02-P12 so Ops uses one working pattern |
| M03-P9 | When a Cook books Leave, the Cook app may show "N customers will be affected" by **composing a read from M05's own endpoint at the presentation layer**. M03's backend never queries M05. **FDE to confirm** that presentation-layer composition is not a dependency under DEC-050; if it is, the warning is dropped and Ops is alerted by M13 from the event instead | DEC-054 wants the Cook to know. M03 may not call M05 (1.1) |
| M03-P10 | **Cook app shell** content and the target that "mark unavailable today" is reachable from the home screen in **at most two taps** including confirmation | architecture 12 says "few taps" without a number. The number is Proposed |
| M03-P11 | New events beyond module-breakdown section 5: `CookSubmittedForApproval`, `CookLeaveCancelled`, `CookDocumentExpired`; and a defined payload for `CookUnavailable` and `CookStatusChanged` (6.3) | Needed for Ops queues and M11 |
| M03-P12 | `GetCook` returns two shapes: a **public subset** (for M04 and display callers) and a **full subset** with the kitchen pickup address, coordinates, pickup note and pickup contact (name and phone), for **M05**, which carries them into the order snapshot and on to M08. Exact fields in 7.1.1. M05 calls `M03.GetCook(cook, Full)` (agreed in the audit fix; M05's spec lists it) | M05 calls M03 (1.1); M08 has no call to M03, so the pickup location must reach M08 through the order |
| M03-P13 | The Kitchen address is geocoded through the maps port (INT-02) at save; a failure leaves it Unresolved and Ops may set a pin. After approval, a **change of Kitchen address** is a request reviewed by Ops while the old address stays in force | The kitchen address drives distance (M04) and pickup (M08). The module-breakdown call list shows no maps adapter for M03; adapters are not module calls |
| M03-P14 | A Leave can be **cancelled** for its future days (or in full if not started) by the Cook before it starts and, for its remaining days, any time by Ops; it cannot be extended (a new Leave is booked and the notice rule applies to it); two active Leaves for one Cook cannot overlap | Keeps the record simple and the notice rule meaningful |
| M03-P15 | Kitchen **food types** and **allergens handled** are chosen from the M02 vocabulary (`ListDietTags`, diet and allergen kinds) as an informational declaration. M04 filters on **dish** tags (M04), never on this declaration | [BKL] I-04 lists "food type, allergens". The vocabulary belongs to M02 (M02-P10) |
| M03-P16 | An Ops user may not approve, reject, activate or reopen a Cook whose Account is their own (M02 rule 4.4.8) | Conflict of interest |

| M03-P17 | **One list of availability reason codes**: `NotActive`, `Paused`, `Deactivated`, `LeaveBooked`, `SameDayUnavailable`, `NotWorkingDay`. M11 and M05 align to this list (the former names OnLeave, SameDayReport, StatusPaused, StatusDeactivated are retired). A date with several causes returns one primary `reason` by the fixed precedence in 4.6.1 and all causes in `reasons` | Audit item 13. Stops two vocabularies for the same fact |
| M03-P18 | `GetCook` accepts a **batch** (`GetCooks(cooks[], shape)`), and `ListActiveCooks` takes an **as-of date** (default today) so that callers planning a future date (M04 `SearchCooks(forDate)`, M11) see Cooks as Active on that date | Audit items 5 and 30. M15 needs names in bulk; M04 needs status as of the search date |
| M03-P19 | The event `CookApproved` carries `cookId`, `userId` and `firstActivationDate` (business date) so that M14 can compute "new cook" without calling M03 | Audit item 11: "new cook" is computed once, by M14, from this date (M04-P14) |

**On approval,** the FDE should record M03-P1..P19 as decisions, and add M03 to M09's callers in module-breakdown 1.1 (done: M03-P5 ruled by DEC-060, FDE-Default, pending client validation).

## 4. Business rules

### 4.1 Cook record and Kitchen profile ([BKL] I-04 cook half, C-01)
4.1.1 A **Cook** is created lazily the first time a person with a Cook role assignment (Pending or Active, M02) opens the cook app, and is keyed by user ID. The Cook's **account**, phone and personal name stay in M02 (`GetProfile`). Ops starts onboarding by inviting the phone number as Cook (`InviteUser`, M02-P1); M03 does not create accounts. **Assumes** invitation-only onboarding is accepted (Proposed M02-P1).
4.1.2 **Kitchen profile fields:** kitchen name (localized, M03-P6), description (localized, optional), Kitchen address (lines, locality, pincode, geocode and status, M03-P13), pickup note (localized, optional, for example "gate 2, third floor"), food types and allergens handled (M03-P15), up to a technical-setting number of kitchen photos (area `media`). Capacity, menu and price are **not** here (M05, M04).
4.1.3 **Required for "profile complete":** kitchen name, Kitchen address with locality and pincode, at least one food type. Description and photos are optional.
4.1.4 **Cook edits** of kitchen name, description, pickup note, photos and food types take effect immediately and are audited. Kitchen address changes are reviewed (M03-P13).
4.1.5 Customers see the public subset only (M03-P7), served through M04.

### 4.2 Onboarding and review (DEC-007)
**Assumes** cooks are onboarded with Ops approval and documents, pending client validation (DEC-007). **Provisional** on the document list (G-18).

4.2.1 The Cook completes the profile (4.1), uploads documents for each type in the rule `cook.required_document_types` for the current business date (4.7), and enters payout details (4.8). Ops may do any of these on the Cook's behalf, audited.
4.2.2 **Submit** is allowed when the profile is complete and every mandatory type has at least a Submitted document. Status becomes Submitted; `CookSubmittedForApproval` is published (Ops queue visibility).
4.2.3 **Ops review.** Ops sees the profile, documents (signed URLs, audited, 4.7.5), the payout-details status from M09 (`GetPayeeStatus`, informational) and decides:
- **Approve:** allowed only if the preconditions of M03-P4 hold. In one transaction: status Active, activation date recorded, M02 `SetRoleStatus(user, Cook, Active)`, audit (category `cook-status`), `CookApproved` and `CookStatusChanged`.
- **Return for changes:** reason mandatory; status Draft; the Cook sees the reason; documents already Verified stay Verified.
- **Reject:** reason mandatory; status Rejected; M02 role status Deactivated; audit; `CookStatusChanged`. Ops may **reopen** a Rejected Cook to Draft with a reason (role status back to Pending).
4.2.4 A Cook cannot be approved if the document rule is NotSet (fail closed, M01-P3). Ops may set an explicit empty list (a deliberate version with no rows) to mean no documents are required; that is audited.
4.2.5 An Active Cook is **listed** to customers only when M04 also finds a published menu and a current price (M04). Activation does not by itself list the Cook.
4.2.6 After approval the Cook still needs **capacity** (M05) before any subscription can reserve their slots; M03 does not set a default capacity. A Cook with no capacity set shows as unavailable in M05's summary (M05 spec).
4.2.7 A person's **first** activation date is kept for M14's "new cook" input (BR-14).
4.2.8 A person holding Cook and Customer roles uses one Account (DEC-059). Customer data (addresses, diet) and cook data are separate; M03 never reads Customer data. **Assumes** DEC-059, pending client validation.

### 4.3 Cook status and Ops actions (DEC-010, M03-P1)
**Assumes** Ops pauses or deactivates cooks manually, pending client validation (DEC-010).

4.3.1 States and allowed transitions:
| From | To | By | Notes |
|---|---|---|---|
| Draft | Submitted | Cook or Ops on behalf | 4.2.2 |
| Submitted | Active, Draft, Rejected | Ops | 4.2.3 |
| Rejected | Draft | Ops | Reopen |
| Active | Paused, Deactivated | Ops | With effective date and reason |
| Paused | Active (Resume), Deactivated | Ops | |
| Deactivated | none | | Final at launch. A returning Cook needs Ops to reopen only if Rejected; a Deactivated Cook is **not** reopened in this spec (NEW-M03-2) |
4.3.2 **Effective date.** A pause or deactivation is effective from a business date that is today or later (never in the past). A pause may have an end date; without it the pause lasts until Ops resumes. Resume has an effective date of today or later.
4.3.3 **Effect on availability.** From the effective date, `IsCookAvailable(date)` is false for every date covered by a pause or after a deactivation (4.6.1).
4.3.4 **Effect on customers and orders.** M03 publishes `CookStatusChanged` with the effective period; M11 consumes it and opens replacement cases for reserved dates through M05 (DEC-054, DEC-040); M04 stops listing a Paused or Deactivated Cook; M09 keeps paying out for meals already delivered (M09's rule). What happens to **existing subscribers** of a deactivated Cook beyond replacement is not defined (NEW-M03-2). **Assumes** DEC-054 and DEC-040, pending client validation.
4.3.5 **Mirror to M02.** In the same transaction as its own status change, M03 calls `SetRoleStatus(user, Cook, status, reason)` with the matching value (Draft or Submitted: Pending; Active: Active; Paused: Paused; Deactivated and Rejected: Deactivated). M02 never decides the Cook's status.
4.3.6 **Self-approval** is refused (M03-P16).
4.3.7 What a Paused or Deactivated Cook may still see (own profile, status, earnings and statements) is flagged per permission in M02 (`readOnlyWhenSuspended`); the list for a Deactivated Cook is Pending (NEW-M02-8).
4.3.8 Every status change needs a reason and is audited (category `cook-status`: actor, role, old, new, effective date, reason).

### 4.4 Planned leave ([BKL] C-07, FR-14, DEC-008, DEC-054)
**Assumes** Cooks book leave in advance, pending client validation (DEC-008), and that planned leave needs a configurable minimum notice with value Pending (DEC-054).

4.4.1 A **Leave** has: Cook, first date, last date (inclusive), reason category (a short list defined in code: personal, health, travel, festival, other; labels in English and Hindi), optional localized note, status (Booked, Cancelled), created by (Cook, or Ops on behalf), created at, notice overridden (yes or no, with the Ops reason).
4.4.2 Dates must be business dates; the first date must be later than today for a Cook's own booking. A range may include non-working days (they simply have no effect). At least one date in the range must be a working day per `CalendarService`, otherwise the booking is refused as having no effect.
4.4.3 **Minimum notice** (rule `leave.min_notice_days`, owner M03, type count, unit **working days**, `launchCritical` yes, value **Pending**, G-28; M03-P3). Notice = `workingDaysBetween(today, firstDate)` per `CalendarService`; booking is allowed when notice is at least the rule value **as of today**. A NotSet rule refuses the **Cook's own** Leave booking with a localized message; Ops can still book on the Cook's behalf with an explicit override (4.4.5), which does not depend on the rule. The rule is read through `ConfigService` and the rule version ID is stored on the Leave (architecture P5). **Ownership (audit item 24):** `leave.min_notice_days` is owned by **M03** only (M03 defines it, M03's Ops screen sets it in the M01 Rules screen). **M05 consumes it read-only** (through M01 `ConfigService`, as M05's spec states) for the capacity-lowering and replacement-notice interplay (DEC-054); M05 never edits it and M03 does not read any M05 rule.
4.4.4 **Overlap.** A new Leave cannot overlap a Booked Leave of the same Cook; the Cook is shown the existing one.
4.4.5 **Ops on behalf.** Ops may book Leave for a Cook for any dates from today, with a mandatory reason; the notice rule is overridden and the Leave is marked "notice overridden" (audited). This is how short-notice absences known in advance are recorded.
4.4.6 **Cancel (M03-P14).** A Cook may cancel a Leave not yet started in full; for a started Leave the Cook may end it from tomorrow (the remaining days become Cancelled). Ops may cancel any remaining days with a reason. A Leave cannot be extended. Cancellation publishes `CookLeaveCancelled`. **What happens to replacement cases already opened or accepted for those dates is M11's (NEW-M03-3).**
4.4.7 **Effect.** `IsCookAvailable` is false on each Booked Leave date. M03 publishes `CookLeaveBooked` after booking. Leave on dates with reserved slots is **allowed**, not refused; the consequence is replacement cases (DEC-054, M11). **Assumes** DEC-054, pending client validation.
4.4.8 **Warning to the Cook (M03-P9).** Before confirming, the Cook app may show the number of customers affected on those dates, read by the front end from M05; the backend of M03 does not call M05. If M03-P9 is not approved the warning is not shown.
4.4.9 No maximum length or frequency of Leave is specified (NEW-M03-4). Festival-day clustering is not handled (G-20).

### 4.5 Same-day report ("cannot cook today") ([BKL] C-07, FR-14, DEC-008)
4.5.1 A Cook reports they cannot cook on the **current business date**, with a reason category (same list as 4.4.1) and an optional localized note.
4.5.2 Allowed only if today is a working day per `CalendarService` (otherwise there is nothing to cook; refused with a localized message) and the Cook is Active. At most one report per (Cook, date); a repeat returns the existing report (idempotent, `Idempotency`).
4.5.3 **No notice rule applies.** The report cannot be withdrawn by the Cook (M03-P2). Ops may cancel it with a reason (after contacting M11's case owner).
4.5.4 A latest **time of day** for same-day reports (for example so replacement is still feasible) is **not specified** (NEW-M03-7, G-29); reports are accepted for the whole business date. Reports made after the day's pickup window are recorded as made and published; M11 decides what it can still do.
4.5.5 After the report: `IsCookAvailable(today)` is false; `CookUnavailable` is published; the Cook app shows "reported, Ops and customers are being handled" (wording to be translated); M11 opens cases (**assumes** DEC-040, pending client validation).

### 4.6 Availability query and the trigger for replacement (BR-06, architecture P8, 9.3)
4.6.1 `IsCookAvailable(cook, date)` is **true** when all hold: the Cook is Active on that date (status history as of that date, including a Paused or Deactivated effective period); no Booked Leave covers the date; no Same-day report exists for the date; the date is a working day (via `CalendarService`). Otherwise false, with a **reason code** from the single list (M03-P17): `NotActive` (Draft, Submitted or Rejected, or not yet activated on that date), `Paused`, `Deactivated`, `LeaveBooked`, `SameDayUnavailable`, `NotWorkingDay`. When several apply, the primary `reason` is the first in this precedence: `NotWorkingDay`, `Deactivated`, `Paused`, `NotActive`, `LeaveBooked`, `SameDayUnavailable`; the result also lists every cause in `reasons`. M11 (and M05) use these exact codes.
4.6.2 `GetUnavailableDates(cook, from, to)` returns the same information for a range (used by M05 for a whole period, to avoid one call per date): one entry per date in the range that is unavailable, with `date`, `reason` and `reasons`. Non-working dates are included with `NotWorkingDay` only when the caller asks (`includeNonWorking`, default false).
4.6.3 **Events never change state** (DEC-050). M11 reacts to `CookLeaveBooked`, `CookUnavailable` and `CookStatusChanged` and then calls M05 and, if it needs, `IsCookAvailable`. M03 does not call M11, and has no knowledge of replacement cases.
4.6.4 [BKL] C-07 says leave "Triggers reassignment". Reassignment (the search, offer and acceptance) is M11 ([BKL] O-04, O-06). M03's duty ends at the event.

### 4.7 Documents ([BKL] I-04, G-18, INT-05)
**Provisional** on the document list (G-18, Q18).

4.7.1 Required types are the rule `cook.required_document_types` (owner M03; structured table: type code, English and Hindi label, mandatory yes or no, expiry-tracked yes or no; `launchCritical` yes; value **Pending**, G-18). The list is configuration, never code (G-18). Ops adds a type through the Rules screen without a release. A type removed in a later version leaves existing documents on file.
4.7.2 **Records** as M02 (4.10.4): one record per upload with type code, file reference (area `documents`), uploader (Cook or Ops on behalf), upload time, status, verifier and time, expiry date (set by Ops at verification when tracked), supersedes link. No record is deleted.
4.7.3 **Verification.** Ops opens each document (4.7.5), marks it Verified (entering an expiry date if tracked) or Rejected (reason, shown to the Cook). A Rejected type blocks submission or approval until a new document is uploaded.
4.7.4 **Expiry.** A daily job `cook.document_expiry_check` registered with `Jobs` (schedule time a technical setting, **Pending**) publishes `CookDocumentExpired` once per document whose expiry date has passed. **No automatic status change**; Ops decides whether to pause the Cook. Idempotent per (job, business date, document).
4.7.5 **Access.** Documents are in the strictly private `documents` area; only Ops may request a signed URL; **each issuance is audited** (category `identity`). Cooks may see the status and reason, not other Cooks' documents. Retention and deletion on request are open (G-27).
4.7.6 Upload checks (allowed types, maximum size) are the M01 storage settings (technical, M01-P8). The Cook app compresses photos on the device before upload (NFR-06).

### 4.8 Payout details (INT-06 data capture, M03-P5)
**Assumes** payout details are verified before the first payout (architecture 10) and that payout rails belong to M09, pending client validation. **Provisional** (X-M03-1, NEW-M03-1).

4.8.1 The onboarding screen collects the payout destination (bank account number, IFSC and account-holder name, or a UPI ID) and passes it immediately to M09 through `SetPayeeDetails(cookUser, details, key)`, where `key` is an idempotency key generated by the Cook app per save (M01 `Idempotency`). **M03 does not store the values**; M03 stores only that the step is done, by calling `GetPayeeStatus(cookUser)` when it needs to show it. The status values and the field-validation errors are **M09's** (expected: NotProvided, Provided, Verified, Failed; M09's enumeration is authoritative and M03 displays it as returned). **FDE-Default, DEC-060 (X-14 ruled): assumes this, pending client validation**: the edge M03 to M09 exists only if the FDE approves M03-P5.
4.8.2 M09 encrypts the values at rest and shows them only to Finance (architecture 8.3). M03 never returns the values to any caller, including the Cook after saving (shown masked).
4.8.3 Payout details are **not** a precondition of approval (M03-P4). M09 blocks the first payout until they are present and verified. Whether approval should require them is NEW-M03-5.
4.8.4 Changes to payout details after approval are made through the same screen, passed to M09, audited by M09, and reported to Ops as an Ops-queue item by M09's event (M09's spec decides; flagged because a payout-destination change is a fraud vector).

### 4.9 Cook app shell ([BKL] C-01, NFR-06)
4.9.1 A separate build (M02-P14, T3) of a mobile-first, responsive web app. A person with a Cook role assignment signs in through the shared M02 login. The shell is installable as a home-screen web app (BKL C-01 says PWA); **it does not need to work offline** (DEC-002 gives offline-first to the Rider only).
4.9.2 **Home** shows: today's state (Active, or the reason if not), a single large **"I cannot cook today"** control, and large entries for: Today (M05 prep summary), Menu (M04), Capacity (M05), Price (M04), Leave (M03), Earnings (M09), Profile and documents (M03). Other modules register their entries declaratively; the shell does not import them (DEC-050).
4.9.3 **Reachability (M03-P10):** "I cannot cook today" is reachable from Home in at most **two taps including confirmation**.
4.9.4 Large touch targets, minimal text, Devanagari fonts, English and Hindi switch always one tap away (A-05, NFR-06, NFR-07). Language is the Account locale (M02).
4.9.5 Low-data: photos compressed on device; images lazy; no autoplay media. No numeric payload target is specified (none exists).
4.9.6 A Cook with status Pending sees only onboarding (4.2); Paused or Deactivated sees status, Ops contact and read-only items (4.3.7).
4.9.7 Role switch to the customer app for a person who also has the Customer role is one entry in the profile menu (M02 4.3.3).

### 4.10 Internationalisation (NFR-07)
**Assumes** English and Hindi at launch, extensible, pending client validation (DEC-006).
4.10.1 All system text (screens, errors, status names, reason categories, document type labels, notification-related fixed text) is in the translation resources (M01 4.7). A key without Hindi fails the build (M01-P7). Document type labels are rule data with both languages required.
4.10.2 **Cook-authored text** (kitchen name, description, pickup note, notes) is data. It is stored as a localized value (M03-P6) and displayed in the viewer's locale with fallback to whichever language exists. G-34 (which language the Cook should write in; machine translation) is **not** decided.

### 4.11 Audit and data protection (NFR-03, NFR-04)
4.11.1 Audited through `AuditService` in the same transaction as the change: status changes and decisions (`cook-status`), Leave booked, cancelled and overridden (`cook-status`), Same-day reports and cancellations (`cook-status`), document upload, verification and every signed-URL issuance (`identity`), Kitchen address change decisions (`cook-status`), Ops on-behalf actions with the Ops actor.
4.11.2 No full payout details, OTP or token ever appears in audit or logs. Phone numbers are masked in audit text.
4.11.3 Data classification (architecture 8.3): kitchen address and documents are identity and document class; payout details are payment class (M09).

### 4.12 Rule keys owned by M03
Keys are provisional names. Values per M01 4.1.9; both are additions to the catalogue.
| Key (provisional) | Type | Initial value | Value status | Source |
|---|---|---|---|---|
| `leave.min_notice_days` | count (working days; 0 = no minimum) | none | Pending (`launchCritical`) | DEC-054, G-28. **Owner M03**; M05 reads it (4.4.3) |
| `cook.required_document_types` | table | none | Pending (`launchCritical`) | DEC-007, G-18 |

Reason categories for Leave and Same-day reports are code constants, not rules (technical lists with translated labels), **Proposed (M03-P2)**.

## 5. Workflows

### 5.1 Ops starts onboarding; Cook completes and submits (happy path)
1. Ops invites the Cook's phone through the Invitations screen (M02 `InviteUser`, role Cook); the person signs in to the cook app (M02 5.2). M03 creates the Cook record (Draft) at first open.
2. The Cook enters kitchen profile, picks food types and allergens handled, uploads documents, enters payout details (passed to M09).
3. The Cook submits. Status Submitted; `CookSubmittedForApproval` published.

**Exceptions:**
| Case | Result |
|---|---|
| Profile incomplete or a mandatory type has no document | Submit refused; the list of what is missing is shown in the Cook's language |
| Document rule NotSet | Submit refused with a message; Ops sees the launch-readiness item |
| Geocode of Kitchen address fails | Saved Unresolved; Ops sets a pin before approval |
| A Cook is invited but never opens the app | No Cook record; Ops sees the Invitation in M02 |
| Payout details rejected by M09 validation | Cook sees the field message; the step shows not done |

### 5.2 Ops reviews a submission
1. Ops opens the approvals queue (Submitted Cooks), opens the profile and documents (each document view audited).
2. Ops marks documents Verified or Rejected.
3. Ops chooses Approve, Return for changes or Reject with a reason (4.2.3).
4. Approve is one transaction with the M02 role status change, audit and events.

**Exceptions:** a mandatory type not Verified or expired: Approve refused with the list; Ops approving their own Account: refused (M03-P16); M02 call fails: the whole transaction rolls back; two Ops decide at once: one wins, the other sees a stale-state message.

### 5.3 Ops pauses, deactivates, resumes
Ops chooses a Cook, an action, an effective date (today or later), an optional end date for Pause, and a reason. One transaction: status history row, M02 role status, audit, `CookStatusChanged` (with period). M11 handles reserved dates; M04 stops listing from the effective date. **Exceptions:** effective date in the past: refused; Cook already in that status: refused; resume of a Deactivated Cook: refused (4.3.1).

### 5.4 Cook books Leave
1. The Cook chooses dates and reason in the Cook app.
2. System checks: dates after today, at least one working day, no overlap, notice rule (4.4.3).
3. The app may show "N customers will be affected" (M03-P9) and asks to confirm.
4. One transaction: Leave saved with the rule version ID, audit, `CookLeaveBooked`.

**Exceptions:** notice too short: refused with the minimum required and a message to contact Ops; rule NotSet: refused (4.4.3); overlap: refused showing the existing Leave; Cook not Active: refused.

### 5.5 Cook reports "cannot cook today"
Cook taps the large control, picks a reason, confirms. System checks Active and working day, writes the report (idempotent), audit, `CookUnavailable`. M11 starts its flow. **Exceptions:** not a working day: refused; already reported: existing report returned; network failure: the app retries with the same idempotency key.

### 5.6 Leave cancelled or ended early
Cook cancels a future Leave, or ends a started Leave from tomorrow; Ops may cancel remaining days. One transaction: Leave status, audit, `CookLeaveCancelled`. M11 and M05 react by their own rules (NEW-M03-3).

### 5.7 Ops books on a Cook's behalf
Ops selects the Cook, enters dates or "today", reason (mandatory), chooses Leave or Same-day report. The notice rule is bypassed and marked. Audit names the Ops actor. Events as for the Cook's own action.

### 5.8 Kitchen address change after approval
The Cook edits the address; a change request is created and the old address stays in force. Ops sees the request, may geocode or set a pin, and Approves or Rejects with a reason; on Approve the address changes in one transaction with audit. M04's distance and M05's pickup address change from that moment. **Exception:** a request pending while Ops pauses the Cook stays pending.

### 5.9 Document verification and expiry
Cook or Ops uploads; Ops verifies or rejects; the expiry job publishes `CookDocumentExpired` for any past-expiry document; Ops decides action. A new upload supersedes the old.

### 5.10 A module reads availability
M05 or M11 calls `IsCookAvailable` or `GetUnavailableDates`. M04 and M11 call `ListActiveCooks`. M05 calls `GetCook` (full) for the order.

## 6. Data entities and key constraints

### 6.1 Entities owned by M03
Conceptual, not table definitions.
| Entity | Key fields | Constraints |
|---|---|---|
| Cook | cook ID (opaque), user ID, status, first activation date, created at | One Cook per user ID; cook ID not derived from personal data |
| KitchenProfile | cook, kitchen name (localized), description (localized), address (lines, locality, pincode), geocode status, lat, lon, pickup note, food type tag IDs, allergen tag IDs, photo references | One current profile per Cook; edits audited |
| KitchenChangeRequest | cook, new address, status (Pending, Approved, Rejected), decided by, reason | One open request per Cook |
| CookStatusHistory | cook, status, effective from, effective to, reason, actor, actor user ID, created at | Insert-only; actor user ID differs from the Cook's user ID on Approve, Reject, Reopen, Activate |
| CookDocument | cook, type code, file reference, uploaded by, status, verified by/at, expiry, supersedes, rejection reason | No delete |
| Leave | cook, first date, last date, reason category, note (localized), status, created by, notice overridden, override reason, rule version ID, created at, cancelled by/at | No two Booked Leaves of one Cook overlap |
| SameDayReport | cook, business date, reason category, note, created by, status (Reported, CancelledByOps), created at | Unique (cook, business date) |
| OnboardingNote | cook, Ops user, text, time | Insert-only |
Payout details are **not** M03 data (M09, M03-P5). Rule keys: section 4.12.

### 6.2 Invariants the database must enforce
1. One Cook per user ID.
2. Non-overlapping Booked Leaves for one Cook.
3. One Same-day report per (Cook, business date).
4. Status history is insert-only, and each history row's actor is not the Cook's own user on approval-type transitions.
5. No physical deletion of documents or status history.
6. At most one open Kitchen change request per Cook.

### 6.3 Events published
Names are Proposed (architecture P6). Payloads carry IDs only.
| Event | When | Main consumers | Note |
|---|---|---|---|
| `CookApproved` | Cook becomes Active for the first time; payload: `cookId`, `userId`, `firstActivationDate` (business date) | M14 (new-cook period), M13, M15 | In module-breakdown section 5. **Payload defined here** (M03-P19) |
| `CookStatusChanged` | Any status change; payload: cook ID, old and new status, effective from, effective to (if any) | M11, M04 (reads), M13, M15 | In module-breakdown. **Payload defined here** (M03-P11) |
| `CookUnavailable` | Same-day report created, or cancelled by Ops; payload: cook ID, report ID, business date | M11, M13, M15 | In module-breakdown. Payload defined here |
| `CookLeaveBooked` | Leave booked; payload: cook ID, leave ID, first date, last date, notice overridden | M11, M13, M15 | In module-breakdown |
| `CookLeaveCancelled` | Leave cancelled or ended early; payload as above plus the cancelled dates | M11, M13, M15 | **New**, Proposed |
| `CookSubmittedForApproval` | Cook submits | M13, M15 | **New**, Proposed |
| `CookDocumentExpired` | Document expiry date passed | M13, M15 | **New**, Proposed |
Events are notifications only; M11 acts by calling M05 and its own interfaces (module-breakdown section 5).

## 7. Interfaces

### 7.1 Provided (called by other modules)
| Interface | Operations | Called by |
|---|---|---|
| `GetCook(cook, shape)` and `GetCooks(cooks[], shape)` | `shape` is Public or Full; fields in 7.1.1 | Public: M04, M11, M15; **Full: M05 only** |
| `GetCookByUser(user)` | Cook ID and status | M02 ownership policy registration, API layer |
| `IsCookAvailable(cook, date)` | `available` with primary `reason` and `reasons` from the single list (M03-P17) | M05, M11 |
| `GetUnavailableDates(cook, from, to)` | list of dates with reason codes | M05, M11 |
| `ListActiveCooks(asOfDate?, filters)` | Cooks Active as of the date (default today; not Paused or Deactivated), public subset | M04, M11, M15 |
| `SetCookStatus(cook, action, effectiveFrom, effectiveTo, reason)` (Ops use case) | Pause, Resume, Deactivate | Ops screen |
| Ops use cases | Approve, ReturnForChanges, Reject, Reopen, VerifyDocument, BookLeaveOnBehalf, CancelLeave, ReviewKitchenChange | Ops screens |
| Cook use cases | `SubmitForApproval`, `BookLeave`, `CancelLeave`, `ReportCannotCookToday`, kitchen edits, document upload | Cook app |

### 7.1.1 Final signatures after the cross-spec audit
Callers outside the list are refused (permission catalogue with module identity, M02-P7). Reads only; no operation here changes state.
| Operation | Parameters | Returns | Errors | Allowed callers |
|---|---|---|---|---|
| `GetCook` | `cook`, `shape` (Public or Full) | **Public:** `cookId`, `status`, `firstActivationDate`, `kitchenName` (localized), `description` (localized), `locality`, `latitude` and `longitude` (for distance only), `foodTypeTagIds[]`, `allergenTagIds[]` (handled, informational), `photos[]`. **Full** adds: `userId`, `pickupAddress` {`lines`, `locality`, `pincode`}, `geocodeStatus`, `pickupLatitude`, `pickupLongitude`, `pickupNote` (localized), `pickupContact` {`name`, `phone`} (read from M02 `GetProfile`), `cookLocale`, `kitchenAddressVersion` (increments on each approved address change) | `UnknownCook`, `NotPermitted` (Full requested by a caller other than M05) | Public: M04, M11, M15. Full: M05 |
| `GetCooks` | `cooks[]`, `shape` | one `GetCook` result or `UnknownCook` per ID | `BatchTooLarge`, `NotPermitted` | as `GetCook` |
| `GetCookByUser` | `user` | `cookId`, `status` | `NoCookRecord` | M02 (ownership policy), API layer |
| `IsCookAvailable` | `cook`, `date` | `available` (bool), `reason` (only if false), `reasons[]` | `UnknownCook` | M05, M11 |
| `GetUnavailableDates` | `cook`, `from`, `to`, optional `includeNonWorking` | list of `{date, reason, reasons[]}` for unavailable dates | `UnknownCook`, `InvalidRange` | M05, M11 |
| `ListActiveCooks` | optional `asOfDate`, optional `filters`, `paging` | page of Public-shape Cooks Active on the date | `InvalidPaging` | M04, M11, M15 |
**Reason codes (single list, M03-P17):** `NotActive`, `Paused`, `Deactivated`, `LeaveBooked`, `SameDayUnavailable`, `NotWorkingDay`. Precedence for the primary `reason`: `NotWorkingDay`, `Deactivated`, `Paused`, `NotActive`, `LeaveBooked`, `SameDayUnavailable`.
**Events (payload changes):** `CookApproved` now carries `cookId`, `userId`, `firstActivationDate`. All other event payloads are unchanged (6.3).
**Calls made by M03 (7.2):** M09 `SetPayeeDetails(cookUser, details, key)` and `GetPayeeStatus(cookUser)`, **FDE-Default, DEC-060 (X-14 ruled): assumes this, pending client validation**.

### 7.2 Called by M03
| Module or port | Operations | Why |
|---|---|---|
| M01 | `ConfigService` (two rule keys), `CalendarService` (`isWorkingDay`, `workingDaysBetween`), `AuditService`, `Clock`, `EventPublisher`, `Idempotency`, `Jobs`, `FileStorage`, `Translations` | Section 4 |
| M02 | `GetProfile`, `InviteUser`, `SetRoleStatus`, `ListDietTags`, `RevokeSessions` (if Ops deactivates and wants an immediate sign-out), auth ports | Identity, vocabulary |
| **M09** | `SetPayeeDetails(cookUser, details, key)`, `GetPayeeStatus(cookUser)` | **FDE-Default, DEC-060 (X-14 ruled): assumes this, pending client validation.** The new edge M03 to M09 is not in module-breakdown 1.1. M09 calls M01 and M02 only, so no cycle |
| Maps port (INT-02) | geocode | Kitchen address (adapter, not a module) |
M03 does **not** call M04, M05, M06, M08, M11, M13, M14 or M15. M03 does not read `skip.cutoff` or any other module's rule.

### 7.3 Screens
Cook app shell and Home; kitchen profile; documents; payout details entry (calls M09); onboarding status; Leave list and booking; "I cannot cook today". Ops (admin app): Cook approvals queue and detail, document verification, status actions, Leave and Same-day management on behalf, Kitchen change review. The rider half of [BKL] M-06 is M02's. All in English and Hindi. Layouts belong to a later plan.

### 7.4 External adapters
Object storage (INT-05) through `FileStorage`; maps geocoder (INT-02, T18) through a port. No SMS or payment adapter here (the payment adapter is M09's).

## 8. Non-functional requirements

Targets are **Proposed**; no number has been given by the client or decided (architecture 12). Sizing basis: **assumes** 50 cooks and 2,000 subscribers, pending client validation (DEC-001): at most about 50 Cook records and a handful of changes a day.

| Attribute | Target (Proposed) | Requirement |
|---|---|---|
| Availability query | `IsCookAvailable` and `GetUnavailableDates` answer from indexed reads in one call (a full period of about 22 working days in one call) | architecture P1, P8 |
| Same-day report | Written and event published in the same transaction; idempotent on retry | NFR-04, DEC-008 |
| Cook usability | "I cannot cook today" within two taps of Home; core Cook tasks without training | NFR-06, A-05 |
| Language | Every M03 screen, error and system text in English and Hindi | NFR-07 |
| Audit | Every status change, leave, override and document access has an entry in the same transaction | NFR-03 |
| Document privacy | `documents` area only by signed URL, Ops only, issuance audited | NFR-04 |
| Low data | Photos compressed on the device before upload; no media autoplay | NFR-06 |
| Constraint | React, NestJS, PostgreSQL, modular monolith; Cook app a responsive web app (**assumes** DEC-002, 003, pending client validation) | NFR-09 |

## 9. Open gaps

| ID | Gap | Effect on this spec |
|---|---|---|
| G-18 | Cook document list | 4.7.1: configurable rule; NotSet blocks submit and approve |
| G-28 | Leave versus reserved slots; minimum notice value | 4.4.3: rule `leave.min_notice_days` Pending; capacity side is M05's (DEC-054) |
| G-20 | Festival days when many cooks are out | Not handled (4.4.9) |
| G-27 | Data protection and retention | 4.7.5, 4.11: document and address retention open |
| G-34 | Language of cook-authored content | 4.10.2: stored localized; neither answer ruled out |
| G-29 | Timeline (latest same-day report time, job times) | 4.5.4, 4.7.4: not specified |
| G-26 | Service area | Kitchen address stored; area check is M04's |
| Q12 | Replacement price-difference policy | M11 |
| **NEW-M03-1** | Payout details owned by M09 with M03 calling M09 (the module list gives them to M03; M09 may not call M03) | M03-P5; **FDE-Default, DEC-060 (X-14 ruled): assumes this, pending client validation**; needs a change to the call table |
| **NEW-M03-2** | What Pause and Deactivate mean for existing subscribers beyond replacement; whether a Deactivated Cook can return | 4.3.1, 4.3.4: replacement only; Deactivated is final |
| **NEW-M03-3** | A Leave cancelled after a replacement was offered or accepted | 4.4.6: M03 only publishes `CookLeaveCancelled`; M11's rule |
| **NEW-M03-4** | Maximum length or frequency of Leave | 4.4.9: none |
| **NEW-M03-5** | Whether payout details must be verified before approval | M03-P4: not required; M09 gates payout |
| **NEW-M03-6** | Shared kitchens, assistants using the Cook's phone or app, two Cooks in one household | DEC-059 assumes own phone; not supported (Q33) |
| **NEW-M03-7** | Latest time of day for a same-day report | 4.5.4: whole business date |
| X-10 | [BKL] estimates low | M03 scope exceeds 17 draft hours; re-estimate after Approval |
| **X-M03-1** | module-breakdown M03 "Owns data: bank/UPI details" versus DEC-050 rule 5 "M09 calls no business module" | M03-P5 |
| **X-M03-2** | module-breakdown 3 (M03 Calls: M02, M01, storage port) omits M09 (M03-P5) and the maps port | Section 7.2 |
| **X-M03-3** | [BKL] I-04 and M-06 each mix identity and cook scope | I-04: sign-in and role M02, rest M03; M-06: cook M03, rider M02 |
| **X-M03-4** | [BKL] C-01 "Cook web app (PWA) shell" versus DEC-002 "responsive web app" (offline-first only for the Rider) | 4.9.1: installable web app, not offline |

## 10. Acceptance criteria

Each is testable. "Fixed clock" means the test supplies `Clock`; calendar tests supply a fixed holiday list. Tests run against a real PostgreSQL.

| ID | Criterion | Covers |
|---|---|---|
| AC-01 | First open of the cook app by a person with a Cook assignment creates one Cook record (Draft); 10 simultaneous opens create one | 4.1.1, 6.2 |
| AC-02 | Submit is refused when the profile is incomplete or a mandatory type has no document, listing what is missing in English and in Hindi; allowed otherwise and publishes `CookSubmittedForApproval` once | 4.1.3, 4.2.2 |
| AC-03 | Approve in one transaction: status Active, activation date, M02 `SetRoleStatus` called with Active, audit entry, `CookApproved` and `CookStatusChanged`. A forced failure of the M02 call or the audit write rolls all of it back | 4.2.3, 4.3.5 |
| AC-04 | Approve is refused when a mandatory type is missing, Submitted, Rejected or expired as of the approval date; allowed with an explicit empty rule list; refused when the rule is NotSet | M03-P4, 4.2.4 |
| AC-05 | An Ops user cannot approve, reject, activate or reopen a Cook whose Account is their own; the database rejects a forged history row | M03-P16, 6.2 |
| AC-06 | Return for changes sets Draft and shows the reason to the Cook; Verified documents stay Verified; Reject sets Rejected and M02 status Deactivated; Reopen returns Draft and M02 status Pending | 4.2.3 |
| AC-07 | Pause with effective date in the past is refused; Pause effective tomorrow leaves `IsCookAvailable(today)` true and `IsCookAvailable(tomorrow)` false with reason Paused; Resume restores it; `CookStatusChanged` carries the period | 4.3.2, 4.6.1 |
| AC-08 | Deactivate is final: a later Resume or Pause on a Deactivated Cook is refused; `ListActiveCooks` excludes Paused and Deactivated Cooks from their effective date | 4.3.1, 7.1 |
| AC-09 | Every status change writes an audit entry with actor, old, new, effective date and reason in the same transaction; the mirror status in M02 matches the table in 4.3.5 after each transition | 4.3.5, 4.3.8 |
| AC-10 | Leave with notice below `leave.min_notice_days` (working days, fixed holiday list across a weekend and a holiday) is refused with the minimum shown; at the minimum it is accepted; value 0 accepts any later date; the Leave stores the rule version ID | 4.4.3, M03-P3 |
| AC-11 | With `leave.min_notice_days` NotSet, a Cook's Leave booking is refused; a Same-day report is still accepted | M03-P3, 4.5 |
| AC-12 | A Leave whose range contains no working day is refused; one overlapping a Booked Leave is refused naming it; a Leave starting today or earlier is refused for the Cook | 4.4.2, 4.4.4 |
| AC-13 | Ops books a Leave for tomorrow when the notice rule would refuse the Cook: accepted, marked "notice overridden" with the Ops actor and reason in the audit entry; without a reason it is refused | 4.4.5 |
| AC-14 | Leave on a date with reserved slots (stubbed M05 data) is accepted; `CookLeaveBooked` is published once; the booking transaction makes no call to any module except M01 and M02 (call-graph test) | 4.4.7, DEC-050 |
| AC-15 | Cancel a not-started Leave: status Cancelled, row kept, `CookLeaveCancelled` published, `IsCookAvailable` true again; ending a started Leave early keeps past days; extending is not possible; Ops can cancel remaining days with a reason | 4.4.6, M03-P14 |
| AC-16 | Same-day report on a working day: `IsCookAvailable(today)` false with reason SameDayUnavailable; `CookUnavailable` published once; a repeat call returns the existing report and publishes nothing new; on a non-working day it is refused | 4.5.1 to 4.5.5 |
| AC-17 | The Cook cannot withdraw a Same-day report; Ops can cancel it with a reason, `IsCookAvailable(today)` returns true and `CookUnavailable` carries the cancellation | 4.5.3 |
| AC-18 | `IsCookAvailable` returns false with the right code from the single list for each of: Draft (`NotActive`), Paused (`Paused`), Deactivated (`Deactivated`), Booked Leave (`LeaveBooked`), Same-day report (`SameDayUnavailable`), holiday and Saturday (`NotWorkingDay`); the retired names OnLeave, SameDayReport, StatusPaused, StatusDeactivated are never returned; a date with Leave and a Same-day report returns primary `LeaveBooked` with both in `reasons`; `GetUnavailableDates` over a 22-working-day period agrees with 22 single calls | 4.6.1, 4.6.2, M03-P17 |
| AC-19 | A static check finds no call from M03 to M04, M05, M06, M08, M11, M13, M14 or M15, and no module reading the system clock; the only module calls are M01, M02, M09 | 7.2, DEC-050 |
| AC-20 | Documents: upload goes to the `documents` area; unsigned access fails; a signed URL is issued only to Ops and each issuance writes an audit entry; a Cook request for another Cook's document is refused; a new upload supersedes and the old row remains; an Ops upload on behalf is recorded as such | 4.7.2, 4.7.5 |
| AC-21 | The expiry job publishes `CookDocumentExpired` once per expired document; running the same business date again publishes nothing; no Cook status changes automatically | 4.7.4 |
| AC-22 | Payout details entered in onboarding reach M09 (stub) and are not found in any M03 table, log or audit entry (sentinel test); after saving the Cook sees them masked; `GetPayeeStatus` is displayed to Ops | 4.8, M03-P5 |
| AC-23 | Approval succeeds without payout details provided (M03-P4); the screen shows the status from `GetPayeeStatus` | 4.8.3 |
| AC-24 | Kitchen address change after approval creates a request, the old address stays in force until Ops approves, and the new address (geocoded or pinned) takes effect at approval in one transaction with audit | 5.8, M03-P13 |
| AC-25 | `GetCook` Public contains no address line, pickup note, pickup contact or `userId`; Full contains pickup address, coordinates, note, contact name and phone, `cookLocale` and `kitchenAddressVersion`, and is refused (`NotPermitted`) to every caller except M05; a customer-facing endpoint never returns the Full shape; an approved address change increments `kitchenAddressVersion` | M03-P7, M03-P12, 7.1.1 |
| AC-26 | Cook-authored text saved in English only shows in English to a Hindi user (fallback); saved in both shows each in the user's locale; system texts and reason categories render in both languages | 4.10, M03-P6 |
| AC-27 | Cook app Home: the "I cannot cook today" control is reachable in at most two taps including confirmation (UI test); other modules' entries appear through declarative registration without M03 importing them; a Pending Cook sees only onboarding; a Paused Cook sees status and read-only items | 4.9 |
| AC-28 | A person holding Cook and Customer roles signs in once and reaches the cook app and, via role switch, the customer app; M03 returns no Customer data | 4.2.8, DEC-059 |
| AC-29 | Rule keys `leave.min_notice_days` and `cook.required_document_types` appear in the launch-readiness report while NotSet; setting them through the Rules screen with a future effective date changes behaviour from that date only | 4.12, M01 5.10 |
| AC-30 | Concurrency: two Ops decisions on one Submitted Cook yield one decision and one set of events; two simultaneous Same-day reports yield one | 4.2.3, 6.2 |
| AC-31 | A scan of logs and audit entries with seeded sentinel values (fake bank number, OTP, token) finds none | 4.11.2, M01 AC-27 |
| AC-32 | `SetPayeeDetails` is called with `(cookUser, details, key)`; retrying the same key does not create a second call effect (M09 stub records one); `GetPayeeStatus(cookUser)` is the only source of the displayed status; if DEC-060 is later reversed the build removes both calls and AC-22, AC-23 move to M09 | 4.8.1, M03-P5 |
| AC-33 | `GetCooks` for 50 IDs returns 50 results in one call (including `UnknownCook` for a missing one); `ListActiveCooks(asOfDate)` with a Pause effective tomorrow includes the Cook for today and excludes it for tomorrow | 7.1.1, M03-P18 |
| AC-34 | `leave.min_notice_days` can be set only through M03's rule ownership; a stub M05 reads it read-only through `ConfigService` and gets the same value and version as M03 used; M03 reads no rule owned by another module | 4.4.3, 4.12 |
| AC-35 | `CookApproved` carries `cookId`, `userId`, `firstActivationDate` and is published once, on first activation only; a later Resume does not republish it | 6.3, M03-P19 |

## 11. Traceability

| Source or requirement | Spec section | Acceptance |
|---|---|---|
| FR-14, DEC-008, [BKL] C-07 | 4.4, 4.5, 4.6 | AC-10..18 |
| DEC-054 (notice, replacement trigger) | 4.4.3, 4.4.7 | AC-10, 11, 14 |
| FR-32 (cook), DEC-010, [BKL] M-06 (cook) | 4.2, 4.3 | AC-03..09 |
| OR-05 (cook), DEC-007, [BKL] I-04 (cook), G-18 | 4.1, 4.2, 4.7 | AC-02, 04, 20, 21 |
| INT-06, INT-05 | 4.7, 4.8 | AC-20, 22 |
| NFR-06, [BKL] C-01 | 4.9 | AC-27 |
| NFR-07 | 4.10 | AC-26 |
| NFR-03, NFR-04 | 4.11 | AC-09, 31 |
| BR-06 (trigger), architecture P8 | 4.6 | AC-14, 18 |
| BR-14 (new-cook input) | 4.2.7, 6.3 | AC-03 |
| DEC-050 | 7.2 | AC-14, 19 |
| DEC-059 | 4.2.8 | AC-28 |
| Audit item 1, X-14 (payee calls) | 4.8.1, 7.2, M03-P5 | AC-22, 23, 32 |
| Audit item 5 (`GetCook` full shape for M05) | 7.1.1, M03-P12 | AC-25, 33 |
| Audit item 13 (reason codes) | 4.6.1, 7.1.1, M03-P17 | AC-18 |
| Audit item 24 (`leave.min_notice_days` owner) | 4.4.3, 4.12 | AC-34 |
| BR-14 new-cook input (item 11) | 6.3, M03-P19 | AC-35 |

## 12. Approval

### 12.1 Changes to other documents proposed by this spec (apply only after approval)
| # | Document | Change |
|---|---|---|
| C-1 | module-breakdown 1.1 and section 3 (M03, M09) | M03 calls M09 (`SetPayeeDetails`, `GetPayeeStatus`) and the maps port; M09 provides them. M03 no longer "owns" bank or UPI details |
| C-2 | module-breakdown section 5 | Add `CookLeaveCancelled`, `CookSubmittedForApproval`, `CookDocumentExpired`; define payloads of `CookStatusChanged`, `CookUnavailable` |
| C-3 | module-breakdown 2.1, 2.2 | I-04 and M-06 split (X-M03-3). Rider document verification moves to M02 (X-M02-2) |
| C-4 | M01 spec 4.1.9 | Add `cook.required_document_types` (owner M03); `leave.min_notice_days` owner M03 with unit working days |
| C-5 | glossary | Add Leave, Same-day report, Unavailability, Kitchen |

### 12.2 Registers (to be entered by the FDE; this spec does not edit them)
New gaps NEW-M03-1..7; conflicts X-M03-1..4. New client questions: **Q-M03-1** When must a cook's payout details be on file: before approval or before the first payout? **Q-M03-2** If Ops pauses or deactivates a cook, what should happen to that cook's existing customers beyond finding a replacement; can a deactivated cook return? **Q-M03-3** Is there a limit on how many days of leave a cook may take, and a latest time of day to report "cannot cook today"? **Q-M03-4** Can a cook change the kitchen address, share a kitchen with another cook, or have an assistant use the app? **Q-M03-5** What should happen if a cook cancels leave after a replacement was already offered or accepted?
New risks: **R-M03-1** Cook payout-destination change after approval is a fraud vector; mitigation: Ops-queue item from M09 and masked display (4.8.4). **R-M03-2** An Ops user who is also a cook (M02-P3) could influence their own approval; mitigation: self-approval ban (M03-P16).

| Item | State |
|---|---|
| FDE review | **Pending. Stop here for review** |
| M03-P1..P19 | Proposed; to be approved, changed or rejected by the FDE. M03-P5 is ruled (DEC-060, FDE-Default) and M03-P9 still needs an explicit FDE ruling because it touches DEC-050 |
| New events | Proposed; add to module-breakdown on approval |
| Client validation | Not started. Every flagged item above is unvalidated |
| After approval | Update `docs/05-traceability/matrix.md`; record decisions; apply 12.1; then M04 |

### 12.3 Changes after cross-spec audit (2026-12-17)
Source: `_cross-spec-audit.md` items 1, 5, 11 (new-cook input), 13, 24. Only this spec was edited here; callers align to 7.1.1.
| Audit item | Change in M03 | Status |
|---|---|---|
| 1 (X-14) | Calls to M09 kept and made exact: `SetPayeeDetails(cookUser, details, key)`, `GetPayeeStatus(cookUser)` (4.8.1, 7.2); M09's spec provides exactly these | **FDE-Default, DEC-060 (X-14 ruled): assumes this, pending client validation**; the edge M03 to M09 is recorded in module-breakdown 1.1 |
| 5 | `GetCook(cook, shape)` Full shape defined with pickup address, coordinates, note, pickup contact, `cookLocale`, `kitchenAddressVersion`; Full is for M05 only (M05 calls it); `GetCooks` batch added (M03-P12, M03-P18; 7.1.1; AC-25, AC-33) | Proposed |
| 11 | `CookApproved` payload defined (`cookId`, `userId`, `firstActivationDate`) so M14 computes "new cook"; M03 defines no new-cook flag (M03-P19; AC-35) | Proposed |
| 13 | One reason-code list: `NotActive`, `Paused`, `Deactivated`, `LeaveBooked`, `SameDayUnavailable`, `NotWorkingDay`, with fixed precedence; M11 and M05 align to it (M03-P17; 4.6.1; AC-18) | Proposed |
| 24 | `leave.min_notice_days` owned by M03 (unit working days, 0 = no minimum); M05 consumes it read-only (4.4.3, 4.12; AC-34) | Ownership stated |
| 30 (supporting) | `ListActiveCooks(asOfDate?, filters, paging)` so M04 `SearchCooks(forDate)` and M11 see status as of the date | Proposed (M03-P18) |

Rule keys owned by M03: `leave.min_notice_days` (count, working days) and `cook.required_document_types` (table), both Pending and `launchCritical`; unchanged except the ownership note. New proposals M03-P17..P19 are to be entered in the registers by the FDE.
