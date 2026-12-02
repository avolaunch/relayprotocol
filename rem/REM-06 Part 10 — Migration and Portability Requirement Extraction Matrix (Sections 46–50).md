# REM-06 Part 10 — Migration and Portability Requirement Extraction Matrix (Sections 46–50)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 46–50 of `design-notes/06-migration-and-portability-model.md`.

The source model is the sole normative source for the requirements below. Explanatory wording has been added only to make each requirement independently readable, testable and traceable. Storage examples, emergency-recovery permissions and the unresolved replacement-publication mechanism retain their original status.

---

## Extraction scope

This part covers:

46. User-held recovery export
47. Backup provider
48. Emergency migration
49. Data-loss disclosure
50. Provider disappearance

Requirement identifiers continue from Part 9, beginning with `REM-06-297`.

---

# 46. User-held recovery export

## REM-06-297 — Periodically updated user recovery export

**Source**  
Section 46: “Users should be able to maintain a periodically updated recovery export.”

**Requirement**  
Users SHOULD be able to maintain a periodically updated recovery export.

**Classification**  
Recommended recovery capability; user-held export; resilience.

---

## REM-06-298 — Recovery-export storage options are non-normative examples

**Source**  
Section 46 states that a recovery export “may be stored” on a user device, user-chosen cloud storage, with a backup provider, through encrypted distributed storage or with trusted custodians.

**Requirement**  
**Non-normative Example:** a recovery export may be stored on the user’s device, in user-chosen cloud storage, with a backup provider, through encrypted distributed storage or with trusted custodians.

**Classification**  
Non-normative; illustrative storage options; recovery export.

**Notes**  
The examples are alternatives and do not establish required storage providers or architectures.

---

## REM-06-299 — Restricted or private recovery exports require encryption

**Source**  
Section 46: “The export must be encrypted where it contains restricted or private information.”

**Requirement**  
A recovery export MUST be encrypted where it contains restricted or private information.

**Classification**  
Recovery security; encryption; private information.

---

# 47. Backup provider

## REM-06-300 — Independent backup-provider authorisation

**Source**  
Section 47: “A user may authorise an independent backup provider to maintain a continuously updated replica.”

**Requirement**  
A user MAY authorise an independent backup provider to maintain a continuously updated replica.

**Classification**  
User permission; backup provider; continuous replication.

---

## REM-06-301 — Backup replica content

**Source**  
Section 47: a backup provider “may receive” repository commits, encrypted blobs, Identity Document history and migration metadata.

**Requirement**  
An authorised backup provider MAY receive repository commits, encrypted blobs, Identity Document history and migration metadata within its approved scope.

**Classification**  
Qualified backup capability; replica content; scope limitation.

---

## REM-06-302 — Backup provider lacks automatic active authority

**Source**  
Section 47: “It should not automatically have authority to serve as the active provider.”

**Requirement**  
An independent backup provider SHOULD NOT automatically have authority to serve as the active provider.

**Classification**  
Recommended role separation; replica authority; activation control.

---

## REM-06-303 — Backup activation requires controller or recovery authority

**Source**  
Section 47: “Activation still requires controller or recovery authority.”

**Requirement**  
Activation of a backup provider MUST require Controller or Recovery Authority approval.

**Classification**  
Activation requirement; controller authority; recovery authority.

---

# 48. Emergency migration

## REM-06-304 — Emergency migration definition

**Source**  
Section 48: “An emergency migration occurs when the source provider cannot participate normally.”

**Requirement**  
An implementation MUST treat a migration as an emergency migration when the Source Provider cannot participate normally.

**Classification**  
Emergency migration; source unavailability; lifecycle definition.

---

## REM-06-305 — Present recent verified repository copy

**Source**  
Section 48: during emergency migration, “The controller or recovery authority may: present a recent verified repository copy”.

**Requirement**  
During emergency migration, the Controller or Recovery Authority MAY present a recent verified repository copy.

**Classification**  
Emergency permission; repository recovery; verified copy.

---

## REM-06-306 — Prove authority over Relay Identity

**Source**  
Section 48: during emergency migration, “The controller or recovery authority may: prove authority over the Relay Identity”.

**Requirement**  
During emergency migration, the Controller or Recovery Authority MAY prove its authority over the Relay Identity through the defined control or recovery model.

**Classification**  
Emergency permission; identity authority; recovery proof.

---

## REM-06-307 — Select emergency Destination Provider

**Source**  
Section 48: during emergency migration, “The controller or recovery authority may: select a destination provider”.

**Requirement**  
During emergency migration, the Controller or Recovery Authority MAY select a Destination Provider.

**Classification**  
Emergency permission; destination selection; recovery authority.

---

## REM-06-308 — Restore repository during emergency migration

**Source**  
Section 48: during emergency migration, “The controller or recovery authority may: restore the repository”.

**Requirement**  
During emergency migration, the Controller or Recovery Authority MAY authorise restoration of the repository from a verified copy.

**Classification**  
Emergency permission; repository restoration; recovery.

---

## REM-06-309 — Publish new Identity Document during emergency migration

**Source**  
Section 48: during emergency migration, “The controller or recovery authority may: publish a new Identity Document”.

**Requirement**  
During emergency migration, the Controller or Recovery Authority MAY publish a new Identity Document through an authorised publication path.

**Classification**  
Emergency permission; Identity Document; authority publication.

---

## REM-06-310 — Mark former provider location unavailable or obsolete

**Source**  
Section 48: during emergency migration, “The controller or recovery authority may: mark the previous provider location as unavailable or obsolete.”

**Requirement**  
During emergency migration, the Controller or Recovery Authority MAY mark the previous provider location as unavailable or obsolete.

**Classification**  
Emergency permission; provider status; resolution update.

---

## REM-06-311 — Emergency migration may lose unreplicated commits

**Source**  
Section 48: “Emergency migration may lose commits that were never replicated or exported.”

**Requirement**  
Emergency migration MAY be unable to restore commits that were never replicated or exported.

**Classification**  
Qualified recovery limitation; commit loss; emergency migration.

---

## REM-06-312 — State last verified Repository Head restored

**Source**  
Section 48: “The system must state the last verified Repository Head restored.”

**Requirement**  
The emergency-migration system MUST state the last verified Repository Head restored.

**Classification**  
Recovery disclosure; Repository Head; verification boundary.

---

# 49. Data-loss disclosure

## REM-06-313 — Disclose last verified commit

**Source**  
Section 49: where an older repository state is restored, the destination must disclose the “last verified commit”.

**Requirement**  
Where emergency migration restores an older repository state, the Destination Provider MUST disclose the last verified commit restored.

**Classification**  
Mandatory disclosure; commit boundary; data loss.

---

## REM-06-314 — Disclose last verified timestamp

**Source**  
Section 49: the destination must disclose the “last verified timestamp”.

**Requirement**  
Where emergency migration restores an older repository state, the Destination Provider MUST disclose the last verified timestamp.

**Classification**  
Mandatory disclosure; temporal boundary; data loss.

---

## REM-06-315 — Disclose known missing period

**Source**  
Section 49: the destination must disclose the “known missing period”.

**Requirement**  
Where emergency migration restores an older repository state, the Destination Provider MUST disclose the known missing period.

**Classification**  
Mandatory disclosure; continuity gap; data loss.

---

## REM-06-316 — Disclose unavailable blobs

**Source**  
Section 49: the destination must disclose “unavailable blobs”.

**Requirement**  
Where emergency migration restores an older repository state, the Destination Provider MUST disclose unavailable blobs.

**Classification**  
Mandatory disclosure; blob availability; data loss.

---

## REM-06-317 — Disclose unresolved event gaps

**Source**  
Section 49: the destination must disclose “unresolved event gaps.”

**Requirement**  
Where emergency migration restores an older repository state, the Destination Provider MUST disclose unresolved event gaps.

**Classification**  
Mandatory disclosure; event continuity; data loss.

---

## REM-06-318 — Do not imply complete continuity after possible loss

**Source**  
Section 49: “The destination must not imply complete continuity where data may have been lost.”

**Requirement**  
The Destination Provider MUST NOT imply complete continuity where data may have been lost.

**Classification**  
Truthful claim; continuity limitation; destination accountability.

---

# 50. Provider disappearance

## REM-06-319 — Resolution cannot depend permanently on a provider

**Source**  
Section 50: “Identity resolution must not depend permanently on a provider that may disappear.”

**Requirement**  
Identity resolution MUST NOT depend permanently on a provider that may disappear.

**Classification**  
Resolution resilience; provider independence; identity continuity.

---

## REM-06-320 — Authority path for replacement Identity Document

**Source**  
Section 50: “The protocol therefore needs an authority path through which a valid controller can publish a replacement Identity Document.”

**Requirement**  
The protocol MUST provide an authority path through which a valid Controller can publish a replacement Identity Document.

**Classification**  
Protocol requirement; authority publication; provider disappearance.

---

## REM-06-321 — Replacement-publication mechanisms are non-normative examples

**Source**  
Section 50 introduces a controller-owned domain, decentralised resolution, independent registry, replicated signed log and Recovery Authority publication as “Possible mechanisms”.

**Requirement**  
**Non-normative Example:** replacement Identity Document publication may use a Controller-owned domain, decentralised identifier resolution, an independent identity registry, a replicated signed document log or Recovery Authority publication.

**Classification**  
Non-normative; illustrative mechanisms; authority publication.

**Notes**  
The examples do not resolve the protocol’s final publication mechanism.

---

## REM-06-322 — Replacement-publication mechanism remains unresolved

**Source**  
Section 50: “The precise mechanism remains an open design decision.”

**Requirement**  
**Non-normative Open Design Issue:** determine the precise authority and resolution mechanism through which a valid Controller can publish a replacement Identity Document after provider disappearance.

**Classification**  
Non-normative; open design issue; identity resolution; recovery authority.

**Notes**  
No example mechanism in Section 50 is promoted into a settled protocol decision by this extraction.

---

# Editorial QA record

## Scope verification

- Source content was limited to Sections 46–50 of `design-notes/06-migration-and-portability-model.md`.
- Section 51 and later split-brain requirements were excluded as independent requirements.
- Storage choices and replacement-publication mechanisms remain explicitly non-normative examples.
- The unresolved publication mechanism remains an explicit Open Design Issue.

## Numbering verification

- Previous final requirement: `REM-06-296`.
- First requirement in this part: `REM-06-297`.
- Final requirement in this part: `REM-06-322`.
- Requirement identifiers are continuous, unique and ordered according to the source sections.

## Traceability verification

- Every requirement contains **Source**, **Requirement** and **Classification**.
- Emergency actions and loss disclosures were extracted separately because each is independently verifiable.
- Notes preserve alternative-storage, authority and unresolved-design boundaries.

## Normative-language verification

- User recovery-export availability remains a `SHOULD` requirement.
- Backup and emergency operations introduced by “may” remain `MAY` permissions.
- Encryption and data-loss disclosures remain mandatory.
- Identity-resolution independence and replacement-publication capability remain mandatory outcomes.
- The precise replacement-publication mechanism remains non-normative and unresolved.

## Editorial verification

- Recovery exports protect private material through encryption.
- Backup possession does not confer automatic active-provider authority.
- Emergency migration preserves identity while accurately bounding restored repository state.
- Data loss and continuity gaps remain explicit rather than hidden.
- Provider disappearance cannot permanently prevent authorised identity-resolution recovery.
