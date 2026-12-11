# REM-14 Part 1 — Conformance Testing Requirement Extraction Matrix (Sections 1–5)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 1–5 of `design-notes/14-conformance-testing-model.md`.

The authoritative design source remains the sole normative source. This part begins the REM-14 sequence.

---

## Extraction scope

This part covers conformance-testing definition and scope, claim meaning, conformance boundaries, claim structure and profile-based testing.

Requirement identifiers begin at `REM-14-001`.

---

## REM-14-001 — Relay Conformance Testing definition

**Source**  
Section 1 defines Relay Conformance Testing.

**Requirement**  
Relay Conformance Testing **MUST** be treated as the process of verifying that an implementation behaves according to the observable requirements of the Relay Protocol.

**Classification**  
Conformance testing; definition; observable requirements; implementation behaviour.

---

## REM-14-002 — Conformance-testing role scope

**Source**  
Section 1 lists roles to which conformance testing applies.

**Requirement**  
Conformance testing **MUST** apply, where relevant, to:

1. Relay Providers;
2. Repository Services;
3. Authorisation Services;
4. Applications and Clients;
5. Resolvers;
6. Migration Services;
7. Backup Providers;
8. Mirrors;
9. Independent Verifiers;
10. Schema Registries; and
11. Event Services.

**Classification**  
Conformance testing; role scope; services; implementations.

---

## REM-14-003 — Profile-specific conformance boundary

**Source**  
Section 1 states the coordinates to which a successful conformance result is limited.

**Requirement**  
An implementation **MUST** be treated as conformant only to the specific Relay version, role, compliance profile, capability set and test-suite version that it has successfully completed.

**Classification**  
Conformance scope; Relay version; role; profile; capability set; test-suite version.

---

## REM-14-004 — No whole-system implication from one profile

**Source**  
Section 1 states that passing one profile does not establish compliance for every part of a system.

**Requirement**  
A service that passes one profile **MUST NOT** imply that every part of its system is Relay-compliant.

**Classification**  
Conformance claim; profile scope; whole-system overclaim; prohibition.

---

## REM-14-005 — Interoperable behaviour over branding

**Source**  
Section 1 states the central conformance rule.

**Requirement**  
Relay compatibility **MUST** be demonstrated through interoperable behaviour and **MUST NOT** be established merely through branding.

**Classification**  
Core conformance principle; interoperable behaviour; branding; compatibility claim.

---

## REM-14-006 — Technically meaningful compatibility claims

**Source**  
Section 2 states the purpose of the Conformance Testing Model.

**Requirement**  
The Conformance Testing Model **MUST** make claims such as “Relay-compatible” technically meaningful.

**Classification**  
Conformance purpose; compatibility claim; technical meaning.

---

## REM-14-007 — Unsupported-support failure modes are non-normative

**Source**  
Section 2 illustrates behaviours that an operator might retain while claiming Relay support without conformance testing.

**Requirement**  
**Non-normative Examples:** without conformance testing, an operator could claim Relay support while changing identifiers during migration, stripping unknown fields, supporting export but not operational portability, accepting invalid Commits, failing to enforce revocation, supporting only its own Applications, serving unverifiable resolution results or recreating lock-in through undocumented extensions.

**Classification**  
Non-normative; failure modes; false support claim; illustrative behaviour.

---

## REM-14-008 — Independent interoperability determination

**Source**  
Section 2 states what conformance testing must establish.

**Requirement**  
Conformance testing **MUST** establish whether independent implementations can interact without relying on private agreements or shared internal systems.

**Classification**  
Conformance testing; interoperability; implementation independence; private agreements; shared systems.

---

## REM-14-009 — Conformance meaning

**Source**  
Section 3 defines conformance under a declared profile.

**Requirement**  
Conformance **MUST** be treated as an implementation satisfying the requirements of a declared profile under defined test conditions.

**Classification**  
Conformance; definition; declared profile; test conditions.

---

## REM-14-010 — Conformance does not imply broader qualities

**Source**  
Section 3 lists qualities that protocol conformance does not necessarily establish.

**Requirement**  
Protocol conformance **MUST NOT**, by itself, imply that an implementation is:

1. secure against every attack;
2. legally compliant in every jurisdiction;
3. highly available;
4. well designed;
5. trustworthy;
6. financially stable;
7. free of defects; or
8. suitable for every user.

**Classification**  
Conformance boundary; security; legal compliance; availability; trust; suitability; prohibition.

---

## REM-14-011 — Specified protocol behaviour

**Source**  
Section 3 states the narrower result established by conformance.

**Requirement**  
Conformance **MUST** establish that the implementation follows specified protocol behaviour.

**Classification**  
Conformance result; protocol behaviour; implementation.

---

## REM-14-012 — Conformance-claim fields

**Source**  
Section 4 lists information that every conformance claim should identify.

**Requirement**  
Every conformance claim **SHOULD** identify:

1. Relay version;
2. role;
3. profile;
4. test-suite version;
5. validation level;
6. date tested; and
7. known limitations.

**Classification**  
Conformance claim; claim fields; version; role; profile; validation; limitations.

---

## REM-14-013 — Conformance-claim example is non-normative

**Source**  
Section 4 provides an illustrative structured conformance claim.

**Requirement**  
**Non-normative Example:** a conformance claim may identify Relay Protocol v0.1, the Repository Provider role, the Repository Core profile, Test Suite 0.1.4, independently verified validation, a test date and a limitation that private encrypted Records are unsupported.

**Classification**  
Non-normative; conformance claim; illustrative values; limitations.

---

## REM-14-014 — Unqualified full-compliance claim

**Source**  
Section 4 qualifies use of the unqualified statement “Fully Relay compliant”.

**Requirement**  
The unqualified statement “Fully Relay compliant” **SHOULD NOT** be used unless a governance-approved full profile exists and has been passed.

**Classification**  
Conformance claim; full compliance; governance-approved profile; qualification.

---

## REM-14-015 — Profile-based conformance

**Source**  
Section 5 states that Relay conformance is profile-based.

**Requirement**  
Relay conformance **MUST** be profile-based.

**Classification**  
Conformance profile; profile-based testing; mandatory structure.

---

## REM-14-016 — Profile contents

**Source**  
Section 5 lists the elements defined by each profile.

**Requirement**  
Each conformance profile **MUST** define:

1. required capabilities;
2. optional capabilities;
3. prohibited behaviour;
4. test scenarios;
5. pass criteria; and
6. evidence requirements.

**Classification**  
Conformance profile; capabilities; prohibited behaviour; scenarios; pass criteria; evidence.

---

## REM-14-017 — Multiple profile conformance

**Source**  
Section 5 permits an implementation to pass several profiles.

**Requirement**  
An implementation **MAY** pass several conformance profiles.

**Classification**  
Conformance profile; multiple profiles; implementation; permission.

---

# Consolidation and de-duplication record

No duplicate requirement was merged in this part.

The central behaviour-over-branding rule remains distinct from profile-scoped claims, and the protocol-behaviour result remains distinct from qualities that conformance does not imply.

---

# Non-normative material accounting

The Section 2 false-support behaviours and the Section 4 claim example remain explicitly non-normative. Their actors, versions, roles, profile names, suite versions, dates and limitations do not create independent requirements.

---

# Open-question and provisional accounting

Sections 1–5 contain no explicit open design question and no explicit provisional Relay v0.1 marker.

No governance-approved full profile is selected. `REM-14-014` preserves the source's conditional reference without implying that such a profile already exists.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 1–5; Section 6 and later profile categories are excluded.
- Definition, role scope, claim boundaries, profile structure and multiple-profile permission remain represented.

## Numbering verification

- Identifiers begin at `REM-14-001`.
- Identifiers end at `REM-14-017`.
- The sequence is continuous and unique.

## Traceability verification

- Every requirement names its source section.
- All five source sections are represented.
- The design note remains the authoritative source.

## Normative-language verification

- “must” is preserved as **MUST**.
- “should” and “should not” are preserved as **SHOULD** and **SHOULD NOT**.
- “may” is preserved as **MAY**.
- Definitions and exclusive conformance boundaries are expressed without weakening.
- No illustrative value is promoted into a requirement.

## Non-normative verification

- Two illustrative entries remain explicitly non-normative.
- The example claim's literal values remain illustrative.

## Editorial verification

- Successful conformance remains limited to the tested version, role, profile, capability set and suite version.
- One passed profile creates no whole-system compliance implication.
- Conformance remains narrower than security, legal compliance, availability, trustworthiness or suitability.
- A full-compliance claim remains conditional on a governance-approved full profile existing and being passed.
