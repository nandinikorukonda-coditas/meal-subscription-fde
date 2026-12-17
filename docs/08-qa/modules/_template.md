# <Mxx> <Module name>: test specification

Purpose: the test cases that prove every acceptance criterion of the <Mxx> spec.
Status: Proposed, not client-validated. Use only when the <Mxx> spec is Approved (CLAUDE.md rule 4).

## 1. Header

| Field | Value |
|---|---|
| Module | <Mxx> |
| Spec file and version | <path>, version <n>, status Approved on <date> by <role> |
| Spec AC count | <n> (IDs AC-01..AC-nn; Box-nn etc. as written in the spec) |
| Test specification version | <n>, <date> |
| Author / reviewer (roles) | QA / FDE |
| Test status | designed / automated / passed / signed off |
| Register items referenced | G-, X-, DEC- that affect these tests |

## 2. AC-to-case table

One row per case. Every AC appears at least once; every case cites an AC and a requirement ID (`../spec-to-test-conventions.md`).

| Case ID | AC | Requirement | Level (L1..L8) | Preconditions and Clock instant | Persona | Steps (short) | Expected result | Assumes (DEC-, pending client validation) | Automation | Status |
|---|---|---|---|---|---|---|---|---|---|---|
| TC-<Mxx>-AC-01-01 | AC-01 | | | | | | | | Automated / Manual / Device | Designed / Blocked (reg ID) / Retired |

Coverage summary: ACs <n>, ACs with at least one case <n>, cases <n>, Blocked <n>, Retired <n>.

Contract cases (one block per provided edge): `TC-<Mxx>-CT-<caller>-nn`, listing each operation and each refusal reason of spec 7.1.
Event cases: `TC-<Mxx>-EV-<Event>-nn` for each published event and each consumed event.

## 3. Data and fixtures

| Fixture | Contents | Seed set (`../test-environments-and-data.md`) | Rule versions seeded (key, value, effective date) |
|---|---|---|---|

Fake adapters needed: <list>. Fixed Clock instants used: <list, including IST boundaries>.

## 4. Environment

Levels run where (CI, staging, device lab); special infrastructure (parallel runner, two scheduler instances, provider sandbox); neighbour modules real or stubbed (stubs must pass the provider contract suite).

## 5. Non-functional cases

| Case ID | NFR / success criterion | Description | Proposed target (label as Proposed) | Reference (`../non-functional-testing.md`) |
|---|---|---|---|---|

High-risk areas that apply to this module and the extra cases for each: money / capacity concurrency / offline / idempotency / effective dating / Hindi and English.

## 6. Open dependencies

| Item | Type (Pending, FDE-Default, User-Decision, audit item, blocked edge) | Effect on tests | Register ID |
|---|---|---|---|

Every FDE-Default or User-Decision relied on reads: "assumes X, pending client validation (DEC-nnn)".

## 7. Defects found (links only)

| Defect | Kind (code bug / spec gap / requirement change) | Case | Register ID |
|---|---|---|---|

## 8. Sign-off

| Role | Name field left blank until named | Date | Result |
|---|---|---|---|
| QA lead | | | |
| Engineering lead | | | |
| FDE | | | |

Definition of Done checklist: `../entry-exit-criteria.md` section 4.
