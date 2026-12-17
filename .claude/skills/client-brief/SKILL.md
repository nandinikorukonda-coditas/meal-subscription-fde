---
name: client-brief
description: Generate a one-page agenda for the next Dabba client call from the registers: every unvalidated FDE-Default, User-Decision and Pending gap, prioritised, with the current assumption beside each question. Use when the user says "client brief", "prepare for the client call", "agenda for the next call" or "what do we ask the client".
---

# /client-brief [call date or label]

Read `CLAUDE.md` first and follow its rules and status vocabulary.

## Steps
1. **Read** `docs/02-registers/decision-log.md`, `gap-tracker.md`, `questions-for-client.md`, `conflicts.md` and `assumptions-risks.md`.
2. **Collect the items to raise** (skip anything Confirmed-Client with Client validated = Y):
   - Pending gaps,
   - FDE-Default decisions (Client validated = N),
   - User-Decision items (Client validated = N) that change money, scope or the customer promise,
   - open conflicts (X-) and risks that need a stakeholder answer.
3. **Prioritise** into three groups:
   - **A. Blocking:** launch date and budget, scale, payment model, cutoff and who bears cook cost, commission and payout, refund formula, group model scope, tax and wallet regulation.
   - **B. Needed before the related module is specced:** the rest, ordered by module dependency (M01 to M15).
   - **C. Field work and data requests** (cook and rider shadowing, WhatsApp exports, finance sheets, box inventory).
4. **Write one line per question** in this form:
   `Q-nn | Question (plain language, no jargon) | Our current assumption | Why it matters | Who should answer | Refs (DEC-/G-/X-)`
   Phrase questions so a non-technical stakeholder can answer yes/no or pick a number. Address the person best placed to answer (Aniruddha for policy, Rahul for ops, Mitul for delivery, Shatakshi for finance); note roles are inferred.
5. **Write the file** to `docs/02-registers/client-brief-<date or label>.md` with: purpose, attendees to invite, a suggested time-boxed agenda, the grouped questions, an "assumptions we are working on" list so the client can correct them, and a blank "Answers recorded" column for notes. Keep it to roughly one to two pages; if there are more than about 20 questions, move group B overflow to a "next call" list.
6. **Sync** `docs/02-registers/questions-for-client.md` so it matches (same IDs, no duplicates).
7. **Report** to the user: the file path, counts per group, and the three questions that would unblock the most work.

## After the call
Do not update decisions from the brief. Ask the user to run `/ingest` on the new transcript or notes so answers are cited and statuses change with a source.

## Guardrails
- Do not present FDE-Defaults as agreed. Always label them "our working assumption".
- Do not include internal reasoning, other stakeholders' private comments, or personal details beyond names and roles already in the sources.
- Do not change any register status; this skill only reads registers and writes the brief and the questions list.
- The brief is meant for the client: keep tone neutral and do not mention Claude or internal tooling.
