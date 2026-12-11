# EA-05-14 — Conformance Testing Requirements Catalogue

## Part 8 — Resolution, Permission and Revocation Tests

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Conformance Testing  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines resolution, permission and revocation tests requirements.

The authoritative design source remains `design-notes/14-conformance-testing-model.md`.

---

# 2. Scope

This part covers Sections 36–40 and `REM-14-074–079`.

---

# 3. Requirements

---

## REL-TST-070

### Title

Resolution Commit outcomes

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

After a Controller issues a valid Resolution Commit, the implementation **MUST** designate the resolved canonical branch, preserve fork evidence, reject further use of the invalid branch and resume canonical Commits from the resolved state.

### Rationale

This requirement preserves resolved canonical history, minimised authority, unauthorised-action isolation and effective revocation.

### Source

- REM-14-074
- `design-notes/14-conformance-testing-model.md`, Sections 36–40

### Related Invariants

- CI-06
- CI-07
- CI-10

---

## REL-TST-071

### Title

Approved-capability minimisation

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

When a user approves only a subset of requested scopes, the issued Permission Grant and access token **MUST** include only the approved capabilities.

### Rationale

This requirement preserves resolved canonical history, minimised authority, unauthorised-action isolation and effective revocation.

### Source

- REM-14-075
- `design-notes/14-conformance-testing-model.md`, Sections 36–40

### Related Invariants

- CI-06
- CI-07
- CI-10

---

## REL-TST-072

### Title

Unauthorised deletion failure

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A deletion request made without delete authority **MUST** fail.

### Rationale

This requirement preserves resolved canonical history, minimised authority, unauthorised-action isolation and effective revocation.

### Source

- REM-14-076
- `design-notes/14-conformance-testing-model.md`, Sections 36–40

### Related Invariants

- CI-06
- CI-07
- CI-10

---

## REL-TST-073

### Title

No canonical effect from unauthorised failure

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Failure of an unauthorised deletion request **MUST NOT** alter canonical state.

### Rationale

This requirement preserves resolved canonical history, minimised authority, unauthorised-action isolation and effective revocation.

### Source

- REM-14-077
- `design-notes/14-conformance-testing-model.md`, Sections 36–40

### Related Invariants

- CI-06
- CI-07
- CI-10

---

## REL-TST-074

### Title

No self-expansion of Permission Grant

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

The system **MUST** reject an Application attempt to expand its own Permission Grant.

### Rationale

This requirement preserves resolved canonical history, minimised authority, unauthorised-action isolation and effective revocation.

### Source

- REM-14-078
- `design-notes/14-conformance-testing-model.md`, Sections 36–40

### Related Invariants

- CI-06
- CI-07
- CI-10

---

## REL-TST-075

### Title

Revocation outcomes

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

After a Permission Grant is revoked, new tokens **MUST** be refused, refresh **MUST** fail, delegated keys **MUST** fail, protected Events **MUST** stop, Repository writes **MUST** fail and existing Records **MUST** remain.

### Rationale

This requirement preserves resolved canonical history, minimised authority, unauthorised-action isolation and effective revocation.

### Source

- REM-14-079
- `design-notes/14-conformance-testing-model.md`, Sections 36–40

### Related Invariants

- CI-06
- CI-07
- CI-10

---

# 4. Non-Normative Material Accounting

No non-normative source item is converted into an EA requirement in this part.

Test actors, fixture values and scenario ordering remain contextual.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-14-074–079` appears in a Source field. No non-normative item receives a `REL-TST` identifier.

---

# 6. Editorial QA

- Coverage: Sections 36–40; `REM-14-074–079`.
- Numbering: `REL-TST-070–075`, continuous after `REL-TST-069`.
- Normative entries: 6; non-normative entries: 0.
- Modal strength, conditions, exceptions and qualifications are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 8 preserves observable conformance outcomes without selecting wire formats, algorithms or implementation architecture.

This part is ready for founder review and later canonical assembly.
