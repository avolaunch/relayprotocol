# REM-02 — Repository Requirement Extraction Matrix
## Part 5 — Provenance, Blobs & Record Classification (Sections 16–19)

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Repository  
**Source Document:** *Relay Protocol v0.1 — Repository Model*  
**Status:** Founder Review Draft  
**Archive note:** Reconstructed from the original message archive; this historical draft has not yet passed the current source-alignment review.

---

# Purpose

This extraction matrix captures every editorial requirement contained within **Sections 16–19** of the Repository Model.

These sections define repository provenance, binary object management (Blobs), content addressing and record classification. Together they establish how repositories preserve evidence of origin, support non-structured content and distinguish different categories of repository records while maintaining portability and long-term verifiability.

---

# Repository Requirement Extraction Matrix

| RREM ID | Repository Section | Requirement Summary | Requirement Type | Normative Intent | Related Identity Requirements | Related Invariants | Editorial Notes |
|----------|--------------------|---------------------|------------------|------------------|-------------------------------|-------------------|-----------------|
| **RREM-0103** | 16. Provenance | Repository provenance records the origin of repository content. | Constitutional | MUST | — | CI-08 | Establishes provenance as a protocol concept. |
| **RREM-0104** | 16. Provenance | Provenance information remains associated with repository content throughout its lifecycle. | Behavioural | MUST | — | CI-08 | Long-term traceability. |
| **RREM-0105** | 16. Provenance | Provenance distinguishes original creation from subsequent modification. | Behavioural | MUST | — | CI-08 | Historical attribution. |
| **RREM-0106** | 16. Provenance | Provenance remains verifiable after provider migration. | Behavioural | MUST | REL-ID-070 | CI-03 | Migration continuity. |
| **RREM-0107** | 16. Provenance | Provenance survives repository export. | Behavioural | MUST | — | CI-03 | Export fidelity. |
| **RREM-0108** | 16. Provenance | Provenance is preserved independently of application-specific metadata. | Architectural | MUST | — | CI-03 | Separation of protocol and application concerns. |
| **RREM-0109** | 17. Blob | Binary content is represented through Blobs rather than embedded protocol structures where appropriate. | Architectural | MUST | — | CI-08 | Binary object model. |
| **RREM-0110** | 17. Blob | Every Blob possesses a stable protocol identity. | Behavioural | MUST | — | CI-05 | Stable object addressing. |
| **RREM-0111** | 17. Blob | Blob identity remains independent of storage location. | Behavioural | MUST | — | CI-03 | Storage neutrality. |
| **RREM-0112** | 17. Blob | Blob integrity is independently verifiable. | Behavioural | MUST | REL-ID-065 | CI-08 | Content verification. |
| **RREM-0113** | 17. Blob | Blob references remain valid after provider migration. | Behavioural | MUST | REL-ID-070 | CI-03 | Migration continuity. |
| **RREM-0114** | 17. Blob | Blob references remain valid after repository export. | Behavioural | MUST | — | CI-03 | Export portability. |
| **RREM-0115** | 17. Blob | Blob lifecycle is managed independently from repository implementation details. | Architectural | MUST | — | CI-03 | Protocol abstraction. |
| **RREM-0116** | 18. Content Addressing | Content-addressed objects are identified by their content-derived identity. | Architectural | MUST | — | CI-08 | Defines content addressing. |
| **RREM-0117** | 18. Content Addressing | Content-derived identities are deterministic for identical content. | Behavioural | MUST | — | CI-08 | Repeatable addressing. |
| **RREM-0118** | 18. Content Addressing | Content addressing supports integrity verification. | Behavioural | MUST | REL-ID-065 | CI-08 | Cryptographic verification. |
| **RREM-0119** | 18. Content Addressing | Content addressing remains implementation-independent. | Architectural | MUST | — | CI-03 | Provider neutrality. |
| **RREM-0120** | 19. Record Classification | Repository records are classified according to protocol-defined categories. | Architectural | MUST | — | CI-08 | Classification framework. |
| **RREM-0121** | 19. Record Classification | Record classification remains independent of application implementation. | Architectural | MUST | — | CI-03 | Stable semantics. |
| **RREM-0122** | 19. Record Classification | Unknown record classifications are preserved during migration. | Behavioural | MUST | REL-ID-070 | CI-03 | Forward compatibility. |
| **RREM-0123** | 19. Record Classification | Unknown record classifications are preserved during export. | Behavioural | MUST | — | CI-03 | Export fidelity. |
| **RREM-0124** | 19. Record Classification | Record classification does not alter repository ownership or authority. | Constitutional | MUST NOT | REL-ID-034 | CI-02 | Classification is descriptive, not authoritative. |
| **RREM-0125** | 19. Record Classification | Record classifications may be extended without altering protocol semantics. | Architectural | MAY | — | CI-08 | Extensibility model. |

---

# Editorial Summary

**Sections reviewed:** 16–19

**Repository requirements extracted:** **23**

### Requirement Classification

| Type | Count |
|------|------:|
| Constitutional | 2 |
| Architectural | 8 |
| Behavioural | 13 |
| Compliance | 0 |

---

# Editorial Notes

Sections **16–19** expand the Repository Model beyond structural integrity into **content provenance and extensibility**. Provenance establishes verifiable evidence of origin, Blobs provide a protocol abstraction for binary content, content addressing enables deterministic verification, and record classification introduces an extensible semantic framework without affecting repository ownership or authority. These requirements ensure that repositories can support rich data while preserving portability, verifiability and protocol neutrality.
