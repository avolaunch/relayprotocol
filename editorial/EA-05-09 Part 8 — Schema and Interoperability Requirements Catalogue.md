# EA-05-09 — Schema and Interoperability Requirements Catalogue

## Part 8 — Registry Decentralisation, Publisher Continuity and Deprecation

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Schema and Interoperability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part prevents permanent Registry dependence, makes conflicts independently assessable, preserves Publisher identity and data after infrastructure or Publisher disappearance, and defines non-destructive Schema deprecation.

The authoritative design source remains `design-notes/09-schema-and-interoperability-model.md`.

---

# 2. Scope

This part covers Sections 36–40 and `REM-09-135–157`. Section 41 and later Schema-withdrawal requirements are deferred.

---

# 3. Requirements

---

## REL-SCH-095

### Title

Permanent Global Registry Dependency Avoidance

**Level:** Architectural

**Normative Keyword:** **SHOULD NOT**

### Statement

Relay **SHOULD NOT** require one permanent global Schema Registry.

### Rationale

No single Registry should become a permanent verification or availability gatekeeper.

### Source

- REM-09-135
- `design-notes/09-schema-and-interoperability-model.md`, Section 36

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-096

### Title

Registry-Independent Schema Verification

**Level:** Application

**Normative Keyword:** **SHOULD**

### Statement

Applications **SHOULD** be able to verify Schemas independently of the Schema Registry that delivered them.

### Rationale

Verification must remain portable across delivery sources.

### Source

- REM-09-137
- `design-notes/09-schema-and-interoperability-model.md`, Section 36

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-097

### Title

Schema Registry Disagreement

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Two Schema Registries **MAY** return different definitions for the same Schema Identifier.

### Rationale

The model explicitly permits observable disagreement rather than assuming one infallible directory.

### Source

- REM-09-138
- `design-notes/09-schema-and-interoperability-model.md`, Section 37

### Related Invariants

- CI-08

---

## REL-SCH-098

### Title

Schema Conflict Comparison Evidence

**Level:** Application

**Normative Keyword:** **SHOULD**

### Statement

When Schema Registries disagree, an Application **SHOULD** compare the Schema hash, Schema Publisher signature, revision, Namespace authority and publication history.

### Rationale

The five evidence categories support independent conflict assessment.

### Source

- REM-09-139
- `design-notes/09-schema-and-interoperability-model.md`, Section 37

### Related Invariants

- CI-08
- CI-10

---

## REL-SCH-099

### Title

Silent Conflicting Schema Acceptance Prohibition

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

A conflicting Schema definition **MUST NOT** be silently accepted.

### Rationale

A conflict must remain visible until safely resolved.

### Source

- REM-09-140
- `design-notes/09-schema-and-interoperability-model.md`, Section 37

### Related Invariants

- CI-08
- CI-10

---

## REL-SCH-100

### Title

Stable Schema Publisher Identity

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A Schema Publisher **SHOULD** have a stable identity.

### Rationale

Stable Publisher identity preserves attribution across operational change.

### Source

- REM-09-141
- `design-notes/09-schema-and-interoperability-model.md`, Section 38

### Related Invariants

- CI-02
- CI-08

---

## REL-SCH-101

### Title

Signed Schema Releases

**Level:** Verification

**Normative Keyword:** **SHOULD**

### Statement

The Schema Publisher identity **SHOULD** sign Schema releases.

### Rationale

Publisher signatures bind releases to attributable authority.

### Source

- REM-09-143
- `design-notes/09-schema-and-interoperability-model.md`, Section 38

### Related Invariants

- CI-08
- CI-10

---

## REL-SCH-102

### Title

Publisher Identity Infrastructure Independence

**Level:** Architectural

**Normative Keyword:** **SHOULD NOT**

### Statement

Changing infrastructure **SHOULD NOT** change the Schema Publisher identity.

### Rationale

Publisher continuity must not depend on current hosting infrastructure.

### Source

- REM-09-144
- `design-notes/09-schema-and-interoperability-model.md`, Section 38

### Related Invariants

- CI-01
- CI-03
- CI-08

---

## REL-SCH-103

### Title

Publisher Disappearance Continuity

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

If a Schema Publisher disappears, existing Schemas **MUST** remain valid, historical Schema copies **MUST** remain usable and Records using those Schemas **MUST** continue to be preserved.

### Rationale

Publisher disappearance cannot retroactively erase meaning, usability or portability.

### Source

- REM-09-145
- REM-09-146
- REM-09-147
- `design-notes/09-schema-and-interoperability-model.md`, Section 39

### Related Invariants

- CI-09
- CI-10
- CI-12

---

## REL-SCH-104

### Title

Post-Disappearance Schema Fork

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

If a Schema Publisher disappears, another party **MAY** fork or adopt the Schema under a new controlled Namespace.

### Rationale

A new controlled Namespace permits continued evolution without impersonating the original Publisher.

### Source

- REM-09-148
- `design-notes/09-schema-and-interoperability-model.md`, Section 39

### Related Invariants

- CI-12
- AI-09

---

## REL-SCH-105

### Title

Disappeared Publisher Namespace Non-Reassignment

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A disappeared Schema Publisher's original Namespace **MUST NOT** be silently reassigned.

### Rationale

Silent reassignment would rewrite authorship and historical authority.

### Source

- REM-09-149
- `design-notes/09-schema-and-interoperability-model.md`, Section 39

### Related Invariants

- CI-08
- CI-12
- AI-09

---

## REL-SCH-106

### Title

Vanished Application Data Readability

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A vanished Application **MUST NOT** make user data unreadable by design.

### Rationale

Application disappearance must not create deliberate format lock-in.

### Source

- REM-09-150
- `design-notes/09-schema-and-interoperability-model.md`, Section 39

### Related Invariants

- CI-04
- CI-09

---

## REL-SCH-107

### Title

Schema Deprecation Permission

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A Schema Publisher **MAY** mark a Schema as deprecated.

### Rationale

Deprecation is a lifecycle signal, not deletion.

### Source

- REM-09-151
- `design-notes/09-schema-and-interoperability-model.md`, Section 40

### Related Invariants

- CI-10
- AI-09

---

## REL-SCH-108

### Title

Deprecated Schema Replacement Preference

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

After Schema deprecation, new Records **SHOULD** preferably use a replacement Schema.

### Rationale

New creation should normally move to the replacement while preserving old data.

### Source

- REM-09-152
- `design-notes/09-schema-and-interoperability-model.md`, Section 40

### Related Invariants

- CI-10
- AI-09

---

## REL-SCH-109

### Title

Deprecation Existing Record Validity

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Schema deprecation **MUST NOT** invalidate existing Records.

### Rationale

Deprecation cannot retroactively invalidate accepted Records.

### Source

- REM-09-153
- `design-notes/09-schema-and-interoperability-model.md`, Section 40

### Related Invariants

- CI-09
- CI-10
- AI-09

---

## REL-SCH-110

### Title

Deprecated Schema Record Preservation

**Level:** Provider

**Normative Keyword:** **MUST**

### Statement

Providers **MUST** continue preserving Records using a deprecated Schema.

### Rationale

Provider preservation continues despite lifecycle status.

### Source

- REM-09-154
- `design-notes/09-schema-and-interoperability-model.md`, Section 40

### Related Invariants

- CI-03
- CI-09

---

## REL-SCH-111

### Title

Schema Deprecation Warning

**Level:** Application

**Normative Keyword:** **MAY**

### Statement

Applications **MAY** warn users that a Schema is deprecated.

### Rationale

Applications may communicate deprecation without changing protocol validity.

### Source

- REM-09-155
- `design-notes/09-schema-and-interoperability-model.md`, Section 40

### Related Invariants

- CI-11

---

## REL-SCH-112

### Title

Deprecation Migration Guidance

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A Schema Publisher **SHOULD** provide migration guidance for a deprecated Schema.

### Rationale

Migration guidance supports compatible transition.

### Source

- REM-09-156
- `design-notes/09-schema-and-interoperability-model.md`, Section 40

### Related Invariants

- CI-10
- AI-09

---

## REL-SCH-113

### Title

Deprecation Automatic Mutation Prohibition

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Schema deprecation **MUST NOT** automatically delete or rewrite Records.

### Rationale

Deprecation alone is not authority to mutate user Records.

### Source

- REM-09-157
- `design-notes/09-schema-and-interoperability-model.md`, Section 40

### Related Invariants

- CI-09
- CI-10

---

# 4. Non-Normative Material Accounting

- `REM-09-136`: reference Registries, mirrors, Publisher hosting, content addressing, signed indexes and bundled copies remain Registry-topology options.
- `REM-09-142`: Relay Identity, domain authority, organisation identity and standards body remain Publisher-identity options.

No Registry topology, Publisher-identity form or conflict-resolution algorithm is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-09-135–157` appears in a Source field. `REL-SCH-103` consolidates the three mandatory Publisher-disappearance continuity effects without weakening any of them. The two design-option entries remain explicitly non-normative.

---

# 6. Editorial QA

- Coverage: Sections 36–40; `REM-09-135–157`.
- Numbering: `REL-SCH-095–113`, continuous after `REL-SCH-094`.
- Permanent global Registry dependence remains discouraged.
- All five Registry-conflict evidence inputs remain explicit.
- Conflicting definitions cannot be silently accepted.
- Publisher identity remains stable across infrastructure change.
- Publisher disappearance preserves validity, usability and Records.
- Forking requires a new controlled Namespace.
- Original Namespaces cannot be silently reassigned.
- Deprecation remains permitted but cannot invalidate, delete or rewrite existing Records.
- Provider preservation and Publisher migration guidance retain their source strength.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 8 preserves decentralised verification and non-destructive evolution without silently resolving Registry topology or Publisher-identity design choices.

This part is ready for founder review and later assembly into the eventual `EA-05-09 — Schema and Interoperability Requirements Catalogue v1.0`.
