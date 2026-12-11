# REM-15 Part 18 — Governance and Evolution Requirement Extraction Matrix (Sections 86–90)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 86–90 of `design-notes/15-governance-and-evolution-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-15 sequence from `REM-15-187`.

---

## Extraction scope

This part covers test conflicts, certification decentralisation, conformance marks and security response and advisories.

Requirement identifiers continue at `REM-15-188`.

---

## REM-15-188 — Test-specification conflict response

**Source**  
Section 86 defines the associated namespace, Schema, conformance, security or intellectual-property requirement.

**Requirement**  
Where a test conflicts with the specification, the discrepancy **MUST** be reported, affected certification **SHOULD** be reviewed, the test **MUST NOT** silently redefine the protocol and governance **MUST** clarify or amend the specification.

**Classification**  
Conformance governance; test; specification; conflict; report; certification; protocol; clarification; amendment.

---

## REM-15-189 — Multiple certification providers

**Source**  
Section 87 defines the associated namespace, Schema, conformance, security or intellectual-property requirement.

**Requirement**  
Relay **MAY** recognise multiple independent certification providers.

**Classification**  
Certification; decentralisation; provider; independence; permission.

---

## REM-15-190 — No mandatory commercial certifier

**Source**  
Section 87 defines the associated namespace, Schema, conformance, security or intellectual-property requirement.

**Requirement**  
Certification **MUST NOT** require purchasing services from one mandatory commercial operator.

**Classification**  
Certification; commercial operator; mandatory service; prohibition.

---

## REM-15-191 — Conformance mark protection

**Source**  
Section 88 defines the associated namespace, Schema, conformance, security or intellectual-property requirement.

**Requirement**  
Governance **MAY** protect official Relay conformance marks against misleading use.

**Classification**  
Conformance mark; governance; misleading use; protection; permission.

---

## REM-15-192 — Conformance mark meaning

**Source**  
Section 88 defines the associated namespace, Schema, conformance, security or intellectual-property requirement.

**Requirement**  
An official Relay conformance mark **MUST** represent tested profile compliance and **MUST NOT** be treated as general endorsement.

**Classification**  
Conformance mark; tested profile; compliance; endorsement; prohibition.

---

## REM-15-193 — Security response process

**Source**  
Section 89 defines the associated namespace, Schema, conformance, security or intellectual-property requirement.

**Requirement**  
Relay governance **SHOULD** maintain a process for receiving vulnerability reports, coordinating affected implementations, assessing severity, preparing advisories, managing embargoes, updating tests, publishing mitigations and supporting cryptographic transitions.

**Classification**  
Security governance; vulnerability; implementation; severity; advisory; embargo; test; mitigation; cryptography.

---

## REM-15-194 — Security advisory contents

**Source**  
Section 90 defines the associated namespace, Schema, conformance, security or intellectual-property requirement.

**Requirement**  
A security advisory **SHOULD** identify affected versions and profiles, severity, exploitation conditions, mitigations, upgrade guidance, compatibility implications and disclosure timeline.

**Classification**  
Security governance; advisory; version; profile; severity; exploitation; mitigation; upgrade; compatibility; disclosure.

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

- Source content is limited to Sections 86–90.
- Every normative effect and explicit example or open question remains represented.

## Numbering verification

- Previous endpoint: `REM-15-187`.
- Current range: `REM-15-188` through `REM-15-194`.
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
