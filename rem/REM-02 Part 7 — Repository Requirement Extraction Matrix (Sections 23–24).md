# REM-02 — Repository Requirement Extraction Matrix
## Part 7 — Export & Migration (Sections 23–24)

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Repository  
**Source Document:** *Relay Protocol v0.1 — Repository Model*  
**Status:** Founder Review Draft  
**Archive note:** Reconstructed from the original message archive; this historical draft has not yet passed the current source-alignment review.

---

# Purpose

This extraction matrix captures every editorial requirement contained within **Sections 23–24** of the Repository Model.

These sections define the Repository Model's portability guarantees through export and migration. They establish that a Relay Repository can be transferred between compliant providers or implementations while preserving identity, integrity, history, provenance and operational continuity.

---

# Repository Requirement Extraction Matrix

| RREM ID | Repository Section | Requirement Summary | Requirement Type | Normative Intent | Related Identity Requirements | Related Invariants | Editorial Notes |
|----------|--------------------|---------------------|------------------|------------------|-------------------------------|-------------------|-----------------|
| **RREM-0148** | 23. Export | Every Repository supports protocol-defined export. | Constitutional | MUST | REL-ID-077 | CI-03 | Export is a constitutional portability guarantee. |
| **RREM-0149** | 23. Export | Repository export preserves the complete canonical repository state. | Behavioural | MUST | — | CI-08 | Canonical state preservation. |
| **RREM-0150** | 23. Export | Repository export preserves repository history. | Behavioural | MUST | — | CI-08 | Historical continuity. |
| **RREM-0151** | 23. Export | Repository export preserves provenance information. | Behavioural | MUST | — | CI-08 | Provenance continuity. |
| **RREM-0152** | 23. Export | Repository export preserves repository identifiers. | Behavioural | MUST | REL-ID-009 | CI-05 | Stable repository identity. |
| **RREM-0153** | 23. Export | Repository export preserves repository schemas and metadata. | Behavioural | MUST | — | CI-08 | Complete semantic portability. |
| **RREM-0154** | 23. Export | Exported repositories remain independently verifiable. | Behavioural | MUST | REL-ID-065 | CI-08 | Verification survives export. |
| **RREM-0155** | 23. Export | Export format remains provider-independent. | Constitutional | MUST | REL-ID-018 | CI-03 | Prevents provider lock-in. |
| **RREM-0156** | 23. Export | Export does not require provider-specific information beyond protocol requirements. | Behavioural | MUST NOT | — | CI-03 | Protocol-first portability. |
| **RREM-0157** | 24. Migration | Repository migration preserves repository identity. | Constitutional | MUST | REL-ID-070 | CI-03 | Identity continuity. |
| **RREM-0158** | 24. Migration | Repository migration preserves repository history. | Behavioural | MUST | — | CI-08 | Historical continuity. |
| **RREM-0159** | 24. Migration | Repository migration preserves repository integrity. | Behavioural | MUST | REL-ID-065 | CI-08 | Integrity continuity. |
| **RREM-0160** | 24. Migration | Repository migration preserves provenance information. | Behavioural | MUST | — | CI-08 | Provenance continuity. |
| **RREM-0161** | 24. Migration | Repository migration preserves repository schemas. | Behavioural | MUST | — | CI-08 | Semantic continuity. |
| **RREM-0162** | 24. Migration | Repository migration preserves unknown collections and protocol extensions. | Behavioural | MUST | — | CI-03 | Forward compatibility. |
| **RREM-0163** | 24. Migration | Repository migration preserves Blob references. | Behavioural | MUST | — | CI-03 | Binary object continuity. |
| **RREM-0164** | 24. Migration | Repository migration preserves external reference metadata. | Behavioural | MUST | — | CI-03 | External linkage continuity. |
| **RREM-0165** | 24. Migration | Repository migration preserves commit history. | Behavioural | MUST | — | CI-08 | Commit chain continuity. |
| **RREM-0166** | 24. Migration | Repository migration preserves the Repository Head. | Behavioural | MUST | — | CI-08 | Current state continuity. |
| **RREM-0167** | 24. Migration | Repository migration remains independently verifiable. | Behavioural | MUST | REL-ID-065 | CI-08 | Independent validation. |
| **RREM-0168** | 24. Migration | Migration procedures remain implementation-neutral. | Architectural | MUST | — | CI-03 | Cross-provider interoperability. |
| **RREM-0169** | 24. Migration | Compliant implementations accept valid protocol exports from other compliant implementations. | Compliance | MUST | REL-ID-078 | CI-03 | Interoperability requirement. |
| **RREM-0170** | 24. Migration | Migration failure must not invalidate the source Repository. | Behavioural | MUST NOT | — | CI-08 | Prevents destructive migration semantics. |

---

# Editorial Summary

**Sections reviewed:** 23–24

**Repository requirements extracted:** **23**

### Requirement Classification

| Type | Count |
|------|------:|
| Constitutional | 3 |
| Architectural | 1 |
| Behavioural | 18 |
| Compliance | 1 |
| **Total** | **23** |

---

# Editorial Notes

Sections **23–24** express one of Relay's defining constitutional guarantees: **repositories are portable protocol objects rather than provider-owned assets**. Export and migration are therefore not convenience features but essential protocol capabilities. These requirements ensure that compliant implementations preserve repository identity, history, provenance, schemas, commits and integrity throughout transfer, while preventing provider-specific dependencies from undermining interoperability or long-term ownership.
