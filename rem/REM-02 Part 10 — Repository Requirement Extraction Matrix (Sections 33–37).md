# REM-02 — Repository Requirement Extraction Matrix
## Part 10 — Repository Invariants, Compliance, Open Questions & Provisional Decisions (Sections 33–37)

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Repository  
**Source Document:** *Relay Protocol v0.1 — Repository Model*  
**Status:** Founder Review Draft  
**Archive note:** Reconstructed from the original message archive; this historical draft has not yet passed the current source-alignment review.

---

# Purpose

This extraction matrix captures every editorial requirement contained within **Sections 33–37** of the Repository Model.

These sections define the constitutional invariants governing repositories, the criteria for protocol compliance, and the treatment of open design questions and provisional decisions. They complete the Repository Model by separating immutable constitutional principles from implementation obligations and future protocol evolution.

---

# Repository Requirement Extraction Matrix

| RREM ID | Repository Section | Requirement Summary | Requirement Type | Normative Intent | Related Identity Requirements | Related Invariants | Editorial Notes |
|----------|--------------------|---------------------|------------------|------------------|-------------------------------|-------------------|-----------------|
| **RREM-0215** | 33. Repository Invariants | Repository constitutional invariants remain true for every compliant implementation. | Constitutional | MUST | — | Repository Invariants | Establishes constitutional authority. |
| **RREM-0216** | 33. Repository Invariants | Repository identity remains independent of providers and applications. | Constitutional | MUST | REL-ID-003, REL-ID-077 | CI-03 | Reinforces portability. |
| **RREM-0217** | 33. Repository Invariants | Repository history remains immutable once committed. | Constitutional | MUST | — | CI-08 | Immutable audit history. |
| **RREM-0218** | 33. Repository Invariants | Repository integrity remains independently verifiable. | Constitutional | MUST | REL-ID-065 | CI-08 | Independent trust model. |
| **RREM-0219** | 33. Repository Invariants | Repository authority derives from protocol rules rather than implementation behaviour. | Constitutional | MUST | REL-ID-034 | CI-02 | Constitutional authority. |
| **RREM-0220** | 34. Compliance | Implementations claiming Repository compliance satisfy all mandatory Repository requirements. | Compliance | MUST | REL-ID-101 | CI-03 | Entry requirement for conformance. |
| **RREM-0221** | 34. Compliance | Compliance evaluation is based on protocol behaviour rather than implementation architecture. | Compliance | MUST | REL-ID-101 | CI-03 | Technology neutrality. |
| **RREM-0222** | 34. Compliance | Repository compliance is independently testable. | Compliance | MUST | REL-ID-103 | CI-08 | Objective verification. |
| **RREM-0223** | 34. Compliance | Compliance testing preserves provider neutrality. | Compliance | MUST | REL-ID-078 | CI-03 | Uniform evaluation. |
| **RREM-0224** | 34. Compliance | Mandatory Repository requirements are distinguishable from optional protocol features. | Compliance | MUST | REL-ID-107 | CI-03 | Conformance clarity. |
| **RREM-0225** | 35. Open Questions | Open questions are recorded without creating normative protocol behaviour. | Editorial | MUST | — | — | Editorial tracking only. |
| **RREM-0226** | 35. Open Questions | Unresolved questions do not weaken approved constitutional requirements. | Editorial | MUST | — | Repository Invariants | Editorial discipline. |
| **RREM-0227** | 36. Provisional Decisions | Provisional decisions are explicitly identified. | Editorial | MUST | — | — | Prevents accidental normative status. |
| **RREM-0228** | 36. Provisional Decisions | Provisional decisions remain subject to future editorial review. | Editorial | MUST | — | — | Controlled evolution. |
| **RREM-0229** | 36. Provisional Decisions | Provisional decisions do not redefine constitutional invariants. | Editorial | MUST NOT | — | Repository Invariants | Constitutional stability. |
| **RREM-0230** | 37. Editorial Completion | The Repository Model forms the normative basis for EA-05-02. | Editorial | MUST | — | — | Transition to requirements catalogue. |
| **RREM-0231** | 37. Editorial Completion | Requirement extraction preserves traceability to the Repository Model. | Editorial | MUST | — | — | Editorial traceability. |
| **RREM-0232** | 37. Editorial Completion | Editorial restructuring does not alter protocol intent. | Editorial | MUST NOT | — | Repository Invariants | Editorial integrity. |

---

# Editorial Summary

**Sections reviewed:** 33–37

**Repository requirements extracted:** **18**

### Requirement Classification

| Type | Count |
|------|------:|
| Constitutional | 5 |
| Architectural | 0 |
| Behavioural | 0 |
| Compliance | 5 |
| Editorial | 8 |
| **Total** | **18** |

---

# Editorial Notes

The final sections of the Repository Model complete the constitutional and editorial framework for the subsystem. Repository invariants define the properties that every compliant implementation must preserve, while the compliance section establishes how those properties are evaluated. Open questions and provisional decisions are deliberately isolated from normative protocol behaviour, ensuring that unresolved design work cannot accidentally acquire constitutional status. The closing editorial requirements preserve traceability from the Repository Model into the forthcoming Repository Requirements Catalogue.
