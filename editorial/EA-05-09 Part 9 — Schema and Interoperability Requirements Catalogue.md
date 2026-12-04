# EA-05-09 — Schema and Interoperability Requirements Catalogue

## Part 9 — Withdrawal, Security Advisories, Core Governance and Minimal Profiles

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Schema and Interoperability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines non-destructive Schema withdrawal, permits attributable security advisories, requires transparent core governance and limits the core Schema set and profile data to genuine interoperability needs.

The authoritative design source remains `design-notes/09-schema-and-interoperability-model.md`.

---

# 2. Scope

This part covers Sections 41–45 and `REM-09-158–173`. Section 46 and later post-Schema requirements are deferred.

---

# 3. Requirements

---

## REL-SCH-114

### Title

Severe Schema Withdrawal

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A Schema Publisher **MAY** withdraw a Schema for a severe reason.

### Rationale

Withdrawal permits an explicit safety or legality response without erasing history.

### Source

- REM-09-158
- `design-notes/09-schema-and-interoperability-model.md`, Section 41

### Related Invariants

- CI-10
- AI-09

---

## REL-SCH-115

### Title

Withdrawal Historical Integrity

**Level:** Constitutional

**Normative Keyword:** **SHOULD**

### Statement

Schema withdrawal **SHOULD** preserve historical integrity.

### Rationale

Lifecycle withdrawal must not rewrite the evidence needed to interpret past Records.

### Source

- REM-09-160
- `design-notes/09-schema-and-interoperability-model.md`, Section 41

### Related Invariants

- CI-10
- AI-09

---

## REL-SCH-116

### Title

Withdrawn Schema Application Handling

**Level:** Application

**Normative Keyword:** **MAY**

### Statement

For a withdrawn Schema, Applications **MAY** refuse to render or create affected Records while retaining existing Records for export or forensic review where lawful.

### Rationale

The lawful-retention qualification preserves export and forensic access without requiring unsafe use.

### Source

- REM-09-161
- `design-notes/09-schema-and-interoperability-model.md`, Section 41

### Related Invariants

- CI-09
- CI-10
- CI-11

---

## REL-SCH-117

### Title

Schema Security Advisory

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A Schema Registry or Schema Publisher **MAY** issue a security advisory containing the affected Schema, affected versions, risk description, recommended handling, replacement Schema, mitigation, publication time and signature.

### Rationale

The complete advisory content set supports attributable, version-specific mitigation.

### Source

- REM-09-162
- `design-notes/09-schema-and-interoperability-model.md`, Section 42

### Related Invariants

- CI-08
- CI-10

---

## REL-SCH-118

### Title

Advisory-Based Unsafe Behaviour Restriction

**Level:** Provider / Application

**Normative Keyword:** **MAY**

### Statement

Providers and Applications **MAY** use Schema security advisories to restrict unsafe behaviour.

### Rationale

Advisories may inform service safety controls without changing historical Schema identity.

### Source

- REM-09-163
- `design-notes/09-schema-and-interoperability-model.md`, Section 42

### Related Invariants

- CI-06
- CI-11

---

## REL-SCH-119

### Title

Core Schema Governance Process

**Level:** Governance

**Normative Keyword:** **MUST**

### Statement

Core Relay Schemas **MUST** have a governance process.

### Rationale

Core Schemas require an accountable evolution mechanism.

### Source

- REM-09-164
- `design-notes/09-schema-and-interoperability-model.md`, Section 43

### Related Invariants

- CI-12

---

## REL-SCH-120

### Title

Core Schema Governance Controls

**Level:** Governance

**Normative Keyword:** **SHOULD**

### Statement

The core Schema governance process **SHOULD** define:

1. who may propose changes;
2. the review period;
3. compatibility requirements;
4. security review;
5. public discussion;
6. approval threshold;
7. release procedure; and
8. deprecation process.

### Rationale

The eight controls make proposal, review, compatibility, security, decision and lifecycle handling visible.

### Source

- REM-09-165
- `design-notes/09-schema-and-interoperability-model.md`, Section 43

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-121

### Title

Transparent and Commercially Independent Core Governance

**Level:** Governance

**Normative Keyword:** **SHOULD**

### Statement

Core Schema governance **SHOULD** be transparent and **SHOULD** remain separate from any one commercial client.

### Rationale

Transparency and separation from one client reduce product capture of protocol meaning.

### Source

- REM-09-166
- REM-09-167
- `design-notes/09-schema-and-interoperability-model.md`, Section 43

### Related Invariants

- CI-12

---

## REL-SCH-122

### Title

Deliberately Small Core Schema Set

**Level:** Constitutional

**Normative Keyword:** **SHOULD**

### Statement

Relay **SHOULD** keep the core Schema set deliberately small.

### Rationale

A small core avoids turning Relay into a universal product taxonomy.

### Source

- REM-09-168
- `design-notes/09-schema-and-interoperability-model.md`, Section 44

### Related Invariants

- CI-12
- AI-09

---

## REL-SCH-123

### Title

Core Schema Inclusion Conditions

**Level:** Governance

**Normative Keyword:** **MUST NOT**

### Statement

A Schema **MUST NOT** be included in the Relay core unless:

1. several unrelated Applications need shared meaning;
2. portability materially depends on standardisation;
3. the concept is stable enough to define; and
4. failure to standardise would create ecosystem fragmentation.

### Rationale

All four conditions protect the core from unstable or commercially narrow additions.

### Source

- REM-09-169
- `design-notes/09-schema-and-interoperability-model.md`, Section 44

### Related Invariants

- CI-04
- CI-12
- AI-09

---

## REL-SCH-124

### Title

External Namespace for Specialised Records

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Specialised Record Schemas **SHOULD** remain in external Schema Namespaces.

### Rationale

External Namespaces preserve innovation and specialised meaning outside the universal core.

### Source

- REM-09-170
- `design-notes/09-schema-and-interoperability-model.md`, Section 44

### Related Invariants

- CI-12

---

## REL-SCH-125

### Title

Sensitive Core Profile Field Minimisation

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A core profile Schema **SHOULD** avoid requiring legal name, date of birth, gender, address, employer or government identifier.

### Rationale

The core profile should not make sensitive identity attributes prerequisites for interoperability.

### Source

- REM-09-172
- `design-notes/09-schema-and-interoperability-model.md`, Section 45

### Related Invariants

- CI-06
- CI-11

---

## REL-SCH-126

### Title

Necessary Additional Profile Records

**Level:** Application

**Normative Keyword:** **MAY**

### Statement

Applications **MAY** request or define additional profile Records where necessary.

### Rationale

The necessity qualification permits specialised profiles without expanding the core.

### Source

- REM-09-173
- `design-notes/09-schema-and-interoperability-model.md`, Section 45

### Related Invariants

- CI-04
- CI-06

---

# 4. Non-Normative Material Accounting

- `REM-09-159`: security flaw, executable behaviour, legal prohibition and namespace compromise remain illustrative withdrawal reasons.
- `REM-09-171`: display name, description, avatar, Handle, links and languages remain illustrative profile fields.

No exhaustive withdrawal taxonomy, advisory schema or core profile vocabulary is standardised.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-09-158–173` appears in a Source field. `REL-SCH-121` consolidates the two shared-strength governance safeguards. Both example entries remain explicitly non-normative.

---

# 6. Editorial QA

- Coverage: Sections 41–45; `REM-09-158–173`.
- Numbering: `REL-SCH-114–126`, continuous after `REL-SCH-113`.
- Withdrawal and advisory actions remain permissions.
- Historical-integrity preservation remains a recommendation.
- The lawful-retention qualification remains explicit.
- All eight governance controls and all four core-inclusion conditions remain present.
- Core governance remains transparent and commercially independent.
- Sensitive profile minimisation remains recommended rather than absolutely prohibited.
- Additional profile Records retain the necessity qualification.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 9 protects history and open governance while leaving withdrawal reasons, advisory encoding and profile-field vocabulary non-normative.

This part is ready for founder review and later assembly into the eventual `EA-05-09 — Schema and Interoperability Requirements Catalogue v1.0`.
