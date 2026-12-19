# REM-02 — Repository Requirement Extraction Matrix
## Part 9 — Deletion, Obligations & Required Operations (Sections 29–32)

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Repository  
**Source Document:** *Relay Protocol v0.1 — Repository Model*  
**Status:** Founder Review Draft  
**Archive note:** Reconstructed from the original message archive; this historical draft has not yet passed the current source-alignment review.

---

# Purpose

This extraction matrix captures every editorial requirement contained within **Sections 29–32** of the Repository Model.

These sections define repository deletion semantics, provider obligations, application obligations and the minimum operational capabilities required of compliant Repository implementations. Together they establish the responsibilities of protocol participants while maintaining the constitutional distinction between protocol rules and implementation choices.

---

# Repository Requirement Extraction Matrix

| RREM ID | Repository Section | Requirement Summary | Requirement Type | Normative Intent | Related Identity Requirements | Related Invariants | Editorial Notes |
|----------|--------------------|---------------------|------------------|------------------|-------------------------------|-------------------|-----------------|
| **RREM-0193** | 29. Repository Deletion | Repository deletion is a high-authority operation. | Constitutional | MUST | — | CI-08 | Direct source statement. |
| **RREM-0194** | 29. Repository Deletion | Deletion may affect canonical Records, Blobs, Commit availability, applications, relationships, external references and credentials. | Editorial | SOURCE ACCOUNTING | — | CI-08 | This is the source’s impact list, not a separate retention rule. |
| **RREM-0195** | 29. Repository Deletion | Deactivation, archival, erasure and Identity termination MUST NOT be represented as interchangeable operations. | Behavioural | MUST NOT | REL-ID-100 | CI-03 | Preserve the source’s named lifecycle distinctions. |
| **RREM-0196** | 29. Repository Deletion | Relay v0.1 SHOULD require a verified export or explicit waiver before a managed provider completes destructive Repository erasure. | Behavioural | SHOULD | — | CI-08 | Restore the source’s conditional safeguard and SHOULD strength. |
| **RREM-0197** | 29. Repository Deletion | The source distinguishes deactivation (no new commits; records remain available), archival (read-only), erasure (permanent removal where technically and legally possible) and Identity termination (retirement of the associated Identity). | Editorial | SOURCE ACCOUNTING | — | CI-08 | Lifecycle definitions; avoid inventing independent verification rules. |
| **RREM-0198** | 30. Provider Obligations | Providers implement the mandatory repository behaviours defined by the protocol. | Compliance | MUST | REL-ID-078 | CI-03 | Defines provider compliance. |
| **RREM-0199** | 30. Provider Obligations | Providers preserve canonical repository content. | Behavioural | MUST | — | CI-08 | Canonical state preservation. |
| **RREM-0200** | 30. Provider Obligations | Providers preserve repository integrity. | Behavioural | MUST | REL-ID-065 | CI-08 | Integrity responsibility. |
| **RREM-0201** | 30. Provider Obligations | Providers support protocol-defined export. | Behavioural | MUST | REL-ID-077 | CI-03 | Portability obligation. |
| **RREM-0202** | 30. Provider Obligations | Providers support protocol-defined migration. | Behavioural | MUST | REL-ID-068 | CI-03 | Migration obligation. |
| **RREM-0203** | 30. Provider Obligations | Providers do not acquire ownership of repositories through hosting. | Constitutional | MUST NOT | REL-ID-077 | CI-03 | Hosting does not imply ownership. |
| **RREM-0204** | 31. Application Obligations | Applications interact with repositories through protocol-defined behaviour. | Compliance | MUST | REL-ID-003 | CI-03 | Application interoperability. |
| **RREM-0205** | 31. Application Obligations | Applications distinguish canonical repository content from locally derived data. | Behavioural | MUST | — | CI-08 | Canonical separation. |
| **RREM-0206** | 31. Application Obligations | Applications preserve protocol identifiers when interacting with repositories. | Behavioural | MUST | REL-ID-009 | CI-05 | Stable identity references. |
| **RREM-0207** | 31. Application Obligations | An application MUST NOT require a person to surrender their Repository Identifier as a condition of use. | Constitutional | MUST NOT | — | CI-03 | Restore the specific source prohibition. |
| **RREM-0208** | 32. Required Operations | Compliant repositories support the protocol-defined minimum operation set. | Compliance | MUST | — | CI-03 | Minimum capability baseline. |
| **RREM-0209** | 32. Required Operations | Required operations behave consistently across compliant implementations. | Compliance | MUST | REL-ID-078 | CI-03 | Cross-implementation consistency. |
| **RREM-0210** | 32. Required Operations | Required operations preserve repository integrity. | Behavioural | MUST | REL-ID-065 | CI-08 | Integrity preserved during operations. |
| **RREM-0211** | 32. Required Operations | Required operations preserve repository history where applicable. | Behavioural | MUST | — | CI-08 | History preservation. |
| **RREM-0212** | 32. Required Operations | Required operations preserve repository portability. | Behavioural | MUST | REL-ID-070 | CI-03 | Portability maintained. |
| **RREM-0213** | 32. Required Operations | Required operations remain independent of provider-specific implementation details. | Architectural | MUST | — | CI-03 | Provider-neutral behaviour. |
| **RREM-0214** | 32. Required Operations | Required operations remain extensible through future protocol revisions. | Architectural | SHOULD | — | CI-03 | Supports protocol evolution. |

---

# Editorial Summary

**Sections reviewed:** 29–32

**Repository requirements extracted:** **22**

### Requirement Classification

| Type | Count |
|------|------:|
| Constitutional | 3 |
| Architectural | 2 |
| Behavioural | 11 |
| Compliance | 4 |
| Editorial | 2 |
| **Total rows** | **22** |

---

# Editorial Notes

Sections **29–32** define the operational responsibilities of the Repository subsystem. Repository deletion is treated as a protocol-governed lifecycle event rather than an implementation detail. Provider and application obligations clearly separate hosting responsibilities from ownership and protocol authority, while the required operations establish the minimum behavioural baseline for conformance. These sections complete the Repository's operational model before the final constitutional and compliance review in Sections 33–37.
