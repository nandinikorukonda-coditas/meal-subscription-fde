# Module Spec: M02 Identity and User Management

Status: **Draft** (written 2026-12-17, awaiting FDE review). Not Approved. Not client-validated. No application code may be written from this spec until it is Approved (CLAUDE.md rule 4).
Depends on: M01 (`ConfigService`, `AuditService`, `Clock`, `EventPublisher`, `Idempotency`, `Jobs`, `FileStorage`, `Translations`, auth ports) and nothing else (DEC-050; module-breakdown 1.1). M02 **implements** the M01 ports `Authenticator` and `PermissionChecker` (M01 spec 4.4.4, 7.1); it does not call any business module.
Roles: Customer (self-service), Cook and Rider (own account and onboarding), Ops (invites, approvals, phone change, suspension, role administration), Finance (read-only, masked personal data), engineers (security settings, provider setup). Group member and Payer are not roles: they are relationships owned by M06 (glossary; DEC-005).
Sources: [CALL] 00:01:29, 00:02:44, 00:03:12, [REF] 7.1, [BKL] I-01..I-05, S-01 (I-04 split, see 1 and X-M02-1). Registers in `docs/02-registers/`. Parent documents: `module-breakdown.md` section 3 (M02), 4, 4.1, 5, 6; `architecture.md` (4.2, 8.3, 11, 10 INT-04); `technology-stack.md` (T3, T4, T5, T9, T15, 4.3); M01 spec.

## 0. How to read this spec

### 0.1 Flagging convention
Every User-Decision or FDE-Default this spec relies on is written "**assumes X, pending client validation (DEC-nnn)**". Nothing in the decision log is client-validated.

### 0.2 Status labels used inside this spec
| Label | Meaning here |
|---|---|
| (DEC-nnn) with the flag | Taken from the decision log, status as shown in section 3.1 |
| **Proposed (M02-Pn)** | A design choice made in this spec that no source or decision states. **Not a decision.** It becomes one only when the FDE approves this spec, and the approval should then be recorded in the decision log. Listed in section 3.2 |
| Pending | Needs a client or FDE answer. Behaviour is configurable or provisional |
| **Provisional** | A section whose content rests on an open gap (G-35, G-30, G-18). It is written so that the answer changes a rule value or one section, not the structure |

### 0.3 What this spec does not contain
No code, no table definitions, no API contracts, no screen layouts, no provider or product names. Technology is named only where `technology-stack.md` already proposes it, and then as Proposed.

### 0.4 Terms
Glossary terms are used as defined. This spec adds the following terms for its own use; they are **Proposed glossary additions** (see section 12): **Account** (one person's identity, keyed by user ID, holding one verified phone), **Role assignment** (an Account holding a role with a status), **Session** (a login bound to one app audience and one active role), **Audience** (customer, cook, rider or admin: the app a session belongs to), **Invitation** (Ops registers a phone number for a role before the person first logs in).

## 1. Purpose and responsibility

M02 answers "who is this person and what may they do". It does six things:

1. **Phone-OTP login and sessions** for all five roles (DEC-004), including role switch for people holding more than one role (DEC-059).
2. **Roles and permissions** (DEC-005): role assignments with status, the permission catalogue, and the implementation of the M01 ports `Authenticator` and `PermissionChecker`; ownership checks through the M01 `OwnershipPolicy` port.
3. **Account lifecycle**: registration, suspension, phone change and recovery (DEC-059, G-35).
4. **Customer data**: profile, locale, multiple addresses, dietary preferences (FR-06), and the controlled diet and allergen vocabulary.
5. **Rider onboarding**: profile, documents, Ops approval, activation, pause, deactivation (FR-32 rider part, OR-05 rider part, [BKL] I-05; ownership rule O11).
6. **Customer app shell and shared login** (S-01), and the OTP SMS port (INT-04).

**In scope:** everything above, including the Ops screens for rider approvals, phone-change handling, invitations and account suspension (hosted in the admin app, ownership rule O9).

**Not here:**
- Cook profile, kitchen, cook documents and the cook approval decision (M03). M02 holds only the cook's **account** and **Cook role assignment** ([BKL] I-04 is split: sign-in and role are M02; kitchen profile, documents, bank or UPI, approval are M03; X-M02-1).
- Group membership, payer arrangements and what a payer may see (M06 owns the rule, G-30; M02 enforces it, ownership rule O14).
- Money, wallet balances, payer allocation (M09).
- Notification delivery, per-user channel preference and push tokens (M13). M02 stores the **locale** only.
- The admin app shell and navigation (M15, ownership rule O9; G-38 sequencing).
- Trial eligibility rules (M14). M02 supplies the verified phone and device IDs only (section 7.1).
- Account closure and erasure on request (G-27, open).

## 2. Requirements covered

| ID | Requirement | Source | Status | How M02 covers it |
|---|---|---|---|---|
| FR-06 | Dietary preferences (allergy, Jain, no onion/garlic) | CALL 00:01:29; BKL I-03 | Confirmed-Client | Section 4.9 (preferences and the controlled vocabulary). Tagging of dishes is M04 |
| FR-32 (rider part) | Rider approval, pause, deactivation | BKL M-06, I-05 | User-Decision | Section 4.10. Cook part is M03 |
| OR-05 (rider part) | Rider onboarding with documents and Ops approval | BKL I-05 | User-Decision | Section 4.10. Cook part is M03 |
| NFR-04 (baseline) | Protect personal and payment data | REF 7.1; architecture 8.3, 11 | Proposed | Section 4.13: authentication hardening, field visibility, redaction, no OTP or token in logs |
| NFR-07 | English and Hindi, extensible | BKL I-06; DEC-006 | User-Decision | Locale per user (4.7); all M02 screens, errors and OTP SMS templates in both languages (4.2.11, 4.14) |
| INT-04 | Phone OTP by SMS | architecture 10 | Proposed | `OtpSender` port (4.2.9, 7.4) |
| UR-C1 (profile part) | Customer profile, addresses, diet | requirements.md | User-specific | Sections 4.7 to 4.9 |
| NFR-01 (supporting) | Rider app offline-first | CALL 00:03:12; DEC-002 | Confirmed-Client (need) | Session behaviour that never destroys unsynced work (4.3.7) |
| NFR-05 (sizing) | 50 cooks, 2,000 subscribers | DEC-001 | User-Decision | Section 8 |
| BR-11 (supporting) | One free trial per person | CALL 00:03:36; DEC-043 | Confirmed-Client | Verified phone, device IDs and phone-change history supplied to M14 (4.6.8, 7.1) |
| NFR-03 (supporting) | Audit of identity changes | REF 7.1 | Proposed | Category `identity` through `AuditService` (4.12) |

[BKL] coverage: I-01 (4.2, 4.3), I-02 (4.4, 4.5), I-03 (4.7 to 4.9), I-04 (account and role only, 4.4; rest M03), I-05 (4.10), S-01 (4.15). Not in [BKL]: phone change and recovery, multi-role switch, invitations, permission catalogue, device IDs, diet vocabulary, suspension (X-10 widened).

## 3. Decisions relied on

### 3.1 Decision-log items
| DEC | Decision (short) | Status | Flag | Used in |
|---|---|---|---|---|
| DEC-001 | 50 cooks, 2,000 subscribers | User-Decision | **assumes** this scale, pending client validation | Sizing, section 8 |
| DEC-002 | Customer, Cook, Admin web apps; Rider PWA, offline-first | User-Decision | **assumes** this, pending client validation | Audiences (4.3.2); rider session behaviour (4.3.7); app shell (4.15) |
| DEC-003 | React + NestJS + PostgreSQL, modular monolith | User-Decision | **assumes** this, pending client validation | Constraint, section 8 |
| DEC-004 | Phone OTP login for all roles | User-Decision | **assumes** this, pending client validation | Section 4.2 |
| DEC-005 | Roles Customer, Cook, Rider, Ops, Finance | User-Decision | **assumes** these roles, pending client validation | Sections 4.4, 4.5 |
| DEC-006 | English + Hindi at launch, extensible | User-Decision | **assumes** both languages, pending client validation | Locale (4.7), SMS templates (4.2.11) |
| DEC-007 | Cooks and riders onboarded with Ops approval; documents required (list Pending) | User-Decision | **assumes** this, pending client validation | Section 4.10; Cook role assignment (4.4) |
| DEC-010 | Ops pauses or deactivates cooks manually | User-Decision | **assumes** this, pending client validation | Cook role status set by M03 (4.4.5) |
| DEC-032 | Offline sync: client-generated IDs, idempotent, terminal states win | FDE-Default | **assumes** this, pending client validation | Session expiry must not destroy unsynced rider commands (4.3.7) |
| DEC-043 | Trial identity = verified phone plus device and address checks | FDE-Default | **assumes** this, pending client validation | Verified identity supplied to M14 (4.6.8) |
| DEC-047 | Rules as versioned, effective-dated, audited runtime configuration | FDE-Default | **assumes** this, pending client validation | M02 rule keys (4.1) |
| DEC-050 | Dependency rules; graph acyclic; events never create a dependency | User-Decision | **assumes** these rules, pending client validation | Section 7; ports (4.5); rider documents stay in M02 (M02-P12) |
| DEC-059 | One account per verified phone; several roles with role switch; Ops-assisted phone change; wallet, subscriptions and trial history stay on the account; change flagged for trial-abuse review; no shared logins for cooks and riders | FDE-Default | **assumes** this, pending client validation | Sections 4.1, 4.4, 4.6 (**Provisional**, G-35) |
| DEC-019, DEC-020 | Group is a container of independent member subscriptions; payer separate | User-Decision | **assumes** these, pending client validation | Context for default-deny visibility (4.5.5, G-30) |

### 3.2 Decisions made inside this spec (Proposed, for the FDE to approve or change)
These have no source. They keep this spec complete. None is in the decision log.

| ID | Proposal | Reason and cost |
|---|---|---|
| M02-P1 | Cook and Rider accounts begin only by **Ops invitation** (Ops enters the phone number and the role). No public "apply as cook or rider" at launch | DEC-007 says onboarding with Ops approval but not how it starts. Avoids spam and unknown applicants at 50 cooks (DEC-001). Cost: Ops enters every cook and rider. NEW-M02-2 |
| M02-P2 | A Role assignment has a status: Pending, Active, Paused, Deactivated. Customer is Active on registration. Ops and Finance are assigned only by Ops. **No actor may approve, activate or assign a role to their own account** | Needed to express FR-32 and DEC-010. The self-approval ban closes an obvious conflict of interest. Cost: a one-person Ops team cannot onboard itself (bootstrap in 4.4.9) |
| M02-P3 | No combination of roles is forbidden, except the self-approval ban of M02-P2 | DEC-059 allows multiple roles and names no exclusion. NEW-M02-3 |
| M02-P4 | A Session is bound to one **audience** (customer, cook, rider, admin) and carries one **active role**. Role switch issues a session for another audience without a new OTP, provided a non-Deactivated role assignment for that audience exists. Short-lived access token plus longer refresh token; refresh token rotated on use with a short grace period for lost responses; **no reuse-detection revocation** | Implements "role switch" (DEC-059) and T9. The grace period and absence of reuse-detection avoid false revocation on a flaky rider network (NFR-01). Cost: a stolen refresh token stays usable until revoked by Ops or expiry |
| M02-P5 | Login hardening: phone numbers are Indian mobile numbers (+91) at launch and are normalised; OTP is single-use, stored only as a hash, with expiry, an attempt limit, a resend cooldown, and rate limits per phone and per device; failures cause a **cooldown**, never a permanent lock; an OTP is sent for any valid number whether or not an account exists (the "no access" answer comes only after verification); a fixed test OTP exists only for listed test numbers in non-production environments and is rejected at startup in production. Numeric starting values are in 4.2.5 | A-07 (India), architecture 11 (rate limits per phone and per device, lockout), M01-P8 (technical settings). Cost: SMS cost for unknown numbers, bounded by rate limits |
| M02-P6 | OTP SMS and security notices are sent through an **M02-owned port `OtpSender`**, not through M13 | module-breakdown 3 says "through M13 or a port". M13 is never called by business modules (1.1), so a port is the only compliant choice. The same SMS provider adapter may be reused by M13 at deployment level; that is not a module dependency |
| M02-P7 | The permission catalogue (permission code to role mapping, with an ownership-scoped flag and a `readOnlyWhenSuspended` flag) is defined **in code by each module and registered at startup**; it is not Ops-editable. For ownership-scoped permissions with no registered policy, the answer is **deny** | [BKL] I-02 asks for separate permissions per role. Making them runtime-editable would let Ops widen access without review. Default deny keeps G-30 safe while open |
| M02-P8 | Phone change: initiated by the person (signed in, old number) or by Ops on the person's behalf; possession of the **new** number is proven by OTP sent to it; **Ops** records the identity verification and approves; optional second approval controlled by rule `identity.phone_change_second_approval`, initial value `off`; on completion all sessions are revoked, the previous number is notified through `OtpSender`, and `PhoneChanged` is published. A phone that already belongs to another Account is refused (no merge) | DEC-059 says "Ops-assisted verification" only. The new-number OTP and the old-number notice are standard takeover defences. NEW-M02-5, NEW-M02-6 |
| M02-P9 | A **device ID** (random, opaque, generated by the client at first launch and kept in its local storage) is recorded on each Session and supplied to M14. No hardware fingerprinting | DEC-043 says "device checks" without defining them. Weak (storage can be cleared) and privacy-light. G-27 retention applies |
| M02-P10 | M02 owns the **diet and allergen vocabulary** (`diet.tag_catalogue`, a rule). M03 and M04 take tags from it (`ListDietTags`). Tags are retired, never deleted. A customer can state "no allergies" distinctly from "not answered", and can add a free-text allergy note | M04 calls M02 but not the reverse (1.1), so a vocabulary shared by customers (M02) and dishes (M04) must sit in M02. Free text covers allergens not in the list. NEW-M02-1 |
| M02-P11 | Addresses are **versioned** (an edit creates a new version, the old one is kept) and **archived**, never physically deleted. Saving does not require a successful geocode: an unresolved address is saved flagged and the customer can place a pin. An address has an optional free-text **delivery note** (for example reception handoff). M02 does not validate the service area (G-26; M04 owns `service.area`) | Orders, complaints and snapshots refer to addresses; history must stay explainable (NFR-03). FR-21 (reception-handoff instructions) needs a place to be stored |
| M02-P12 | **Rider documents and the rider approval workflow live in M02**, using the same document model as M03 | module-breakdown 2.2 puts "cook and rider document verification" in M03. M03 depends on M02 (M03 calls M02), so M02 asking M03 to verify rider documents would create a cycle. X-M02-2 |
| M02-P13 | A profile is **complete** when it has a name, a locale and at least one non-archived address. M06 refuses checkout for an incomplete profile (M06's rule; M02 supplies the flag). Locale defaults to the language chosen on the login screen, otherwise English | M06 needs a clear test; keeps registration light (FR-06 and addresses can follow login) |
| M02-P14 | Technology items settled by approval of this spec: **T3** the Customer, Cook and Admin apps are separate builds sharing packages (API client, UI components, translations, validation schemas), the Rider PWA is its own build; **T4** server data held as cached server state; **T5** one shared accessible component library with a large-control, low-data theme and Devanagari-capable fonts (library chosen with a designer, not here); **T9** own OTP flow and sessions on the backend, SMS through the `OtpSender` adapter; **T15** an India-capable SMS provider with delivery reports (provider not named here) | `technology-stack.md` section 2 lists these as "Decide before: M02 spec" |
| M02-P15 | New events and interfaces (section 6.3, 7.1) beyond module-breakdown sections 3 and 5: `PhoneChanged`, `RiderStatusChanged`, `RiderDocumentExpired`, `DietPreferencesChanged`, `AddressChanged`, `UserStatusChanged`; interfaces `InviteUser`, `SetRoleStatus`, `ListDietTags`, `GetVerifiedIdentity`, `GetRiderStatus`, `ListActiveRiders`, `RevokeSessions` | Needed by M03, M04, M06, M08, M14 and M13 to avoid forbidden calls (DEC-050) |
| M02-P16 | A phone change for an **Ops or Finance** account must be approved by a different Ops user. If none exists, an engineer performs it through a documented break-glass procedure outside the software | Staff accounts are the highest-value takeover target |
| M02-P17 | Field visibility (4.13.2): Finance sees phone masked and no addresses or diet data; Ops sees all customer fields; a Cook sees only what M05 puts on a prep summary; a Rider sees only what M08 puts on a task | Data minimisation (architecture 8.3). Cost: Finance asks Ops for a full number |
| M02-P18 | Ops may **suspend** an Account (all sessions revoked, login refused). Closure and erasure of personal data are not specified | A stolen-phone case needs a stop (architecture 11). Erasure is G-27 |
| M02-P19 | **Read-only recipient and directory queries for M13**: `ResolveRecipient(user)` (and batch form `ResolveRecipients(users)`), `ListUsersByRole(role, ...)` and `GetDisplayNames(users)` (4.16, 7.1.1). They change nothing and carry no business decision. `ListUsersByRole` refuses the Customer role (no bulk customer listing). **FDE-Default, DEC-062 (X-19 ruled): assumes this, pending client validation**: The edge M13 to M02 (read-only) is recorded in module-breakdown 1.1. If DEC-062 is later reversed, M13 must carry locale and contact in event payloads instead and the first three operations are removed | Audit item 10 (M13 calls operations that did not exist). M02 depends only on M01, so a read from M13 adds no cycle. Cost: a new edge M13 to M02 and a read of phone numbers by one internal module |
| M02-P20 | **Structured identifiers for diet and allergens**: every tag has a stable opaque **tag ID** that never changes meaning and is never reused. All M02 outputs and all inputs other modules send about diet (`ListDietTags`, `GetDietPreferences`, `DietPreferencesChanged`) use tag IDs, split into two disjoint sets, `dietTagIds` and `allergenTagIds` (by tag kind). Labels are for display only and are never compared by callers. The free-text allergy note is passed through as text and is **never** used for matching | Audit item 14 (M05 snapshot carried diet notes as text; M04 `CheckMenuCompatibility` and M11 need IDs). Cost: allergies that exist only as free text cannot be machine-matched; they reach the cook as text only (4.9.3) |
| M02-P21 | `GetProfile` **caller list** is fixed as M04, M06, M08, M09, M12, M13, M14, M15 (7.1.1). Each caller exposes only the fields its role needs (4.13.2). `GetAddresses` callers are M04, M06, M08, M14 | Audit item 25. M14 reads addresses for trial key checks (M14 4.2.4) |

**On approval,** the FDE should record M02-P1..P21 as decisions and settle T3, T4, T5, T9, T15 (M02-P14).

## 4. Business rules

### 4.1 Accounts and phone identity (DEC-004, DEC-059)
**Assumes** one Account per verified phone, pending client validation (DEC-059). **Provisional** where it touches G-35.

4.1.1 An **Account** has an opaque user ID, one current verified phone (normalised), a status (Active, Suspended), a locale, a creation time, and zero or more Role assignments (4.4). **Every other module refers to a person only by user ID, never by phone number** (M01 spec 6.4; this is what lets wallet, subscriptions and trial history survive a phone change, DEC-059).
4.1.2 A phone number is the login identity. At most one Account may hold a given number as its current verified phone (database-enforced, section 6.2).
4.1.3 Normalisation (M02-P5): input is accepted with or without country code, spaces or a leading zero, and stored as `+91` plus ten digits (A-07 Assumption: India). Numbers that are not Indian mobile numbers are rejected at launch with a field error in the user's language. Widening the accepted countries is a code change, not a rule (it affects SMS cost and registration, R-11).
4.1.4 A person with **no Account** who completes OTP verification in the **customer** app gets an Account with the Customer role Active (UserRegistered). In the cook, rider and admin apps no Account is created; see 4.4.2.
4.1.5 **Shared phones** (G-35): the rule "one Account per phone" means a second cook or rider on the same number cannot have a separate login. DEC-059 assumes this does not occur at launch. If Ops invites a number that already has an Account, the role is added to that Account (4.4.2). Client confirmation: Q33.

### 4.2 OTP login (DEC-004, [BKL] I-01)
**Assumes** phone OTP for all roles, pending client validation (DEC-004).

4.2.1 **Request.** The person enters a phone number and chooses a language. The system normalises it, applies the rate limits (4.2.5) and, if allowed, creates an OTP challenge and sends the code through `OtpSender`. The response is the same whether or not an Account exists for the number (M02-P5).
4.2.2 **Verify.** The person enters the code. A correct, unexpired, unused code proves possession of the number. The challenge is then marked used. A code can be used once.
4.2.3 The code is never stored in clear text (only a hash) and never appears in logs, audit entries or error messages (NFR-04; M01 4.3.4, 4.9.2).
4.2.4 After verification the system resolves the Account and the audience of the app being used (4.3.2): create the Account (customer app only, 4.1.4); check Account status (Suspended: refuse with a localized message, no session); check a role assignment for the audience (none, or Deactivated: refuse with "no access, contact Ops" localized message); otherwise issue a Session (4.3).
4.2.5 **Technical settings** (deployment configuration, not rules, M01-P8). Starting values are **Proposed (M02-P5)**, to be confirmed at build with provider data (V4, `technology-stack.md` section 9):
| Setting | Proposed starting value |
|---|---|
| OTP length | 6 digits |
| OTP validity | 5 minutes |
| Wrong attempts per challenge | 5, then the challenge is invalidated |
| Resend cooldown | 30 seconds |
| OTP requests per phone | 5 per hour |
| OTP requests per device ID and per source network address | 20 per hour each (the limit must not lock out a whole office behind one address; see R-M02-2) |
| Cooldown after limits | Temporary only; clears by itself |
4.2.6 Rate limits and attempt counters are kept in the database (T10: no cache at launch) so they hold across API instances.
4.2.7 **Test numbers.** In non-production environments a configured list of test numbers accepts one fixed code. Production configuration containing a test list or fixed code fails the startup check (AC-06).
4.2.8 Failed sends: if `OtpSender` reports failure, the challenge is cancelled, the person sees a localized "could not send, try again" message, and a system alert goes to engineers (M01 4.9). A provider fallback is a hook on the port (architecture 10, INT-04); no second provider is specified.
4.2.9 **Port (INT-04).** `OtpSender.send(phone, templateKey, locale, params)` returns accepted or failed, with a provider reference. The adapter is chosen later (T15). An in-memory fake is used in tests.
4.2.10 Throttling and rejections write to a security log (time, phone hash, device ID, outcome), not to the audit log. No OTP value is ever recorded.
4.2.11 **SMS language and templates.** SMS templates for OTP, phone-change notice and phone-change code exist in English and Hindi. The language is the one chosen on the login screen, or the Account's locale. In India transactional SMS templates may need registration with lead time (R-11, to be verified): all template texts are fixed before submission, which is why templates are few and parameterised.
4.2.12 Cooks and riders may be less comfortable with SMS-only OTP (`technology-stack.md` 4.3). No other channel (voice, WhatsApp) is specified for OTP; **Pending** if V4 shows poor delivery (R-11).

### 4.3 Sessions and devices ([BKL] I-01)
4.3.1 A **Session** is created after successful verification (4.2.4) or by a role switch (4.3.3). It records user ID, audience, active role, device ID, issue time, last-used time, expiry, and revocation (when, by whom, why).
4.3.2 **Audiences and roles** (**assumes** DEC-002, DEC-005, pending client validation):
| Audience (app) | Roles that may sign in |
|---|---|
| customer | Customer |
| cook | Cook (status Pending, Active, Paused; Deactivated only for read-only access, see 4.4.6) |
| rider | Rider (as for Cook) |
| admin | Ops, Finance |
A Session for the admin audience has the active role Ops or Finance; a person holding both chooses one at login and may switch.
4.3.3 **Role switch** (**assumes** DEC-059, pending client validation; M02-P4). A signed-in person who holds a role assignment for another audience may obtain a Session for that audience without a new OTP, by presenting the current valid Session. The old Session stays valid. Switching to the admin audience does not need a new OTP at launch (**Proposed**; stronger re-authentication for Ops and Finance is NEW-M02-5, not assumed).
4.3.4 **Tokens** (T9, M02-P4): a short-lived access token and a longer-lived refresh token. Refresh tokens are rotated on use; the previous token is accepted for a short grace period (technical setting) so a lost response does not log the person out. Lifetimes are technical settings, not rules. Principles (values set at build): access token short; customer and rider refresh long enough that a person is not sent an OTP more often than needed, to limit SMS cost and friction (`technology-stack.md` 4.3 and section 7); admin idle expiry shorter than customer's.
4.3.5 **Revocation.** A person can sign out of the current Session or of all Sessions. Ops can revoke all Sessions of any Account (stolen phone, architecture 11); the owner is not notified except by the usual login failure. Revocation takes effect on the **next request** (access tokens are checked against Session status; there is no cache, T10).
4.3.6 **Error codes** from `Authenticator` are distinct and machine-readable: `Unauthenticated`, `SessionExpired` (refresh may succeed), `SessionRevoked` (re-login needed), `AccountSuspended`, `RoleNotActive`.
4.3.7 **Rider offline behaviour** (NFR-01, DEC-032). The Rider PWA keeps working with no network and queues commands locally. M02's duties: (a) an expired access token returns `SessionExpired`, never a response that makes the client discard queued work; (b) when connectivity returns the client refreshes and resends; (c) on `SessionRevoked` the client must keep the queue and ask the Rider to sign in again; commands are accepted after re-login only if the same Account signs in (user ID equal; M08 decides acceptance); (d) sign-out with unsynced commands is the client's concern (M08 spec): M02 provides only the codes. **Assumes** DEC-032, pending client validation.
4.3.8 **Device ID** (M02-P9): the client sends its device ID with every login and refresh. It is stored on the Session and in a Device record (first and last seen). It is not used to block login. Retention is G-27.

### 4.4 Roles and role assignments (DEC-005, DEC-007, DEC-010, DEC-059)
**Assumes** roles Customer, Cook, Rider, Ops, Finance, pending client validation (DEC-005).

4.4.1 A **Role assignment** is (user, role, status, reason, set by, set at). Status values (M02-P2): **Pending** (invited or onboarding, not yet approved), **Active**, **Paused**, **Deactivated**. History is kept; a status change adds a history row and is audited (category `identity`).
4.4.2 **Invitation** (M02-P1). Ops enters a phone number and a role (Cook or Rider; Ops or Finance with 4.4.9). If an Account exists for the number, a Role assignment (Pending) is added to it. If not, an Invitation is stored and becomes an Account at the person's first successful OTP verification in the matching audience. An Invitation expires after a technical-setting period and can be cancelled by Ops. The person first logs in through the cook or rider app and sees only onboarding screens (4.4.4).
4.4.3 **Customer role.** Active at registration (4.1.4). A signed-in person holding no Customer role who opens the customer app is offered "use Dabba as a customer": one explicit action, no approval, adds Customer Active (the cook who is also a customer, DEC-059).
4.4.4 **Pending** assignments give access only to the permissions flagged `onboarding` in the catalogue (view and edit own onboarding data, upload documents, see approval state). They never give access to operational permissions.
4.4.5 **Cook status is set by M03.** The status of the Cook role assignment mirrors the cook's status in M03: M03 calls `SetRoleStatus(user, Cook, status, reason)` in the same transaction as its own status change. M02 stores it and enforces it; **M02 never decides it**. For the Rider role, **M02 decides** (4.10).
4.4.6 **Paused and Deactivated.** Permissions are denied unless flagged `readOnlyWhenSuspended` (viewing own profile, own earnings and statements, own data). Which read-only items a Deactivated Cook or Rider may still use is **Pending** (NEW-M02-8); the flag lets each module declare it. A Paused or Deactivated Cook or Rider can still sign in to see their own status and contact Ops.
4.4.7 **Role administration screens** (Ops): invite, list, cancel invitation, assign Ops or Finance, set Rider status, suspend an Account. Every action needs a reason and is audited.
4.4.8 **No self-approval** (M02-P2). The actor and the subject of any approval, activation, assignment or phone-change approval must differ (user ID). Enforced in M02 and required of M03 for cook approval.
4.4.9 **Bootstrap.** The first Ops Account is created by the seed migration from a phone number supplied through deployment secrets (not stored in the repository). Subsequent Ops and Finance Accounts are created by an Ops user. This is the only place an Account gets a role without an actor.
4.4.10 No role combination is forbidden (M02-P3). Ops or Finance holding Cook or Rider is permitted but subject to the self-approval ban. **Open:** NEW-M02-3.

### 4.5 Permissions and ownership (implements `PermissionChecker`, M01 4.4.4)
4.5.1 **Catalogue (M02-P7).** Each module registers its permissions at startup: code, description (English and Hindi), roles allowed, `ownershipScoped` (yes or no), the resource type if yes, `onboarding` flag, `readOnlyWhenSuspended` flag. The role to permission mapping is part of the release, not Ops-editable.
4.5.2 `PermissionChecker.check(principal, permission, resourceRef)` returns allow or deny with a reason code. It denies when: the Session is not valid; the Account is Suspended; the active role is not in the permission's roles; the role assignment is not Active (unless 4.4.4 or 4.4.6 applies); an ownership-scoped permission has no registered policy (default deny); or the registered policy denies.
4.5.3 `OwnershipPolicy` is the **M01 port**. Each module registers "who owns this record" for its resource types (a Cook owns their own orders, a Customer their own subscription). M02 resolves policies **through the M01 registry** and so never calls the modules (DEC-050).
4.5.4 A denied check writes a security log line, not an audit entry (volume), except for privileged actions (4.12).
4.5.5 **Group visibility (G-30, Provisional).** M06 defines what a Payer may see of a Member and what Members see of each other (ownership rule O14, rule key `group.visibility`, **owner M06**: M06 defines the key, its type and its catalogue entry, and M02 only reads it through the registered policy; value Pending; audit item 22). M02 enforces it by evaluating the policies M06 registers. Until G-30 is answered and M06 registers a policy, **no Customer can read another Customer's profile, addresses or diet data** (default deny, 4.5.2), and the permission catalogue contains no cross-user grant. This is not a decision about what a payer should see; it is the safe state while the gap is open.
4.5.6 Ops may read any Customer's profile, addresses and diet data (UR-O1; M02-P17). Every Ops read of an individual's document is audited (4.10.8).
4.5.7 **Principal.** `CurrentUser` returns: user ID, session ID, audience, active role, all role assignments with status, locale, device ID. It does **not** return lists of owned records ("ownerships"): module-breakdown 3 lists `CurrentUser(roles, ownerships)`, but each module owns its ownership data and answers through its registered policy (section 12, change C-1).

### 4.6 Phone change and recovery (DEC-059, G-35)
**Provisional.** **Assumes** an Ops-assisted phone change that keeps wallet, subscriptions and trial history on the Account and flags the change for trial-abuse review, pending client validation (DEC-059; Q33).

4.6.1 **Why it works:** every other module holds the user ID, not the phone (4.1.1). Changing the phone changes one field of one Account. Wallet, subscriptions and trial history are not touched.
4.6.2 **Request** (M02-P8). Initiated by (a) the person, signed in with the old number, from their profile; or (b) Ops on the person's behalf after contact outside the system. The request holds: Account, new phone (normalised), initiator, reason, creation time. A request expires after a technical-setting period.
4.6.3 **New-number proof.** The system sends an OTP (language of the Account's locale) to the **new** number. The person supplies the code (in person to Ops on a call, or in their app). The new number is **verified** only when the code is correct.
4.6.4 **Ops verification.** An Ops user records that they verified the person's identity, with a free-text note of how (what evidence is acceptable is **Pending**, NEW-M02-5; it is operating procedure, not software). Ops cannot approve a request they raised for an Account that is their own (4.4.8).
4.6.5 **Second approval.** If rule `identity.phone_change_second_approval` is `on` as of the business date, a second, different Ops user must approve. Initial value `off` (FDE-Default, **assumes** DEC-059 which names only Ops-assisted verification, pending client validation). For an Ops or Finance Account the second approval is always required (M02-P16).
4.6.6 **Apply**, in one transaction: replace the current phone (the old number is kept in phone history with end time), revoke all Sessions of the Account, write the audit entry (category `identity`: old number masked, new number masked, reason, actors), write the `PhoneChanged` event.
4.6.7 **After apply.** The previous number is sent a notice that the number was changed (`OtpSender`, registered template, M02-P8); failure to send does not undo the change. The change is **flagged for trial-abuse review** (DEC-059): M14 consumes `PhoneChanged` and owns the review; M02 keeps the flag with the history so Ops can see it.
4.6.8 `GetVerifiedIdentity(user)` returns for M14: current verified phone, time first verified, device IDs seen (with first and last seen), and the phone-change history (times and flags, no old numbers beyond what Ops permission allows). M14 decides what to do; M02 never blocks a trial.
4.6.9 **Refused cases:** new number already the current phone of another Account (no merge at launch, NEW-M02-6); new number equals the old; unverified new number; expired request; requester lacks permission; self-approval; missing second approval where required.
4.6.10 **Recovery of a lost phone with the same number** (new SIM, new device): the person signs in with OTP on the new device; nothing else is needed. A person who **keeps the number but lost control of it** (SIM theft) uses the Ops-assisted change to a new number; Ops may also suspend the Account first (4.11). **Risk:** a recycled number reaching a new owner while an old Account still uses it (R-M02-1).

### 4.7 Customer profile and locale ([BKL] I-03, NFR-07)
4.7.1 Profile fields: name and locale (English or Hindi). The phone is shown from the Account. Other fields (email, date of birth, photo) are **not specified** and are not stored. Adding them needs a requirement.
4.7.2 **Profile complete** (M02-P13): name, locale, at least one non-archived address. The flag is read by M06 (`GetProfile`).
4.7.3 **Locale** is per Account, settable by the person at any time, default per M02-P13. It is the language of all M02 screens, errors and SMS to that Account. M01 provides the framework (M01 4.7); the language of **notifications and cook-authored content** is G-34 and not decided here.
4.7.4 A Customer edits only their own profile. Ops may correct a profile with a reason (audited). Profile changes by anyone are audited (category `identity`) with before and after (names are personal data: the audit entry stores the change and the allow-list redaction applies, M01 4.3.4).
4.7.5 **Consent.** **Pending** (NEW-M02-12): terms of use and privacy notice acceptance, minimum age. If a terms version is configured as a technical setting, registration cannot complete without recording acceptance (version, time). No terms text is specified; until it exists the step is off and the launch-readiness note lists it.

### 4.8 Addresses ([BKL] I-03, FR-21, M02-P11)
4.8.1 A Customer may hold **several** addresses, each with: label, address lines, locality, pincode, optional delivery note, geocode (latitude, longitude, status Resolved, Unresolved, Pinned), status Active or Archived, and a version number.
4.8.2 **Geocoding** uses a maps port (INT-02, T18: geocoding only; adapter chosen at M08 spec). A failure or low-confidence result does not block saving: status Unresolved, and the person may drop a pin (status Pinned). Results are stored on the address, not re-queried on every read (`technology-stack.md` 6.5).
4.8.3 **Edit** creates a new version; earlier versions remain readable by Ops and by the owning module that snapshotted them. **Archive** hides an address from selection; it is never physically deleted (G-27 for erasure on request).
4.8.4 There is no "default address" in M02. The default address of a subscription or group is M06's (DEC-022). A Customer may mark one address as their **preferred**, used only to prefill screens (**Proposed**, part of M02-P11).
4.8.5 M02 does not check the service area (G-26). M04 provides `CheckServiceArea`.
4.8.6 Delivery note: free text, up to a technical-setting length, not translated. It is an input to M05's order snapshot and M08's drop instruction (FR-21; **assumes** DEC-030, pending client validation); it is not an instruction to the Rider that M02 shows.
4.8.7 `AddressChanged` is published for a new version or archive. Subscriptions and orders hold snapshots (ownership rule O7 analogue; M05 reservation snapshot, module-breakdown M05) and are **not** altered by an address edit. Whether a Customer's edit should prompt a change to an existing subscription is M06's design.

### 4.9 Dietary preferences and the vocabulary (FR-06, [BKL] I-03, M02-P10)
4.9.1 **Vocabulary.** The rule `diet.tag_catalogue` (owner M02; structured table; **launchCritical**) lists tags. Each tag has: stable tag ID, kind (**diet** such as Jain, or **allergen**), English label, Hindi label, active flag. Ops edits it through the Rules screen (M01) with effective dates. Tags are **retired by setting inactive, never removed**. Ops cannot create a rule key, but can add rows.
4.9.2 **Initial content.** The two diet tags named in the sources, **Jain** and **No onion/garlic** ([CALL] 00:01:29; [BKL] I-03), are a **Proposed seed**. The allergen list and any other diet category (for example vegetarian, non-vegetarian, egg) are **Pending** (NEW-M02-1; Q-M02-1) and are not seeded. Until at least one allergen entry exists the launch-readiness report fails this rule (M01 5.10).
4.9.3 **A Customer's preferences** are (M02-P20, structured identifiers only): `dietTagIds` (tags of kind diet), `allergenTagIds` (tags of kind allergen), one declared state for allergies (**Not answered**, **None**, **Has allergies**), and a free-text allergy or dietary note (not translated; passed through to the cook as written by M05's prep summary). "None" and "Not answered" are never treated alike; downstream modules must not treat "Not answered" as "no allergy".
4.9.4 Only tags that are **active as of today** may be newly selected. A retired tag a Customer already holds stays on their preferences and shows with its label until the Customer removes it.
4.9.5 A Member's preferences are the Member's own Account's (DEC-019); a Payer cannot edit another person's preferences (4.5.5).
4.9.6 A change publishes `DietPreferencesChanged` (IDs only). **What happens to subscriptions and orders already reserved or generated** (reservation snapshots, prep summaries already sent) is **not defined** (NEW-M02-4). M02 states only that the change is recorded with its business date and time so a later rule can use it, and that `GetDietPreferences` always returns the current state. This is a food-safety question and must be answered by the client before M05 and M06 are Approved.
4.9.7 M02 does not match customers to cooks or dishes. Matching, filters and warnings are M04's (`SearchCooks`, `CheckMenuCompatibility`).
4.9.8 **Structured contract (M02-P20).** `ListDietTags(onDate, kind?)` returns, per tag: `tagId`, `kind` (Diet or Allergen), English label, Hindi label, `active` as of the date. `GetDietPreferences(user)` returns: `dietTagIds[]`, `allergenTagIds[]`, `allergyState` (NotAnswered, None, HasAllergies), `note` (text or empty), `updatedAt` (business date and time). Invariants: the two ID sets are disjoint and every ID exists in the catalogue (retired IDs included); `allergyState` None implies `allergenTagIds` is empty; HasAllergies with an empty `allergenTagIds` is allowed only when `note` is non-empty. `DietPreferencesChanged` carries the user ID only (consumers call `GetDietPreferences`). Consumers that snapshot requirements (M06 into reservations, M05 into the order snapshot, M11 for replacement, M04 `CheckMenuCompatibility`) must snapshot the two ID sets, the allergy state and the note, and **not** a label or free text alone.

### 4.10 Rider onboarding and approval (FR-32 rider part, OR-05, [BKL] I-05, M-06 rider half)
**Assumes** riders are onboarded with Ops approval and documents, pending client validation (DEC-007). **Provisional** on the document list (G-18).

4.10.1 **Rider profile:** name (from the Account profile), phone (Account), status (the Rider role assignment status), documents, onboarding notes by Ops. Vehicle, address, emergency contact, pay and employment model are **not stored**: no source asks for them and employment model is open (G-19).
4.10.2 **Status** is the Rider role assignment status: Pending (invited, onboarding), Active, Paused, Deactivated (4.4). Transitions are made only by Ops (M02 decides, 4.4.5). A transition needs a reason and is audited.
4.10.3 **Documents.** Required types are the rule `rider.required_document_types` (owner M02; structured table: type code, English and Hindi label, mandatory yes or no, expiry-tracked yes or no; **launchCritical**; value **Pending**, G-18). The rule is a table so Ops can add types without a release. If the rule is NotSet, **Rider activation is refused** (fail closed, M01-P3). Ops can set an explicit **empty list** (a version with no rows) to mean "no documents required" and activation is then not blocked by documents; that is a deliberate act with a reason, audited.
4.10.4 **Document records.** One record per upload: Rider, type code, file reference in the `documents` area (M01 4.6.2), uploaded by (Rider or Ops on the Rider's behalf, audited), upload time, status (**Submitted**, **Verified**, **Rejected** with a reason), verified by and time, expiry date (set by Ops at verification if the type is expiry-tracked), and a link to the record it supersedes. A new upload of a type supersedes the previous one; no record is deleted.
4.10.5 **Activation precondition** (`ActivateRider`): the Rider assignment is Pending, and for the rule as of the business date, every mandatory type has a Verified, non-expired document; and the Ops actor is not the subject (4.4.8). Activation writes the status, audit, `RiderActivated` and `RiderStatusChanged` in one transaction.
4.10.6 **Pause, resume, deactivate:** Ops, with reason. Paused and Deactivated deny operational permissions (4.4.6). Tasks already assigned to the Rider are **not** handled here: M08 reads `GetRiderStatus` and decides (module-breakdown O11). `RiderStatusChanged` carries the new status and effective business date.
4.10.7 **Expiry.** A daily job registered with `Jobs` (name `rider.document_expiry_check`, schedule time a rule or technical setting, **Pending**, G-29 class) publishes `RiderDocumentExpired` once per document whose expiry date has passed. **No automatic status change**: Ops decides. Idempotent per (job, business date, document) (M01 4.5.11).
4.10.8 **Access to documents.** Documents are in the `documents` area (strictly private, signed URL, M01 4.6.2). Only Ops may request a signed URL; **every issuance is audited** (category `identity`: who, which document, when). Finance and Cooks cannot. Retention and deletion are open (G-27).
4.10.9 **Screens.** Rider onboarding form (Rider app: profile, upload, status). Ops: invitation list, rider approvals queue, rider detail with documents, activate or return or reject, pause, resume, deactivate. **Return for changes** (Ops gives a reason; status stays Pending) and **Reject** (status Deactivated with reason) are the two outcomes of review besides approval. These screens are M02's (ownership rule O9) and are reached from the admin app navigation (M15); the cook-side approvals screen is M03's ([BKL] M-06 is split, X-M02-1).

### 4.11 Account suspension and closure (M02-P18)
4.11.1 Ops may **suspend** an Account with a reason: all Sessions revoked, login refused (4.2.4), role assignments unchanged. Ops may reinstate. Both are audited and publish `UserStatusChanged`.
4.11.2 A Customer's closure and erasure of personal data on request are **not specified** (G-27). The spec states only that audit, ledger and rule data are never physically deleted (M01 6.4) and that identity data may need pseudonymisation rather than deletion; not decided.

### 4.12 Audit (NFR-03, M01 4.3)
4.12.1 Category `identity`. Entries written through `AuditService` in the **same transaction** as the change: role assignment and status changes; invitations; account suspension and reinstatement; phone change steps and outcome; Ops corrections of profile; document upload, verification and signed-URL issuance; Ops-initiated Session revocation; permission-catalogue load changes (version of the release).
4.12.2 Not audited (security log instead): OTP requests, failed verifications, throttling, denied permission checks. Successful logins are recorded on the Session record, not in the audit log.
4.12.3 Entries never contain OTPs, tokens, full phone numbers of third parties or document contents. Phone numbers appear masked (last four digits) in audit text. Redaction is by allow-list (M01 4.3.4).

### 4.13 Personal-data baseline (NFR-04)
4.13.1 Classification follows `architecture.md` 8.3: **identity and contact** (phone, name, addresses), **documents** (rider documents), and **audit**. Dietary and allergy data is treated as identity and contact data and additionally as health-related (**legal treatment Pending**, G-27).
4.13.2 **Visibility (M02-P17):**
| Data | Customer (own) | Ops | Finance | Cook | Rider |
|---|---|---|---|---|---|
| Phone | Yes | Full | Masked | Not by M02 | Not by M02 |
| Name | Yes | Yes | Yes | Per M05 prep summary | Per M08 task |
| Addresses and notes | Yes | Yes | No | No | Per M08 task |
| Diet and allergy data | Yes | Yes | No | Per M05 prep summary | No |
| Rider documents | n/a | Yes (audited) | No | No | Own, view status only |
Module-to-module calls (for example M06 reading `GetAddresses`) are internal and trusted; **each consuming module must expose only the fields its role needs** (M01 4.3.4).
4.13.3 Phone numbers and tokens are never written to application logs; logs carry the user ID and correlation ID only (M01 4.9.2).
4.13.4 Retention of OTP challenges, security log, Sessions, Devices and phone history is configurable and **Pending** (G-27). OTP challenges and used refresh tokens are purged on a short technical schedule.

### 4.14 Internationalisation (NFR-07)
**Assumes** English and Hindi at launch, extensible, pending client validation (DEC-006).
4.14.1 All M02 text (screens, validation errors, SMS templates, permission descriptions, diet tag labels, document type labels) is in the shared translation resources (M01 4.7). A new key without Hindi fails the build (M01-P7). Diet tag and document type labels are **rule data** with both languages required on save.
4.14.2 User-written values (names, address text, delivery note, allergy note) are data, not translated (M01 4.7.6).

### 4.15 Customer app shell and shared login (S-01)
4.15.1 M02 provides: the login flow component (phone entry, language choice, OTP entry, errors) reused by the four apps; the **customer app shell**: navigation with slots that other modules fill (Discover from M04, Subscriptions from M06, Skip and Pause from M07, Wallet from M09 and so on), language switch, profile, addresses, diet preferences screens, sign-out, role switch entry for people who hold other roles, and the route guard that sends an unauthenticated person to login and a person with no Customer role to "use as customer" (4.4.3).
4.15.2 The shell registers modules' navigation entries declaratively; it does not import other modules (DEC-050).
4.15.3 **Admin host (G-38).** The M01 Rules screen needs a signed-in Ops user in S1. M02 supplies the login, route guard and a minimal navigation slot for the admin audience; the full admin shell is M15 (S5). Whether to pull M-01 forward is the FDE's open decision (G-38). This spec assumes the minimal host is built with M02 in S1.
4.15.4 **Presentation constraints** (**Proposed**, M02-P14): shared accessible component library, Devanagari-capable fonts (NFR-07), large touch targets in the cook and rider builds (NFR-06, A-05). No navigation design is specified here.

### 4.16 Read-only queries for other modules (M02-P19, M02-P21; **FDE-Default, DEC-062 (X-19 ruled): assumes this, pending client validation** for the M13 operations)
4.16.1 **`ResolveRecipient(user)`** returns for one user ID: `exists`, `accountStatus` (Active or Suspended), `locale` (English or Hindi), `verifiedPhone` (full, normalised, current phone only), `roles` (list of role and status). It is the only channel contact M02 holds (phone); push tokens and channel preference belong to M13. Error `UnknownUser` when the ID does not exist. `ResolveRecipients(users)` is the batch form (technical maximum per call; one result or `UnknownUser` per ID). Allowed caller: **M13 only**. M02 does not decide whether to notify a Suspended Account; M13 does.
4.16.2 **`ListUsersByRole(role, status?, paging)`** returns user IDs and locale of Accounts holding the role with the given assignment status (default Active) whose Account is Active. Roles that may be listed: Ops, Finance, Cook, Rider. Listing the Customer role is refused (`RoleNotListable`): customers are never enumerated in bulk. Allowed caller: **M13 only** (alert audience and escalation).
4.16.3 **`GetDisplayNames(users)`** returns, per user ID, the display name (profile name) or empty, and nothing else (no phone, no address). Unknown IDs return empty with `known = false`. Technical maximum per call. Allowed callers: **M08, M12, M13, M15** (name display on Ops screens and tasks). It does not replace `GetProfile` for callers that need locale or status.
4.16.4 None of these operations writes, publishes an event or audits per call (volume); refused calls go to the security log. They are internal and trusted (4.13.2): the caller exposes only what its own role needs.

## 5. Workflows

### 5.1 Customer registers and signs in (happy path)
1. Person opens the customer app, chooses language, enters phone.
2. System normalises, applies rate limits, sends OTP through `OtpSender`.
3. Person enters code. System verifies.
4. No Account for the number: Account created, Customer Active, `UserRegistered` published (same transaction); consent recorded if configured. Existing Account: Session issued.
5. Person lands on the shell; completes name, an address and optional diet preferences, at their own pace.

**Exceptions:**
| Case | Result |
|---|---|
| Invalid or non-Indian number | Field error in the user's language; nothing sent |
| Rate limit reached | Localized message with retry time; others unaffected |
| Wrong code | Counter increments; after the limit the challenge is invalidated |
| Expired code | Rejected; person requests a new one |
| SMS send fails | Challenge cancelled; localized message; system alert |
| Account Suspended | Refused after verification, localized message |
| Two simultaneous verifications for a new number | One Account; one `UserRegistered` |
| Person has Cook role only and signs in to the customer app | Offered "use as customer" (4.4.3) |

### 5.2 Ops invites a Cook or Rider; first login
1. Ops opens Invitations, enters phone, role (Cook or Rider), reason; system stores Invitation or adds a Pending assignment to an existing Account; audit entry.
2. The person signs in to the cook or rider app (same OTP flow). After verification the Invitation is claimed: Account created if new; Role assignment Pending.
3. The person sees only onboarding screens (4.4.4). For a Cook, M03's onboarding; for a Rider, 5.6.

**Exceptions:** phone not invited and not registered: after verification "no access, contact Ops", no Account created in cook, rider or admin apps; Invitation expired or cancelled: same; number belongs to a Customer Account: role added to it, the person sees the new audience in role switch after approval path; Ops invites their own number for Rider: accepted, but activation is refused (self-approval, 4.4.8).

### 5.3 Role switch
A signed-in person with several roles chooses another app from the shell. System checks a role assignment for that audience that is not Deactivated; issues a Session for that audience and active role; no OTP. **Exceptions:** no assignment: refused; Account Suspended: refused; role Pending: switch allowed only into the onboarding screens (4.4.4).

### 5.4 Session refresh, expiry, logout, revoke
Access token expires: `SessionExpired`; client refreshes with the refresh token; a new token pair is issued; the previous refresh token is valid for the grace period. Refresh token expired or Session revoked: `SessionRevoked` or `Unauthenticated`: login again. Sign-out: current Session revoked. Sign out everywhere: all Sessions revoked. Ops revoke: all Sessions revoked; audit entry. **Rider offline:** see 4.3.7.

### 5.5 Phone change (Ops-assisted)
1. A person contacts Ops (or requests in the app while signed in). Ops creates the request or the person's request appears in Ops' queue.
2. System sends OTP to the new number; the person provides it; the new number is verified.
3. Ops records identity verification with a note; if required (rule on, or Ops or Finance Account) a second Ops approves.
4. One transaction: phone replaced, history row, all Sessions revoked, audit, `PhoneChanged`.
5. The previous number is notified. M14 reviews the flag (DEC-059).

**Exceptions:** see 4.6.9; Ops tries to approve own request: refused; new number verified but the person never reaches Ops: request expires; second approver absent: request waits and expires.

### 5.6 Rider onboarding, approval, pause
1. Rider signs in (5.2), completes name, sees the required document list for the business date (rule), uploads photos of documents (compressed on device). Ops may upload on the Rider's behalf.
2. Ops sees the rider in the approvals queue, opens each document (audited), marks Verified (with expiry date where tracked) or Rejected (reason).
3. When all mandatory types are Verified, Ops activates (`ActivateRider`). Status Active; events published.
4. Later: Ops pauses, resumes or deactivates with a reason (4.10.6).

**Exceptions:** rule NotSet: activation refused with a localized message (launch-readiness item); a mandatory type missing or expired: refused with the list; Rider uploads while Active: allowed; a new unverified upload does not change status; Ops tries to activate own account: refused.

### 5.7 Customer edits profile, addresses, diet preferences
Customer opens the screen, edits, saves; validation; one transaction with audit and event (`AddressChanged` or `DietPreferencesChanged`); screen shows new state. **Exceptions:** retired tag newly selected: rejected; geocode fails: saved Unresolved, pin offered; two devices edit at once: second save rejected as stale (version number carried, as in M01 5.1).

### 5.8 Permission check
Every protected request: `Authenticator` resolves the principal (4.3.6 codes), `PermissionChecker` applies 4.5.2. Module code never reads role or ownership data directly.

### 5.9 Ops manages staff and suspends an account
Ops adds an Ops or Finance role to an Account (invitation as 5.2 with audience admin) with a reason; another Ops user must be the actor if the subject is themselves (4.4.8). Suspend and reinstate as 4.11.

### 5.10 First seed
Seed migration creates the first Ops Account and Role assignment Active (4.4.9) and loads the initial rule versions for M02 keys that have a non-Pending value (`identity.phone_change_second_approval`, `diet.tag_catalogue` with the two named tags) with reason "initial". Pending rules stay NotSet (M01 5.11).

## 6. Data entities and key constraints

### 6.1 Entities owned by M02
Conceptual, not table definitions.

| Entity | Key fields | Constraints |
|---|---|---|
| Account | user ID, status, locale, created at, preferred address | User ID opaque, not derived from personal data |
| PhoneIdentity | user, phone (normalised), verified at, valid from, valid to | At most one current row per user; **unique current phone across Accounts** |
| RoleAssignment | user, role, status, reason, set by, set at | Unique (user, role); history rows insert-only |
| Invitation | phone, role, invited by, status, expires at, claimed by | One open Invitation per (phone, role) |
| OtpChallenge | phone, purpose (login, phone change), code hash, expires at, attempts, status | Used once; never stores the code |
| SecurityLogEntry | time, phone hash, device ID, outcome | Insert-only; no OTP |
| Session | user, audience, active role, device ID, issued, last used, expires, refresh token hash, revoked at, revoked by, reason | One audience per Session |
| Device | device ID, user, first seen, last seen | Not used to block login |
| Profile | user, name | |
| Address | address ID, user, version, label, lines, locality, pincode, delivery note, geocode status, lat, lon, status | Versions insert-only; no physical delete |
| DietPreference | user, tag IDs, allergy state, free-text note, updated at | Allergy state Not answered, None or Has allergies |
| PhoneChangeRequest | account, old phone, new phone, initiator, reason, new-number verified, Ops verification note, approvals, status, expires at | New phone not current phone of another Account at apply time |
| ConsentRecord | user, document version, accepted at | Only if a terms version is configured |
| RiderDocument | rider user, type code, file reference, uploaded by, status, verified by/at, expiry, supersedes | No delete; superseded kept |
| RiderOnboardingNote | rider user, Ops user, text, time | Insert-only |
| PermissionDefinition | code, module, roles, ownershipScoped, resource type, onboarding, readOnlyWhenSuspended | Loaded from code at startup; startup check fails if a role assignment grants an unknown permission |

Rule keys owned by M02 are in M01's store (section 4.1.9 catalogue additions, section 12): `rider.required_document_types`, `diet.tag_catalogue`, `identity.phone_change_second_approval`.

### 6.2 Invariants the database must enforce
1. One current verified phone per Account, and a current phone belongs to at most one Account (unique partial index on the current phone).
2. (user, role) unique in RoleAssignment.
3. An OTP challenge is single-use.
4. A document record is never updated except status fields and never deleted; Address versions are insert-only.
5. A user ID never equals or encodes a phone number.
6. One Account may not approve itself: recorded actor and subject differ on every approval row (check constraint).

### 6.3 Events published
Event names are Proposed (architecture P6). Payloads carry IDs only.
| Event | When | Main consumers | Note |
|---|---|---|---|
| `UserRegistered` | New Account created | M14, M13 | In module-breakdown section 5 |
| `RoleChanged` | Role assignment created or status changed | M15, M13 | In module-breakdown section 3 |
| `RiderActivated` | Rider becomes Active | M08 (informational), M13, M15 | In module-breakdown section 3 |
| `RiderStatusChanged` | Rider paused, resumed, deactivated | M13, M15 | **New**, Proposed (M02-P15). M08 learns of the current status by calling `GetRiderStatus`, never from the event |
| `RiderDocumentExpired` | Document expiry date passed | M13, M15 | **New**, Proposed |
| `PhoneChanged` | Phone change applied | M14, M13, M15 | **New**, Proposed |
| `DietPreferencesChanged` | Preferences changed | M06, M13 | **New**, Proposed. NEW-M02-4 |
| `AddressChanged` | Address version created or archived | M06 | **New**, Proposed |
| `UserStatusChanged` | Account suspended or reinstated | M13, M15 | **New**, Proposed |

## 7. Interfaces

### 7.1 Provided (called by other modules)
| Interface | Operations | Called by |
|---|---|---|
| Auth ports (M01) | `Authenticator.resolve`, `PermissionChecker.check` (implemented here) | API layer of all modules |
| `CurrentUser` | principal as in 4.5.7 | All |
| `GetProfile(user)` | name, locale, phone (full), status, profile-complete flag, role assignments | M04, M06, M08, M09, M12, M13, M14, M15 |
| `GetAddresses(user)` | addresses with current version, geocode, delivery note, status; also by address ID and version | M04, M06, M08, M14 |
| `GetDietPreferences(user)` | `dietTagIds`, `allergenTagIds`, allergy state, note, updatedAt (4.9.8) | M06, M04 |
| `ListDietTags(onDate, kind?)` | tags with `tagId`, kind, labels, active flag (4.9.8) | M03, M04, M06 |
| `GetVerifiedIdentity(user)` | per 4.6.8 | M14 |
| `GetRiderStatus(user)`, `ListActiveRiders()` | status and list for assignment | M08 |
| `ActivateRider(user, reason)` (Ops use case) | per 4.10.5 | Ops screen |
| `InviteUser(phone, role, reason)` (Ops use case) | per 4.4.2 | Ops screen; **M03** for cook onboarding start |
| `SetRoleStatus(user, role, status, reason)` | Cook role only for callers other than M02 | **M03** only |
| `RevokeSessions(user, reason)` | Ops, M03 on Cook deactivation if required | Ops screen, M03 |
| Role and ownership helpers | permission registration at startup (`RegisterPermissions`) | All modules |
| `ResolveRecipient`, `ResolveRecipients`, `ListUsersByRole`, `GetDisplayNames` | per 4.16 and 7.1.1 | M13 (first three); M08, M12, M13, M15 (`GetDisplayNames`). **FDE-Default, DEC-062 (X-19 ruled): assumes this, pending client validation** for M13's three |

### 7.1.1 Final signatures added or fixed after the cross-spec audit
Parameters in order. All are synchronous reads; errors are machine-readable codes. Callers other than those listed are refused (permission catalogue with module identity, M02-P7).
| Operation | Parameters | Returns | Errors | Allowed callers |
|---|---|---|---|---|
| `GetProfile` | `user` | `user`, `name` (may be empty), `locale`, `phone` (full), `accountStatus`, `profileComplete` (bool), `roles[{role, status}]` | `UnknownUser` | M04, M06, M08, M09, M12, M13, M14, M15 |
| `GetAddresses` | `user`, optional `addressId`, optional `version` | list of `{addressId, version, label, lines, locality, pincode, deliveryNote, geocodeStatus, lat, lon, status, preferred}` | `UnknownUser`, `UnknownAddress` | M04, M06, M08, M14 |
| `GetDietPreferences` | `user` | `dietTagIds[]`, `allergenTagIds[]`, `allergyState`, `note`, `updatedAt` | `UnknownUser` | M04, M06 |
| `ListDietTags` | `onDate`, optional `kind` (Diet or Allergen) | list of `{tagId, kind, labelEn, labelHi, active}` | `NotConfigured` if the rule is NotSet | M03, M04, M06 |
| `ResolveRecipient` | `user` | `exists`, `accountStatus`, `locale`, `verifiedPhone`, `roles[{role, status}]` | `UnknownUser` | M13 (**FDE-Default, DEC-062 (X-19 ruled): assumes this, pending client validation**) |
| `ResolveRecipients` | `users[]` | one `ResolveRecipient` result or `UnknownUser` per ID | `BatchTooLarge` | M13 (same ruling) |
| `ListUsersByRole` | `role`, optional `status` (default Active), `paging` | page of `{user, locale}` | `RoleNotListable` (Customer), `InvalidPaging` | M13 (same ruling) |
| `GetDisplayNames` | `users[]` | per ID `{user, known, displayName}` | `BatchTooLarge` | M08, M12, M13, M15 |
| `GetVerifiedIdentity` | `user` | per 4.6.8 (current verified phone, first verified time, device IDs with first and last seen, phone-change history with flags) | `UnknownUser` | M14 |
| `GetRiderStatus` | `user` | status, effective business date | `UnknownUser`, `NotARider` | M08 |
| `ListActiveRiders` | none | user IDs of Riders with status Active | none | M08 |
Events: no event payload changed. `DietPreferencesChanged` carries the user ID only (4.9.8).

### 7.2 Called by M02
**M01 only** (`ConfigService`, `AuditService`, `Clock`, `EventPublisher`, `Idempotency`, `Jobs`, `FileStorage`, `Translations`, auth ports registry). Time only through `Clock`; rule values only through `ConfigService`; working days through `CalendarService` if needed (not needed by this spec). External adapters: `OtpSender` and a maps port. M02 does **not** call M13 (M02-P6) and does not call M03, M04, M06 or any business module.

### 7.3 Screens
Customer app shell and login; profile, addresses, diet preferences; sessions and sign-out; phone-change request. Rider app onboarding screens. Admin app: invitations, role administration, rider approvals queue and detail, phone-change queue, account suspension, security and session view. All in English and Hindi. Layouts belong to a later plan.

### 7.4 External adapters
SMS provider through `OtpSender` (INT-04; T15, R-11); geocoder through a maps port (INT-02, T18); object storage through M01 `FileStorage` (INT-05).

## 8. Non-functional requirements

Targets are **Proposed**; no number has been given by the client or decided (architecture 12). Sizing basis: **assumes** 50 cooks and 2,000 subscribers, pending client validation (DEC-001), so about 2,100 Accounts plus riders and staff.

| Attribute | Target (Proposed) | Requirement |
|---|---|---|
| Login | OTP request accepted and handed to the SMS adapter in under 1 second of backend time; verification under 500 ms (95th percentile); delivery speed depends on the provider (V4) | NFR-04, architecture 12 |
| Permission check | One indexed read per request; no cache at launch (T10) | NFR-04 |
| Revocation | Effective on the next request | NFR-04 |
| Morning peak | Sessions mostly refreshed rather than re-OTP'd; OTP load is spread, not tied to the morning window | NFR-05 |
| Security | No OTP, token or full phone in logs or audit; OTP hashed; rate limits per phone and device; production refuses test OTP configuration | NFR-04 |
| Audit | Every identity change has an entry in the same transaction | NFR-03 |
| Availability | M02 outage blocks login for all roles: login is on the critical path of S1 (R-11). Existing Rider sessions keep working offline on the device | NFR-01 |
| Language | Every M02 screen, error and SMS template in English and Hindi | NFR-07 |
| Accessibility and low data | Large controls and Devanagari fonts in cook and rider builds (A-05) | NFR-06 |
| Constraint | React, NestJS, PostgreSQL, modular monolith; four apps with the rider as PWA (**assumes** DEC-002, 003, pending client validation) | NFR-09 |

## 9. Open gaps

| ID | Gap | Effect on this spec |
|---|---|---|
| G-35 | Phone change, multi-role, shared phones (Q33) | Section 4.6 and 4.4 are **Provisional**, built on DEC-059. Shared phones not supported (4.1.5) |
| G-30 | What a group payer or member may see | 4.5.5: default deny; rule key owned by M06 |
| G-18 | Cook and rider document list | 4.10.3: configurable rule, NotSet blocks rider activation |
| G-27 | Data protection, retention, hosting, erasure | 4.11.2, 4.13.4: retention configurable; erasure not specified; allergy data legal treatment open |
| G-26 | Service area | 4.8.5: M02 does not validate area |
| G-34 | Language of cook content and notifications | Excluded (4.7.3); OTP SMS language is the login choice |
| G-38 | Admin shell sequencing | 4.15.3: minimal admin host assumed with M02 in S1 |
| G-19 | Rider employment model | 4.10.1: no pay or employment fields |
| G-29 | Times (job schedule) | Expiry job time Pending |
| R-11 | SMS registration lead time | Blocks login for all roles; templates fixed early (4.2.11) |
| **NEW-M02-1** | Diet categories beyond Jain and no onion/garlic; allergen list | 4.9.2: catalogue seeded with two tags only; launchCritical |
| **NEW-M02-2** | Cook and rider onboarding entry (invitation or self-application) | M02-P1: invitation only |
| **NEW-M02-3** | Allowed role combinations | M02-P3: none forbidden except self-approval |
| **NEW-M02-4** | Allergy or diet change after reservation or order generation | 4.9.6: event only; policy to M05 and M06 specs; client answer needed |
| **NEW-M02-5** | Evidence Ops needs before a phone change; second approver; stronger re-authentication for Ops and Finance | 4.6.4, 4.6.5: note field; rule off; no re-OTP on role switch |
| **NEW-M02-6** | Two Accounts for one person (new phone already belongs to another Account) | 4.6.9: refused; no merge |
| **NEW-M02-8** | What a Deactivated Cook or Rider may still see (earnings, statements) | 4.4.6: flag per permission; Pending |
| **NEW-M02-12** | Terms, privacy notice acceptance, minimum age | 4.7.5: step off until text exists |
| X-10 | [BKL] estimates low | M02 scope is wider than 44 draft hours; re-estimate after Approval |
| **X-M02-1** | [BKL] I-04 and M-06 mix M02 and M03 scope | I-04 split (sign-in, role: M02; profile, documents, approval: M03); M-06 split (rider: M02; cook: M03) |
| **X-M02-2** | module-breakdown 2.2 places rider document verification in M03; M03 depends on M02 | M02-P12: rider documents in M02 |
| **X-M02-3** | module-breakdown 3 (M02 Calls) says SMS "through M13 or a port"; M13 is never called by business modules (1.1) | M02-P6: port only |
| **X-19** | M13 calls M02 `ResolveRecipient` and `ListUsersByRole`; they did not exist and module-breakdown 1.1 has no edge M13 to M02 | M02-P19: added as read-only operations, **FDE-Default, DEC-062 (X-19 ruled): assumes this, pending client validation** |
| Q33, Q-M02-n | Client questions | Section 12 |

## 10. Acceptance criteria

Each is testable. "Fixed clock" means the test supplies `Clock`. SMS uses the in-memory `OtpSender` fake. Tests run against a real PostgreSQL.

| ID | Criterion | Covers |
|---|---|---|
| AC-01 | Phone inputs "98765 43210", "+91 9876543210" and "09876543210" resolve to one normalised number and one Account; a non-Indian or malformed number is rejected with a field error in English and in Hindi and sends nothing | 4.1.3, M02-P5 |
| AC-02 | Request then verify with the fake: a Session is issued; the stored challenge holds a hash only (a database scan finds no clear code); a second verify with the same code fails | 4.2.2, 4.2.3 |
| AC-03 | Wrong code five times invalidates the challenge; a correct code afterwards fails; a code verified after the validity period (fixed clock) fails; thresholds come from technical settings | 4.2.5 |
| AC-04 | Exceeding the per-phone, per-device or per-address limit returns a rate-limit error with a retry time; another phone and another device are unaffected; after the cooldown (fixed clock) a request succeeds; there is no permanent lock | 4.2.5, M02-P5 |
| AC-05 | The OTP request response for a phone with an Account and for one without is identical in shape; "no access" for the cook, rider and admin apps appears only after verification | M02-P5, 4.2.4 |
| AC-06 | Starting the service in the production configuration with a test-number list or a fixed OTP fails the startup check; in staging a listed test number accepts the fixed code and an unlisted number does not | 4.2.7 |
| AC-07 | First verification in the customer app creates one Account with Customer Active and one `UserRegistered` event; 20 simultaneous verifications for the same new number create one Account and one event | 4.1.4, 5.1 |
| AC-08 | A second Account cannot be given a phone that is the current phone of another Account even when application checks are bypassed (database rejects) | 4.1.2, 6.2 |
| AC-09 | Ops invites a number as Rider: the Invitation exists; the person's first verification in the rider app yields a Rider assignment Pending; rider-operational permissions are denied, onboarding permissions allowed; an invite for a number that already has an Account adds a Pending assignment to it | 4.4.2, 4.4.4 |
| AC-10 | Permission check by role assignment status: Active allows, Pending allows only `onboarding`, Paused and Deactivated deny except `readOnlyWhenSuspended` | 4.4.6, 4.5.2 |
| AC-11 | A user who is the subject cannot activate, approve, assign a role to, or approve a phone change for their own Account (rejected, and database check rejects a forged row) | 4.4.8, M02-P2, 6.2 |
| AC-12 | A customer-audience token is rejected on an admin endpoint; role switch for a person holding Customer and Cook issues a cook-audience Session without OTP; the switch is refused when there is no assignment or the Account is Suspended | 4.3.2, 4.3.3 |
| AC-13 | Expired access token returns `SessionExpired` and refresh succeeds; the previous refresh token still works inside the grace period and fails after it; after Ops revocation the next request returns `SessionRevoked` | 4.3.4 to 4.3.6 |
| AC-14 | Sign-out everywhere revokes every Session of the Account; the other device's next request fails with `SessionRevoked` | 4.3.5 |
| AC-15 | Rider offline: with the clock past access-token expiry, a request returns `SessionExpired` (not a destructive error); after refresh the same request succeeds; after revocation the code is `SessionRevoked` and a stub client keeps its queue | 4.3.7 |
| AC-16 | Suspending an Account revokes its Sessions, login is refused after verification with a localized message, and reinstating restores login; `UserStatusChanged` published once for each; audit entries exist | 4.11, 4.2.4 |
| AC-17 | `PermissionChecker` with a stub `OwnershipPolicy`: owner allowed, non-owner denied; an ownership-scoped permission with no registered policy is denied | 4.5.2, 4.5.3, M02-P7 |
| AC-18 | With no M06 policy registered, one Customer cannot read another Customer's profile, addresses or diet data; Ops can; with a stub policy granting a Payer the member's name only, only the name is returned | 4.5.5, 4.5.6, G-30 |
| AC-19 | Phone change, happy path: request, new-number OTP verified, Ops verification note, apply. Afterwards: same user ID, new current phone, old number in history, all Sessions revoked, one `PhoneChanged` event, one audit entry (numbers masked), notice sent to the old number through the fake | 4.6, 5.5 |
| AC-20 | Phone change refused for each of: new number belongs to another Account; new number not verified; request expired (fixed clock); requester without permission; Ops approving their own request; second approval missing when the rule is `on`; staff Account approved by the same Ops user | 4.6.9, M02-P16 |
| AC-21 | `GetVerifiedIdentity` returns the current verified phone, first verified time, device IDs with first and last seen, and the phone-change history flag; a stub subscriber for `PhoneChanged` receives it once when delivered twice | 4.6.8 |
| AC-22 | Wallet, subscription and trial identifiers keyed by user ID in a stub consumer are unchanged after a phone change; a static check finds no module entity keyed by phone number | 4.1.1, 6.2 |
| AC-23 | Profile complete is false until name, locale and one non-archived address exist; locale defaults to the login language; a change by Ops carries a reason and is audited | 4.7, M02-P13 |
| AC-24 | A Customer can save several addresses; editing creates version 2 and version 1 stays readable; archiving hides it from selection; no physical deletion; a failed geocode saves the address as Unresolved and a pin sets Pinned; `AddressChanged` is published for edit and archive; a stale concurrent edit is rejected | 4.8 |
| AC-25 | Preferences: only active catalogue tags can be selected; a retired tag already held is retained and displayed; "None" and "Not answered" are distinct states returned as such; `DietPreferencesChanged` is published once per change | 4.9 |
| AC-26 | The vocabulary is a rule: an Ops change with a future effective date adds a tag; a tag without an English or Hindi label is rejected; `ListDietTags(onDate)` returns the tags active on that date | 4.9.1, M01 4.1 |
| AC-27 | Rider activation: refused when the document rule is NotSet; refused when a mandatory type is missing, Submitted, Rejected or expired; allowed with all Verified or with an explicit empty list; publishes `RiderActivated` and `RiderStatusChanged` with audit in one transaction (a forced failure rolls all back) | 4.10.3, 4.10.5 |
| AC-28 | Rider documents are stored in the `documents` area; a signed URL is issued only to Ops and each issuance writes an audit entry; Finance and Cook requests are refused; a new upload supersedes and the old row remains; an upload by Ops on the Rider's behalf is recorded as such | 4.10.4, 4.10.8 |
| AC-29 | Pause, resume and deactivate a Rider with reasons: `GetRiderStatus` and `ListActiveRiders` reflect them immediately; operational permissions are denied while Paused or Deactivated; `RiderStatusChanged` published | 4.10.6 |
| AC-30 | The expiry job publishes `RiderDocumentExpired` once per expired document, re-running the same business date publishes nothing new, and no status changes automatically | 4.10.7 |
| AC-31 | Every identity change listed in 4.12.1 has an audit entry written in the same transaction (forced failure rolls back both); a log and audit scan after seeded sentinel OTP, token and phone values finds none of them in clear | 4.12, NFR-04, M01 AC-27 |
| AC-32 | Finance sees phone masked and no addresses or diet data; Ops sees full values; a Rider and a Cook can read none of M02's customer data through M02 permissions | 4.13.2, M02-P17 |
| AC-33 | Every M02 screen, error and SMS template renders in English and Hindi; the OTP SMS uses the language chosen at login; a diet tag or document type saved without Hindi is rejected | 4.14, 4.2.11 |
| AC-34 | Customer shell: unauthenticated user is redirected to login; another module's navigation entry registered declaratively appears without M02 importing that module; a Cook-only person offered "use as customer" gains Customer Active with one action; in staging an Ops user signs in to the admin host and reaches the Rules screen (G-38 minimal host) | 4.15 |
| AC-35 | Boundary check: M02 imports only M01 public interfaces; resolving ownership goes through the M01 registry; no call to M03, M13 or any business module; no use of the system clock | 7.2, DEC-050, M01 AC-22 |
| AC-36 | Seed: first Ops Account created from the deployment secret, not present in the repository; running the seed twice creates no duplicate; Pending M02 rules stay NotSet; initial non-Pending versions carry reason "initial" | 4.4.9, 5.10 |
| AC-37 | Concurrency: two simultaneous phone-change applications for the same Account result in one change; two Ops activations of the same Rider result in one activation and one event | 6.2, 4.10.5 |
| AC-38 | With a terms version configured, registration cannot complete without recording acceptance (version, time); with none configured the step is skipped and the launch-readiness note lists it | 4.7.5 |
| AC-39 | `ResolveRecipient` returns locale, current verified phone, role statuses and account status for an existing user and `UnknownUser` otherwise; after a phone change it returns the new phone; a call from a module other than M13 is refused; the call writes no audit entry and no event | 4.16.1, M02-P19 |
| AC-40 | `ListUsersByRole(Ops)` returns only Accounts with an Active Ops assignment and Active Account status, paged; Suspended or Paused users are absent; `ListUsersByRole(Customer)` is refused with `RoleNotListable`; only M13 may call | 4.16.2 |
| AC-41 | `GetDisplayNames` for 50 IDs including one unknown returns 50 results in one call with the unknown marked `known = false`; it returns no phone or address; a batch over the technical maximum is refused; a call from M05 is refused | 4.16.3 |
| AC-42 | `GetDietPreferences` returns the two disjoint ID sets, allergy state and note; saving an ID in both sets, an unknown ID, `None` with allergen IDs, or `HasAllergies` with no allergen ID and an empty note is rejected; `ListDietTags(onDate, Allergen)` returns only allergen tags active on that date; a tag ID is never reused after retirement | 4.9.8, M02-P20 |
| AC-43 | The permission catalogue permits `GetProfile` only for M04, M06, M08, M09, M12, M13, M14, M15 and `GetAddresses` only for M04, M06, M08, M14; any other module call is refused (call-graph test) | 7.1.1, M02-P21 |

## 11. Traceability

| Source or requirement | Spec section | Acceptance |
|---|---|---|
| DEC-004, [BKL] I-01, INT-04 | 4.2, 4.3, 4.15 | AC-01..06, 13..15 |
| DEC-005, [BKL] I-02 | 4.4, 4.5 | AC-09..12, 17, 18 |
| FR-06, [BKL] I-03 | 4.7 to 4.9 | AC-23..26 |
| FR-32 (rider), OR-05 (rider), DEC-007, [BKL] I-04 (account part), I-05, M-06 (rider) | 4.4, 4.10 | AC-09, 27..30 |
| DEC-059, G-35 | 4.1, 4.4, 4.6 | AC-07, 12, 19..22 |
| DEC-043, BR-11 | 4.3.8, 4.6.8 | AC-21 |
| G-30, DEC-019, DEC-020 | 4.5.5 | AC-18 |
| NFR-07, DEC-006 | 4.14, 4.2.11 | AC-33 |
| NFR-04 | 4.2.3, 4.12, 4.13 | AC-02, 31, 32 |
| NFR-03 | 4.12 | AC-31 |
| NFR-01 (rider), DEC-032 | 4.3.7 | AC-15 |
| DEC-050 | 7.2, 4.5.3 | AC-35 |
| [BKL] S-01, G-38 | 4.15 | AC-34 |
| DEC-047 (rule keys) | 4.9.1, 4.10.3, 4.6.5 | AC-26, 27, 20 |
| Audit item 10, X-19 (M13 reads) | 4.16, 7.1.1, M02-P19 | AC-39..41 |
| Audit item 14 (structured diet IDs), FR-06 | 4.9.8, M02-P20 | AC-42 |
| Audit items 22, 25 (`group.visibility` owner; `GetProfile` callers) | 4.5.5, 7.1.1, M02-P21 | AC-18, 43 |

## 12. Approval

### 12.1 Changes to other documents proposed by this spec (apply only after approval)
| # | Document | Change |
|---|---|---|
| C-1 | module-breakdown section 3 (M02) | `CurrentUser(roles, ownerships)` becomes `CurrentUser(roles, statuses, locale, audience)`; ownerships are answered by modules' registered policies. Add provided interfaces `InviteUser`, `SetRoleStatus`, `ListDietTags`, `GetVerifiedIdentity`, `GetRiderStatus`, `ListActiveRiders`, `RevokeSessions`. Replace "SMS adapter through M13 or a port" with "`OtpSender` port" |
| C-2 | module-breakdown section 5 | Add events `RiderStatusChanged`, `RiderDocumentExpired`, `PhoneChanged`, `DietPreferencesChanged`, `AddressChanged`, `UserStatusChanged` |
| C-3 | module-breakdown 2.1, 2.2 | Re-map [BKL] I-04 (account part M02, rest M03) and M-06 (rider M02, cook M03). Move "rider document verification" from M03 to M02 |
| C-4 | M01 spec 4.1.9 catalogue | Add `rider.required_document_types`, `diet.tag_catalogue`, `identity.phone_change_second_approval` (owner M02), `group.visibility` (owner M06) |
| C-5 | glossary | Add Account, Role assignment, Session, Audience, Invitation |
| C-6 | `technology-stack.md` section 2 | T3, T4, T5, T9, T15 settled as in M02-P14 |

### 12.2 Registers
New gaps NEW-M02-1..6, 8, 12; conflicts X-M02-1..3; assumptions and risks R-M02-1, R-M02-2 below; client questions Q-M02-1..6. To be entered in the registers by the FDE (this spec does not edit them).

New risks: **R-M02-1** a recycled or abandoned phone number reaches a new owner while the old Account (wallet balance, addresses) still uses it; mitigation: Ops-assisted change only, notice to the old number, Ops suspend; no automatic expiry of accounts (not decided). **R-M02-2** one shared office network address exhausts the per-address OTP limit for many people at once; mitigation: per-address limit is high and separate from per-phone and per-device; tune from staging data.
New assumption: **A-M02-1** Indian (+91) mobile numbers only at launch (extends A-07).

New client questions: **Q-M02-1** Besides Jain and no onion/garlic, which diet categories (vegetarian, non-vegetarian, egg) and which allergens must customers be able to choose? **Q-M02-2** Do cooks and riders only join when Ops invites them, or may they apply on their own? **Q-M02-3** What proof does Ops accept before changing a customer's or cook's phone number, and should two people approve? **Q-M02-4** If a customer adds an allergy after subscribing, which already reserved or prepared meals must change, and who tells the cook? **Q-M02-5** May one person be both Ops (or Finance) and a cook or rider? **Q-M02-6** Is there a terms and privacy text customers must accept, and a minimum age?

| Item | State |
|---|---|
| FDE review | **Pending. Stop here for review** |
| M02-P1..P21 | Proposed; to be approved, changed or rejected by the FDE |
| Technology items T3, T4, T5, T9, T15 | Proposed; settled by approval of this spec (M02-P14) |
| New events and interfaces (section 6.3, 7.1) | Proposed; add to module-breakdown on approval |
| Client validation | Not started. Every flagged item above is unvalidated |
| After approval | Update `docs/05-traceability/matrix.md`; record decisions; apply 12.1; then M03 |

### 12.3 Changes after cross-spec audit (2026-12-17)
Source: `_cross-spec-audit.md` items 10, 14, 22, 25. Only this spec was edited here; callers align to the table in 7.1.1.
| Audit item | Change in M02 | Status |
|---|---|---|
| 10 (X-19) | Added read-only `ResolveRecipient`, `ResolveRecipients`, `ListUsersByRole` (M13 only) and `GetDisplayNames` (M08, M12, M13, M15); section 4.16; M02-P19; AC-39..41 | **FDE-Default, DEC-062 (X-19 ruled): assumes this, pending client validation** for the new edge M13 to M02. If DEC-062 is reversed, remove 4.16.1 and 4.16.2 and M13 takes locale and contact from event payloads |
| 14 | Diet and allergen data exposed as tag IDs in two disjoint sets; `ListDietTags` takes optional `kind` and returns `tagId`; contract in 4.9.8; M02-P20; AC-42. Callers snapshot IDs, not text | Proposed (M02-P20) |
| 22 | `group.visibility` stays owned by M06 (M06 defines key and type); M02 only reads it through registered policies (4.5.5) | Ownership unchanged; wording clarified |
| 25 | `GetProfile` callers are M04, M06, M08, M09, M12, M13, M14, M15; `GetAddresses` adds M14 (7.1, 7.1.1); M02-P21; AC-43 | Proposed (M02-P21) |

Rule keys owned by M02 are unchanged: `rider.required_document_types`, `diet.tag_catalogue`, `identity.phone_change_second_approval`. Event payloads are unchanged. New proposals M02-P19..P21 and conflict X-19 are to be entered in the registers by the FDE.
