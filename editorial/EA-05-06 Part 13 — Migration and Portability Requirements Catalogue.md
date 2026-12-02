# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 13 — Source Redirect and Application Continuity

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the bounded role of a source-provider redirect and the application discovery, verification and authorisation steps that support safe continuity after migration.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Sections 34–35 and verified REM-06 entries `REM-06-242` through `REM-06-253`.

The illustrative migration-response object remains non-normative and does not establish final response fields or serialisation.

---

# 3. Requirements

---

## REL-MIG-217

### Title

Signed Source Migration Response

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

After migration, the Source Provider **MAY** expose a signed migration response.

### Rationale

A signed response can help clients using a former location discover the migration without granting the source continuing identity authority.

### Source

- REM-06-242
- `design-notes/06-migration-and-portability-model.md`, Section 34

### Related Invariants

- CI-01
- CI-03
- AI-04

---

## REL-MIG-218

### Title

Source Redirect Is A Transition Aid

**Level:** Authority

**Normative Keyword:** **MUST**

### Statement

A source migration redirect **MUST** be treated as a transition aid rather than as a transfer of permanent identity authority to the Source Provider.

### Rationale

The source may help bridge stale routing, but authoritative continuity must remain grounded in the Relay Identity and its current resolution state.

### Source

- REM-06-244
- `design-notes/06-migration-and-portability-model.md`, Section 34

### Related Invariants

- CI-01
- CI-03
- AI-04

---

## REL-MIG-219

### Title

Redirect Cannot Be Permanent Continuity Foundation

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A source migration redirect **MUST NOT** become the permanent foundation of identity continuity.

### Rationale

Permanent reliance on the former provider would defeat provider independence and make identity continuity depend on source cooperation.

### Source

- REM-06-245
- `design-notes/06-migration-and-portability-model.md`, Section 34

### Related Invariants

- CI-01
- CI-03
- AI-04

---

## REL-MIG-220

### Title

Resolve Identity Before Beginning Or Renewing Access

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Applications **SHOULD** resolve the Relay Identity before beginning or renewing access.

### Rationale

Fresh resolution lets applications discover provider movement before relying on stored service locations or credentials.

### Source

- REM-06-246
- `design-notes/06-migration-and-portability-model.md`, Section 35

### Related Invariants

- CI-01
- CI-03
- CI-12

---

## REL-MIG-221

### Title

Detect Provider Change

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

After migration, an application **SHOULD** detect the provider change.

### Rationale

Detecting the change allows the application to re-establish trusted discovery and authorisation state for the destination.

### Source

- REM-06-247
- `design-notes/06-migration-and-portability-model.md`, Section 35

### Related Invariants

- CI-01
- CI-03
- CI-12

---

## REL-MIG-222

### Title

Verify New Identity Document

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

After migration, an application **SHOULD** verify the new Identity Document.

### Rationale

Verification prevents an application from trusting unauthenticated destination service information.

### Source

- REM-06-248
- `design-notes/06-migration-and-portability-model.md`, Section 35

### Related Invariants

- CI-01
- CI-03
- AI-04

---

## REL-MIG-223

### Title

Locate New Authorisation Service

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

After migration, an application **SHOULD** locate the new authorisation service.

### Rationale

The destination authorisation service is the appropriate endpoint for validating continuing authority and issuing destination credentials.

### Source

- REM-06-249
- `design-notes/06-migration-and-portability-model.md`, Section 35

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-224

### Title

Validate Continuing Permission Grant

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

After migration, an application **SHOULD** validate whether its Permission Grant remains active.

### Rationale

Migration must not cause an application to assume that previously granted authority remains effective without validation.

### Source

- REM-06-250
- `design-notes/06-migration-and-portability-model.md`, Section 35

### Related Invariants

- CI-04
- CI-05
- AI-04

---

## REL-MIG-225

### Title

Obtain Destination-issued Token

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

After migration, an application **SHOULD** obtain a Destination Provider-issued token before resuming provider-authorised operations.

### Rationale

A destination-issued token binds resumed operations to credentials recognised by the newly authoritative provider.

### Source

- REM-06-251
- `design-notes/06-migration-and-portability-model.md`, Section 35

### Related Invariants

- CI-04
- CI-05
- AI-04

---

## REL-MIG-226

### Title

Resume Access Through Destination Provider

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

After completing the required migration-discovery and authorisation steps, an application **SHOULD** resume authorised access through the Destination Provider.

### Rationale

Resumption after discovery and authorisation checks supports continuity without bypassing destination authority.

### Source

- REM-06-252
- `design-notes/06-migration-and-portability-model.md`, Section 35

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-227

### Title

Avoid Manual Reconnection Where Safe Continuity Is Possible

**Level:** Architectural

**Normative Keyword:** **SHOULD NOT**

### Statement

The user **SHOULD NOT** be required to reconnect every compatible application manually where safe continuity is possible.

### Rationale

Automatic continuity reduces migration burden, while the safety qualification prevents convenience from overriding identity and authorisation verification.

### Source

- REM-06-253
- `design-notes/06-migration-and-portability-model.md`, Section 35

### Related Invariants

- CI-03
- CI-12
- AI-04

---

# 4. Non-Normative Accounting

## REM-06-243 — Migration-response JSON

The illustrated signed migration response is a **non-normative example**. It may report moved status, identity, destination, effective time, a new Identity Document reference and a signature, but it establishes neither final response fields nor serialisation and generates no catalogue identifier.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-242`–`REM-06-253`.
- All twelve entries are represented or explicitly accounted for.
- Section 36 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-216`.
- Current range: `REL-MIG-217`–`REL-MIG-227`.
- The eleven identifiers are continuous and unique.

### Normative-strength verification

- The optional signed response retains `MAY`.
- Redirect transition semantics retain `MUST` and the permanent-foundation prohibition retains `MUST NOT`.
- Application discovery, verification, authorisation and resumption steps retain `SHOULD`.
- Manual reconnection avoidance retains `SHOULD NOT` and the qualification “where safe continuity is possible”.
- The migration-response object remains explicitly non-normative.

### Traceability verification

Every normative requirement cites its verified REM-06 entry and source section. The illustrative response remains outside normative numbering.

---

# Editorial Review Notes

Part 13 allows a signed source response only as a transition aid, prevents source redirection from becoming permanent continuity authority, and requires applications to rediscover and revalidate before safely resuming destination access.

This part is ready for founder review and later canonical assembly.
