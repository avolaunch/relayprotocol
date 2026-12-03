# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 26 — Migration Receipt

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the Migration Receipt, its recommended contents and its mandatory evidentiary outcome.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Section 60 and verified REM-06 entries `REM-06-370` through `REM-06-384`.

Each receipt field remains separately catalogued because each is independently verifiable.

---

# 3. Requirements

---

## REL-MIG-332

### Title

Controller Receives Migration Receipt

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The Controller **SHOULD** receive a Migration Receipt.

### Rationale

The receipt gives the Controller a durable record of migration scope, verification and authority transition.

### Source

- REM-06-370
- `design-notes/06-migration-and-portability-model.md`, Section 60

### Related Invariants

- CI-07
- CI-12
- AI-01

---

## REL-MIG-333

### Title

Receipt Includes Migration Identifier

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The Migration Receipt **SHOULD** include the migration identifier.

### Rationale

The identifier links the receipt to the migration lifecycle and its related evidence.

### Source

- REM-06-371
- `design-notes/06-migration-and-portability-model.md`, Section 60

### Related Invariants

- CI-07
- CI-12
- AI-04

---

## REL-MIG-334

### Title

Receipt Identifies Source And Destination Providers

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The Migration Receipt **SHOULD** identify the Source Provider and Destination Provider.

### Rationale

Provider identification records the parties on each side of the authority transition.

### Source

- REM-06-372
- `design-notes/06-migration-and-portability-model.md`, Section 60

### Related Invariants

- CI-07
- CI-12
- AI-04

---

## REL-MIG-335

### Title

Receipt Includes Authorised Migration Scope

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The Migration Receipt **SHOULD** include the authorised migration scope.

### Rationale

Scope records what the migration was authorised to move and constrains interpretation of the receipt.

### Source

- REM-06-373
- `design-notes/06-migration-and-portability-model.md`, Section 60

### Related Invariants

- CI-03
- CI-04
- AI-01

---

## REL-MIG-336

### Title

Receipt Includes Initial Snapshot Head

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The Migration Receipt **SHOULD** include the initial Migration Snapshot Repository Head.

### Rationale

The initial head establishes the verified repository boundary from which transfer began.

### Source

- REM-06-374
- `design-notes/06-migration-and-portability-model.md`, Section 60

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-337

### Title

Receipt Includes Final Migrated Head

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The Migration Receipt **SHOULD** include the final migrated Repository Head.

### Rationale

The final head identifies the repository state accepted at migration completion.

### Source

- REM-06-375
- `design-notes/06-migration-and-portability-model.md`, Section 60

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-338

### Title

Receipt Includes Activation Time

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The Migration Receipt **SHOULD** include the activation time.

### Rationale

Activation time records when operational authority changed to the destination.

### Source

- REM-06-376
- `design-notes/06-migration-and-portability-model.md`, Section 60

### Related Invariants

- CI-07
- CI-12
- AI-04

---

## REL-MIG-339

### Title

Receipt Includes Verification Result

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The Migration Receipt **SHOULD** include the verification result.

### Rationale

The result records whether the migrated state satisfied the applicable verification controls.

### Source

- REM-06-377
- `design-notes/06-migration-and-portability-model.md`, Section 60

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-340

### Title

Receipt Identifies Unsupported Items

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The Migration Receipt **SHOULD** identify unsupported items.

### Rationale

Unsupported-item disclosure prevents the receipt from implying complete compatibility or transfer.

### Source

- REM-06-378
- `design-notes/06-migration-and-portability-model.md`, Section 60

### Related Invariants

- CI-03
- CI-11
- CI-12

---

## REL-MIG-341

### Title

Receipt Identifies Continued Permission Grants

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The Migration Receipt **SHOULD** identify Permission Grants that continued after migration.

### Rationale

Continued-grant identification records which delegated authorities remained active across the transition.

### Source

- REM-06-379
- `design-notes/06-migration-and-portability-model.md`, Section 60

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-MIG-342

### Title

Receipt Identifies Grants Requiring Re-authorisation

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The Migration Receipt **SHOULD** identify Permission Grants requiring re-authorisation.

### Rationale

Re-authorisation disclosure identifies delegated access that did not continue automatically.

### Source

- REM-06-380
- `design-notes/06-migration-and-portability-model.md`, Section 60

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-MIG-343

### Title

Receipt Includes Residual Source-data Policy

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The Migration Receipt **SHOULD** include the applicable residual Source Provider data policy.

### Rationale

The policy records how source-held copies remain governed after migration.

### Source

- REM-06-381
- `design-notes/06-migration-and-portability-model.md`, Section 60

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-MIG-344

### Title

Receipt Includes Destination Signature

**Level:** Authority

**Normative Keyword:** **SHOULD**

### Statement

The Migration Receipt **SHOULD** include the Destination Provider's signature.

### Rationale

The signature makes the destination's receipt assertions attributable and verifiable.

### Source

- REM-06-382
- `design-notes/06-migration-and-portability-model.md`, Section 60

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-345

### Title

Receipt Includes Controller Approval

**Level:** Authority

**Normative Keyword:** **SHOULD**

### Statement

The Migration Receipt **SHOULD** include evidence of Controller approval.

### Rationale

Approval evidence links the completed authority transition to the Controller's decision.

### Source

- REM-06-383
- `design-notes/06-migration-and-portability-model.md`, Section 60

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-346

### Title

Receipt Evidences Moved Scope And Authority-change Time

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

The Migration Receipt **MUST** provide evidence of what was moved and when operational authority changed.

### Rationale

This mandatory outcome makes the receipt an evidentiary record rather than merely a recommended field container.

### Source

- REM-06-384
- `design-notes/06-migration-and-portability-model.md`, Section 60

### Related Invariants

- CI-03
- CI-07
- AI-01

---

# 4. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-370`–`REM-06-384`.
- All fifteen entries are represented.
- Section 61 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-331`.
- Current range: `REL-MIG-332`–`REL-MIG-346`.
- The fifteen identifiers are continuous and unique.

### Normative-strength verification

- Receipt delivery and each listed field retain `SHOULD`.
- Evidence of moved scope and authority-change time retains `MUST`.
- No recommended field is promoted to mandatory status.

### Traceability verification

Every requirement cites its verified REM-06 entry and source section. Each independently verifiable field remains separately catalogued.

---

# Editorial Review Notes

Part 26 defines a traceable Migration Receipt without strengthening recommended fields, while requiring the receipt to evidence moved scope and the time operational authority changed.

This part is ready for founder review and later canonical assembly.
