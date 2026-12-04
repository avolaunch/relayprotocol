# REM-08 Part 8 — Discovery and Resolution Requirement Extraction Matrix (Sections 36–40)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 36–40 of `design-notes/08-discovery-and-resolution-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-08 sequence from `REM-08-236`.

---

## Extraction scope

This part covers Sections 36–40: Identity Document Forks, Fork resolution, recovery resolution, Root Authority and Root-key rotation.

Requirement identifiers continue at `REM-08-237`.

---

## REM-08-237 — Identity Document Fork definition

**Source**  
Section 36: “An Identity Document fork occurs when two valid-looking documents reference the same prior document.”

**Requirement**  
An Identity Document Fork MUST be treated as two valid-looking Identity Documents that reference the same prior Identity Document.

**Classification**  
Core definition; Identity Document Fork; conflicting successors.

---

## REM-08-238 — Identity-Document-Fork diagram is non-normative

**Source**  
Section 36 illustrates Document 8 branching to Documents 9A and 9B.

**Requirement**  
**Non-normative Example:** an Identity Document Fork may consist of two successor documents sharing one predecessor.

**Classification**  
Non-normative; illustrative Fork; document ancestry.

---

## REM-08-239 — Identity-Document-Fork causes are non-normative

**Source**  
Section 36 lists simultaneous migration, compromised root key, recovery, Resolver equivocation and device conflict.

**Requirement**  
**Non-normative Examples:** an Identity Document Fork may result from simultaneous Provider migration, compromised Root Authority, recovery, Resolver equivocation or device conflict.

**Classification**  
Non-normative; illustrative causes; Identity Fork.

---

## REM-08-240 — Identity Fork risk is non-normative

**Source**  
Section 36 states that Identity Document Forks are higher risk than ordinary Repository Forks because they may redirect the entire Identity.

**Requirement**  
**Non-normative Risk Analysis:** an Identity Document Fork can be higher risk than an ordinary Repository Fork because it may redirect the entire Relay Identity.

**Classification**  
Non-normative; risk analysis; Identity redirection.

---

## REM-08-241 — Identity-Fork authority inputs are non-normative options

**Source**  
Section 37 lists root authority, recovery authority, Controller quorum, prior Checkpoint, delayed recovery and Witness evidence.

**Requirement**  
**Non-normative Design Options:** Identity-Fork resolution may use Root Authority, recovery authority, Controller quorum, trusted prior Checkpoint, time-delayed recovery or external Witness evidence.

**Classification**  
Non-normative; resolution options; Identity Fork.

---

## REM-08-242 — Fork-resolution document identifies Fork point

**Source**  
Section 37 states that Identity-Fork resolution should produce a new document identifying the Fork point.

**Requirement**  
Identity-Fork resolution SHOULD produce a new Identity Document that identifies the Fork point.

**Classification**  
Recommended resolution evidence; Fork point; Identity Fork.

---

## REM-08-243 — Fork-resolution document identifies accepted branch

**Source**  
Section 37 states that Identity-Fork resolution should produce a new document identifying the accepted branch.

**Requirement**  
Identity-Fork resolution SHOULD produce a new Identity Document that identifies the accepted branch.

**Classification**  
Recommended resolution evidence; accepted branch; Identity Fork.

---

## REM-08-244 — Fork-resolution document identifies rejected branch

**Source**  
Section 37 states that Identity-Fork resolution should produce a new document identifying the rejected branch.

**Requirement**  
Identity-Fork resolution SHOULD produce a new Identity Document that identifies the rejected branch.

**Classification**  
Recommended resolution evidence; rejected branch; Identity Fork.

---

## REM-08-245 — Fork-resolution document identifies replacement keys

**Source**  
Section 37 states that Identity-Fork resolution should produce a new document identifying replacement keys.

**Requirement**  
Identity-Fork resolution SHOULD produce a new Identity Document that identifies replacement keys.

**Classification**  
Recommended resolution evidence; replacement keys; Identity Fork.

---

## REM-08-246 — Fork-resolution document identifies resolution reason

**Source**  
Section 37 states that Identity-Fork resolution should produce a new document identifying the reason for resolution.

**Requirement**  
Identity-Fork resolution SHOULD produce a new Identity Document that identifies the reason for resolution.

**Classification**  
Recommended resolution evidence; resolution reason; Identity Fork.

---

## REM-08-247 — Fork-resolution document identifies effective time

**Source**  
Section 37 states that Identity-Fork resolution should produce a new document identifying the effective time.

**Requirement**  
Identity-Fork resolution SHOULD produce a new Identity Document that identifies the effective time.

**Classification**  
Recommended resolution evidence; effective time; Identity Fork.

---

## REM-08-248 — Replacement document after Provider disappearance

**Source**  
Section 38: “If the active provider disappears, the controller must be able to publish a replacement Identity Document.”

**Requirement**  
If the active Provider disappears, the Controller MUST be able to publish a replacement Identity Document.

**Classification**  
Recovery capability; Provider disappearance; Controller authority.

---

## REM-08-249 — Recovery update may new Provider

**Source**  
Section 38 states that a recovery update may point to a new Provider.

**Requirement**  
A recovery Identity Document update MAY point to a new Provider.

**Classification**  
Recovery update permission; new Provider; continuity.

---

## REM-08-250 — Recovery update may unavailable Provider-key revocation

**Source**  
Section 38 states that a recovery update may revoke unavailable Provider keys.

**Requirement**  
A recovery Identity Document update MAY revoke unavailable Provider keys.

**Classification**  
Recovery update permission; unavailable Provider-key revocation; continuity.

---

## REM-08-251 — Recovery update may Repository-key replacement

**Source**  
Section 38 states that a recovery update may replace Repository keys.

**Requirement**  
A recovery Identity Document update MAY replace Repository keys.

**Classification**  
Recovery update permission; Repository-key replacement; continuity.

---

## REM-08-252 — Recovery update may last recoverable Repository Head

**Source**  
Section 38 states that a recovery update may identify the last recoverable Repository Head.

**Requirement**  
A recovery Identity Document update MAY identify the last recoverable Repository Head.

**Classification**  
Recovery update permission; last recoverable Repository Head; continuity.

---

## REM-08-253 — Recovery update may data-loss disclosure

**Source**  
Section 38 states that a recovery update may mark data loss where applicable.

**Requirement**  
A recovery Identity Document update MAY mark data loss where applicable.

**Classification**  
Recovery update permission; data-loss disclosure; continuity.

---

## REM-08-254 — Recovery update may superseded Service Locations

**Source**  
Section 38 states that a recovery update may supersede previous Service Locations.

**Requirement**  
A recovery Identity Document update MAY supersede previous Service Locations.

**Classification**  
Recovery update permission; superseded Service Locations; continuity.

---

## REM-08-255 — Recovery authority preconfigured

**Source**  
Section 38: “The recovery authority must be defined before provider failure occurs.”

**Requirement**  
Recovery authority MUST be defined before Provider failure occurs.

**Classification**  
Recovery preparedness; authority; Provider failure.

---

## REM-08-256 — Root Authority definition permitted

**Source**  
Section 39: “Relay may define a Root Authority for high-authority identity changes.”

**Requirement**  
Relay MAY define a Root Authority for high-authority Identity changes.

**Classification**  
Root Authority; high-authority change; permission.

---

## REM-08-257 — Root Authority forms are non-normative examples

**Source**  
Section 39 lists user key, multi-device threshold, recovery key, trusted-contact quorum and organisational policy.

**Requirement**  
**Non-normative Examples:** Root Authority may use a user-held key, multi-device threshold, recovery key, trusted-contact quorum or organisational approval policy.

**Classification**  
Non-normative; illustrative authority forms; Root Authority.

---

## REM-08-258 — Active Provider not sole default Root Authority

**Source**  
Section 39: “The active provider should not be the sole root authority by default.”

**Requirement**  
The active Provider SHOULD NOT be the sole Root Authority by default.

**Classification**  
Provider independence; Root Authority; default policy.

---

## REM-08-259 — Root Authority rotation preserves Relay Identifier

**Source**  
Section 40: “The identity must be able to rotate root authority without changing the Relay Identifier.”

**Requirement**  
A Relay Identity MUST be able to rotate Root Authority without changing its Relay Identifier.

**Classification**  
Root-key rotation; Identifier continuity; Identity authority.

---

## REM-08-260 — Root rotation authority requirement

**Source**  
Section 40 states that Root Authority rotation should require current Root Authority or valid recovery authority.

**Requirement**  
Root Authority rotation SHOULD require either current Root Authority or valid recovery authority.

**Classification**  
Recommended authorisation; root rotation; recovery.

---

## REM-08-261 — Signed document update for Root rotation

**Source**  
Section 40 states that Root Authority rotation should require a signed Identity Document update.

**Requirement**  
Root Authority rotation SHOULD require a signed Identity Document update.

**Classification**  
Recommended rotation evidence; Identity Document; signature.

---

## REM-08-262 — Old Root key revocation or retirement

**Source**  
Section 40 states that Root Authority rotation should require explicit revocation or retirement of the old key.

**Requirement**  
Root Authority rotation SHOULD explicitly revoke or retire the old Root Authority key.

**Classification**  
Recommended key lifecycle; revocation; root rotation.

---

## REM-08-263 — Optional Root-rotation transition period

**Source**  
Section 40 lists an optional transition period.

**Requirement**  
Root Authority rotation MAY include a transition period.

**Classification**  
Optional rotation control; transition period; key rollover.

---

## REM-08-264 — Root-rotation Witness or Checkpoint publication

**Source**  
Section 40 lists Witness or Checkpoint publication where supported.

**Requirement**  
Root Authority rotation SHOULD publish Witness or Checkpoint evidence where supported.

**Classification**  
Recommended transparency; Witness; Checkpoint; qualification.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 36–40; Section 41 and later compromised-Root-Authority requirements are excluded.
- Fork diagrams, causes, authority mechanisms and Root Authority forms remain non-normative options.

## Numbering verification

- Previous endpoint: `REM-08-236`.
- Current range: `REM-08-237` through `REM-08-264`.
- Twenty-eight identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All six Fork-resolution fields and six recovery-update permissions remain independently traceable.
- “Where supported” remains explicit for Witness or Checkpoint publication.

## Normative-language verification

- Replacement-document publication and advance recovery-authority definition retain `MUST`.
- Fork-resolution outputs and Root-rotation controls retain `SHOULD`.
- Root Authority definition and recovery-update actions remain permissions.
- The active Provider is not the sole Root Authority by default.
- Root rotation preserves the Relay Identifier.

## Non-normative verification

- No Fork-resolution authority, Root Authority form, quorum or delayed-recovery mechanism is selected.
- Identity-Fork risks remain analysis rather than additional requirements.
- The transition period remains optional.

## Editorial verification

- Recovery survives active-Provider disappearance.
- Fork resolution identifies accepted and rejected history.
- Root Authority remains replaceable without Identity replacement.
