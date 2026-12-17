# DevOps: Runbook Index and Template

Purpose: list the runbooks the alerts and daily cycle need, and give the template they follow.
Status: Proposed, not client-validated. All bodies are TODO stubs, written at S6 / after the relevant spec is Approved (CLAUDE.md rule 4; implementation-plan S6 "training and runbooks").

Sources: OR-06 (Proposed, [BKL] Q-08, Q-09); M01 4.9.5 (alert runbooks are delivery work); architecture 14 ("a runbook per alert type"); implementation-plan 9 (definition of done includes a runbook entry).

## 1. Rules

| # | Rule |
|---|---|
| 1 | Every alert in observability-and-alerting.md has a runbook before it is enabled in production |
| 2 | Runbooks for Ops and Finance actions (parked event re-drive, job re-run, cook no-show day) are written in plain language, English and Hindi where Ops staff need it (NFR-07; language need unconfirmed, G-34 relates to content) |
| 3 | A runbook never contains secrets or personal data |
| 4 | Each runbook is exercised once in staging before the pilot (S6 exit, OR-06) |
| 5 | Runbooks are updated after each incident |

## 2. Template

| Section | Content |
|---|---|
| Title and ID | RB-nn, title |
| Trigger | Alert name or situation; source requirement or event |
| Audience | Engineer, Ops, Finance, or joint |
| Severity and target response time | Proposed values |
| Impact | Who and what is affected (cooks, riders, customers, money) |
| Diagnose | Where to look (dashboard, run history, correlation ID) |
| Act | Numbered steps; safe re-run or re-drive instructions |
| Verify | How to confirm recovery |
| Escalate | Role and path |
| Communicate | Who is told, what is said to customers or cooks |
| After | Record, follow-up task, register update |
| Owner and last exercised | Role, date |

## 3. Index (seed titles)

| ID | Title | Trigger / source | Audience | Spec dependency | Body |
|---|---|---|---|---|---|
| RB-01 | Failed daily order job | `JobRunFailed` for order generation; M01 4.5.12, AC-19; architecture P4 | Engineer, Ops | M05 | TODO: written at S6/after spec Approved |
| RB-02 | Late or stuck job (`JobRunLate`) | M01 4.5.12 | Engineer, Ops | M01 | TODO: written at S6/after spec Approved |
| RB-03 | Parked event: inspect and re-drive | M01 4.5.4, AC-17 | Engineer | M01 | TODO: written at S6/after spec Approved |
| RB-04 | Failed payout run | `JobRunFailed` for weekly payout; FIN-02 | Engineer, Finance | M09 | TODO: written at S6/after spec Approved |
| RB-05 | Daily reconciliation mismatch or not run | R-07; architecture 14 | Finance, Engineer | M09 | TODO: written at S6/after spec Approved |
| RB-06 | Payment webhook failing or duplicated | architecture 14; DEC-036 | Engineer | M09 | TODO: written at S6/after spec Approved |
| RB-07 | Cook no-show day (cook cancels or does not appear) | OR-06 seed; FR-29, W4 | Ops | M11, M13 | TODO: written at S6/after spec Approved |
| RB-08 | Rider app sync problems and unsynced commands | NFR-01; architecture P7 | Ops, Engineer | M08 | TODO: written at S6/after spec Approved |
| RB-09 | Service down or error spike | Uptime and error alerts; AC-26 | Engineer | M01 | TODO: written at S6/after spec Approved |
| RB-10 | Queue backlog or slow API | observability-and-alerting.md | Engineer | M01 | TODO: written at S6/after spec Approved |
| RB-11 | Backup failed or stale | architecture 14 | Engineer | M01 | TODO: written at S6/after spec Approved |
| RB-12 | Restore from backup (PITR) and post-restore reconciliation | AC-28; backup-restore-dr.md | Engineer, Finance | M01, M09 | TODO: written at S6/after spec Approved |
| RB-13 | Failed release: rollback | release-and-rollback.md | Engineer | M01 | TODO: written at S6/after spec Approved |
| RB-14 | Secret leak or rotation | security-and-secrets.md | Engineer | M01 | TODO: written at S6/after spec Approved |
| RB-15 | Wrong rule value or holiday correction | M01 5.1, 5.2, 5.4; G-37 policy open | Ops | M01 | TODO: written at S6/after spec Approved |
| RB-16 | SMS or WhatsApp provider outage, OTP not arriving | R-11, R-08; adapters | Engineer, Ops | M02, M13 | TODO: written at S6/after spec Approved |
| RB-17 | Pilot daily monitoring routine | OR-06, [BKL] Q-09 | Ops, Engineer | M15 | TODO: written at S6/after spec Approved |

New runbooks are added when module specs introduce new alerts; the list is a starting point, not a requirement list.

## 4. Stub body (applies to every row above)

```
Trigger:        TODO
Diagnose:       TODO
Act:            TODO
Verify:         TODO
Escalate:       TODO
Status:         stub, written at S6/after spec Approved
```
