# Dabba – FDE Operating Rules

This repo is an FDE (Forward Deployed Engineer) workspace for the Dabba project. Its job is to turn business conversations into explicit, traceable, approved specifications. **It is not an application codebase yet. Do not write application code until a module spec is Approved.**

## Pipeline
Source -> Requirement -> Gap/Decision -> Spec -> Plan -> Tasks -> Tests.
Every item carries a stable ID and a source reference, so it can be traced back (call timestamp, reference-doc section, or backlog ID).

## Source documents (docs/00-sources, never edit)
- `Dabba discovery call.docx` = [CALL] transcript (auto-generated; known mis-transcriptions listed in glossary).
- `Dabba_FDE_Project_Reference.docx` = [REF] consolidated analysis. Much of it is **Proposed**, not confirmed.
- `Dabba_Phase1_Backlog.csv` = [BKL] 88-task draft backlog (676 hrs). A draft input, not a decision.

## Status vocabulary (use exactly)
| Status | Meaning |
|---|---|
| Confirmed-Client | Stated or approved by a Dabba stakeholder in a source |
| User-Decision | Decided by the FDE (project user) in session; not yet validated by the client |
| FDE-Default | A working default recommended by Claude and accepted by the user so work can continue; **needs client validation** |
| Proposed | Suggested in [REF]/[BKL] only |
| Assumption | Inferred; no source states it |
| Pending | Open; needs a decision |

## Rules
1. Never upgrade an item's status without a source or an explicit user decision. Never turn Proposed into Confirmed.
2. Every item cites its source. If sources conflict, log it in `docs/02-registers/conflicts.md`; never pick silently.
3. Specs may use FDE-Default and User-Decision items only with an explicit note: "assumes X, pending client validation".
4. No application code before the module spec is Approved. No detailed module plans before the analysis is approved.
5. Use the glossary terms. Do not invent synonyms.
6. Treat stakeholder and personal data in sources as private.
7. After any new input, update the registers first, then specs.

## Registers (docs/02-registers)
requirements.md, gap-tracker.md, decision-log.md, assumptions-risks.md, questions-for-client.md, conflicts.md.
Markdown is the single source of truth. No xlsx copies.

## ID prefixes
FR, NFR, BR, UR, OR, FIN, INT (requirements); G- (gaps); DEC- (decisions); X- (conflicts); A-/R- (assumptions/risks); Q- (client questions); M01..M15 (modules; M10 retired and merged into M08, DEC-049).

## Module list
M01 Platform Foundation & Rules Config, M02 Identity, M03 Cook Mgmt, M04 Menu & Pricing, M05 Capacity & Allocation, M06 Group & Subscription, M07 Skip/Pause/Redirect, M08 Delivery & Containers (includes former M10, DEC-049), M09 Payments & Finance, M11 Cook Replacement, M12 Complaints & Compensation, M13 Notifications & Alerts, M14 Trial/Referral/Ratings, M15 Ops Console & Reporting.

## After each client call
Ingest transcript -> update registers -> regenerate questions-for-client -> get approval -> update specs.
