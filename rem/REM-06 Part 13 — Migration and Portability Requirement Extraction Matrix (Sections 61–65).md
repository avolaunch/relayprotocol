# REM-06 Part 13 — Migration and Portability Requirement Extraction Matrix (Sections 61–65)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 61–65 of `design-notes/06-migration-and-portability-model.md`.

The source model is the sole normative source for the requirements below. Explanatory wording has been added only to make each requirement independently readable, testable and traceable. Re-encryption examples, privacy permissions, schema classifications and replacement qualifications retain their original status.

---

## Extraction scope

This part covers:

61. Migration audit trail
62. Migration and private encryption
63. Re-encryption
64. Migration and schema preservation
65. Schema conversion

Requirement identifiers continue from Part 12, beginning with `REM-06-385`.

---

# 61. Migration audit trail

## REM-06-385 — Preserve migration-requested event

**Source**  
Section 61: “The protocol should preserve events for: migration requested”.

**Requirement**  
The protocol SHOULD preserve an event recording that migration was requested.

**Classification**  
Recommended audit event; migration request; traceability.

---

## REM-06-386 — Preserve migration-authorised event

**Source**  
Section 61: “The protocol should preserve events for: migration authorised”.

**Requirement**  
The protocol SHOULD preserve an event recording that migration was authorised.

**Classification**  
Recommended audit event; authorisation; traceability.

---

## REM-06-387 — Preserve export-produced event

**Source**  
Section 61: “The protocol should preserve events for: export produced”.

**Requirement**  
The protocol SHOULD preserve an event recording that the migration export was produced.

**Classification**  
Recommended audit event; export; traceability.

---

## REM-06-388 — Preserve destination-verified event

**Source**  
Section 61: “The protocol should preserve events for: destination verified”.

**Requirement**  
The protocol SHOULD preserve an event recording that the Destination Provider was verified.

**Classification**  
Recommended audit event; destination verification; traceability.

---

## REM-06-389 — Preserve write-freeze-started event

**Source**  
Section 61: “The protocol should preserve events for: write freeze started”.

**Requirement**  
The protocol SHOULD preserve an event recording that the write freeze started.

**Classification**  
Recommended audit event; write freeze; traceability.

---

## REM-06-390 — Preserve final-head-agreed event

**Source**  
Section 61: “The protocol should preserve events for: final head agreed”.

**Requirement**  
The protocol SHOULD preserve an event recording that the final Repository Head was agreed.

**Classification**  
Recommended audit event; final head; traceability.

---

## REM-06-391 — Preserve Identity Document updated event

**Source**  
Section 61: “The protocol should preserve events for: identity document updated”.

**Requirement**  
The protocol SHOULD preserve an event recording that the Identity Document was updated.

**Classification**  
Recommended audit event; Identity Document; traceability.

---

## REM-06-392 — Preserve destination-activated event

**Source**  
Section 61: “The protocol should preserve events for: destination activated”.

**Requirement**  
The protocol SHOULD preserve an event recording that the Destination Provider was activated.

**Classification**  
Recommended audit event; destination activation; traceability.

---

## REM-06-393 — Preserve source-deactivated event

**Source**  
Section 61: “The protocol should preserve events for: source deactivated”.

**Requirement**  
The protocol SHOULD preserve an event recording that the Source Provider was deactivated.

**Classification**  
Recommended audit event; source deactivation; traceability.

---

## REM-06-394 — Preserve migration-completed event

**Source**  
Section 61: “The protocol should preserve events for: migration completed”.

**Requirement**  
The protocol SHOULD preserve an event recording that migration was completed.

**Classification**  
Recommended audit event; completion; traceability.

---

## REM-06-395 — Preserve residual-deletion-confirmed event

**Source**  
Section 61: “The protocol should preserve events for: residual deletion confirmed”.

**Requirement**  
The protocol SHOULD preserve an event recording that residual-data deletion was confirmed.

**Classification**  
Recommended audit event; residual deletion; traceability.

---

## REM-06-396 — Sensitive operational details may remain private

**Source**  
Section 61: “Sensitive operational details may remain private.”

**Requirement**  
Sensitive operational details of the migration audit trail MAY remain private.

**Classification**  
Privacy permission; sensitive operations; audit disclosure boundary.

---

## REM-06-397 — Migration existence and outcome remain verifiable

**Source**  
Section 61: “The existence and outcome of migration should remain verifiable.”

**Requirement**  
The existence and outcome of a migration SHOULD remain verifiable even where sensitive operational details remain private.

**Classification**  
Recommended verifiability; migration outcome; privacy-preserving evidence.

---

# 62. Migration and private encryption

## REM-06-398 — Destination serves authorised ciphertext

**Source**  
Section 62: “The migration must ensure that: the destination can serve authorised ciphertext”.

**Requirement**  
Migration of private encrypted records MUST ensure that the Destination Provider can serve authorised ciphertext.

**Classification**  
Mandatory encrypted-data portability; authorised ciphertext; destination capability.

---

## REM-06-399 — User-controlled keys remain available

**Source**  
Section 62: “The migration must ensure that: user-controlled keys remain available”.

**Requirement**  
Migration of private encrypted records MUST ensure that user-controlled keys remain available.

**Classification**  
Mandatory key continuity; user control; encrypted records.

---

## REM-06-400 — Source-provider-only keys are not required

**Source**  
Section 62: “The migration must ensure that: source-provider-only keys are not required”.

**Requirement**  
Migration of private encrypted records MUST ensure that Source-Provider-only keys are not required to use the migrated repository.

**Classification**  
Mandatory provider independence; key portability; destination operation.

---

## REM-06-401 — Update key wrapping where necessary

**Source**  
Section 62: “The migration must ensure that: key wrapping is updated where necessary”.

**Requirement**  
Migration of private encrypted records MUST ensure that key wrapping is updated where necessary.

**Classification**  
Conditional mandatory key handling; key wrapping; encrypted records.

---

## REM-06-402 — Prevent unintended destination plaintext access

**Source**  
Section 62: “The migration must ensure that: destination staff do not gain unintended plaintext access”.

**Requirement**  
Migration of private encrypted records MUST ensure that Destination Provider staff do not gain unintended plaintext access.

**Classification**  
Mandatory confidentiality; destination personnel; plaintext access.

---

## REM-06-403 — Revoked source keys cannot decrypt future content

**Source**  
Section 62: “The migration must ensure that: revoked source-provider keys cannot decrypt future content.”

**Requirement**  
Migration of private encrypted records MUST ensure that revoked Source Provider keys cannot decrypt future content.

**Classification**  
Mandatory forward key isolation; revoked keys; future content.

---

# 63. Re-encryption

## REM-06-404 — Migration models may require re-encryption

**Source**  
Section 63: “Some migration models may require re-encryption.”

**Requirement**  
A migration model MAY require re-encryption.

**Classification**  
Qualified migration-model permission; re-encryption; cryptographic transition.

---

## REM-06-405 — Re-encryption circumstances are non-normative examples

**Source**  
Section 63 introduces replacing a Source Provider storage key, changing destination key-management systems, removing a compromised provider and updating recipient key sets as examples.

**Requirement**  
**Non-normative Example:** re-encryption may be used to replace a Source Provider storage key, change Destination Provider key-management systems, remove a compromised provider or update recipient key sets.

**Classification**  
Non-normative; illustrative re-encryption circumstances; key management.

---

## REM-06-406 — Re-encryption preserves logical Record URI

**Source**  
Section 63: “Re-encryption must not change the logical Record URI.”

**Requirement**  
Re-encryption MUST NOT change the logical Record URI.

**Classification**  
Record-identity invariant; re-encryption; URI continuity.

---

## REM-06-407 — Re-encryption may change ciphertext

**Source**  
Section 63: re-encryption “may change: ciphertext”.

**Requirement**  
Re-encryption MAY change ciphertext.

**Classification**  
Permitted representation change; ciphertext; re-encryption.

---

## REM-06-408 — Re-encryption may change storage representation

**Source**  
Section 63: re-encryption “may change: storage representation”.

**Requirement**  
Re-encryption MAY change the storage representation.

**Classification**  
Permitted representation change; storage; re-encryption.

---

## REM-06-409 — Re-encryption may change encryption metadata

**Source**  
Section 63: re-encryption “may change: encryption metadata”.

**Requirement**  
Re-encryption MAY change encryption metadata.

**Classification**  
Permitted metadata change; encryption metadata; re-encryption.

---

## REM-06-410 — Re-encryption may change ciphertext-based blob hash

**Source**  
Section 63: re-encryption “may change: blob storage hash where the hash applies to ciphertext.”

**Requirement**  
Re-encryption MAY change a blob storage hash where that hash applies to ciphertext.

**Classification**  
Conditional permitted identifier change; ciphertext hash; blob storage.

---

## REM-06-411 — Define content-identifier representation basis

**Source**  
Section 63: “The protocol must define whether content identifiers refer to plaintext or encrypted representation.”

**Requirement**  
The protocol MUST define whether content identifiers refer to plaintext or to the encrypted representation.

**Classification**  
Mandatory protocol definition; content identifiers; representation semantics.

---

# 64. Migration and schema preservation

## REM-06-412 — Preserve unknown but valid schemas

**Source**  
Section 64: “The destination must preserve unknown but valid schemas.”

**Requirement**  
The Destination Provider MUST preserve records using unknown but valid schemas.

**Classification**  
Mandatory schema preservation; unknown schemas; destination responsibility.

---

## REM-06-413 — Destination may classify unknown schemas

**Source**  
Section 64: the destination “may classify them as” supported, read-only, preserved, unsupported or invalid.

**Requirement**  
The Destination Provider MAY classify migrated schemas as supported, read-only, preserved, unsupported or invalid.

**Classification**  
Classification permission; schema handling; destination capability.

---

## REM-06-414 — Unsupported records cannot be discarded for interface absence

**Source**  
Section 64: “Unsupported records must not be discarded merely because the destination lacks an interface for them.”

**Requirement**  
The Destination Provider MUST NOT discard unsupported records merely because it lacks an interface for them.

**Classification**  
Preservation invariant; unsupported records; interface limitation.

---

## REM-06-415 — Preserve records for subsequent migration

**Source**  
Section 64: “The user should be able to migrate again later with those records intact.”

**Requirement**  
The user SHOULD be able to migrate again later with unsupported records intact.

**Classification**  
Recommended onward portability; unsupported records; integrity.

---

# 65. Schema conversion

## REM-06-416 — Destination may offer schema conversion

**Source**  
Section 65: “A destination may offer schema conversion.”

**Requirement**  
The Destination Provider MAY offer schema conversion.

**Classification**  
Destination capability permission; schema conversion; migration service.

---

## REM-06-417 — Schema conversion is optional

**Source**  
Section 65: “Conversion must be: optional”.

**Requirement**  
Schema conversion MUST be optional.

**Classification**  
Mandatory conversion property; user choice; schema conversion.

---

## REM-06-418 — Schema conversion is attributable

**Source**  
Section 65: “Conversion must be: attributable”.

**Requirement**  
Schema conversion MUST be attributable.

**Classification**  
Mandatory conversion property; attribution; provenance.

---

## REM-06-419 — Schema conversion is reversible where possible

**Source**  
Section 65: “Conversion must be: reversible where possible”.

**Requirement**  
Schema conversion MUST be reversible where possible.

**Classification**  
Qualified mandatory conversion property; reversibility; schema conversion.

---

## REM-06-420 — Schema conversion preserves provenance

**Source**  
Section 65: “Conversion must be: provenance-preserving”.

**Requirement**  
Schema conversion MUST preserve provenance.

**Classification**  
Mandatory conversion property; provenance; schema conversion.

---

## REM-06-421 — Lossy conversion requires separate approval

**Source**  
Section 65: “Conversion must be: separately approved when information may be lost.”

**Requirement**  
Schema conversion MUST be separately approved when information may be lost.

**Classification**  
Conditional mandatory approval; information loss; schema conversion.

---

## REM-06-422 — Preserve original record absent explicit replacement approval

**Source**  
Section 65: “The original record should normally remain preserved unless the controller explicitly approves replacement.”

**Requirement**  
The original record SHOULD normally remain preserved unless the Controller explicitly approves its replacement.

**Classification**  
Qualified recommended preservation; original record; Controller approval.

---

# Editorial QA record

## Scope verification

- Source content was limited to Sections 61–65 of `design-notes/06-migration-and-portability-model.md`.
- Section 66 and later portability-testing requirements were excluded.
- Audit privacy, re-encryption examples, permitted representation changes and schema-conversion qualifications retain their source status.

## Numbering verification

- Previous final requirement: `REM-06-384`.
- First requirement in this part: `REM-06-385`.
- Final requirement in this part: `REM-06-422`.
- Requirement identifiers are continuous, unique and ordered according to the source sections.

## Traceability verification

- Every requirement contains **Source**, **Requirement** and **Classification**.
- Audit events, encryption safeguards, permitted representation changes and conversion properties were extracted separately because each is independently verifiable.
- Qualifications for privacy, necessity, ciphertext-based hashes, reversibility, information loss and explicit replacement approval remain visible.

## Normative-language verification

- Audit-event preservation and migration verifiability remain `SHOULD` requirements.
- Audit-detail privacy, re-encryption, representation changes, schema classification and conversion offerings remain `MAY` permissions.
- Private-encryption safeguards, Record URI continuity, identifier semantics, schema preservation and conversion properties remain mandatory.
- Re-encryption circumstances remain explicitly non-normative examples.

## Editorial verification

- Private audit details do not defeat verification of migration existence and outcome.
- Encrypted repositories remain usable without Source-Provider-only keys or unintended Destination Provider plaintext access.
- Re-encryption preserves logical Record identity while allowing qualified representation changes.
- Unknown and unsupported schemas remain intact for later migration.
- Schema conversion remains optional, attributable, provenance-preserving and separately approved when lossy.
