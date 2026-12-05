# EA-05-10 — Event and Synchronisation Requirements Catalogue

## Part 18 — Event Schemas, Unknown Types and Permission Minimisation

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Event and Synchronisation  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Event schemas, unknown Event types, versioning, minimal disclosure and Permission-aware Event delivery.

The authoritative design source remains `design-notes/10-event-and-synchronisation-model.md`.

---

# 2. Scope

This part covers Sections 86–90 and `REM-10-262–276`. Section 91 and later subscription-inspection requirements are deferred.

---

# 3. Requirements

---

## REL-EVT-202

### Title

Events require Schemas

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Relay Events **MUST** be defined by Event Schemas.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-262
- `design-notes/10-event-and-synchronisation-model.md`, Sections 86–90

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-203

### Title

Event Schema contents

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

An Event Schema **SHOULD** define:

1. Event Type;
2. required fields;
3. data payload;
4. visibility;
5. security priority;
6. Acknowledgement requirements;
7. canonical confirmation path; and
8. retention guidance.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-263
- `design-notes/10-event-and-synchronisation-model.md`, Sections 86–90

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-204

### Title

Third-party Event Type namespace

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Third-party Events **SHOULD** use namespaced Event Types.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-264
- `design-notes/10-event-and-synchronisation-model.md`, Sections 86–90

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-205

### Title

Unknown Event Type handling

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

For an unknown Event Type, a receiver **SHOULD**:

1. preserve basic Event-envelope information;
2. avoid performing unknown side effects;
3. acknowledge according to policy;
4. safely ignore or store the Event; and
5. refresh canonical state if the Event indicates a changed Repository Head.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-266
- `design-notes/10-event-and-synchronisation-model.md`, Sections 86–90

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-206

### Title

Cautious unknown security handling

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

An unknown security-critical Event category **MUST** default to cautious handling where it is identifiable as security-critical.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-267
- `design-notes/10-event-and-synchronisation-model.md`, Sections 86–90

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-207

### Title

Material Event-change versioning

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

An Event Type **SHOULD** be versioned when its payload or semantics change materially.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-268
- `design-notes/10-event-and-synchronisation-model.md`, Sections 86–90

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-208

### Title

Optional-field version boundary

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

Adding a new optional Event field **MAY** occur without defining a new major Event Type.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-269
- `design-notes/10-event-and-synchronisation-model.md`, Sections 86–90

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-209

### Title

Security and semantic changes require versioning

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A change to an Event's security meaning, Acknowledgement requirement, ordering semantics or Event Subject interpretation **SHOULD** require a new Event version or Event Type.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-270
- `design-notes/10-event-and-synchronisation-model.md`, Sections 86–90

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-210

### Title

Event Subscription permission and scope

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A Permission Grant **MAY** authorise Event Subscription and limit that authority by:

1. collection;
2. Event Type;
3. duration;
4. background access;
5. visibility; and
6. Application installation.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-271
- `design-notes/10-event-and-synchronisation-model.md`, Sections 86–90

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-211

### Title

Read permission does not always imply background delivery

**Level:** Interoperability

**Normative Keyword:** **SHOULD NOT**

### Statement

Read permission alone **SHOULD NOT** always imply authority for continuous background Event delivery.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-273
- `design-notes/10-event-and-synchronisation-model.md`, Sections 86–90

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-212

### Title

Function-limited Event Subscription

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Applications **SHOULD** subscribe only to Events needed for their function.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-274
- `design-notes/10-event-and-synchronisation-model.md`, Sections 86–90

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-213

### Title

Event minimisation is permission minimisation

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Event minimisation **MUST** be treated as part of Permission minimisation.

### Rationale

This requirement preserves verifiable canonical state, explicit authority boundaries and deterministic recovery across Event-assisted Synchronisation.

### Source

- REM-10-276
- `design-notes/10-event-and-synchronisation-model.md`, Sections 86–90

### Related Invariants

- CI-03
- CI-08
- CI-12

---

# 4. Non-Normative and Deferred Material Accounting

- `REM-10-265`: Unknown Event Type is non-normative context remains non-normative.
- `REM-10-272`: Subscription capability string is non-normative remains non-normative.
- `REM-10-275`: Publishing-client Event needs are non-normative examples remains non-normative.

No illustrative payload, endpoint, transport binding, storage layout or Provider-specific mechanism is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-10-262–276` appears in a Source field. Every non-normative, open-question or non-modal provisional entry remains explicitly accounted for. Qualifications and scope boundaries are preserved from the reviewed REM evidence.

---

# 6. Editorial QA

- Coverage: Sections 86–90; `REM-10-262–276`.
- Numbering: `REL-EVT-202–213`, continuous after `REL-EVT-201`.
- Normative entries: 12; accounted non-normative or deferred entries: 3.
- Statements preserve source modals, lists, conditions and qualifications.
- No non-normative example is promoted to a protocol requirement.
- Every requirement cites reviewed REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 18 preserves the distinction between canonical Repository truth and operational Event or Synchronisation mechanisms.

This part is ready for founder review and later canonical assembly.
