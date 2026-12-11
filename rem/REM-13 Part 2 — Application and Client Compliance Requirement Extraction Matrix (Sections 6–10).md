# REM-13 Part 2 — Application and Client Compliance Requirement Extraction Matrix (Sections 6–10)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 6–10 of `design-notes/13-application-and-client-compliance-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-13 sequence from `REM-13-021`.

---

## Extraction scope

This part covers Application compliance profiles, Application replaceability, experience-layer and UI ownership, and classification of canonical, portable, derived, temporary and non-portable state.

Requirement identifiers continue at `REM-13-022`.

---

## REM-13-022 — Profile-specific compliance claims

**Source**  
Section 6 permits Applications to claim compliance under specific profiles.

**Requirement**  
Applications **MAY** claim compliance under specific profiles.

**Classification**  
Application compliance; profile; permission.

---

## REM-13-023 — Application profile examples are non-normative

**Source**  
Section 6 lists possible Application compliance profiles.

**Requirement**  
**Non-normative Design Options:** Application profiles may include Read-only, Publishing, Editing, Local-first, Relationship, AI, Automation, Import, Migration or Full Relay Client profiles.

**Classification**  
Non-normative; Application profile; illustrative options.

---

## REM-13-024 — Profile-specific operation requirements

**Source**  
Section 6 states that a read-only feed client is not required to support every full editing-client operation.

**Requirement**  
A read-only feed Client **MUST NOT** be required to support every operation expected of a full editing Client merely to claim its narrower profile.

**Classification**  
Application profile; proportional obligations; read-only Client; limitation.

---

## REM-13-025 — Profile identification in compliance claims

**Source**  
Section 6 requires compliance claims to identify the relevant profile.

**Requirement**  
An Application compliance claim **MUST** identify the relevant profile.

**Classification**  
Compliance claim; profile identification; mandatory disclosure.

---

## REM-13-026 — Application replacement without canonical Record loss

**Source**  
Section 7 requires a user to be able to stop using an Application without losing canonical Records created under Relay authority.

**Requirement**  
A user **MUST** be able to stop using an Application without losing canonical Records that the Application created under Relay authority.

**Classification**  
Application replaceability; canonical Records; continuity.

---

## REM-13-027 — Replacement Application capabilities for supported Schemas

**Source**  
Section 7 lists capabilities another compatible Application should provide for supported Schemas.

**Requirement**  
For supported Schemas, another compatible Application **SHOULD** be able to:

1. retrieve the same Records;
2. preserve the same Record URIs;
3. display the same canonical content;
4. submit authorised updates;
5. continue supported Relationships;
6. retain provenance; and
7. follow Repository migration.

**Classification**  
Application replaceability; supported Schemas; recommended continuity capabilities.

---

## REM-13-028 — No interface or proprietary-feature equivalence requirement

**Source**  
Section 7 states that a replacement Application need not reproduce the same interface or proprietary features.

**Requirement**  
A replacement Application **MUST NOT** be required to reproduce the replaced Application's interface or proprietary features.

**Classification**  
Application replaceability; interface differentiation; proprietary features; limitation.

---

## REM-13-029 — Replacement access to reasonably expected canonical state

**Source**  
Section 7 requires the replacement Application to interact with canonical state the user reasonably expected to own.

**Requirement**  
A replacement Application **MUST** be able to interact with the canonical state that the user reasonably expected to own.

**Classification**  
Application replaceability; canonical state; reasonable user expectation.

---

## REM-13-030 — Experience-layer differentiation

**Source**  
Section 8 lists experience-layer assets through which an Application may own and differentiate its offering.

**Requirement**  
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

**Classification**  
Experience layer; differentiation; Application assets; permission.

---

## REM-13-031 — No experience-layer ownership of canonical assets

**Source**  
Section 8 prohibits claiming ownership over canonical user assets merely through the experience layer.

**Requirement**  
An Application **MUST NOT** claim ownership merely through its experience layer over:

1. the user's Relay Identity;
2. canonical Records;
3. stable Record URIs;
4. Relationships;
5. Credentials;
6. Permission Grants;
7. Repository history; or
8. source provenance.

**Classification**  
Experience layer; ownership boundary; canonical assets; prohibition.

---

## REM-13-032 — No universal Relay user interface

**Source**  
Section 9 states that Relay does not standardise one universal user interface.

**Requirement**  
Relay **MUST NOT** require one universal user interface.

**Classification**  
User interface; protocol scope; non-standardisation.

---

## REM-13-033 — Application interface freedom

**Source**  
Section 9 lists user-interface decisions that Applications remain free to make.

**Requirement**  
Applications **MAY** decide:

1. how Records are displayed;
2. which supported features are emphasised;
3. which feeds are generated;
4. which workflows are offered;
5. which communities are served; and
6. which design conventions are used.

**Classification**  
User interface; Application freedom; experience-layer permission.

---

## REM-13-034 — Interface freedom does not permit concealed ownership or portability

**Source**  
Section 9 states that interface freedom does not permit concealment of canonical ownership or portability.

**Requirement**  
Application interface freedom **MUST NOT** be used to conceal canonical ownership or portability.

**Classification**  
User interface; canonical ownership; portability; prohibition.

---

## REM-13-035 — Interface ownership and underlying Record boundary

**Source**  
Section 9 states the governing UI ownership rule.

**Requirement**  
An Application **MAY** own the interface through which a user experiences a Record, but **MUST NOT** own the underlying Record merely by providing that interface.

**Classification**  
User interface; Record ownership; governing principle; permission and prohibition.

---

## REM-13-036 — No concealed materially complete internal representation

**Source**  
Section 10 prohibits an undisclosed hidden representation from becoming materially more complete than the user's Relay representation.

**Requirement**  
A compliant Application **MUST NOT** intentionally make its hidden internal representation materially more complete than the user's Relay representation where doing so creates undisclosed dependency on the Application.

**Classification**  
Canonical Record; internal representation; undisclosed dependency; prohibition.

---

## REM-13-037 — External material state classification and disclosure

**Source**  
Section 10 requires classification and disclosure when material user-created state is stored outside Relay.

**Requirement**  
If an Application stores material user-created state outside Relay, it **MUST** classify and disclose that state.

**Classification**  
Application state; external storage; classification; disclosure.

---

## REM-13-038 — Material user-created state examples are non-normative

**Source**  
Section 10 lists examples of material user-created state.

**Requirement**  
**Non-normative Examples:** material user-created state may include advanced formatting, revisions, collaborative comments, annotations, embedded objects, project structure, publishing configuration, Relationship metadata, moderation decisions, automation rules or editing history.

**Classification**  
Non-normative; user-created state; illustrative feature data.

---

## REM-13-039 — Recommended state models

**Source**  
Section 10 recommends five models for Application-held state.

**Requirement**  
An Application **SHOULD** use one of the following models:

1. a canonical Relay Record stored directly as a Relay Record;
2. a portable extension Record stored through a documented namespaced Relay Schema;
3. derived Application state generated from canonical Records and capable of being rebuilt;
4. temporary local state that is intentionally short-lived and not reasonably expected to survive Application replacement; or
5. non-portable feature state that cannot currently be represented portably and is clearly disclosed to the user.

**Classification**  
Application state; canonical Record; portable extension; derived state; temporary state; non-portable state.

---

## REM-13-040 — No false canonical-history presentation

**Source**  
Section 10 prohibits silently presenting non-portable state as part of canonical Relay history.

**Requirement**  
An Application **MUST NOT** silently present non-portable state as though it belongs to the user's canonical Relay history.

**Classification**  
Non-portable state; canonical history; disclosure; prohibition.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 6–10; Section 11 and later concealed-substitute requirements are excluded.
- Possible profile names and material-state examples remain non-normative.
- No mandatory universal UI, profile registry, feature set, interface or proprietary implementation is selected.

## Numbering verification

- Previous endpoint: `REM-13-021`.
- Current range: `REM-13-022` through `REM-13-040`.
- Nineteen identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All seven replacement capabilities, twelve experience-layer assets, eight protected canonical assets, six interface freedoms and five state models remain represented.
- The profile-identification requirement remains separate from illustrative profile names.

## Normative-language verification

- Profile-specific compliance remains permitted and proportionate to the claimed profile.
- Replacement capability retains SHOULD strength for supported Schemas.
- Interface and proprietary-feature equivalence is not imposed on replacements.
- Application differentiation remains permitted without transferring ownership of canonical assets.
- State-model selection retains SHOULD strength while classification, disclosure and anti-concealment duties remain mandatory.

## Non-normative verification

- Possible profile labels and feature-state examples generate no selected profile taxonomy, implementation or storage model.

## Editorial verification

- “For supported Schemas” remains attached to replacement capabilities.
- “Reasonably expected to own” remains attached to replacement access.
- The concealed-representation prohibition retains intentionality, materiality and undisclosed-dependency qualifications.
- Temporary and non-portable state retain their survival and disclosure distinctions.
