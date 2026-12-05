# EA-05-10 — Event and Synchronisation Requirements Catalogue

## Part 14 — Backfill, Retention, Replay and Synchronisation Conflict

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Event and Synchronisation  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines backfill, Event retention, replay, canonical re-fetch and Synchronisation conflict handling.

The authoritative design source remains `design-notes/10-event-and-synchronisation-model.md`.

---

# 2. Scope

This part covers Sections 66–70 and `REM-10-197–212`. Section 71 and later offline-operation requirements are deferred.

---

# 3. Requirements

---

## REL-EVT-146

### Title

Backfill definition

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Backfill **MUST** be treated as the retrieval of missed historical Events or canonical changes.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-197
- `design-notes/10-event-and-synchronisation-model.md`, Sections 66–70

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-147

### Title

Backfill methods

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

Backfill **MAY** use:

1. Event Replay;
2. Commit history;
3. Snapshot plus delta;
4. Record-collection comparison; or
5. a migration receipt.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-198
- `design-notes/10-event-and-synchronisation-model.md`, Sections 66–70

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-148

### Title

Canonical Commit-based Backfill preference

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A consumer **SHOULD** prefer canonical Commit-based Backfill when Event history is incomplete.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-199
- `design-notes/10-event-and-synchronisation-model.md`, Sections 66–70

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-149

### Title

Limited Event retention

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A Provider **MAY** retain Events for a limited period.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-200
- `design-notes/10-event-and-synchronisation-model.md`, Sections 66–70

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-150

### Title

Retention-policy disclosure

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** disclose its Event-retention policy.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-202
- `design-notes/10-event-and-synchronisation-model.md`, Sections 66–70

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-151

### Title

Canonical-history recovery after Event expiry

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Canonical Repository history **SHOULD** remain the recovery source after ordinary Event retention expires.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-203
- `design-notes/10-event-and-synchronisation-model.md`, Sections 66–70

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-152

### Title

Replay starting references

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A subscriber **MAY** request Replay from:

1. an Event Identifier;
2. an Event Cursor;
3. a timestamp;
4. a Repository Head; or
5. Subscription start.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-204
- `design-notes/10-event-and-synchronisation-model.md`, Sections 66–70

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-153

### Title

Replay respects current authority

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Event Replay **MUST** respect the subscriber's current authority.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-205
- `design-notes/10-event-and-synchronisation-model.md`, Sections 66–70

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-154

### Title

No revoked-Grant private Replay

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** use a historical Permission Grant to replay private Events after that Grant has been revoked.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-206
- `design-notes/10-event-and-synchronisation-model.md`, Sections 66–70

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-155

### Title

Post-revocation retained Event access

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

After revocation, a subscriber **MAY** retain access only to Event data already lawfully received and retained under the approved policy.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-207
- `design-notes/10-event-and-synchronisation-model.md`, Sections 66–70

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-156

### Title

No new private Replay after revocation

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

A revoked subscriber **MUST NOT** replay new private Events.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-208
- `design-notes/10-event-and-synchronisation-model.md`, Sections 66–70

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-157

### Title

Subscriber audit history after revocation

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

After revocation, a Provider **MAY** expose the subscriber's own audit history where appropriate but **MUST NOT** reveal protected Repository content through that history.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-209
- `design-notes/10-event-and-synchronisation-model.md`, Sections 66–70

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-158

### Title

No automatic overwrite of newer canonical version

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

A client **MUST NOT** automatically overwrite a newer canonical Record version with an older local version.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-211
- `design-notes/10-event-and-synchronisation-model.md`, Sections 66–70

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-159

### Title

Synchronisation-conflict handling

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

When local changes conflict with newer canonical state, the client **SHOULD**:

1. retrieve the current Record;
2. compare changes;
3. offer merge where safe;
4. create a new authorised operation; or
5. preserve a conflict copy.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-212
- `design-notes/10-event-and-synchronisation-model.md`, Sections 66–70

### Related Invariants

- CI-03
- CI-08
- CI-12

---

# 4. Non-Normative and Deferred Material Accounting

- `REM-10-201`: Event-retention durations are non-normative examples remains non-normative.
- `REM-10-210`: Unsynchronised-change conflict is non-normative context remains non-normative.

No illustrative payload, endpoint, transport binding, storage layout or Provider-specific mechanism is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-10-197–212` appears in a Source field. Every non-normative, open-question or non-modal provisional entry remains explicitly accounted for. Qualifications and scope boundaries are preserved from the reviewed REM evidence.

---

# 6. Editorial QA

- Coverage: Sections 66–70; `REM-10-197–212`.
- Numbering: `REL-EVT-146–159`, continuous after `REL-EVT-145`.
- Normative entries: 14; accounted non-normative or deferred entries: 2.
- Statements preserve source modals, lists, conditions and qualifications.
- No non-normative example is promoted to a protocol requirement.
- Every requirement cites reviewed REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 14 preserves the distinction between canonical Repository truth and operational Event or Synchronisation mechanisms.

This part is ready for founder review and later canonical assembly.
