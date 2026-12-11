# EA-05-13 — Application and Client Compliance Requirements Catalogue

## Part 18 — Data Minimisation, Onward Sharing and Moderation

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Client Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines data minimisation, onward sharing and moderation requirements for conforming Applications and Clients.

The authoritative design source remains `design-notes/13-application-and-client-compliance-model.md`.

---

# 2. Scope

This part covers Sections 86–90 and `REM-13-209–219`. Later requirements remain deferred to subsequent catalogue parts.

---

# 3. Requirements

---

## REL-CLI-196

### Title

Application data minimisation

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Applications **SHOULD** retrieve and retain only the data necessary for their function.

### Rationale

This requirement preserves data minimisation, bounded onward sharing and transparent moderation behaviour.

### Source

- REM-13-209
- `design-notes/13-application-and-client-compliance-model.md`, Sections 86–90

### Related Invariants

- CI-06
- CI-10
- CI-11

---

## REL-CLI-197

### Title

No unrelated private-collection synchronisation from broad access

**Level:** Operational

**Normative Keyword:** **SHOULD NOT**

### Statement

A Client **SHOULD NOT** synchronise unrelated private collections merely because broader access is available.

### Rationale

This requirement preserves data minimisation, bounded onward sharing and transparent moderation behaviour.

### Source

- REM-13-210
- `design-notes/13-application-and-client-compliance-model.md`, Sections 86–90

### Related Invariants

- CI-06
- CI-10
- CI-11

---

## REL-CLI-198

### Title

Onward-sharing disclosure

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

Applications **MUST** disclose onward sharing to:

1. processors;
2. analytics services;
3. model providers;
4. advertisers;
5. affiliates;
6. storage providers; and
7. human reviewers.

### Rationale

This requirement preserves data minimisation, bounded onward sharing and transparent moderation behaviour.

### Source

- REM-13-211
- `design-notes/13-application-and-client-compliance-model.md`, Sections 86–90

### Related Invariants

- CI-06
- CI-10
- CI-11

---

## REL-CLI-199

### Title

Responsibility for delegated processing scope

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

An Application **MUST** remain responsible for ensuring that delegated processing remains within the approved scope.

### Rationale

This requirement preserves data minimisation, bounded onward sharing and transparent moderation behaviour.

### Source

- REM-13-212
- `design-notes/13-application-and-client-compliance-model.md`, Sections 86–90

### Related Invariants

- CI-06
- CI-10
- CI-11

---

## REL-CLI-200

### Title

No cross-role use without valid authority

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A company operating both an Application and another Relay role **MUST NOT** use Application-authorised data for the other role without valid authority.

### Rationale

This requirement preserves data minimisation, bounded onward sharing and transparent moderation behaviour.

### Source

- REM-13-213
- `design-notes/13-application-and-client-compliance-model.md`, Sections 86–90

### Related Invariants

- CI-06
- CI-10
- CI-11

---

## REL-CLI-201

### Title

Application display choice

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

An Application **MAY** decide which Records it displays.

### Rationale

This requirement preserves data minimisation, bounded onward sharing and transparent moderation behaviour.

### Source

- REM-13-215
- `design-notes/13-application-and-client-compliance-model.md`, Sections 86–90

### Related Invariants

- CI-06
- CI-10
- CI-11

---

## REL-CLI-202

### Title

Permitted Application moderation actions

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

An Application **MAY**:

1. hide content;
2. apply labels;
3. rank content;
4. block identities;
5. restrict participation; and
6. enforce community standards.

### Rationale

This requirement preserves data minimisation, bounded onward sharing and transparent moderation behaviour.

### Source

- REM-13-216
- `design-notes/13-application-and-client-compliance-model.md`, Sections 86–90

### Related Invariants

- CI-06
- CI-10
- CI-11

---

## REL-CLI-203

### Title

Application moderation distinctions

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

An Application **MUST** distinguish Application moderation from:

1. canonical deletion;
2. Repository invalidity;
3. Identity termination; and
4. Provider suspension.

### Rationale

This requirement preserves data minimisation, bounded onward sharing and transparent moderation behaviour.

### Source

- REM-13-217
- `design-notes/13-application-and-client-compliance-model.md`, Sections 86–90

### Related Invariants

- CI-06
- CI-10
- CI-11

---

## REL-CLI-204

### Title

No false non-existence claim for hidden valid Record

**Level:** Conformance

**Normative Keyword:** **SHOULD NOT**

### Statement

If an Application hides a valid Record, it **SHOULD NOT** falsely state that the Record does not exist.

### Rationale

This requirement preserves data minimisation, bounded onward sharing and transparent moderation behaviour.

### Source

- REM-13-218
- `design-notes/13-application-and-client-compliance-model.md`, Sections 86–90

### Related Invariants

- CI-06
- CI-10
- CI-11

---

# 4. Non-Normative Material Accounting

- `REM-13-214`: Cross-role data-use examples are non-normative remains non-normative.
- `REM-13-219`: Accurate hidden-Record status is non-normative example remains non-normative.

No illustrative material in this part creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-13-209–219` appears in a Source field. Any non-normative item remains explicitly accounted for and does not receive a `REL-CLI` identifier.

---

# 6. Editorial QA

- Coverage: Sections 86–90; `REM-13-209–219`.
- Numbering: `REL-CLI-196–204`, continuous after `REL-CLI-195`.
- Normative entries: 9; non-normative entries: 2.
- Modal strength, conditions, exceptions and qualifications are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 18 preserves the source's normative boundaries without selecting unresolved wire formats, registries or governance policy.

This part is ready for founder review and later canonical assembly.
