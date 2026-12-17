# Requirements Register

Source codes: CALL = transcript (with timestamp), REF = reference doc (section/gap), BKL = backlog task. Status per CLAUDE.md. "Dec" = decision-log ID that shaped it. Module column = owning module.

## Functional
| ID | Requirement | Module | Source | Status | Dec |
|---|---|---|---|---|---|
| FR-01 | Customer discovers cooks nearby with diet filters and ratings | M04/M06 | CALL 00:00:44; BKL S-02 | Confirmed-Client (need) | DEC-009 |
| FR-02 | Monthly subscription paid in advance | M06/M09 | CALL 00:00:44 | Confirmed-Client | DEC-024, 033 |
| FR-03 | Skip a day | M07 | CALL 00:00:44 | Confirmed-Client | DEC-025..027 |
| FR-04 | Pause and resume for holidays | M07 | CALL 00:00:44 | Confirmed-Client | DEC-028 |
| FR-05 | Redirect today's meal to another address | M07 | CALL 00:00:44 | Confirmed-Client | DEC-025 |
| FR-06 | Dietary preferences (allergy, Jain, no onion/garlic) | M02/M04 | CALL 00:01:29 | Confirmed-Client | |
| FR-07 | Shared subscription (flatmates/family) | M06 | CALL 00:01:29 | Confirmed-Client (existence) | DEC-019 |
| FR-08 | Group contains independent member subscriptions | M06 | REF Gap1,4 | User-Decision | DEC-019 |
| FR-09 | Payer separate from meal-receiving members; per-member allocation | M06/M09 | REF Gap2 | User-Decision | DEC-020 |
| FR-10 | Member leaves without affecting others | M06 | REF Gap3 | FDE-Default | DEC-021 |
| FR-11 | Cook publishes weekly menu (fixed meal per day) | M04 | CALL 00:01:51 | Confirmed-Client | DEC-011 |
| FR-12 | Cook sets daily capacity (with date override) | M05 | CALL 00:01:51 | Confirmed-Client | DEC-015 |
| FR-13 | Cook sets own per-meal prices | M04 | CALL 00:02:27 | Confirmed-Client | DEC-013 |
| FR-14 | Cook marks unavailable or books advance leave | M03/M11 | CALL 00:02:14 | Confirmed-Client (need) | DEC-008 |
| FR-15 | Automatic cook replacement | M11 | CALL 00:02:14, 00:02:27 | Confirmed-Client (need) | DEC-040 |
| FR-16 | Daily order generation (subscriptions, skips, pauses, holidays) | M05 | REF 9.5; BKL O-01 | Proposed | DEC-018 |
| FR-17 | Capacity-aware allocation, never exceed | M05 | CALL 00:01:51 | Confirmed-Client | DEC-015,016 |
| FR-18 | Multi-kitchen pickup and drop before lunch | M08 | CALL 00:02:44 | Confirmed-Client | DEC-029 |
| FR-19 | Rider app offline with later sync | M08 | CALL 00:02:44, 00:03:12 | Confirmed-Client (need) | DEC-032 |
| FR-20 | Proof of delivery | M08 | REF 2.4; BKL R-04 | FDE-Default | DEC-030 |
| FR-21 | Reception-handoff drop instructions | M08 | CALL 00:02:44 | Confirmed-Client | DEC-030 |
| FR-22 | Steel box tracking | M08 (was M10) | CALL 00:02:44 | Confirmed-Client (need) | DEC-039 |
| FR-23 | Free trial, one per person | M14 | CALL 00:03:21..36 | Confirmed-Client | DEC-043 |
| FR-24 | Referral reward | M14 | CALL 00:03:21 | Confirmed-Client (reward undecided) | DEC-044 |
| FR-25 | Compensation for late/wrong/missing food | M12 | CALL 00:03:36 | Confirmed-Client | DEC-041 |
| FR-26 | Complaint workflow (evidence, investigation, fault) | M12 | REF Gap12 | FDE-Default | DEC-041 |
| FR-27 | Ratings; fair exposure for new cooks | M14/M03 | CALL 00:03:53 | Confirmed-Client (principle) | DEC-009,045 |
| FR-28 | Ops console: dashboard, manual reassign/override, approvals | M15 | CALL 00:04:37; BKL M-02..06 | Confirmed-Client (need) | DEC-046 |
| FR-29 | Proactive alerts before customer calls | M13/M15 | CALL 00:04:08 | Confirmed-Client | DEC-042 |
| FR-30 | Customer sees meal status through delivery | M08/M15 | BKL S-10 | Proposed | |
| FR-31 | Customer wallet, refunds, invoices | M09 | BKL S-12 | FDE-Default | DEC-033,035 |
| FR-32 | Cook/rider approval, pause, deactivation | M02/M03/M15 | BKL M-06 | User-Decision | DEC-007,010 |
| FR-33 | Notifications (push, SMS, WhatsApp) | M13 | BKL N-01..03 | FDE-Default | DEC-042 |
| FR-34 | Reports and analytics | M15 | REF section 6 | FDE-Default | DEC-046 |

## Business rules
| ID | Rule | Source | Status | Dec |
|---|---|---|---|---|
| BR-01 | Skip/pause/redirect allowed if told in time | CALL 00:00:44 | Confirmed-Client (value pending) | DEC-025 |
| BR-02 | Cutoff exists because cooks buy ingredients early | CALL 00:01:06 | Confirmed-Client | |
| BR-03 | Cutoff not very strict; sick-day exception | CALL 00:01:09 | Confirmed-Client (principle) | DEC-026 |
| BR-04 | Customer pays only for what they get | CALL 00:01:19 | Confirmed-Client | DEC-033 |
| BR-05 | Never assign beyond capacity | CALL 00:01:51 | Confirmed-Client | DEC-015 |
| BR-06 | Lunch guaranteed every working day | CALL 00:02:04 | Confirmed-Client | DEC-017,018 |
| BR-07 | Dabba does not control cook prices | CALL 00:02:27 | Confirmed-Client | DEC-013 |
| BR-08 | Price changes affect future periods only | BKL C-03 | User-Decision | DEC-012 |
| BR-09 | Cooks paid weekly | CALL 00:02:27 | Confirmed-Client | DEC-034 |
| BR-10 | Commission on every meal | CALL 00:03:21 | Confirmed-Client (rate pending) | DEC-034 |
| BR-11 | One free trial per person | CALL 00:03:36 | Confirmed-Client | DEC-043 |
| BR-12 | Party at fault bears compensation cost, fairly | CALL 00:03:36,53 | Confirmed-Client | DEC-041 |
| BR-13 | No automatic charge to cook/rider without investigation | REF Gap12 | FDE-Default | DEC-041 |
| BR-14 | Good cooks more orders, new cooks get a chance | CALL 00:03:53 | Confirmed-Client | DEC-009 |
| BR-15 | Leaving member's refund goes via payer; settlement tracked separately | REF Gap3 | FDE-Default | DEC-021 |
| BR-16 | Delivery days Mon-Fri minus public holidays | | User-Decision | DEC-018 |
| BR-17 | Lunch only | | User-Decision | DEC-014 |

## Non-functional
| ID | Requirement | Source | Status | Dec |
|---|---|---|---|---|
| NFR-01 | Rider app offline-first; idempotent sync | CALL; REF 7.1 | Confirmed-Client (need) | DEC-002,032 |
| NFR-02 | Concurrency-safe capacity booking | REF 2.3 | Proposed | DEC-016 |
| NFR-03 | Audit log for money, orders, overrides | REF 7.1 | Proposed | |
| NFR-04 | Protect personal/payment data | REF 7.1 | Proposed | |
| NFR-05 | Scale: 50 cooks / 2,000 subscribers; morning peak | CALL 00:04:33 | User-Decision | DEC-001 |
| NFR-06 | Cook app simple, mobile-first, low-data | BKL C-01 | Assumption | A-05 |
| NFR-07 | English + Hindi, extensible | BKL I-06 | User-Decision | DEC-006 |
| NFR-08 | CI/CD, 3 environments, monitoring | BKL F-02,03,08 | Proposed | |
| NFR-09 | Stack React + NestJS + PostgreSQL; web apps + rider PWA | | User-Decision | DEC-002,003 |
| NFR-10 | Business rules are runtime configuration: versioned, effective-dated, audited, Ops-editable without a release | BKL F-06, M-07 | FDE-Default | DEC-047 |

## Operational
| ID | Requirement | Source | Status |
|---|---|---|---|
| OR-01 | Replace WhatsApp coordination with workflows/alerts | CALL 00:04:08 | Confirmed-Client |
| OR-02 | Alerts: cook cancel, late pickup/delivery, capacity risk, failed payment, box overdue | REF Gap15 | FDE-Default |
| OR-03 | Ops fallback when no cook accepts reassignment | BKL O-06 | FDE-Default |
| OR-04 | Daily meal and delivery cycle | REF 9.5 | Proposed |
| OR-05 | Cook/rider onboarding with documents and ops approval | BKL I-04,05 | User-Decision |
| OR-06 | Training, runbooks, pilot monitoring | BKL Q-08,09 | Proposed |

## Financial
| ID | Requirement | Source | Status | Dec |
|---|---|---|---|---|
| FIN-01 | Advance payments | CALL | Confirmed-Client | DEC-033 |
| FIN-02 | Weekly cook payouts | CALL | Confirmed-Client | DEC-034 |
| FIN-03 | Commission per meal | CALL | Confirmed-Client (rate pending) | DEC-034 |
| FIN-04 | Month-end reconciliation to the rupee | CALL 00:04:17 | Confirmed-Client | DEC-037 |
| FIN-05 | Refunds for skips and failed deliveries | BKL P-04 | FDE-Default | DEC-027,031,035 |
| FIN-06 | Compensation entries with fault share | BKL P-05 | FDE-Default | DEC-041 |
| FIN-07 | Member-level allocation of group payments | REF Gap2 | User-Decision | DEC-020 |
| FIN-08 | Double-entry append-only ledger | BKL P-02 | FDE-Default | DEC-037 |
| FIN-09 | Daily ledger-vs-gateway reconciliation | BKL P-08 | FDE-Default | DEC-037 |
| FIN-10 | Failed/duplicate payment handling | REF Gap11 | FDE-Default | DEC-036 |
| FIN-11 | Tax (GST) and prepaid-balance regulation | | Pending | G-17 |

## Integration (all Proposed; none selected)
INT-01 Payment gateway incl. refunds/payouts; INT-02 Maps/routing; INT-03 SMS, push, WhatsApp; INT-04 Phone OTP (SMS); INT-05 Object storage (photos/documents); INT-06 Cook bank/UPI details; INT-07 Finance export.

## User-specific
UR-C1 Customer: skip, pause, redirect, diet, addresses, status, rating. UR-C2 Group member: own profile, cook, price, schedule, skips, balance (FDE per DEC-019). UR-K1 Cook: menu, capacity, prices, prep summary with allergy notes, mark ready, mark unavailable, earnings. UR-K2 Cook: accept/decline reassignment in a time limit (DEC-040). UR-R1 Rider: multi-kitchen route, offline, pending/synced state, handoff notes, issue reporting. UR-O1 Ops: early visibility, reassign, override, approve compensation. UR-F1 Finance: balanced books across advances, refunds, payouts.
