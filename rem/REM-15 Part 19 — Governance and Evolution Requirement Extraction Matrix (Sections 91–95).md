# REM-15 Part 19 — Governance and Evolution Requirement Extraction Matrix (Sections 91–95)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 91–95 of `design-notes/15-governance-and-evolution-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-15 sequence from `REM-15-194`.

---

## Extraction scope

This part covers coordinated disclosure, emergency updates, cryptographic transitions, conflicts and recusal.

Requirement identifiers continue at `REM-15-195`.

---

## REM-15-195 — Temporary security confidentiality

**Source**  
Section 91 defines the associated namespace, Schema, conformance, security or intellectual-property requirement.

**Requirement**  
Temporary confidentiality **MAY** be used while patches are prepared, Providers are notified, active exploitation is assessed or users are protected.

**Classification**  
Security governance; confidentiality; patch; Provider; exploitation; user protection; permission.

---

## REM-15-196 — Limited accountable confidentiality

**Source**  
Section 91 defines the associated namespace, Schema, conformance, security or intellectual-property requirement.

**Requirement**  
Security confidentiality **MUST** remain limited and accountable.

**Classification**  
Security governance; confidentiality; limitation; accountability.

---

## REM-15-197 — Emergency specification actions

**Source**  
Section 92 defines the associated namespace, Schema, conformance, security or intellectual-property requirement.

**Requirement**  
An emergency specification update **MAY** temporarily disable an unsafe feature, raise minimum versions, deprecate a key algorithm, require additional verification or alter conformance status.

**Classification**  
Security governance; emergency update; feature; version; key algorithm; verification; conformance; permission.

---

## REM-15-198 — Ordinary review after emergency

**Source**  
Section 92 defines the associated namespace, Schema, conformance, security or intellectual-property requirement.

**Requirement**  
Emergency specification changes **MUST** later receive ordinary review.

**Classification**  
Security governance; emergency change; ordinary review.

---

## REM-15-199 — Planned cryptographic transition

**Source**  
Section 93 defines the associated namespace, Schema, conformance, security or intellectual-property requirement.

**Requirement**  
Governance **MUST** support planned transition when a hash or signature system weakens, canonical encoding becomes unsafe or key sizes become inadequate.

**Classification**  
Security governance; cryptographic transition; hash; signature; encoding; key size.

---

## REM-15-200 — Cryptographic-transition continuity

**Source**  
Section 93 defines the associated namespace, Schema, conformance, security or intellectual-property requirement.

**Requirement**  
A cryptographic transition **SHOULD** preserve historical verification, stable logical identifiers, migration and dual-signature or checkpoint paths where needed.

**Classification**  
Security governance; cryptographic transition; historical verification; identifier; migration; dual signature; checkpoint.

---

## REM-15-201 — Conflict-of-interest disclosure

**Source**  
Section 94 defines the associated namespace, Schema, conformance, security or intellectual-property requirement.

**Requirement**  
Governance participants **SHOULD** disclose relevant employment, ownership, investment, Provider or Application operation, patent interests, certification revenue and consulting relationships.

**Classification**  
Conflict of interest; disclosure; employment; ownership; investment; Provider; Application; patent; certification; consulting.

---

## REM-15-202 — Recusal requirement

**Source**  
Section 95 defines the associated namespace, Schema, conformance, security or intellectual-property requirement.

**Requirement**  
A governance participant **MAY** be required to recuse from decisions directly affecting a significant private interest.

**Classification**  
Conflict of interest; recusal; decision; private interest; permission.

---

## REM-15-203 — Recusal and technical input

**Source**  
Section 95 defines the associated namespace, Schema, conformance, security or intellectual-property requirement.

**Requirement**  
Recusal **SHOULD NOT** prevent technical input but **MAY** restrict formal decision authority.

**Classification**  
Conflict of interest; recusal; technical input; decision authority; recommendation; permission.

---

# Consolidation and de-duplication record

No duplicate requirement was merged. Namespace, Schema, security and open-implementation effects remain separately traceable.

---

# Non-normative material accounting

Examples and open legal questions remain explicitly non-normative.

---

# Open-question and provisional accounting

Open questions remain unresolved. No legal structure, certifier, algorithm or governance operator is selected.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 91–95.
- Every normative effect and explicit example or open question remains represented.

## Numbering verification

- Previous endpoint: `REM-15-194`.
- Current range: `REM-15-195` through `REM-15-203`.
- The sequence is continuous and unique.

## Traceability verification

- Every entry names its source section.
- All five source sections are represented.
- The design note remains authoritative.

## Normative-language verification

- Mandatory, recommended, prohibited and permissive effects retain their source strength.
- Conditions and accountability qualifications remain explicit.

## Non-normative verification

- Examples and unresolved legal questions remain outside unsupported normative promotion.

## Editorial verification

- Constitutional continuity, independent implementation and open governance remain preserved.
