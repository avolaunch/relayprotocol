# EA-05-12 — Provider Compliance Requirements Catalogue

## Part 11 — Blob Integrity, Portability, Access and Encryption

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Provider Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part consolidates the verified Provider Compliance requirements for blob integrity, portability, access and encryption.

The authoritative design source remains `design-notes/12-provider-compliance-model.md`.

---

# 2. Scope

This part covers Sections 51–55 and `REM-12-122–131`. The next source section is deferred.

---

# 3. Requirements

---

## REL-PRV-118

### Title

Blob hash verification

**Level:** Security

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** verify stored and transferred Blobs against their declared content hashes.

### Rationale

This requirement preserves Blob integrity, portable identification, authority-aligned access, accurate deletion status and Provider-independent decryption.

### Source

- REM-12-122
- `design-notes/12-provider-compliance-model.md`, Sections 51–55

### Related Invariants

- CI-03
- CI-06
- CI-08
- CI-09

---

## REL-PRV-119

### Title

No metadata-only Blob integrity conclusion

**Level:** Security

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** treat a matching filename, media type or byte size alone as sufficient Blob-integrity verification.

### Rationale

This requirement preserves Blob integrity, portable identification, authority-aligned access, accurate deletion status and Provider-independent decryption.

### Source

- REM-12-123
- `design-notes/12-provider-compliance-model.md`, Sections 51–55

### Related Invariants

- CI-03
- CI-06
- CI-08
- CI-09

---

## REL-PRV-120

### Title

Active-Record Blob portability

**Level:** Security

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** support migration or export of Blobs required by active Records.

### Rationale

This requirement preserves Blob integrity, portable identification, authority-aligned access, accurate deletion status and Provider-independent decryption.

### Source

- REM-12-124
- `design-notes/12-provider-compliance-model.md`, Sections 51–55

### Related Invariants

- CI-03
- CI-06
- CI-08
- CI-09

---

## REL-PRV-121

### Title

No permanent Provider-URL Blob identifier

**Level:** Security

**Normative Keyword:** **MUST NOT**

### Statement

A Provider URL **MUST NOT** be the permanent identifier of a Blob.

### Rationale

This requirement preserves Blob integrity, portable identification, authority-aligned access, accurate deletion status and Provider-independent decryption.

### Source

- REM-12-125
- `design-notes/12-provider-compliance-model.md`, Sections 51–55

### Related Invariants

- CI-03
- CI-06
- CI-08
- CI-09

---

## REL-PRV-122

### Title

Blob access aligned with Records and Grants

**Level:** Security

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** enforce Blob access consistently with the associated Records and Permission Grants.

### Rationale

This requirement preserves Blob integrity, portable identification, authority-aligned access, accurate deletion status and Provider-independent decryption.

### Source

- REM-12-126
- `design-notes/12-provider-compliance-model.md`, Sections 51–55

### Related Invariants

- CI-03
- CI-06
- CI-08
- CI-09

---

## REL-PRV-123

### Title

No public access from known restricted-Blob URL

**Level:** Security

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** make a restricted Blob public merely because its storage URL is known.

### Rationale

This requirement preserves Blob integrity, portable identification, authority-aligned access, accurate deletion status and Provider-independent decryption.

### Source

- REM-12-127
- `design-notes/12-provider-compliance-model.md`, Sections 51–55

### Related Invariants

- CI-03
- CI-06
- CI-08
- CI-09

---

## REL-PRV-124

### Title

Blob-deletion state distinction

**Level:** Security

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** distinguish between:

1. removing a Blob reference;
2. deleting one physical copy;
3. deleting all unreferenced copies;
4. retaining a legal or backup copy; and
5. content-addressed deduplication.

### Rationale

This requirement preserves Blob integrity, portable identification, authority-aligned access, accurate deletion status and Provider-independent decryption.

### Source

- REM-12-128
- `design-notes/12-provider-compliance-model.md`, Sections 51–55

### Related Invariants

- CI-03
- CI-06
- CI-08
- CI-09

---

## REL-PRV-125

### Title

Accurate user-facing Blob status

**Level:** Security

**Normative Keyword:** **MUST**

### Statement

A user-facing Blob status **MUST** accurately describe what occurred.

### Rationale

This requirement preserves Blob integrity, portable identification, authority-aligned access, accurate deletion status and Provider-independent decryption.

### Source

- REM-12-129
- `design-notes/12-provider-compliance-model.md`, Sections 51–55

### Related Invariants

- CI-03
- CI-06
- CI-08
- CI-09

---

## REL-PRV-126

### Title

No Provider-only portable-Blob decryption authority

**Level:** Security

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** make private Blobs portable only as ciphertext while retaining the sole usable decryption authority.

### Rationale

This requirement preserves Blob integrity, portable identification, authority-aligned access, accurate deletion status and Provider-independent decryption.

### Source

- REM-12-130
- `design-notes/12-provider-compliance-model.md`, Sections 51–55

### Related Invariants

- CI-03
- CI-06
- CI-08
- CI-09

---

## REL-PRV-127

### Title

Authorised-decryption migration path

**Level:** Security

**Normative Keyword:** **MUST**

### Statement

A Controller **MUST** retain a migration path that preserves authorised decryption of private Blobs.

### Rationale

This requirement preserves Blob integrity, portable identification, authority-aligned access, accurate deletion status and Provider-independent decryption.

### Source

- REM-12-131
- `design-notes/12-provider-compliance-model.md`, Sections 51–55

### Related Invariants

- CI-03
- CI-06
- CI-08
- CI-09

---

# 4. Non-Normative Material Accounting

No separate non-normative REM entry occurs in this range. Blob deletion categories remain source-defined distinctions rather than storage implementation prescriptions.

No example selects an encoding, algorithm, service implementation, organisational structure or legal classification.

---

# 5. Consolidation and Traceability Record

Every identifier in `REM-12-122–131` appears in a Source field. Source lists, qualifications, permissions, recommendations and prohibitions remain represented without unsupported promotion.

---

# 6. Editorial QA

- Coverage: Sections 51–55; `REM-12-122–131`.
- Numbering: `REL-PRV-118–127`.
- Normative entries: 10.
- Normative keyword strength remains source-faithful.
- Source qualifications and exceptions remain attached to the applicable requirements.
- Non-normative examples remain outside ordinary catalogue numbering.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 11 consolidates its source block without resolving open design choices or importing later sections.

This part is ready for founder review and later canonical assembly.
