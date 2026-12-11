# REM-15 Part 24 — Governance and Evolution Requirement Extraction Matrix (Sections 116–120)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 116–120 of `design-notes/15-governance-and-evolution-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-15 sequence from `REM-15-243`.

---

## Extraction scope

This part covers required governance operations, governance invariants and initial compliance scenarios.

Requirement identifiers continue at `REM-15-244`.

---

## REM-15-244 — Mature governance operations

**Source**  
Section 116 defines the associated governance and evolution requirement.

**Requirement**  
A mature governance system **SHOULD** support proposal submission and classification, reviewer assignment, public discussion, conflict recording, constitutional/security/privacy review, candidate specifications, implementation trials, draft conformance tests, approval or rejection with rationale, protocol and Schema releases, deprecation, security advisories, historical archiving and stewardship transfer.

**Classification**  
Governance operation; proposal; review; conformance; release; deprecation; advisory; archive; transfer.

---

## REM-15-245 — No stewardship ownership of identities or repositories

**Source**  
Section 117 defines the associated governance and evolution requirement.

**Requirement**  
The Stewardship Body **MUST NOT** own Relay Identities or Repositories.

**Classification**  
Governance invariant; Stewardship Body; Identity; Repository; ownership; prohibition.

---

## REM-15-246 — Popularity does not define specification

**Source**  
Section 117 defines the associated governance and evolution requirement.

**Requirement**  
An implementation **MUST NOT** become the specification merely through popularity.

**Classification**  
Governance invariant; implementation; specification; popularity.

---

## REM-15-247 — No unilateral Provider or Application authority

**Source**  
Section 117 defines the associated governance and evolution requirement.

**Requirement**  
A single Provider or Application **MUST NOT** receive unilateral protocol authority.

**Classification**  
Governance invariant; Provider; Application; protocol authority; prohibition.

---

## REM-15-248 — Constitutional continuity

**Source**  
Section 117 defines the associated governance and evolution requirement.

**Requirement**  
Protocol evolution **MUST** preserve constitutional continuity.

**Classification**  
Governance invariant; evolution; constitutional continuity; mandatory.

---

## REM-15-249 — Migration and replaceability remain protected

**Source**  
Section 117 defines the associated governance and evolution requirement.

**Requirement**  
Migration and replaceability **MUST NOT** be removed through ordinary change.

**Classification**  
Governance invariant; migration; replaceability; ordinary change; prohibition.

---

## REM-15-250 — Reserved-namespace boundary

**Source**  
Section 117 defines the associated governance and evolution requirement.

**Requirement**  
The reserved namespace **MUST** govern shared meaning and **MUST NOT** govern all innovation.

**Classification**  
Governance invariant; reserved namespace; shared meaning; innovation; boundary.

---

## REM-15-251 — Independent schemas and extensions

**Source**  
Section 117 defines the associated governance and evolution requirement.

**Requirement**  
Third parties **MAY** create schemas and extensions without central product approval.

**Classification**  
Governance invariant; third party; Schema; extension; central approval; permission.

---

## REM-15-252 — Public traceability for normative changes

**Source**  
Section 117 defines the associated governance and evolution requirement.

**Requirement**  
Normative changes **MUST** have public traceability.

**Classification**  
Governance invariant; normative change; public traceability; mandatory.

---

## REM-15-253 — Tests linked to published requirements

**Source**  
Section 117 defines the associated governance and evolution requirement.

**Requirement**  
Conformance tests **MUST** remain linked to published requirements.

**Classification**  
Governance invariant; conformance test; published requirement; traceability.

---

## REM-15-254 — Limited and reviewable emergency powers

**Source**  
Section 117 defines the associated governance and evolution requirement.

**Requirement**  
Security emergency powers **MUST** remain limited and reviewable.

**Classification**  
Governance invariant; security; emergency power; limitation; review.

---

## REM-15-255 — Funding does not purchase control

**Source**  
Section 117 defines the associated governance and evolution requirement.

**Requirement**  
Funding **MUST NOT** purchase specification control.

**Classification**  
Governance invariant; funding; specification control; prohibition.

---

## REM-15-256 — Conflict disclosure

**Source**  
Section 117 defines the associated governance and evolution requirement.

**Requirement**  
Conflicts of interest **MUST** be disclosed.

**Classification**  
Governance invariant; conflict of interest; disclosure; mandatory.

---

## REM-15-257 — Historical public preservability

**Source**  
Section 117 defines the associated governance and evolution requirement.

**Requirement**  
Historical specifications and Schemas **MUST** remain publicly preservable.

**Classification**  
Governance invariant; historical specification; Schema; public preservation.

---

## REM-15-258 — Open independent implementation

**Source**  
Section 117 defines the associated governance and evolution requirement.

**Requirement**  
Relay implementation **MUST** remain legally and technically open to independent parties.

**Classification**  
Governance invariant; implementation; legal openness; technical openness; independent party.

---

## REM-15-259 — Governance invariant — replaceable governance body

**Source**  
Section 117 defines the associated governance and evolution requirement.

**Requirement**  
The governance body **MUST** remain replaceable.

**Classification**  
Governance invariant; governance body; replaceability; mandatory.

---

## REM-15-260 — Compatible-feature proposal scenario

**Source**  
Section 118 defines the associated governance and evolution requirement.

**Requirement**  
**Non-normative Compliant Scenario:** an optional encrypted event profile progresses through evidence, Experimental status, independent interoperability and review into a new profile without invalidating compliance with the preceding Relay version.

**Classification**  
Non-normative; compliant scenario; proposal; experimental; interoperability; version.

---

## REM-15-261 — Dominant-Provider proposal scenario

**Source**  
Section 119 defines the associated governance and evolution requirement.

**Requirement**  
**Non-normative Compliant Scenario:** constitutional and portability review rejects a dominant Provider’s indispensable global registry and permits a revised design with multiple independently verifiable resolvers.

**Classification**  
Non-normative; compliant scenario; Provider; registry; constitutional regression; resolver.

---

## REM-15-262 — Security-emergency scenario

**Source**  
Section 120 defines the associated governance and evolution requirement.

**Requirement**  
**Non-normative Compliant Scenario:** a vulnerable required signature algorithm triggers limited disclosure, an advisory, restricted new high-authority use, dual-signature transition, test updates, historical verification and later public review without mandating one vendor’s replacement service.

**Classification**  
Non-normative; compliant scenario; security emergency; signature algorithm; transition; historical verification; vendor.

---

# Consolidation and de-duplication record

No duplicate requirement was merged. Distinct governance permissions, duties, prohibitions, examples and unresolved questions remain separately traceable.

---

# Non-normative material accounting

Illustrative options, scenarios and examples remain explicitly non-normative where the source does not establish a binding rule.

---

# Open-question and provisional accounting

Open questions remain unresolved. Provisional decisions remain marked as provisional and do not silently settle the final governance design.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 116–120.
- Every normative effect and explicit example, open question or provisional decision remains represented.

## Numbering verification

- Previous endpoint: `REM-15-243`.
- Current range: `REM-15-244` through `REM-15-262`.
- The sequence is continuous and unique.

## Traceability verification

- Every entry names its source section.
- All source sections in this part are represented.
- The design note remains authoritative.

## Normative-language verification

- Mandatory, recommended, prohibited and permissive effects retain their source strength.
- Conditions, lists and accountability qualifications remain explicit.

## Non-normative verification

- Examples and unresolved questions remain outside unsupported normative promotion.

## Editorial verification

- Constitutional continuity, independent implementation, replaceability and open governance remain preserved.
