# REM-06 Part 2 — Migration and Portability Requirement Extraction Matrix (Sections 6–10)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 6–10 of `design-notes/06-migration-and-portability-model.md`.

The source model is the sole normative source for the requirements below. Explanatory wording has been added only to make each requirement independently readable, testable and traceable. Source qualifications, illustrative examples and provisional v0.1 statements retain their original status.

---

## Extraction scope

This part covers:

6. Source Provider
7. Destination Provider
8. Migration object
9. Migration scope
10. Migration states

Requirement identifiers continue from Part 1, beginning with `REM-06-042`.

---

# 6. Source Provider

## REM-06-042 — Source Provider role

**Source**  
Section 6: “The Source Provider is the provider currently responsible for the Relay service being migrated.”

**Requirement**  
The Source Provider MUST identify the provider currently responsible for the Relay service being migrated.

**Classification**  
Actor definition; source responsibility; migration provenance.

---

## REM-06-043 — Source Provider may produce a complete export

**Source**  
Section 6: Source Provider responsibilities “may include: producing a complete export”.

**Requirement**  
The Source Provider MAY be responsible for producing a complete export as part of the authorised migration process.

**Classification**  
Qualified source responsibility; export; migration transfer.

**Notes**  
The source uses “may include”; this capability is not promoted into a universal duty by this extraction. Later sections establish requirements for exports when that mechanism is used.

---

## REM-06-044 — Source Provider may serve repository history

**Source**  
Section 6: Source Provider responsibilities “may include: serving repository history”.

**Requirement**  
The Source Provider MAY be responsible for serving repository history during migration.

**Classification**  
Qualified source responsibility; repository history; transfer support.

---

## REM-06-045 — Source Provider may transfer blobs

**Source**  
Section 6: Source Provider responsibilities “may include: transferring blobs”.

**Requirement**  
The Source Provider MAY be responsible for transferring blobs during migration.

**Classification**  
Qualified source responsibility; blob transfer; data portability.

---

## REM-06-046 — Source Provider may provide final synchronisation

**Source**  
Section 6: Source Provider responsibilities “may include: providing final synchronisation”.

**Requirement**  
The Source Provider MAY be responsible for providing final synchronisation to the Destination Provider.

**Classification**  
Qualified source responsibility; final synchronisation; cutover.

---

## REM-06-047 — Source Provider may temporarily redirect requests

**Source**  
Section 6: Source Provider responsibilities “may include: temporarily redirecting requests”.

**Requirement**  
The Source Provider MAY temporarily redirect requests as a migration-transition mechanism.

**Classification**  
Qualified source responsibility; redirection; transition support.

**Notes**  
This permission does not make source redirection the permanent basis of continuity.

---

## REM-06-048 — Source Provider may stop new canonical writes after cutover

**Source**  
Section 6: Source Provider responsibilities “may include: stopping new canonical writes after cutover”.

**Requirement**  
The Source Provider MAY be responsible for stopping new canonical writes after cutover.

**Classification**  
Qualified source responsibility; write authority; cutover.

---

## REM-06-049 — Residual-data handling follows policy

**Source**  
Section 6: Source Provider responsibilities “may include: retaining or deleting residual data according to policy.”

**Requirement**  
Where the Source Provider retains or deletes residual data after migration, it MUST do so according to the applicable policy.

**Classification**  
Residual data; policy compliance; source responsibility.

**Notes**  
The source does not select retention or deletion as the universal outcome. It requires the chosen handling to remain policy-governed.

---

## REM-06-050 — Lawful migration must not be blocked for retention

**Source**  
Section 6: “The source provider must not be able to prevent lawful migration solely to retain the user.”

**Requirement**  
The Source Provider MUST NOT be able to prevent a lawful migration solely for the purpose of retaining the user.

**Classification**  
Anti-lock-in; provider conduct; migration right.

**Notes**  
This does not prohibit a source provider from pausing or rejecting an unlawful, unauthorised or unverifiable migration.

---

# 7. Destination Provider

## REM-06-051 — Destination Provider role

**Source**  
Section 7: “The Destination Provider is the provider preparing to assume operational responsibility.”

**Requirement**  
The Destination Provider MUST identify the provider preparing to assume operational responsibility for the authorised migration scope.

**Classification**  
Actor definition; destination responsibility; migration provenance.

---

## REM-06-052 — Destination validates the Relay Identity

**Source**  
Section 7: Destination Provider responsibilities include “validating the Relay Identity”.

**Requirement**  
The Destination Provider MUST validate the Relay Identity before assuming operational responsibility.

**Classification**  
Destination responsibility; identity validation; security.

---

## REM-06-053 — Destination verifies migration authority

**Source**  
Section 7: Destination Provider responsibilities include “verifying migration authority”.

**Requirement**  
The Destination Provider MUST verify migration authority before assuming operational responsibility.

**Classification**  
Destination responsibility; authority verification; forced-migration protection.

---

## REM-06-054 — Destination imports repository data

**Source**  
Section 7: Destination Provider responsibilities include “importing repository data”.

**Requirement**  
The Destination Provider MUST import the repository data included in the authorised migration scope.

**Classification**  
Destination responsibility; repository import; data portability.

---

## REM-06-055 — Destination verifies commits and signatures

**Source**  
Section 7: Destination Provider responsibilities include “verifying commits and signatures”.

**Requirement**  
The Destination Provider MUST verify migrated commits and their applicable signatures.

**Classification**  
Destination responsibility; commit verification; integrity.

---

## REM-06-056 — Destination imports or locates blobs

**Source**  
Section 7: Destination Provider responsibilities include “importing or locating blobs”.

**Requirement**  
The Destination Provider MUST import or locate each blob included in the authorised migration scope.

**Classification**  
Destination responsibility; blob availability; data portability.

**Notes**  
The source expressly permits either import or location. This requirement does not require immediate local copying where a later protocol-valid mechanism permits verified remote or deferred transfer.

---

## REM-06-057 — Destination preserves Record URIs

**Source**  
Section 7: Destination Provider responsibilities include “preserving Record URIs”.

**Requirement**  
The Destination Provider MUST preserve Record URIs during migration.

**Classification**  
Destination responsibility; reference stability; record continuity.

---

## REM-06-058 — Destination supports required schemas

**Source**  
Section 7: Destination Provider responsibilities include “supporting required schemas”.

**Requirement**  
The Destination Provider MUST support the schemas required for the authorised migration and destination service scope.

**Classification**  
Destination responsibility; schema support; interoperability.

**Notes**  
The source says “required schemas”, not every schema known to the Source Provider. Later compatibility rules distinguish interpretation from preservation of unsupported records.

---

## REM-06-059 — Destination accepts final synchronisation

**Source**  
Section 7: Destination Provider responsibilities include “accepting final synchronisation”.

**Requirement**  
The Destination Provider MUST be capable of accepting the final synchronisation required for cutover.

**Classification**  
Destination responsibility; final synchronisation; cutover.

---

## REM-06-060 — Destination publishes readiness

**Source**  
Section 7: Destination Provider responsibilities include “publishing readiness”.

**Requirement**  
The Destination Provider MUST publish its readiness before valid activation.

**Classification**  
Destination responsibility; readiness; activation precondition.

---

## REM-06-061 — Destination begins service only after valid activation

**Source**  
Section 7: Destination Provider responsibilities include “beginning service only after valid activation.”

**Requirement**  
The Destination Provider MUST NOT begin serving as the operationally authoritative provider before valid activation.

**Classification**  
Destination responsibility; activation boundary; split-brain prevention.

---

# 8. Migration object

## REM-06-062 — Signed Migration Record or equivalent authority object

**Source**  
Section 8: “A migration should be represented by a signed Migration Record or equivalent authority object.”

**Requirement**  
A migration SHOULD be represented by a signed Migration Record or an equivalent authority object.

**Classification**  
Recommended representation; signed authority; migration object.

---

## REM-06-063 — Migration-object example is non-normative

**Source**  
Section 8 introduces a JSON object with “Example”.

**Requirement**  
**Non-normative Example:** a Migration Record may identify the migration, Relay Identity, repository, Source Provider, Destination Provider, scope, request and expiry times, authorising identity and signature as illustrated by the Section 8 JSON object.

**Classification**  
Non-normative; illustrative structure; migration object.

**Notes**  
The example does not, by itself, establish final field names, serialisation or a closed list of required properties.

---

## REM-06-064 — Migration-object authority specificity

**Source**  
Section 8: “The migration object should be specific enough to prevent a destination provider from claiming authority over services that were not approved for transfer.”

**Requirement**  
The migration authority object SHOULD identify its authorised scope specifically enough to prevent the Destination Provider from claiming authority over services not approved for transfer.

**Classification**  
Scope limitation; least authority; destination control.

---

# 9. Migration scope

## REM-06-065 — Full or partial migration scope

**Source**  
Section 9: “A migration may cover all or part of the Relay environment.”

**Requirement**  
A migration MAY cover all or only part of the Relay environment, as explicitly authorised by the Controller.

**Classification**  
Migration scope; partial migration; controller choice.

---

## REM-06-066 — Scope examples are non-normative

**Source**  
Section 9 introduces Identity Document hosting, repositories, a private vault, blob storage, authorisation, events, grant state, search-index participation and recovery as “Possible scopes”.

**Requirement**  
**Non-normative Example:** possible migration scopes include Identity Document hosting, public, restricted or private repository services, blob storage, authorisation, event delivery, application-grant state, search-index participation and recovery service.

**Classification**  
Non-normative; illustrative scope taxonomy; extensibility.

**Notes**  
The list is not a requirement that every implementation migrate every listed service, and it is not a closed scope vocabulary.

---

## REM-06-067 — Provisional v0.1 full-migration baseline

**Source**  
Section 9: “Relay v0.1 may initially support a full migration of identity resolution and one primary repository.”

**Requirement**  
**PROVISIONAL v0.1:** the initial Relay v0.1 implementation MAY limit its supported migration baseline to a full migration of identity resolution and one primary repository.

**Classification**  
Provisional v0.1 permission; implementation scope; full migration.

**Notes**  
This is an implementation allowance, not a final prohibition on partial migration or additional services.

---

## REM-06-068 — Partial service migration remains architecturally possible

**Source**  
Section 9: “Partial service migration should remain possible in the architecture.”

**Requirement**  
The Relay architecture SHOULD preserve the ability to support partial service migration.

**Classification**  
Architectural extensibility; partial migration; future compatibility.

---

# 10. Migration states

## REM-06-069 — Migration state progression

**Source**  
Section 10: “A migration may move through the following states” followed by a state list.

**Requirement**  
A migration MAY progress through `requested`, `authorised`, `preparing`, `exporting`, `transferring`, `verifying`, `synchronising`, `ready`, `activating`, `completed`, `failed`, `cancelled`, `rolled-back` and `disputed` states.

**Classification**  
Qualified state model; migration lifecycle; interoperability.

**Notes**  
The source uses “may”; it does not require every migration to enter every listed state or establish the list as a final exhaustive state machine.

---

## REM-06-070 — Migration-state attribution

**Source**  
Section 10: “Each state should be attributable and time-stamped.”

**Requirement**  
Each recorded migration state SHOULD be attributable to the actor or authority responsible for that state.

**Classification**  
Lifecycle accountability; provenance; recommended behaviour.

---

## REM-06-071 — Migration-state timestamps

**Source**  
Section 10: “Each state should be attributable and time-stamped.”

**Requirement**  
Each recorded migration state SHOULD be time-stamped.

**Classification**  
Lifecycle auditability; temporal provenance; recommended behaviour.

---

## REM-06-072 — Destination is not authoritative before activation

**Source**  
Section 10: “Applications and providers should not treat the destination as authoritative before activation.”

**Requirement**  
Applications and providers SHOULD NOT treat the Destination Provider as operationally authoritative before valid activation.

**Classification**  
Activation boundary; split-brain prevention; recommended behaviour.

---

# Editorial QA record

## Scope verification

- Source content was limited to Sections 6–10 of `design-notes/06-migration-and-portability-model.md`.
- Section 11 and later initiation and compatibility requirements were excluded as independent requirements.
- Section 8 JSON and Section 9 scope list remain explicitly non-normative examples.

## Numbering verification

- Previous final requirement: `REM-06-041`.
- First requirement in this part: `REM-06-042`.
- Final requirement in this part: `REM-06-072`.
- Requirement identifiers are continuous, unique and ordered according to the source sections.

## Traceability verification

- Every requirement contains **Source**, **Requirement** and **Classification**.
- Notes preserve qualifications and distinguish illustrative content from protocol obligations.
- Every requirement is traceable to an explicit source sentence, responsibility entry, example, scope statement or lifecycle statement.

## Normative-language verification

- Source Provider responsibilities introduced by “may include” remain `MAY` capabilities and are not silently strengthened.
- Destination responsibilities introduced by “responsibilities include” are represented as destination obligations within the authorised scope.
- Source “should” statements remain `SHOULD` or `SHOULD NOT`.
- The initial v0.1 migration baseline remains explicitly **PROVISIONAL v0.1**.
- The state list remains a permitted lifecycle vocabulary rather than a mandatory exhaustive sequence.

## Editorial verification

- The Source Provider cannot block lawful migration solely for user retention.
- Destination responsibilities preserve identity, authority, commit, blob, URI, schema, synchronisation and activation controls.
- Migration authority remains signed or equivalently verifiable and scope-limited.
- Full and partial migration remain distinguishable without over-promoting the illustrative scope list.
- Destination authority remains inactive until valid activation.
