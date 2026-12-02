# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 15 — Event Subscription Continuity

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines subscriber notification, historical-event replay treatment and qualified event-cursor continuity across migration.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Sections 39–40 and verified REM-06 entries `REM-06-269` through `REM-06-274`.

Possible event-transition mechanisms and the illustrated cursor object remain non-normative.

---

# 3. Requirements

---

## REL-MIG-242

### Title

Event Subscribers Informed Of Provider Change

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

Applications subscribed to repository events **MUST** be informed of the provider change.

### Rationale

Notification enables subscribers to refresh resolution and re-establish event delivery against the destination.

### Source

- REM-06-269
- `design-notes/06-migration-and-portability-model.md`, Section 39

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-243

### Title

Avoid Replaying Historical Events As New

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The Destination Provider **SHOULD** avoid replaying historical repository events as though they were new events.

### Rationale

Distinguishing history from new activity prevents duplicate subscriber effects and false event chronology.

### Source

- REM-06-271
- `design-notes/06-migration-and-portability-model.md`, Section 39

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-244

### Title

Preserve Event Cursor Or Final Marker Where Supported

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Where supported, migration **MAY** preserve an event cursor or final Source Provider event marker.

### Rationale

A preserved position can provide a precise handover boundary without requiring all historical events to appear new.

### Source

- REM-06-272
- `design-notes/06-migration-and-portability-model.md`, Section 40

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-245

### Title

Resume From Correct Repository State

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

An application **MAY** use a preserved event cursor or final source marker to resume event processing from the correct repository state.

### Rationale

Cursor-based resumption lets a subscriber continue from the migration boundary while avoiding duplicate treatment of prior history.

### Source

- REM-06-274
- `design-notes/06-migration-and-portability-model.md`, Section 40

### Related Invariants

- CI-03
- CI-07
- CI-12

---

# 4. Non-Normative Accounting

## REM-06-270 — Event-transition mechanisms

A signed migration event, final Source Provider event, identity-resolution refresh, destination subscription renewal and event-cursor handover remain **non-normative examples** of possible mechanisms. They do not establish the final event-transition mechanism and generate no catalogue identifier.

## REM-06-273 — Event-cursor JSON

The illustrated association between a final Source Provider cursor and a Destination Provider starting Repository Head remains a **non-normative example**. It establishes no final field names, cursor syntax or serialisation and generates no catalogue identifier.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-269`–`REM-06-274`.
- All six entries are represented or explicitly accounted for.
- Section 41 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-241`.
- Current range: `REL-MIG-242`–`REL-MIG-245`.
- The four identifiers are continuous and unique.

### Normative-strength verification

- Subscriber notification retains `MUST`.
- Historical replay treatment retains `SHOULD`.
- Cursor preservation and cursor-based resumption retain qualified `MAY` permissions.
- Mechanism and cursor-object examples remain explicitly non-normative.

### Traceability verification

Every normative requirement cites its verified REM-06 entry and source section. Both example entries remain outside normative numbering.

---

# Editorial Review Notes

Part 15 requires provider-change notification, prevents historical events from being misrepresented as new, and permits supported cursor handover without standardising a mechanism or wire format prematurely.

This part is ready for founder review and later canonical assembly.
