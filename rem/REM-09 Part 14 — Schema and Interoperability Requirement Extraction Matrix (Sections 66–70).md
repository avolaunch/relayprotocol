# REM-09 Part 14 — Schema and Interoperability Requirement Extraction Matrix (Sections 66–70)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 66–70 of `design-notes/09-schema-and-interoperability-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-09 sequence from `REM-09-246`.

---

## Extraction scope

This part covers Sections 66–70: automatic migration, lossy migration, cross-Schema translation, Translation Profiles and translation trust.

Requirement identifiers continue at `REM-09-247`.

---

## REM-09-247 — Conditions for automatic migration

**Source**  
Section 66 states that automatic migration should be allowed only when six conditions hold.

**Requirement**  
Automatic Schema Migration SHOULD be allowed only when compatibility is well defined, conversion is deterministic, no information is lost, no user-visible meaning changes, no permissions are broadened and no security classification is weakened.

**Classification**  
Automatic migration; safety conditions; qualified recommendation.

---

## REM-09-248 — User approval when automatic conditions fail

**Source**  
Section 66: “Otherwise, user approval is required.”

**Requirement**  
User approval MUST be obtained when the conditions for automatic Schema Migration are not satisfied.

**Classification**  
Schema Migration; user approval; mandatory fallback.

---

## REM-09-249 — Lossy-migration disclosure

**Source**  
Section 67 states that a lossy migration must disclose four named effects.

**Requirement**  
A lossy Schema Migration MUST disclose which fields are omitted, which meanings cannot be preserved, whether original Records remain available and whether reversal is possible.

**Classification**  
Lossy migration; disclosure; mandatory transparency.

---

## REM-09-250 — No convenience-only lossy conversion without approval

**Source**  
Section 67: “A destination provider must not perform lossy conversion merely to make migration easier without explicit approval.”

**Requirement**  
A Destination Provider MUST NOT perform lossy conversion merely to make migration easier without explicit approval.

**Classification**  
Lossy conversion; Destination Provider; explicit-approval requirement.

---

## REM-09-251 — Similar concepts across different Schemas

**Source**  
Section 68: “Different schemas may represent similar concepts.”

**Requirement**  
Different Relay Schemas MAY represent similar concepts.

**Classification**  
Cross-Schema semantics; similar concept; possible condition.

---

## REM-09-252 — Cross-Schema example is non-normative

**Source**  
Section 68 illustrates an external blog-entry Schema and a core article Schema representing similar concepts.

**Requirement**  
**Non-normative Example:** an external blog-entry Schema and a core article Schema may represent similar concepts.

**Classification**  
Non-normative; illustrative cross-Schema relationship; article concept.

---

## REM-09-253 — Translation Profile permitted

**Source**  
Section 68: “A Translation Profile may define how to convert between them.”

**Requirement**  
A Translation Profile MAY define how to convert between different Schemas.

**Classification**  
Translation Profile; cross-Schema conversion; permission.

---

## REM-09-254 — Translation supports interoperability without universal Schema

**Source**  
Section 68 states that translation may support interoperability without requiring one universal Schema.

**Requirement**  
Schema translation MAY support interoperability without requiring one universal Schema.

**Classification**  
Translation; interoperability; Schema diversity.

---

## REM-09-255 — Translation Profile content

**Source**  
Section 69 states that a Translation Profile should contain eleven named information categories.

**Requirement**  
A Translation Profile SHOULD contain the source Schema, target Schema, field mappings, semantic differences, default handling, omitted information, reversibility, transformation Publisher, version, integrity hash and signature.

**Classification**  
Translation Profile; recommended metadata; conversion integrity.

---

## REM-09-256 — Translation is interpretation

**Source**  
Section 70: “A translation is an interpretation.”

**Requirement**  
A Schema translation MUST be treated as an interpretation of its source Record.

**Classification**  
Translation semantics; interpretation; trust boundary.

---

## REM-09-257 — Different translator results possible

**Source**  
Section 70: “Different translators may produce different results.”

**Requirement**  
Different Schema translators MAY produce different results.

**Classification**  
Translation variability; translator; possible condition.

---

## REM-09-258 — Translation provenance and loss record

**Source**  
Section 70 states that Applications should record four named translation properties.

**Requirement**  
Applications SHOULD record which translator was used, whether the source remains available, whether the output is canonical and whether information was lost.

**Classification**  
Translation provenance; canonical status; information loss.

---

## REM-09-259 — Translation output is not original Record

**Source**  
Section 70: “A translation service must not present its output as the original record.”

**Requirement**  
A translation Service MUST NOT present translated output as the original Record.

**Classification**  
Translation Service; output provenance; prohibition.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 66–70; Section 71 and later canonical-versus-derived requirements are excluded.
- The cross-Schema example remains non-normative.

## Numbering verification

- Previous endpoint: `REM-09-246`.
- Current range: `REM-09-247` through `REM-09-259`.
- Thirteen identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All six automatic-migration conditions, four lossy disclosures and eleven Translation Profile fields remain represented.
- Explicit approval remains attached to convenience-only lossy conversion.

## Normative-language verification

- Automatic migration retains its qualified recommendation.
- User approval is required when automatic conditions fail.
- Lossy migration remains disclosed and cannot be performed merely for convenience without approval.
- Translation remains permission-based and is treated as interpretation.
- Translated output cannot be presented as the original Record.

## Non-normative verification

- No universal Schema, cross-Schema mapping, translator implementation or Translation Profile encoding is selected.

## Editorial verification

- Translation preserves source/output distinction.
- Translation provenance records canonical status and information loss.
- Interoperability does not require one universal Schema.
