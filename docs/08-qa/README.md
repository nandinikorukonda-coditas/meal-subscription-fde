# QA strategy and test framework: index

Purpose: index of the Dabba QA documents, their scope, how they relate to the spec acceptance criteria, and the register entries QA proposes.
Status: Proposed, not client-validated.

Written 2026-12-17. This folder is documentation only: no test code, no test files, no tool is chosen. Only DEC-002 and DEC-003 (React, NestJS, PostgreSQL, modular monolith, rider PWA; User-Decision, pending client validation) are decided; every test tool is **Proposed** with alternatives.

## 1. Documents

| File | Content |
|---|---|
| [test-strategy.md](test-strategy.md) | Levels (unit, integration on real PostgreSQL, contract, event/outbox, end-to-end, device, non-functional, UAT), fixed Clock rule, what is mocked, ownership, risk-based priorities |
| [spec-to-test-conventions.md](spec-to-test-conventions.md) | AC to test case ID rules, coverage rules, matrix columns, behaviour on spec change |
| [test-environments-and-data.md](test-environments-and-data.md) | Environments, seed data, anonymised data rule, fake adapters, personas by role |
| [non-functional-testing.md](non-functional-testing.md) | Load, concurrency, offline (V1), security, accessibility, languages, restore drill, reconciliation to the rupee |
| [uat-and-pilot-plan.md](uat-and-pilot-plan.md) | UAT per client checkpoint, S6 UAT, sign-off roles, pilot S7 |
| [defect-management.md](defect-management.md) | Severity, triage, defect classification (code bug, spec gap, requirement change) and register linkage |
| [entry-exit-criteria.md](entry-exit-criteria.md) | Test entry and exit per stage S0..S7, gates, Definition of Done for a module |
| [modules/README.md](modules/README.md) | Rule that module test specs follow Approved specs; status of the 14 modules |
| [modules/_template.md](modules/_template.md) | Template for a module test specification |

## 2. Scope

In scope: how the platform will be tested once modules are specified and approved, across modules M01..M09 and M11..M15 (M10 retired into M08, DEC-049), the cross-module success criteria S1..S9, NFR-01..NFR-10, the validations V1..V7, and UAT and pilot testing.
Out of scope: application code, test code, tool installation, schedule and dates (G-21), per-module test specifications (not until the spec is Approved), edits to registers, specs or the matrix.

## 3. Relationship to spec acceptance criteria

1. The spec's section 10 acceptance criteria are the test basis. QA does not add or change an AC.
2. Every AC gets at least one test case; every case cites an AC and a requirement (`spec-to-test-conventions.md`).
3. Pipeline: Source -> Requirement -> Gap/Decision -> Spec -> Plan -> Tasks -> Tests (CLAUDE.md). Tests are the last step; per-module test specifications wait for an Approved spec (CLAUDE.md rule 4; implementation-plan P-1).
4. Specs are Draft and 30 cross-spec inconsistencies are open (`docs/04-specs/_cross-spec-audit.md`); AC IDs may change. AC IDs are never reused (conventions section 5).
5. Where a test relies on an FDE-Default or User-Decision, it carries "assumes X, pending client validation". No test treats a Proposed or Pending item as a client requirement.
6. Numeric performance, availability and recovery targets are Proposed (`architecture.md` section 12); none is client-given.

## 4. Status of what is in this folder

| Content | Status |
|---|---|
| Levels, conventions, environments, defect process, entry and exit criteria | Proposed |
| Test tools and families named | Proposed, alternatives given, not decided |
| Numeric targets (load, availability, recovery, taps, page weight) | Proposed (architecture 12) or unset |
| Sign-off roles and named signers | Pending (client decision-maker not agreed, D-01, R-10) |
| Per-module test specifications | Not started: specs Draft |
| Client validation | None |

## 5. Contradictions and issues found while reading

| # | Finding | Where | Effect |
|---|---|---|---|
| 1 | M08's container criteria are `Box-01..13`, not `AC-nn`, and the matrix cites them that way for FR-22 | M08 spec; matrix | Case ID format needs a rule (conventions section 1 handles it; M08 should confirm) |
| 2 | Cross-module call signatures disagree in 11 blocking places | `_cross-spec-audit.md` items 1..11 | L3 contract suites for those edges cannot be written; listed in test-strategy section 3 |
| 3 | [BKL] Q-03 lists dependency "R-03", which in the backlog is a rider task but in the risk register R-03 is regulation of prepaid balances | [BKL] Q-03; assumptions-risks | Ambiguous reference; no effect on the QA design but the field test dependency should be checked |
| 4 | V1 pass condition and all NFR numbers are Proposed; implementation-plan S6 exit reads "meets the Proposed targets", so a pass can be declared against a number nobody agreed | implementation-plan S6; architecture 12 | Test-strategy TS-7 reports against Proposed targets as findings |
| 5 | Specs mark some ACs "(device)" (M08) which cannot run in CI; no device list or iOS-usage fact exists | M08 section 10; G-24 | Needs a device lab decision (entries below) |
| 6 | M13's event catalogue omits about 25 events other modules publish for it | audit item 18 | Event tests for M13 consumers are blocked until the catalogue is fixed |
| 7 | M01 AC-28 (restore drill) uses a recovery target that is only Proposed | M01; architecture 12 | Restore drill is reported against a Proposed target |
| 8 | Backlog Q-01 asks for "coverage on the order engine and ledger" without a figure | [BKL] Q-01 | Conventions use AC coverage as the gate; code coverage informational only (CV-7) |

## 6. Proposed register entries

For FDE review. QA has **not** edited any register. IDs below are placeholders; the FDE assigns real IDs.

### 6.1 Gaps (gap-tracker.md)

| Proposed ID | Gap | Suggested default (status: Proposed, needs FDE and client) | Source |
|---|---|---|---|
| G-QA-1 | Test tool selection is open (unit and integration runner, browser end-to-end, load, accessibility, container database in CI). Needs a decision before S1 | Choose from alternatives in test-strategy section 2; record as a DEC- | technology-stack T22 |
| G-QA-2 | Numeric non-functional targets are not client-given: API latency, order generation time, availability window, recovery point and time, page weight, "few taps" | Use architecture 12 values as Proposed; ask client or accept as FDE-Default | architecture 12; NFR-05, NFR-06 |
| G-QA-3 | No device list: which phones riders and cooks use, and whether any rider uses iOS. Needed to run V1 and "(device)" ACs | Build a lab from field-work answers ([BKL] D-02) | G-24, R-04, M08 section 10 |
| G-QA-4 | Staging size and hosting for load and restore tests unknown | Size staging like production once G-27 is answered | G-27, G-21 |
| G-QA-5 | Data rule for any staging copy of production data (masking, approval, retention) | Synthetic data only until decided (test-environments section 3) | G-27, CLAUDE.md rule 6 |
| G-QA-6 | Who translates and who reviews Hindi text, and the rule for terms (glossary) | A Hindi reviewer role signs off | NFR-07, DEC-006 |
| G-QA-7 | UAT participants, signers and the client decision-maker are not named; pilot size, run length and transition not defined | Roles listed in uat-and-pilot-plan; names Pending | D-01, R-10, G-36, Q34 |
| G-QA-8 | Delivery time vs sync time as the basis for charge day and payout week is "proposed here" in architecture and unspecified in M08/M09, which affects offline test expectations | Needs M08 and M09 specs to state it | architecture offline section; audit item 4 |
| G-QA-9 | Defect tracker and test-results store are not chosen | Choose with G-QA-1 | defect-management |

### 6.2 Conflicts (conflicts.md)

| Proposed | Conflict | Sources |
|---|---|---|
| X-QA-1 | The [BKL] Q-03 dependency "R-03" collides with risk ID R-03 (backlog task code vs register ID) | [BKL] Q-03; assumptions-risks |
| X-QA-2 | M08 criteria IDs `Box-nn` vs convention `AC-nn` used by every other spec and by the matrix column "Acceptance (spec AC IDs)" | M08 section 10; matrix FR-22 |

### 6.3 Assumptions and risks (assumptions-risks.md)

| Proposed | Item | Source |
|---|---|---|
| A-QA-1 (Assumption) | A QA role exists on the team and an offline-capable engineer and a device lab are available. Team is unknown | implementation-plan section 2 |
| R-QA-1 (Risk) | Contract tests cannot be completed while cross-spec inconsistencies are open, so integration defects surface late | `_cross-spec-audit.md` |
| R-QA-2 (Risk) | Concurrency and offline defects are probabilistic; a single green run gives false confidence | test-strategy 7, non-functional 2 and 3 |
| R-QA-3 (Risk) | Load and security testing sit in S6, after the money and capacity code is built; late findings on data access would reopen T7 | implementation-plan S6; V2 mitigates |
| R-QA-4 (Risk) | UAT signers unknown (R-10 widened) so S6 UAT and the pilot gate cannot be signed | uat-and-pilot-plan |

### 6.4 Client questions (questions-for-client.md)

| Proposed | Question | Current assumption |
|---|---|---|
| Q-QA-1 | Who signs UAT and gate decisions for the client, and what is the weekly slot? | Pending (D-01) |
| Q-QA-2 | Which phones and OS versions do cooks and riders use? Is any rider on iOS? | Unknown; test Android and iOS |
| Q-QA-3 | Can Dabba share a real settlement report sample and sample statements so reconciliation tests use realistic formats? | Fake files modelled on provider capabilities (V5) |
| Q-QA-4 | What does the client consider acceptable response time, uptime during the lunch window and recovery after a failure? | Architecture 12 values, Proposed |

### 6.5 Decisions needed from the FDE (decision-log.md)

| Proposed | Decision |
|---|---|
| DEC-QA-1 | Adopt AC coverage (every AC at least one case) as the module test gate, with code coverage informational (conventions CV-7) |
| DEC-QA-2 | Fixed Clock rule and "adapters only are mocked" rule as binding test conventions (status would be FDE-Default, needs client validation only if the client cares) |
| DEC-QA-3 | Test tool selection (G-QA-1) |
