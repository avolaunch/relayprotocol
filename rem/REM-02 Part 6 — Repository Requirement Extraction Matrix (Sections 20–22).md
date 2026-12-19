# REM-02 — Repository Requirement Extraction Matrix
## Part 6 — Schemas, Derived Records & External References (Sections 20–22)

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Repository  
**Source Document:** *Relay Protocol v0.1 — Repository Model*  
**Status:** Founder Review Draft  
**Archive note:** Reconstructed from the original message archive; this historical draft has not yet passed the current source-alignment review.

---

# Purpose

This extraction matrix captures every editorial requirement contained within **Sections 20–22** of the Repository Model.

These sections define how repository data achieves interoperability through schemas, how derived records are distinguished from canonical records, and how repositories reference external resources without compromising repository integrity, portability or long-term verification.

---

# Repository Requirement Extraction Matrix

| RREM ID | Repository Section | Requirement Summary | Requirement Type | Normative Intent | Related Identity Requirements | Related Invariants | Editorial Notes |
|----------|--------------------|---------------------|------------------|------------------|-------------------------------|-------------------|-----------------|
| **RREM-0126** | 20. Schemas | Repository Records conform to an associated schema. | Architectural | MUST | — | CI-08 | Establishes schema-driven interoperability. |
| **RREM-0127** | 20. Schemas | Every Record identifies the governing schema used for validation. | Behavioural | MUST | — | CI-08 | Explicit schema association. |
| **RREM-0128** | 20. Schemas | Schemas possess stable protocol identities. | Architectural | MUST | — | CI-08 | Schema identification. |
| **RREM-0129** | 20. Schemas | Schema identity remains independent of implementation or provider. | Constitutional | MUST | — | CI-03 | Provider-neutral schemas. |
| **RREM-0130** | 20. Schemas | Unknown schemas are preserved during repository migration. | Behavioural | MUST | REL-ID-070 | CI-03 | Forward compatibility. |
| **RREM-0131** | 20. Schemas | Unknown schemas are preserved during repository export. | Behavioural | MUST | — | CI-03 | Export fidelity. |
| **RREM-0132** | 20. Schemas | Schema evolution preserves compatibility according to protocol rules. | Behavioural | SHOULD | — | CI-08 | Controlled schema evolution. |
| **RREM-0133** | 20. Schemas | Schema validation remains implementation-independent. | Architectural | MUST | — | CI-03 | Consistent validation behaviour. |
| **RREM-0134** | 21. Canonical and derived records | The Repository SHOULD distinguish canonical Records from derived Records. | Architectural | SHOULD | — | CI-08 | Preserve the source’s SHOULD strength. |
| **RREM-0135** | 21. Canonical and derived records | Derived Records MUST identify their source Records where possible. | Behavioural | MUST | — | CI-08 | Preserve the source’s “where possible” qualification. |
| **RREM-0136** | 21. Canonical and derived records | An application MUST NOT silently promote an external inference into the person’s canonical Repository without permission. | Constitutional | MUST NOT | — | CI-08 | Preserve the source’s “silently” and permission conditions. |
| **RREM-0137** | 21. Canonical and derived records | Derived Records MUST identify the producing system, derivation time, and whether they are canonical or cached. | Behavioural | MUST | — | CI-08 | Captures the source’s additional provenance fields. |
| **RREM-0138** | 21. Canonical and derived records | The source gives examples of derived records but does not define a general regeneration permission. | Editorial | SOURCE ACCOUNTING | — | CI-08 | Do not promote regeneration into a protocol permission. |
| **RREM-0139** | 21. Canonical and derived records | The source-record traceability statement is already captured by RREM-0135; this row is retained as a historical duplicate cross-reference. | Editorial | SOURCE ACCOUNTING | — | CI-08 | No second independent obligation is created. |
| **RREM-0140** | 22. External References | Repository Records may reference external resources. | Architectural | MAY | — | CI-03 | Supports external integration. |
| **RREM-0141** | 22. External References | External references remain distinct from repository-managed content. | Constitutional | MUST | — | CI-03 | Ownership boundary. |
| **RREM-0142** | 22. External references | The Repository cannot guarantee that externally controlled Records remain available. | Editorial | SOURCE LIMITATION | — | CI-03 | Preserve the availability limitation without inferring an integrity rule. |
| **RREM-0143** | 22. External references | External references MUST use stable protocol-level identifiers where available. | Behavioural | MUST | — | CI-08 | Direct source requirement. |
| **RREM-0144** | 22. External references | The source does not define the integrity consequence of a broken external reference. | Editorial | SOURCE ACCOUNTING | — | CI-08 | Do not infer an integrity rule from the availability statement. |
| **RREM-0145** | 22. External references | A Record MAY retain an external content hash as reference metadata. | Behavioural | MAY | — | CI-08 | A content hash is among the optional retained items. |
| **RREM-0146** | 22. External references | A Record MAY retain its external URI, limited quoted context, timestamp, and relationship type. | Behavioural | MAY | — | CI-03 | Preserve the source’s optional retention list. |
| **RREM-0147** | 22. External references | A Record SHOULD NOT rely solely on a temporary provider URL for an external reference. | Behavioural | SHOULD NOT | REL-ID-070 | CI-03 | Preserve the source’s SHOULD strength. |

---

# Editorial Summary

**Sections reviewed:** 20–22

**Repository requirements extracted:** **22**

### Requirement Classification

| Type | Count |
|------|------:|
| Constitutional | 3 |
| Architectural | 5 |
| Behavioural | 10 |
| Compliance | 0 |
| Editorial | 4 |
| **Total rows** | **22** |

---

# Editorial Notes

Sections **20–22** establish the Repository Model's interoperability framework. Schemas provide a stable, provider-independent structure for records; Derived Records enable computed or transformed representations while preserving canonical authority; and External References allow repositories to integrate with resources beyond the protocol boundary without compromising repository integrity, portability or auditability. Collectively, these requirements ensure that repositories remain extensible while preserving the constitutional distinction between canonical protocol state and external systems.
