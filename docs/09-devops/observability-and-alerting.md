# DevOps: Observability and Alerting

Purpose: define logs, correlation IDs, error tracking, uptime checks and the alert routing between engineers and Ops, including what belongs to M13.
Status: Proposed, not client-validated. Monitoring vendor and paging tool are unknown (G-21, G-27); no product is chosen.

Sources: NFR-08; [BKL] F-08, Q-08; M01 4.5.4, 4.5.12, 4.9, AC-17, AC-19, AC-26, AC-27; architecture 11, 12, 14; technology-stack 7.3; OR-06 (Proposed); implementation-plan 5.3 (Alert gate).

## 1. Two kinds of alert (architecture 14)

| Kind | Audience | Delivered by | Belongs to |
|---|---|---|---|
| System alert | Engineers | Monitoring and paging tooling | DevOps (this document); M01 emits the events |
| Operations alert | Ops, Finance | Ops console alert inbox, with acknowledge and escalate (assumes DEC-042 flow, pending client validation; owner, priority, escalation open, G-15) | M13 (events to alerts) and M15 (inbox). Not DevOps software |

Rule: an engineer alert is never the only signal for a business exception, and an Ops alert is never the only signal for a platform fault.

## 2. Signals

### 2.1 Logs

| Item | Design | Source |
|---|---|---|
| Format | Structured, one record per event, with level, module, environment, release version | M01 4.9.2 |
| Correlation ID | One per request and per job run; carried in events (M01 4.5.2) and shown in error tracking | M01 4.9.2, AC-26; architecture 14 |
| Never logged | OTPs, tokens, full bank or UPI details, document contents, unnecessary personal data | architecture 11; M01 4.9.2 |
| Redaction | Central log helper masks known sensitive fields; CI scan G9 uses seeded sentinels | AC-27 |
| Security events | Rejected edits by non-editors, repeated OTP failures, admin overrides logged as security lines | M01 5.1 exceptions |
| Retention of logs | Open: legal retention and personal-data rules are unknown | G-27 |
| Audit vs logs | Audit (business accountability, in database, append-only) is separate from logs; neither substitutes for the other | M01 4.3 |

### 2.2 Error tracking
Front ends (four apps) and back end (API and worker) report to error tracking in every environment (M01 4.9.1). Each report carries correlation ID and release version. Test (AC-26): a seeded exception in staging appears with its correlation ID within minutes.

### 2.3 Uptime
External checks against API health and the webhook endpoint in staging and production (AC-26 requires a stopped API to be reported). Public endpoints are login and webhooks only (architecture 11), so those are the check targets.

### 2.4 Metrics (Proposed)
Platform: API latency and error rate, queue depth and age, outbox lag, job duration, database connections, storage, backup age. Business metrics are added by owning modules through the metrics hook (M01 4.9.4): orders by state, capacity use, rider sync lag, failed deliveries.

## 3. Engineer alerts (system alerts)

Thresholds are Proposed placeholders and need tuning in staging; none is client-set.

| Alert | Trigger | Source | Severity (Proposed) | Runbook |
|---|---|---|---|---|
| Job failed | `JobRunFailed` for any job | M01 4.5.12, AC-19 | High on daily-cycle jobs | Failed daily order job; failed payout run |
| Job late | `JobRunLate` (expected start/end passed) | M01 4.5.12, AC-19 | High | Late/stuck job |
| Parked event | Event parked after configured attempts | M01 4.5.4, AC-17 | High | Parked event |
| Failing webhook | Repeated provider-webhook failures | M01 4.9.3; architecture 14 | High (payments) | Webhook failing |
| Error-rate spike | Error rate above a Proposed threshold over a Proposed window | architecture 14 | Medium/High | Error spike |
| Queue backlog | Depth or age of the database-backed queue above threshold | architecture 14 | Medium | Queue backlog |
| Slow queries / latency | p95 above Proposed 500 ms target (architecture 12) | architecture 12, 14 | Medium | Slow API |
| API or worker down | Uptime check or heartbeat fails | AC-26 | Critical during the operating window | Service down |
| Backup failed or restore point too old | Backup job failure | architecture 14 | High | Backup failed |
| Rider sync rejections spike | Unusual rate of Rejected commands (metric from M08) | NFR-01; M08 | Medium | Rider sync (to be written with M08) |
| Reconciliation did not run | Daily reconciliation job late or failed | R-07; JobRunFailed/Late | High | Reconciliation |
| Certificate or secret expiry | Expiry within a Proposed window | Proposed | Medium | Secret rotation |

Detection target: a failed or late daily job, a failing webhook or a parked event is visible to engineers "within minutes" (M01 4.9.3, architecture 12; numeric minutes Proposed, to be set in staging).

## 4. Operations alerts (M13, shown in M15)

DevOps does not build these. The platform contributes events that M13 turns into Ops alerts:

| Platform event | Ops-facing result | Source |
|---|---|---|
| `JobRunFailed`, `JobRunLate` | Ops alert for the daily cycle; run history readable by Ops | M01 4.5.12, 4.5.13 |
| Reconciliation mismatch | Ops/Finance alert | architecture 14; M09 |
| Business exceptions (cook cancelled, late delivery, capacity risk, failed payment, box overdue, replacement unresolved) | Ops alert | architecture 14; M13 |

M13 and the alert inbox ship in S5 (implementation-plan S5). Until then, JobRunFailed/Late reach engineers only; the Alert gate (Ops alerts for main exceptions working) must pass before the pilot.

## 5. Who gets paged

| Question | Proposal | Status |
|---|---|---|
| On-call rota | Unknown team size and skills (G-21). Proposed minimum: one named engineer role on duty during the operating window of each working day, and a named secondary | Proposed; times Pending (G-29) |
| Outside the operating window | Notifications by non-paging channel unless severity Critical | Proposed |
| Escalation path | Engineer on duty, then secondary, then FDE/engineering lead role, then client decision-maker for business impact | Proposed; decision-maker not agreed (G-21) |
| Ops and Finance contact for engineer incidents | A named Ops role is informed when a daily-cycle job fails, in addition to the M13 alert | Proposed |
| Paging and chat tooling | Open | G-21 |

## 6. Dashboards (Proposed)

| Dashboard | Content | Audience |
|---|---|---|
| Platform health | API, worker, database, queue, backups, error rate | Engineers |
| Daily cycle | Today's jobs by state with expected times, outbox lag, parked events | Engineers; Ops view comes from M15 |
| Release | Version per environment, last deploy, last migration | Engineers |

## 7. Alert hygiene

Each alert has: an owner role, a severity, a runbook link (OR-06; M01 4.9.5 says runbooks are delivery work), and a test that fires it in staging. An alert without a runbook is not enabled in production. Alerts are reviewed after each incident and monthly in the pilot.

## 8. Open items

| Item | Blocked by |
|---|---|
| Monitoring and paging vendors, data location of logs | G-21, G-27 |
| Numeric thresholds and detection minutes | Staging measurement; client has set none |
| Log retention | G-27 |
| Channel and priority for Ops alerts | G-15 |
