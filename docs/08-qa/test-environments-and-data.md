# Test environments and test data

Purpose: define the environments tests run in, the seed data, the anonymisation rule, the fake adapters and the test personas.
Status: Proposed, not client-validated.

Sources: `architecture.md` section 13 (three environments), `technology-stack.md` sections 7 and 8, M01 AC-20, AC-25, AC-27, AC-29, M09 AC preamble. Hosting, region and data rules are Pending (G-27); retention is open. Nothing below fixes a provider.

## 1. Environments

| Env | Purpose | Data | Adapters | Tests that run here |
|---|---|---|---|---|
| Local / CI | Fast feedback per commit | Fixtures created by each test; throwaway real PostgreSQL | All fakes | L1..L4 |
| Development | Integration by engineers | Synthetic seed | Fakes by default | Exploratory, contract |
| Staging | Production-like release candidate | Synthetic seed, plus anonymised data only under section 3 | Fakes; provider sandbox for V5 and rehearsal only | L5, L6, L7, UAT (CP gates), restore drill, rollback rehearsal (M01 AC-24) |
| Production | Real operation | Real | Real | Pilot monitoring only (S7). No test data injected except labelled smoke checks agreed with Finance |

Rules (Proposed):
1. Three environments with separate databases and secrets (architecture 13; M01 AC-25).
2. Staging mirrors production topology (API and worker processes, job scheduler, storage) so that V7 (no double job runs on multi-instance) and the restore drill mean something. Sizing for load tests: Pending (G-27, G-21).
3. No test uses a production secret or a production phone number. A secret scan runs in CI (M01 AC-25).
4. Rider-app device lab: a small list of real phones, including at least one iOS device if any rider might use iOS (V1, G-24). Device list is Pending (rider phone models are unknown).

## 2. Seed data

| Set | Contents | Used by |
|---|---|---|
| Baseline | Working calendar (Mon-Fri) with named test holidays; rules loaded as in the spec's seed migration with reason "initial"; Pending rules deliberately NotSet (M01 AC-29) | Everything |
| Cooks | At least 5 cooks: normal capacity, capacity 1 (last-slot tests), capacity 40 (many-booking tests), a cook on leave, a cook with unverified payout destination, a negative-net cook | M03, M04, M05, M09, M11 |
| Menus and prices | Weekly menu per cook; diet tags and allergens; a price with an effective-dated change | M04, M05 |
| Customers and groups | Individuals, a group of 6 members across 6 cooks (M05 AC-04), a payer who is not a member, a member who exits mid-term | M06, M09 |
| Wallets | Zero balance, sufficient for one meal (race tests), sufficient for a month, with compensation credit | M09 |
| Riders and routes | 20-task day (M08 AC-08), a kitchen with 14 stops, a multi-pickup route | M08 |
| Large set | 50 cooks, 2,000 subscribers, one month of order history, morning-peak profile | Load, order generation (NFR-05) |
| Provider scripts | Webhook sequences: captured, duplicate, bad signature, out of order, late; settlement files with matching rows and seeded mismatches | M09, reconciliation |
| Sentinels | Fake OTP, token, bank number strings that must never appear in logs or audit (M01 AC-27) | Security |
| Language | Every seeded name and address in English and Hindi; long Hindi strings | NFR-07 |

All seed data is synthetic, versioned with the test specification, reproducible by one command (the mechanism is a tooling choice, Proposed), and deterministic: fixed IDs, fixed Clock instants.

## 3. Anonymised data rule (Proposed; assumes data-handling rules still Pending, G-27)

1. Production personal data is not copied to dev or CI. Ever.
2. A staging copy of production is allowed only after: client and FDE approval recorded as a DEC- entry, irreversible masking of phone, name, address, bank and document data, removal of tokens, and a check that the sentinel scan finds nothing. Until the data rules are decided, staging uses synthetic data only.
3. Masking keeps shape: valid phone format, same-length IDs, plausible Hindi and English names, so format validators and layout tests still work. Masking is deterministic per entity so relations (group, payer, wallet) survive.
4. Test phones and emails are on reserved or test-only ranges. No real person is ever sent a message from a test environment: fake adapters only.
5. Source documents contain stakeholder and personal data; they are private (CLAUDE.md rule 6). Test data and test documents never contain names of real stakeholders.

## 4. Fake adapters

| Adapter | Capabilities required | Notes |
|---|---|---|
| Payment gateway | Create payment, redirect result, captured and failed webhooks with signature, duplicates, out-of-order delivery, refund and refund failure, payout and payout failure, settlement report with seeded mismatches | The fake mirrors the provider capabilities that V5 must confirm; if V5 finds a gap the fake changes with the adapter contract. Provider is Proposed |
| SMS / OTP | Records messages; returns delivery receipts; can fail or delay; exposes the OTP to the test only through the test hook, never in logs | V4 is a field validation on real networks, not a fake test |
| WhatsApp / web push / email | Records messages; template-approved and not-approved states | R-08 fallback path testable |
| Maps | Fixed distances and geocodes; failure mode | |
| Object storage | In-memory fake behind the storage port; signed-URL expiry controllable | M01 AC-20 |
| Clock | Settable `Clock` and seeded calendar | `test-strategy.md` section 4 |

A fake is itself tested against the adapter contract so that fake and real adapter behave alike (same suite runs against the sandbox before the pilot).

## 5. Personas by role

Roles, not people. Each persona is a seeded account with a fixed phone in the test range.

| Role | Persona examples | Notes |
|---|---|---|
| Customer | New customer without subscription; individual with active subscription; low-balance wallet; customer with a Hindi locale; group member; payer who is not a member | One account per verified phone, several roles per account (DEC-059, FDE-Default, assumes pending client validation) |
| Cook | Approved cook with menu; cook on leave; cook with capacity 1; unverified payout destination; low-literacy Hindi-first cook (usability) | Cook usability is an Assumption (A-05) |
| Rider | Rider with 20-task day; rider offline for hours; rider on iOS; rider unassigned to a task (negative case) | Rider model is Pending (G-19) |
| Ops | Ops user who edits rules; Ops without rule-editor role; Ops handling alerts | Finance vs Ops view split is Proposed (G-75) |
| Finance | Finance user who approves refunds and releases payout runs; Finance without approval right | |
| System | Scheduler and provider webhooks, used as actors for job and webhook tests | |

Each module test specification lists which personas and fixtures it uses.
