# REM-02 — Repository Requirement Extraction Matrix
## Part 2 — Records, Record URIs, Collections & Record Keys (Sections 6–9)

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Repository  
**Source Document:** *Relay Protocol v0.1 — Repository Model*  
**Status:** Founder Review Draft  
**Archive note:** Reconstructed from the original message archive; this historical draft has not yet passed the current source-alignment review.

---

# Purpose

This extraction matrix captures every editorial requirement contained within Sections **6–9** of the Repository Model.

These sections define the fundamental structure of records, their addressing model, collections and record keys. Together they establish how repository content is identified, organised and referenced independently of providers or applications.

---

# Repository Requirement Extraction Matrix

| RREM ID | Repository Section | Requirement Summary | Requirement Type | Normative Intent | Related Identity Requirements | Related Invariants | Editorial Notes |
|----------|--------------------|---------------------|------------------|------------------|-------------------------------|-------------------|-----------------|
| **RREM-0031** | 6. Record | Every Record is the smallest independently addressable structured object in a Relay Repository. | Constitutional | MUST | — | CI-08 | Defines the protocol unit of stored information. |
| **RREM-0032** | 6. Record | Every Record contains sufficient metadata to determine its type. | Behavioural | MUST | — | CI-08 | Required for interoperability. |
| **RREM-0033** | 6. Record | Every Record identifies its logical identity within the repository. | Behavioural | MUST | REL-ID-008 | CI-08 | Enables stable addressing. |
| **RREM-0034** | 6. Record | Every Record identifies its authorising identity. | Behavioural | MUST | REL-ID-044 | CI-02 | Authority traceability. |
| **RREM-0035** | 6. Record | Every Record records its creation time. | Behavioural | MUST | — | CI-08 | Supports chronology. |
| **RREM-0036** | 6. Record | Every Record identifies its current version. | Behavioural | MUST | — | CI-08 | Version tracking. |
| **RREM-0037** | 6. Record | Every Record declares its governing schema. | Behavioural | MUST | — | CI-08 | Schema compliance. |
| **RREM-0038** | 6. Record | Every Record stores its structured content. | Behavioural | MUST | — | CI-08 | Repository payload. |
| **RREM-0039** | 6. Record | Every Record contains an integrity hash. | Behavioural | MUST | — | CI-08 | Integrity verification. |
| **RREM-0040** | 6. Record | Where required, Records include a valid signature. | Behavioural | MUST | REL-ID-056 | CI-08 | Signature support. |
| **RREM-0041** | 7. Record URI | Every Record has a stable protocol-level URI. | Constitutional | MUST | REL-ID-009 | CI-05 | Permanent addressing. |
| **RREM-0042** | 7. Record URI | Record URIs remain unchanged after provider migration. | Behavioural | MUST NOT | REL-ID-070 | CI-03 | Migration continuity. |
| **RREM-0043** | 7. Record URI | Record URIs remain unchanged when accessed through different applications. | Behavioural | MUST NOT | REL-ID-003 | CI-03 | Cross-application stability. |
| **RREM-0044** | 7. Record URI | Record URIs remain unchanged when record content changes. | Behavioural | MUST NOT | — | CI-05 | Logical identity persists across revisions. |
| **RREM-0045** | 7. Record URI | Record URIs remain unchanged when Handles change. | Behavioural | MUST NOT | REL-ID-025 | CI-05 | Handle independence. |
| **RREM-0046** | 7. Record URI | Record URIs identify logical records rather than individual versions. | Architectural | MUST | — | CI-08 | Versioning separated from identity. |
| **RREM-0047** | 7. Record URI | Individual versions may be identified independently. | Architectural | MAY | — | CI-08 | Supports historical verification. |
| **RREM-0048** | 8. Collection | Records are organised into Collections. | Architectural | MUST | — | CI-08 | Fundamental repository organisation. |
| **RREM-0049** | 8. Collection | Collections group records sharing a schema family. | Architectural | MUST | — | CI-08 | Schema grouping. |
| **RREM-0050** | 8. Collection | Applications request access by Collection. | Behavioural | SHOULD | — | CI-08 | Scoped interoperability. |
| **RREM-0051** | 8.1 Collection Ownership | Schema namespaces identify schema publishers rather than record owners. | Constitutional | MUST | REL-ID-001 | CI-01 | Ownership separation. |
| **RREM-0052** | 8.1 Collection Ownership | Schema publishers do not own records created with their schemas. | Constitutional | MUST NOT | REL-ID-001 | CI-01 | Prevents implicit ownership transfer. |
| **RREM-0053** | 8.2 Core & External Collections | Relay may define protocol-level core collections. | Architectural | MAY | — | CI-08 | Extensible architecture. |
| **RREM-0054** | 8.2 Core & External Collections | Third parties may define application-specific collections. | Architectural | MAY | — | CI-08 | Ecosystem extensibility. |
| **RREM-0055** | 8.2 Core & External Collections | Unknown collections are preserved during migration. | Behavioural | MUST | REL-ID-070 | CI-03 | Prevents data loss. |
| **RREM-0056** | 8.2 Core & External Collections | Unknown collections are preserved during export. | Behavioural | MUST | — | CI-03 | Export fidelity. |
| **RREM-0057** | 9. Record Key | Every Record has a unique Record Key within its Collection. | Behavioural | MUST | — | CI-08 | Stable record identity. |
| **RREM-0058** | 9. Record Key | Record Keys remain stable throughout a logical record's lifetime. | Behavioural | MUST | — | CI-05 | Key permanence. |
| **RREM-0059** | 9. Record Key | Record Keys should be non-semantic where practical. | Architectural | SHOULD | — | CI-05 | Avoid semantic coupling. |
| **RREM-0060** | 9. Record Key | Record Keys remain independent of titles, filenames and labels. | Behavioural | MUST | — | CI-05 | Mutable presentation separated from identity. |

---

# Editorial Summary

**Sections reviewed:** 6–9

**Repository requirements extracted:** **30**

### Requirement Classification

| Type | Count |
|------|------:|
| Constitutional | 4 |
| Architectural | 8 |
| Behavioural | 18 |
| Compliance | 0 |

### Editorial Notes

These sections define the repository's addressing and organisational model. They establish that records have stable protocol identities, collections organise records without affecting ownership, and record keys remain permanent despite changes to titles, content or presentation. Together with Part 1, these requirements form the constitutional foundation for repository content management and interoperability.
