---
name: gap-review
description: Walk through open Dabba gaps for one module (or all modules in order) by asking the user one question at a time, then record each answer in the decision log and gap tracker. Use when the user says "gap review", "ask me the gaps", or names a module like M07 to review.
---

# /gap-review [module id or name | all]

Read `CLAUDE.md` first and follow its rules and status vocabulary. Argument examples: `M07`, `payments`, `all` (default: the first module in M01..M15 order that still has open gaps).

## Steps
1. **Find the gaps.** Read `docs/02-registers/gap-tracker.md`, `decision-log.md`, `questions-for-client.md` and `conflicts.md`. Select the target module's gaps whose status is Pending, FDE-Default awaiting review, or User-Decision the user wants to revisit. Also include relevant conflicts (X-).
2. **Tell the user** how many questions the module has, then ask **one question at a time** with AskUserQuestion (2 to 4 options). For each question:
   - give the source context in one sentence (CALL timestamp, REF gap, BKL task),
   - put the recommended option first and mark it "(Recommended)",
   - always include a "Not decided" option that records Pending.
3. **Record each answer immediately:**
   - the user picks an option or types their own: add a DEC- entry with status **User-Decision**,
   - the user says to proceed with recommendations (delegates): record **FDE-Default**, not User-Decision,
   - the user says "client confirmed" or cites a stakeholder statement: **Confirmed-Client**, with the source,
   - "Not decided" or an unclear reply: keep **Pending**; if the answer is ambiguous, state your interpretation to the user and continue.
   Continue DEC- numbering from the last entry. "Client validated" is N unless the answer cites a stakeholder.
4. **Update the registers:** `decision-log.md`, the matching row in `gap-tracker.md`, `questions-for-client.md` (add every non-confirmed item with the current assumption), and `requirements.md` or `conflicts.md` where the answer changes a status.
5. **Summarise** at the end of the module: decisions made (by type), still-Pending items, new gaps discovered, and the next module with its question count. Ask whether to continue.

## Guardrails
- One question per turn. Do not bundle.
- Never describe an FDE-Default as confirmed or as a client decision.
- Do not change earlier decisions unless the user asks; if an answer contradicts one, show both and ask which stands.
- Do not write specs or code during a gap review.
- If the user asks how many modules or questions remain, answer first, then continue.
