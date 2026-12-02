# REM-06 Part 11 — Migration and Portability Requirement Extraction Matrix (Sections 51–55)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 51–55 of `design-notes/06-migration-and-portability-model.md`.

The source model is the sole normative source for the requirements below. Explanatory wording has been added only to make each requirement independently readable, testable and traceable. Fork diagrams, rollback reasons and optional controller resolutions retain their original status.

---

## Extraction scope

This part covers:

51. Split-brain migration
52. Migration fork
53. Canonical branch resolution
54. Rollback
55. Cutover rollback window

Requirement identifiers continue from Part 10, beginning with `REM-06-323`.

---

# 51. Split-brain migration

## REM-06-323 — Split-brain migration definition

**Source**  
Section 51: “A split-brain condition occurs when both source and destination believe they are authoritative and accept writes.”

**Requirement**  
An implementation MUST identify a condition in which both the Source Provider and Destination Provider believe they are authoritative and accept writes as a split-brain migration condition.

**Classification**  
Condition definition; split brain; conflicting authority.

---

## REM-06-324 — Split brain may produce conflicting histories

**Source**  
Section 51: “This may produce conflicting repository histories.”

**Requirement**  
A split-brain migration MAY produce conflicting repository histories.

**Classification**  
Qualified consequence; repository conflict; split brain.

---

## REM-06-325 — Detect differing Repository Heads

**Source**  
Section 51: “The protocol must: detect differing heads”.

**Requirement**  
The protocol MUST detect differing Repository Heads during migration.

**Classification**  
Split-brain control; conflict detection; Repository Head.

---

## REM-06-326 — Stop automatic write acceptance where possible

**Source**  
Section 51: “The protocol must: stop automatic write acceptance where possible”.

**Requirement**  
When a split-brain condition is detected, the protocol MUST stop automatic write acceptance where possible.

**Classification**  
Split-brain control; write suspension; feasibility qualification.

---

## REM-06-327 — Identify last common commit

**Source**  
Section 51: “The protocol must: identify the last common commit”.

**Requirement**  
The protocol MUST identify the last common commit between conflicting repository histories.

**Classification**  
Split-brain control; common ancestor; commit history.

---

## REM-06-328 — Require explicit Controller resolution

**Source**  
Section 51: “The protocol must: require explicit controller resolution”.

**Requirement**  
The protocol MUST require explicit Controller resolution of a split-brain migration condition.

**Classification**  
Split-brain control; controller authority; explicit resolution.

---

## REM-06-329 — Preserve evidence of both branches

**Source**  
Section 51: “The protocol must: preserve evidence of both branches.”

**Requirement**  
The protocol MUST preserve evidence of both conflicting branches.

**Classification**  
Split-brain control; evidence preservation; auditability.

---

## REM-06-330 — Silent last-write-wins is prohibited

**Source**  
Section 51: “Silent last-write-wins resolution is not acceptable.”

**Requirement**  
The protocol MUST NOT use silent last-write-wins resolution for a migration split brain.

**Classification**  
Conflict-resolution prohibition; transparency; canonical history.

---

# 52. Migration fork

## REM-06-331 — Migration-fork diagram is non-normative

**Source**  
Section 52 introduces a diagram in which Source Commit B and Destination Commit C both follow Commit A with “may look like”.

**Requirement**  
**Non-normative Example:** a migration fork may contain distinct Source Provider and Destination Provider commits that share a common parent commit.

**Classification**  
Non-normative; illustrative fork; repository history.

---

## REM-06-332 — Fork branches may reference a common commit

**Source**  
Section 52: “Both B and C reference A.”

**Requirement**  
Conflicting migration-fork branches MAY reference the same last common commit.

**Classification**  
Qualified fork structure; common ancestor; repository history.

---

## REM-06-333 — Provider claim alone cannot discard a branch

**Source**  
Section 52: “Neither may automatically be discarded merely because one provider claims authority.”

**Requirement**  
A conflicting branch MUST NOT be discarded automatically merely because one provider claims authority.

**Classification**  
Evidence preservation; authority claim limitation; fork resolution.

---

## REM-06-334 — Determine valid write authority

**Source**  
Section 52: “Resolution must determine: which provider had valid write authority”.

**Requirement**  
Migration-fork resolution MUST determine which provider had valid write authority for the conflicting commits.

**Classification**  
Fork resolution; write authority; verification.

---

## REM-06-335 — Determine whether branch followed activation

**Source**  
Section 52: “Resolution must determine: whether one branch was created after activation”.

**Requirement**  
Migration-fork resolution MUST determine whether either branch was created after activation.

**Classification**  
Fork resolution; activation timing; authority boundary.

---

## REM-06-336 — Determine whether compromise occurred

**Source**  
Section 52: “Resolution must determine: whether a compromise occurred”.

**Requirement**  
Migration-fork resolution MUST determine whether a security compromise occurred.

**Classification**  
Fork resolution; security investigation; compromise detection.

---

## REM-06-337 — Determine whether records can be reconciled

**Source**  
Section 52: “Resolution must determine: whether records can be reconciled.”

**Requirement**  
Migration-fork resolution MUST determine whether records from the conflicting branches can be reconciled.

**Classification**  
Fork resolution; record reconciliation; canonical state.

---

# 53. Canonical branch resolution

## REM-06-338 — Signed Controller branch resolution

**Source**  
Section 53: “The controller may issue a signed resolution identifying” branch-resolution information.

**Requirement**  
The Controller MAY issue a signed resolution identifying the selected canonical branch, invalidated commits, reconciled records, effective Repository Head, reason and recovery or security actions taken.

**Classification**  
Controller permission; signed resolution; canonical branch.

---

## REM-06-339 — Reconciled commit where both branches contain valid actions

**Source**  
Section 53: “Where both branches contain valid user actions, a new reconciled commit may be created.”

**Requirement**  
Where both branches contain valid user actions, a new reconciled commit MAY be created.

**Classification**  
Conditional permission; reconciliation; commit creation.

---

# 54. Rollback

## REM-06-340 — Rollback before final completion

**Source**  
Section 54: “A migration may be rolled back before final completion.”

**Requirement**  
A migration MAY be rolled back before final completion.

**Classification**  
Lifecycle permission; rollback; incomplete migration.

---

## REM-06-341 — Rollback reasons are non-normative examples

**Source**  
Section 54 introduces failed verification, destination outage, unsupported data, Controller cancellation, security concern and incomplete blob transfer with “Rollback may occur because of”.

**Requirement**  
**Non-normative Example:** rollback may be appropriate because of failed verification, Destination Provider outage, unsupported data, Controller cancellation, security concern or incomplete blob transfer.

**Classification**  
Non-normative; illustrative rollback reasons; migration lifecycle.

---

## REM-06-342 — Pre-activation rollback normally restores source authority

**Source**  
Section 54: “Before activation, rollback should normally return full authority to the source.”

**Requirement**  
Before activation, rollback SHOULD normally return full operational authority to the Source Provider.

**Classification**  
Recommended rollback behaviour; source authority; pre-activation.

---

## REM-06-343 — Post-activation return is another migration absent rollback window

**Source**  
Section 54: “After activation, returning to the source is technically another migration unless a defined cutover rollback window remains active.”

**Requirement**  
After activation, a return to the Source Provider MUST be treated as another migration unless a defined cutover rollback window remains active.

**Classification**  
Lifecycle boundary; post-activation rollback; migration semantics.

---

# 55. Cutover rollback window

## REM-06-344 — Optional limited rollback window

**Source**  
Section 55: “A destination may support a limited rollback window.”

**Requirement**  
The Destination Provider MAY support a limited rollback window.

**Classification**  
Optional capability; rollback window; destination policy.

---

## REM-06-345 — Source retains read-only replica during rollback window

**Source**  
Section 55: during the rollback window, “the source retains a read-only replica”.

**Requirement**  
During a cutover rollback window, the Source Provider MUST retain only a read-only replica for rollback purposes.

**Classification**  
Rollback-window condition; source replica; read-only state.

---

## REM-06-346 — Destination remains authoritative during rollback window

**Source**  
Section 55: during the rollback window, “the destination is authoritative”.

**Requirement**  
During a cutover rollback window, the Destination Provider MUST remain operationally authoritative.

**Classification**  
Rollback-window condition; destination authority; canonical state.

---

## REM-06-347 — Track new commits during rollback window

**Source**  
Section 55: during the rollback window, “new commits are tracked”.

**Requirement**  
During a cutover rollback window, new commits MUST be tracked for possible rollback transfer.

**Classification**  
Rollback-window condition; commit tracking; continuity.

---

## REM-06-348 — Transfer destination commits back for rollback

**Source**  
Section 55: “rollback requires transferring destination commits back to the source”.

**Requirement**  
Rollback during an active cutover rollback window MUST transfer applicable Destination Provider commits back to the Source Provider.

**Classification**  
Rollback requirement; reverse transfer; commit continuity.

---

## REM-06-349 — Update Identity Document again for rollback

**Source**  
Section 55: during rollback, “the Identity Document must be updated again.”

**Requirement**  
Rollback to the Source Provider MUST update the Identity Document again to reflect the resulting service authority.

**Classification**  
Rollback requirement; Identity Document; resolution update.

---

## REM-06-350 — Rollback cannot permit concurrent authoritative writes

**Source**  
Section 55: “The rollback mechanism must not allow both providers to accept authoritative writes concurrently.”

**Requirement**  
The rollback mechanism MUST NOT allow the Source Provider and Destination Provider to accept authoritative writes concurrently.

**Classification**  
Rollback invariant; split-brain prevention; canonical writes.

---

# Editorial QA record

## Scope verification

- Source content was limited to Sections 51–55 of `design-notes/06-migration-and-portability-model.md`.
- Section 56 and later cancellation requirements were excluded as independent requirements.
- The migration-fork diagram and rollback reasons remain explicitly non-normative examples.

## Numbering verification

- Previous final requirement: `REM-06-322`.
- First requirement in this part: `REM-06-323`.
- Final requirement in this part: `REM-06-350`.
- Requirement identifiers are continuous, unique and ordered according to the source sections.

## Traceability verification

- Every requirement contains **Source**, **Requirement** and **Classification**.
- Split-brain controls, resolution questions and rollback-window conditions were extracted separately because each is independently testable.
- Notes preserve feasibility, example and lifecycle boundaries.

## Normative-language verification

- Split-brain detection and resolution obligations remain mandatory.
- Optional Controller resolution, reconciliation, rollback and rollback-window support remain `MAY` permissions.
- Pre-activation authority restoration retains “SHOULD normally”.
- Examples remain explicitly non-normative.
- Concurrent authoritative writes remain prohibited.

## Editorial verification

- Split-brain histories are detected, preserved and explicitly resolved rather than silently collapsed.
- Provider authority claims alone cannot discard evidence.
- Post-activation return is treated as migration except within a defined rollback window.
- Rollback preserves one authoritative writer and updates identity resolution accordingly.
