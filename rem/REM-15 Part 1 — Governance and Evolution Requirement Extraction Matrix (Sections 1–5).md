# REM-15 Part 1 — Governance and Evolution Requirement Extraction Matrix (Sections 1–5)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 1–5 of `design-notes/15-governance-and-evolution-model.md`.

The authoritative design source remains the sole normative source. This part begins the REM-15 sequence.

---

## Extraction scope

This part covers governance definition and purpose, constitutional layers, the Continuity Principle and constitutional objects.

Requirement identifiers begin at `REM-15-001`.

---

## REM-15-001 — Governance and Evolution Model definition

**Source**  
Section 1 defines the associated governance or constitutional requirement.

**Requirement**  
The Relay Governance and Evolution Model **MUST** define how the Relay Protocol, core Schemas, reserved namespaces, conformance profiles and official specifications may change over time.

**Classification**  
Governance Model; definition; protocol evolution; core Schema; namespace; profile; specification.

---

## REM-15-002 — Governance non-ownership boundary

**Source**  
Section 1 defines the associated governance or constitutional requirement.

**Requirement**  
Relay governance **MUST NOT** own Relay Identities, Relay Repositories, Relay Records, Provider infrastructure, Applications, implementations, user Relationships or third-party Schemas.

**Classification**  
Governance; non-ownership; Identity; Repository; Record; Provider; Application; Relationship; Schema.

---

## REM-15-003 — Governance stewardship role

**Source**  
Section 1 defines the associated governance or constitutional requirement.

**Requirement**  
Relay governance **MUST** be treated as a stewardship function.

**Classification**  
Governance; stewardship; role definition.

---

## REM-15-004 — Shared technical commons and unilateral control

**Source**  
Section 1 defines the associated governance or constitutional requirement.

**Requirement**  
Relay governance **MUST** maintain the shared technical commons required for independent implementations to interoperate and **MUST NOT** allow one company, Provider, Application or implementation to redefine Relay unilaterally.

**Classification**  
Governance; technical commons; independent implementation; interoperability; unilateral control; prohibition.

---

## REM-15-005 — Evolution without ownership

**Source**  
Section 1 defines the associated governance or constitutional requirement.

**Requirement**  
Relay **MUST** be capable of evolving without becoming owned.

**Classification**  
Core governance principle; evolution; ownership; constitutional requirement.

---

## REM-15-006 — Governance Model purpose

**Source**  
Section 2 defines the associated governance or constitutional requirement.

**Requirement**  
The Governance and Evolution Model **MUST** define who may propose and review changes, how decisions are made, which principles may not be weakened, how specifications and namespaces are maintained, how conformance requirements evolve, how security emergencies are handled and how governance may be replaced.

**Classification**  
Governance purpose; proposal; review; decision; constitutional principle; specification; namespace; conformance; security emergency; governance replacement.

---

## REM-15-007 — Protection from capture and paralysis

**Source**  
Section 2 defines the associated governance or constitutional requirement.

**Requirement**  
The Governance and Evolution Model **MUST** protect Relay from governance capture and governance paralysis.

**Classification**  
Governance purpose; capture; paralysis; protection.

---

## REM-15-008 — Governance capture definition

**Source**  
Section 2 defines the associated governance or constitutional requirement.

**Requirement**  
Governance capture **MUST** be treated as one organisation gaining practical control over the protocol and bending it toward its commercial interests.

**Classification**  
Governance capture; definition; organisational control; commercial interest.

---

## REM-15-009 — Governance paralysis definition

**Source**  
Section 2 defines the associated governance or constitutional requirement.

**Requirement**  
Governance paralysis **MUST** be treated as the protocol becoming unable to respond to security failures, cryptographic changes, interoperability problems, new technologies, implementation experience or legitimate user needs.

**Classification**  
Governance paralysis; definition; security; cryptography; interoperability; technology; implementation; user need.

---

## REM-15-010 — Stability and adaptability balance

**Source**  
Section 2 defines the associated governance or constitutional requirement.

**Requirement**  
Relay **MUST** remain stable enough to trust and adaptable enough to survive.

**Classification**  
Governance principle; stability; adaptability; trust; survival.

---

## REM-15-011 — Governance-layer distinction

**Source**  
Section 3 defines the associated governance or constitutional requirement.

**Requirement**  
Relay governance **MUST** distinguish constitutional principles, protocol requirements, implementation choices and Application or Provider policy.

**Classification**  
Constitutional layer; protocol requirement; implementation choice; Application policy; Provider policy; distinction.

---

## REM-15-012 — Layer-specific change thresholds

**Source**  
Section 3 defines the associated governance or constitutional requirement.

**Requirement**  
Constitutional principles, protocol requirements, implementation choices and Application or Provider policy **MUST** have different change thresholds.

**Classification**  
Governance layer; change threshold; constitutional principle; protocol requirement; implementation choice; policy.

---

## REM-15-013 — Constitutional-principle definition

**Source**  
Section 3 defines the associated governance or constitutional requirement.

**Requirement**  
Constitutional principles **MUST** define Relay's permanent ownership and continuity guarantees.

**Classification**  
Constitutional principle; definition; ownership; continuity.

---

## REM-15-014 — Protocol-requirement definition

**Source**  
Section 3 defines the associated governance or constitutional requirement.

**Requirement**  
Protocol requirements **MUST** define interoperable technical behaviour.

**Classification**  
Protocol requirement; definition; interoperability; technical behaviour.

---

## REM-15-015 — Implementation-choice definition

**Source**  
Section 3 defines the associated governance or constitutional requirement.

**Requirement**  
Implementation choices **MUST** define how an implementation satisfies protocol requirements internally.

**Classification**  
Implementation choice; definition; protocol requirement; internal architecture.

---

## REM-15-016 — Application and Provider policy definition

**Source**  
Section 3 defines the associated governance or constitutional requirement.

**Requirement**  
Application and Provider policy **MUST** define optional service, moderation and commercial decisions within protocol boundaries.

**Classification**  
Application policy; Provider policy; definition; service; moderation; commercial decision; protocol boundary.

---

## REM-15-017 — No silent constitutional rule from popularity

**Source**  
Section 3 defines the associated governance or constitutional requirement.

**Requirement**  
A popular implementation or policy **MUST NOT** silently become a constitutional rule.

**Classification**  
Constitutional layer; popular implementation; policy; silent promotion; prohibition.

---

## REM-15-018 — Continuity Principle

**Source**  
Section 4 defines the associated governance or constitutional requirement.

**Requirement**  
No future Relay version **MAY** intentionally reduce a Controller's ownership, portability or continuity below the minimum guarantees of an earlier compliant version.

**Classification**  
Continuity Principle; future version; Controller; ownership; portability; continuity; prohibition.

---

## REM-15-019 — Prohibited future-version regressions

**Source**  
Section 4 defines the associated governance or constitutional requirement.

**Requirement**  
A future Relay version **MUST NOT** make Relay Identities permanently Provider-owned, make Repository migration optional for compliant Providers, make Record URIs Application-dependent, make Permission Grants irrevocable, make Application replacement impossible, make Identity recovery depend on one commercial service, make canonical Records inseparable from proprietary interfaces or permit disposal of unknown valid data during migration.

**Classification**  
Continuity Principle; future version; Provider ownership; migration; Record URI; Permission Grant; Application replacement; Identity recovery; canonical Record; unknown data; prohibition.

---

## REM-15-020 — Permitted future-model improvements

**Source**  
Section 4 defines the associated governance or constitutional requirement.

**Requirement**  
A future Relay version **MAY** introduce models that are more secure, private, efficient, usable, decentralised or interoperable.

**Classification**  
Protocol evolution; security; privacy; efficiency; usability; decentralisation; interoperability; permission.

---

## REM-15-021 — No removal of continuity capability

**Source**  
Section 4 defines the associated governance or constitutional requirement.

**Requirement**  
A future Relay version **MUST NOT** remove the underlying ability of a person to preserve continuity.

**Classification**  
Continuity Principle; future version; person; continuity; prohibition.

---

## REM-15-022 — Constitutional objects

**Source**  
Section 5 defines the associated governance or constitutional requirement.

**Requirement**  
Relay governance **MUST** treat Relay Identity, Controller authority, Provider replaceability, Application replaceability, Repository portability, stable Record identity, explicit Permission, revocation, Relationship continuity, independent verification, preservation of unknown valid data, role separation and open implementation rights as constitutional objects.

**Classification**  
Constitutional object; Identity; Controller; Provider; Application; Repository; Record; Permission; revocation; Relationship; verification; preservation; role separation; implementation right.

---

## REM-15-023 — Clarification and strengthening of constitutional objects

**Source**  
Section 5 defines the associated governance or constitutional requirement.

**Requirement**  
Constitutional objects **MAY** be clarified or strengthened.

**Classification**  
Constitutional object; clarification; strengthening; permission.

---

## REM-15-024 — No dominant-implementation removal

**Source**  
Section 5 defines the associated governance or constitutional requirement.

**Requirement**  
A constitutional object **MUST NOT** be removed merely because its removal benefits a dominant implementation.

**Classification**  
Constitutional object; dominant implementation; removal; prohibition.

---

# Consolidation and de-duplication record

No duplicate requirement was merged in this part.

Governance non-ownership, stewardship, continuity and constitutional-layer boundaries remain separately traceable.

---

# Non-normative material accounting

The source lists governance failure modes and future-model qualities as clauses of their associated requirements. No organisation, implementation or mechanism is selected by example.

---

# Open-question and provisional accounting

Sections 1–5 contain no explicit open design question and no explicit provisional marker.

No governance body, voting rule, namespace operator or amendment procedure is selected.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 1–5; Section 6 and later technical choices are excluded.
- Definition, purpose, governance layers, continuity and constitutional objects remain represented.

## Numbering verification

- Identifiers begin at `REM-15-001`.
- Identifiers end at `REM-15-024`.
- The sequence is continuous and unique.

## Traceability verification

- Every requirement names its source section.
- All five source sections are represented.
- The design note remains the authoritative source.

## Normative-language verification

- Mandatory, prohibited and permissive effects retain **MUST**, **MUST NOT** and **MAY**.
- Definitions are expressed without weakening their source boundaries.
- Future improvements remain permitted only while continuity is preserved.

## Non-normative verification

- No illustrative organisation, commercial interest or technical mechanism becomes mandatory.

## Editorial verification

- Governance remains stewardship rather than ownership.
- Constitutional and technical layers remain distinct.
- The Continuity Principle prohibits regressions below earlier compliant guarantees.
- Constitutional objects may be strengthened but not removed for dominant-implementation benefit.
