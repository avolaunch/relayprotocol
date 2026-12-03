# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 22 — Split-brain and Canonical-branch Resolution

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines migration split-brain detection, evidence preservation, fork investigation and explicit canonical-branch resolution.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Sections 51–53 and verified REM-06 entries `REM-06-323` through `REM-06-339`.

The migration-fork diagram remains a non-normative illustration.

---

# 3. Requirements

---

## REL-MIG-288

### Title

Split-brain Migration Definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

An implementation **MUST** identify a condition in which both the Source Provider and Destination Provider believe they are authoritative and accept writes as a split-brain migration condition.

### Rationale

A defined condition allows conflicting authority to trigger mandatory containment and resolution controls.

### Source

- REM-06-323
- `design-notes/06-migration-and-portability-model.md`, Section 51

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-289

### Title

Split Brain May Produce Conflicting Histories

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A split-brain migration **MAY** produce conflicting repository histories.

### Rationale

The consequence recognises that dual write acceptance can create divergent branches requiring explicit resolution.

### Source

- REM-06-324
- `design-notes/06-migration-and-portability-model.md`, Section 51

### Related Invariants

- CI-03
- CI-07
- AI-04

---

## REL-MIG-290

### Title

Detect Differing Repository Heads

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

The protocol **MUST** detect differing Repository Heads during migration.

### Rationale

Head divergence is direct evidence that source and destination no longer share one canonical history.

### Source

- REM-06-325
- `design-notes/06-migration-and-portability-model.md`, Section 51

### Related Invariants

- CI-03
- CI-07
- AI-04

---

## REL-MIG-291

### Title

Stop Automatic Write Acceptance Where Possible

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

When a split-brain condition is detected, the protocol **MUST** stop automatic write acceptance where possible.

### Rationale

Write suspension limits further divergence while retaining the source feasibility qualification.

### Source

- REM-06-326
- `design-notes/06-migration-and-portability-model.md`, Section 51

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-292

### Title

Identify Last Common Commit

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

The protocol **MUST** identify the last common commit between conflicting repository histories.

### Rationale

The common commit establishes the verified divergence boundary for investigation and reconciliation.

### Source

- REM-06-327
- `design-notes/06-migration-and-portability-model.md`, Section 51

### Related Invariants

- CI-03
- CI-07
- AI-04

---

## REL-MIG-293

### Title

Require Explicit Controller Resolution

**Level:** Authority

**Normative Keyword:** **MUST**

### Statement

The protocol **MUST** require explicit Controller resolution of a split-brain migration condition.

### Rationale

Conflicting canonical claims require an attributable authority decision rather than an implicit provider choice.

### Source

- REM-06-328
- `design-notes/06-migration-and-portability-model.md`, Section 51

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-294

### Title

Preserve Evidence Of Both Branches

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

The protocol **MUST** preserve evidence of both conflicting branches.

### Rationale

Evidence preservation supports authority analysis, compromise investigation and accountable resolution.

### Source

- REM-06-329
- `design-notes/06-migration-and-portability-model.md`, Section 51

### Related Invariants

- CI-03
- CI-07
- AI-04

---

## REL-MIG-295

### Title

Silent Last-write-wins Is Prohibited

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

The protocol **MUST NOT** use silent last-write-wins resolution for a migration split brain.

### Rationale

Silent collapse could discard valid actions and conceal the authority conflict that produced divergence.

### Source

- REM-06-330
- `design-notes/06-migration-and-portability-model.md`, Section 51

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-296

### Title

Fork Branches May Reference Common Commit

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Conflicting migration-fork branches **MAY** reference the same last common commit.

### Rationale

A shared parent identifies the point from which independently accepted writes diverged.

### Source

- REM-06-332
- `design-notes/06-migration-and-portability-model.md`, Section 52

### Related Invariants

- CI-03
- CI-07
- AI-04

---

## REL-MIG-297

### Title

Provider Claim Alone Cannot Discard Branch

**Level:** Authority

**Normative Keyword:** **MUST NOT**

### Statement

A conflicting branch **MUST NOT** be discarded automatically merely because one provider claims authority.

### Rationale

Provider assertion alone cannot replace verification of actual write authority or justify destroying evidence.

### Source

- REM-06-333
- `design-notes/06-migration-and-portability-model.md`, Section 52

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-298

### Title

Determine Valid Write Authority

**Level:** Authority

**Normative Keyword:** **MUST**

### Statement

Migration-fork resolution **MUST** determine which provider had valid write authority for the conflicting commits.

### Rationale

Canonical resolution depends on the authority under which each conflicting write was accepted.

### Source

- REM-06-334
- `design-notes/06-migration-and-portability-model.md`, Section 52

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-299

### Title

Determine Whether Branch Followed Activation

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Migration-fork resolution **MUST** determine whether either branch was created after activation.

### Rationale

Activation timing helps establish which provider held operational authority for later commits.

### Source

- REM-06-335
- `design-notes/06-migration-and-portability-model.md`, Section 52

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-300

### Title

Determine Whether Compromise Occurred

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Migration-fork resolution **MUST** determine whether a security compromise occurred.

### Rationale

Compromise may affect the validity of commits, keys and authority evidence on either branch.

### Source

- REM-06-336
- `design-notes/06-migration-and-portability-model.md`, Section 52

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-301

### Title

Determine Whether Records Can Be Reconciled

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Migration-fork resolution **MUST** determine whether records from the conflicting branches can be reconciled.

### Rationale

Reconciliation analysis preserves valid actions where possible without silently treating one whole branch as canonical.

### Source

- REM-06-337
- `design-notes/06-migration-and-portability-model.md`, Section 52

### Related Invariants

- CI-03
- CI-07
- AI-04

---

## REL-MIG-302

### Title

Signed Controller Branch Resolution

**Level:** Authority

**Normative Keyword:** **MAY**

### Statement

The Controller **MAY** issue a signed resolution identifying the selected canonical branch, invalidated commits, reconciled records, effective Repository Head, reason and recovery or security actions taken.

### Rationale

A signed, detailed decision provides attributable evidence of the canonical resolution and its consequences.

### Source

- REM-06-338
- `design-notes/06-migration-and-portability-model.md`, Section 53

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-303

### Title

Reconciled Commit For Valid Actions On Both Branches

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Where both branches contain valid user actions, a new reconciled commit **MAY** be created.

### Rationale

A reconciled commit can preserve valid actions from both branches under the explicit resolution outcome.

### Source

- REM-06-339
- `design-notes/06-migration-and-portability-model.md`, Section 53

### Related Invariants

- CI-03
- CI-07
- AI-04

---

# 4. Non-Normative Accounting

## REM-06-331 — Migration-fork diagram

The diagram showing distinct source and destination commits with a common parent remains a **non-normative example**. It illustrates a possible fork shape and generates no catalogue identifier.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-323`–`REM-06-339`.
- All seventeen entries are represented or explicitly accounted for.
- Section 54 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-287`.
- Current range: `REL-MIG-288`–`REL-MIG-303`.
- The sixteen identifiers are continuous and unique.

### Normative-strength verification

- Detection, containment, evidence and investigation duties retain `MUST`.
- Silent last-write-wins and branch discard based only on a provider claim retain `MUST NOT`.
- Conflict consequences, fork structure, signed resolution and reconciliation retain `MAY`.
- Write suspension retains “where possible”.
- The fork diagram remains explicitly non-normative.

### Traceability verification

Every normative requirement cites its verified REM-06 entry and source section. The diagram remains outside normative numbering.

---

# Editorial Review Notes

Part 22 requires split-brain histories to be detected, contained, preserved and explicitly resolved through authority and reconciliation analysis rather than silently collapsed.

This part is ready for founder review and later canonical assembly.
