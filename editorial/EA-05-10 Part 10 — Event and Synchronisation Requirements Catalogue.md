# EA-05-10 — Event and Synchronisation Requirements Catalogue

## Part 10 — Deletion, Revocation and Migration Stream Boundaries

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Event and Synchronisation  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines deletion-propagation limits, subscriber policy, canonical Permission revocation and clean source/destination Event Stream migration boundaries.

The authoritative design source remains `design-notes/10-event-and-synchronisation-model.md`.

---

# 2. Scope

This part covers Sections 46–50 and `REM-10-143–155`. Section 51 and later cursor-portability requirements are deferred.

---

# 3. Requirements

---

## REL-EVT-105

### Title

Record-deletion notification

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Relay **MUST** support notifying authorised subscribers that a Record was deleted.

### Rationale

The requirement propagates deletion, revocation and migration without overstating guarantees or replacing canonical enforcement.

### Source

- REM-10-143
- `design-notes/10-event-and-synchronisation-model.md`, Sections 46–50

### Related Invariants

- CI-03
- CI-04
- CI-08

---

## REL-EVT-106

### Title

No universal external-copy destruction guarantee

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Relay ****MUST** NOT** claim to guarantee that every external party destroys every copy of a deleted Record.

### Rationale

The requirement propagates deletion, revocation and migration without overstating guarantees or replacing canonical enforcement.

### Source

- REM-10-144
- `design-notes/10-event-and-synchronisation-model.md`, Sections 46–50

### Related Invariants

- CI-03
- CI-04
- CI-08

---

## REL-EVT-107

### Title

Subscriber deletion policy

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A compliant subscriber **SHOULD** define:

1. deletion response time;
2. cache-retention policy;
3. legal-retention exceptions; and
4. Index-removal behaviour.

### Rationale

The requirement propagates deletion, revocation and migration without overstating guarantees or replacing canonical enforcement.

### Source

- REM-10-145
- `design-notes/10-event-and-synchronisation-model.md`, Sections 46–50

### Related Invariants

- CI-03
- CI-04
- CI-08

---

## REL-EVT-108

### Title

Deletion propagation scope

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Deletion propagation **MUST** be treated as an operational and contractual requirement as well as a technical Event.

### Rationale

The requirement propagates deletion, revocation and migration without overstating guarantees or replacing canonical enforcement.

### Source

- REM-10-146
- `design-notes/10-event-and-synchronisation-model.md`, Sections 46–50

### Related Invariants

- CI-03
- CI-04
- CI-08

---

## REL-EVT-109

### Title

Permission-revocation effects

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

When a Permission Grant is revoked:

1. access-token issuance **MUST** stop;
2. existing refresh authority **MUST** fail;
3. delegated keys **MUST** be rejected;
4. Event Subscriptions under the Grant **MUST** terminate; and
5. private Event delivery under the Grant **MUST** cease.

### Rationale

The requirement propagates deletion, revocation and migration without overstating guarantees or replacing canonical enforcement.

### Source

- REM-10-147
- `design-notes/10-event-and-synchronisation-model.md`, Sections 46–50

### Related Invariants

- CI-03
- CI-04
- CI-08

---

## REL-EVT-110

### Title

Canonical revocation enforcement despite Event delay

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

The canonical authorisation Service **MUST** enforce Permission revocation even if the corresponding revocation Event is delayed.

### Rationale

The requirement propagates deletion, revocation and migration without overstating guarantees or replacing canonical enforcement.

### Source

- REM-10-148
- `design-notes/10-event-and-synchronisation-model.md`, Sections 46–50

### Related Invariants

- CI-03
- CI-04
- CI-08

---

## REL-EVT-111

### Title

Revocation Event does not replace enforcement

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Permission-revocation Event ****MUST** NOT** be treated as replacing canonical revocation enforcement.

### Rationale

The requirement propagates deletion, revocation and migration without overstating guarantees or replacing canonical enforcement.

### Source

- REM-10-149
- `design-notes/10-event-and-synchronisation-model.md`, Sections 46–50

### Related Invariants

- CI-03
- CI-04
- CI-08

---

## REL-EVT-112

### Title

Application migration-Event handling

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Applications **SHOULD** use migration Events to:

1. avoid stale writes;
2. refresh Identity resolution;
3. obtain new Provider-issued credentials;
4. resume Event Subscriptions; and
5. update caches.

### Rationale

The requirement propagates deletion, revocation and migration without overstating guarantees or replacing canonical enforcement.

### Source

- REM-10-151
- `design-notes/10-event-and-synchronisation-model.md`, Sections 46–50

### Related Invariants

- CI-03
- CI-04
- CI-08

---

## REL-EVT-113

### Title

Final source Event

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

After successful migration, the source Provider **SHOULD** publish a final Event containing:

1. the final source Event Cursor;
2. the final Repository Head;
3. the destination Identity Document reference;
4. the migration effective time; and
5. the source write status.

### Rationale

The requirement propagates deletion, revocation and migration without overstating guarantees or replacing canonical enforcement.

### Source

- REM-10-152
- `design-notes/10-event-and-synchronisation-model.md`, Sections 46–50

### Related Invariants

- CI-03
- CI-04
- CI-08

---

## REL-EVT-114

### Title

Destination stream from migrated canonical head

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

The destination Provider **SHOULD** establish its Event Stream from the migrated final Repository Head.

### Rationale

The requirement propagates deletion, revocation and migration without overstating guarantees or replacing canonical enforcement.

### Source

- REM-10-153
- `design-notes/10-event-and-synchronisation-model.md`, Sections 46–50

### Related Invariants

- CI-03
- CI-04
- CI-08

---

## REL-EVT-115

### Title

No unsolicited historical replay

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

The destination Provider ****MUST** NOT** replay the entire Repository history as new activity unless the subscriber explicitly requests historical Backfill.

### Rationale

The requirement propagates deletion, revocation and migration without overstating guarantees or replacing canonical enforcement.

### Source

- REM-10-154
- `design-notes/10-event-and-synchronisation-model.md`, Sections 46–50

### Related Invariants

- CI-03
- CI-04
- CI-08

---

## REL-EVT-116

### Title

Migration-start cursor

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A destination Event Stream **MAY** begin with an Event Cursor representing migration start at the canonical Repository Head.

### Rationale

The requirement propagates deletion, revocation and migration without overstating guarantees or replacing canonical enforcement.

### Source

- REM-10-155
- `design-notes/10-event-and-synchronisation-model.md`, Sections 46–50

### Related Invariants

- CI-03
- CI-04
- CI-08

---

# 4. Non-Normative Material Accounting

- `REM-10-150`: Migration Event Types are non-normative examples.

No deletion deadline, retention period, migration Event Type vocabulary or cursor encoding is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-10-143–155` appears in a Source field. The migration Event examples remain non-normative. All four deletion-policy properties, five revocation effects, five migration responses and five final-source fields remain complete.

---

# 6. Editorial QA

- Coverage: Sections 46–50; `REM-10-143–155`.
- Numbering: `REL-EVT-105–116`, continuous after `REL-EVT-104`.
- Deletion notification does not become a universal copy-destruction guarantee.
- Canonical revocation remains effective despite Event delay.
- Revocation Events do not replace enforcement.
- Migration establishes a clean source/destination boundary.
- Historical Events cannot be replayed as new activity absent explicit Backfill.
- Every requirement cites reviewed REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 10 preserves canonical enforcement and migration continuity while keeping operational and contractual deletion limits visible.

This part is ready for founder review and later canonical assembly.
