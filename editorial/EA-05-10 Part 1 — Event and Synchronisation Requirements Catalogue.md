# EA-05-10 — Event and Synchronisation Requirements Catalogue

## Part 1 — Event Foundations, Canonical Boundaries and Core Components

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Event and Synchronisation  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Relay Event foundations, authorised change awareness, canonical-state boundaries, the model's required components and permitted Event purposes.

The authoritative design source remains `design-notes/10-event-and-synchronisation-model.md`.

---

# 2. Scope

This part covers Sections 1–5 and `REM-10-001–015`. Section 6 and later Event Source requirements are deferred.

---

# 3. Requirements

---

## REL-EVT-001

### Title

Relay Event Definition

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Relay Event **MUST** be treated as a structured notification that a meaningful change has occurred within a Relay Identity, Repository, Permission system, Relationship graph or associated Service.

### Rationale

A common definition distinguishes Event signalling from the changed object itself.

### Source

- REM-10-001
- `design-notes/10-event-and-synchronisation-model.md`, Sections 1–5

### Related Invariants

- CI-03
- CI-08

---

## REL-EVT-002

### Title

Authorised Change-Awareness Model

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Event and Synchronisation Model **MUST** define how authorised systems learn about relevant changes without repeatedly downloading and comparing entire Repositories.

### Rationale

Authorised incremental awareness is the model's operational scope.

### Source

- REM-10-002
- `design-notes/10-event-and-synchronisation-model.md`, Sections 1–5

### Related Invariants

- CI-08
- CI-12

---

## REL-EVT-003

### Title

Event Is Not Automatically Canonical

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Relay Event **MUST NOT** be treated as automatically being the canonical source of the change it describes.

### Rationale

Notification cannot displace the authority that accepted the change.

### Source

- REM-10-004
- `design-notes/10-event-and-synchronisation-model.md`, Sections 1–5

### Related Invariants

- CI-03
- CI-08

---

## REL-EVT-004

### Title

Underlying Signed State Remains Canonical

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

The underlying signed Identity, Repository or authority Record **MUST** remain the canonical source for the change described by a Relay Event.

### Rationale

Canonical proof remains anchored in signed authoritative state.

### Source

- REM-10-005
- `design-notes/10-event-and-synchronisation-model.md`, Sections 1–5

### Related Invariants

- CI-03
- CI-08

---

## REL-EVT-005

### Title

Canonical Inspection or Synchronisation Signal

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A receiving system **SHOULD** use a Relay Event as a signal to inspect or synchronise the applicable canonical state.

### Rationale

Event consumption directs the receiver back to authoritative state.

### Source

- REM-10-006
- `design-notes/10-event-and-synchronisation-model.md`, Sections 1–5

### Related Invariants

- CI-03
- CI-08

---

## REL-EVT-006

### Title

Authorised Event-Service Capabilities

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The Event and Synchronisation Model **SHOULD** enable authorised Services to react promptly, maintain local Indexes, refresh cached Records, stop access after revocation, follow migrations, deliver notifications, synchronise offline devices, detect missing updates and resume after interruption.

### Rationale

All nine source capabilities define the intended operational benefit of Event awareness.

### Source

- REM-10-008
- `design-notes/10-event-and-synchronisation-model.md`, Sections 1–5

### Related Invariants

- CI-08
- CI-12

---

## REL-EVT-007

### Title

Awareness without Competing Truth

**Level:** Constitutional

**Normative Keyword:** **MUST / MUST NOT**

### Statement

Relay Events **MUST** accelerate awareness of canonical changes and **MUST NOT** become a second competing source of truth.

### Rationale

Prompt awareness and singular canonical authority are complementary model requirements.

### Source

- REM-10-009
- `design-notes/10-event-and-synchronisation-model.md`, Sections 1–5

### Related Invariants

- CI-03
- CI-08

---

## REL-EVT-008

### Title

Event-Model Core Components

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

The Event and Synchronisation Model **MUST** contain Event, Event Type, Event Source, Event Subject, Event Cursor, Event Stream, Subscription, Delivery Endpoint, Delivery Attempt, Acknowledgement, Replay, Synchronisation Session, Change Set, Snapshot, Gap Detection, Backfill, Delivery Signature and Filtering Rule.

### Rationale

All eighteen components define the model's required conceptual surface.

### Source

- REM-10-010
- `design-notes/10-event-and-synchronisation-model.md`, Sections 1–5

### Related Invariants

- CI-08
- CI-12

---

## REL-EVT-009

### Title

Structured Change-or-Condition Notification

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Relay Event **MUST** be a structured notification that describes a change or condition.

### Rationale

The definition supports machine-readable signalling without asserting canonical truth.

### Source

- REM-10-011
- `design-notes/10-event-and-synchronisation-model.md`, Sections 1–5

### Related Invariants

- CI-03
- CI-08

---

## REL-EVT-010

### Title

Permitted Event Purposes

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A Relay Event **MAY** serve one or more notification, Synchronisation, security-signalling, operational-signalling, Index-maintenance or user-experience purposes.

### Rationale

Multi-purpose Events remain permitted without requiring each Event to serve every role.

### Source

- REM-10-014
- `design-notes/10-event-and-synchronisation-model.md`, Sections 1–5

### Related Invariants

- CI-08
- CI-12

---

## REL-EVT-011

### Title

No Universal End-User Display Assumption

**Level:** Application

**Normative Keyword:** **MUST NOT**

### Statement

Applications **MUST NOT** assume that every Relay Event is intended for end-user display.

### Rationale

Protocol Events and Application presentation remain separate.

### Source

- REM-10-015
- `design-notes/10-event-and-synchronisation-model.md`, Sections 1–5

### Related Invariants

- CI-04
- CI-08

---

# 4. Non-Normative and Provisional Material Accounting

- `REM-10-003`: change categories remain non-normative examples.
- `REM-10-007`: ecosystem participants remain non-normative context.
- `REM-10-012`: the JSON Event and its fields remain a non-normative serialisation example.
- `REM-10-013`: exact Event serialisation remains a **Provisional Design Boundary** and receives no ordinary requirement identifier.

No Event Type vocabulary, actor set, JSON field name, identifier syntax, cursor encoding or timestamp representation is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-10-001–015` appears in a Source field. All three non-normative entries and the provisional serialisation boundary remain individually accounted for outside ordinary catalogue numbering. All eighteen core components and all nine authorised-Service capabilities remain explicit.

---

# 6. Editorial QA

- Coverage: Sections 1–5; `REM-10-001–015`.
- Numbering: `REL-EVT-001–011`.
- Event notification remains distinct from canonical state.
- The underlying signed authority Record remains canonical.
- Both awareness and non-competing-truth effects retain mandatory force.
- Event purposes retain permission strength.
- End-user display remains an Application decision rather than a universal Event assumption.
- Every requirement cites reviewed REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 1 establishes Event signalling and canonical proof as complementary rather than competing mechanisms, without settling the provisional wire representation.

This part is ready for founder review and later assembly into the eventual `EA-05-10 — Event and Synchronisation Requirements Catalogue v1.0`.
