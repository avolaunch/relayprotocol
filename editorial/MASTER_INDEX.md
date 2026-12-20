# Relay Editorial Workspace

# MASTER_INDEX

**Document:** MASTER_INDEX.md  
**Status:** Current (Living Document)

---

# Purpose

The Master Index is the primary navigation document for the Relay editorial workspace.

It is not normative.

It introduces no new protocol behaviour.

It is not part of the numbered Editorial Audit series and should evolve as the workspace evolves.

Its purpose is to provide a single reference point linking the design corpus, editorial audits, requirement extraction, extraction review, requirements catalogues, editorial decisions, invariants, terminology and future specification work.

---

# Editorial Workspace

## Design Phase

The v0.1 design corpus contains 16 design documents:

| ID | Design Note | Status |
|---|---|---|
| 00 | `design-notes/00-relay-at-a-glance.md` | Present |
| 01 | `design-notes/01-identity-model.md` | Present |
| 02 | `design-notes/02-repository-model.md` | Present |
| 03 | `design-notes/03-record-model.md` | Present |
| 04 | `design-notes/04-application-and-permission-model.md` | Present |
| 05 | `design-notes/05-relationship-model.md` | Present |
| 06 | `design-notes/06-migration-and-portability-model.md` | Present |
| 07 | `design-notes/07-commit-and-verification-model.md` | Present |
| 08 | `design-notes/08-discovery-and-resolution-model.md` | Present |
| 09 | `design-notes/09-schema-and-interoperability-model.md` | Present |
| 10 | `design-notes/10-event-and-synchronisation-model.md` | Present |
| 11 | `design-notes/11-ecosystem-roles.md` | Present |
| 12 | `design-notes/12-provider-compliance-model.md` | Present |
| 13 | `design-notes/13-application-and-client-compliance-model.md` | Present |
| 14 | `design-notes/14-conformance-testing-model.md` | Present |
| 15 | `design-notes/15-governance-and-evolution-model.md` | Present |

The design corpus remains the authoritative source for requirement extraction.

## Editorial Phase

| ID | Deliverable | Status |
|---|---|---|
| EA-01 | Structural Audit | Complete |
| EA-02 | Duplicate Definition Analysis | Complete |
| EA-03 | Protocol Invariants | Complete |
| EA-04 | Canonical Terminology Map | Complete |
| EA-05 | Requirements Audit | Complete |
| EA-06 | Consistency Audit | In progress — `EA-06-01` started |
| EA-07 | Consolidation Blueprint | Planned |

### Completed foundational editorial audits

- `editorial/EA-01 Structural Audit.md`
- `editorial/EA-02 Duplicate Definition Analysis.md`
- `editorial/EA-03 Protocol Invariants.md`
- `editorial/EA-04 Canonical Terminology Map.md`

---

# EA-05 — Requirements Audit

EA-05 is being executed subsystem by subsystem. Requirement Extraction Matrices (`REM`) preserve source traceability; extraction review verifies those matrices before canonical catalogue generation; catalogue parts consolidate verified requirements without losing source mapping.

## Requirement Extraction

| REM | Source Model | Repository State | Status |
|---|---|---|---|
| REM-01 | `01-identity-model.md` | Parts 1–5; `IREM-0001`–`IREM-0070` | **Complete and verified** |
| REM-02 | `02-repository-model.md` | Parts 1–10; `RREM-0001`–`RREM-0232`, plus remediation addendum through `RREM-0282` | **Complete and verified** |
| REM-03 | `03-record-model.md` | Complete; verified | **Complete and verified** |
| REM-04 | `04-application-and-permission-model.md` | Complete; verified | **Complete and verified** |
| REM-05 | `05-relationship-model.md` | Complete; verified | **Complete and verified** |
| REM-06 | `06-migration-and-portability-model.md` | Complete; verified | **Complete and verified** |
| REM-07 | `07-commit-and-verification-model.md` | Complete; verified | **Complete and verified** |
| REM-08 | `08-discovery-and-resolution-model.md` | Complete; verified | **Complete and verified** |
| REM-09 | `09-schema-and-interoperability-model.md` | Complete; verified | **Complete and verified** |
| REM-10 | `10-event-and-synchronisation-model.md` | Complete; verified | **Complete and verified** |
| REM-11 | `11-ecosystem-roles-model.md` | Complete; verified | **Complete and verified** |
| REM-12 | `12-provider-compliance-model.md` | Complete; verified | **Complete and verified** |
| REM-13 | `13-application-and-client-compliance-model.md` | Complete; verified | **Complete and verified** |
| REM-14 | `14-conformance-testing-model.md` | Complete; verified | **Complete and verified** |
| REM-15 | `15-governance-and-evolution-model.md` | Complete; verified | **Complete and verified** |

### REM-03 — Record extraction files

- `rem/REM-03 Part 1 — Record Requirement Extraction Matrix (Sections 1–5).md`
- `rem/REM-03 Part 2 — Record Requirement Extraction Matrix (Sections 6–10).md`
- `rem/REM-03 Part 3 — Record Requirement Extraction Matrix (Sections 11–15).md`
- `rem/REM-03 Part 4 — Record Requirement Extraction Matrix (Sections 16–20).md`
- `rem/REM-03 Part 5 — Record Requirement Extraction Matrix (Sections 21–25).md`
- `rem/REM-03 Part 6 — Record Requirement Extraction Matrix (Sections 26–30).md`
- `rem/REM-03 Part 7 — Record Requirement Extraction Matrix (Sections 31–35).md`
- `rem/REM-03 Part 8 — Record Requirement Extraction Matrix (Sections 36–40).md`
- `rem/REM-03 Part 9 — Record Requirement Extraction Matrix (Sections 41–45).md`
- `rem/REM-03 Part 10 — Record Requirement Extraction Matrix (Sections 46–48).md`

Committed REM-03 review artefacts:

- `rem/REM-03R-01 — Record Requirement Extraction Review.md`
- `rem/REM-03R-02 — Record Requirement Remediation Verification.md`

The reviewed extraction accounts for `REM-03-001` through `REM-03-483`. Illustrative examples and open questions retain non-normative status, and Section 47 assumptions remain explicitly **PROVISIONAL v0.1**.

### REM-04 — Application and Permission extraction files

REM-04 consists of 15 committed parts covering source Sections 1–70 and the continuous range `REM-04-001` through `REM-04-831`.

- Parts 1–13 cover five-section blocks from Sections 1–65;
- Part 14 covers Sections 66–67;
- Part 15 covers Sections 68–70.

The extraction was reviewed and remediated. It retains 134 illustrative entries as explicitly non-normative, keeps `REM-04-793`–`REM-04-804` as unresolved Open Design Issues, preserves `REM-04-805`–`REM-04-827` as **PROVISIONAL v0.1**, and treats `REM-04-831` as a non-normative model-boundary hand-off.

### REM-05 — Relationship extraction files

REM-05 consists of 12 committed parts covering source Sections 1–60 and the continuous extraction range `REM-05-001` through `REM-05-673`.

The extraction was subsequently reviewed and remediated. Its special-status accounting is authoritative for catalogue treatment:

- `REM-05-291`–`REM-05-295`: non-normative model examples;
- `REM-05-636`–`REM-05-645`: non-normative unresolved Open Design Issues;
- `REM-05-646`–`REM-05-671`: explicitly **PROVISIONAL v0.1**;
- `REM-05-673`: non-normative model-boundary hand-off.

---

# Extraction Review / Verification

| Extraction | Review / Verification | Status |
|---|---|---|
| REM-01 | `REM-01R-01` review + `REM-01R-02` remediation verification | **Verified** |
| REM-02 | `REM-02R-01` review + `REM-02R-02` remediation verification | **Verified** |
| REM-03 | `REM-03R-01` review + `REM-03R-02` remediation verification | **Verified** |
| REM-04 | `REM-04R-01` review + `REM-04R-02` remediation verification | **Verified** |
| REM-05 | `REM-05R-01` review + `REM-05R-02` remediation verification | **Verified** |

Committed REM-04 review artefacts:

- `rem/REM-04R-01 — Application and Permission Requirement Extraction Review.md`
- `rem/REM-04R-02 — Application and Permission Requirement Extraction Remediation Verification.md`

`REM-04R-01` identified missing Sections 68–70, example promotion and Section 67 strength inflation. The extraction was remediated, and `REM-04R-02` verified complete coverage and catalogue readiness.

Committed REM-05 review artefacts:

- `rem/REM-05R-01 — Relationship Requirement Extraction Review.md`
- `rem/REM-05R-02 — Relationship Requirement Extraction Remediation Verification.md`

`REM-05R-01` identified targeted extraction defects, including normative promotion of examples, descriptive possibilities, open questions, provisional assumptions and the final model-boundary hand-off. The REM-05 extraction was remediated and `REM-05R-02` verified it as ready for Requirements Catalogue generation.

---

# Requirements Catalogue

## EA-05-01 — Identity

Committed catalogue artefacts include:

- `editorial/EA-05-01 Part 1 - Identity Foundations v2.md`
- `editorial/EA-05-01 Part 2 - Relay Identifier v2.md`
- `editorial/EA-05-01 Part 3 - Handles v2.md`
- `editorial/EA-05-01 Part 4 - Identity Documents.md`
- `editorial/EA-05-01 Part 5 - Controller & Authority.md`
- `editorial/EA-05-01 Part 6 - Keys & Authority Model.md`
- `editorial/EA-05-01 Part 7 - Provider Independence Migration.md`
- `editorial/EA-05-01 Part 8 - Recovery.md`
- `editorial/EA-05-01 Part 9 - Lifecycle & Identity States.md`
- `editorial/EA-05-01 Part 10 - Compliance Requirements.md`
- `editorial/EA-05-01 Part 11 - Final Consolidation.md`
- `editorial/EA-05-01 - Identity Requirements Catalogue v1.0.md`

**Catalogue status:** reviewed and canonical v1.0. REM-01 Parts 1–5 and both review artefacts are reconstructed and verified; the asterisk marking the legacy format is retired.

## EA-05-02 — Repository

Committed catalogue artefacts include Parts 1–10 and:

- `editorial/EA-05-02 - Repository Requirements Catalogue v1.0.md`

**Catalogue status:** reviewed and canonical v1.0. REM-02 Parts 1–10 and both review artefacts are reconstructed and verified; the asterisk marking the legacy format is retired.

## EA-05-03 — Record

Committed catalogue artefacts include:

- `editorial/EA-05-03 Part 1 — Record Requirements Catalogue.md` through `editorial/EA-05-03 Part 45 — Record Requirements Catalogue.md`;
- `editorial/EA-05R-03 — Record Requirements Catalogue Review.md`; and
- `editorial/EA-05-03 - Record Requirements Catalogue v1.0.md`.

**Catalogue status:** **Canonical v1.0.** The reviewed catalogue contains `REL-REC-001` through `REL-REC-313` with continuous numbering and complete accounting for `REM-03-001` through `REM-03-483`.

Founder disposition carries the ten Section 46 questions forward as explicit non-normative open issues and retains `REL-REC-295` through `REL-REC-311` as **PROVISIONAL v0.1**.

## EA-05-04 — Application and Permission

Committed catalogue artefacts:

- `editorial/EA-05-04 Part 1 — Application and Permission Requirements Catalogue.md`
- `editorial/EA-05-04 Part 2 — Application and Permission Requirements Catalogue.md`

**Catalogue status:** canonical v1.0; catalogue review complete. REM-04 Parts 1–15 and both REM-04R review artefacts are complete and verified.

## EA-05-05 — Relationship

Committed catalogue artefacts:

- `editorial/EA-05-05 Part 1 — Relationship Requirements Catalogue.md`
- `editorial/EA-05-05 Part 2 — Relationship Requirements Catalogue.md`
- `editorial/EA-05-05 Part 3 — Relationship Requirements Catalogue.md`
- `editorial/EA-05-05 Part 4 — Relationship Requirements Catalogue.md`
- `editorial/EA-05-05 Part 5 — Relationship Requirements Catalogue.md`
- `editorial/EA-05-05 Part 6 — Relationship Requirements Catalogue.md`
- `editorial/EA-05-05 Part 7 — Relationship Requirements Catalogue.md`
- `editorial/EA-05-05 Part 8 — Relationship Requirements Catalogue.md`
- `editorial/EA-05-05 Part 9 — Relationship Requirements Catalogue.md`
- `editorial/EA-05-05 Part 10 — Relationship Requirements Catalogue.md`
- `editorial/EA-05-05 Part 11 — Relationship Requirements Catalogue.md`
- `editorial/EA-05-05 Part 12 — Relationship Requirements Catalogue.md`
- `editorial/EA-05-05 Part 13 — Relationship Requirements Catalogue.md`
- `editorial/EA-05-05 Part 14 — Relationship Requirements Catalogue.md`
- `editorial/EA-05-05 Part 15 — Relationship Requirements Catalogue.md`
- `editorial/EA-05-05 Part 16 — Relationship Requirements Catalogue.md`
- `editorial/EA-05-05 Part 17 — Relationship Requirements Catalogue.md`
- `editorial/EA-05-05 Part 18 — Relationship Requirements Catalogue.md`
- `editorial/EA-05-05 Part 19 — Relationship Requirements Catalogue.md`
- `editorial/EA-05-05 Part 20 — Relationship Requirements Catalogue.md`
- `editorial/EA-05-05 Part 21 — Relationship Requirements Catalogue.md`
- `editorial/EA-05-05 Part 22 — Relationship Requirements Catalogue.md`
- `editorial/EA-05-05 Part 23 — Relationship Requirements Catalogue.md`
- `editorial/EA-05-05 Part 24 — Relationship Requirements Catalogue.md`
- `editorial/EA-05-05 Part 25 — Relationship Requirements Catalogue.md`
- `editorial/EA-05-05 Part 26 — Relationship Requirements Catalogue.md`
- `editorial/EA-05-05 Part 27 — Relationship Requirements Catalogue.md`

**Catalogue status:** canonical and reviewed. Parts 1–27 are complete; the canonical Relationship requirement range is `REL-REL-001` through `REL-REL-432`.

Special-status catalogue accounting is preserved:

- `REM-05-291`–`REM-05-295` generated no normative `REL-REL` identifiers;
- `REM-05-636`–`REM-05-645` generated no normative `REL-REL` identifiers;
- `REM-05-646`–`REM-05-671` remain explicitly **PROVISIONAL v0.1** and are represented by `REL-REL-416`–`REL-REL-431`;
- `REM-05-673` generated no normative `REL-REL` identifier;
- `REL-REL-432` is the final canonical Relationship requirement.

No separate consolidated `EA-05-05 ... v1.0` file is presently committed; Parts 1–27 are the completed canonical Relationship catalogue series currently present in the repository.

---

# Editorial Progress

## EA-05 Model Status

The complete project status below reflects the confirmed 11 December progress state. The asterisks on REM-01 and REM-02 marked their legacy creation format; both extractions and reviews have now been reconstructed and verified, so those markers are retired.

| Model | REM | REM Review | EA | EA Review | Canonical |
|---|---|---|---|---|---|
| 01 Identity | ✅ | ✅ | ✅ | ✅ | ✅ |
| 02 Repository | ✅ | ✅ | ✅ | ✅ | ✅ |
| 03 Record | ✅ | ✅ | ✅ | ✅ | ✅ |
| 04 Application & Permission | ✅ | ✅ | ✅ | ✅ | ✅ |
| 05 Relationship | ✅ | ✅ | ✅ | ✅ | ✅ |
| 06 Migration & Portability | ✅ | ✅ | ✅ | ✅ | ✅ |
| 07 Commit & Verification | ✅ | ✅ | ✅ | ✅ | ✅ |
| 08 Discovery & Resolution | ✅ | ✅ | ✅ | ✅ | ✅ |
| 09 Schema & Interoperability | ✅ | ✅ | ✅ | ✅ | ✅ |
| 10 Event & Synchronisation | ✅ | ✅ | ✅ | ✅ | ✅ |
| 11 Ecosystem Roles | ✅ | ✅ | ✅ | ✅ | ✅ |
| 12 Provider Compliance | ✅ | ✅ | ✅ | ✅ | ✅ |
| 13 Application & Client Compliance | ✅ | ✅ | ✅ | ✅ | ✅ |
| 14 Conformance Testing | ✅ | ✅ | ✅ | ✅ | ✅ |
| 15 Governance & Evolution | ✅ | ✅ | ✅ | ✅ | ✅ |

## Design Notes

**Complete as a design corpus:** Design Notes 00–15 are present.

## Requirements Audit

EA-05 is complete across all 15 models. REM-01 and REM-02 have been reconstructed from their legacy drafting history and verified. All extraction, review, catalogue and canonical stages are complete. EA-06 is in progress; EA-07 remains the next planned phase.

## Current State

The design corpus contains all 16 design notes. EA-05 is complete across Models 01–15, with extraction, review, catalogue, catalogue review and canonicalisation complete for every model. The legacy asterisks formerly used for REM-01 and REM-02 are retired following reconstruction and verification. EA-06 is in progress; EA-07 remains planned downstream.

---

# Recommended Next Step

Complete the findings and dispositions in `editorial/EA-06-01 — Cross-Model Consistency Audit.md`, then proceed to **EA-07 — Consolidation Blueprint**.

---

## Document Status

**MASTER_INDEX.md — Current**

This document is intended to evolve alongside the editorial workspace. It is a navigation aid rather than a completed audit.
