# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 4 — Migration Initiation, Capability Declaration and Compatibility Assessment

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the checks and disclosures required before repository transfer begins.

It covers Controller-led initiation, Destination Provider capability declaration, compatibility assessment, warnings, preservation of unsupported information and the prohibition on broad pre-approval destination access.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Sections 11–13 and verified REM-06 entries `REM-06-073` through `REM-06-100`.

Two explicitly non-normative examples are accounted for without generating catalogue identifiers. Section 14 and later authorisation-strength requirements are deferred.

---

# 3. Requirements

---

## REL-MIG-058

### Title

Controller Initiates Migration By Destination Selection Or Authorisation

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A migration **MUST** begin through the Controller’s selection or authorisation of a Destination Provider.

### Rationale

Controller selection or authorisation establishes the approved Destination Provider before migration activity begins.

### Source

- REM-06-073
- `design-notes/06-migration-and-portability-model.md`, Section 11

### Related Invariants

- CI-02
- CI-06
- AI-04

---

## REL-MIG-059

### Title

Destination Identity Verification During Initiation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The migration-initiation process **SHOULD** include verification of the Destination Provider’s identity.

### Rationale

Including destination identity verification during initiation during initiation exposes migration feasibility and consequences before broad access or transfer begins.

### Source

- REM-06-074
- `design-notes/06-migration-and-portability-model.md`, Section 11

### Related Invariants

- CI-03
- CI-08
- AI-04

---

## REL-MIG-060

### Title

Destination Capability Check During Initiation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The migration-initiation process **SHOULD** include a check of the Destination Provider’s capabilities.

### Rationale

Including destination capability check during initiation during initiation exposes migration feasibility and consequences before broad access or transfer begins.

### Source

- REM-06-075
- `design-notes/06-migration-and-portability-model.md`, Section 11

### Related Invariants

- CI-03
- CI-08
- AI-04

---

## REL-MIG-061

### Title

Migration Scope Review During Initiation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The migration-initiation process **SHOULD** include review of the proposed migration scope.

### Rationale

Including migration scope review during initiation during initiation exposes migration feasibility and consequences before broad access or transfer begins.

### Source

- REM-06-076
- `design-notes/06-migration-and-portability-model.md`, Section 11

### Related Invariants

- CI-03
- CI-08
- AI-04

---

## REL-MIG-062

### Title

Storage And Feature Compatibility Check

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The migration-initiation process **SHOULD** include a storage and feature compatibility check.

### Rationale

Including storage and feature compatibility check during initiation exposes migration feasibility and consequences before broad access or transfer begins.

### Source

- REM-06-077
- `design-notes/06-migration-and-portability-model.md`, Section 11

### Related Invariants

- CI-03
- CI-08
- AI-04

---

## REL-MIG-063

### Title

Transfer-size Estimate

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The migration-initiation process **SHOULD** include an estimate of the migration transfer size.

### Rationale

Including transfer-size estimate during initiation exposes migration feasibility and consequences before broad access or transfer begins.

### Source

- REM-06-078
- `design-notes/06-migration-and-portability-model.md`, Section 11

### Related Invariants

- CI-03
- CI-08
- AI-04

---

## REL-MIG-064

### Title

Unsupported-schema Warning

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The migration-initiation process **SHOULD** warn the Controller about schemas unsupported by the Destination Provider.

### Rationale

Including unsupported-schema warning during initiation exposes migration feasibility and consequences before broad access or transfer begins.

### Source

- REM-06-079
- `design-notes/06-migration-and-portability-model.md`, Section 11

### Related Invariants

- CI-03
- CI-08
- AI-04

---

## REL-MIG-065

### Title

Private-data Handling Review

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The migration-initiation process **SHOULD** include review of how private data will be handled.

### Rationale

Including private-data handling review during initiation exposes migration feasibility and consequences before broad access or transfer begins.

### Source

- REM-06-080
- `design-notes/06-migration-and-portability-model.md`, Section 11

### Related Invariants

- CI-03
- CI-08
- AI-04

---

## REL-MIG-066

### Title

Residual-data Policy Review

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The migration-initiation process **SHOULD** identify and review the applicable residual-data policy.

### Rationale

Including residual-data policy review during initiation exposes migration feasibility and consequences before broad access or transfer begins.

### Source

- REM-06-081
- `design-notes/06-migration-and-portability-model.md`, Section 11

### Related Invariants

- CI-03
- CI-08
- AI-04

---

## REL-MIG-067

### Title

Application-continuity Options

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The migration-initiation process **SHOULD** identify available application-continuity options.

### Rationale

Including application-continuity options during initiation exposes migration feasibility and consequences before broad access or transfer begins.

### Source

- REM-06-082
- `design-notes/06-migration-and-portability-model.md`, Section 11

### Related Invariants

- CI-03
- CI-08
- AI-04

---

## REL-MIG-068

### Title

No Broad Destination Access Before Approval

**Level:** Compliance

**Normative Keyword:** **MUST NOT**

### Statement

The Destination Provider **MUST NOT** receive broad access to the Relay environment before the Controller approves the migration request.

### Rationale

Broad pre-approval access would allow the Destination Provider to inspect or act beyond Controller-authorised authority.

### Source

- REM-06-083
- `design-notes/06-migration-and-portability-model.md`, Section 11

### Related Invariants

- CI-02
- CI-06
- AI-04

---

## REL-MIG-069

### Title

Pre-migration Capability Declaration

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Before migration, the Destination Provider **SHOULD** declare its relevant capabilities.

### Rationale

A capability declaration gives the Controller and Source Provider a basis for evaluating whether the proposed destination can preserve required behaviour.

### Source

- REM-06-084
- `design-notes/06-migration-and-portability-model.md`, Section 12

### Related Invariants

- CI-03
- CI-08
- AI-04

---

## REL-MIG-070

### Title

Warning Where Operational Behaviour Cannot Be Fully Preserved

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

The Controller **MUST** be warned wherever the Destination Provider cannot fully preserve operational behaviour within the proposed migration scope.

### Rationale

A warning makes unavoidable behaviour loss visible before the Controller commits to migration.

### Source

- REM-06-086
- `design-notes/06-migration-and-portability-model.md`, Section 12

### Related Invariants

- CI-08
- AI-04
- AI-10

---

## REL-MIG-071

### Title

Preservation Without Display Or Interpretation

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Destination Provider **MAY** preserve unsupported records without displaying or interpreting them.

### Rationale

Preservation without interpretation allows valid but unsupported records to survive migration without falsely claiming full destination support.

### Source

- REM-06-087
- `design-notes/06-migration-and-portability-model.md`, Section 12

### Related Invariants

- CI-09
- AI-04

---

## REL-MIG-072

### Title

Protocol-version Compatibility Evaluation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Before transfer begins, the Destination Provider **SHOULD** evaluate protocol-version compatibility.

### Rationale

Evaluating protocol-version compatibility before transfer identifies compatibility limits while the Controller can still revise or cancel the migration.

### Source

- REM-06-088
- `design-notes/06-migration-and-portability-model.md`, Section 13

### Related Invariants

- CI-03
- CI-08
- AI-04

---

## REL-MIG-073

### Title

Repository-size Evaluation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Before transfer begins, the Destination Provider **SHOULD** evaluate repository size.

### Rationale

Evaluating repository-size before transfer identifies compatibility limits while the Controller can still revise or cancel the migration.

### Source

- REM-06-089
- `design-notes/06-migration-and-portability-model.md`, Section 13

### Related Invariants

- CI-03
- CI-08
- AI-04

---

## REL-MIG-074

### Title

Commit-history Support Evaluation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Before transfer begins, the Destination Provider **SHOULD** evaluate its support for the repository’s commit history.

### Rationale

Evaluating commit-history support before transfer identifies compatibility limits while the Controller can still revise or cancel the migration.

### Source

- REM-06-090
- `design-notes/06-migration-and-portability-model.md`, Section 13

### Related Invariants

- CI-03
- CI-08
- AI-04

---

## REL-MIG-075

### Title

Blob Media-type Evaluation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Before transfer begins, the Destination Provider **SHOULD** evaluate the blob media types within the migration scope.

### Rationale

Evaluating blob media-type before transfer identifies compatibility limits while the Controller can still revise or cancel the migration.

### Source

- REM-06-091
- `design-notes/06-migration-and-portability-model.md`, Section 13

### Related Invariants

- CI-03
- CI-08
- AI-04

---

## REL-MIG-076

### Title

Encryption-requirement Evaluation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Before transfer begins, the Destination Provider **SHOULD** evaluate applicable encryption requirements.

### Rationale

Evaluating encryption-requirement before transfer identifies compatibility limits while the Controller can still revise or cancel the migration.

### Source

- REM-06-092
- `design-notes/06-migration-and-portability-model.md`, Section 13

### Related Invariants

- CI-03
- CI-08
- AI-04

---

## REL-MIG-077

### Title

Schema-preservation Evaluation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Before transfer begins, the Destination Provider **SHOULD** evaluate whether it can preserve the schemas and schema-governed data within scope.

### Rationale

Evaluating schema-preservation before transfer identifies compatibility limits while the Controller can still revise or cancel the migration.

### Source

- REM-06-093
- `design-notes/06-migration-and-portability-model.md`, Section 13

### Related Invariants

- CI-09
- AI-04

---

## REL-MIG-078

### Title

Private-record Support Evaluation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Before transfer begins, the Destination Provider **SHOULD** evaluate its support for private records within scope.

### Rationale

Evaluating private-record support before transfer identifies compatibility limits while the Controller can still revise or cancel the migration.

### Source

- REM-06-094
- `design-notes/06-migration-and-portability-model.md`, Section 13

### Related Invariants

- CI-03
- CI-08
- AI-04

---

## REL-MIG-079

### Title

Application-grant Compatibility Evaluation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Before transfer begins, the Destination Provider **SHOULD** evaluate application-grant compatibility.

### Rationale

Evaluating application-grant compatibility before transfer identifies compatibility limits while the Controller can still revise or cancel the migration.

### Source

- REM-06-095
- `design-notes/06-migration-and-portability-model.md`, Section 13

### Related Invariants

- CI-03
- CI-08
- AI-04

---

## REL-MIG-080

### Title

Event-subscription Support Evaluation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Before transfer begins, the Destination Provider **SHOULD** evaluate its support for event subscriptions within scope.

### Rationale

Evaluating event-subscription support before transfer identifies compatibility limits while the Controller can still revise or cancel the migration.

### Source

- REM-06-096
- `design-notes/06-migration-and-portability-model.md`, Section 13

### Related Invariants

- CI-03
- CI-08
- AI-04

---

## REL-MIG-081

### Title

Recovery-configuration Evaluation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Before transfer begins, the Destination Provider **SHOULD** evaluate the applicable recovery configuration.

### Rationale

Evaluating recovery-configuration before transfer identifies compatibility limits while the Controller can still revise or cancel the migration.

### Source

- REM-06-097
- `design-notes/06-migration-and-portability-model.md`, Section 13

### Related Invariants

- CI-03
- CI-08
- AI-04

---

## REL-MIG-082

### Title

Unsupported Information Must Not Be Silently Discarded

**Level:** Compliance

**Normative Keyword:** **MUST NOT**

### Statement

A migration **MUST NOT** silently discard unsupported information.

### Rationale

Silent discard would conceal data loss and defeat both portability and trustworthy verification.

### Source

- REM-06-098
- `design-notes/06-migration-and-portability-model.md`, Section 13

### Related Invariants

- CI-09
- AI-04

---

## REL-MIG-083

### Title

Clear Compatibility Result

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The user **SHOULD** receive a clear compatibility result before transfer proceeds.

### Rationale

A clear result allows the user to decide whether limitations, conversion or separate services are acceptable before transfer.

### Source

- REM-06-099
- `design-notes/06-migration-and-portability-model.md`, Section 13

### Related Invariants

- CI-08
- AI-04
- AI-10

---

# 4. Non-Normative Accounting

## REM-06-085 — Capability-declaration example

The Section 12 JSON object remains a **non-normative example**. It generates no `REL-MIG` identifier and does not make its illustrative field set exhaustive.

## REM-06-100 — Compatibility-result categories

The Section 13 category list remains a **non-normative example**. It generates no `REL-MIG` identifier and does not prevent compatible implementations from using other clear result vocabularies.

---

# 5. Consolidation and Traceability Record

No normative consolidation is performed in this part. Each normative REM entry maps one-to-one to a catalogue requirement.

All identifiers from `REM-06-073` through `REM-06-100` are represented either by a `REL-MIG` Source field or explicit non-normative accounting.

---

# 6. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-073`–`REM-06-100`.
- All 28 REM entries are accounted for.
- Section 14 is excluded.

### Numbering verification

- Previous final catalogue identifier: `REL-MIG-057`.
- Current range: `REL-MIG-058`–`REL-MIG-083`.
- The 26 catalogue identifiers are continuous and unique.

### Normative-strength verification

- Controller initiation and access prohibitions retain `MUST` or `MUST NOT`.
- Initiation checks, capability declaration and compatibility evaluations retain `SHOULD`.
- Preservation without display or interpretation remains `MAY`.
- Unsupported information remains protected by `MUST NOT`.
- Both source examples remain non-normative.

### Traceability verification

Every catalogue requirement cites its verified REM-06 entry and authoritative source section. No later-section requirement is imported.

---

# Editorial Review Notes

Part 4 ensures that the Controller receives capability, compatibility and data-loss information before transfer, while the Destination Provider receives no broad authority merely because it is being evaluated.

This part is ready for founder review and later canonical assembly.

