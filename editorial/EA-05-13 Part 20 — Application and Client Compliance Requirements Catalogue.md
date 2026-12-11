# EA-05-13 — Application and Client Compliance Requirements Catalogue

## Part 20 — Minimum Compliance and Conformance Tests

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Client Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines minimum compliance and conformance tests requirements for conforming Applications and Clients.

The authoritative design source remains `design-notes/13-application-and-client-compliance-model.md`.

---

# 2. Scope

This part covers Sections 96–100 and `REM-13-231–237`. Later requirements remain deferred to subsequent catalogue parts.

---

# 3. Requirements

---

## REL-CLI-215

### Title

Minimum Relay-compatible Application compliance

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A Relay-compatible Application **MUST**:

1. publish a valid Application Manifest;
2. request explicit limited Permissions;
3. use stable Relay identifiers;
4. distinguish local from canonical state;
5. preserve unknown valid extensions;
6. handle revocation;
7. avoid hidden canonical substitutes;
8. disclose non-portable features;
9. follow migration and resolution updates;
10. process Events safely;
11. preserve provenance;
12. protect credentials; and
13. accurately state its support level.

### Rationale

This requirement defines minimum verifiable compliance without weakening constitutional application obligations.

### Source

- REM-13-231
- `design-notes/13-application-and-client-compliance-model.md`, Sections 96–100

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-CLI-216

### Title

Application conformance-test scope

**Level:** Conformance

**Normative Keyword:** **MAY**

### Statement

The conformance suite **MAY** test:

1. partial Permission Grant behaviour;
2. revoked-Grant enforcement;
3. Record URI preservation;
4. unknown-field round trip;
5. unsupported-Schema preservation;
6. stale-update conflict handling;
7. local-versus-canonical status;
8. duplicate Event handling;
9. Event-gap recovery;
10. Provider-migration reconnection;
11. AI-purpose separation;
12. background-authority enforcement;
13. Application replacement; and
14. shutdown continuity.

### Rationale

This requirement defines minimum verifiable compliance without weakening constitutional application obligations.

### Source

- REM-13-232
- `design-notes/13-application-and-client-compliance-model.md`, Sections 96–100

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-CLI-217

### Title

Canonical Record Rule demonstration

**Level:** Conformance

**Normative Keyword:** **MAY**

### Statement

A test Application **MAY** be required to demonstrate that:

1. material user-created state is written to canonical Relay Records;
2. portable extension Records are documented;
3. derived state can be rebuilt;
4. local-only state is classified; and
5. non-portable state is disclosed.

### Rationale

This requirement defines minimum verifiable compliance without weakening constitutional application obligations.

### Source

- REM-13-233
- `design-notes/13-application-and-client-compliance-model.md`, Sections 96–100

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-CLI-218

### Title

Internal-feature and exported-representation comparison

**Level:** Conformance

**Normative Keyword:** **MAY**

### Statement

A Canonical Record Rule test **MAY** compare the Application's internal user-facing features with the exported Relay representation.

### Rationale

This requirement defines minimum verifiable compliance without weakening constitutional application obligations.

### Source

- REM-13-234
- `design-notes/13-application-and-client-compliance-model.md`, Sections 96–100

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-CLI-219

### Title

Editing-Application round-trip test

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

A compliant Editing Application **SHOULD**:

1. read a Record containing known and unknown extensions;
2. edit a supported field;
3. submit the update;
4. preserve unsupported valid data;
5. retain the Record URI;
6. retain provenance; and
7. produce a valid canonical update.

### Rationale

This requirement defines minimum verifiable compliance without weakening constitutional application obligations.

### Source

- REM-13-235
- `design-notes/13-application-and-client-compliance-model.md`, Sections 96–100

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-CLI-220

### Title

Replaced Application not required for continuation

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

The original Application **MUST NOT** be required for a replacement Application to continue supported canonical Record and Relationship activity.

### Rationale

This requirement defines minimum verifiable compliance without weakening constitutional application obligations.

### Source

- REM-13-237
- `design-notes/13-application-and-client-compliance-model.md`, Sections 96–100

### Related Invariants

- CI-04
- CI-08
- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-13-236`: Replacement-test actors and sequence are non-normative remains non-normative.

No illustrative material in this part creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-13-231–237` appears in a Source field. Any non-normative item remains explicitly accounted for and does not receive a `REL-CLI` identifier.

---

# 6. Editorial QA

- Coverage: Sections 96–100; `REM-13-231–237`.
- Numbering: `REL-CLI-215–220`, continuous after `REL-CLI-214`.
- Normative entries: 6; non-normative entries: 1.
- Modal strength, conditions, exceptions and qualifications are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 20 preserves the source's normative boundaries without selecting unresolved wire formats, registries or governance policy.

This part is ready for founder review and later canonical assembly.
