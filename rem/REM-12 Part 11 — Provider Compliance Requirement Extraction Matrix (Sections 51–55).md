# REM-12 Part 11 — Provider Compliance Requirement Extraction Matrix (Sections 51–55)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 51–55 of `design-notes/12-provider-compliance-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-12 sequence from `REM-12-121`.

---

## Extraction scope

This part covers Blob integrity, Blob portability, Blob access, deletion-state accuracy and Provider-independent decryption authority.

Requirement identifiers continue at `REM-12-122`.

---

## REM-12-122 — Blob hash verification

**Source**  
Section 51 states that the Provider must verify stored and transferred Blobs against declared content hashes.

**Requirement**  
A Provider **MUST** verify stored and transferred Blobs against their declared content hashes.

**Classification**  
Blob compliance; content integrity; hash verification.

---

## REM-12-123 — No metadata-only Blob integrity conclusion

**Source**  
Section 51 states that a matching filename, media type or byte size is not sufficient for Blob verification.

**Requirement**  
A Provider **MUST NOT** treat a matching filename, media type or byte size alone as sufficient Blob-integrity verification.

**Classification**  
Blob compliance; content integrity; metadata insufficiency.

---

## REM-12-124 — Active-Record Blob portability

**Source**  
Section 52 states that the Provider must support migration or export of Blobs required by active Records.

**Requirement**  
A Provider **MUST** support migration or export of Blobs required by active Records.

**Classification**  
Blob compliance; portability; active Record.

---

## REM-12-125 — No permanent Provider-URL Blob identifier

**Source**  
Section 52 states that a Provider URL must not be the permanent Blob identifier.

**Requirement**  
A Provider URL **MUST NOT** be the permanent identifier of a Blob.

**Classification**  
Blob compliance; identifier portability; Provider URL prohibition.

---

## REM-12-126 — Blob access aligned with Records and Grants

**Source**  
Section 53 states that the Provider must enforce Blob access consistently with associated Records and Grants.

**Requirement**  
A Provider **MUST** enforce Blob access consistently with the associated Records and Permission Grants.

**Classification**  
Blob compliance; access control; Record; Permission Grant.

---

## REM-12-127 — No public access from known restricted-Blob URL

**Source**  
Section 53 states that the Provider must not make a restricted Blob public merely because its storage URL is known.

**Requirement**  
A Provider **MUST NOT** make a restricted Blob public merely because its storage URL is known.

**Classification**  
Blob compliance; restricted Blob; storage URL; public-access prohibition.

---

## REM-12-128 — Blob-deletion state distinction

**Source**  
Section 54 lists Blob-deletion and retention states the Provider must distinguish.

**Requirement**  
A Provider **MUST** distinguish between:

1. removing a Blob reference;
2. deleting one physical copy;
3. deleting all unreferenced copies;
4. retaining a legal or backup copy; and
5. content-addressed deduplication.

**Classification**  
Blob compliance; deletion state; retention state; distinction.

---

## REM-12-129 — Accurate user-facing Blob status

**Source**  
Section 54 states that user-facing status must accurately describe what occurred.

**Requirement**  
A user-facing Blob status **MUST** accurately describe what occurred.

**Classification**  
Blob compliance; user-facing status; accuracy.

---

## REM-12-130 — No Provider-only portable-Blob decryption authority

**Source**  
Section 55 states that a Provider must not make private Blobs portable in ciphertext while retaining the only usable decryption authority.

**Requirement**  
A Provider **MUST NOT** make private Blobs portable only as ciphertext while retaining the sole usable decryption authority.

**Classification**  
Blob compliance; private Blob; portability; decryption authority prohibition.

---

## REM-12-131 — Authorised-decryption migration path

**Source**  
Section 55 states that the Controller must retain a migration path that preserves authorised decryption.

**Requirement**  
A Controller **MUST** retain a migration path that preserves authorised decryption of private Blobs.

**Classification**  
Blob compliance; Controller; migration path; authorised decryption.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 51–55; Section 56 and later security requirements are excluded.
- No hash algorithm, Blob identifier format, storage URL design, deletion implementation, deduplication method or encryption scheme is selected.
- Blob portability remains limited to Blobs required by active Records.
- Provider-only decryption is prohibited without requiring plaintext export or a specific key-transfer mechanism.

## Numbering verification

- Previous endpoint: `REM-12-121`.
- Current range: `REM-12-122` through `REM-12-131`.
- Ten identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All Blob-integrity, portability, access, deletion-state and decryption-authority controls remain represented.
- Hash verification remains separate from the prohibition on metadata-only integrity conclusions.

## Normative-language verification

- Stored and transferred Blobs are verified against declared content hashes.
- Provider URLs cannot become permanent Blob identifiers.
- Known storage URLs do not bypass restricted-Blob authority.
- User-facing deletion status describes the actual storage or retention outcome.
- Private-Blob migration preserves authorised decryption without exclusive source-Provider control.

## Non-normative verification

- No illustrative Blob workflow, encryption method or storage architecture has been introduced.
- Section 54’s deletion and retention states remain source-derived distinction categories rather than implementation prescriptions.

## Editorial verification

- Blob, Record, Permission Grant, Provider URL, Provider and Controller terminology follows established capitalisation.
- “Required by active Records,” “merely because,” and “authorised” qualifications remain intact.
- No unsupported plaintext-export, permanent-deletion or key-custody requirement has been added.
