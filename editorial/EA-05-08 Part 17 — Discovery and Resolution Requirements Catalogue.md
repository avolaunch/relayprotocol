# EA-05-08 — Discovery and Resolution Requirements Catalogue

## Part 17 — Discovery Evidence, Identity Display and Direct Sharing

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Discovery and Resolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Discovery-result durability and freshness, impersonation resistance, display-name and fingerprint boundaries, and direct identity-sharing requirements.

The authoritative source remains `design-notes/08-discovery-and-resolution-model.md`.

---

# 2. Scope

This part covers Sections 56–60 and `REM-08-340` through `REM-08-356`. Section 61 and later resolver-hint requirements are deferred.

---

# 3. Requirements

---

## REL-RES-145

### Title
Discovery Result

**Level:** Service  
**Normative Keyword:** **MAY**

### Statement

A Discovery Service **MAY** return a discovery result describing a Relay Identity.

### Rationale

Discovery results are permitted without making a particular result schema mandatory.

### Source
- REM-08-340
- `design-notes/08-discovery-and-resolution-model.md`, Section 56

### Related Invariants
- CI-01
- AI-01

---

## REL-RES-146

### Title
Discovery Profile Freshness Qualification

**Level:** Interoperability  
**Normative Keyword:** **MAY**

### Statement

Profile information in a discovery result **MAY** be stale or indexed rather than freshly resolved.

### Rationale

Clients must not mistake discovery-index content for current authoritative resolution.

### Source
- REM-08-342
- `design-notes/08-discovery-and-resolution-model.md`, Section 56

### Related Invariants
- CI-08
- AI-01

---

## REL-RES-147

### Title
Durable Discovery Reference

**Level:** Constitutional  
**Normative Keyword:** **MUST**

### Statement

A discovery result **MUST** use the Relay Identifier as the durable reference for subsequent resolution.

### Rationale

The Relay Identifier, rather than mutable profile information, anchors authoritative resolution.

### Source
- REM-08-343
- `design-notes/08-discovery-and-resolution-model.md`, Section 56

### Related Invariants
- CI-01
- CI-02
- AI-01

---

## REL-RES-148

### Title
Discovery Impersonation Resistance

**Level:** Security  
**Normative Keyword:** **SHOULD**

### Statement

Relay discovery interfaces **SHOULD** reduce impersonation by presenting appropriate identity evidence and risk indicators.

### Rationale

Discovery interfaces should help users assess identity evidence before selection and resolution.

### Source
- REM-08-344
- `design-notes/08-discovery-and-resolution-model.md`, Section 57

### Related Invariants
- CI-08
- AI-06
- AI-10

---

## REL-RES-149

### Title
Display Name Alone Is Insufficient Evidence

**Level:** Security  
**Normative Keyword:** **MUST NOT**

### Statement

A discovery interface or user **MUST NOT** treat a familiar display name alone as sufficient evidence of identity.

### Rationale

Display names are neither authoritative nor unique, and familiarity alone is vulnerable to impersonation.

### Source
- REM-08-346
- `design-notes/08-discovery-and-resolution-model.md`, Section 57

### Related Invariants
- CI-03
- CI-08
- AI-06

---

## REL-RES-150

### Title
No Display-Name Uniqueness Requirement

**Level:** Constitutional  
**Normative Keyword:** **MUST NOT**

### Statement

Relay **MUST NOT** require display names to be unique.

### Rationale

Human-readable names are presentation attributes, not protocol-unique identifiers.

### Source
- REM-08-347
- `design-notes/08-discovery-and-resolution-model.md`, Section 58

### Related Invariants
- CI-01
- CI-02
- AI-01

---

## REL-RES-151

### Title
Similar-Name Disambiguation

**Level:** Application  
**Normative Keyword:** **SHOULD**

### Statement

Applications **SHOULD** help users distinguish Relay Identities that have the same or similar display names.

### Rationale

Additional context reduces mistaken selection without imposing display-name uniqueness.

### Source
- REM-08-348
- `design-notes/08-discovery-and-resolution-model.md`, Section 58

### Related Invariants
- CI-08
- AI-10

---

## REL-RES-152

### Title
Relay Identifier Fingerprint Display

**Level:** Application  
**Normative Keyword:** **MAY**

### Statement

Applications **MAY** display a short fingerprint derived from the Relay Identifier.

### Rationale

A fingerprint can aid human disambiguation while leaving the Relay Identifier authoritative.

### Source
- REM-08-350
- `design-notes/08-discovery-and-resolution-model.md`, Section 59

### Related Invariants
- CI-02
- AI-10

---

## REL-RES-153

### Title
Fingerprint Display-Only Semantics

**Level:** Constitutional  
**Normative Keyword:** **MUST / MUST NOT**

### Statement

A Relay Identifier fingerprint **MUST** be treated only as a display aid and **MUST NOT** be treated as a separate identifier.

### Rationale

The abbreviated display must not create a competing identifier or authority surface.

### Source
- REM-08-352
- `design-notes/08-discovery-and-resolution-model.md`, Section 59

### Related Invariants
- CI-01
- CI-02
- AI-01

---

## REL-RES-154

### Title
Direct Identity-Sharing Mechanisms

**Level:** Interoperability  
**Normative Keyword:** **MAY**

### Statement

A Relay Identity **MAY** be shared through a QR code, NFC, deep link, contact card or signed invitation.

### Rationale

Multiple sharing mechanisms can convey an identity into the same resolution flow.

### Source
- REM-08-353
- `design-notes/08-discovery-and-resolution-model.md`, Section 60

### Related Invariants
- CI-01
- AI-01

---

## REL-RES-155

### Title
Relay Identifier in Shared Artefacts

**Level:** Interoperability  
**Normative Keyword:** **SHOULD**

### Statement

A QR code, NFC payload, deep link, contact card or signed invitation used to share a Relay Identity **SHOULD** contain the Relay Identifier.

### Rationale

The durable identifier lets recipients resolve and verify the shared identity.

### Source
- REM-08-354
- `design-notes/08-discovery-and-resolution-model.md`, Section 60

### Related Invariants
- CI-01
- CI-02
- AI-01

---

## REL-RES-156

### Title
Optional Shared-Artefact Metadata

**Level:** Interoperability  
**Normative Keyword:** **MAY**

### Statement

A shared Relay Identity artefact **MAY** include a current Handle, resolver hint, verification proof or intended action.

### Rationale

Optional context can improve usability while remaining subordinate to verified resolution.

### Source
- REM-08-355
- `design-notes/08-discovery-and-resolution-model.md`, Section 60

### Related Invariants
- CI-02
- CI-08
- AI-01

---

## REL-RES-157

### Title
Resolver-Hint Verification Boundary

**Level:** Security  
**Normative Keyword:** **MAY / MUST NOT**

### Statement

A resolver hint **MAY** be used to improve resolution performance but **MUST NOT** replace independent verification.

### Rationale

A routing optimisation cannot become an authority shortcut.

### Source
- REM-08-356
- `design-notes/08-discovery-and-resolution-model.md`, Section 60

### Related Invariants
- CI-03
- CI-08
- AI-06

---

# 4. Non-Normative Material Accounting

`REM-08-341`, `345`, `349` and `351` remain illustrative Discovery-result fields, impersonation-resistance controls, name-disambiguation signals and fingerprint presentation. No result schema, control set, display treatment, fingerprint format or shared-artefact encoding is standardised.

---

# 5. Consolidation and Traceability Record

All normative identifiers in `REM-08-340`–`356` appear in Source fields. Fingerprint semantics and resolver-hint semantics retain their paired permissions and prohibitions; all other normative sources remain independently traceable.

---

# 6. Editorial QA

- Coverage: Sections 56–60; `REM-08-340`–`356`.
- Numbering: `REL-RES-145`–`157`, continuous after `REL-RES-144`.
- Discovery profile information retains its stale-or-indexed qualification.
- The Relay Identifier remains the durable reference for subsequent resolution.
- The “alone” qualification remains explicit for familiar display-name evidence.
- Display names remain non-unique.
- Fingerprints remain display aids, not separate identifiers.
- Resolver hints remain performance aids and cannot replace independent verification.
- All four non-normative entries remain outside the catalogue.

---

# Editorial Review Notes

This part keeps discovery and identity presentation useful without allowing profile data, names, fingerprints or resolver hints to displace authoritative Relay Identifier verification.

This part is ready for founder review and later catalogue assembly.
