# REM-13 Part 19 — Application and Client Compliance Requirement Extraction Matrix (Sections 91–95)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 91–95 of `design-notes/13-application-and-client-compliance-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-13 sequence from `REM-13-219`.

---

## Extraction scope

This part covers source preservation for transformed Records, presentation integrity, Application shutdown planning, disappearance continuity and Schema preservation after shutdown.

Requirement identifiers continue at `REM-13-220`.

---

## REM-13-220 — Canonical source reference for transformed presentation

**Source**  
Section 91 recommends retaining the canonical source reference when displaying transformed, shortened or moderated Records.

**Requirement**  
When displaying a transformed, shortened or moderated version of a Record, an Application **SHOULD** retain the canonical source reference.

**Classification**  
Source preservation; transformed Record; shortened Record; moderated Record; canonical reference.

---

## REM-13-221 — Clear material presentation transformation

**Source**  
Section 92 prohibits materially altering apparent meaning or attribution without making the transformation clear.

**Requirement**  
An Application **MUST NOT** materially alter the apparent meaning or attribution of a Record without making the transformation clear.

**Classification**  
Presentation integrity; meaning; attribution; transformation; materiality; prohibition.

---

## REM-13-222 — Presentation-transformation examples are non-normative

**Source**  
Section 92 lists examples of material presentation transformation.

**Requirement**  
**Non-normative Examples:** presentation transformation may include quoting out of context, replacing author identity, changing timestamps, omitting material provenance or presenting an AI summary as the original Record.

**Classification**  
Non-normative; presentation integrity; attribution; timestamp; provenance; AI summary.

---

## REM-13-223 — Durable-compatibility exit plan

**Source**  
Section 93 lists matters an Application claiming durable Relay compatibility should address in a published exit plan.

**Requirement**  
An Application claiming durable Relay compatibility **SHOULD** publish an exit plan addressing:

1. final Application Manifest status;
2. key revocation;
3. user notification;
4. local-data export;
5. externally retained data;
6. Event-subscription closure;
7. delegated-key revocation;
8. Schema preservation; and
9. open-source or replacement options where offered.

**Classification**  
Application shutdown; durable compatibility; exit plan; Manifest; revocation; export; retention; Schema; replacement.

---

## REM-13-224 — Canonical Record survival after Application disappearance

**Source**  
Section 94 states that canonical Relay Records remain in user Repositories if an Application disappears.

**Requirement**  
If an Application disappears, canonical Relay Records **MUST** remain in user Repositories.

**Classification**  
Application disappearance; canonical Record; user Repository; continuity.

---

## REM-13-225 — Continued reading by other Applications

**Source**  
Section 94 permits other Applications to continue reading supported Schemas after Application disappearance.

**Requirement**  
If an Application disappears, other Applications **MAY** continue reading supported Schemas.

**Classification**  
Application disappearance; compatible Application; supported Schema; permission.

---

## REM-13-226 — Unsupported extension preservation after disappearance

**Source**  
Section 94 states that unsupported extension Records remain preserved after Application disappearance.

**Requirement**  
If an Application disappears, unsupported extension Records **MUST** remain preserved.

**Classification**  
Application disappearance; unsupported extension; Record preservation.

---

## REM-13-227 — Grant expiry or revocability after disappearance

**Source**  
Section 94 recommends that active Grants expire or remain revocable if an Application disappears.

**Requirement**  
If an Application disappears, active Permission Grants **SHOULD** expire or remain revocable.

**Classification**  
Application disappearance; Permission Grant; expiry; revocation; recommendation.

---

## REM-13-228 — Delegated-key cessation after disappearance

**Source**  
Section 94 recommends that delegated keys cease to function if an Application disappears.

**Requirement**  
If an Application disappears, delegated keys **SHOULD** cease to function.

**Classification**  
Application disappearance; delegated key; cessation; recommendation.

---

## REM-13-229 — No published-Schema disappearance that strands Records

**Source**  
Section 95 prohibits a shutting-down Application from making published Schemas disappear where this would strand user Records.

**Requirement**  
An Application shutting down **MUST NOT** make published Schemas disappear where doing so would strand user Records.

**Classification**  
Application shutdown; published Schema; user Record; continuity; prohibition.

---

## REM-13-230 — Schema continuity material

**Source**  
Section 95 lists Schema material a shutting-down Application should preserve or mirror.

**Requirement**  
An Application shutting down **SHOULD** preserve or mirror:

1. Schema definitions;
2. documentation;
3. integrity hashes;
4. conformance fixtures; and
5. migration guidance.

**Classification**  
Application shutdown; Schema continuity; documentation; integrity; conformance; migration.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 91–95; Section 96 and later minimum-compliance requirements are excluded.
- Presentation-transformation examples remain non-normative.
- No transformation format, exit-plan template, Grant-expiry duration, key-revocation mechanism or Schema archive is selected.

## Numbering verification

- Previous endpoint: `REM-13-219`.
- Current range: `REM-13-220` through `REM-13-230`.
- Eleven identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All five transformation examples, nine exit-plan matters, five disappearance effects and five Schema-continuity materials remain represented.
- Application disappearance remains distinct from loss of canonical Records.

## Normative-language verification

- Canonical source retention retains SHOULD strength.
- Material transformation must be clear.
- Exit-plan publication retains SHOULD strength and durable-compatibility scope.
- Canonical and unsupported Records remain preserved.
- Continued reading remains permitted.
- Grant and key handling retain SHOULD strength.
- Schema disappearance is prohibited only where it would strand user Records.

## Non-normative verification

- Transformation examples generate no exhaustive presentation rule or mandatory interface wording.

## Editorial verification

- “Where offered” remains attached to open-source or replacement options.
- Permission Grants may expire or remain revocable.
- Schema continuity permits preservation or mirroring.
