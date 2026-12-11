# EA-05-14 — Conformance Testing Requirements Catalogue

## Part 1 — Conformance Foundations, Claims and Profiles

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Conformance Testing  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines conformance foundations, claims and profiles requirements.

The authoritative design source remains `design-notes/14-conformance-testing-model.md`.

---

# 2. Scope

This part covers Sections 1–5 and `REM-14-001–017`.

---

# 3. Requirements

---

## REL-TST-001

### Title

Relay Conformance Testing definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Relay Conformance Testing **MUST** be treated as the process of verifying that an implementation behaves according to the observable requirements of the Relay Protocol.

### Rationale

This requirement preserves profile-scoped, behaviour-based and independently meaningful conformance claims.

### Source

- REM-14-001
- `design-notes/14-conformance-testing-model.md`, Sections 1–5

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-002

### Title

Conformance-testing role scope

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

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

### Rationale

This requirement preserves profile-scoped, behaviour-based and independently meaningful conformance claims.

### Source

- REM-14-002
- `design-notes/14-conformance-testing-model.md`, Sections 1–5

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-003

### Title

Profile-specific conformance boundary

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

An implementation **MUST** be treated as conformant only to the specific Relay version, role, compliance profile, capability set and test-suite version that it has successfully completed.

### Rationale

This requirement preserves profile-scoped, behaviour-based and independently meaningful conformance claims.

### Source

- REM-14-003
- `design-notes/14-conformance-testing-model.md`, Sections 1–5

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-004

### Title

No whole-system implication from one profile

**Level:** Conformance

**Normative Keyword:** **MUST NOT**

### Statement

A service that passes one profile **MUST NOT** imply that every part of its system is Relay-compliant.

### Rationale

This requirement preserves profile-scoped, behaviour-based and independently meaningful conformance claims.

### Source

- REM-14-004
- `design-notes/14-conformance-testing-model.md`, Sections 1–5

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-005

### Title

Interoperable behaviour over branding

**Level:** Constitutional

**Normative Keyword:** **MUST** / **MUST NOT**

### Statement

Relay compatibility **MUST** be demonstrated through interoperable behaviour and **MUST NOT** be established merely through branding.

### Rationale

This requirement preserves profile-scoped, behaviour-based and independently meaningful conformance claims.

### Source

- REM-14-005
- `design-notes/14-conformance-testing-model.md`, Sections 1–5

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-006

### Title

Technically meaningful compatibility claims

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Conformance Testing Model **MUST** make claims such as “Relay-compatible” technically meaningful.

### Rationale

This requirement preserves profile-scoped, behaviour-based and independently meaningful conformance claims.

### Source

- REM-14-006
- `design-notes/14-conformance-testing-model.md`, Sections 1–5

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-007

### Title

Independent interoperability determination

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

Conformance testing **MUST** establish whether independent implementations can interact without relying on private agreements or shared internal systems.

### Rationale

This requirement preserves profile-scoped, behaviour-based and independently meaningful conformance claims.

### Source

- REM-14-008
- `design-notes/14-conformance-testing-model.md`, Sections 1–5

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-008

### Title

Conformance meaning

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Conformance **MUST** be treated as an implementation satisfying the requirements of a declared profile under defined test conditions.

### Rationale

This requirement preserves profile-scoped, behaviour-based and independently meaningful conformance claims.

### Source

- REM-14-009
- `design-notes/14-conformance-testing-model.md`, Sections 1–5

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-009

### Title

Conformance does not imply broader qualities

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Protocol conformance **MUST NOT**, by itself, imply that an implementation is:

1. secure against every attack;
2. legally compliant in every jurisdiction;
3. highly available;
4. well designed;
5. trustworthy;
6. financially stable;
7. free of defects; or
8. suitable for every user.

### Rationale

This requirement preserves profile-scoped, behaviour-based and independently meaningful conformance claims.

### Source

- REM-14-010
- `design-notes/14-conformance-testing-model.md`, Sections 1–5

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-010

### Title

Specified protocol behaviour

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

Conformance **MUST** establish that the implementation follows specified protocol behaviour.

### Rationale

This requirement preserves profile-scoped, behaviour-based and independently meaningful conformance claims.

### Source

- REM-14-011
- `design-notes/14-conformance-testing-model.md`, Sections 1–5

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-011

### Title

Conformance-claim fields

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

Every conformance claim **SHOULD** identify:

1. Relay version;
2. role;
3. profile;
4. test-suite version;
5. validation level;
6. date tested; and
7. known limitations.

### Rationale

This requirement preserves profile-scoped, behaviour-based and independently meaningful conformance claims.

### Source

- REM-14-012
- `design-notes/14-conformance-testing-model.md`, Sections 1–5

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-012

### Title

Unqualified full-compliance claim

**Level:** Conformance

**Normative Keyword:** **SHOULD NOT**

### Statement

The unqualified statement “Fully Relay compliant” **SHOULD NOT** be used unless a governance-approved full profile exists and has been passed.

### Rationale

This requirement preserves profile-scoped, behaviour-based and independently meaningful conformance claims.

### Source

- REM-14-014
- `design-notes/14-conformance-testing-model.md`, Sections 1–5

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-013

### Title

Profile-based conformance

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Relay conformance **MUST** be profile-based.

### Rationale

This requirement preserves profile-scoped, behaviour-based and independently meaningful conformance claims.

### Source

- REM-14-015
- `design-notes/14-conformance-testing-model.md`, Sections 1–5

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-014

### Title

Profile contents

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Each conformance profile **MUST** define:

1. required capabilities;
2. optional capabilities;
3. prohibited behaviour;
4. test scenarios;
5. pass criteria; and
6. evidence requirements.

### Rationale

This requirement preserves profile-scoped, behaviour-based and independently meaningful conformance claims.

### Source

- REM-14-016
- `design-notes/14-conformance-testing-model.md`, Sections 1–5

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-015

### Title

Multiple profile conformance

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

An implementation **MAY** pass several conformance profiles.

### Rationale

This requirement preserves profile-scoped, behaviour-based and independently meaningful conformance claims.

### Source

- REM-14-017
- `design-notes/14-conformance-testing-model.md`, Sections 1–5

### Related Invariants

- CI-08
- CI-11
- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-14-007`: Unsupported-support failure modes are non-normative remains non-normative.
- `REM-14-013`: Conformance-claim example is non-normative remains non-normative.

No illustrative value, actor or scenario creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-14-001–017` appears in a Source field. Non-normative items remain explicitly accounted for and receive no `REL-TST` identifier.

---

# 6. Editorial QA

- Coverage: Sections 1–5; `REM-14-001–017`.
- Numbering: `REL-TST-001–015`.
- Normative entries: 15; non-normative entries: 2.
- Modal strength, conditions, exceptions and qualifications are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 1 preserves the source's conformance and evidence boundaries without selecting unresolved governance or implementation policy.

This part is ready for founder review and later canonical assembly.
