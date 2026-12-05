# EA-05-10 — Event and Synchronisation Requirements Catalogue

## Part 17 — Aggregate Ordering, Firehoses and Event Provenance

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Event and Synchronisation  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines aggregate ordering, firehoses, Event provenance, canonical anchoring and subscriber verification.

The authoritative design source remains `design-notes/10-event-and-synchronisation-model.md`.

---

# 2. Scope

This part covers Sections 81–85 and `REM-10-244–261`. Section 86 and later Event-schema requirements are deferred.

---

# 3. Requirements

---

## REL-EVT-188

### Title

Aggregator delivery sequence

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

An aggregation Service **MAY** assign its own sequence for Event delivery.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-244
- `design-notes/10-event-and-synchronisation-model.md`, Sections 81–85

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-189

### Title

Aggregator sequence meaning

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

An aggregator-assigned sequence **MUST** be treated as representing the order observed by that aggregator.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-245
- `design-notes/10-event-and-synchronisation-model.md`, Sections 81–85

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-190

### Title

No universal truth from aggregator order

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

An aggregator-assigned sequence **MUST NOT** be treated as establishing universal chronological truth across Repositories.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-246
- `design-notes/10-event-and-synchronisation-model.md`, Sections 81–85

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-191

### Title

Original source metadata availability

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Original Event Source metadata **MUST** remain available after aggregation.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-247
- `design-notes/10-event-and-synchronisation-model.md`, Sections 81–85

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-192

### Title

Firehose Service

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A Firehose Service **MAY** expose a high-volume Event Stream of public Relay activity.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-248
- `design-notes/10-event-and-synchronisation-model.md`, Sections 81–85

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-193

### Title

Firehose public-distribution boundary

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Firehose access **MUST** remain limited to information that is intentionally public and allowed for Firehose distribution.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-250
- `design-notes/10-event-and-synchronisation-model.md`, Sections 81–85

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-194

### Title

Visibility separate from usage rights and law

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Technical visibility **MUST** be treated as separate from usage rights and legal restrictions.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-251
- `design-notes/10-event-and-synchronisation-model.md`, Sections 81–85

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-195

### Title

No required single global Firehose

**Level:** Interoperability

**Normative Keyword:** **SHOULD NOT**

### Statement

Relay **SHOULD NOT** require one global public Firehose Service.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-252
- `design-notes/10-event-and-synchronisation-model.md`, Sections 81–85

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-196

### Title

Multiple aggregators

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

Multiple Event aggregation Services **MAY** exist.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-253
- `design-notes/10-event-and-synchronisation-model.md`, Sections 81–85

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-197

### Title

Application aggregation-source choice

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

Applications **MAY** choose:

1. direct Repository Events;
2. regional aggregators;
3. topic aggregators;
4. public-interest archives; or
5. commercial Indexing Services.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-254
- `design-notes/10-event-and-synchronisation-model.md`, Sections 81–85

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-198

### Title

Event-generation provenance

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

An Event **SHOULD** identify how it was generated.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-256
- `design-notes/10-event-and-synchronisation-model.md`, Sections 81–85

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-199

### Title

Republished Event provenance retention

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A republished Event **MUST** retain its original Event Source and Event Identifier.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-258
- `design-notes/10-event-and-synchronisation-model.md`, Sections 81–85

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-200

### Title

Derived Events are not automatically canonical

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

A derived Event **MUST NOT** be treated as a canonical Repository Event unless explicitly accepted into a Repository.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-260
- `design-notes/10-event-and-synchronisation-model.md`, Sections 81–85

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-201

### Title

Derived Event producer and inputs

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A derived Event **MUST** identify its producer and source inputs where appropriate.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-261
- `design-notes/10-event-and-synchronisation-model.md`, Sections 81–85

### Related Invariants

- CI-03
- CI-08
- CI-12

---

# 4. Non-Normative and Deferred Material Accounting

- `REM-10-249`: Firehose uses are non-normative context remains non-normative.
- `REM-10-255`: Decentralisation effect is non-normative rationale remains non-normative.
- `REM-10-257`: Event-provenance modes are non-normative examples remains non-normative.
- `REM-10-259`: Derived Event examples are non-normative remains non-normative.

No illustrative payload, endpoint, transport binding, storage layout or Provider-specific mechanism is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-10-244–261` appears in a Source field. Every non-normative, open-question or non-modal provisional entry remains explicitly accounted for. Qualifications and scope boundaries are preserved from the reviewed REM evidence.

---

# 6. Editorial QA

- Coverage: Sections 81–85; `REM-10-244–261`.
- Numbering: `REL-EVT-188–201`, continuous after `REL-EVT-187`.
- Normative entries: 14; accounted non-normative or deferred entries: 4.
- Statements preserve source modals, lists, conditions and qualifications.
- No non-normative example is promoted to a protocol requirement.
- Every requirement cites reviewed REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 17 preserves the distinction between canonical Repository truth and operational Event or Synchronisation mechanisms.

This part is ready for founder review and later canonical assembly.
