# EA-05-13 — Application and Client Compliance Requirements Catalogue

## Part 2 — Profiles, Replaceability and Canonical State

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Client Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines profile-specific compliance, Application replacement, experience-layer freedom, UI ownership and classification of canonical, portable, derived, temporary and non-portable state.

The authoritative design source remains `design-notes/13-application-and-client-compliance-model.md`.

---

# 2. Scope

This part covers Sections 6–10 and `REM-13-022–040`. Section 11 and later concealed-substitute requirements are deferred.

---

# 3. Requirements

---

## REL-CLI-019

### Title

Profile-specific compliance claims

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

Applications **MAY** claim compliance under specific profiles.

### Rationale

This requirement preserves Application replaceability, canonical ownership and honest classification of portable, derived, temporary and non-portable state.

### Source

- REM-13-022
- `design-notes/13-application-and-client-compliance-model.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-CLI-020

### Title

Profile-specific operation requirements

**Level:** Conformance

**Normative Keyword:** **MUST NOT**

### Statement

A read-only feed Client **MUST NOT** be required to support every operation expected of a full editing Client merely to claim its narrower profile.

### Rationale

This requirement preserves Application replaceability, canonical ownership and honest classification of portable, derived, temporary and non-portable state.

### Source

- REM-13-024
- `design-notes/13-application-and-client-compliance-model.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-CLI-021

### Title

Profile identification in compliance claims

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

An Application compliance claim **MUST** identify the relevant profile.

### Rationale

This requirement preserves Application replaceability, canonical ownership and honest classification of portable, derived, temporary and non-portable state.

### Source

- REM-13-025
- `design-notes/13-application-and-client-compliance-model.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-CLI-022

### Title

Application replacement without canonical Record loss

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A user **MUST** be able to stop using an Application without losing canonical Records that the Application created under Relay authority.

### Rationale

This requirement preserves Application replaceability, canonical ownership and honest classification of portable, derived, temporary and non-portable state.

### Source

- REM-13-026
- `design-notes/13-application-and-client-compliance-model.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-CLI-023

### Title

Replacement Application capabilities for supported Schemas

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

For supported Schemas, another compatible Application **SHOULD** be able to:

1. retrieve the same Records;
2. preserve the same Record URIs;
3. display the same canonical content;
4. submit authorised updates;
5. continue supported Relationships;
6. retain provenance; and
7. follow Repository migration.

### Rationale

This requirement preserves Application replaceability, canonical ownership and honest classification of portable, derived, temporary and non-portable state.

### Source

- REM-13-027
- `design-notes/13-application-and-client-compliance-model.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-CLI-024

### Title

No interface or proprietary-feature equivalence requirement

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A replacement Application **MUST NOT** be required to reproduce the replaced Application's interface or proprietary features.

### Rationale

This requirement preserves Application replaceability, canonical ownership and honest classification of portable, derived, temporary and non-portable state.

### Source

- REM-13-028
- `design-notes/13-application-and-client-compliance-model.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-CLI-025

### Title

Replacement access to reasonably expected canonical state

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A replacement Application **MUST** be able to interact with the canonical state that the user reasonably expected to own.

### Rationale

This requirement preserves Application replaceability, canonical ownership and honest classification of portable, derived, temporary and non-portable state.

### Source

- REM-13-029
- `design-notes/13-application-and-client-compliance-model.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-CLI-026

### Title

Experience-layer differentiation

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

An Application **MAY** own and differentiate through:

1. interface design;
2. workflows;
3. visual layout;
4. editing tools;
5. recommendation algorithms;
6. notifications;
7. ranking methods;
8. productivity features;
9. collaborative experiences;
10. performance optimisations;
11. branding; and
12. commercial model.

### Rationale

This requirement preserves Application replaceability, canonical ownership and honest classification of portable, derived, temporary and non-portable state.

### Source

- REM-13-030
- `design-notes/13-application-and-client-compliance-model.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-CLI-027

### Title

No experience-layer ownership of canonical assets

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** claim ownership merely through its experience layer over:

1. the user's Relay Identity;
2. canonical Records;
3. stable Record URIs;
4. Relationships;
5. Credentials;
6. Permission Grants;
7. Repository history; or
8. source provenance.

### Rationale

This requirement preserves Application replaceability, canonical ownership and honest classification of portable, derived, temporary and non-portable state.

### Source

- REM-13-031
- `design-notes/13-application-and-client-compliance-model.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-CLI-028

### Title

No universal Relay user interface

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

Relay **MUST NOT** require one universal user interface.

### Rationale

This requirement preserves Application replaceability, canonical ownership and honest classification of portable, derived, temporary and non-portable state.

### Source

- REM-13-032
- `design-notes/13-application-and-client-compliance-model.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-CLI-029

### Title

Application interface freedom

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

Applications **MAY** decide:

1. how Records are displayed;
2. which supported features are emphasised;
3. which feeds are generated;
4. which workflows are offered;
5. which communities are served; and
6. which design conventions are used.

### Rationale

This requirement preserves Application replaceability, canonical ownership and honest classification of portable, derived, temporary and non-portable state.

### Source

- REM-13-033
- `design-notes/13-application-and-client-compliance-model.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-CLI-030

### Title

Interface freedom does not permit concealed ownership or portability

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Application interface freedom **MUST NOT** be used to conceal canonical ownership or portability.

### Rationale

This requirement preserves Application replaceability, canonical ownership and honest classification of portable, derived, temporary and non-portable state.

### Source

- REM-13-034
- `design-notes/13-application-and-client-compliance-model.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-CLI-031

### Title

Interface ownership and underlying Record boundary

**Level:** Constitutional

**Normative Keyword:** **MAY / MUST NOT**

### Statement

An Application **MAY** own the interface through which a user experiences a Record, but **MUST NOT** own the underlying Record merely by providing that interface.

### Rationale

This requirement preserves Application replaceability, canonical ownership and honest classification of portable, derived, temporary and non-portable state.

### Source

- REM-13-035
- `design-notes/13-application-and-client-compliance-model.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-CLI-032

### Title

No concealed materially complete internal representation

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A compliant Application **MUST NOT** intentionally make its hidden internal representation materially more complete than the user's Relay representation where doing so creates undisclosed dependency on the Application.

### Rationale

This requirement preserves Application replaceability, canonical ownership and honest classification of portable, derived, temporary and non-portable state.

### Source

- REM-13-036
- `design-notes/13-application-and-client-compliance-model.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-CLI-033

### Title

External material state classification and disclosure

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

If an Application stores material user-created state outside Relay, it **MUST** classify and disclose that state.

### Rationale

This requirement preserves Application replaceability, canonical ownership and honest classification of portable, derived, temporary and non-portable state.

### Source

- REM-13-037
- `design-notes/13-application-and-client-compliance-model.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-CLI-034

### Title

Recommended state models

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

An Application **SHOULD** use one of the following models:

1. a canonical Relay Record stored directly as a Relay Record;
2. a portable extension Record stored through a documented namespaced Relay Schema;
3. derived Application state generated from canonical Records and capable of being rebuilt;
4. temporary local state that is intentionally short-lived and not reasonably expected to survive Application replacement; or
5. non-portable feature state that cannot currently be represented portably and is clearly disclosed to the user.

### Rationale

This requirement preserves Application replaceability, canonical ownership and honest classification of portable, derived, temporary and non-portable state.

### Source

- REM-13-039
- `design-notes/13-application-and-client-compliance-model.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-CLI-035

### Title

No false canonical-history presentation

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** silently present non-portable state as though it belongs to the user's canonical Relay history.

### Rationale

This requirement preserves Application replaceability, canonical ownership and honest classification of portable, derived, temporary and non-portable state.

### Source

- REM-13-040
- `design-notes/13-application-and-client-compliance-model.md`, Sections 6–10

### Related Invariants

- CI-04
- CI-05
- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-13-023`: Application profile examples are non-normative remains non-normative.
- `REM-13-038`: Material user-created state examples are non-normative remains non-normative.

No profile registry, feature taxonomy, interface, storage technology or mandatory state vocabulary is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-13-022–040` appears in a Source field. Both non-normative entries remain accounted for. Profile proportionality, replacement capability, experience-layer freedom, canonical-asset ownership boundaries and all five state models remain represented.

---

# 6. Editorial QA

- Coverage: Sections 6–10; `REM-13-022–040`.
- Numbering: `REL-CLI-019–035`, continuous after `REL-CLI-018`.
- Normative entries: 17; non-normative entries: 2.
- Replacement capability retains supported-Schema and reasonable-user-expectation qualifications.
- UI freedom does not conceal canonical ownership or portability.
- State-model selection retains SHOULD strength.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 2 preserves differentiated experiences without permitting interface or hidden-state lock-in.

This part is ready for founder review and later canonical assembly.
