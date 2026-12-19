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
| **RREM-0134** | 21. Derived Records | Derived Records are distinguishable from canonical Records. | Architectural | MUST | — | CI-08 | Separation of derived and canonical data. |
| **RREM-0135** | 21. Derived Records | Derived Records reference their originating canonical Records. | Behavioural | MUST | — | CI-08 | Provenance chain. |
| **RREM-0136** | 21. Derived Records | Derived Records do not replace canonical Records. | Constitutional | MUST NOT | — | CI-08 | Canonical authority preserved. |
| **RREM-0137** | 21. Derived Records | Derived Records remain independently identifiable. | Behavioural | MUST | — | CI-08 | Stable identification. |
| **RREM-0138** | 21. Derived Records | Derived Records may be regenerated without altering canonical Records. | Behavioural | MAY | — | CI-08 | Supports deterministic regeneration. |
| **RREM-0139** | 21. Derived Records | Derived Record generation is traceable to source Records. | Behavioural | MUST | — | CI-08 | Auditability. |
| **RREM-0140** | 22. External References | Repository Records may reference external resources. | Architectural | MAY | — | CI-03 | Supports external integration. |
| **RREM-0141** | 22. External References | External references remain distinct from repository-managed content. | Constitutional | MUST | — | CI-03 | Ownership boundary. |
| **RREM-0142** | 22. External References | Repository integrity does not depend upon continued availability of external resources. | Constitutional | MUST NOT | — | CI-03 | Repository autonomy. |
| **RREM-0143** | 22. External References | External references are explicitly identifiable. | Behavioural | MUST | — | CI-08 | Distinguishes internal from external content. |
| **RREM-0144** | 22. External References | Broken external references do not invalidate repository integrity. | Behavioural | MUST NOT | — | CI-08 | Integrity independent of external systems. |
| **RREM-0145** | 22. External References | External references may include integrity metadata where supported. | Behavioural | MAY | — | CI-08 | Optional verification enhancement. |
| **RREM-0146** | 22. External References | Repository export preserves external reference metadata. | Behavioural | MUST | — | CI-03 | Export completeness. |
| **RREM-0147** | 22. External References | Repository migration preserves external reference metadata. | Behavioural | MUST | REL-ID-070 | CI-03 | Migration fidelity. |

---

# Editorial Summary

**Sections reviewed:** 20–22

**Repository requirements extracted:** **22**

### Requirement Classification

| Type | Count |
|------|------:|
| Constitutional | 4 |
| Architectural | 6 |
| Behavioural | 11 |
| Compliance | 0 |
| **Total** | **22** |

---

# Editorial Notes

Sections **20–22** establish the Repository Model's interoperability framework. Schemas provide a stable, provider-independent structure for records; Derived Records enable computed or transformed representations while preserving canonical authority; and External References allow repositories to integrate with resources beyond the protocol boundary without compromising repository integrity, portability or auditability. Collectively, these requirements ensure that repositories remain extensible while preserving the constitutional distinction between canonical protocol state and external systems.
