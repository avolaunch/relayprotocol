# EA-05-10 — Event and Synchronisation Requirements Catalogue

## Part 19 — Subscription Inspection, Revocation and Provider Status

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Event and Synchronisation  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines subscription inspection, revocation effects, Provider status Events, anti-spoofing controls and authoritative re-fetch.

The authoritative design source remains `design-notes/10-event-and-synchronisation-model.md`.

---

# 2. Scope

This part covers Sections 91–95 and `REM-10-277–289`. Section 96 and later Event-driven write requirements are deferred.

---

# 3. Requirements

---

## REL-EVT-214

### Title

User Subscription inspection

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

The user **SHOULD** be able to inspect:

1. which Applications receive Events;
2. which Event Types they receive;
3. which collections are included;
4. whether delivery is continuous;
5. last successful delivery;
6. recent failures;
7. expiration; and
8. the associated Permission Grant.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-277
- `design-notes/10-event-and-synchronisation-model.md`, Sections 91–95

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-215

### Title

Independent Subscription revocation

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

The Controller **MAY** revoke an Event Subscription without revoking the entire Application.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-278
- `design-notes/10-event-and-synchronisation-model.md`, Sections 91–95

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-216

### Title

Subscription-revocation effects

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

After Subscription revocation:

1. new Event delivery **MUST** stop;
2. Replay authority **MUST** stop; and
3. delivery credentials **MUST** become invalid.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-279
- `design-notes/10-event-and-synchronisation-model.md`, Sections 91–95

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-217

### Title

Separate interactive access survives where granted

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

After Subscription revocation, an Application **MAY** continue using separately granted interactive access.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-280
- `design-notes/10-event-and-synchronisation-model.md`, Sections 91–95

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-218

### Title

Provider operational Events

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A Provider **MAY** emit operational Events about its own Services.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-281
- `design-notes/10-event-and-synchronisation-model.md`, Sections 91–95

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-219

### Title

Provider operational assertion status

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A Provider operational Event **MUST** be treated as an assertion by that Provider.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-283
- `design-notes/10-event-and-synchronisation-model.md`, Sections 91–95

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-220

### Title

Provider Events distinct from Repository Commits

**Level:** Interoperability

**Normative Keyword:** **SHOULD NOT**

### Statement

A Provider operational Event **SHOULD NOT** be treated as a user-authorised Repository Commit.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-284
- `design-notes/10-event-and-synchronisation-model.md`, Sections 91–95

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-221

### Title

Service-status Event responses

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A Service-status Event **MAY** help an Application choose between:

1. retrying;
2. using a Mirror;
3. entering read-only mode;
4. refreshing resolution; or
5. warning the user.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-285
- `design-notes/10-event-and-synchronisation-model.md`, Sections 91–95

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-222

### Title

Service-status signing and lifetime

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A Service-status Event **SHOULD** be signed and time-limited.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-286
- `design-notes/10-event-and-synchronisation-model.md`, Sections 91–95

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-223

### Title

Spoofing verification controls

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Event receivers **MUST** verify:

1. Event Source identity;
2. Delivery Signature;
3. Subscription;
4. Event Type;
5. authority;
6. freshness; and
7. canonical state where necessary.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-288
- `design-notes/10-event-and-synchronisation-model.md`, Sections 91–95

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-224

### Title

No unverified authority override

**Level:** Interoperability

**Normative Keyword:** **MUST NEVER**

### Statement

An Event **MUST NEVER** directly override Relay Identity or Repository authority without verification.

### Rationale

This requirement preserves canonical authority, subscriber safety and deterministic recovery across Event-driven and Synchronisation workflows.

### Source

- REM-10-289
- `design-notes/10-event-and-synchronisation-model.md`, Sections 91–95

### Related Invariants

- CI-03
- CI-08
- CI-12

---

# 4. Non-Normative and Deferred Material Accounting

- `REM-10-282`: Provider Event Type strings are non-normative examples remains non-normative.
- `REM-10-287`: Event-spoofing threats are non-normative remains non-normative.

No illustrative payload, endpoint, transport binding, storage layout or Provider-specific mechanism is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-10-277–289` appears in a Source field. Every non-normative, open-question or non-modal provisional entry remains explicitly accounted for. Conditions, exceptions and qualifications remain source ordered.

---

# 6. Editorial QA

- Coverage: Sections 91–95; `REM-10-277–289`.
- Numbering: `REL-EVT-214–224`, continuous after `REL-EVT-213`.
- Normative entries: 11; accounted non-normative or deferred entries: 2.
- Statements preserve source modals, lists, conditions and qualifications.
- Provisional classifications, if present, remain visibly marked.
- No non-normative example is promoted to a protocol requirement.
- Every requirement cites reviewed REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 19 keeps operational signals subordinate to canonical Repository truth and explicit authority.

This part is ready for founder review and later canonical assembly.
