# REM-07 Part 11 — Commit and Verification Requirement Extraction Matrix (Sections 51–55)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 51–55 of `design-notes/07-commit-and-verification-model.md`.

The authoritative design source remains the sole normative source. This part continues the verified REM-07 sequence from `REM-07-365`.

---

## Extraction scope

This part covers Sections 51–55: Fork states, Resolution Commits, branch preservation, merge resolution and Repository pruning.

Requirement identifiers continue at `REM-07-366`.

---

# 51. Fork states

## REM-07-366 — Fork-state labels are non-normative

**Source**  
Section 51 lists `fork-detected`, `resolution-pending`, `resolved` and `compromised` as example Repository states.

**Requirement**  
**Non-normative Example:** a Repository may expose Fork lifecycle states such as detected, resolution pending, resolved or compromised.

**Classification**  
Non-normative; illustrative state vocabulary; Fork lifecycle.

**Notes**  
The labels do not select a closed canonical vocabulary.

---

## REM-07-367 — Read-only access during high-risk Fork

**Source**  
Section 51: during unresolved high-risk Forks, Providers may permit read-only access.

**Requirement**  
During an unresolved high-risk Fork, a Provider MAY permit read-only access.

**Classification**  
Fork response option; availability; risk containment.

---

## REM-07-368 — Ordinary-write rejection during high-risk Fork

**Source**  
Section 51: during unresolved high-risk Forks, Providers may reject ordinary writes.

**Requirement**  
During an unresolved high-risk Fork, a Provider MAY reject ordinary writes.

**Classification**  
Fork response option; write safety; risk containment.

---

## REM-07-369 — Controller review during high-risk Fork

**Source**  
Section 51: during unresolved high-risk Forks, Providers may require controller review.

**Requirement**  
During an unresolved high-risk Fork, a Provider MAY require Controller review.

**Classification**  
Fork response option; Controller authority; risk containment.

---

## REM-07-370 — Suspicious-branch isolation

**Source**  
Section 51: during unresolved high-risk Forks, Providers may isolate suspicious branches.

**Requirement**  
During an unresolved high-risk Fork, a Provider MAY isolate suspicious branches.

**Classification**  
Fork response option; branch containment; risk containment.

---

# 52. Resolution Commit

## REM-07-371 — Resolution Commit definition

**Source**  
Section 52: “A Resolution Commit explicitly identifies the canonical outcome of a fork.”

**Requirement**  
A Resolution Commit MUST explicitly identify the canonical outcome of a Repository Fork.

**Classification**  
Core object definition; Fork resolution; canonical state.

---

## REM-07-372 — Branch selection

**Source**  
Section 52: a Resolution Commit “may” select one branch.

**Requirement**  
A Resolution Commit MAY select one Fork branch.

**Classification**  
Resolution action; canonical selection; Fork handling.

---

## REM-07-373 — Compatible-Record merge

**Source**  
Section 52: a Resolution Commit “may” merge compatible records.

**Requirement**  
A Resolution Commit MAY merge compatible Relay Records from different branches.

**Classification**  
Resolution action; merge; Fork handling.

---

## REM-07-374 — Unauthorised-Commit invalidation

**Source**  
Section 52: a Resolution Commit “may” invalidate unauthorised commits.

**Requirement**  
A Resolution Commit MAY invalidate unauthorised Commits.

**Classification**  
Resolution action; authority enforcement; Fork handling.

---

## REM-07-375 — Trusted-Checkpoint restoration

**Source**  
Section 52: a Resolution Commit “may” restore from a trusted checkpoint.

**Requirement**  
A Resolution Commit MAY restore from a trusted Checkpoint.

**Classification**  
Resolution action; recovery; Fork handling.

---

## REM-07-376 — Compromised-key rotation

**Source**  
Section 52: a Resolution Commit “may” rotate compromised keys.

**Requirement**  
A Resolution Commit MAY rotate compromised keys.

**Classification**  
Resolution action; key recovery; Fork handling.

---

## REM-07-377 — Resolution-Commit JSON is non-normative

**Source**  
Section 52 provides example JSON containing type, Repository, Fork point, selected and rejected branches, State Root, reason, authority and signature.

**Requirement**  
**Non-normative Example:** a Resolution Commit may record the Fork point, selected and rejected branches, resulting State Root, reason, authorising Identity and signature.

**Classification**  
Non-normative; illustrative JSON; Resolution Commit.

---

# 53. Branch preservation

## REM-07-378 — Rejected branches may remain as evidence

**Source**  
Section 53: “Rejected branches may remain available as historical evidence.”

**Requirement**  
A rejected Fork branch MAY remain available as historical evidence.

**Classification**  
Historical evidence; branch preservation; transparency.

---

## REM-07-379 — Rejected branch cannot remain canonical

**Source**  
Section 53: “They must not continue to be served as canonical repository state.”

**Requirement**  
A rejected Fork branch MUST NOT continue to be served as canonical Repository state.

**Classification**  
Canonical-state boundary; rejected branch; Provider behaviour.

---

## REM-07-380 — Fork-existence preservation

**Source**  
Section 53: “A resolution should preserve enough information to establish” that a fork existed.

**Requirement**  
A Fork resolution SHOULD preserve sufficient information to establish that the Fork existed.

**Classification**  
Recommended resolution evidence; Fork evidence; auditability.

---

## REM-07-381 — Affected-Commit preservation

**Source**  
Section 53: “A resolution should preserve enough information to establish” which commits were affected.

**Requirement**  
A Fork resolution SHOULD preserve sufficient information to establish which Commits were affected.

**Classification**  
Recommended resolution evidence; impact traceability; auditability.

---

## REM-07-382 — Resolution-rationale preservation

**Source**  
Section 53: “A resolution should preserve enough information to establish” why one branch was rejected or reconciled.

**Requirement**  
A Fork resolution SHOULD preserve sufficient information to establish why a branch was rejected or reconciled.

**Classification**  
Recommended resolution evidence; decision rationale; auditability.

---

# 54. Merge resolution

## REM-07-383 — Legitimate-branch merge permission

**Source**  
Section 54: “Where both branches contain legitimate changes, a resolution may create a new state incorporating both.”

**Requirement**  
Where both Fork branches contain legitimate changes, a Resolution Commit MAY create a new state incorporating both branches.

**Classification**  
Merge resolution; legitimate changes; canonical state.

---

## REM-07-384 — Non-conflicting branch example is non-normative

**Source**  
Section 54 illustrates one branch updating a profile and another creating an unrelated post.

**Requirement**  
**Non-normative Example:** non-conflicting changes on different Fork branches may include a profile update and an unrelated Record creation.

**Classification**  
Non-normative; illustrative merge; independent changes.

---

## REM-07-385 — Controller-approved preservation of both changes

**Source**  
Section 54: “A controller-approved resolution may preserve both changes.”

**Requirement**  
A Controller-approved Resolution Commit MAY preserve legitimate changes from both Fork branches.

**Classification**  
Controller authority; merge resolution; change preservation.

---

## REM-07-386 — Conflicting edits require explicit resolution

**Source**  
Section 54: “Conflicting edits to the same record require explicit merge or selection.”

**Requirement**  
Conflicting edits to the same Relay Record MUST be resolved through explicit merge or branch selection.

**Classification**  
Conflict resolution; Record state; explicit decision.

---

# 55. Repository pruning

## REM-07-387 — Repository-pruning permission

**Source**  
Section 55: “Providers may wish to prune old operational data.”

**Requirement**  
Providers MAY prune old operational Repository data subject to the verification-preservation requirement.

**Classification**  
Provider operation; pruning; storage management.

---

## REM-07-388 — Pruning preserves current-state verification

**Source**  
Section 55: “Pruning must not destroy the ability to verify current state beyond the declared verification model.”

**Requirement**  
Repository pruning MUST NOT destroy the ability to verify current state to the extent required by the declared verification model.

**Classification**  
Verification preservation; pruning boundary; current state.

---

## REM-07-389 — Pruning approaches are non-normative

**Source**  
Section 55 lists metadata retention, Checkpoints and later Commits, archival, hashes and signatures, and independent archival Providers as possible approaches.

**Requirement**  
**Non-normative Example:** pruning may retain metadata, Checkpoints, later Commits, hashes, signatures or independently archived history while removing selected old content.

**Classification**  
Non-normative; illustrative pruning approaches; archival.

---

## REM-07-390 — No indefinite hot-storage mandate

**Source**  
Section 55: “Relay v0.1 should not require indefinite hot storage of every prior record body.”

**Requirement**  
Relay v0.1 SHOULD NOT require indefinite hot storage of every prior Relay Record body.

**Classification**  
Storage boundary; v0.1 scope; historical content.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 51–55; Section 56 and later pruning-declaration requirements are excluded.
- Fork-state labels, JSON, merge examples and pruning approaches remain illustrative.

## Numbering verification

- Previous endpoint: `REM-07-365`.
- Current range: `REM-07-366` through `REM-07-390`.
- Twenty-five identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- Resolution actions, preserved evidence and pruning boundaries remain independently traceable.
- High-risk, Controller-approved and declared-verification-model qualifications remain explicit.

## Normative-language verification

- High-risk Fork responses remain optional.
- Resolution Commits must explicitly identify the canonical outcome.
- Rejected branches may remain evidence but cannot remain canonical.
- Conflicting Record edits require explicit resolution.
- Pruning remains permitted only while required verification survives.
- Indefinite hot storage remains outside the v0.1 recommendation.

## Non-normative verification

- State labels, JSON fields, example changes and pruning approaches remain non-normative.
- No Fork vocabulary, merge algorithm or archival architecture is selected.

## Editorial verification

- Canonical resolution remains explicit and Controller-authorised where required.
- Historical evidence remains distinguishable from canonical state.
- Storage optimisation cannot silently remove declared verification capability.
