# Assumptions and Risks

## Assumptions
| ID | Assumption | Basis |
|---|---|---|
| A-01 | "permission on every meal" means commission | Transcription error in [CALL] 00:03:21 |
| A-02 | "writers"=riders, "paws"=pause, "home books"=home cooks, "the bar"=Dabba | Auto-transcription |
| A-03 | Role of each caller (Aniruddha founder, Rahul ops, Mitul delivery, Shatakshi finance) | Inferred from what they said |
| A-04 | Price changes apply to future periods only (BR-08) | [BKL] C-03; now DEC-012 |
| A-05 | Cook app must be simple, low-data | Cooks likely older, non-technical |
| A-06 | "fifty" refers to cooks | 2,000/15 = 133 meals/cook is implausible; DEC-001 |
| A-07 | Market is India: currency INR, single time zone (IST), Indian public-holiday calendar, GST and Indian data-protection law may apply | Inferred from "ghar ka khana", Hindi (DEC-006), rupee amounts in [REF], GST in G-17. No source states the country or city |
| A-08 | One meal per subscription per working day (a member wanting two meals is not modelled; a family is a group of members, DEC-019) | Inferred; no source states quantity per day. Capacity sizing and ledger design use it |
| A-09 | Delivery tracking means order status only (picked up, on the way, delivered). No live GPS tracking of riders at launch | [CALL] and [REF] ask for status and proof; [BKL] S-10 is status. No source asks for a live map. If the client wants a live map it is a new requirement |

| A-11 | Indian (+91) mobile numbers only at launch | Inferred from A-07; M02 spec |
| A-12 | The Ops console has tens of concurrent users, not hundreds | No source; M15 spec |
| A-13 | Cooks and riders consent to SMS and WhatsApp through Ops at onboarding | To be verified (G-69); M13 spec |
| A-14 | Only the member, not the payer, may skip, pause or redirect; a redirect has no fee; a pause covers reserved dates only | M07 spec; no source |
| A-15 | Box overdue days are counted in working days with first-in-first-out matching of issues and returns | M08 spec; no source |
| A-10 | One holiday calendar serves the whole service area at launch (no per-region calendars) | Inferred; service area undefined (G-26). Public holidays differ by state in India (to be verified) |
| A-16 | A QA role exists on the team, with an offline-capable engineer and a device lab available. Team is unknown | docs/08-qa/README; implementation-plan section 2 |

## Risks
| ID | Risk | Mitigation |
|---|---|---|
| R-01 | Many FDE defaults taken as decided | Decision log labels; questions-for-client; CLAUDE.md rule 3 |
| R-02 | Group payments/refunds create liability on money held for others | Legal/client check; separate settlement states |
| R-03 | Prepaid wallet may carry regulatory obligations | Ask legal/finance (G-17) |
| R-04 | iOS PWA background sync is limited; offline rider app may be unreliable | Technical spike; field test in IT-park basement (BKL Q-03) |
| R-05 | Capacity reserved for whole period may block cooks from lowering capacity | Capacity-change and slot-release rules set as FDE-Defaults (DEC-054, DEC-055); confirm with client (Q26, Q29) |
| R-06 | Cook attrition from charge-backs | No auto charge-back (DEC-041) |
| R-07 | Month-end reconciliation errors repeat | Double-entry ledger, daily reconciliation |
| R-08 | WhatsApp Business approval lead time | Start provider setup early |
| R-09 | Backlog estimates low vs real scope | Re-estimate after specs (X-10) |
| R-10 | Call ended early; launch date/budget unknown | Follow-up call |
| R-11 | Phone OTP (DEC-004) is the only login. SMS sender/template registration (e.g. India DLT rules, to be verified) may take weeks and block login for every role | Verify requirement and start provider onboarding early; same lead-time class as R-08 |
| R-12 | Payment-provider onboarding (business verification, KYC) may take weeks; payments are built first (DEC-038), so it sits on the critical path | Start onboarding early; build against a sandbox first |
| R-14 | Holiday list not maintained: slots are reserved for every working day of a whole period (DEC-016), so a missing or late holiday entry creates reservations, prices and orders for days nobody will cook | Calendar "covered through" marker that callers can check; Ops reminder; decide the short-notice policy (G-37, Q35) |
| R-13 | Rework: stages that build checkout, capacity and wallet before the client validates DEC-016, DEC-019, DEC-033 and the cutoff may have to be changed | Hold the client call before wave 2 specs and before Stage 3 build; keep rules in configuration (DEC-047); keep ledger options open (architecture P2); record each reversal as a new DEC- entry |
| R-15 | A recycled phone number reaches a new owner while the old account still uses it | Ops-assisted phone change, trial-abuse review (M02) |
| R-16 | One shared office network address exhausts the per-address OTP limit | Limits per phone and per device; tune per address (M02) |
| R-17 | A payout-destination change after approval is a fraud vector | Verification before payout, audit (M03, M09) |
| R-18 | An Ops user who is also a cook could influence their own approval | Rule: nobody approves their own role (M02-P) |
| R-19 | A wrong or missing allergen declaration harms a customer | Cook declaration, Ops spot checks, legal review of labels (G-48) |
| R-20 | Month-aligned price changes may leave cooks underpriced for up to a month after costs rise | Notice rule; client answer (G-46) |
| R-21 | Fault confirmation by Ops can leave holds stuck on failed deliveries | Unreviewed-failure alert (M08) |
| R-22 | A 40-meal cook outage produces many replacement cases and offers at once | Gradual case opening within a horizon (M11) |
| R-23 | Read models drift under at-least-once delivery; the cutoff reminder time drifts from the cutoff rule | Resync job; derive reminder from cutoff (M15, M13) |
| R-24 | Trial or referral false positives from shared flats and devices | Ops review (M14) |
| R-25 | Daily-cycle logic concentrates in M06 (hold job, renewal windows, low-balance warnings) | Review X-15 ruling; keep jobs separate and idempotent |
| R-26 | Lateness detection depends on rules whose values are Pending (G-26, G-29) | Alerts off until set; launch-readiness check |
| R-27 | S1 start slips because hosting, repo host and CI are undecided (G-21, G-27), blocking AC-24 and AC-25 | Decide provisioning items P-01..P-04 in S0 (docs/09-devops/provisioning-checklist); stay provider-neutral until then |
| R-28 | A single-region launch cannot meet the Proposed recovery time in a region outage | Accept with manual fallback, or keep backups in a second region (G-27, G-76) |
| R-29 | The staging copy for the restore drill holds real personal data (data-protection exposure) | Restricted access and destruction after the drill, or drill on synthetic data (G-77) |
| R-30 | A production release during the operating window harms the daily lunch promise | Release freeze rule once G-29 times exist (G-83) |
| R-31 | Alert response depends on a small team; one engineer on duty is a single point of failure | Named secondary, decided with G-78 |
| R-32 | Contract tests cannot be completed while cross-spec audit items are open, so integration defects surface late | Fix the audit before approving specs |
| R-33 | Concurrency and offline defects are probabilistic; one green run gives false confidence | Repeated and randomised runs (docs/08-qa/non-functional-testing) |
| R-34 | Load and security testing sit in S6, after money and capacity code is built; late findings could reopen T7 | Validation V2 early; consider earlier load slice |
| R-35 | UAT signers unknown (R-10 widened), so the S6 UAT and pilot gate cannot be signed | Q57; G-89 |
| R-36 | Producer events without recipient references mean notifications are silently dropped (counted "unaddressable" by M13) | Add references to the producers' payloads before M13 is approved (G-101) |
