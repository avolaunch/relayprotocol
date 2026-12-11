# EA-05-13 — Application and Client Compliance Requirements Catalogue

## Part 4 — Permission Minimisation, Clarity and Self-Limitation

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Client Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Permission-request minimisation and clarity, partial-grant behaviour, prohibitions on self-expansion and Application responsibility for limiting its own behaviour.

The authoritative design source remains `design-notes/13-application-and-client-compliance-model.md`.

---

# 2. Scope

This part covers Sections 16–20 and `REM-13-055–067`. Section 21 and later revocation-response requirements are deferred.

---

# 3. Requirements

---

## REL-CLI-050

### Title

Permission request minimisation

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

An Application **MUST** request only the access reasonably required for the intended functionality.

### Rationale

This requirement preserves explicit, limited and revocable Application authority while preventing deceptive Permission scope and unauthorised self-expansion.

### Source

- REM-13-055
- `design-notes/13-application-and-client-compliance-model.md`, Sections 16–20

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-051

### Title

No unnecessarily broad Repository access

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** request entire-Repository access when narrower access is reasonably sufficient for its intended functionality.

### Rationale

This requirement preserves explicit, limited and revocable Application authority while preventing deceptive Permission scope and unauthorised self-expansion.

### Source

- REM-13-056
- `design-notes/13-application-and-client-compliance-model.md`, Sections 16–20

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-052

### Title

No speculative deletion rights

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** request deletion rights merely because deletion may be useful later.

### Rationale

This requirement preserves explicit, limited and revocable Application authority while preventing deceptive Permission scope and unauthorised self-expansion.

### Source

- REM-13-057
- `design-notes/13-application-and-client-compliance-model.md`, Sections 16–20

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-053

### Title

Concrete Permission consequences

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

Permission Requests **MUST** describe concrete consequences.

### Rationale

This requirement preserves explicit, limited and revocable Application authority while preventing deceptive Permission scope and unauthorised self-expansion.

### Source

- REM-13-058
- `design-notes/13-application-and-client-compliance-model.md`, Sections 16–20

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-054

### Title

Recommended Permission Request explanations

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

A compliant Permission Request **SHOULD** explain:

1. which Record types are accessed;
2. whether the Application may create, edit or delete;
3. whether access continues in the background;
4. whether data is retained externally;
5. whether AI processing occurs;
6. whether third parties receive data; and
7. when the Permission expires.

### Rationale

This requirement preserves explicit, limited and revocable Application authority while preventing deceptive Permission scope and unauthorised self-expansion.

### Source

- REM-13-059
- `design-notes/13-application-and-client-compliance-model.md`, Sections 16–20

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-055

### Title

No reliance solely on vague Permission language

**Level:** Conformance

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** rely solely on vague Permission language such as “Improve your experience,” “Access your account” or “Use your data.”

### Rationale

This requirement preserves explicit, limited and revocable Application authority while preventing deceptive Permission scope and unauthorised self-expansion.

### Source

- REM-13-060
- `design-notes/13-application-and-client-compliance-model.md`, Sections 16–20

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-056

### Title

Reduced-grant operation where technically possible

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Where technically possible, an Application **SHOULD** continue operating with a reduced Permission Grant.

### Rationale

This requirement preserves explicit, limited and revocable Application authority while preventing deceptive Permission scope and unauthorised self-expansion.

### Source

- REM-13-061
- `design-notes/13-application-and-client-compliance-model.md`, Sections 16–20

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-057

### Title

Optional-feature disabling after denied access

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

If the user denies optional access, an Application **MAY** disable the affected feature.

### Rationale

This requirement preserves explicit, limited and revocable Application authority while preventing deceptive Permission scope and unauthorised self-expansion.

### Source

- REM-13-062
- `design-notes/13-application-and-client-compliance-model.md`, Sections 16–20

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-058

### Title

No false essentiality claim for optional Permissions

**Level:** Conformance

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** falsely describe optional Permissions as essential.

### Rationale

This requirement preserves explicit, limited and revocable Application authority while preventing deceptive Permission scope and unauthorised self-expansion.

### Source

- REM-13-063
- `design-notes/13-application-and-client-compliance-model.md`, Sections 16–20

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-059

### Title

No Application self-expansion

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT**:

1. expand its own Permission Grant;
2. mint new capabilities beyond the Grant;
3. use one installation to authorise another without permission;
4. convert Record access into identity-management authority; or
5. infer access to related Records from one granted Record.

### Rationale

This requirement preserves explicit, limited and revocable Application authority while preventing deceptive Permission scope and unauthorised self-expansion.

### Source

- REM-13-064
- `design-notes/13-application-and-client-compliance-model.md`, Sections 16–20

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-060

### Title

Valid approval for expanded authority

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

All expanded Application authority **MUST** require valid approval.

### Rationale

This requirement preserves explicit, limited and revocable Application authority while preventing deceptive Permission scope and unauthorised self-expansion.

### Source

- REM-13-065
- `design-notes/13-application-and-client-compliance-model.md`, Sections 16–20

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-061

### Title

Application self-limitation responsibility

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

An Application **MUST** limit its own behaviour to authorised activity even when the Provider enforces canonical access.

### Rationale

This requirement preserves explicit, limited and revocable Application authority while preventing deceptive Permission scope and unauthorised self-expansion.

### Source

- REM-13-066
- `design-notes/13-application-and-client-compliance-model.md`, Sections 16–20

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-062

### Title

Prohibited unauthorised-access attempts

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A compliant Application **MUST NOT** attempt to:

1. probe unauthorised Records;
2. reuse expired tokens;
3. retain access after revocation;
4. bypass collection restrictions;
5. use public endpoints to reconstruct restricted information; or
6. continue private Event subscriptions after Permission ends.

### Rationale

This requirement preserves explicit, limited and revocable Application authority while preventing deceptive Permission scope and unauthorised self-expansion.

### Source

- REM-13-067
- `design-notes/13-application-and-client-compliance-model.md`, Sections 16–20

### Related Invariants

- CI-04
- CI-06
- CI-11

---

# 4. Non-Normative Material Accounting

No independently numbered non-normative entry occurs in this range. Illustrative broad, narrow and vague Permission phrases select no mandatory scope identifier or interface wording.

---

# 5. Consolidation and Traceability Record

Every identifier in `REM-13-055–067` appears in a Source field. All recommended disclosures, self-expansion prohibitions and unauthorised-access attempts remain represented.

---

# 6. Editorial QA

- Coverage: Sections 16–20; `REM-13-055–067`.
- Numbering: `REL-CLI-050–062`, continuous after `REL-CLI-049`.
- Normative entries: 13.
- Requested access remains bounded by reasonable necessity.
- Reduced-grant operation retains its technical-possibility qualification.
- Optional access remains distinct from essential access.
- Provider enforcement does not remove Application self-limitation.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 4 preserves limited authority without selecting a Permission syntax, token format or approval mechanism.

This part is ready for founder review and later canonical assembly.
