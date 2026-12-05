# EA-05-10 — Event and Synchronisation Requirements Catalogue

## Part 23 — Retention Recovery, Multi-Source Coordination and Consistency

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Event and Synchronisation  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines retention-gap recovery, multi-source coordination, duplicate suppression, consistency checks and canonical convergence.

The authoritative design source remains `design-notes/10-event-and-synchronisation-model.md`.

---

# 2. Scope

This part covers Sections 111–115 and `REM-10-333–349`. Section 116 and later notification and correction requirements are deferred.

---

# 3. Requirements

---

## REL-EVT-258

### Title

Retention-exceeded resynchronisation status

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

When subscriber lag exceeds Event-retention limits, the Event Source **SHOULD** report that the requested Event Cursor is unavailable and canonical resynchronisation is required.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-333
- `design-notes/10-event-and-synchronisation-model.md`, Sections 111–115

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-259

### Title

Retention-exceeded recovery sources

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

After Event-retention limits prevent cursor continuation, the subscriber **SHOULD** use:

1. the latest Snapshot;
2. Commit history;
3. collection Synchronisation; or
4. migration mapping.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-334
- `design-notes/10-event-and-synchronisation-model.md`, Sections 111–115

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-260

### Title

Multi-Provider Event domains

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

Separate Providers **MAY** emit Events for:

1. Relay Identity;
2. Repository;
3. Vault;
4. Blobs; and
5. Permissions.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-337
- `design-notes/10-event-and-synchronisation-model.md`, Sections 111–115

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-261

### Title

Multi-source authority metadata

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Each Event Source **MUST** have:

1. a clear authority domain;
2. a separate Event Cursor;
3. separate signing keys;
4. a discoverable Delivery Endpoint; and
5. defined Event Types.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-338
- `design-notes/10-event-and-synchronisation-model.md`, Sections 111–115

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-262

### Title

No universal Provider-stream assumption

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

Applications **MUST NOT** assume that Relay uses one universal Provider Event Stream.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-339
- `design-notes/10-event-and-synchronisation-model.md`, Sections 111–115

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-263

### Title

No required global distributed transaction

**Level:** Interoperability

**Normative Keyword:** **SHOULD NOT**

### Statement

Relay v0.1 **SHOULD NOT** require one global distributed transaction across all Services.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-341
- `design-notes/10-event-and-synchronisation-model.md`, Sections 111–115

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-264

### Title

Attributable cross-source reconciliation

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Each Event Source **MUST** emit attributable Events, and participating systems **MUST** reconcile cross-source workflows through canonical state and workflow identifiers.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-342
- `design-notes/10-event-and-synchronisation-model.md`, Sections 111–115

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-265

### Title

Derived-system eventual consistency

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

Derived systems **MAY** be eventually consistent.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-343
- `design-notes/10-event-and-synchronisation-model.md`, Sections 111–115

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-266

### Title

Canonical-before-derived update

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

Canonical Repository state **MAY** update before derived systems reflect the change.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-345
- `design-notes/10-event-and-synchronisation-model.md`, Sections 111–115

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-267

### Title

Material stale-state disclosure

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Applications **SHOULD** disclose stale or delayed derived state where materially relevant.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-346
- `design-notes/10-event-and-synchronisation-model.md`, Sections 111–115

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-268

### Title

Strong-consistency operations

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Stronger consistency **MUST** apply to:

1. Repository Commit acceptance;
2. Permission Grant revocation;
3. migration activation;
4. key rotation; and
5. fork resolution.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-347
- `design-notes/10-event-and-synchronisation-model.md`, Sections 111–115

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-269

### Title

Direct authoritative enforcement

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

The authoritative Service **MUST** directly enforce each strong-consistency operation.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-348
- `design-notes/10-event-and-synchronisation-model.md`, Sections 111–115

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-270

### Title

Eventual delivery cannot weaken security decision

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

Eventual Event delivery **MUST NOT** weaken a canonical security decision.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-349
- `design-notes/10-event-and-synchronisation-model.md`, Sections 111–115

### Related Invariants

- CI-03
- CI-08
- CI-12

---

# 4. Non-Normative and Deferred Material Accounting

- `REM-10-335`: Resynchronisation message is non-normative remains non-normative.
- `REM-10-336`: Unbundled architecture is non-normative context remains non-normative.
- `REM-10-340`: Cross-source workflow is non-normative context remains non-normative.
- `REM-10-344`: Eventually consistent systems are non-normative examples remains non-normative.

No illustrative payload, endpoint, transport binding, storage layout or Provider-specific mechanism is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-10-333–349` appears in a Source field. Every non-normative, open-question or non-modal provisional entry remains explicitly accounted for. Conditions, exceptions and qualifications remain source ordered.

---

# 6. Editorial QA

- Coverage: Sections 111–115; `REM-10-333–349`.
- Numbering: `REL-EVT-258–270`, continuous after `REL-EVT-257`.
- Normative entries: 13; accounted non-normative or deferred entries: 4.
- Statements preserve source modals, lists, conditions and qualifications.
- Provisional classifications, if present, remain visibly marked.
- No non-normative example is promoted to a protocol requirement.
- Every requirement cites reviewed REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 23 keeps operational signals subordinate to canonical Repository truth and explicit authority.

This part is ready for founder review and later canonical assembly.
