# REM-02 — Repository Requirement Extraction Matrix
## Part 5 — Provenance, Blobs, Access Classification & Encryption (Sections 16–19)

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Repository  
**Source Document:** *Relay Protocol v0.1 — Repository Model*  
**Status:** Founder Review Draft  
**Archive note:** Reconstructed from the original message archive; this historical draft has not yet passed the current source-alignment review.

---

# Purpose

This extraction matrix captures the historical extraction entries for **Sections 16–19** of the Repository Model. Section 19 encryption requirements omitted from this historical draft are added in the remediation addendum.

Sections 16–19 cover provenance, Blobs and their content-derived identities, public/restricted/private access classification, and encryption. The rows below are corrected to match the source section structure; omitted Section 19 encryption requirements are recorded in the REM-02 remediation addendum.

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
| **RREM-0116** | 17.1 Content addressing | Where practical, a Blob’s protocol-level identity is derived from its content hash. | Behavioural | SHOULD | — | CI-08 | Preserve “where practical” and SHOULD strength. |
| **RREM-0117** | 17.1 Content addressing | Changing Blob content creates a new Blob identity. | Behavioural | MUST | — | CI-08 | Source states that changed Blob content creates a new identity. |
| **RREM-0118** | 17.1 Content addressing | The source uses a content hash as a Blob identity example; it does not define a separate hash-verification procedure in this subsection. | Editorial | SOURCE ACCOUNTING | — | CI-08 | Do not infer an additional validation operation from the example. |
| **RREM-0119** | 17.2 Storage location independence | A storage URL is not a Blob’s permanent identity; a Blob may move between providers while retaining its content hash. | Architectural | MUST NOT | — | CI-03 | Keep storage location separate from Blob identity. |
| **RREM-0120** | 18. Public, restricted and private records | Every Record has a defined access classification. | Behavioural | MUST | — | CI-08 | Direct source requirement. |
| **RREM-0121** | 18. Public, restricted and private records | Relay v0.1 MAY support Public, Restricted and Private classifications with the access meanings described by the source. | Architectural | MAY | — | CI-08 | Preserve the v0.1 permission and the source definitions. |
| **RREM-0122** | 18.1 Classification is not ownership | Making a Record public MUST NOT transfer ownership to applications, providers or observers. | Constitutional | MUST NOT | REL-ID-034 | CI-02 | Preserve the source’s ownership boundary. |
| **RREM-0123** | 18.1 Classification is not ownership | Public access and legal usage rights are separate questions. | Editorial | SOURCE ACCOUNTING | — | CI-02 | Explanatory distinction; does not itself define legal rights. |
| **RREM-0124** | 18.2 Classification changes | Changing classification affects future authorised access. | Behavioural | MUST | — | CI-08 | Direct source statement. |
| **RREM-0125** | 18.2 Classification changes | A classification change cannot guarantee deletion of copies obtained while access was valid. | Editorial | SOURCE ACCOUNTING | — | CI-08 | Preserve the source limitation; do not imply a retroactive deletion guarantee. |

---

# Editorial Summary

**Sections reviewed:** 16–19

**Repository requirements extracted:** **23**

### Requirement Classification

| Type | Count |
|------|------:|
| Constitutional | 2 |
| Architectural | 5 |
| Behavioural | 13 |
| Compliance | 0 |
| Editorial | 3 |

---

# Editorial Notes

Sections **16–19** expand the Repository Model beyond structural integrity into **content provenance and extensibility**. Provenance establishes verifiable evidence of origin, Blobs provide a protocol abstraction for binary content, content addressing enables deterministic verification, and record classification introduces an extensible semantic framework without affecting repository ownership or authority. These requirements ensure that repositories can support rich data while preserving portability, verifiability and protocol neutrality.
