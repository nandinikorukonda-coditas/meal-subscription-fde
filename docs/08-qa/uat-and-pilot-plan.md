# UAT and pilot plan

Purpose: define user acceptance testing at each client checkpoint and in S6, who signs, and how the pilot (S7) is monitored and judged.
Status: Proposed, not client-validated.

Sources: `implementation-plan.md` sections 4 (S6, S7), 5.3 (gates), 6.1 (CP1..CP5), [BKL] Q-06..Q-09, G-36, Q34. Nothing is client-validated. Who the client decision-maker is, and the weekly slot, is not agreed ([BKL] D-01, R-10): **every sign-off role below is Pending until the client names the person.** Roles, not names.

## 1. Two kinds of acceptance

| Kind | When | What is shown | What "accept" means |
|---|---|---|---|
| Checkpoint review (CP1..CP5) | Before the stage that depends on a default | Decisions and, from S2 on, working slices | The client validates or changes an FDE-Default or User-Decision. Status changes only via FDE recording (CLAUDE.md rule 1): a client "yes" becomes Confirmed-Client after ingest |
| UAT (S6) | After end-to-end passes in staging | The real flow, run by real cooks, riders, Ops and Finance users | Blocking issues are fixed; the user group agrees the flow is usable ([BKL] Q-06) |

A demo is not an acceptance until the answer is recorded in the registers.

## 2. UAT per client checkpoint

| CP | Timing (implementation-plan 6.1) | Questions (priority list) | UAT / demo content | Test input from QA | Signer role (Pending) |
|---|---|---|---|---|---|
| CP1 | End of S0, before wave 2 specs and S2 | Q1..Q8, Q23, Q31; Q21, Q22, Q25 | No software. Walk-through of wallet, cutoff, commission, refund formula, group model, GST and wallet rules as worked examples with numbers (paper scenarios) | Worked examples derived from the draft AC for money (M09 AC-16, AC-19, AC-20) so the client confirms the numbers a test would later assert | Client decision-maker; Finance adviser for money items |
| CP2 | Before S3 build | Q9..Q11, Q26..Q30 | Capacity and renewal rules as scenarios (last slot, full date, all-or-nothing reservation, group member exit) | Capacity scenarios from M05 AC-01..AC-12; M06 exit scenarios | Client decision-maker; Ops |
| CP3 | Before S4 build | Q15, Q17, Q24, Q27 | Delivery policy, box rules, rider model, redirect timeline, delivery deadline. Optionally a clickable rider prototype and the V1 result | V1 result; offline script outline | Client decision-maker; Ops pilot lead; a rider representative |
| CP4 | Before S5 build | Q12, Q13, Q19, Q20, Q32 | Replacement flow, compensation tiers, alert list, who approves rule changes. Working S3/S4 slice in staging (subscribe, pay in sandbox, reserve, deliver, charge) | Scenario scripts for S2, S6, S7 | Client decision-maker; Ops; Finance |
| CP5 | Before S6 and S7 | Q14, Q16, Q18, Q34, Q33 | Trial, referral, ratings, onboarding documents, pilot definition and transition plan | Trial eligibility scenarios (S5) | Client decision-maker; Ops pilot lead |

Each checkpoint has an entry in `questions-for-client.md`; QA does not add questions directly (see README, Proposed register entries).

## 3. S6 UAT ([BKL] Q-06)

Preconditions: end-to-end subscribe, deliver, payout passes in staging (Q-02); security findings closed or accepted (Q-04); load result reviewed (Q-05); V1 and the field test passed; training drafts exist.

| Group | Participants | Scripts (Proposed) | Pass |
|---|---|---|---|
| Cooks | Pilot cooks | Onboard, publish menu and price, set capacity, mark leave, see tomorrow's meals, mark ready, mark unavailable, read weekly statement, in Hindi and English | Core tasks done without help; no blocking issue |
| Riders | Pilot riders | Day of pickups and deliveries on own phone, offline in a poor-network spot, restart app, sync, handle a failed delivery, record box return | No lost or duplicated mark; Pending/Synced/Rejected understood |
| Customers | A small friendly set | Browse, subscribe individually and as a group, pay, skip, pause, redirect, complain, exit group | Flow completes; wallet figures understood |
| Ops | Ops users | Alerts, manual reassign, override with reason, change a rule with effective date, replacement fallback, reports | Alerts appear before customer calls (S6) |
| Finance | Finance users | Reconciliation view, refund approval, payout run release, month-end report, exports | Figures tie to the rupee (FIN-04) |

Rules:
1. Scripts are written from Approved specs and the success criteria; each script cites the ACs and S-criteria it exercises (`UAT-S6-nn`).
2. Defects found are classified per `defect-management.md`; UAT feedback that is a new wish is a requirement change, not a defect.
3. Real money is not used. Sandbox or fake adapters only (money and legal gate, implementation-plan 5.3).

## 4. Sign-off

| Sign-off | Signer (role, Pending names) | Evidence |
|---|---|---|
| CP decision recorded | Client decision-maker | Ingested answer; new or updated register entries |
| Module test sign-off | QA lead and FDE | Module test specification sign-off section |
| S6 UAT acceptance | Client decision-maker, Ops pilot lead, Finance lead, a cook and a rider representative | UAT report: scripts run, issues, resolution, residual accepted issues |
| Gate approvals (money and legal, offline, alert, rollback, pilot) | As implementation-plan 5.3; money gate needs Finance and legal adviser | Gate checklist in `entry-exit-criteria.md` |
| Release to production | Engineering lead and FDE; client informed | Rollback plan and manual fallback present |

## 5. Pilot (S7)

All items **Proposed**; pilot size, length, cohort steps and transition plan are Pending (G-36, Q34). No numbers are invented here.

| Topic | Plan |
|---|---|
| Entry | All gates in implementation-plan 5.3 passed: spec, decision, money and legal, offline, alert, rollback, pilot. Staging validation done ([BKL] Q-07) |
| Scope | A small first group (size Pending) with the manual process kept as fallback |
| Daily review ([BKL] Q-09) | Orders vs deliveries, wallet charges vs delivered meals, daily reconciliation difference, alerts raised and handled, sync rejections, failed jobs, complaints |
| Exit (implementation-plan S7, Proposed) | Every success criterion S1..S9 holds in production data for a stated run of working days (length Pending); reconciliation differences zero or explained; no cook over-allocated; no unreconciled money; Ops handled problems from alerts |
| Stop rule (Proposed) | Pause cohort growth on: any over-allocation, any unreconciled money, any lost rider mark, or repeated sync rejections without cause. Decision by FDE with the client decision-maker |
| Pilot defects | Same severity scale; Sev 1 and 2 reviewed the same day (`defect-management.md`) |
| Feedback loop | Pilot findings update registers first, then specs (CLAUDE.md rule 7) |

## 6. Pending items that block parts of this plan

| Item | Effect |
|---|---|
| Client decision-maker and weekly slot (D-01, R-10) | No signer can be named; checkpoints may slip |
| Pilot size, run length, cohort steps, transition (G-36, Q34) | Pilot exit cannot be dated |
| Pilot cooks and riders availability and device models | UAT participants and device lab unknown |
| Finance and legal adviser (G-17, G-33) | Money and legal gate cannot be signed |
| Training and runbooks owner ([BKL] Q-08, OR-06) | UAT readiness |
