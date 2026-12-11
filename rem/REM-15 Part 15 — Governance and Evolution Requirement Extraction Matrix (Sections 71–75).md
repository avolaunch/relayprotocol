# REM-15 Part 15 — Governance and Evolution Requirement Extraction Matrix (Sections 71–75)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 71–75 of `design-notes/15-governance-and-evolution-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-15 sequence from `REM-15-160`.

---

## Extraction scope

This part covers downgrade prevention, historical verification, reserved namespaces, Minimal Core and external innovation.

Requirement identifiers continue at `REM-15-161`.

---

## REM-15-161 — No insecure version downgrade

**Source**  
Section 71 defines the associated review, decision, versioning or namespace requirement.

**Requirement**  
Version negotiation **MUST NOT** allow an attacker to force an insecure older version.

**Classification**  
Versioning; negotiation; downgrade; attacker; insecure version; prohibition.

---

## REM-15-162 — Minimum safe version guidance

**Source**  
Section 71 defines the associated review, decision, versioning or namespace requirement.

**Requirement**  
Governance **SHOULD** publish minimum safe version guidance following severe vulnerabilities.

**Classification**  
Versioning; governance; safe version; vulnerability; guidance.

---

## REM-15-163 — Long-term historical verification

**Source**  
Section 72 defines the associated review, decision, versioning or namespace requirement.

**Requirement**  
After deprecation, the ecosystem **SHOULD** retain enough documentation and software to verify historical Records, read old exports, interpret old Identity Documents, understand deprecated Schemas and migrate where feasible.

**Classification**  
Historical verification; deprecation; documentation; software; Record; export; Identity Document; Schema; migration.

---

## REM-15-164 — Reserved namespace authority

**Source**  
Section 73 defines the associated review, decision, versioning or namespace requirement.

**Requirement**  
Relay governance **MAY** reserve namespaces required for shared protocol meaning.

**Classification**  
Reserved namespace; governance; shared meaning; permission.

---

## REM-15-165 — Reserved namespace examples are non-normative

**Source**  
Section 73 defines the associated review, decision, versioning or namespace requirement.

**Requirement**  
**Non-normative Examples:** reserved namespaces may include relay.identity, relay.repository, relay.permission, relay.relationship, relay.event, relay.profile and relay.post.

**Classification**  
Non-normative; reserved namespace; example.

---

## REM-15-166 — Reserved naming convention unresolved

**Source**  
Section 73 defines the associated review, decision, versioning or namespace requirement.

**Requirement**  
**Non-normative Open Question:** the exact reserved-namespace naming convention remains unresolved.

**Classification**  
Non-normative; open question; namespace; naming convention.

---

## REM-15-167 — Minimal Core admission test

**Source**  
Section 74 defines the associated review, decision, versioning or namespace requirement.

**Requirement**  
A Schema or Event **MUST** enter the reserved namespace only when multiple unrelated implementations need common meaning, portability materially depends on standardisation, the concept is sufficiently stable, external namespacing would cause harmful fragmentation and governance burden is justified.

**Classification**  
Minimal Core; Schema; Event; reserved namespace; interoperability; portability; stability; fragmentation; governance.

---

## REM-15-168 — No central approval for external innovation

**Source**  
Section 75 defines the associated review, decision, versioning or namespace requirement.

**Requirement**  
Third-party Schemas, Event types and extensions **SHOULD NOT** require central approval when they use valid external namespaces.

**Classification**  
External innovation; Schema; Event; extension; central approval; namespace.

---

## REM-15-169 — Governance coordinates the commons

**Source**  
Section 75 defines the associated review, decision, versioning or namespace requirement.

**Requirement**  
Governance **MUST** coordinate the shared commons.

**Classification**  
External innovation; governance; commons; coordination.

---

## REM-15-170 — Governance does not approve all innovation

**Source**  
Section 75 defines the associated review, decision, versioning or namespace requirement.

**Requirement**  
Governance **MUST NOT** approve all innovation.

**Classification**  
External innovation; governance; approval; prohibition.

---

# Consolidation and de-duplication record

No duplicate requirement was merged. Review, decision, versioning and namespace effects remain separately traceable.

---

# Non-normative material accounting

Candidate mechanisms, literal versions and examples remain explicitly non-normative.

---

# Open-question and provisional accounting

Open questions remain visibly marked and unresolved. No threshold, duration or naming convention is selected.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 71–75.
- Every normative effect and explicit example or open question remains represented.

## Numbering verification

- Previous endpoint: `REM-15-160`.
- Current range: `REM-15-161` through `REM-15-170`.
- The sequence is continuous and unique.

## Traceability verification

- Every entry names its source section.
- All five source sections are represented.
- The design note remains authoritative.

## Normative-language verification

- Mandatory, recommended, prohibited and permissive effects retain their source strength.
- Conditions and feasibility qualifications remain explicit.

## Non-normative verification

- Examples and open questions remain outside unsupported normative promotion.

## Editorial verification

- Review, approval, versioning and namespace authority retain constitutional continuity boundaries.
