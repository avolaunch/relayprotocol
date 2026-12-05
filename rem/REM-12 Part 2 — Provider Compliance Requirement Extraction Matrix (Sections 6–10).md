# REM-12 Part 2 — Provider Compliance Requirement Extraction Matrix (Sections 6–10)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 6–10 of `design-notes/12-provider-compliance-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-12 sequence from `REM-12-021`.

---

## Extraction scope

This part covers Provider Manifest, Provider-independent identity, Identity Document access, identity-authority separation and independent update authority.

Requirement identifiers continue at `REM-12-022`.

---

## REM-12-022 — Signed versioned Provider Manifest

**Source**  
Section 6 requires every compliant Provider to publish a signed, versioned Provider Manifest.

**Requirement**  
Every compliant Provider **MUST** publish a signed, versioned Provider Manifest.

**Classification**  
Provider Manifest; signature; versioning.

---

## REM-12-023 — Provider Manifest contents

**Source**  
Section 6 lists information the Provider Manifest should identify.

**Requirement**  
A Provider Manifest **SHOULD** identify:

1. Provider Identity;
2. legal or accountable operator;
3. roles performed;
4. service endpoints;
5. supported Relay versions;
6. supported compliance profiles;
7. public keys;
8. jurisdictions;
9. data locations where relevant;
10. storage and size limits;
11. supported Schema behaviour;
12. migration capabilities;
13. recovery capabilities;
14. Event-retention policy;
15. export formats;
16. content-policy reference;
17. security contact;
18. incident endpoint;
19. service-status endpoint;
20. Manifest version; and
21. signature.

**Classification**  
Provider Manifest; recommended contents; disclosure.

---

## REM-12-024 — Provider Manifest JSON is non-normative

**Source**  
Section 6 provides an illustrative Provider Manifest JSON object.

**Requirement**  
**Non-normative Example:** a Provider Manifest may contain Provider identity, operator, version, Relay versions, compliance profiles, service endpoints, jurisdictions, unknown-Schema preservation and signature fields.

**Classification**  
Non-normative; Provider Manifest; illustrative serialisation.

---

## REM-12-025 — Exact Provider Manifest structure remains provisional

**Source**  
Section 6 states that the exact Provider Manifest structure remains provisional.

**Requirement**  
**Provisional Design Boundary:** the exact Provider Manifest structure remains unresolved and provisional.

**Classification**  
Provisional; Provider Manifest; exact structure.

---

## REM-12-026 — Provider-independent Relay Identifier

**Source**  
Section 7 lists Provider dependencies a compliant Relay Identifier must avoid.

**Requirement**  
A compliant Provider **MUST NOT** make a Relay Identifier dependent on:

1. the Provider's domain;
2. an internal database key;
3. the Provider's account number;
4. the Provider's Application username;
5. a Provider-owned blockchain token; or
6. a proprietary Registry inaccessible to other implementations.

**Classification**  
Identity compliance; Relay Identifier; Provider independence.

---

## REM-12-027 — Relay Identifier validity after Provider exit

**Source**  
Section 7 states that the Relay Identifier must remain valid after the Controller leaves.

**Requirement**  
A Relay Identifier **MUST** remain valid after the Controller leaves the Provider.

**Classification**  
Identity compliance; Provider exit; Identifier continuity.

---

## REM-12-028 — Authorised Identity Document access

**Source**  
Section 8 lists identity information to which the Provider must allow authorised access.

**Requirement**  
A Provider **MUST** allow authorised access to:

1. the current Identity Document;
2. required historical Identity Documents;
3. public keys;
4. service descriptors;
5. document version;
6. document integrity data;
7. migration status; and
8. identity state.

**Classification**  
Identity compliance; authorised access; Identity Document.

---

## REM-12-029 — No concealment of resolution or migration information

**Source**  
Section 8 prohibits concealing information required for independent resolution or migration.

**Requirement**  
A Provider **MUST NOT** conceal information required for independent resolution or migration.

**Classification**  
Identity compliance; information access; prohibition.

---

## REM-12-030 — Identity authority distinctions

**Source**  
Section 9 lists authority categories the Provider must distinguish.

**Requirement**  
A Provider **MUST** distinguish between:

1. Provider-account access;
2. ordinary authentication;
3. Repository signing;
4. root identity authority;
5. recovery authority; and
6. migration authority.

**Classification**  
Identity compliance; authority separation; required distinctions.

---

## REM-12-031 — Provider-account access authority limit

**Source**  
Section 9 states that Provider-account access must not automatically confer unrestricted identity authority.

**Requirement**  
Access to a Provider account **MUST NOT** automatically confer unrestricted identity authority.

**Classification**  
Identity compliance; account access; authority limit.

---

## REM-12-032 — No sole Provider replacement-document authority

**Source**  
Section 10 states that the Provider must not be the sole authority capable of publishing a replacement Identity Document.

**Requirement**  
A Provider **MUST NOT** be the sole authority capable of publishing a replacement Identity Document.

**Classification**  
Identity compliance; update authority; Provider independence.

---

## REM-12-033 — Provider-independent update path

**Source**  
Section 10 requires a compliant identity-hosting arrangement to support an independent authority path.

**Requirement**  
A compliant identity-hosting arrangement **MUST** support at least one Provider-independent authority path for publishing a replacement Identity Document.

**Classification**  
Identity compliance; independent update; mandatory path.

---

## REM-12-034 — Independent-authority paths are non-normative examples

**Source**  
Section 10 lists examples of Provider-independent authority paths.

**Requirement**  
**Non-normative Examples:** Provider-independent authority paths may include Controller-held root authority, a recovery key, trusted-device threshold, recovery quorum, independently controlled domain or external resolution authority.

**Classification**  
Non-normative; independent authority; illustrative mechanisms.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 6–10; Section 11 and later identity-export requirements are excluded.
- Provider Manifest JSON and independent-authority paths remain non-normative examples.
- Exact Provider Manifest structure remains explicitly provisional.
- No Identifier syntax, update mechanism, recovery method or resolution topology is selected.

## Numbering verification

- Previous endpoint: `REM-12-021`.
- Current range: `REM-12-022` through `REM-12-034`.
- Thirteen identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All twenty-one Manifest fields, six prohibited Identifier dependencies, eight access categories and six authority distinctions remain represented.
- Independent update-path requirement remains separate from its illustrative mechanisms.

## Normative-language verification

- Provider Manifest publication remains mandatory while contents retain SHOULD strength.
- Relay Identifier validity survives Provider departure.
- Independent resolution and migration information cannot be concealed.
- Provider-account access does not become unrestricted identity authority.
- Replacement Identity Documents retain at least one Provider-independent authority path.

## Non-normative verification

- JSON fields, URLs, identifiers and independent-authority mechanisms generate no selected encoding or implementation.

## Editorial verification

- “Where relevant” remains attached to data-location disclosure.
- Exact Manifest structure remains provisional rather than settled.
- Authorised-access and required-history qualifications remain intact.
