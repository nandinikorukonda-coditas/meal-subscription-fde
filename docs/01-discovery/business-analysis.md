# Dabba: Business Analysis

**Status: Approved by the user (FDE) on 2026-12-17.** Approval covers the analysis, not client validation. Decisions made after the first report are in `docs/02-registers/decision-log.md`. Where this file and the registers differ, the registers win.

Sources: [CALL] discovery transcript (.docx), [REF] reference document, [BKL] Phase 1 backlog (.csv). See `docs/00-sources/`. The "conversation CSV" named in the original brief is actually the .docx transcript; the only CSV is the backlog (conflict X-06).

## 1. Project overview
Dabba is a subscription marketplace for home-cooked lunches. Home cooks (aunties, retired people) publish a fixed daily menu, set per-meal prices and a daily capacity. Customers (office workers, students, flatmates, families) subscribe monthly and prepay. Riders collect from several kitchens and deliver before lunch. Dabba earns a commission per meal and pays cooks weekly.

Problems from the call: cooks have no way to sell; cooks were overloaded in the pilot (two lost); cook unavailability handled by manual calls; steel boxes lost; rider app hangs without network; offices restrict riders to reception; free trial reused four times; cook/rider blame each other; ops learns of issues from customers via WhatsApp; month-end books off.

Objectives: reliable lunch every working day; customers pay only for what they get; never exceed cook capacity; cooks keep price control and weekly pay; fair compensation with the at-fault party bearing the cost; fair exposure for new cooks; proactive ops visibility; books tally to the rupee.

Scale (DEC-001, user decision): 50 cooks, 2,000 subscribers. The call is ambiguous ("fifteen cooks, two thousand", then "fifty").

## 2. Stakeholders and roles
Callers (roles inferred): Aniruddha (founder), Rahul (ops lead), Mitul (delivery), Shatakshi (finance), Vandith (FDE). System roles: Customer, Cook, Rider, Ops, Finance (DEC-005). Applications: Customer, Cook and Admin as responsive web apps; Rider as an offline-first PWA (DEC-002). Detail in `stakeholders.md`.

## 3. Requirements
Complete register with IDs, sources and statuses: `docs/02-registers/requirements.md` (functional FR-, business rules BR-, non-functional NFR-, operational OR-, financial FIN-, integration INT-, user-specific UR-). Key principle: a requirement is Confirmed-Client only if a stakeholder said it in a source.

## 4. Business workflows
1. Individual subscription: register, pick cook, validate capacity, pay into wallet, activate, daily order generation, delivery, charge per delivered meal.
2. Group subscription (proposed model, DEC-019/020): create group, members join, each picks cook and preferences, capacity checked per cook, payments allocated per member, orders generated per member, pickups coordinated per kitchen and destination.
3. Member leaves (FDE-Default, DEC-021): stop future meals, calculate consumed value and unused balance, inform payer, track settlement separately.
4. Cook unavailable (DEC-008, 040, 017): report or advance leave, find compatible replacement with capacity, price rule, cook accept/decline, ops fallback, refund plus compensation if none.
5. Daily cycle: active subscriptions, working-day/skip/pause rules, per-cook quantities, pickup tasks, rider assignment, tracking, ledger update.
6. Skip, pause, redirect with cutoff (DEC-025..028).
7. Complaint and compensation (DEC-041).
8. Weekly payout and month-end reconciliation (DEC-034, 037).
9. Steel box lifecycle (DEC-039).
10. Trial and referral (DEC-043, 044).

## 5. Discussion and decision history
Summary only. Full trail is in the decision log and gap tracker.
- The group subscription is mentioned once in [CALL] ("flat mates take one subscription together many times, or a family", 00:01:29). Different cooks per member, payer separation, member exit and refund calculation come only from [REF] and the follow-up analysis. They are User-Decision or FDE-Default, never Confirmed-Client.
- Skip cutoff: stakeholders agreed it should not be strict, but the cook's ingredient cost ("who pays for the sabzi") was left unanswered.
- Capacity: hard limit confirmed; mechanics decided by the user (DEC-015, 016).
- Payment: "advance" and "pay only for what you get" conflict; resolved by FDE default as a prepaid wallet charged per delivered meal (DEC-033).
- Refund example in [REF] (Rs 2,640, 10 meals at Rs 120, Rs 1,440 remaining) is illustrative only.

## 6. Gap analysis
Gap tracker: `docs/02-registers/gap-tracker.md` (G-01..G-24). Conflicts: `conflicts.md` (X-01..X-10). Assumptions and risks: `assumptions-risks.md`.
Main areas: missing rules (cutoff, commission, refund formula, compensation amounts, GST, box charges), exceptions (cook cancels late, payer leaves, offline sync conflicts, festival days), financial risks (money held for group members, prepaid wallet regulation), technical dependencies (payment provider, WhatsApp approval, offline PWA limits on iOS).

## 7. Module breakdown (14 active modules; M10 retired, DEC-049)
| # | Module | Type |
|---|---|---|
| M01 | Platform Foundation and Rules Config | Foundational |
| M02 | Identity and User Management | Foundational |
| M03 | Cook Management | Foundational |
| M04 | Menu and Pricing | Foundational |
| M05 | Capacity and Meal Allocation | Core |
| M06 | Group and Subscription Management | Core |
| M07 | Skip, Pause and Redirect | Dependent |
| M08 | Delivery and Container Management (includes former M10, DEC-049) | Dependent |
| M09 | Payment and Financial Management | Core |
| M10 | (retired, merged into M08, DEC-049) | n/a |
| M11 | Cook Replacement | Dependent |
| M12 | Complaint and Compensation | Dependent |
| M13 | Notification and Alerts | Cross-cutting |
| M14 | Trial, Referral and Ratings | Dependent |
| M15 | Ops Console and Reporting | Top layer |

## 8. Module dependencies
M01 -> M02 -> M03 -> M04 -> M05, with M05, M06 and M09 tightly coupled (checkout needs capacity and wallet; charging needs delivery status). Payments are built before checkout (DEC-038). M07 depends on M05/M06 and M08 on M05 (dependency rules: DEC-050); M11 on M05, M03, M04, M09; M12 on M08, M09; M14 on M02, M06, M09. M13 consumes events from all modules. M15 reads from everything.

## 9. Pending business questions
Prioritised list with current assumptions: `docs/02-registers/questions-for-client.md`.

## 10. Next steps
1. Hold a follow-up client call using the questions list; validate FDE defaults.
2. Field work: shadow a cook and a rider, collect WhatsApp exports and finance sheets.
3. Write project-level documents in `docs/03-project/` (project spec, architecture, technology stack, module breakdown, overall plan), flagging unvalidated assumptions.
4. Write module specs in dependency order (M01-M04, then M05/M06/M09, then the rest) using `templates/module-spec.md`.
5. No application code until a module spec is Approved.
