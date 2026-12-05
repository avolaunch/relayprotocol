# EA-05-10 — Event and Synchronisation Requirements Catalogue

## Part 16 — Backup, Index, Feed, Notification and Aggregation

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Event and Synchronisation  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines backup Synchronisation, search-index updates, feed generation, notifications and aggregated Event Streams.

The authoritative design source remains `design-notes/10-event-and-synchronisation-model.md`.

---

# 2. Scope

This part covers Sections 76–80 and `REM-10-227–243`. Section 81 and later aggregate-ordering requirements are deferred.

---

# 3. Requirements

---

## REL-EVT-173

### Title

Backup Provider contents

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A backup Provider **MAY** maintain:

1. complete Commits;
2. encrypted Blobs;
3. Identity Document history; and
4. verification metadata.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-227
- `design-notes/10-event-and-synchronisation-model.md`, Sections 76–80

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-174

### Title

Durable gap-detecting backup Synchronisation

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Backup Synchronisation **SHOULD** be durable and capable of detecting missing changes.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-228
- `design-notes/10-event-and-synchronisation-model.md`, Sections 76–80

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-175

### Title

Best-effort notification backup insufficiency

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

A backup based only on best-effort notifications without verified Commit continuity **MUST NOT** be treated as sufficient for emergency restoration.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-229
- `design-notes/10-event-and-synchronisation-model.md`, Sections 76–80

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-176

### Title

Indexer authorised scope

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

An Indexer **MAY** synchronise only public Records or Records within its authorised scope.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-230
- `design-notes/10-event-and-synchronisation-model.md`, Sections 76–80

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-177

### Title

Index provenance metadata

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

An Indexer **SHOULD** maintain:

1. the source Record URI;
2. observed Record version;
3. observed Repository Head;
4. indexing time;
5. deletion state; and
6. source visibility.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-231
- `design-notes/10-event-and-synchronisation-model.md`, Sections 76–80

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-178

### Title

Index deletion and visibility updates

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

An Index **MUST** remove or update affected Records after receiving deletion or visibility-change Events, subject to the Indexer's disclosed policy.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-232
- `design-notes/10-event-and-synchronisation-model.md`, Sections 76–80

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-179

### Title

Feed-service Event Subscription

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A feed Service **MAY** subscribe to public Record and Relationship Events.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-233
- `design-notes/10-event-and-synchronisation-model.md`, Sections 76–80

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-180

### Title

Derived feed types

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A feed Service **MAY** derive:

1. chronological feeds;
2. topic feeds;
3. Relationship feeds; and
4. recommended feeds.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-234
- `design-notes/10-event-and-synchronisation-model.md`, Sections 76–80

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-181

### Title

Feed-entry projection status

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Feed entries **MUST** be treated as projections.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-235
- `design-notes/10-event-and-synchronisation-model.md`, Sections 76–80

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-182

### Title

Canonical feed Records remain in source Repositories

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Canonical Records represented by feed entries **MUST** remain in their source Repositories.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-236
- `design-notes/10-event-and-synchronisation-model.md`, Sections 76–80

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-183

### Title

Local or derived notification

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A notification **MAY** be local or derived.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-238
- `design-notes/10-event-and-synchronisation-model.md`, Sections 76–80

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-184

### Title

Notification canonical reference

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A notification **SHOULD** retain a reference to its canonical subject Event or Record.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-239
- `design-notes/10-event-and-synchronisation-model.md`, Sections 76–80

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-185

### Title

Multi-Repository Event aggregation

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

An aggregation Service **MAY** combine Events from multiple Repositories.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-240
- `design-notes/10-event-and-synchronisation-model.md`, Sections 76–80

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-186

### Title

Aggregator provenance preservation

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

An aggregation Service **MUST** preserve:

1. the original Event Source;
2. the Event Identifier;
3. the Event Subject;
4. canonical references;
5. the original Event Cursor where meaningful; and
6. aggregation receipt time.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-242
- `design-notes/10-event-and-synchronisation-model.md`, Sections 76–80

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-187

### Title

Aggregator source-attribution preservation

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

An aggregation Service **MUST NOT** replace original Event Source attribution.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-243
- `design-notes/10-event-and-synchronisation-model.md`, Sections 76–80

### Related Invariants

- CI-03
- CI-08
- CI-12

---

# 4. Non-Normative and Deferred Material Accounting

- `REM-10-237`: Notification Event examples are non-normative remains non-normative.
- `REM-10-241`: Aggregation-stream examples are non-normative remains non-normative.

No illustrative payload, endpoint, transport binding, storage layout or Provider-specific mechanism is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-10-227–243` appears in a Source field. Every non-normative, open-question or non-modal provisional entry remains explicitly accounted for. Qualifications and scope boundaries are preserved from the reviewed REM evidence.

---

# 6. Editorial QA

- Coverage: Sections 76–80; `REM-10-227–243`.
- Numbering: `REL-EVT-173–187`, continuous after `REL-EVT-172`.
- Normative entries: 15; accounted non-normative or deferred entries: 2.
- Statements preserve source modals, lists, conditions and qualifications.
- No non-normative example is promoted to a protocol requirement.
- Every requirement cites reviewed REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 16 preserves the distinction between canonical Repository truth and operational Event or Synchronisation mechanisms.

This part is ready for founder review and later canonical assembly.
