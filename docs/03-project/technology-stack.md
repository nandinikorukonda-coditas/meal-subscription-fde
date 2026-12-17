# Dabba: Technology Stack

**Document status: Draft for FDE review. Not approved. Not client-validated.**
Depends on: `project-specification.md` and `architecture.md` (both approved by the FDE). Followed by: `module-breakdown.md`, `implementation-plan.md`.
Scope: the technologies the architecture needs, what is already decided, and a reasoned proposal for everything else. No code, no configuration, no module design.

Sources: [CALL], [REF] section 7, [BKL] (D-10, F-01..08, P-01, N-01, I-01, Q-03..05). Registers: `docs/02-registers/`.

## 0. How to read this document

### 0.1 What is decided and what is proposed
| Kind | Items | Status |
|---|---|---|
| **Decided** | React, NestJS, PostgreSQL, modular monolith (DEC-003). Customer, Cook, Admin = responsive web apps; Rider = offline-first PWA (DEC-002) | User-Decision. **Assumes** these, pending client validation |
| **Decided (business-driven)** | Phone OTP (DEC-004), English + Hindi (DEC-006), prepaid wallet and double-entry ledger (DEC-033, 037), rules as runtime configuration (DEC-047), idempotent offline sync (DEC-032) | FDE-Default or User-Decision, flagged inline |
| **Proposed** | Everything else: language tooling, ORM, queue, cache, providers, hosting, CI, monitoring, test tools | **Proposed**. Recommendations with alternatives. None is a decision until the FDE approves it. Provider choices are not made even then; see 0.3 |

### 0.2 Flagging convention
Anything resting on a User-Decision or FDE-Default reads: **Assumes** *X*, pending client validation (DEC-nnn).

### 0.3 About product and vendor names
Named products are **examples to evaluate**, not recommendations and not vetted. Product capabilities, regulations and prices change, and my knowledge may be out of date. Every provider claim below is labelled "verify". Selection means: shortlist, check the criteria in section 5, run a sandbox test, then decide with the client where money or legal exposure is involved. No prices are quoted because none have been checked.

### 0.4 Evaluation criteria used throughout
| Criterion | Meaning |
|---|---|
| Fit | Does it satisfy the architecture pattern (P1..P11) and the requirement behind it? |
| India fit | Works in India: INR, UPI, local SMS rules, Hindi, Indian regions (assumption A-07) |
| Simplicity | Fewest moving parts for 50 cooks and 2,000 subscribers (architecture 1.1) |
| Lead time | Business verification, approvals, registration |
| Cost at launch scale | Directional only; real quotes needed |
| Lock-in | Cost of replacing it later; adapters limit this (architecture section 10) |
| Team skill | **Unknown.** The team that will build this has not been described. A stack choice that fights the team's skills raises cost; this must be input before the Proposed items are approved |

## 1. The decided stack and what follows from it

| Layer | Decision | Flag |
|---|---|---|
| Frontend library | React | **Assumes** DEC-003, pending client validation |
| Backend framework | NestJS (Node.js) | **Assumes** DEC-003, pending client validation |
| Database | PostgreSQL | **Assumes** DEC-003, pending client validation |
| Architecture style | Modular monolith | **Assumes** DEC-003, pending client validation |
| Customer, Cook, Admin apps | Responsive web apps | **Assumes** DEC-002, pending client validation |
| Rider app | PWA, offline-first | **Assumes** DEC-002, pending client validation |

This closes the open choices in [REF] 7 ("Angular or React", "NestJS/Node.js or Java/Spring Boot", "mobile framework with offline support") and the stack part of [BKL] D-10. Conflict X-07 is already resolved by DEC-002.

Consequences (follow directly from the decisions):
1. **One language across the stack.** NestJS is built around TypeScript, so the whole system, including the rider PWA, is TypeScript. Proposed as a consequence, not a separate decision (T1).
2. **Shared contracts.** One API contract can generate typed clients for all four front ends (T6).
3. **No native mobile app.** Camera, files, install and notifications come from the browser. This is the root of the iOS risk (G-24, R-04). If the technical spike in section 9 (V1) fails, the fallback would revisit DEC-002, which is the client's and FDE's decision, not a technology tweak.

## 2. Proposed stack at a glance

Reference IDs T1..T22 are local to this document. All are **Proposed** except where marked.

| # | Layer | Recommendation | Main alternative | Decide before |
|---|---|---|---|---|
| T1 | Language | TypeScript, strict mode, front and back | none worth considering given DEC-003 | Start of coding |
| T2 | Repo | Single monorepo with workspace tooling | Several repos | Start of coding |
| T3 | Front-end build | Modern bundler, TypeScript, one shared UI/i18n package | Framework with server rendering | M02 spec |
| T4 | Front-end data and state | Server-state cache library plus local state only where needed | Global store for everything | M02 spec |
| T5 | UI components | One accessible component library shared by the three web apps | Custom components | M02 spec |
| T6 | API style | REST with an OpenAPI contract; generated typed clients | GraphQL | M01 spec |
| T7 | Data access | SQL-first: query builder or ORM with raw SQL and hand-written migrations | Pure ORM | After spike V2 and V3 |
| T8 | Validation | One schema library shared by API and clients | Separate validators | M01 spec |
| T9 | Auth | Own OTP flow and session tokens on NestJS, SMS through an adapter | Managed phone-auth service | M02 spec |
| T10 | Cache | None at launch | Redis | Revisit on a measured need |
| T11 | Jobs, queue, scheduler | Database-backed job queue in PostgreSQL | Redis-based queue; RabbitMQ; managed cloud queue | M01 spec |
| T12 | Object storage | S3-compatible private bucket, signed URLs | Cloud-specific store | M03 spec |
| T13 | Rider offline | Service worker plus IndexedDB command log | Native wrapper | After spike V1 |
| T14 | Payments | Hosted-checkout payment provider with UPI, refunds, split settlement, payouts, settlement reports | Build on bank APIs directly | Before M09 spec |
| T15 | SMS / OTP | India-capable SMS provider with delivery reports | Managed phone-auth | Before M02 spec |
| T16 | WhatsApp | Official business API, direct or through a provider | None (skip WhatsApp at launch) | Before M13 spec |
| T17 | Web push | Standard Web Push, no vendor | Vendor push service | M13 spec |
| T18 | Maps | Geocoding only; deep links to the rider's own map app | Full routing SDK | M08 spec |
| T19 | Hosting | Containers on a managed platform, managed PostgreSQL, India region if required | Single VM; Kubernetes | After Q25 |
| T20 | CI/CD | Hosted CI, three environments, infrastructure as code optional | Manual deploy | Start of coding |
| T21 | Observability | Error tracking, structured logs, metrics, uptime checks | Full tracing stack | Start of coding |
| T22 | Testing | Unit, real-database integration, concurrency, E2E, offline, load | n/a | Start of coding |

## 3. Frontend

### 3.1 Applications (decided shape, proposed tooling)
Four applications, per architecture 4.3 and CALL 00:04:37: customer web, cook web, admin web, rider PWA.

**T2 and T3. Monorepo and build.** Proposed: one repository with workspaces for the backend, the four front ends and shared packages (API contract and clients, UI components, translations, validation schemas). Reason: one contract, one translation set, atomic changes across front and back (architecture 4.3). The three non-rider apps may be separate builds sharing packages or one app with role routes; the rider PWA is always its own build (offline shell, separate release cadence, architecture P7). Decision between the two options belongs to the M02 spec when navigation and roles are designed.

**T4. State and data.** Proposed: treat server data as cached server state with explicit invalidation, not as a global client store. Reason: most screens read and mutate server data. The rider PWA is the exception: its local database is the source of truth for the day (T13).

**T5. UI components.** Proposed: one shared, accessible component library with large touch targets and a low-data theme for the cook app (NFR-06, A-05), Devanagari-capable fonts (NFR-07). Reason: cooks are likely older and non-technical (A-05); the library must make large, simple screens the default. Specific library: decide with a designer; no choice made.

### 3.2 Internationalisation
**Assumes** English and Hindi at launch, extensible, pending client validation (DEC-006, NFR-07, [BKL] I-06).
- All text externalised; locale per user; formatting of dates, numbers and ₹ by locale; plural and gender rules in the translation format.
- Translations are reviewed by a native Hindi speaker, not machine-only. The review step needs an owner.
- Right-to-left is not needed for English and Hindi; the structure does not preclude it.
- Open: language of cook-authored content and of notifications (G-34, Q32). UI translation alone does not make a menu readable.

### 3.3 Rider PWA (T13)
Architecture P7 specifies the behaviour. Technology implications:
- **Service worker** caches the app shell and the day's data so the app opens with no network. A new release must update on next open, never mid-route (architecture 13).
- **IndexedDB** stores the day's tasks and the append-only command log with client-generated IDs (**assumes** DEC-032, pending client validation). A small wrapper library is acceptable; the schema belongs in the M08 spec.
- **Background sync** in browsers is uneven. Verify (V1): the Background Sync API is not available in all browsers, and iOS has stricter limits on service workers, storage eviction and push for installed web apps. The design therefore does not rely on it: sync also runs when the app opens, when connectivity returns while open, and by a manual "sync now" (architecture P7).
- **Storage eviction.** Browsers can evict local data under pressure. Request persistent storage where supported and treat unsynced commands as the highest-value data: warn the rider and Ops when unsynced commands age.
- **Camera and photos** through the standard browser file/camera input, compressed on the device before upload (low data, NFR-06).
- **Install prompt.** Riders should install the PWA to the home screen; iOS web push and background behaviour generally depend on installation (verify).
- **No live GPS tracking.** **Assumes** status tracking only, no live rider location, pending client validation (A-09, Q31). Live GPS in a browser drains battery and is unreliable in the background.

### 3.4 Customer notifications on web
Web push needs the user to opt in and, on iOS, an installed home-screen web app (verify). Customers may not install. Therefore web push is a convenience channel, and SMS or WhatsApp carry the notifications that matter (cutoff reminders, cook cancellation, refunds). **Assumes** channels web push, SMS and WhatsApp, pending client validation (DEC-042).

## 4. Backend

### 4.1 NestJS structure (T6, T8)
- NestJS modules map one-to-one to M01..M15 (architecture 4.2). Each exposes one public service interface and its own events.
- **Boundary enforcement (Proposed):** automated import rules in CI that fail the build on a forbidden dependency or cycle (architecture 4.2 rule 3). Reason: a modular monolith decays without checks.
- **API style:** REST, versioned, contract in OpenAPI, typed clients generated for the front ends. GraphQL is not proposed: no client needs flexible queries, and four known apps do not justify the extra surface. Reason: simplicity and a single reviewable contract.
- **Validation:** one schema definition used by the API and the clients so rules (phone format, amounts) do not drift.
- **Money:** integer minor units (paise) throughout; percentage calculations (commission) use an exact decimal approach with a stated rounding rule. The rounding rule is a finance decision (Q5, Q6). No floating point (architecture P2).
- **Time:** one clock and calendar interface. UTC instants plus an explicit IST business date (architecture C7).

### 4.2 Data access (T7)
The architecture depends on database-level guarantees: a conditional update for capacity (P1), balanced ledger postings and insert-only ledger lines (P2), non-overlapping rule versions (P5), unique idempotency keys. These need constraints, partial or unique indexes, row locks and sometimes hand-written SQL.

Proposed: pick a tool where hand-written SQL migrations and raw SQL are first-class. Shortlist to evaluate: a full ORM with a raw-SQL escape hatch, or a type-safe query builder. Verify each against two proofs: V2 (capacity reservation under concurrency) and V3 (ledger invariants as database constraints). No choice is made here; the spike decides. Selection criterion that outweighs developer convenience: **the schema and constraints live in reviewable SQL migrations**, not only in application models.

### 4.3 Authentication and sessions (T9)
**Assumes** phone OTP for all roles and five roles, pending client validation (DEC-004, DEC-005).
- Proposed: implement the OTP flow and sessions in the NestJS backend, sending SMS through an adapter (T15). Short-lived access tokens, refresh tokens, revocation by Ops, OTP rate limits and expiry (architecture 11).
- Alternative: a managed phone-authentication service. Weighs against it: roles, ownership checks and group rules (G-30) live in Dabba's own database either way, and the provider would sit in the login path for every role. Weighs for it: less code and no OTP storage. Verify cost per verification and Indian delivery quality before deciding.
- Rate limits and OTP attempt counters need state shared between API instances. At launch scale this can live in PostgreSQL (T10).
- **SMS regulation:** in India, transactional SMS generally needs sender and template registration (verify; risk R-11). Start early.
- Cooks and riders may be less comfortable with SMS-only OTP and may share phones (G-19). Not assumed solved.

### 4.4 Jobs, queue and scheduler (T11)
Needs (architecture P4, P6, P8): scheduled jobs (daily order generation, weekly payout, daily reconciliation, overdue-box checks), delayed jobs (replacement offer timeouts), retries, event delivery from an outbox.

Options:
| Option | For | Against |
|---|---|---|
| Database-backed queue in PostgreSQL | No new infrastructure; enqueue in the same transaction as the business change (matches the outbox, P6); easy to inspect; adequate at about 2,000 orders a day | Less throughput headroom; competes for database resources; fewer ready-made features |
| Redis-based queue | Mature, fast, many features | Adds a stateful service to run and back up; enqueue is not in the database transaction |
| RabbitMQ or a similar broker ([REF] 7) | Good for routing and many consumers | Heavy for this scale; another system to operate |
| Managed cloud queue | No servers | Ties to a cloud (C8 unknown); enqueue still not in the transaction |

Proposed: **database-backed queue** for launch, behind a small queue interface so it can be swapped. Reason: sizing (architecture 1.1) and the outbox benefit. Reconsider if measured load, job latency or the team's experience says otherwise.

### 4.5 Cache (T10)
[REF] 7 lists Redis as a possible component. Proposed: **no cache at launch.** Reason: the workload is small and correctness dominates; a cache adds invalidation bugs in exactly the places (capacity, balances) where staleness is costly. Triggers to reconsider: measured read latency on cook discovery lists, session or rate-limit load, or a decision to add live features. This is a Proposed departure from the [REF] possibility list; no source requires Redis.

### 4.6 Files (T12)
Private S3-compatible bucket; uploads through short-lived signed URLs from the client; downloads through signed URLs with role checks. Images are resized and compressed (low data). Documents (cook and rider, list pending G-18) are in a separate, stricter-access area. Malware scanning of uploaded documents is a candidate (verify cost). Retention and deletion rules are open (G-27).

## 5. Database

**Assumes** PostgreSQL, pending client validation (DEC-003).

Features the architecture uses: transactions at a strict enough isolation level for P1 and P2, `CHECK` and unique constraints, partial indexes, row locks, an exclusion-style constraint for non-overlapping rule versions (may need an extension; verify), JSON columns for flexible rule payloads and audit snapshots, generated timestamps with time zone.

| Question | Proposal | Reason |
|---|---|---|
| Version | A currently supported major release at project start (verify) | Support window |
| Geo search ("near me", FR-01) | Plain latitude/longitude columns and a distance calculation at launch; spatial extension only if service-area polygons are needed (G-26) | 50 cooks; a spatial engine is not needed to sort 50 rows |
| Migrations | Versioned, hand-reviewed SQL migrations in the repo; applied by CI, never by hand | Audit and reproducibility ([BKL] F-03) |
| Backups | Automated, point-in-time recovery, restore tested before go-live | Money data (architecture 12) |
| Reporting | Read from the primary at launch; a read replica only on measured need | Sizing |
| Environments | Separate database per environment; no production data in dev or staging unless anonymised | NFR-04, rule 6 |

Estimated size: about 200,000 ledger lines a month (architecture 1.1) plus orders and events; small for PostgreSQL for years. This depends on the unvalidated scale (DEC-001).

## 6. Integrations and providers

All providers are **Proposed**; none selected. Every one sits behind an adapter (architecture 10). Examples are named only to make the shortlist concrete.

### 6.1 Payment provider (T14, INT-01, INT-06)
The most consequential external choice and the first on the critical path: payments are built before checkout (**assumes** DEC-038, pending client validation) and onboarding may take weeks (R-12).

Needs derived from the requirements:
| Need | Why | Source |
|---|---|---|
| UPI, cards, netbanking, collecting into a wallet-style balance | Advance payments (FIN-01) | CALL 00:00:44 |
| Refund API, full and partial | Skips, failed deliveries, exits | FIN-05, DEC-035 |
| Idempotent create and signed webhooks | Failed and duplicate payments | FIN-10, DEC-036 |
| Settlement reports by API or file | Daily reconciliation | FIN-09, DEC-037 |
| Payouts to cooks (UPI or bank), batch or API, with beneficiary verification | Weekly payouts | FIN-02, DEC-034 |
| Split or marketplace settlement, if money is collected for cooks | Dabba keeps commission | G-33 |
| Recurring or saved-mandate payments | Only if renewal is automatic | G-32 |
| Sandbox that mirrors production | Build before onboarding completes | R-12 |

Open and unresolved: **how the payment flow must be structured in law** (collecting for cooks, holding prepaid balances, split settlement, whether the wallet is a regulated instrument) is not known (G-17, G-33, R-03, Q8, Q31). The provider choice depends on that answer, and the answer may change the wallet design. Not assumed.

Examples to evaluate, in India (verify all): large payment gateways with marketplace and payout products. Shortlist after the legal question is answered.

### 6.2 SMS and OTP (T15, INT-04)
Needs: reliable delivery in India including registered sender and template handling (verify R-11), delivery reports, rate limits, fallback to a second route, per-message cost at scale. Examples to evaluate: India-focused SMS aggregators and global CPaaS providers (verify).
Volume for quotes: logins by about 2,000 customers, 50 cooks and an unknown number of riders. OTP count depends on session length; sessions should be long on trusted devices to limit SMS cost and friction (architecture 11).

### 6.3 WhatsApp (T16, INT-03)
**Assumes** WhatsApp is a channel, pending client validation (DEC-042). Official Business API only (unofficial approaches risk account bans; verify). Needs: business verification, approved message templates, opt-in, per-conversation pricing (verify), delivery status webhooks. Lead time: R-08. Direct or through a provider is a cost and support trade-off, decided at provider selection. Fallback if approval is late: SMS plus web push, so the launch does not depend on WhatsApp.

### 6.4 Notification volume (for quotes only)
Meals per month: 2,000 x about 21 = about 42,000 (assumes DEC-001, A-08). If a meal generates 2 to 3 customer messages (cutoff reminder, on the way, delivered), that is about 84,000 to 126,000 messages a month before cook and rider messages and exceptions. The channel mix is undecided, so no cost is computed. The mix is a cost lever and a policy question for Ops (G-15, Q19).

### 6.5 Maps (T18, INT-02)
Needs at launch are small: geocode customer and cook addresses so cooks can be listed by distance (FR-01), and help riders reach a drop. **Assumes** ops assigns riders manually and builds routes with a stop limit, pending client validation (DEC-029). Proposed: geocoding only, results cached on the address record, with the rider opening the destination in the map application already on their phone through a link. No embedded map or route-optimisation SDK at launch. Reason: lowest cost and effort; no source asks for optimisation. The service area is undefined (G-26). If the client wants a live map (Q31), cost and effort rise sharply.

### 6.6 Web push (T17)
Standard Web Push (open protocol, no vendor needed) is enough for launch; a vendor push service is optional. iOS limits as in 3.4 (verify).

### 6.7 Email (optional)
No source requires email. Possible uses: invoices ([BKL] S-12), finance exports, cook statements. Not assumed. Decide with Finance (Q for the M09 spec).

### 6.8 Lead times and starting order
| Provider | Why start early | Register |
|---|---|---|
| Payment provider | Business verification and KYC; blocks M09 and checkout | R-12 |
| SMS provider | Sender and template registration; blocks login for everyone | R-11 |
| WhatsApp | Business verification and template approval | R-08 |
| Hosting account | Needed for environments | G-27 |

These are the only items with external waiting time. Starting them is a task for the plan, but the decision to start depends on the client supplying legal entity details (G-21).

## 7. Hosting, delivery and operations

### 7.1 Hosting (T19)
Not decided; depends on budget, any client or legal requirement for data location and any existing environment (G-21, G-27, Q25, [REF] 7).

Proposed approach:
- Containers (Docker, per [REF] 7) on the simplest managed container platform available; managed PostgreSQL; managed object storage; a managed secrets store.
- An India-located region if data-residency rules or latency for Indian users require it (verify; Q25). Latency from India to far regions affects every rider and cook action.
- **Not proposed:** Kubernetes. Reason: operational weight not justified by about 2,000 orders a day (architecture 1.1). **Not proposed:** microservices (architecture 13).
- Candidate hosts: any major cloud with an India region, or a simpler container host. Evaluate on: India region, managed PostgreSQL with point-in-time recovery, price, support, and the team's experience.

### 7.2 Environments, CI/CD and infrastructure code (T20)
- Three environments: development, staging, production ([BKL] F-02, NFR-08). Staging mirrors production in shape, not size.
- CI: build, lint, boundary checks, unit and integration tests with a real PostgreSQL, deploy to staging on merge, manual approval to production ([BKL] F-03, Q-07). The CI system follows wherever the code is hosted (unknown).
- Infrastructure as code: optional but recommended once a cloud is chosen; keeps staging and production alike.
- Release: versioned artefacts, one-step rollback, database migration policy compatible with rollback (expand then contract). The rider PWA update rule is in 3.3.
- [BKL] F-01 says commit messages reference "ProofHub" task IDs. ProofHub appears in no other source and is Proposed (X-08). The repository convention for task IDs is decided at project start.

### 7.3 Observability (T21)
Error tracking for front and back ends, structured logs with correlation IDs, metrics for jobs, queue and sync lag, uptime checks on API and webhooks, a business dashboard for the daily cycle ([BKL] F-08). Any product with these features is acceptable; choose on price and data location. Logs must not contain OTPs, tokens, full bank details or unnecessary personal data (architecture 11). Tracing across services is not needed in a monolith.

### 7.4 Security tooling
Dependency and secret scanning in CI, static analysis, container image scanning, a pre-release review ([BKL] Q-04). Penetration test before wider rollout is a candidate. Cost and scope: client budget (G-21).

## 8. Testing tools (T22)
Tool names are deferred; capabilities are needed.

| Test type | Why | Pattern |
|---|---|---|
| Unit | Domain rules, state machines | P3, P5 |
| Integration against a real PostgreSQL | Constraints and transactions are part of the design; mocks would hide them | P1, P2 |
| Concurrency | Many simultaneous reservations for the last slot; none over-allocated | P1, success criterion S1 in the project specification |
| Ledger property tests | Every posting balances; reversals net to zero; replayed idempotency keys do nothing | P2 |
| Idempotency and webhook replay | Duplicate and out-of-order provider events | INT-01 |
| End-to-end (browser) | Subscribe to deliver to payout ([BKL] Q-02) | W1..W8 |
| Offline | Network off, app restarted, sync on return, conflict response | P7, [BKL] Q-03 |
| Field test | Real low-network location, on real iOS and Android phones | G-24 |
| Load | 2,000 subscribers, morning peak ([BKL] Q-05) | NFR-05 |
| Accessibility and language | Hindi and English renderings, large-touch screens for cooks | NFR-06, NFR-07 |
| Security | Auth, authorisation by role and ownership, upload handling | [BKL] Q-04 |

## 9. Technical validation required before approval of dependent decisions

These are validations, not tasks. They are listed so that decisions are not made on assumption. Scheduling belongs to `implementation-plan.md`.

| # | Question to answer | Pass condition | Decides | Register |
|---|---|---|---|---|
| V1 | Does the rider PWA keep and sync actions reliably on the phones riders actually use, including iOS if any rider uses it, with no network for hours and after app restarts? | No lost or duplicated marks; clear pending/synced state; works with sync-on-open and manual sync | Whether DEC-002 stands (rider app packaging) | G-24, R-04 |
| V2 | Does the chosen data-access approach support the conditional capacity update and a multi-date reservation in one transaction, and survive concurrency testing? | No over-allocation under parallel load | T7 | NFR-02 |
| V3 | Can ledger invariants (balanced postings, insert-only, unique idempotency) be enforced by the database and the tool together? | Invalid postings are rejected by the database itself | T7, P2 | FIN-08 |
| V4 | Do OTP SMS messages arrive reliably and quickly on the networks used by cooks, riders and customers? | Delivery rate and time acceptable to Ops | T15 | R-11 |
| V5 | Does the payment provider support the flow Dabba needs: collect, hold as balance, refund, split settlement, payout, reconciliation reports, in sandbox? | Every need in 6.1 satisfied or a workaround agreed | T14 | R-12, G-33 |
| V6 | Is the WhatsApp channel approvable on the needed timeline with the needed templates? | Approval or agreed fallback | T16 | R-08 |
| V7 | Do database-backed queue and scheduler meet the daily job needs with job visibility and no double runs? | Order generation re-runnable; no duplicate cycle on multi-instance deploy | T11 | A8 |

Pass conditions are proposed, not agreed.

## 10. Options considered and not proposed

| Option | Why not now |
|---|---|
| Microservices | Scale does not need them; adds distributed failure to a system whose hard part is consistency ([REF] 7, architecture 1.1) |
| Kubernetes | Operational cost out of proportion to the load |
| Redis and RabbitMQ at launch | New stateful systems with no measured need (T10, T11) |
| GraphQL | No flexible-query client; extra surface |
| Native mobile apps | Excluded by DEC-002 (and [BKL] S-01's "mobile app" is superseded, X-07) |
| Event sourcing for the whole system | The append-only ledger gives auditability where needed (P2); full event sourcing would be heavy for the rest |
| NoSQL as system of record | Money and capacity need relational constraints (DEC-003) |
| Building payment or SMS infrastructure | Regulated and commodity; use providers |
| Unofficial WhatsApp tooling | Ban and compliance risk (verify) |

## 11. Impact on the backlog and on the registers

| Item | Impact |
|---|---|
| [BKL] D-10 "Tech stack and hosting decision" | Partly closed by DEC-002/003. Remaining: hosting, providers, tooling (T1..T22) and the validations V1..V7 |
| [BKL] F-02, F-03, F-08 | Match section 7; environments and CI/CD stay Proposed (NFR-08) |
| [BKL] P-01 | "Verify provider details first" aligns with V5 and G-33 |
| [BKL] N-01 | Combines three providers; each has its own lead time (6.8) |
| [BKL] R-01, R-03 | Subject to V1 |
| [BKL] estimates | Stack choice and the spikes are not in the 676 hours (X-10, R-09) |

New register entries created while writing this document (added before it, rule 7):

| ID | Register | Item |
|---|---|---|
| G-33 | gap-tracker | Regulatory and provider structure of collecting for cooks and holding prepaid balances |
| G-34 | gap-tracker | Language of cook-authored content and notifications |
| A-09 | assumptions-risks | Status tracking only; no live rider GPS |
| Q31, Q32 | questions-for-client | Payment structure and live map; content language |

R-12 was added with `architecture.md`. No new conflicts found: DEC-002 and DEC-003 resolve [REF] 7's open stack choices, and the departures from [REF] 7's possibilities (no Redis, no broker at launch) are labelled Proposed.

## 12. Open items affecting this document

| ID | Needed to decide |
|---|---|
| G-21 | Budget, launch date, team, existing engineering environment |
| G-27 and Q25 | Hosting region and cloud, data rules |
| G-17, G-33, R-03, Q8, Q31 | Payment structure and provider |
| G-24, R-04 | Rider PWA viability on iOS |
| G-32 | Whether recurring payments are needed |
| G-34, Q32 | Language scope of content and notifications |
| G-15 | Notification channel priority and volume |
| Team skills | Not recorded anywhere; input needed for T1..T11 |

## 13. Approval

| Item | State |
|---|---|
| FDE review | Pending |
| T1..T22 | Proposed |
| Provider selection | Not started and not part of this document |
| Client validation | Not started |
| Next document | `module-breakdown.md`, only after FDE approval of this one |
