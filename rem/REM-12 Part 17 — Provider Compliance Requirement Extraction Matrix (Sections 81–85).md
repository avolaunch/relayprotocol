# REM-12 Part 17 — Provider Compliance Requirement Extraction Matrix (Sections 81–85)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 81–85 of `design-notes/12-provider-compliance-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-12 sequence from `REM-12-178`.

---

## Extraction scope

This part covers suspension accuracy and portability, moderation separation, supported-version disclosure and safe version negotiation.

Requirement identifiers continue at `REM-12-179`.

---

## REM-12-179 — Accurate Provider-suspension representation

**Source**  
Section 81 lists states as which a Provider suspension must not be represented unless those states separately apply.

**Requirement**  
A Provider suspension **MUST NOT** be represented as:

1. Identity deletion;
2. cryptographic invalidity;
3. user revocation; or
4. Repository termination,

unless the represented state separately applies.

**Classification**  
Policy compliance; Provider suspension; state accuracy; qualified prohibition.

---

## REM-12-180 — Qualified portability during suspension

**Source**  
Section 82 lists capabilities and information a suspended Controller should retain where technically and legally possible.

**Requirement**  
Where technically and legally possible, a suspended Controller **SHOULD** retain access to:

1. Identity metadata;
2. Repository export;
3. migration;
4. lawful Records; and
5. recovery configuration.

**Classification**  
Policy compliance; suspension; Controller portability; qualified recommendation.

---

## REM-12-181 — Lawful and secure suspension restrictions

**Source**  
Section 82 states that a Provider may restrict Records or operations that would violate law or security requirements.

**Requirement**  
A Provider **MAY** restrict Records or operations that would violate law or security requirements.

**Classification**  
Policy compliance; suspension; legal restriction; security restriction; permission.

---

## REM-12-182 — Provider Record-service refusal

**Source**  
Section 83 states that the Provider may refuse to serve a Record.

**Requirement**  
A Provider **MAY** refuse to serve a Record.

**Classification**  
Moderation compliance; Record service; refusal permission.

---

## REM-12-183 — No silent canonical-Record alteration for presentation policy

**Source**  
Section 83 states that the Provider must not silently alter the canonical Record to enforce presentation policy.

**Requirement**  
A Provider **MUST NOT** silently alter a canonical Record to enforce presentation policy.

**Classification**  
Moderation compliance; canonical Record; presentation policy; alteration prohibition.

---

## REM-12-184 — Provider Manifest version disclosure

**Source**  
Section 84 lists version information the Provider Manifest must contain.

**Requirement**  
A Provider Manifest **MUST** list:

1. supported Relay versions;
2. the preferred version;
3. deprecated versions;
4. the minimum security version; and
5. planned end-of-support dates.

**Classification**  
Version compliance; Provider Manifest; supported version; disclosure.

---

## REM-12-185 — Safe mutually supported version negotiation

**Source**  
Section 85 states that the Provider must negotiate mutually supported protocol versions without unsafe downgrade.

**Requirement**  
A Provider **MUST** negotiate mutually supported Relay versions without unsafe downgrade.

**Classification**  
Version compliance; version negotiation; downgrade prevention.

---

## REM-12-186 — No incompatible older interpretation of newer object

**Source**  
Section 85 states that the Provider must not silently interpret a newer object using older incompatible semantics.

**Requirement**  
A Provider **MUST NOT** silently interpret a newer Relay object using older incompatible semantics.

**Classification**  
Version compliance; newer object; incompatible semantics; prohibition.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 81–85; Section 86 and later deprecation requirements are excluded.
- No suspension code, portability mechanism, moderation action, version syntax, negotiation transport or compatibility algorithm is selected.
- Suspension portability remains qualified by both technical and legal possibility.
- Suspension restrictions remain limited to Records or operations that would violate law or security requirements.

## Numbering verification

- Previous endpoint: `REM-12-178`.
- Current range: `REM-12-179` through `REM-12-186`.
- Eight identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All suspension-accuracy, portability, moderation, version-disclosure and negotiation controls remain represented.
- Permission to refuse service remains separate from the prohibition on silently altering canonical Records.

## Normative-language verification

- Suspension cannot be misrepresented as a distinct state unless that state separately applies.
- Suspended Controllers retain qualified access to Identity, Repository, migration, lawful Record and recovery information.
- Presentation policy cannot silently change canonical Records.
- Provider Manifests disclose supported, preferred, deprecated and minimum-security versions plus end-of-support plans.
- Version negotiation prevents unsafe downgrade and incompatible silent interpretation.

## Non-normative verification

- Withholding service, attaching Provider status, requiring migration, limiting public distribution and preserving a Record for lawful export remain non-normative examples of moderation actions.
- No illustrative suspension or version-negotiation workflow has been introduced.

## Editorial verification

- Provider, Controller, Identity, Repository, Record, Provider Manifest and Relay terminology follows established capitalisation.
- “Unless separately applicable,” “technically and legally possible,” “lawful,” and security qualifications remain intact.
- No unsupported suspension entitlement, moderation action or compatibility rule has been added.
