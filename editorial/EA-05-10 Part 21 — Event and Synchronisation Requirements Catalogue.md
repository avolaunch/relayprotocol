# EA-05-10 — Event and Synchronisation Requirements Catalogue

## Part 21 — Receipts, Failures, Forks and Recovery

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Event and Synchronisation  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines processing receipts, failure Events, fork detection, canonical recovery and Synchronisation resumption.

The authoritative design source remains `design-notes/10-event-and-synchronisation-model.md`.

---

# 2. Scope

This part covers Sections 101–105 and `REM-10-307–317`. Section 106 and later Blob Synchronisation requirements are deferred.

---

# 3. Requirements

---

## REL-EVT-236

### Title

Synchronisation receipt claim evidence

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A Synchronisation receipt **MUST** be treated as evidence of what the consumer claims to have synchronised.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-308
- `design-notes/10-event-and-synchronisation-model.md`, Sections 101–105

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-237

### Title

Synchronisation-failure report

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A Synchronisation failure **SHOULD** report:

1. last verified Repository Head;
2. expected target Repository Head;
3. missing Commits;
4. invalid signatures;
5. unavailable Blobs;
6. Schema failures;
7. authority failure; and
8. retry status.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-309
- `design-notes/10-event-and-synchronisation-model.md`, Sections 101–105

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-238

### Title

No verified-head advancement beyond verification

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

A consumer **MUST NOT** advance its recorded verified Repository Head beyond the last successfully verified Commit.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-310
- `design-notes/10-event-and-synchronisation-model.md`, Sections 101–105

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-239

### Title

Fork-safe Synchronisation handling

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

If a consumer encounters a Repository fork, it **MUST**:

1. stop linear canonical Synchronisation;
2. preserve both branch references;
3. report the fork;
4. avoid silently selecting a branch; and
5. await canonical resolution.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-311
- `design-notes/10-event-and-synchronisation-model.md`, Sections 101–105

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-240

### Title

Synchronisation after Resolution Commit

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

After a valid Resolution Commit, Synchronisation **MAY** resume from the resolved branch.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-312
- `design-notes/10-event-and-synchronisation-model.md`, Sections 101–105

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-241

### Title

Post-recovery client Synchronisation

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

After Relay Identity recovery, a client **MUST**:

1. refresh the Identity Document;
2. validate replacement keys;
3. identify the recognised Repository Head;
4. discard or quarantine invalid branch updates;
5. revalidate its Permission Grant; and
6. resume from the recovery state.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-313
- `design-notes/10-event-and-synchronisation-model.md`, Sections 101–105

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-242

### Title

Recovery Event priority

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Recovery Events **SHOULD** receive high delivery priority.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-314
- `design-notes/10-event-and-synchronisation-model.md`, Sections 101–105

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-243

### Title

Schema retrieval before Record application

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A consumer **MAY** retrieve a new Schema before applying a Record change that depends on that Schema.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-315
- `design-notes/10-event-and-synchronisation-model.md`, Sections 101–105

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-244

### Title

Schema references in Event or Commit

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

An Event or Commit **MAY** reference:

1. Schema Identifier;
2. Schema revision; and
3. Schema hash.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-316
- `design-notes/10-event-and-synchronisation-model.md`, Sections 101–105

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-245

### Title

Schema-dependent Record processing

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

For a newly referenced Schema, the consumer **SHOULD**:

1. retrieve the Schema from a verified source;
2. verify its integrity;
3. validate the Record; and
4. preserve the Record if the Schema is unsupported.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-317
- `design-notes/10-event-and-synchronisation-model.md`, Sections 101–105

### Related Invariants

- CI-03
- CI-08
- CI-12

---

# 4. Non-Normative and Deferred Material Accounting

- `REM-10-307`: Synchronisation receipt is non-normative example remains non-normative.

No illustrative payload, endpoint, transport binding, storage layout or Provider-specific mechanism is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-10-307–317` appears in a Source field. Every non-normative, open-question or non-modal provisional entry remains explicitly accounted for. Conditions, exceptions and qualifications remain source ordered.

---

# 6. Editorial QA

- Coverage: Sections 101–105; `REM-10-307–317`.
- Numbering: `REL-EVT-236–245`, continuous after `REL-EVT-235`.
- Normative entries: 10; accounted non-normative or deferred entries: 1.
- Statements preserve source modals, lists, conditions and qualifications.
- Provisional classifications, if present, remain visibly marked.
- No non-normative example is promoted to a protocol requirement.
- Every requirement cites reviewed REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 21 keeps operational signals subordinate to canonical Repository truth and explicit authority.

This part is ready for founder review and later canonical assembly.
