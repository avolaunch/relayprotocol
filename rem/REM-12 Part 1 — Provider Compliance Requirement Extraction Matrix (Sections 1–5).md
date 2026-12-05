# REM-12 Part 1 — Provider Compliance Requirement Extraction Matrix (Sections 1–5)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 1–5 of `design-notes/12-provider-compliance-model.md`.

The authoritative design source remains the sole normative source. This part begins the REM-12 sequence.

---

## Extraction scope

This part covers Relay-compatible Provider definition, compliance purpose and scope, Full Relay Provider obligations and compliance levels.

Requirement identifiers begin at `REM-12-001`.

---

## REM-12-001 — Relay-compatible Provider definition

**Source**  
Section 1 defines a Relay-compatible Provider.

**Requirement**  
A Relay-compatible Provider **MUST** be treated as a service operator that hosts or operates one or more Relay services while preserving the Controller's ability to replace that Provider without losing identity, Repository or Relationship continuity.

**Classification**  
Relay-compatible Provider; definition; replaceability and continuity.

---

## REM-12-002 — Nominal indicators do not establish compliance

**Source**  
Section 1 lists indicators that do not by themselves establish Provider compliance.

**Requirement**  
Provider compliance **MUST NOT** be established merely by:

1. offering data export;
2. using Relay terminology;
3. publishing an API;
4. allowing third-party Applications;
5. claiming that users own their data; or
6. releasing some source code.

**Classification**  
Provider compliance; nominal indicators; prohibition.

---

## REM-12-003 — Behavioural compliance condition

**Source**  
Section 1 states that a Provider is Relay-compatible only when its behaviour satisfies the model.

**Requirement**  
A Provider **MUST** be described as Relay-compatible only when its technical and operational behaviour satisfies the Provider Compliance Model.

**Classification**  
Provider compliance; technical behaviour; operational behaviour.

---

## REM-12-004 — Provider usefulness and replaceability principle

**Source**  
Section 1 states the central Provider requirement.

**Requirement**  
A Relay Provider **MUST** be useful while remaining replaceable.

**Classification**  
Core Provider principle; usefulness; replaceability.

---

## REM-12-005 — Provider Compliance Model purpose

**Source**  
Section 2 defines what the Provider Compliance Model establishes.

**Requirement**  
The Provider Compliance Model **MUST** define the minimum obligations a service must satisfy before describing itself as Relay-compatible, Relay-compliant, a Relay Provider, a compatible Relay host or a portable Relay service.

**Classification**  
Compliance Model; minimum obligations; compatibility claims.

---

## REM-12-006 — Nominal-portability failure modes

**Source**  
Section 2 lists failures the compliance obligations are intended to prevent.

**Requirement**  
Provider compliance obligations **MUST** prevent nominal portability in which a Provider:

1. offers files but not operational migration;
2. retains exclusive identity authority;
3. uses proprietary identifiers;
4. strips unsupported Records;
5. blocks competing Applications;
6. prevents independent verification; or
7. continues controlling the identity after departure.

**Classification**  
Provider compliance; nominal portability; prohibited outcomes.

---

## REM-12-007 — Observable compliance evidence

**Source**  
Section 2 states that compliance must be demonstrated through observable behaviour rather than only policy.

**Requirement**  
Provider compliance **MUST** be demonstrated through observable behaviour and **MUST NOT** be established only through policy statements.

**Classification**  
Provider compliance; evidence; observable behaviour.

---

## REM-12-008 — Role-specific compliance profiles

**Source**  
Section 3 states that Provider compliance may apply to one or more service roles.

**Requirement**  
Provider compliance **MAY** apply to one or more declared service roles.

**Classification**  
Compliance scope; service roles; permission.

---

## REM-12-009 — Compliance-profile examples are non-normative

**Source**  
Section 3 lists possible Provider compliance profiles.

**Requirement**  
**Non-normative Design Options:** Provider profiles may include Identity Provider, Repository Provider, Authorisation Provider, Event Provider, Blob Provider, Migration Provider, Recovery Provider or Full Relay Provider.

**Classification**  
Non-normative; compliance profiles; illustrative options.

---

## REM-12-010 — Implemented-profile declaration

**Source**  
Section 3 states that a Provider must declare which profiles it implements.

**Requirement**  
A Provider **MUST** declare which compliance profiles it implements.

**Classification**  
Provider profile; declaration; mandatory scope.

---

## REM-12-011 — No cross-profile compliance claim

**Source**  
Section 3 states that a service compliant only as a Blob Provider must not claim Repository or identity-hosting compliance.

**Requirement**  
A service compliant only as a Blob Provider **MUST NOT** claim compliance with Repository or identity-hosting requirements.

**Classification**  
Compliance profile; scope limitation; prohibition.

---

## REM-12-012 — Full Relay Provider definition

**Source**  
Section 4 defines a Full Relay Provider.

**Requirement**  
A Full Relay Provider **MUST** be treated as a Provider that operates the minimum bundled service set required for the first reference implementation.

**Classification**  
Full Relay Provider; definition; bundled service set.

---

## REM-12-013 — Full Relay Provider bundled services

**Source**  
Section 4 lists services included in the Full Relay Provider bundle.

**Requirement**  
A Full Relay Provider **MUST** include:

1. Identity Document hosting;
2. Repository Service;
3. Authorisation Service;
4. Event Service;
5. Blob Service;
6. export;
7. migration; and
8. recovery support.

**Classification**  
Full Relay Provider; required services; first reference implementation.

---

## REM-12-014 — Full Provider subcontractor permission

**Source**  
Section 4 states that a Full Relay Provider may use subcontractors.

**Requirement**  
A Full Relay Provider **MAY** use subcontractors.

**Classification**  
Full Relay Provider; subcontractors; permission.

---

## REM-12-015 — Full Provider retained compliance responsibility

**Source**  
Section 4 states that the Full Relay Provider remains responsible across its declared service.

**Requirement**  
A Full Relay Provider **MUST** remain responsible for compliance across its declared service when it uses subcontractors.

**Classification**  
Full Relay Provider; subcontractors; retained responsibility.

---

## REM-12-016 — Recognised compliance levels

**Source**  
Section 5 states that Relay v0.1 may recognise four compliance levels.

**Requirement**  
Relay v0.1 **MAY** recognise Self-declared, Test-validated, Independently verified and Certified compliance levels.

**Classification**  
Compliance levels; v0.1; permission.

---

## REM-12-017 — Self-declared compliance definition

**Source**  
Section 5 defines Self-declared compliance.

**Requirement**  
Self-declared compliance **MUST** mean that the Provider states it follows the specification but has not completed independent testing.

**Classification**  
Compliance level; Self-declared; definition.

---

## REM-12-018 — Test-validated compliance definition

**Source**  
Section 5 defines Test-validated compliance.

**Requirement**  
Test-validated compliance **MUST** mean that the Provider has passed the relevant automated conformance suite.

**Classification**  
Compliance level; Test-validated; definition.

---

## REM-12-019 — Independently verified compliance definition

**Source**  
Section 5 defines Independently verified compliance.

**Requirement**  
Independently verified compliance **MUST** mean that an approved independent party has tested the Provider's implementation.

**Classification**  
Compliance level; Independently verified; definition.

---

## REM-12-020 — Certified compliance definition

**Source**  
Section 5 defines Certified compliance.

**Requirement**  
Certified compliance **MUST** mean that the Provider has passed technical, operational and portability requirements defined by Relay governance.

**Classification**  
Compliance level; Certified; definition.

---

## REM-12-021 — Compliance-level non-interchangeability

**Source**  
Section 5 states that compliance-level labels must not be represented as interchangeable.

**Requirement**  
Compliance-level labels **MUST NOT** be represented as interchangeable.

**Classification**  
Compliance levels; label accuracy; prohibition.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 1–5; Section 6 and later Provider Manifest requirements are excluded.
- Possible compliance-profile names remain non-normative design options.
- No certification body, test suite, profile registry or governance mechanism is selected.

## Numbering verification

- Current range: `REM-12-001` through `REM-12-021`.
- Twenty-one identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All nominal-compliance indicators, portability failures, bundled services and compliance levels remain represented.
- Subcontractor permission and retained Provider responsibility remain separate requirements.

## Normative-language verification

- Compliance depends on observable technical and operational behaviour.
- Provider usefulness remains inseparable from replaceability.
- Compliance claims remain limited to declared profiles.
- A Full Relay Provider retains responsibility when using subcontractors.
- Four compliance levels remain distinct and non-interchangeable.

## Non-normative verification

- Possible profile names generate no final mandatory profile taxonomy beyond the Full Relay Provider definition.

## Editorial verification

- Identity, Repository and Relationship continuity remain explicit.
- First-reference scope remains attached to the bundled service requirement.
- No policy statement alone establishes compliance.
