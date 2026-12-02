# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 20 — Emergency Migration and Data-loss Disclosure

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines emergency migration powers, restoration limits and mandatory disclosure where an older or incomplete repository state is restored.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Sections 48–49 and verified REM-06 entries `REM-06-304` through `REM-06-318`.

Emergency powers remain permissions exercised by the Controller or Recovery Authority; they do not relax verification-boundary or data-loss disclosure duties.

---

# 3. Requirements

---

## REL-MIG-271

### Title

Emergency Migration Definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

An implementation **MUST** treat a migration as an emergency migration when the Source Provider cannot participate normally.

### Rationale

An explicit lifecycle classification distinguishes recovery without normal source participation from ordinary coordinated migration.

### Source

- REM-06-304
- `design-notes/06-migration-and-portability-model.md`, Section 48

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-272

### Title

Present Recent Verified Repository Copy

**Level:** Authority

**Normative Keyword:** **MAY**

### Statement

During emergency migration, the Controller or Recovery Authority **MAY** present a recent verified repository copy.

### Rationale

A verified independent copy provides a candidate recovery state when the source cannot participate.

### Source

- REM-06-305
- `design-notes/06-migration-and-portability-model.md`, Section 48

### Related Invariants

- CI-03
- CI-07
- AI-01

---

## REL-MIG-273

### Title

Prove Authority Over Relay Identity

**Level:** Authority

**Normative Keyword:** **MAY**

### Statement

During emergency migration, the Controller or Recovery Authority **MAY** prove its authority over the Relay Identity through the defined control or recovery model.

### Rationale

Authority proof permits recovery without treating possession of repository state as sufficient identity authority.

### Source

- REM-06-306
- `design-notes/06-migration-and-portability-model.md`, Section 48

### Related Invariants

- CI-01
- AI-01
- AI-04

---

## REL-MIG-274

### Title

Select Emergency Destination Provider

**Level:** Authority

**Normative Keyword:** **MAY**

### Statement

During emergency migration, the Controller or Recovery Authority **MAY** select a Destination Provider.

### Rationale

Authorised destination selection creates a recovery target when normal source-provider coordination is unavailable.

### Source

- REM-06-307
- `design-notes/06-migration-and-portability-model.md`, Section 48

### Related Invariants

- CI-03
- AI-01
- AI-04

---

## REL-MIG-275

### Title

Restore Repository During Emergency Migration

**Level:** Authority

**Normative Keyword:** **MAY**

### Statement

During emergency migration, the Controller or Recovery Authority **MAY** authorise restoration of the repository from a verified copy.

### Rationale

Authorised restoration preserves a verification boundary while enabling recovery from independently held state.

### Source

- REM-06-308
- `design-notes/06-migration-and-portability-model.md`, Section 48

### Related Invariants

- CI-03
- CI-07
- AI-01

---

## REL-MIG-276

### Title

Publish New Identity Document During Emergency Migration

**Level:** Authority

**Normative Keyword:** **MAY**

### Statement

During emergency migration, the Controller or Recovery Authority **MAY** publish a new Identity Document through an authorised publication path.

### Rationale

Authorised publication allows resolution to move to the emergency destination without relying on the unavailable source.

### Source

- REM-06-309
- `design-notes/06-migration-and-portability-model.md`, Section 48

### Related Invariants

- CI-01
- CI-03
- AI-01

---

## REL-MIG-277

### Title

Mark Former Provider Location Unavailable Or Obsolete

**Level:** Authority

**Normative Keyword:** **MAY**

### Statement

During emergency migration, the Controller or Recovery Authority **MAY** mark the previous provider location as unavailable or obsolete.

### Rationale

The status marker prevents clients from continuing to treat an unavailable or superseded provider location as current.

### Source

- REM-06-310
- `design-notes/06-migration-and-portability-model.md`, Section 48

### Related Invariants

- CI-01
- CI-03
- CI-12

---

## REL-MIG-278

### Title

Emergency Migration May Lose Unreplicated Commits

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Emergency migration **MAY** be unable to restore commits that were never replicated or exported.

### Rationale

The limitation accurately bounds recovery to state available in a verified copy rather than implying reconstruction of unavailable history.

### Source

- REM-06-311
- `design-notes/06-migration-and-portability-model.md`, Section 48

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-279

### Title

State Last Verified Repository Head Restored

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

The emergency-migration system **MUST** state the last verified Repository Head restored.

### Rationale

The stated head defines the precise integrity boundary of the recovered repository history.

### Source

- REM-06-312
- `design-notes/06-migration-and-portability-model.md`, Section 48

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-280

### Title

Disclose Last Verified Commit

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Where emergency migration restores an older repository state, the Destination Provider **MUST** disclose the last verified commit restored.

### Rationale

The commit disclosure identifies the exact verified state recovered at the destination.

### Source

- REM-06-313
- `design-notes/06-migration-and-portability-model.md`, Section 49

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-281

### Title

Disclose Last Verified Timestamp

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Where emergency migration restores an older repository state, the Destination Provider **MUST** disclose the last verified timestamp.

### Rationale

The timestamp helps users and applications assess the temporal boundary of recovered state.

### Source

- REM-06-314
- `design-notes/06-migration-and-portability-model.md`, Section 49

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-282

### Title

Disclose Known Missing Period

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Where emergency migration restores an older repository state, the Destination Provider **MUST** disclose the known missing period.

### Rationale

Identifying the continuity gap prevents recovered history from being presented as temporally complete.

### Source

- REM-06-315
- `design-notes/06-migration-and-portability-model.md`, Section 49

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-283

### Title

Disclose Unavailable Blobs

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Where emergency migration restores an older repository state, the Destination Provider **MUST** disclose unavailable blobs.

### Rationale

Blob disclosure distinguishes restored record history from referenced content that could not be recovered.

### Source

- REM-06-316
- `design-notes/06-migration-and-portability-model.md`, Section 49

### Related Invariants

- CI-03
- CI-11
- CI-12

---

## REL-MIG-284

### Title

Disclose Unresolved Event Gaps

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Where emergency migration restores an older repository state, the Destination Provider **MUST** disclose unresolved event gaps.

### Rationale

Event-gap disclosure prevents subscribers from assuming complete transition or replay coverage.

### Source

- REM-06-317
- `design-notes/06-migration-and-portability-model.md`, Section 49

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-285

### Title

Do Not Imply Complete Continuity After Possible Loss

**Level:** Compliance

**Normative Keyword:** **MUST NOT**

### Statement

The Destination Provider **MUST NOT** imply complete continuity where data may have been lost.

### Rationale

Truthful continuity claims are necessary for users and applications to interpret recovered state safely.

### Source

- REM-06-318
- `design-notes/06-migration-and-portability-model.md`, Section 49

### Related Invariants

- CI-03
- CI-07
- CI-12

---

# 4. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-304`–`REM-06-318`.
- All fifteen entries are represented.
- Section 50 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-270`.
- Current range: `REL-MIG-271`–`REL-MIG-285`.
- The fifteen identifiers are continuous and unique.

### Normative-strength verification

- Emergency classification, verification-boundary statement and loss disclosures retain `MUST`.
- Emergency actions and the unreplicated-commit limitation retain `MAY`.
- False complete-continuity implication retains `MUST NOT`.
- Conditional disclosure scope remains limited to restoration of older repository state where stated.

### Traceability verification

Every requirement cites its verified REM-06 entry and source section. Emergency permissions remain attributed to the Controller or Recovery Authority.

---

# Editorial Review Notes

Part 20 enables authorised emergency recovery while requiring an exact restored-state boundary and truthful disclosure of commit, time, blob and event gaps.

This part is ready for founder review and later canonical assembly.
