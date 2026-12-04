# EA-05-10 — Event and Synchronisation Requirements Catalogue

## Part 8 — Retry, Dead-Letter Handling, Batching, Coalescing and Security-Critical Events

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Event and Synchronisation  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines delivery retry, visible failure status, dead-letter recovery, Event batching, constrained coalescing and security-critical Event treatment.

The authoritative design source remains `design-notes/10-event-and-synchronisation-model.md`.

---

# 2. Scope

This part covers Sections 36–40 and `REM-10-112–127`. Section 41 and later privacy requirements are deferred.

---

# 3. Requirements

---

## REL-EVT-081

### Title

Temporary-failure retry methods

**Level:** Implementation

**Normative Keyword:** **MAY**

### Statement

When Event delivery fails temporarily, the Event Source **MAY** retry using:

1. increasing delay;
2. capped exponential backoff;
3. retry limits;
4. dead-letter handling; or
5. pull-based recovery.

### Rationale

The requirement preserves retry identity, observable failure, auditable batching and cautious treatment of security-sensitive change.

### Source

- REM-10-112
- `design-notes/10-event-and-synchronisation-model.md`, Sections 36–40

### Related Invariants

- CI-08
- CI-12

---

## REL-EVT-082

### Title

Retry retains Event Identifier

**Level:** Security

**Normative Keyword:** **MUST**

### Statement

A delivery retry **MUST** retain the same Event Identifier.

### Rationale

The requirement preserves retry identity, observable failure, auditable batching and cautious treatment of security-sensitive change.

### Source

- REM-10-113
- `design-notes/10-event-and-synchronisation-model.md`, Sections 36–40

### Related Invariants

- CI-08
- CI-12

---

## REL-EVT-083

### Title

No invisible indefinite retry

**Level:** Implementation

**Normative Keyword:** **SHOULD NOT**

### Statement

An Event Source ****SHOULD** NOT** retry delivery indefinitely without exposing the delivery-failure status.

### Rationale

The requirement preserves retry identity, observable failure, auditable batching and cautious treatment of security-sensitive change.

### Source

- REM-10-114
- `design-notes/10-event-and-synchronisation-model.md`, Sections 36–40

### Related Invariants

- CI-08
- CI-12

---

## REL-EVT-084

### Title

Dead-letter state

**Level:** Implementation

**Normative Keyword:** **MAY**

### Statement

An Event **MAY** enter a dead-letter state when repeated delivery attempts fail.

### Rationale

The requirement preserves retry identity, observable failure, auditable batching and cautious treatment of security-sensitive change.

### Source

- REM-10-115
- `design-notes/10-event-and-synchronisation-model.md`, Sections 36–40

### Related Invariants

- CI-08
- CI-12

---

## REL-EVT-085

### Title

Dead-letter record

**Level:** Implementation

**Normative Keyword:** **SHOULD**

### Statement

For a dead-letter Event, the system **SHOULD** record:

1. the Subscription;
2. the Event;
3. the delivery attempts;
4. the last error;
5. the first failure time;
6. the last failure time; and
7. the recommended action.

### Rationale

The requirement preserves retry identity, observable failure, auditable batching and cautious treatment of security-sensitive change.

### Source

- REM-10-116
- `design-notes/10-event-and-synchronisation-model.md`, Sections 36–40

### Related Invariants

- CI-08
- CI-12

---

## REL-EVT-086

### Title

Dead-letter recovery actions

**Level:** Implementation

**Normative Keyword:** **MAY**

### Statement

For a dead-letter Event, the subscriber or user **MAY**:

1. repair the Delivery Endpoint;
2. request Replay;
3. switch delivery method; or
4. terminate the Subscription.

### Rationale

The requirement preserves retry identity, observable failure, auditable batching and cautious treatment of security-sensitive change.

### Source

- REM-10-117
- `design-notes/10-event-and-synchronisation-model.md`, Sections 36–40

### Related Invariants

- CI-08
- CI-12

---

## REL-EVT-087

### Title

Event batching

**Level:** Implementation

**Normative Keyword:** **MAY**

### Statement

Multiple Events **MAY** be delivered in one Event batch.

### Rationale

The requirement preserves retry identity, observable failure, auditable batching and cautious treatment of security-sensitive change.

### Source

- REM-10-118
- `design-notes/10-event-and-synchronisation-model.md`, Sections 36–40

### Related Invariants

- CI-08
- CI-12

---

## REL-EVT-088

### Title

Event batch metadata

**Level:** Implementation

**Normative Keyword:** **SHOULD**

### Statement

An Event batch **SHOULD** identify:

1. the batch identifier;
2. the Event Source;
3. the Subscription;
4. the first Event Cursor;
5. the last Event Cursor;
6. the Event count; and
7. the Delivery Signature.

### Rationale

The requirement preserves retry identity, observable failure, auditable batching and cautious treatment of security-sensitive change.

### Source

- REM-10-119
- `design-notes/10-event-and-synchronisation-model.md`, Sections 36–40

### Related Invariants

- CI-08
- CI-12

---

## REL-EVT-089

### Title

Per-Event batch processing result

**Level:** Implementation

**Normative Keyword:** **SHOULD**

### Statement

An Event-batch receiver **SHOULD** be able to determine which Events in the batch were processed successfully.

### Rationale

The requirement preserves retry identity, observable failure, auditable batching and cautious treatment of security-sensitive change.

### Source

- REM-10-120
- `design-notes/10-event-and-synchronisation-model.md`, Sections 36–40

### Related Invariants

- CI-08
- CI-12

---

## REL-EVT-090

### Title

Batching preserves Event identity and order

**Level:** Security

**Normative Keyword:** **MUST NOT**

### Statement

Event batching ****MUST** NOT** obscure individual Event identity or order.

### Rationale

The requirement preserves retry identity, observable failure, auditable batching and cautious treatment of security-sensitive change.

### Source

- REM-10-121
- `design-notes/10-event-and-synchronisation-model.md`, Sections 36–40

### Related Invariants

- CI-08
- CI-12

---

## REL-EVT-091

### Title

Event coalescing

**Level:** Implementation

**Normative Keyword:** **MAY**

### Statement

High-volume Event Types **MAY** be coalesced.

### Rationale

The requirement preserves retry identity, observable failure, auditable batching and cautious treatment of security-sensitive change.

### Source

- REM-10-122
- `design-notes/10-event-and-synchronisation-model.md`, Sections 36–40

### Related Invariants

- CI-08
- CI-12

---

## REL-EVT-092

### Title

Coalescing where latest state matters

**Level:** Implementation

**Normative Keyword:** **SHOULD**

### Statement

Event coalescing **SHOULD** be limited to cases where only the latest state matters.

### Rationale

The requirement preserves retry identity, observable failure, auditable batching and cautious treatment of security-sensitive change.

### Source

- REM-10-124
- `design-notes/10-event-and-synchronisation-model.md`, Sections 36–40

### Related Invariants

- CI-08
- CI-12

---

## REL-EVT-093

### Title

Events unsuitable for coalescing

**Level:** Implementation

**Normative Keyword:** **SHOULD NOT**

### Statement

Events concerning security, Permission revocation, financial or legal matters, Repository Commit replication or auditable authority changes ****SHOULD** NOT** be coalesced.

### Rationale

The requirement preserves retry identity, observable failure, auditable batching and cautious treatment of security-sensitive change.

### Source

- REM-10-125
- `design-notes/10-event-and-synchronisation-model.md`, Sections 36–40

### Related Invariants

- CI-08
- CI-12

---

## REL-EVT-094

### Title

Security-critical Event treatment

**Level:** Implementation

**Normative Keyword:** **SHOULD**

### Statement

Security-critical Events **SHOULD** receive:

1. high delivery priority;
2. durable retention;
3. limited coalescing;
4. explicit Acknowledgement;
5. rapid pull availability; and
6. canonical confirmation.

### Rationale

The requirement preserves retry identity, observable failure, auditable batching and cautious treatment of security-sensitive change.

### Source

- REM-10-127
- `design-notes/10-event-and-synchronisation-model.md`, Sections 36–40

### Related Invariants

- CI-08
- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-10-123`: Profile-update coalescing is non-normative.
- `REM-10-126`: Security-critical Event Type names are non-normative.

No retry schedule, dead-letter store, batch encoding, profile notification or security Event Type vocabulary is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-10-112–127` appears in a Source field. Both non-normative examples remain accounted for. All five retry methods, seven dead-letter fields, four recovery actions, seven batch fields and six security-critical treatments remain explicit.

---

# 6. Editorial QA

- Coverage: Sections 36–40; `REM-10-112–127`.
- Numbering: `REL-EVT-081–094`, continuous after `REL-EVT-080`.
- Retries retain Event identity and expose indefinite failure.
- Batching cannot obscure Event identity or order.
- Coalescing retains the latest-state criterion and protected-category exclusions.
- Security-critical treatment retains recommendation strength.
- Every requirement cites reviewed REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 8 permits efficient delivery controls without sacrificing Event identity, auditability or security-sensitive handling.

This part is ready for founder review and later canonical assembly.
