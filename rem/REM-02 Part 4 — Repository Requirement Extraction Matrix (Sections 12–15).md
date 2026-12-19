# REM-02 — Repository Requirement Extraction Matrix
## Part 4 — Commits, Repository Head & Integrity (Sections 12–15)

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Repository  
**Source Document:** *Relay Protocol v0.1 — Repository Model*  
**Status:** Founder Review Draft  
**Archive note:** Reconstructed from the original message archive; this historical draft has not yet passed the current source-alignment review.

---

# Purpose

This extraction matrix captures every editorial requirement contained within **Sections 12–15** of the Repository Model.

These sections define the Repository's commit model, the Repository Head, integrity verification and the cryptographic mechanisms that preserve repository consistency. Together they establish how repository state evolves through verifiable commits while maintaining a canonical current state and an independently verifiable history.

---

# Repository Requirement Extraction Matrix

| RREM ID | Repository Section | Requirement Summary | Requirement Type | Normative Intent | Related Identity Requirements | Related Invariants | Editorial Notes |
|----------|--------------------|---------------------|------------------|------------------|-------------------------------|-------------------|-----------------|
| **RREM-0081** | 12. Commit | Repository state changes are represented by Commits. | Constitutional | MUST | — | CI-08 | Defines the fundamental change mechanism. |
| **RREM-0082** | 12. Commit | Every Commit represents a discrete repository state transition. | Behavioural | MUST | — | CI-08 | State changes are atomic. |
| **RREM-0083** | 12. Commit | Every Commit records sufficient metadata to support independent verification. | Behavioural | MUST | REL-ID-065 | CI-08 | Verification metadata. |
| **RREM-0084** | 12. Commit | Every Commit identifies its authorising Controller or signing authority. | Behavioural | MUST | REL-ID-054 | CI-02 | Authority traceability. |
| **RREM-0085** | 12. Commit | Every Commit records its creation time. | Behavioural | MUST | — | CI-08 | Chronological ordering. |
| **RREM-0086** | 12. Commit | Every Commit records its relationship to previous repository state. | Behavioural | MUST | — | CI-08 | Commit chain integrity. |
| **RREM-0087** | 12. Commit | Every Commit preserves repository history. | Behavioural | MUST | — | CI-08 | Historical continuity. |
| **RREM-0088** | 12. Commit | Commits are immutable once accepted into repository history. | Constitutional | MUST | — | CI-08 | Immutable audit model. |
| **RREM-0089** | 13. Repository Head | Every Repository exposes a single canonical Repository Head representing the current state. | Constitutional | MUST | — | CI-08 | Defines the canonical current revision. |
| **RREM-0090** | 13. Repository Head | Repository Head changes only through valid Commit processing. | Behavioural | MUST | — | CI-08 | Prevents arbitrary state mutation. |
| **RREM-0091** | 13. Repository Head | Repository Head always references the latest accepted repository state. | Behavioural | MUST | — | CI-08 | Current state resolution. |
| **RREM-0092** | 13. Repository Head | Historical Commits remain accessible after Repository Head advances. | Behavioural | MUST | — | CI-08 | Preserves historical navigation. |
| **RREM-0093** | 13. Repository Head | Repository Head is distinguishable from historical repository states. | Architectural | MUST | — | CI-08 | Separates current and historical views. |
| **RREM-0094** | 14. Repository Integrity | Repository integrity is independently verifiable. | Constitutional | MUST | REL-ID-065 | CI-08 | Fundamental trust requirement. |
| **RREM-0095** | 14. Repository Integrity | Integrity verification detects unauthorised repository modification. | Behavioural | MUST | REL-ID-054 | CI-08 | Tamper detection. |
| **RREM-0096** | 14. Repository Integrity | Repository integrity verification remains valid after provider migration. | Behavioural | MUST | REL-ID-070 | CI-03 | Migration independence. |
| **RREM-0097** | 14. Repository Integrity | Repository integrity verification remains valid after repository export. | Behavioural | MUST | — | CI-03 | Export portability. |
| **RREM-0098** | 14. Repository Integrity | Integrity verification is independent of implementation-specific storage mechanisms. | Architectural | MUST | — | CI-03 | Storage neutrality. |
| **RREM-0099** | 15. Cryptographic Integrity | Repository cryptographic integrity relies on protocol-defined mechanisms rather than provider-specific implementations. | Constitutional | MUST | REL-ID-018 | CI-03 | Protocol independence. |
| **RREM-0100** | 15. Cryptographic Integrity | Cryptographic integrity mechanisms support long-term independent verification. | Behavioural | MUST | REL-ID-065 | CI-08 | Long-term verifiability. |
| **RREM-0101** | 15. Cryptographic Integrity | Repository cryptographic mechanisms remain valid across compliant implementations. | Compliance | MUST | REL-ID-078 | CI-03 | Cross-implementation interoperability. |
| **RREM-0102** | 15. Cryptographic Integrity | Repository cryptographic integrity is preserved during migration and export. | Behavioural | MUST | REL-ID-068 | CI-03 | Portable integrity guarantees. |

---

# Editorial Summary

**Sections reviewed:** 12–15

**Repository requirements extracted:** **22**

### Requirement Classification

| Type | Count |
|------|------:|
| Constitutional | 5 |
| Architectural | 2 |
| Behavioural | 14 |
| Compliance | 1 |

---

# Editorial Notes

Sections **12–15** establish the Repository's cryptographic trust model. Commits become the exclusive mechanism by which repository state evolves, while the Repository Head identifies the current canonical state without compromising the permanence of historical commits. Integrity is treated as a protocol property rather than an implementation feature, ensuring that verification remains independent of providers, storage technologies or migration events. These requirements form the foundation for later sections covering provenance, blobs, exports, forks and conformance.
