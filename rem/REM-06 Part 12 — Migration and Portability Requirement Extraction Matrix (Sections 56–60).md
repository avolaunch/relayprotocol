# REM-06 Part 12 — Migration and Portability Requirement Extraction Matrix (Sections 56–60)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 56–60 of `design-notes/06-migration-and-portability-model.md`.

The source model is the sole normative source for the requirements below. Explanatory wording has been added only to make each requirement independently readable, testable and traceable. Recovery alternatives, retention reasons and policy-dependent deletion qualifications retain their original status.

---

## Extraction scope

This part covers:

56. Migration cancellation
57. Destination failure after activation
58. Residual source data
59. Source-data deletion
60. Migration receipt

Requirement identifiers continue from Part 11, beginning with `REM-06-351`.

---

# 56. Migration cancellation

## REM-06-351 — Controller may cancel before activation

**Source**  
Section 56: “The controller may cancel migration before activation.”

**Requirement**  
The Controller MAY cancel migration before activation.

**Classification**  
Controller permission; cancellation; pre-activation lifecycle.

---

## REM-06-352 — Revoke destination transfer authority on cancellation

**Source**  
Section 56: “Cancellation should: revoke destination transfer authority”.

**Requirement**  
Migration cancellation SHOULD revoke the Destination Provider’s transfer authority.

**Classification**  
Recommended cancellation action; authority revocation; destination access.

---

## REM-06-353 — Handle imported private data according to policy

**Source**  
Section 56: “Cancellation should: delete or quarantine imported private data according to policy”.

**Requirement**  
Migration cancellation SHOULD delete or quarantine imported private data according to the applicable policy.

**Classification**  
Recommended cancellation action; private data; policy compliance.

---

## REM-06-354 — Preserve migration audit records on cancellation

**Source**  
Section 56: “Cancellation should: preserve migration audit records”.

**Requirement**  
Migration cancellation SHOULD preserve migration audit records.

**Classification**  
Recommended cancellation action; audit trail; accountability.

---

## REM-06-355 — Return source repository to normal operation

**Source**  
Section 56: “Cancellation should: return the source repository to normal operation”.

**Requirement**  
Migration cancellation SHOULD return the Source Provider repository to normal operation.

**Classification**  
Recommended cancellation action; source restoration; service continuity.

---

## REM-06-356 — Invalidate temporary migration tokens

**Source**  
Section 56: “Cancellation should: invalidate temporary migration tokens.”

**Requirement**  
Migration cancellation SHOULD invalidate temporary migration tokens.

**Classification**  
Recommended cancellation action; token invalidation; security.

---

## REM-06-357 — Destination cannot retain operational access after cancellation

**Source**  
Section 56: “The destination must not retain operational access after cancellation.”

**Requirement**  
The Destination Provider MUST NOT retain operational access after migration cancellation.

**Classification**  
Cancellation invariant; destination access; authority termination.

---

# 57. Destination failure after activation

## REM-06-358 — Post-activation recovery alternatives

**Source**  
Section 57: if the destination fails shortly after activation, recovery “may use” rollback to source, emergency migration, backup-provider activation or user-held export restoration.

**Requirement**  
If the Destination Provider fails shortly after activation, recovery MAY use rollback to the Source Provider, emergency migration to another provider, authorised backup-provider activation or restoration from a user-held export.

**Classification**  
Qualified recovery alternatives; destination failure; resilience.

**Notes**  
The listed mechanisms are alternatives, and each remains subject to its applicable authority and verification requirements.

---

## REM-06-359 — Source cannot reclaim authority automatically

**Source**  
Section 57: “The source must not automatically reclaim authority without controller or recovery approval.”

**Requirement**  
The Source Provider MUST NOT reclaim operational authority automatically without Controller or Recovery Authority approval.

**Classification**  
Authority control; source limitation; recovery approval.

---

# 58. Residual source data

## REM-06-360 — Residual-retention reasons are non-normative examples

**Source**  
Section 58 states that the Source Provider “may retain data because of” rollback policy, user-selected backup, legal retention, billing dispute, security investigation or technical deletion delay.

**Requirement**  
**Non-normative Example:** residual Source Provider data may be retained because of rollback policy, user-selected backup, legal retention, billing dispute, security investigation or technical deletion delay.

**Classification**  
Non-normative; illustrative retention reasons; residual data.

**Notes**  
The examples do not create an independent right to retain data or override applicable policy and law.

---

## REM-06-361 — Disclose what residual data remains

**Source**  
Section 58: “The user must be informed of: what remains”.

**Requirement**  
The user MUST be informed of what residual data remains with the Source Provider.

**Classification**  
Mandatory residual-data disclosure; scope; transparency.

---

## REM-06-362 — Disclose why residual data remains

**Source**  
Section 58: “The user must be informed of: why it remains”.

**Requirement**  
The user MUST be informed why residual data remains with the Source Provider.

**Classification**  
Mandatory residual-data disclosure; purpose; transparency.

---

## REM-06-363 — Disclose residual retention duration

**Source**  
Section 58: “The user must be informed of: how long it remains”.

**Requirement**  
The user MUST be informed how long residual data is expected to remain with the Source Provider.

**Classification**  
Mandatory residual-data disclosure; retention period; transparency.

---

## REM-06-364 — Disclose residual-data accessibility

**Source**  
Section 58: “The user must be informed of: whether it remains accessible”.

**Requirement**  
The user MUST be informed whether residual Source Provider data remains accessible.

**Classification**  
Mandatory residual-data disclosure; accessibility; security.

---

## REM-06-365 — Disclose residual-data encryption

**Source**  
Section 58: “The user must be informed of: whether it is encrypted”.

**Requirement**  
The user MUST be informed whether residual Source Provider data is encrypted.

**Classification**  
Mandatory residual-data disclosure; encryption; security.

---

## REM-06-366 — Disclose expected deletion time

**Source**  
Section 58: “The user must be informed of: when deletion is expected.”

**Requirement**  
The user MUST be informed when deletion of residual Source Provider data is expected.

**Classification**  
Mandatory residual-data disclosure; deletion schedule; transparency.

---

# 59. Source-data deletion

## REM-06-367 — Delete residual operational copies where permitted and requested

**Source**  
Section 59: “Where permitted and requested, the source should delete residual operational copies after” migration completion, rollback-window expiry, Controller verification and fulfilment of legal obligations.

**Requirement**  
Where permitted and requested, the Source Provider SHOULD delete residual operational copies after migration completion, expiry of the rollback window, Controller verification and fulfilment of applicable legal obligations.

**Classification**  
Conditional recommended deletion; residual data; legal qualification.

---

## REM-06-368 — Source deletion cannot delete destination repository

**Source**  
Section 59: “Deletion of source copies must not delete the destination repository.”

**Requirement**  
Deletion of Source Provider copies MUST NOT delete or invalidate the Destination Provider repository.

**Classification**  
Deletion invariant; destination continuity; repository safety.

---

## REM-06-369 — Minimal migration and audit metadata may be retained

**Source**  
Section 59: “The source may retain minimal migration and audit metadata where necessary.”

**Requirement**  
The Source Provider MAY retain minimal migration and audit metadata where necessary.

**Classification**  
Qualified retention permission; data minimisation; audit metadata.

---

# 60. Migration receipt

## REM-06-370 — Controller receives a Migration Receipt

**Source**  
Section 60: “The controller should receive a Migration Receipt.”

**Requirement**  
The Controller SHOULD receive a Migration Receipt.

**Classification**  
Recommended migration artefact; controller record; accountability.

---

## REM-06-371 — Receipt includes migration identifier

**Source**  
Section 60: “The receipt should include: migration identifier”.

**Requirement**  
The Migration Receipt SHOULD include the migration identifier.

**Classification**  
Recommended receipt field; migration identity; traceability.

---

## REM-06-372 — Receipt includes source and destination providers

**Source**  
Section 60: “The receipt should include: source and destination providers”.

**Requirement**  
The Migration Receipt SHOULD identify the Source Provider and Destination Provider.

**Classification**  
Recommended receipt field; provider provenance; accountability.

---

## REM-06-373 — Receipt includes migration scope

**Source**  
Section 60: “The receipt should include: scope”.

**Requirement**  
The Migration Receipt SHOULD include the authorised migration scope.

**Classification**  
Recommended receipt field; scope; authority boundary.

---

## REM-06-374 — Receipt includes initial snapshot head

**Source**  
Section 60: “The receipt should include: initial snapshot head”.

**Requirement**  
The Migration Receipt SHOULD include the initial Migration Snapshot Repository Head.

**Classification**  
Recommended receipt field; snapshot; repository history.

---

## REM-06-375 — Receipt includes final migrated head

**Source**  
Section 60: “The receipt should include: final migrated head”.

**Requirement**  
The Migration Receipt SHOULD include the final migrated Repository Head.

**Classification**  
Recommended receipt field; final state; repository history.

---

## REM-06-376 — Receipt includes activation time

**Source**  
Section 60: “The receipt should include: activation time”.

**Requirement**  
The Migration Receipt SHOULD include the activation time.

**Classification**  
Recommended receipt field; activation; temporal provenance.

---

## REM-06-377 — Receipt includes verification result

**Source**  
Section 60: “The receipt should include: verification result”.

**Requirement**  
The Migration Receipt SHOULD include the verification result.

**Classification**  
Recommended receipt field; verification; migration outcome.

---

## REM-06-378 — Receipt includes unsupported items

**Source**  
Section 60: “The receipt should include: unsupported items”.

**Requirement**  
The Migration Receipt SHOULD identify unsupported items.

**Classification**  
Recommended receipt field; compatibility limitation; transparency.

---

## REM-06-379 — Receipt includes grants continued

**Source**  
Section 60: “The receipt should include: grants continued”.

**Requirement**  
The Migration Receipt SHOULD identify Permission Grants that continued after migration.

**Classification**  
Recommended receipt field; Permission Grants; application continuity.

---

## REM-06-380 — Receipt includes grants requiring re-authorisation

**Source**  
Section 60: “The receipt should include: grants requiring re-authorisation”.

**Requirement**  
The Migration Receipt SHOULD identify Permission Grants requiring re-authorisation.

**Classification**  
Recommended receipt field; Permission Grants; re-authorisation.

---

## REM-06-381 — Receipt includes residual source-data policy

**Source**  
Section 60: “The receipt should include: residual source-data policy”.

**Requirement**  
The Migration Receipt SHOULD include the applicable residual Source Provider data policy.

**Classification**  
Recommended receipt field; residual data; policy transparency.

---

## REM-06-382 — Receipt includes destination signature

**Source**  
Section 60: “The receipt should include: destination signature”.

**Requirement**  
The Migration Receipt SHOULD include the Destination Provider’s signature.

**Classification**  
Recommended receipt field; signature; destination accountability.

---

## REM-06-383 — Receipt includes Controller approval

**Source**  
Section 60: “The receipt should include: controller approval.”

**Requirement**  
The Migration Receipt SHOULD include evidence of Controller approval.

**Classification**  
Recommended receipt field; controller authority; approval evidence.

---

## REM-06-384 — Receipt evidences moved scope and authority-change time

**Source**  
Section 60: “The receipt provides evidence of what was moved and when authority changed.”

**Requirement**  
The Migration Receipt MUST provide evidence of what was moved and when operational authority changed.

**Classification**  
Receipt purpose; migration evidence; authority transition.

---

# Editorial QA record

## Scope verification

- Source content was limited to Sections 56–60 of `design-notes/06-migration-and-portability-model.md`.
- Section 61 and later audit-trail requirements were excluded as independent requirements.
- Destination-failure recovery alternatives and residual-retention reasons retain their qualified or non-normative status.

## Numbering verification

- Previous final requirement: `REM-06-350`.
- First requirement in this part: `REM-06-351`.
- Final requirement in this part: `REM-06-384`.
- Requirement identifiers are continuous, unique and ordered according to the source sections.

## Traceability verification

- Every requirement contains **Source**, **Requirement** and **Classification**.
- Cancellation actions, residual disclosures and receipt fields were extracted separately because each is independently verifiable.
- Notes preserve policy, legal, authority and alternative-recovery qualifications.

## Normative-language verification

- Controller cancellation and post-failure recovery remain `MAY` permissions.
- Cancellation cleanup and Receipt fields introduced by “should” remain `SHOULD` requirements.
- Destination access termination and residual-data disclosures remain mandatory.
- Source deletion retains “where permitted and requested” and applicable legal conditions.
- Example retention reasons remain explicitly non-normative.

## Editorial verification

- Cancellation terminates destination operational access while preserving audit evidence.
- Source authority cannot return automatically after destination failure.
- Residual data remains fully disclosed and policy-governed.
- Source deletion cannot affect the destination repository.
- Migration Receipts provide traceable evidence of moved scope and authority transition.
