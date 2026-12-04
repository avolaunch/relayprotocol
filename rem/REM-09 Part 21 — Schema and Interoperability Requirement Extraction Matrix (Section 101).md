# REM-09 Part 21 — Schema and Interoperability Requirement Extraction Matrix (Section 101)

## Document status

**Canonical editorial extraction**

This document extracts the Schema invariants from Section 101 of `design-notes/09-schema-and-interoperability-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-09 sequence from `REM-09-368`.

---

## Extraction scope

This part covers all fifteen Section 101 Schema invariants. Section 102 and later compliance and design material are excluded.

Requirement identifiers continue at `REM-09-369`.

---

## REM-09-369 — Schema meaning and Record-ownership invariant

**Source**  
Section 101, Invariant 1.

**Requirement**  
A Relay Schema MUST define structure and meaning and MUST NOT be treated as owning Records created using it.

**Classification**  
Invariant; Schema definition; Record-ownership boundary.

---

## REM-09-370 — Published Schema immutability invariant

**Source**  
Section 101, Invariant 2.

**Requirement**  
A published Schema version MUST NOT be silently rewritten.

**Classification**  
Invariant; published Schema; immutability.

---

## REM-09-371 — Historical Record validity invariant

**Source**  
Section 101, Invariant 3.

**Requirement**  
Historical Records MUST remain valid against the Schema definition active when they were accepted.

**Classification**  
Invariant; historical Record; applicable Schema definition.

---

## REM-09-372 — Unknown structurally valid Schema preservation invariant

**Source**  
Section 101, Invariant 4.

**Requirement**  
A Provider MUST preserve unknown but structurally valid Schemas.

**Classification**  
Invariant; unknown Schema; Provider preservation.

---

## REM-09-373 — Unknown Record rewrite prohibition invariant

**Source**  
Section 101, Invariant 5.

**Requirement**  
An Application MUST NOT rewrite Records it does not understand.

**Classification**  
Invariant; unknown Record; Application prohibition.

---

## REM-09-374 — Core-field extension protection invariant

**Source**  
Section 101, Invariant 6.

**Requirement**  
Extensions MUST NOT redefine protocol-level core fields.

**Classification**  
Invariant; extension; core-field protection.

---

## REM-09-375 — Major semantic-change version invariant

**Source**  
Section 101, Invariant 7.

**Requirement**  
A major semantic change MUST require a new major Schema version.

**Classification**  
Invariant; semantic change; major version.

---

## REM-09-376 — Deprecation preservation invariant

**Source**  
Section 101, Invariant 8.

**Requirement**  
Schema deprecation MUST NOT invalidate or delete existing Records.

**Classification**  
Invariant; Schema deprecation; existing Record preservation.

---

## REM-09-377 — Publisher-disappearance portability invariant

**Source**  
Section 101, Invariant 9.

**Requirement**  
Schema Publisher disappearance MUST NOT make Records non-portable.

**Classification**  
Invariant; Publisher disappearance; Record portability.

---

## REM-09-378 — Translation provenance and loss-disclosure invariant

**Source**  
Section 101, Invariant 10.

**Requirement**  
Schema translation MUST preserve provenance and disclose information loss.

**Classification**  
Invariant; translation; provenance and disclosure.

---

## REM-09-379 — Registry preference does not determine authority invariant

**Source**  
Section 101, Invariant 11.

**Requirement**  
Search rank or Schema Registry preference MUST NOT determine Schema authority.

**Classification**  
Invariant; Registry preference; Schema authority.

---

## REM-09-380 — No silent unsupported-Record conversion invariant

**Source**  
Section 101, Invariant 12.

**Requirement**  
Unsupported Records MUST NOT be converted silently.

**Classification**  
Invariant; unsupported Record; conversion disclosure.

---

## REM-09-381 — Schema validity safety-and-truth boundary invariant

**Source**  
Section 101, Invariant 13.

**Requirement**  
Schema validity MUST NOT be treated as guaranteeing content safety or factual truth.

**Classification**  
Invariant; Schema validity; safety and truth boundary.

---

## REM-09-382 — Minimal core Schema invariant

**Source**  
Section 101, Invariant 14.

**Requirement**  
Core Relay Schemas MUST remain limited to concepts necessary for broad interoperability.

**Classification**  
Invariant; minimal core; broad interoperability.

---

## REM-09-383 — Namespace non-reassignment invariant

**Source**  
Section 101, Invariant 15.

**Requirement**  
A Schema Namespace MUST NOT be silently reassigned to another Schema Publisher.

**Classification**  
Invariant; Schema Namespace; Publisher authority.

---

# Editorial QA record

## Scope verification

- Source content is limited to Section 101.
- All fifteen source invariants are represented individually.
- Section 102 compliance material is excluded.

## Numbering verification

- Previous endpoint: `REM-09-368`.
- Current range: `REM-09-369` through `REM-09-383`.
- Fifteen identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- Every invariant remains independently traceable to its Section 101 number.
- Compound structure/meaning and ownership effects remain together for Invariant 1.

## Normative-language verification

- All invariants retain mandatory or prohibitive force.
- Publisher disappearance cannot make Records non-portable.
- Translation retains both provenance and information-loss disclosure.
- Schema validity remains distinct from content safety and factual truth.

## Editorial verification

- No invariant is consolidated away or weakened.
- Core Schema scope remains limited to broad interoperability.
- Namespace authority cannot be reassigned silently.
