# REM-13 Part 16 — Application and Client Compliance Requirement Extraction Matrix (Sections 76–80)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 76–80 of `design-notes/13-application-and-client-compliance-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-13 sequence from `REM-13-189`.

---

## Extraction scope

This part covers imported-data verification, import idempotence, Export Client preservation, secure credential handling and browser-authorisation redirect security.

Requirement identifiers continue at `REM-13-190`.

---

## REM-13-190 — No cryptographic-verification claim merely from import

**Source**  
Section 76 prohibits representing imported data as cryptographically verified merely because it was imported.

**Requirement**  
Imported data **MUST NOT** be represented as cryptographically verified merely because it was imported.

**Classification**  
Import Client; imported data; cryptographic verification; representation; prohibition.

---

## REM-13-191 — Imported-username example is non-normative

**Source**  
Section 76 illustrates that an imported username is not automatically a verified Relay Identity.

**Requirement**  
**Non-normative Example:** an imported username is not automatically a verified Relay Identity.

**Classification**  
Non-normative; imported username; Relay Identity; verification.

---

## REM-13-192 — Controlled duplicate behaviour for repeated import

**Source**  
Section 77 recommends that repeated import not create uncontrolled duplicates where prior import can be recognised.

**Requirement**  
Repeated import of the same source data **SHOULD NOT** create uncontrolled duplicates where the Import Client can recognise prior import.

**Classification**  
Import idempotence; repeated import; duplicate; recognition qualification.

---

## REM-13-193 — Source identifiers and import history

**Source**  
Section 77 recommends retaining source identifiers and import history.

**Requirement**  
An Import Client **SHOULD** retain source identifiers and import history.

**Classification**  
Import idempotence; source identifier; import history; recommendation.

---

## REM-13-194 — Export Client preservation

**Source**  
Section 78 lists information an Export Client must preserve.

**Requirement**  
An Export Client **MUST** preserve:

1. protocol identifiers;
2. Schemas;
3. Records;
4. Blobs;
5. provenance;
6. integrity data; and
7. completeness declaration.

**Classification**  
Export Client; identifier; Schema; Record; Blob; provenance; integrity; completeness.

---

## REM-13-195 — No incomplete flattening labelled complete

**Source**  
Section 78 prohibits flattening a complete Relay export into an incomplete format while labelling it complete.

**Requirement**  
An Export Client **MUST NOT** flatten a complete Relay export into an incomplete format while labelling the result complete.

**Classification**  
Export Client; flattening; completeness; format; prohibition.

---

## REM-13-196 — Application credential protection

**Source**  
Section 79 lists credentials and private material Applications must protect.

**Requirement**  
Applications **MUST** protect:

1. access tokens;
2. refresh authority;
3. delegated keys;
4. device credentials;
5. local private caches; and
6. encryption keys.

**Classification**  
Security; credential; token; delegated key; device credential; private cache; encryption key.

---

## REM-13-197 — No sensitive-credential exposure

**Source**  
Section 79 lists locations in which sensitive credentials should not be exposed.

**Requirement**  
Sensitive credentials **SHOULD NOT** be exposed in:

1. logs;
2. URLs;
3. analytics;
4. crash reports; or
5. browser storage without appropriate controls.

**Classification**  
Security; sensitive credential; log; URL; analytics; crash report; browser storage; recommendation.

---

## REM-13-198 — Browser-authorisation redirect protection

**Source**  
Section 80 lists threats against which browser-based authorisation must be protected.

**Requirement**  
Applications using browser-based authorisation **MUST** protect against:

1. callback substitution;
2. state manipulation;
3. replay;
4. malicious redirects;
5. session fixation; and
6. intercepted authorisation codes.

**Classification**  
Redirect security; browser authorisation; callback; state; replay; redirect; session; authorisation code.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 76–80; Section 81 and later installation-isolation requirements are excluded.
- The imported-username example remains non-normative.
- No import matching algorithm, export encoding, credential store, browser flow or redirect protocol is selected.

## Numbering verification

- Previous endpoint: `REM-13-189`.
- Current range: `REM-13-190` through `REM-13-198`.
- Nine identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All seven Export Client preservation categories, six protected credential categories, five sensitive-exposure locations and six browser-authorisation threats remain represented.
- Import verification, idempotence, export completeness and credential security remain distinct.

## Normative-language verification

- Import does not create cryptographic verification.
- Duplicate avoidance retains SHOULD NOT strength and recognisability qualification.
- Import history retention retains SHOULD strength.
- Export completeness and credential protection remain mandatory.
- Sensitive-credential exposure retains SHOULD NOT strength.
- Browser-authorisation threat protection remains mandatory.

## Non-normative verification

- The imported username generates no Identity-matching or verification rule.

## Editorial verification

- Browser storage retains the “without appropriate controls” qualification.
- Export flattening is prohibited specifically when an incomplete result is labelled complete.
- Refresh authority remains protected alongside tokens and keys.
