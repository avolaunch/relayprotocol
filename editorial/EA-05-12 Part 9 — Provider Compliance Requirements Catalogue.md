# EA-05-12 — Provider Compliance Requirements Catalogue

## Part 9 — Partial Approval, Revocation, Application Replacement and Event Availability

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Provider Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines partial scope approval, revocation effects, Application activity visibility, replacement-Application continuity and durable Event or incremental synchronisation support.

The authoritative design source remains `design-notes/12-provider-compliance-model.md`.

---

# 2. Scope

This part covers Sections 41–45 and `REM-12-102–111`. Section 46 and later Event-correctness requirements are deferred.

---

# 3. Requirements

---

## REL-PRV-098

### Title

Partial scope approval

**Level:** Application

**Normative Keyword:** **MUST**

### Statement

Where the Application and protocol profile support partial approval, a Provider **MUST** allow the Controller to approve a subset of requested scopes.

### Rationale

This requirement preserves scoped Application authority, revocation safety, replacement continuity and recoverable Event access.

### Source

- REM-12-102
- `design-notes/12-provider-compliance-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-06
- CI-07
- CI-08

---

## REL-PRV-099

### Title

No unrelated optional all-or-nothing approval

**Level:** Application

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** force all-or-nothing approval for unrelated optional capabilities.

### Rationale

This requirement preserves scoped Application authority, revocation safety, replacement continuity and recoverable Event access.

### Source

- REM-12-103
- `design-notes/12-provider-compliance-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-06
- CI-07
- CI-08

---

## REL-PRV-100

### Title

Post-revocation access cessation

**Level:** Application

**Normative Keyword:** **MUST**

### Statement

After revocation, a Provider **MUST** stop:

1. issuing new access tokens;
2. renewing access;
3. accepting delegated-key operations;
4. sending protected Events;
5. allowing background access; and
6. accepting operations under the revoked Permission Grant.

### Rationale

This requirement preserves scoped Application authority, revocation safety, replacement continuity and recoverable Event access.

### Source

- REM-12-104
- `design-notes/12-provider-compliance-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-06
- CI-07
- CI-08

---

## REL-PRV-101

### Title

No Record deletion by Grant revocation

**Level:** Application

**Normative Keyword:** **MUST NOT**

### Statement

Revocation of a Permission Grant **MUST NOT** delete Records previously created through the Application.

### Rationale

This requirement preserves scoped Application authority, revocation safety, replacement continuity and recoverable Event access.

### Source

- REM-12-105
- `design-notes/12-provider-compliance-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-06
- CI-07
- CI-08

---

## REL-PRV-102

### Title

Application activity visibility

**Level:** Application

**Normative Keyword:** **SHOULD**

### Statement

A Provider **SHOULD** allow the Controller to inspect:

1. connected Applications;
2. granted scopes;
3. recent access;
4. recent Record changes;
5. background subscriptions;
6. active installations;
7. exports;
8. revocations; and
9. failed high-risk attempts.

### Rationale

This requirement preserves scoped Application authority, revocation safety, replacement continuity and recoverable Event access.

### Source

- REM-12-106
- `design-notes/12-provider-compliance-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-06
- CI-07
- CI-08

---

## REL-PRV-103

### Title

No creator-Application binding for canonical Records

**Level:** Application

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** bind canonical Records to the Application that created them.

### Rationale

This requirement preserves scoped Application authority, revocation safety, replacement continuity and recoverable Event access.

### Source

- REM-12-107
- `design-notes/12-provider-compliance-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-06
- CI-07
- CI-08

---

## REL-PRV-104

### Title

Compatible replacement-Application continuity

**Level:** Application

**Normative Keyword:** **MUST**

### Statement

Another authorised compatible Application **MUST** be able to:

1. read supported Records;
2. update supported Records;
3. preserve unsupported Records;
4. continue Relationships; and
5. use stable Record URIs.

### Rationale

This requirement preserves scoped Application authority, revocation safety, replacement continuity and recoverable Event access.

### Source

- REM-12-108
- `design-notes/12-provider-compliance-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-06
- CI-07
- CI-08

---

## REL-PRV-105

### Title

Durable Event or incremental synchronisation support

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A compliant Provider **MUST** support at least one durable Event or incremental synchronisation method.

### Rationale

This requirement preserves scoped Application authority, revocation safety, replacement continuity and recoverable Event access.

### Source

- REM-12-109
- `design-notes/12-provider-compliance-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-06
- CI-07
- CI-08

---

## REL-PRV-106

### Title

Provisional Relay v0.1 Event capabilities

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** A compliant Provider **MUST** support:

1. cursor-based pull Events or Commit retrieval;
2. gap detection;
3. resumption; and
4. canonical backfill.

### Rationale

This requirement preserves scoped Application authority, revocation safety, replacement continuity and recoverable Event access.

### Source

- REM-12-110
- `design-notes/12-provider-compliance-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-06
- CI-07
- CI-08

---

## REL-PRV-107

### Title

Profile-qualified optional signed webhooks

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

Signed webhook support **MAY** be optional for profiles that permit it.

### Rationale

This requirement preserves scoped Application authority, revocation safety, replacement continuity and recoverable Event access.

### Source

- REM-12-111
- `design-notes/12-provider-compliance-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-06
- CI-07
- CI-08

---

# 4. Non-Normative and Provisional Material Accounting

No non-normative REM entry occurs in this range.

`REL-PRV-106`, sourced from `REM-12-110`, retains its explicit **Provisional — Relay v0.1:** marker. No cursor encoding, Event format or webhook protocol is selected.

---

# 5. Consolidation and Traceability Record

Every identifier in `REM-12-102–111` appears in a Source field. Partial-approval conditions, revocation effects, visibility categories, replacement capabilities, general Event support, provisional v0.1 capabilities and profile-qualified webhook optionality remain independently traceable.

---

# 6. Editorial QA

- Coverage: Sections 41–45; `REM-12-102–111`.
- Numbering: `REL-PRV-098–107`.
- Normative entries: 10; explicitly provisional entries: 1.
- Partial approval remains conditional on Application and protocol-profile support.
- Revocation stops future access without deleting prior Records.
- Replacement continuity remains limited to authorised compatible Applications.
- General durable Event support remains separate from provisional v0.1 capabilities.
- Signed webhook optionality remains profile-qualified.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 9 preserves Application replaceability and recoverable Event access without settling cursor, Event or webhook wire formats.

This part is ready for founder review and later canonical assembly.
