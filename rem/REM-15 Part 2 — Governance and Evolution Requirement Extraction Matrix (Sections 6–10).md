# REM-15 Part 2 — Governance and Evolution Requirement Extraction Matrix (Sections 6–10)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 6–10 of `design-notes/15-governance-and-evolution-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-15 sequence from `REM-15-024`.

---

## Extraction scope

This part covers non-constitutional technical evolution, Constitutional Regression, amendment safeguards and persistent-controller and Application principles.

Requirement identifiers continue at `REM-15-025`.

---

## REM-15-025 — Evolvable non-constitutional technical choices

**Source**  
Section 6 defines the associated governance or constitutional requirement.

**Requirement**  
Hash and signature algorithms, serialisation, compression, transport protocols, database architecture, Event-delivery mechanisms, Schema language, identifier encoding, storage systems and synchronisation optimisations **MAY** evolve.

**Classification**  
Technical evolution; algorithm; serialisation; transport; database; Event; Schema; identifier; storage; synchronisation; permission.

---

## REM-15-026 — Technical change continuity constraint

**Source**  
Section 6 defines the associated governance or constitutional requirement.

**Requirement**  
Changes to non-constitutional technical systems **MUST** preserve constitutional continuity.

**Classification**  
Technical evolution; constitutional continuity; change constraint.

---

## REM-15-027 — Constitutional Regression definition

**Source**  
Section 7 defines the associated governance or constitutional requirement.

**Requirement**  
A proposal **MUST** be treated as a Constitutional Regression when it would materially weaken Controller authority, portability, migration, Application replaceability, Provider replaceability, Permission boundaries, independent verification, durable Record identity or open implementation.

**Classification**  
Constitutional Regression; definition; Controller; portability; migration; replaceability; Permission; verification; Record identity; open implementation.

---

## REM-15-028 — Constitutional Regression examples are non-normative

**Source**  
Section 7 defines the associated governance or constitutional requirement.

**Requirement**  
**Non-normative Examples:** Constitutional Regressions include allowing a compliant Provider to refuse all operational migration, making an Application the sole authority for canonical Records, making Identity resolution depend permanently on one commercial registry or permitting general model training under ordinary read Permission.

**Classification**  
Non-normative; Constitutional Regression; Provider; Application; Record; Identity resolution; model training; Permission.

---

## REM-15-029 — No ordinary acceptance of Constitutional Regression

**Source**  
Section 7 defines the associated governance or constitutional requirement.

**Requirement**  
A Constitutional Regression **MUST NOT** be accepted through ordinary protocol evolution.

**Classification**  
Constitutional Regression; ordinary evolution; acceptance; prohibition.

---

## REM-15-030 — Extraordinary amendment mechanism

**Source**  
Section 8 defines the associated governance or constitutional requirement.

**Requirement**  
Relay **MAY** require a mechanism for correcting or redefining a constitutional rule under extraordinary circumstances.

**Classification**  
Constitutional amendment; mechanism; extraordinary circumstance; permission.

---

## REM-15-031 — Constitutional amendment safeguards

**Source**  
Section 8 defines the associated governance or constitutional requirement.

**Requirement**  
A constitutional amendment **SHOULD** require clearly identified necessity, public rationale, documented alternatives, compatibility analysis, user-impact analysis, an extended review period, an extraordinary approval threshold, implementation diversity, a migration path and explicit acknowledgement of affected constitutional guarantees.

**Classification**  
Constitutional amendment; necessity; rationale; alternative; compatibility; user impact; review; approval; diversity; migration; acknowledgement.

---

## REM-15-032 — Prohibited purpose-negating changes

**Source**  
Section 8 defines the associated governance or constitutional requirement.

**Requirement**  
A change **MAY** remain prohibited even with broad support where it would negate Relay's purpose.

**Classification**  
Constitutional amendment; prohibited change; broad support; Relay purpose; permission.

---

## REM-15-033 — Persistent Controller principle

**Source**  
Section 9 defines the associated governance or constitutional requirement.

**Requirement**  
People and other valid Controllers **MUST** be treated as the persistent entities of Relay.

**Classification**  
Permanent principle; person; Controller; persistence.

---

## REM-15-034 — Replaceable participant principle

**Source**  
Section 9 defines the associated governance or constitutional requirement.

**Requirement**  
Providers and Applications **MUST** be treated as replaceable participants.

**Classification**  
Permanent principle; Provider; Application; replaceability.

---

## REM-15-035 — Application experience competition

**Source**  
Section 10 defines the associated governance or constitutional requirement.

**Requirement**  
Applications **SHOULD** differentiate through design, workflow, algorithms, features, community and performance.

**Classification**  
Application competition; experience; design; workflow; algorithm; feature; community; performance.

---

## REM-15-036 — No Application competition through capture

**Source**  
Section 10 defines the associated governance or constitutional requirement.

**Requirement**  
Applications **MUST NOT** compete by capturing Identity or canonical data.

**Classification**  
Application competition; Identity capture; canonical data; prohibition.

---

# Consolidation and de-duplication record

No duplicate requirement was merged in this part. Constitutional, governance-structure and permanent-principle effects remain separately traceable.

---

# Non-normative material accounting

Entries explicitly marked non-normative remain illustrative and create no independent requirement.

---

# Open-question and provisional accounting

Sections 6–10 contain no explicit open design question and no explicit provisional decision unless expressly marked in an entry.

No organisation, council membership, implementation, voting system or technical mechanism is selected.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 6–10.
- Every normative effect and explicit example in scope remains represented or accounted for.

## Numbering verification

- Previous endpoint: `REM-15-024`.
- Current range: `REM-15-025` through `REM-15-036`.
- The sequence is continuous and unique.

## Traceability verification

- Every entry names its source section.
- All five source sections are represented.
- The design note remains authoritative.

## Normative-language verification

- Mandatory, recommended, prohibited and permissive effects retain **MUST**, **SHOULD**, **MUST NOT**, **SHOULD NOT** and **MAY**.
- Conditions and constitutional qualifications remain explicit.

## Non-normative verification

- Illustrative actors, structures and examples remain non-normative.

## Editorial verification

- Governance remains stewardship rather than ownership.
- Constitutional continuity and replaceability boundaries remain explicit.
