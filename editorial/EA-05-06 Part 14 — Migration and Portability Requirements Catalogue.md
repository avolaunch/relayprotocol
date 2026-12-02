# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 14 — Grant and Credential Continuity

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines provider-independent Permission Grant continuity, qualified re-authorisation disclosure and post-activation credential transition.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Sections 36–38 and verified REM-06 entries `REM-06-254` through `REM-06-268`.

The re-authorisation cases remain non-normative examples and do not form an exhaustive or automatically mandatory list.

---

# 3. Requirements

---

## REL-MIG-228

### Title

Provider-independent Permission Grants Where Possible

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Permission Grants **SHOULD** be conceptually provider-independent where possible.

### Rationale

Conceptual provider independence supports continuity of delegated authority without making a grant the property of one hosting provider.

### Source

- REM-06-254
- `design-notes/06-migration-and-portability-model.md`, Section 36

### Related Invariants

- CI-04
- CI-05
- AI-04

---

## REL-MIG-229

### Title

Permission Grant Issued By Relay Identity

**Level:** Authority

**Normative Keyword:** **SHOULD**

### Statement

A Permission Grant **SHOULD** be issued by the Relay Identity.

### Rationale

Identity issuance grounds delegated authority in the continuing Relay Identity rather than in transient provider tenancy.

### Source

- REM-06-255
- `design-notes/06-migration-and-portability-model.md`, Section 36

### Related Invariants

- CI-01
- CI-04
- AI-01

---

## REL-MIG-230

### Title

Permission Grant Not Owned Solely By Source Provider

**Level:** Constitutional

**Normative Keyword:** **SHOULD NOT**

### Statement

A Permission Grant **SHOULD NOT** be owned solely by the Source Provider.

### Rationale

Sole provider ownership would make continuing delegated authority dependent on the provider being left.

### Source

- REM-06-256
- `design-notes/06-migration-and-portability-model.md`, Section 36

### Related Invariants

- CI-01
- CI-04
- AI-04

---

## REL-MIG-231

### Title

Provider-specific Tokens Must Not Be Copied

**Level:** Compliance

**Normative Keyword:** **MUST NOT**

### Statement

Provider-specific access tokens **MUST NOT** simply be copied to the Destination Provider.

### Rationale

Tokens bound to source-provider validation and security context are not destination credentials.

### Source

- REM-06-257
- `design-notes/06-migration-and-portability-model.md`, Section 36

### Related Invariants

- CI-04
- CI-05
- AI-04

---

## REL-MIG-232

### Title

Destination Verifies Continuing Permission Grant

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The Destination Provider **SHOULD** verify a continuing Permission Grant before relying on it.

### Rationale

Destination verification prevents migrated access from being authorised solely on an unverified source assertion.

### Source

- REM-06-258
- `design-notes/06-migration-and-portability-model.md`, Section 36

### Related Invariants

- CI-04
- CI-05
- AI-04

---

## REL-MIG-233

### Title

Destination Issues New Credentials

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

After verifying a continuing Permission Grant, the Destination Provider **SHOULD** issue new destination-specific credentials.

### Rationale

New credentials bind continuing delegated authority to the destination's validation and enforcement context.

### Source

- REM-06-259
- `design-notes/06-migration-and-portability-model.md`, Section 36

### Related Invariants

- CI-04
- CI-05
- AI-04

---

## REL-MIG-234

### Title

Permission Grant May Require Renewed Approval

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Permission Grant **MAY** require renewed approval after migration.

### Rationale

Some grants cannot safely continue when their protection, service support or security-policy context changes.

### Source

- REM-06-260
- `design-notes/06-migration-and-portability-model.md`, Section 37

### Related Invariants

- CI-04
- CI-05
- AI-04

---

## REL-MIG-235

### Title

Identify Re-authorisation Before Cutover Where Possible

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

The migration interface **MUST** identify Permission Grants requiring renewed approval before cutover where possible.

### Rationale

Advance disclosure lets the Controller understand continuity gaps and complete required approvals without avoidable post-cutover surprise.

### Source

- REM-06-262
- `design-notes/06-migration-and-portability-model.md`, Section 37

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-MIG-236

### Title

Source Access Tokens Stop New Actions After Activation

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

After activation, Source Provider access tokens **SHOULD** stop authorising new actions.

### Rationale

Source tokens should not continue exercising operational authority after that authority moves to the destination.

### Source

- REM-06-263
- `design-notes/06-migration-and-portability-model.md`, Section 38

### Related Invariants

- CI-04
- CI-07
- AI-04

---

## REL-MIG-237

### Title

Source Refresh Tokens Invalidated After Activation

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

After activation, Source Provider refresh tokens **SHOULD** be invalidated.

### Rationale

Invalidating refresh credentials prevents indefinite renewal of source-provider authority after cutover.

### Source

- REM-06-264
- `design-notes/06-migration-and-portability-model.md`, Section 38

### Related Invariants

- CI-04
- CI-05
- AI-04

---

## REL-MIG-238

### Title

Delegated Keys Revalidated Or Replaced

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

After activation, delegated keys **SHOULD** be revalidated or replaced.

### Rationale

Revalidation or replacement ensures delegated keys remain legitimate in the destination authority context.

### Source

- REM-06-265
- `design-notes/06-migration-and-portability-model.md`, Section 38

### Related Invariants

- CI-04
- CI-05
- AI-04

---

## REL-MIG-239

### Title

New Tokens Issued Only By Destination Provider

**Level:** Authority

**Normative Keyword:** **SHOULD**

### Statement

After activation, new provider-specific access tokens **SHOULD** be issued only by the Destination Provider.

### Rationale

Exclusive destination issuance aligns new provider credentials with post-activation operational authority.

### Source

- REM-06-266
- `design-notes/06-migration-and-portability-model.md`, Section 38

### Related Invariants

- CI-04
- CI-07
- AI-04

---

## REL-MIG-240

### Title

Temporary Read-only Transition Period

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A temporary transition period **MAY** permit read-only access through the Source Provider.

### Rationale

Bounded read-only access can support continuity without allowing the source to extend canonical write authority.

### Source

- REM-06-267
- `design-notes/06-migration-and-portability-model.md`, Section 38

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-241

### Title

Transition Period Cannot Permit Competing Canonical Writes

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A temporary transition period **MUST NOT** permit competing canonical writes through the Source Provider and Destination Provider.

### Rationale

Competing canonical writes would split repository history across providers after the authority boundary.

### Source

- REM-06-268
- `design-notes/06-migration-and-portability-model.md`, Section 38

### Related Invariants

- CI-07
- AI-01
- AI-04

---

# 4. Non-Normative Accounting

## REM-06-261 — Re-authorisation cases

Private encrypted records, provider-specific services, high-authority permissions, applications unsupported by the destination, grants tied to a Source Provider key and grants affected by changed security policy remain **non-normative examples**. They are neither exhaustive nor automatically mandatory re-authorisation cases and generate no catalogue identifier.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-254`–`REM-06-268`.
- All fifteen entries are represented or explicitly accounted for.
- Section 39 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-227`.
- Current range: `REL-MIG-228`–`REL-MIG-241`.
- The fourteen identifiers are continuous and unique.

### Normative-strength verification

- Grant design, verification, credential issuance and post-activation transitions retain `SHOULD` or `SHOULD NOT`.
- Provider-specific token copying and competing canonical writes retain `MUST NOT`.
- Qualified renewed approval and read-only transition retain `MAY`.
- Re-authorisation disclosure retains `MUST` and “where possible”.
- Illustrative re-authorisation cases remain explicitly non-normative.

### Traceability verification

Every normative requirement cites its verified REM-06 entry and source section. Example cases remain outside normative numbering.

---

# Editorial Review Notes

Part 14 keeps grants conceptually identity-issued while replacing provider-specific credentials, discloses required re-authorisation where feasible, and prevents source credentials or transition access from creating post-activation competing writes.

This part is ready for founder review and later canonical assembly.
