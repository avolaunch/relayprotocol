# REM-02 — Repository Requirement Extraction Matrix
## Part 1 — Repository Foundations (Sections 1–5)

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Repository  
**Source Document:** *Relay Protocol v0.1 — Repository Model*  
**Status:** Founder Review Draft  
**Archive note:** Reconstructed from the original message archive; this historical draft has not yet passed the current source-alignment review.

---

# Purpose

This extraction matrix identifies every normative repository requirement contained within Sections 1–5 of the Repository Model.

Each extracted requirement represents a single editorial requirement that will later become one normative requirement within **EA-05-02 — Repository Requirements Catalogue**.

This document is intentionally **non-normative**. It captures editorial intent rather than specification wording.

---

# Repository Requirement Extraction Matrix

| RREM ID | Repository Section | Requirement Summary | Requirement Type | Normative Intent | Related Identity Requirements | Related Invariants | Editorial Notes |
|----------|--------------------|---------------------|------------------|------------------|-------------------------------|-------------------|-----------------|
| **RREM-0001** | 1. Definition | Every Relay Identity has one canonical Relay Repository. | Constitutional | MUST | REL-ID-001 | CI-01 | Defines repository existence. |
| **RREM-0002** | 1. Definition | Repository stores authorised records independently of applications. | Constitutional | MUST | REL-ID-003 | CI-03 | Repository ownership is application-independent. |
| **RREM-0003** | 1. Definition | Repository survives provider changes. | Constitutional | MUST | REL-ID-070 | CI-03 | Repository continuity. |
| **RREM-0004** | 1. Definition | Repository survives application changes. | Constitutional | MUST | REL-ID-003 | CI-03 | Operational independence. |
| **RREM-0005** | 1. Definition | Repository survives device replacement. | Behavioural | MUST | REL-ID-006 | CI-01 | Device independence. |
| **RREM-0006** | 1. Definition | Repository survives Handle changes. | Behavioural | MUST | REL-ID-025 | CI-01 | Handle independence. |
| **RREM-0007** | 1. Definition | Repository survives signing-key rotation. | Behavioural | MUST | REL-ID-055 | CI-05 | Key lifecycle. |
| **RREM-0008** | 1. Definition | Repository survives temporary service interruption. | Behavioural | MUST | REL-ID-066 | CI-03 | Availability continuity. |
| **RREM-0009** | 1. Definition | Repository survives migration between compatible implementations. | Behavioural | MUST | REL-ID-068 | CI-03 | Migration continuity. |
| **RREM-0010** | 1. Definition | Repository is the operational record system rather than a provider account or archive. | Architectural | MUST | — | CI-01 | Clarifies protocol concept. |
| **RREM-0011** | 2. Purpose | Repository preserves record continuity. | Constitutional | MUST | REL-ID-001 | CI-01 | Primary constitutional purpose. |
| **RREM-0012** | 2. Purpose | Repository enables records to be created through one application and used through another. | Behavioural | MUST | REL-ID-003 | CI-03 | Cross-application interoperability. |
| **RREM-0013** | 2. Purpose | Repository enables verification of record authorisation. | Behavioural | MUST | REL-ID-035 | CI-08 | Authorisation traceability. |
| **RREM-0014** | 2. Purpose | Repository enables inspection of repository history. | Behavioural | MUST | REL-ID-042 | CI-08 | Audit capability. |
| **RREM-0015** | 2. Purpose | Repository supports export in a standard format. | Behavioural | MUST | REL-ID-077 | CI-03 | Portability. |
| **RREM-0016** | 2. Purpose | Repository supports provider migration. | Behavioural | MUST | REL-ID-068 | CI-03 | Migration capability. |
| **RREM-0017** | 2. Purpose | Repository remains usable after migration. | Behavioural | MUST | REL-ID-070 | CI-03 | Post-migration continuity. |
| **RREM-0018** | 2. Purpose | Repository is the canonical source of records. | Constitutional | MUST | REL-ID-033 | CI-08 | Canonical authority. |
| **RREM-0019** | 2. Purpose | Derived copies, caches and indexes must not replace the canonical repository. | Constitutional | MUST NOT | — | CI-08 | Canonical authority protection. |
| **RREM-0020** | 3. Repository Authority | Repository is associated with exactly one Relay Identity. | Constitutional | MUST | REL-ID-008 | CI-01 | Identity association. |
| **RREM-0021** | 3. Repository Authority | Repository and Relay Identity remain conceptually distinct. | Constitutional | MUST | REL-ID-001 | CI-01 | Separation of concepts. |
| **RREM-0022** | 3. Repository Authority | Repository defines canonical record history. | Architectural | MUST | — | CI-08 | Repository responsibility. |
| **RREM-0023** | 3. Repository Authority | Repository defines organisation of records. | Architectural | MUST | — | CI-08 | Structural responsibility. |
| **RREM-0024** | 3. Repository Authority | Repository defines authorisation and verification of repository changes. | Architectural | MUST | REL-ID-035 | CI-08 | Repository governance. |
| **RREM-0025** | 4. Repository Components | Repository consists of defined protocol components. | Constitutional | MUST | — | CI-08 | Component model. |
| **RREM-0026** | 4. Repository Components | Repository components are portable between compliant providers. | Behavioural | MUST | REL-ID-077 | CI-03 | Portability requirement. |
| **RREM-0027** | 5. Repository Identifier | Repository possesses a unique Repository Identifier. | Constitutional | MUST | REL-ID-008 | CI-05 | Stable identifier. |
| **RREM-0028** | 5. Repository Identifier | Repository Identifier is provider-independent. | Constitutional | MUST NOT | REL-ID-018 | CI-03 | Provider neutrality. |
| **RREM-0029** | 5. Repository Identifier | Provider migration must not create a new Repository Identifier. | Behavioural | MUST NOT | REL-ID-067 | CI-05 | Identifier continuity. |
| **RREM-0030** | 5. Repository Identifier | Provider-specific internal identifiers must not replace the protocol Repository Identifier. | Constitutional | MUST NOT | REL-ID-018 | CI-03 | Protocol identifier supremacy. |

---

# Editorial Summary

**Sections reviewed:** 1–5

**Repository requirements extracted:** **30**

### Requirement Classification

| Type | Count |
|------|------:|
| Constitutional | 12 |
| Architectural | 5 |
| Behavioural | 13 |
| Compliance | 0 |

### Editorial Notes

The first five sections establish the constitutional model for the Relay Repository. They define the repository as the portable, canonical source of record truth for a Relay Identity, independent of providers, applications and operational infrastructure. They also introduce the Repository Identifier and distinguish protocol-level identity from provider-specific implementation details. These extracted requirements provide the foundation for all subsequent repository behaviours, including records, commits, migration and conformance.
