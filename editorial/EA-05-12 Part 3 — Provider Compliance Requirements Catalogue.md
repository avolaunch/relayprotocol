# EA-05-12 — Provider Compliance Requirements Catalogue

## Part 3 — Identity Continuity and Canonical Repository Authority

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Provider Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Identity continuity export, secure key handling, Handle portability, protocol-level Identity termination, canonical Identifier preservation and authorised Repository changes.

The authoritative design source remains `design-notes/12-provider-compliance-model.md`.

---

# 2. Scope

This part covers Sections 11–15 and `REM-12-035–048`. Section 16 and later Repository Head requirements are deferred.

---

# 3. Requirements

---

## REL-PRV-031

### Title

Identity continuity export

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** allow the Controller to export identity metadata required for continuity, including:

1. Relay Identifier;
2. current Identity Document;
3. relevant document history;
4. public keys;
5. key-status metadata;
6. verified-Handle Records;
7. service descriptors;
8. recovery-configuration references;
9. identity-state information; and
10. verification data.

### Rationale

This requirement preserves Identity and Repository continuity while separating Provider service operation from protocol-level authority and canonical state.

### Source

- REM-12-035
- `design-notes/12-provider-compliance-model.md`, Sections 11–15

### Related Invariants

- CI-01
- CI-02
- CI-03
- CI-05
- CI-07

---

## REL-PRV-032

### Title

Secure private-key export boundary

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Private key material **MUST NOT** be exported insecurely.

### Rationale

This requirement preserves Identity and Repository continuity while separating Provider service operation from protocol-level authority and canonical state.

### Source

- REM-12-036
- `design-notes/12-provider-compliance-model.md`, Sections 11–15

### Related Invariants

- CI-01
- CI-02
- CI-03
- CI-05
- CI-07

---

## REL-PRV-033

### Title

Handle and Identifier distinctions

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** distinguish between Provider-issued Handles, independently controlled Handles and the Relay Identifier.

### Rationale

This requirement preserves Identity and Repository continuity while separating Provider service operation from protocol-level authority and canonical state.

### Source

- REM-12-037
- `design-notes/12-provider-compliance-model.md`, Sections 11–15

### Related Invariants

- CI-01
- CI-02
- CI-03
- CI-05
- CI-07

---

## REL-PRV-034

### Title

Provider-issued Handle departure behaviour

**Level:** Constitutional

**Normative Keyword:** **MAY**

### Statement

A Provider-issued Handle **MAY** cease functioning after departure from the Provider.

### Rationale

This requirement preserves Identity and Repository continuity while separating Provider service operation from protocol-level authority and canonical state.

### Source

- REM-12-038
- `design-notes/12-provider-compliance-model.md`, Sections 11–15

### Related Invariants

- CI-01
- CI-02
- CI-03
- CI-05
- CI-07

---

## REL-PRV-035

### Title

Handle loss is not identity loss

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** imply that loss of a Provider-issued Handle means loss of the Relay Identity.

### Rationale

This requirement preserves Identity and Repository continuity while separating Provider service operation from protocol-level authority and canonical state.

### Source

- REM-12-039
- `design-notes/12-provider-compliance-model.md`, Sections 11–15

### Related Invariants

- CI-01
- CI-02
- CI-03
- CI-05
- CI-07

---

## REL-PRV-036

### Title

Temporary signed redirection

**Level:** Constitutional

**Normative Keyword:** **SHOULD**

### Statement

Where policy permits, a Provider **SHOULD** support temporary signed redirection after migration.

### Rationale

This requirement preserves Identity and Repository continuity while separating Provider service operation from protocol-level authority and canonical state.

### Source

- REM-12-040
- `design-notes/12-provider-compliance-model.md`, Sections 11–15

### Related Invariants

- CI-01
- CI-02
- CI-03
- CI-05
- CI-07

---

## REL-PRV-037

### Title

No identity termination from service events

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** terminate the underlying Relay Identity merely because:

1. the hosting account is closed;
2. payment ends;
3. the Provider suspends service;
4. the user changes Provider; or
5. the Provider discontinues a product.

### Rationale

This requirement preserves Identity and Repository continuity while separating Provider service operation from protocol-level authority and canonical state.

### Source

- REM-12-041
- `design-notes/12-provider-compliance-model.md`, Sections 11–15

### Related Invariants

- CI-01
- CI-02
- CI-03
- CI-05
- CI-07

---

## REL-PRV-038

### Title

Provider service-relationship termination

**Level:** Constitutional

**Normative Keyword:** **MAY**

### Statement

A Provider **MAY** terminate its service relationship.

### Rationale

This requirement preserves Identity and Repository continuity while separating Provider service operation from protocol-level authority and canonical state.

### Source

- REM-12-042
- `design-notes/12-provider-compliance-model.md`, Sections 11–15

### Related Invariants

- CI-01
- CI-02
- CI-03
- CI-05
- CI-07

---

## REL-PRV-039

### Title

Protocol-level identity-termination authority

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Protocol-level identity termination **MUST** require valid Controller authority or another recognised legal and technical basis.

### Rationale

This requirement preserves Identity and Repository continuity while separating Provider service operation from protocol-level authority and canonical state.

### Source

- REM-12-043
- `design-notes/12-provider-compliance-model.md`, Sections 11–15

### Related Invariants

- CI-01
- CI-02
- CI-03
- CI-05
- CI-07

---

## REL-PRV-040

### Title

Canonical Repository identifier preservation

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A compliant Provider **MUST** preserve:

1. Repository Identifier;
2. Record URIs;
3. collection names;
4. Record Keys;
5. Schema Identifiers; and
6. Commit Identifiers.

### Rationale

This requirement preserves Identity and Repository continuity while separating Provider service operation from protocol-level authority and canonical state.

### Source

- REM-12-044
- `design-notes/12-provider-compliance-model.md`, Sections 11–15

### Related Invariants

- CI-01
- CI-02
- CI-03
- CI-05
- CI-07

---

## REL-PRV-041

### Title

No new canonical identifiers for migration

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

Provider migration **MUST NOT** require new canonical identifiers.

### Rationale

This requirement preserves Identity and Repository continuity while separating Provider service operation from protocol-level authority and canonical state.

### Source

- REM-12-045
- `design-notes/12-provider-compliance-model.md`, Sections 11–15

### Related Invariants

- CI-01
- CI-02
- CI-03
- CI-05
- CI-07

---

## REL-PRV-042

### Title

Authorised canonical changes only

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Repository Service **MUST** accept canonical changes only through valid authority.

### Rationale

This requirement preserves Identity and Repository continuity while separating Provider service operation from protocol-level authority and canonical state.

### Source

- REM-12-046
- `design-notes/12-provider-compliance-model.md`, Sections 11–15

### Related Invariants

- CI-01
- CI-02
- CI-03
- CI-05
- CI-07

---

## REL-PRV-043

### Title

Commit and state validation

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Repository Service **MUST** validate:

1. Commit structure;
2. expected Repository Head;
3. signatures;
4. key validity;
5. Permission Grant validity;
6. Schema validity; and
7. Repository-state constraints.

### Rationale

This requirement preserves Identity and Repository continuity while separating Provider service operation from protocol-level authority and canonical state.

### Source

- REM-12-047
- `design-notes/12-provider-compliance-model.md`, Sections 11–15

### Related Invariants

- CI-01
- CI-02
- CI-03
- CI-05
- CI-07

---

## REL-PRV-044

### Title

No administrator changes outside authority path

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

Provider administrators **MUST NOT** create or rewrite canonical user Records outside a recorded authority path.

### Rationale

This requirement preserves Identity and Repository continuity while separating Provider service operation from protocol-level authority and canonical state.

### Source

- REM-12-048
- `design-notes/12-provider-compliance-model.md`, Sections 11–15

### Related Invariants

- CI-01
- CI-02
- CI-03
- CI-05
- CI-07

---

# 4. Non-Normative Material Accounting

No non-normative REM entry occurs in this range.

No export format, key-export mechanism, Handle syntax, redirect duration, legal termination rule, validation algorithm or administrator implementation is selected.

---

# 5. Consolidation and Traceability Record

Every identifier in `REM-12-035–048` appears in a Source field. All ten Identity-export categories, three identity-reference categories, five service events that do not terminate Identity, six canonical Identifier categories and seven validation controls remain explicit.

---

# 6. Editorial QA

- Coverage: Sections 11–15; `REM-12-035–048`.
- Numbering: `REL-PRV-031–044`.
- Normative entries: 14.
- Identity export preserves continuity without insecure private-key export.
- Provider-issued Handle loss remains distinct from Relay Identity loss.
- Provider service termination remains separate from protocol-level Identity termination.
- Migration preserves canonical Repository identifiers.
- Canonical changes and administrator actions require recorded valid authority.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 3 preserves replaceable Provider service without weakening Controller authority, Identifier continuity or canonical Repository acceptance.

This part is ready for founder review and later canonical assembly.
