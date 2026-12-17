# DevOps: Repository, Branching and Boundary Enforcement

Purpose: propose the monorepo layout, mapped to modules M01..M15, the allowed-call table that the boundary check enforces, and branch/PR rules.
Status: Proposed, not client-validated. Layout and tool names are design only. Repo host is unknown (G-21).

Sources: [BKL] F-01; technology-stack T2, T3, 4.1; M01 4.8.1, 4.8.5, AC-22; architecture 4.2, 5.2, 5.3; module-breakdown 1.1; DEC-050 (User-Decision, assumes DEC-050 pending client validation).

## 1. Proposed layout (pseudo-structure)

```
dabba/                         one repository (T2 Proposed)
  backend/
    src/modules/
      m01-platform-foundation/ config, calendar, audit, outbox, idempotency, jobs, storage port, i18n
      m02-identity/ ... m09-payments-finance/ ... m15-ops-console/    (M10 retired, DEC-049)
        public/                the only importable surface (service interface + event types)
        internal/              domain, application, persistence (never imported from outside)
        migrations/            SQL migrations owned by this module (M01-P10)
    src/entrypoints/           api process, worker process (architecture 4.1)
  apps/
    customer-web/  cook-web/  admin-web/  rider-pwa/     (rider PWA always its own build, architecture 4.3)
  packages/
    api-contract/  ui/  i18n/ (en, hi resources by module namespace)  validation-schemas/
  tooling/                     boundary-check rules, secret-scan config, log-redaction scan
  docs/                        this workspace's specs are the source; code links back by ID
```

Whether customer, cook and admin are one app or three builds is open and belongs to the M02 spec (technology-stack T3). Layout adapts; the rules below do not.

## 2. Module to folder mapping

| Module | Folder | Owns migrations for |
|---|---|---|
| M01 | m01-platform-foundation | rule versions, calendar, audit, outbox, idempotency, job runs |
| M02 | m02-identity | users, roles, sessions, profiles, addresses |
| M03 | m03-cook-management | cook profile, kitchen, documents, leave |
| M04 | m04-menu-pricing | menus, prices |
| M05 | m05-capacity-allocation | capacity, reservations, daily orders |
| M06 | m06-group-subscription | groups, members, subscriptions |
| M07 | m07-skip-pause-redirect | skip, pause, redirect requests |
| M08 | m08-delivery-containers | tasks, routes, sync log, box registry |
| M09 | m09-payments-finance | ledger, wallet, payments, payouts, reconciliation |
| M11 | m11-cook-replacement | replacement cases, offers |
| M12 | m12-complaints-compensation | complaints, evidence, compensation |
| M13 | m13-notifications-alerts | templates, delivery log, Ops alerts |
| M14 | m14-trial-referral-ratings | trial, referral, ratings |
| M15 | m15-ops-console-reporting | read models, report definitions |

## 3. Allowed-call table (enforced; module-breakdown 1.1)

Any import or call not in this table fails the build (M01 4.8.5, AC-22).

| Module | May call (public interface only) |
|---|---|
| M01 | none |
| M02 | M01 |
| M03 | M02, M01 |
| M04 | M03, M02, M01 |
| M05 | M04, M03, M01 |
| M09 | M01, M02 (calls no business module) |
| M14 | M02, M09, M04 |
| M06 | M05, M09, M04, M02, M14 |
| M07 | M05, M06, M09, M01 |
| M08 | M05, M02, M09 |
| M11 | M05, M03, M04, M09 |
| M12 | M08, M09, M05, M01, M02 |
| M13, M15 | consume events or read through interfaces and read models; never called by business modules |

## 4. What the boundary check enforces (M01 4.8.5)

| # | Rule | Example violation caught (AC-22) |
|---|---|---|
| B1 | Import only another module's `public/` surface | Import of another module's internals |
| B2 | No read or write of another module's tables | A query touching a table owned by another module |
| B3 | Call graph equals the table in section 3 | M05 calling M06 |
| B4 | No cycle in the graph | Any cycle |
| B5 | Only M09 writes money | A balance write outside M09 |
| B6 | Rule values only via `ConfigService` | Hard-coded cutoff or percentage |
| B7 | Time only via `Clock` | Direct system clock use (also AC-15) |
| B8 | Providers only via adapters (architecture 4.2 rule 7) | Provider SDK type in domain code. Not listed in M01 4.8.5; see README Proposed entries |

Table-ownership check (B2) needs a way to know which tables belong to which module: Proposed, each module's migrations folder is the ownership declaration. Mechanism is an implementation choice and not decided here.

## 5. Branching and pull requests (Proposed)

| Topic | Proposal |
|---|---|
| Model | Short-lived branches from `main`; trunk-based. `main` is always releasable and always deploys to staging (M01 4.8.3) |
| Branch naming | Prefix by type plus task ID |
| Commit and PR reference | Each commit/PR cites a task ID. [BKL] F-01 says "ProofHub task IDs"; ProofHub appears in no other source (X-08), so the ID convention is Pending. Until decided, cite the module task ID from `docs/07-tasks` |
| Protection on `main` | No direct push; PR required; all gates in ci-cd-pipeline.md green; at least one reviewer who is not the author |
| Spec link | A PR names the module, the spec section and the acceptance criteria IDs it implements. No PR for a module whose spec is not Approved (CLAUDE.md rule 4, spec gate) |
| Migrations | Migration files need review by someone besides the author; pipeline applies them (M01 4.8.4) |
| Squash vs merge | Open; either is acceptable if history stays traceable to task IDs |
| Hotfix | Same path as a normal change, with an expedited approval, never a direct production edit |
| Tags | Each production release is tagged with the artefact version (release-and-rollback.md) |

## 6. Review ownership (CODEOWNERS idea, Proposed)

| Path | Required reviewer role |
|---|---|
| `modules/m01-*`, `tooling/` (boundary, secret-scan rules) | Platform engineer plus FDE for rule-config changes |
| `modules/m09-*` (money, ledger migrations) | Engineer with ledger experience; finance-aware reviewer for rounding rules |
| `**/migrations/**` | Second engineer; DevOps role for destructive steps |
| `packages/i18n`, Hindi resources | Hindi reviewer (technology-stack 3.2: native speaker review) |
| `apps/rider-pwa`, service worker | Engineer with offline/PWA experience |
| Pipeline and infrastructure definitions | DevOps role |

Team size, skills and names are unknown (G-21); roles only.

## 7. Definition of done hooks (implementation-plan 9)

| Done item | Hook |
|---|---|
| Tests pass against acceptance criteria | CI gates G5, G6 |
| Traceability matrix updated | PR checklist item: matrix row linked (docs/05-traceability) |
| Audit and configuration points in place | PR checklist; reviewer confirms audit entries for money, rule, override changes |
| Rules in configuration, not code | Boundary rule B6 |
| Hindi keys present | CI gate G4 |
| Runbook entry for any new alert | PR checklist; runbooks/README.md |
| No secrets, no sensitive log values | CI gates G7, G9 |
