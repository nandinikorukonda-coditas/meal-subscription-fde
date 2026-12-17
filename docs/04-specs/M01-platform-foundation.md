# Module Spec: M01 Platform Foundation & Rules Config

Status: **Draft** (written 2026-12-17, awaiting FDE review). Not Approved. Not client-validated. No application code may be written from this spec until it is Approved (CLAUDE.md rule 4).
Depends on: none. M01 calls no other module (DEC-050). Every other module calls M01.
Roles: Ops (edits rules and the holiday calendar; reads audit), Finance (reads audit, money category; edits money rules only if Q20 says so), engineers (pipeline, monitoring). All other roles use M01 only indirectly.
Sources: [CALL], [REF], [BKL] F-01..F-08, I-06, M-07. Registers in `docs/02-registers/`. Parent documents: `module-breakdown.md` section 3 (M01), `architecture.md` (P5, P6, P9, 4.2, 6), `technology-stack.md`.

## 0. How to read this spec

### 0.1 Flagging convention
Every User-Decision or FDE-Default this spec relies on is written "**assumes X, pending client validation (DEC-nnn)**". Nothing in the decision log is client-validated.

### 0.2 Status labels used inside this spec
| Label | Meaning here |
|---|---|
| (DEC-nnn) with the flag | Taken from the decision log, status as shown in section 3 |
| **Proposed (M01-Pn)** | A design choice made in this spec that no source or decision states. It is **not** a decision. It becomes one only when the FDE approves this spec, and the approval should then be recorded in the decision log. Listed together in section 3.2 |
| Pending | Needs a client or FDE answer. Behaviour is made configurable or provisional |

### 0.3 What this spec does not contain
No code, no table definitions, no API contracts, no screen layouts, no provider or product names. Technology is only named where `technology-stack.md` already proposes it, and then as Proposed.

## 1. Purpose and responsibility

M01 is the shared base that every other module stands on. It does five things:

1. **Rules configuration.** Business rules (cutoff, commission %, trial length, compensation tiers and so on) are typed, versioned, effective-dated, audited runtime configuration that Ops edits without a release (NFR-10).
2. **Working-day calendar and clock.** One definition of "now", "business date" and "working day" (Mon-Fri minus public holidays), with an admin-maintained holiday list (BR-16).
3. **Cross-cutting services.** Audit log, domain-event outbox, idempotency helper, job runner with run history, file-storage port, translation framework (English and Hindi), and the authentication and permission hooks that M02 fills in.
4. **Delivery platform.** Repository, three environments, secrets, CI/CD, migration framework, module-boundary checks, monitoring and error tracking.
5. **Schema conventions** that every module follows (section 6.4).

**In scope:** everything above, including the Ops screens for rules, holiday calendar and audit viewing (rule screens are owned here and hosted in the admin app, ownership rule O9).

**Not here:**
- The **values** of rules (each is Pending or FDE-Default and belongs to the owning module's spec).
- Money (M09). Roles, users and sessions (M02). Cook, menu, orders and every other module's tables.
- The admin app shell, navigation and dashboards (M15, ownership rule O9); see G-38 for the S1 sequencing problem.
- Notification delivery and Ops alert generation (M13). M01 only publishes events.
- Feature flags. architecture 5.2 lists them under M01 but no requirement, decision or backlog task asks for them. Not specified; add when a requirement appears.

## 2. Requirements covered

| ID | Requirement | Source | Status | How M01 covers it |
|---|---|---|---|---|
| NFR-10 | Rules are runtime configuration: versioned, effective-dated, audited, Ops-editable without a release | [BKL] F-06, M-07 | FDE-Default | Section 4.1, workflow 5.1 |
| BR-16 | Delivery days Mon-Fri minus public holidays | DEC-018 | User-Decision | Section 4.2, workflow 5.4 |
| NFR-03 | Audit log for money, orders, overrides (and rules) | [REF] 7.1; [BKL] F-07 | Proposed | Section 4.3 |
| NFR-07 | English + Hindi, extensible | [BKL] I-06; DEC-006 | User-Decision | Section 4.7 |
| NFR-08 | CI/CD, 3 environments, monitoring | [BKL] F-02, F-03, F-08 | Proposed | Section 4.8, 4.9 |
| NFR-09 | React + NestJS + PostgreSQL; web apps + rider PWA | DEC-002, 003 | User-Decision | Section 8 (constraint) |
| NFR-05 | Scale 50 cooks / 2,000 subscribers; morning peak | CALL 00:04:33; DEC-001 | User-Decision | Sizing basis for section 8 |
| NFR-04 | Protect personal and payment data | [REF] 7.1 | Proposed | Baseline only: audit redaction, secrets, log hygiene, storage areas (shared with M02) |
| INT-05 | Object storage for photos and documents | architecture 10 | Proposed | The storage **port** only (section 4.6); consumers are M03, M08, M12 |
| NFR-01, FIN-10 (supporting) | Idempotent sync (rider); duplicate payment handling | DEC-032, DEC-036 | FDE-Default | The idempotency **helper** (section 4.5); the rules for using it belong to M08 and M09 |
| NFR-06 (supporting) | Cook app simple, mobile-first | A-05 | Assumption | M01 provides the shared translation and API conventions only |
| OR-04, FR-16 (supporting) | Daily cycle | [REF] 9.5 | Proposed | The job runner (section 4.5) hosts M05's daily job |

Project success criterion S9 ("the cutoff can be changed by Ops without a release", `project-specification.md` section 13) is covered by acceptance criterion AC-23.

## 3. Decisions relied on

### 3.1 Decision-log items
| DEC | Decision (short) | Status | Flag | Used in |
|---|---|---|---|---|
| DEC-001 | 50 cooks, 2,000 subscribers | User-Decision | **assumes** this scale, pending client validation | Sizing, section 8 |
| DEC-002 | Customer, Cook, Admin web apps; Rider PWA, offline-first | User-Decision | **assumes** this, pending client validation | Translation package shared by four apps; idempotency helper for offline sync |
| DEC-003 | React + NestJS + PostgreSQL, modular monolith | User-Decision | **assumes** this, pending client validation | Section 4.8 boundary checks; section 8 |
| DEC-005 | Roles Customer, Cook, Rider, Ops, Finance | User-Decision | **assumes** these roles, pending client validation | Editor roles, audit read access, permission hooks |
| DEC-006 | English + Hindi at launch, extensible | User-Decision | **assumes** both languages, pending client validation | Section 4.7 |
| DEC-018 | Working days Mon-Fri minus public holidays, admin holiday calendar | User-Decision | **assumes** this, pending client validation | Section 4.2 |
| DEC-032 | Offline sync: client-generated IDs, idempotent | FDE-Default | **assumes** this, pending client validation | Idempotency helper design |
| DEC-036 | Duplicate payments: idempotency keys | FDE-Default | **assumes** this, pending client validation | Idempotency helper design |
| DEC-047 | Rules as versioned, effective-dated, audited runtime configuration edited by Ops without a release | FDE-Default | **assumes** this, pending client validation | Whole of section 4.1 |
| DEC-050 | Dependency rules; graph acyclic; events never create a dependency | User-Decision | **assumes** these rules, pending client validation | M01 calls nothing; boundary check (4.8); ports (4.4) |

### 3.2 Decisions made inside this spec (Proposed, for the FDE to approve or change)
These have no source. They keep this spec complete. None is in the decision log.

| ID | Proposal | Reason |
|---|---|---|
| M01-P1 | A rule version's `effective_from` must be a business date **later than today** (IST). Today and the past are refused. The only exception is the initial version loaded by the seed migration | Makes "money rules cannot be edited retroactively" (architecture P5) structural, not a convention. Cost: no same-day emergency change. A decision made today under the old value can never be changed by a later edit |
| M01-P2 | The working weekdays are themselves a rule (`calendar.working_weekdays`, initial Mon-Fri), not hard-coded | Answers Q22 (Saturdays) without a release; consistent with DEC-018 and DEC-047 |
| M01-P3 | A rule with no version covering the requested date is an error ("NotSet"), never a silent default. Callers must refuse the action | A wrong default cutoff or commission would be a silent money error. Most values are Pending (section 4.1.5) |
| M01-P4 | Holidays can be added or removed only for dates **later than today**, and the calendar carries a "covered through" date set by Ops | Past calendar answers must never change (decisions already used them). Covered-through addresses R-14. Short-notice holidays are G-37 |
| M01-P5 | M01 includes a job runner with run history (G-39); database-backed queue Proposed (T11) | architecture P4 needs it; no module owns it |
| M01-P6 | M01 defines **ports** for authentication and permission checks that M02 implements | M01 may not call M02 (DEC-050), yet the API skeleton needs role checks ([BKL] F-05) |
| M01-P7 | A new translation key without a Hindi value fails the build | NFR-07 requires both languages for all user-visible text. Cost: translation must keep pace with development |
| M01-P8 | Business rules are Ops-editable. Technical settings (signed-URL lifetime, upload limits, retry counts, log level) are deployment configuration, not rules | Keeps the Ops screen limited to business meaning |
| M01-P9 | Schema conventions in section 6.4 (money in integer paise, timestamps in UTC plus business date, no physical delete of audit, ledger or rule data) | Consequences of architecture P2, C7 and invariants 8.2 |
| M01-P10 | [BKL] F-04 is limited to conventions, migration framework and M01's own tables (X-13) | Architecture 4.2 rule 1: each module owns its tables |

**On approval,** the FDE should record M01-P1..P10 as decisions, together with the Proposed technology items this spec needs settled: T6 (REST with OpenAPI contract), T8 (one shared validation schema library), T11 (database-backed job queue), T20 (hosted CI, three environments). They are named "Decide before: M01 spec" in `technology-stack.md` section 2.

## 4. Business rules

### 4.1 Rules configuration (NFR-10)
**Assumes** rules are versioned, effective-dated, audited runtime configuration edited by Ops without a release, pending client validation (DEC-047).

**4.1.1 Rule definition (set by developers, in code).** Each rule key has a definition: key, owning module, value type, validation (range, allowed values, cross-field checks), unit, editor roles, `moneyAffecting` flag, `launchCritical` flag, and an English and Hindi label and description. Ops cannot create a new key; that needs a release. Value types: integer, count, percentage (stored in basis points, no floating point), money (integer paise), duration, time of day (IST), weekday set, enumeration, and structured tables (for example compensation tiers). The meaning of each rule is defined by its owning module's spec; M01 only stores and serves it.

**4.1.2 Versions.** A change creates a new **rule version**: value, `effective_from` (business date), reason (mandatory text), created by, created at. Versions are append-only. The value on date D is the non-cancelled version with the greatest `effective_from` not after D. Two non-cancelled versions of one key cannot share an `effective_from`.

**4.1.3 Effective date.** **Proposed (M01-P1):** `effective_from` must be after today's business date. Consequence: an Ops edit never changes what already happened, and a rule that a module read for today stays the same for today.

**4.1.4 Cancel and replace.** A version whose `effective_from` is still in the future may be cancelled (status Cancelled, with reason, audited, row kept). A version that is current or past is never changed. A correction is a new version. "Replace a scheduled version" is cancel plus create in one transaction.

**4.1.5 Not set (M01-P3).** If no version covers the date, `ConfigService` returns NotSet. Callers fail closed: they refuse the action and publish their own failure event; they never substitute a default. Rules with `launchCritical` = yes must have a value before go-live; a **launch-readiness report** lists those that do not. Most values are Pending today (catalogue in 4.1.9).

**4.1.6 Version stamping.** `ConfigService` returns the value together with the version ID. A module that makes a decision depending on a rule (a skip accepted under a cutoff, a commission taken) stores that version ID with the decision (architecture P5), so "why was I charged" can be answered later.

**4.1.7 Who may edit.** The definition lists editor roles. **Assumes** Ops may edit every rule, no approval step, pending client validation (DEC-047, G-16, Q20). Whether Finance should edit money rules, and whether a second person must approve, is open; the version record is designed so an approval status can be added later without changing existing versions. Roles are those of DEC-005; the check goes through the permission port (4.4).

**4.1.8 Validation.** Type, range and cross-field checks run on save. Example: pause minimum must not exceed pause maximum. An invalid value is rejected with a field-level message in the user's language. Rules in one change set that must be consistent (for example the two pause limits) are saved in one transaction.

**4.1.9 Initial rule catalogue.** Keys known from the decisions today. "Value status" is that of the **initial value**, not of the key. Each owning module's spec adds its own keys and defines their meaning; this table is the starting list and is Proposed. All values below are subject to the rule that nothing is client-validated.

| Key (provisional name) | Owner | Type | Initial value | Value status | Source |
|---|---|---|---|---|---|
| `calendar.working_weekdays` | M01 | weekday set | Mon-Fri | User-Decision (**assumes** DEC-018, pending client validation) | DEC-018, M01-P2 |
| `skip.cutoff` | M07 | working days before + time of day | 1 working day before, 18:00 | FDE-Default (**assumes** DEC-025, pending client validation) | DEC-025, G-07 |
| `redirect.route_freeze_time` | M07/M08 | time of day | none | Pending | DEC-057, G-29 |
| `sickday.max_per_month` | M07 | count | 1 | FDE-Default (**assumes** DEC-026, pending client validation) | DEC-026 |
| `pause.min_working_days`, `pause.max_days` | M07 | count | 1, 30 | FDE-Default (**assumes** DEC-028, pending client validation) | DEC-028 |
| `order.generation_time`, `cook.prep_summary_time`, `pickup.window`, `delivery.deadline` | M05/M08 | time of day / window | none | Pending | DEC-057, G-29, G-26 |
| `route.stop_limit` | M08 | count | none | Pending | DEC-029 |
| `box.overdue_days` | M08 | count | none | Pending | DEC-039, G-10 |
| `payout.commission_percent` | M09 | percentage | none | Pending | DEC-034, BR-10, G-11 |
| `compensation.tiers` | M12 | table | none | Pending | DEC-041, G-12 |
| `replacement.offer_time_limit` | M11 | duration | none | Pending | DEC-040 |
| `trial.length_days` | M14 | count | none | Pending | DEC-043 |
| `referral.reward_amount` | M14 | money | none | Pending | DEC-044 |
| `rating.min_count` | M14 | count | none | Pending | DEC-045 |
| `leave.min_notice_days` | M03/M05 | count | none | Pending | DEC-054, G-28 |
| `renewal.window_working_days` | M06 | count | none | Pending | DEC-056, G-32 |

The holiday calendar (4.2) is data, not a rule version, but follows the same audit and effective-date discipline.

### 4.2 Working-day calendar and clock (BR-16)
**Assumes** working days are Mon-Fri minus public holidays with an admin-maintained holiday calendar, pending client validation (DEC-018).

4.2.1 A **working day** is a date whose weekday is in `calendar.working_weekdays` *on that date* (the rule is read as of the date asked about) and that is not in the holiday list.
4.2.2 A holiday is a date with an English name and an optional Hindi name; one entry per date.
4.2.3 **Proposed (M01-P4):** holidays may be added or removed only for dates after today. Because of this, and 4.1.3, the answer for any past date never changes.
4.2.4 **Proposed (M01-P4):** Ops sets a **covered-through** date (for example 31 December of the year whose list is complete). Queries beyond it still return an answer, flagged "not covered". Callers that fix commitments far ahead (M06 reserving a whole period) can refuse or warn. Reason: R-14.
4.2.5 One calendar for the whole service area (**assumes** A-10, pending client validation; G-26, G-37).
4.2.6 **Clock.** All instants are stored in UTC. The **business date** is the IST calendar date of an instant (A-07). Modules obtain "now" and "today" only from `Clock`, never from the system clock (architecture 4.2 rule 6), so tests can fix time. IST has no daylight saving, so the conversion is a fixed offset; the spec nonetheless requires tests around the IST midnight boundary (AC-02).
4.2.7 Modules never compute working days themselves (ownership rule O13).
4.2.8 Effect of a holiday change on reserved slots, period prices and generated orders is **not defined** here (G-37). M01 publishes the change; it does not touch other modules' data.

### 4.3 Audit log (NFR-03, architecture P9)
4.3.1 Append-only. The application's database role cannot update or delete audit rows.
4.3.2 An entry records: time (UTC) and business date, actor (user ID, or system job name), actor role, action code, entity type and ID, before and after values, reason, correlation ID, and a category (money, rules, orders, identity, cook-status, override).
4.3.3 **An audit entry is written in the same database transaction as the change it describes.** No change without its entry; no entry for a change that rolled back.
4.3.4 Entries never contain OTPs, tokens or full bank or UPI details. `AuditService` redacts by field allow-list before writing (NFR-04, architecture 11).
4.3.5 Who reads: Ops and Finance, with filters (date, actor, category, entity). **Proposed:** Finance sees the money category by default and Ops the others; to be confirmed with the roles in G-16/Q20.
4.3.6 Retention and any tamper-evidence beyond append-only are open (G-27). No source asks for tamper-evidence.
4.3.7 M01 audits its own changes: rule versions, cancellations, holiday changes, covered-through changes. Other modules call `AuditService` for theirs.

### 4.4 API skeleton, permission ports, validation
4.4.1 One API for all four front ends, versioned, with a published contract and one standard error format (machine code, translation key, field errors, correlation ID). REST with an OpenAPI contract is the Proposed choice (T6).
4.4.2 Every request gets a **correlation ID** that appears in logs, audit entries and events.
4.4.3 Validation of every input at the API boundary, with one schema definition shared with the front ends (T8, Proposed).
4.4.4 **Ports (M01-P6).** M01 defines `Authenticator` (resolve the caller from a credential), `PermissionChecker` (role check) and `OwnershipPolicy` (a module registers "who owns this record"). M02 implements the first two (**assumes** phone OTP and roles Customer, Cook, Rider, Ops, Finance, pending client validation, DEC-004, 005). Until M02 exists, tests use a stub. This keeps M01 free of any call to M02 (DEC-050).
4.4.5 Rate limiting is a hook on public endpoints; limits for login are M02's (DEC-004).
4.4.6 Pagination, sorting and filtering follow one convention.

### 4.5 Events, idempotency, jobs
**Events (transactional outbox, architecture P6).**
4.5.1 A module writes its change and an event row in the same transaction. A worker publishes events afterwards. Delivery is **at least once**.
4.5.2 An event carries: ID, type, version, time, producer, entity references, correlation ID. It does not copy another module's data (module-breakdown section 5).
4.5.3 Subscribers are idempotent: the framework records the (event ID, subscriber) pair so a repeat is dropped.
4.5.4 A failed publish is retried with back-off. After a configured number of attempts the event is parked as failed and a **system alert** (to engineers, not Ops) is raised (architecture 14). Parked events can be re-driven.
4.5.5 Events never create a dependency and never cause a state change in another module (DEC-050, module-breakdown section 5). A consumer that needs to change something calls the owner's interface.

**Idempotency helper (DEC-032, DEC-036).**
4.5.6 `run(scope, key, fingerprint, action)`: the first call runs the action and stores the result in the same transaction; a repeat with the same key and same fingerprint returns the stored result without running again; the same key with a different fingerprint is an error (conflict); two simultaneous calls with the same key run the action once, and the other waits or is told "in progress".
4.5.7 Keys of money and offline-sync scopes are not purged while the entity exists. Retention of other keys is configurable (G-27).
4.5.8 M01 provides the mechanism. What the key is and what counts as a duplicate is each module's rule: M09 for payments (**assumes** DEC-036), M08 for rider commands (**assumes** DEC-032), pending client validation.

**Job runner (M01-P5, G-39).**
4.5.9 Jobs are registered by name with a schedule in IST or enqueued with a delay. Schedule times of day are rules (architecture P4; values Pending, G-29).
4.5.10 Every run is recorded: job name, business date, trigger (schedule, manual, retry), start, end, status, counts, error summary.
4.5.11 Jobs must be idempotent per (job, business date) and re-runnable after a fix (architecture P4). The runner supplies the business date; it does not decide what the job does.
4.5.12 A failed run publishes `JobRunFailed`; a run that has not started or finished by its expected time publishes `JobRunLate`. M13 turns them into Ops alerts; engineers see them through monitoring. The expected times are per job and come from the owning module.
4.5.13 Run history is readable by Ops (architecture 14: "job run history visible to Ops for the daily cycle").
4.5.14 Only one run of a job per business date is active at a time.

### 4.6 File-storage port (INT-05)
4.6.1 Port, not provider: `put`, `getSignedUrl`, `delete`, `exists`. An in-memory fake is used in tests; the real adapter is chosen later (T12 Proposed: S3-compatible private storage).
4.6.2 Three **areas** with different handling (architecture 8.3): `documents` (cook and rider documents, strictly private, signed access, approval staff only), `evidence` (delivery and complaint photos, private, linked to an order), `media` (menu photos). A caller names the area.
4.6.3 Access is by short-lived signed URL. M01 does not decide who may ask for one: the owning module checks permission through the ports in 4.4 and then asks the port.
4.6.4 Upload checks: allowed content types and maximum size per area (technical settings, M01-P8). A rejected upload returns a localized error.
4.6.5 Retention and deletion on request are open (G-27).

### 4.7 Internationalisation (NFR-07, DEC-006)
**Assumes** English and Hindi at launch, extensible, pending client validation (DEC-006).
4.7.1 All user-visible text (labels, errors, notification templates' fixed parts, rule labels) lives in translation resources, one shared set for all four apps (architecture 4.3), organised by module namespace.
4.7.2 Locale is per user (stored by M02). Fallback is English; a fallback is logged so gaps are visible.
4.7.3 **Proposed (M01-P7):** the build fails if a key used in user-visible code has no Hindi value.
4.7.4 Adding a language means adding a resource set and enabling it. No module changes.
4.7.5 Formatting: money as INR from integer paise with Indian digit grouping; dates and times in IST; locale-aware.
4.7.6 **Out of scope:** the language of **content written by cooks** (dish names, kitchen profile) and of notification content (G-34, Q32). The framework treats user-written content as data, separate from interface strings.

### 4.8 Delivery platform and boundary enforcement (NFR-08, NFR-09, DEC-050)
4.8.1 One repository with workspaces for the backend, the four front ends and shared packages (T2 Proposed).
4.8.2 Three environments (development, staging, production), each with its own database and secrets. No secrets in the repository or in front-end bundles ([BKL] F-02, architecture 11).
4.8.3 CI on every merge: build, lint, unit and integration tests against a **real PostgreSQL** (not a substitute), module-boundary check, secret scan. Passing merges deploy to staging automatically. Production release needs an explicit approval and has a documented rollback ([BKL] F-03, Q-07).
4.8.4 Database migrations are versioned, hand-reviewed SQL applied only by the pipeline.
4.8.5 **Module-boundary check (build failure).** It enforces: a module imports only another module's public interface; no module reads or writes another module's tables; the call graph matches the allowed call table (module-breakdown 1.1) and has no cycle; only M09 writes money; rule values are read only through `ConfigService`; time only through `Clock`. A cycle or an undeclared call fails the build (architecture 4.2 rules 1-7, 5.3; DEC-050).
4.8.6 Hosting provider, region and budget are unknown (G-21, G-27); the pipeline and environment definitions stay provider-neutral until they are decided.

### 4.9 Monitoring and logging (NFR-08, [BKL] F-08)
4.9.1 Error tracking, uptime checks and basic dashboards, in every environment.
4.9.2 Structured logs with the correlation ID. No OTPs, tokens or full bank details in logs (architecture 11).
4.9.3 A failed job, a failing webhook or a parked event is visible to engineers within minutes (architecture 12, Proposed).
4.9.4 Business metrics (orders by state, capacity use, sync lag) are added by the owning modules through a metrics hook.
4.9.5 Alert runbooks are delivery work (OR-06), not software.

## 5. Workflows

### 5.1 Ops changes a rule (happy path)
1. Ops opens the Rules screen: all rules by owning module with current value, next scheduled value, and history.
2. Ops picks a rule, enters a new value, an effective date and a reason.
3. The system validates type, range, cross-field checks and the effective-date rule (4.1.3).
4. In **one transaction**: the new version is saved, an audit entry is written, a `RuleChanged` event is written to the outbox.
5. The screen shows the version as Scheduled. On the effective date the version becomes current by date arithmetic alone; no job is needed.
6. Consumers read the new value for dates on or after the effective date and the old one before.

**Exceptions:**
| Case | Result |
|---|---|
| Value fails validation | Rejected with field message in the user's language; nothing saved |
| Effective date today or past | Rejected (M01-P1) |
| A scheduled version already exists for that date | Rejected with a message to cancel it first; the screen offers "replace" (cancel plus create in one transaction) |
| Caller lacks an editor role | Rejected; no version; a security log line |
| Two Ops users edit the same rule at once | The second save is rejected as stale (the form carries the latest version ID it saw); the screen reloads |
| Rule is not editable on screen (developer-only definition) | Not listed |

### 5.2 Ops cancels a scheduled version
Ops selects a Scheduled version, enters a reason, confirms. Status becomes Cancelled; audit entry and `RuleChanged` event in one transaction. Current and past versions have no cancel action.

### 5.3 A module reads a rule
`ConfigService.get(key, onDate)` returns value and version ID, or NotSet (4.1.5). Within one job run or request, repeated reads of the same key and date may be answered from a per-unit-of-work memo. No cross-request cache at launch (T10).

### 5.4 Ops maintains the holiday calendar
1. Ops opens the Calendar screen: month view with working days, holidays and the covered-through date.
2. Ops adds a holiday (date, English name, optional Hindi name) or removes one, or moves the covered-through date.
3. The system checks the date is after today (M01-P4) and the entry is not a duplicate.
4. One transaction: the change, an audit entry, a `HolidayChanged` event.

**Exceptions:** today or past date: rejected. Duplicate date: rejected. A holiday on a weekend that is already non-working: accepted and harmless. A date that already has reserved slots or generated orders: accepted, with a warning shown to Ops that dependent data is not adjusted automatically. **This is the open policy (G-37, Q35).**

### 5.5 Reading the audit log
Ops or Finance opens the Audit screen, filters by date range, actor, category or entity, and opens an entry to see before and after values and reason. Read only. Export is not specified (add if Finance asks, INT-07 is M09's).

### 5.6 Publishing and consuming an event
Producer commits change plus outbox row. The publisher picks up unpublished rows, delivers to subscribers, marks published. A subscriber that fails is retried; after the configured attempts the event is parked and an engineer alert is raised. A repeat delivery is dropped by the (event, subscriber) record.

### 5.7 An idempotent call
Client sends a key. The helper checks the key in the same transaction as the action. First call: action runs, result stored. Repeat: stored result returned, no second effect. Same key, different content: conflict error. Concurrent duplicates: one runs.

### 5.8 A scheduled job run
The runner starts the job for a business date and records the run. On success it records counts. On failure it records the error, publishes `JobRunFailed`, and the job can be re-run for the same date (idempotent). If the expected start or end time passes, `JobRunLate` is published.

### 5.9 Release (engineers)
Merge to main, CI runs (4.8.3). A boundary violation, a failing test, a missing Hindi key or a detected secret fails the build. A passing build deploys to staging. Production is released with approval, with the previous version restorable.

### 5.10 Launch-readiness check
Before go-live, an engineer or Ops runs the report of rules that are `launchCritical` and NotSet as of the launch date. Go-live is blocked while the list is not empty.

### 5.11 First seed
The seed migration loads the initial versions (4.1.9) with reason "initial" and `effective_from` = a fixed epoch date. This is the only effective-date exception. Values that are Pending are **not** seeded.

## 6. Data entities and key constraints

### 6.1 Entities owned by M01
Conceptual, not table definitions.

| Entity | Key fields | Constraints |
|---|---|---|
| RuleDefinition | key, owning module, type, validation, editor roles, moneyAffecting, launchCritical, labels (en, hi) | Lives in code. A startup check fails if a stored key has no definition |
| RuleVersion | ID, key, value, effective_from (business date), reason, created by/at, status (Scheduled/Cancelled stored; Current/Superseded derived by date), cancelled by/at/reason | Unique (key, effective_from) among non-cancelled; value, key, effective_from and creation fields immutable; effective_from after the creation business date except seed (M01-P1); no delete |
| HolidayDate | date, name_en, name_hi, created by/at | Unique on date; date after creation business date (M01-P4). Deleted holidays are retained only in the audit log |
| CalendarSettings | covered_through | Single record; changes audited |
| AuditEntry | see 4.3.2 | Insert-only; role cannot update or delete |
| OutboxEvent | ID, type, version, payload (references only), created at, published at, attempts, last error, status | Written in the producer's transaction |
| EventDelivery | (event ID, subscriber), handled at | Unique pair (drops repeats) |
| IdempotencyRecord | scope, key, fingerprint, status, result, created at | Unique (scope, key) |
| JobRun | job, business date, trigger, started, ended, status, counts, error summary | At most one active run per (job, business date) |

Translation resources are files in the repository, not database data (Proposed).

### 6.2 Invariants the database must enforce
Matches architecture 8.2 where it applies to M01:
1. No overlapping rule versions for one key (unique key plus effective_from among non-cancelled).
2. Audit rows are never updated or deleted by the application role.
3. An idempotency key is unique per scope.
4. A holiday date is unique.
5. One active job run per (job, business date).

### 6.3 Events published
| Event | When | Main consumers | Note |
|---|---|---|---|
| `RuleChanged` | Version created or cancelled | M15, M13 (Ops visibility), any cache | In module-breakdown section 5 |
| `HolidayChanged` | Holiday added, removed, or covered-through changed | M13, M15 | **New**, Proposed. Not in module-breakdown section 5; add on approval |
| `JobRunFailed`, `JobRunLate` | See 4.5.12 | M13, M15 | **New**, Proposed. Same |

### 6.4 Schema conventions for every module (M01-P9)
- Money is an integer number of paise with an explicit currency (INR). No floating point (architecture P2).
- Instants are stored as UTC with time zone. Where a record belongs to a day, it also stores the explicit business date (architecture C7).
- Identifiers are opaque and unique; never derived from personal data.
- Audit, ledger and rule data are never physically deleted. Deletion of personal data on request is open (G-27).
- Each module owns its tables and migrations; no cross-module foreign-key reads (architecture 4.2).

## 7. Interfaces

### 7.1 Provided (called by other modules)
| Interface | Operations | Called by |
|---|---|---|
| `ConfigService` | `get(key, onDate)`, `getMany(keys, onDate)`, `history(key)`; Ops use cases `scheduleVersion`, `cancelVersion` | All modules read; Ops screen writes |
| `CalendarService` | `isWorkingDay(d)`, `nextWorkingDay(d)`, `previousWorkingDay(d)`, `addWorkingDays(d, n)`, `workingDaysBetween(a, b)`, `listWorkingDays(a, b)`, `coveredThrough()`; Ops use cases for holidays | M05, M06, M07, M08, M11, others |
| `AuditService` | `record(entry)`, `query(filters)` | All modules write; Ops and Finance read |
| `Clock` | `now()`, `businessDate()`, `businessDateOf(instant)` | All modules |
| `EventPublisher` | `publish(event)` inside the caller's transaction; subscriber registration with idempotent wrapper | All modules |
| `Idempotency` | `run(scope, key, fingerprint, action)` | M08, M09, API layer |
| `Jobs` | `register`, `schedule`, `enqueue`, `runHistory` | M05, M08, M09, M11, M14 |
| `FileStorage` | `put`, `getSignedUrl`, `delete`, `exists` | M03, M08, M12 |
| `Translations` | `t(key, locale, params)` and format helpers | All modules, four front ends |
| Auth ports | `Authenticator`, `PermissionChecker`, `OwnershipPolicy` | Implemented by M02 and by each module (ownership) |
| Health and metrics hook | register checks and metrics | All modules |

### 7.2 Called by M01
**None** (DEC-050). M01 depends only on infrastructure through adapters (database, object storage, error tracking). The ports in 4.4 are implemented *by* M02; M01 does not call M02.

### 7.3 Screens (hosted in the admin app, shell by M15)
Rules screen, Holiday calendar screen, Audit viewer, Job run history, Launch-readiness report. All in English and Hindi. Screen layouts belong to a later plan.

### 7.4 External adapters
Object storage (INT-05) and monitoring only. No payment, SMS, push or maps adapters here.

## 8. Non-functional requirements

Targets are **Proposed**: no number has been given by the client or decided (architecture 12). Sizing basis: **assumes** 50 cooks and 2,000 subscribers, pending client validation (DEC-001): about 2,000 orders a day, about 200,000 ledger entries a month.

| Attribute | Target (Proposed) | Requirement |
|---|---|---|
| Rule read | One indexed read; a day's order generation reads each key and date at most once per run (per-run memo, 5.3) | NFR-10, FR-16 |
| Rule read when the store is unreachable | Fail closed (the caller refuses), never a default (M01-P3) | NFR-10 |
| Audit completeness | Every rule, holiday, money and override change has an entry written in the same transaction | NFR-03 |
| Audit integrity | Application role cannot update or delete | NFR-03 |
| Delivery of events | At least once; none lost after commit; repeats harmless | A7 (architecture) |
| Job visibility | A failed or late daily job visible to engineers within minutes and raised for Ops | architecture 12 |
| Recovery | Data loss at most 15 minutes (point-in-time recovery); restore within 4 hours | NFR-03 |
| Language | Every M01 screen and error in English and Hindi | NFR-07 |
| Security baseline | Secrets outside the repository; no sensitive values in logs or audit; signed, expiring storage links | NFR-04 |
| Build integrity | A boundary violation, cycle, failing test, missing Hindi key or secret in the repository fails the build | NFR-09, DEC-050 |
| Constraint | React, NestJS, PostgreSQL, modular monolith; four apps with the rider as PWA (**assumes** DEC-002, 003, pending client validation) | NFR-09 |

## 9. Open gaps

| ID | Gap | Effect on this spec |
|---|---|---|
| G-16 | Ops may edit rules? Who approves? Finance for money rules? (Q20) | 4.1.7 assumes Ops edits all rules, no approval step. Version record can take an approval status later |
| G-21 | Launch date, budget, delivery team, single decision-maker | Environments and tooling stay provider-neutral |
| G-27 | Data protection, retention, hosting region and provider | Audit, outbox, idempotency and storage retention are configurable; hosting not chosen |
| G-29 | Daily timeline and cutoff times | All times are rules; values Pending |
| G-26 | Service area (regional holidays, language, delivery window) | Single calendar assumed (A-10) |
| G-34 | Language of cook-written content and notifications | Excluded from 4.7 |
| G-36 | Pilot transition | Seed and launch-readiness check (5.10, 5.11) may need extra steps |
| **G-37 (new)** | Holiday change after reservation or payment | 4.2.8 and 5.4: policy not defined |
| **G-38 (new)** | Admin shell is M15 (S5) but S1 needs a rule screen and Ops login | Section 7.3 assumes a minimal admin host exists in S1. FDE decision needed |
| **G-39 (new)** | Job runner has no owner in earlier documents | Included in section 4.5 as Proposed |
| X-10 | [BKL] estimates low | Re-estimate M01 after Approval; M01 scope is wider than the draft backlog (X-10 updated) |
| **X-13 (new)** | [BKL] F-04 vs module-owned tables | M01-P10 |
| R-11 | SMS registration lead time | Not M01's work; blocks M02 login |
| R-13 | Rework if client changes decisions | Mitigated by rules in configuration (this module) |
| R-14 (new) | Holiday list not maintained | Covered-through marker (4.2.4) |
| Q20, Q22, Q35 | Rule approval; Saturdays; holiday supply and short-notice policy | Open |

Not gaps but worth noting: feature flags are listed in architecture 5.2 under M01 and are unspecified (section 1).

## 10. Acceptance criteria

Each is testable. "Fixed clock" means the test supplies `Clock`. Tests run against a real PostgreSQL.

| ID | Criterion | Covers |
|---|---|---|
| AC-01 | Versions V1 (effective 2027-01-01) and V2 (effective 2027-02-01) of one rule: `get` on 2026-12-31 returns NotSet; on 2027-01-31 returns V1 with V1's ID; on 2027-02-01 returns V2 | 4.1.2, 4.1.5, 4.1.6 |
| AC-02 | With the fixed clock at 2026-12-31 19:00 UTC (= 2027-01-01 00:30 IST), a version effective 2027-01-01 is rejected and one effective 2027-01-02 is accepted | M01-P1, 4.2.6 |
| AC-03 | A second non-cancelled version with the same key and effective date is rejected by the database even when the application check is bypassed | 4.1.2, 6.2 |
| AC-04 | A forced failure while writing the audit entry rolls back the version and the outbox event; a forced failure after the version insert rolls back the audit entry | 4.3.3 |
| AC-05 | An attempt by the application database role to update or delete an audit row fails | 4.3.1 |
| AC-06 | A scheduled version can be cancelled; the row remains with status Cancelled, reason and audit entry; `get` ignores it. A current or past version has no cancel path (rejected) | 4.1.4 |
| AC-07 | An invalid value (wrong type, out of range, cross-field breach such as pause minimum above maximum) is rejected with field errors in English and in Hindi | 4.1.8, NFR-07 |
| AC-08 | A caller whose role is not an editor of the rule is rejected, no version is created | 4.1.7 |
| AC-09 | Two concurrent edits of the same rule: exactly one succeeds, the other is rejected as stale | 5.1 |
| AC-10 | `get` for a rule with no covering version returns NotSet; the launch-readiness report lists every `launchCritical` NotSet rule and is empty only when all have values | 4.1.5, 5.10 |
| AC-11 | Calendar: with Mon-Fri and a holiday on a Wednesday, `isWorkingDay` is false for the Wednesday, Saturday and Sunday; `nextWorkingDay(Tuesday)` is Thursday; `previousWorkingDay(Monday)` is Friday; `addWorkingDays` and `workingDaysBetween` agree across a weekend and a holiday | 4.2.1 |
| AC-12 | Adding Saturday to `calendar.working_weekdays` effective a future date changes `isWorkingDay` for Saturdays on or after that date and leaves earlier Saturdays unchanged | M01-P2, 4.2.1 |
| AC-13 | Adding or removing a holiday dated today or earlier is rejected; a later date is accepted with audit entry and `HolidayChanged` event | M01-P4, 5.4 |
| AC-14 | A query beyond the covered-through date returns an answer flagged "not covered" | 4.2.4 |
| AC-15 | A static check finds no module reading the system clock directly; tests run with a fixed clock | 4.2.6, 4.8.5 |
| AC-16 | An event exists if and only if its change is committed. Killing the publisher after commit and before publish: the event is delivered after restart. Delivering one event twice to a sample subscriber changes its state once | 4.5.1-4.5.3 |
| AC-17 | A subscriber that always fails: the event is retried, then parked, and an engineer alert is raised; re-driving a parked event delivers it | 4.5.4 |
| AC-18 | 50 parallel calls with one idempotency key and one fingerprint run the action once and return the same result; same key with a different fingerprint returns a conflict | 4.5.6 |
| AC-19 | A registered job runs at its IST schedule, writes a run record, and re-running the same business date produces no duplicate effect. A failing run publishes `JobRunFailed`; a run past its expected time publishes `JobRunLate`; run history is readable by Ops | 4.5.9-4.5.14 |
| AC-20 | The storage port, tested with the in-memory fake: a disallowed type or oversize upload is rejected; a signed URL expires; no unsigned access to the `documents` area. A second adapter can replace the first without changing caller code | 4.6 |
| AC-21 | Every user-visible string on the M01 screens renders in English and Hindi; a seeded key without Hindi fails the build; a locale fallback to English is logged; money shows as INR with Indian grouping | 4.7, M01-P7 |
| AC-22 | The module-boundary check fails the build on each of: a module importing another's internals; a direct read of another module's table; a call not in the allowed table (for example M05 calling M06); a cycle; a direct use of the system clock; a rule value read not through `ConfigService` | 4.8.5, DEC-050 |
| AC-23 | **Success criterion S9.** In staging, Ops changes the skip cutoff through the screen with an effective date of tomorrow, with no deployment. Today `get` returns the old value, tomorrow the new, an audit entry shows who, old, new, effective date and reason | NFR-10, S9 |
| AC-24 | CI on merge builds, runs tests against real PostgreSQL and deploys to staging; production deploy needs approval; one rollback is rehearsed in staging; migrations are applied only by the pipeline | 4.8.3-4.8.4 |
| AC-25 | The three environments have separate databases and secrets; a secret scan fails a build that contains a seeded fake secret | 4.8.2 |
| AC-26 | A seeded exception in staging appears in error tracking with its correlation ID within minutes; the uptime check reports a stopped API; a failed job is visible | 4.9 |
| AC-27 | A log scan finds none of the seeded sentinel values (fake OTP, token, bank number) in logs or audit entries after a run that handled them | 4.3.4, 4.9.2 |
| AC-28 | Restore drill: a point-in-time restore into a staging copy succeeds within the Proposed recovery target | Section 8 |
| AC-29 | The seed migration loads only non-Pending initial versions with reason "initial"; Pending rules stay NotSet | 5.11 |

## 11. Traceability

| Source or requirement | Spec section | Acceptance |
|---|---|---|
| NFR-10, DEC-047, [BKL] F-06, M-07 | 4.1, 5.1-5.3, 5.10, 7.3 | AC-01..10, 23, 29 |
| BR-16, DEC-018, Q22 | 4.2, 5.4 | AC-11..14 |
| NFR-03, [BKL] F-07 | 4.3, 5.5 | AC-04, 05, 27 |
| NFR-07, DEC-006, [BKL] I-06 | 4.7 | AC-07, 21 |
| NFR-08, [BKL] F-01..F-03, F-08 | 4.8, 4.9, 5.9 | AC-22, 24..26 |
| NFR-09, DEC-002, 003 | 4.8, section 8 | AC-22, 24 |
| DEC-050 | 4.4.4, 4.5.5, 4.8.5, 7.2 | AC-22 |
| INT-05 | 4.6 | AC-20 |
| DEC-032, DEC-036 (helper only) | 4.5.6-4.5.8 | AC-18 |
| architecture P4 (jobs) | 4.5.9-4.5.14 | AC-19 |
| architecture P6 (outbox) | 4.5.1-4.5.5 | AC-16, 17 |
| [BKL] F-04, F-05 | 4.4, 6.4, X-13 | AC-22 (boundaries); API conventions have no separate test yet |

[BKL] coverage: F-01 (4.8.1), F-02 (4.8.2), F-03 (4.8.3), F-04 (re-scoped, 6.4, X-13), F-05 (4.4), F-06 (4.1), F-07 (4.3), F-08 (4.9), I-06 (4.7), M-07 (4.1, 7.3). Not in [BKL]: outbox, idempotency helper, job runner, boundary checks, calendar screen, audit viewer (X-10).

## 12. Approval

| Item | State |
|---|---|
| FDE review | **Pending. Stop here for review** |
| M01-P1..P10 | Proposed; to be approved, changed or rejected by the FDE |
| Technology items T6, T8, T11, T20 | Proposed; settled by approval of this spec |
| New events `HolidayChanged`, `JobRunFailed`, `JobRunLate` | Proposed; add to module-breakdown section 5 on approval |
| New gaps G-37, G-38, G-39; conflict X-13; assumption A-10; risk R-14; question Q35 | Added to the registers |
| Client validation | Not started. Every flagged item above is unvalidated |
| After approval | Update `docs/05-traceability/matrix.md`; record decisions; update module-breakdown M01 scope; then write M02 |
