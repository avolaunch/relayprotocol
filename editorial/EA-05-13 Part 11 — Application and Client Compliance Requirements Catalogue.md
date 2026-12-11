# EA-05-13 — Application and Client Compliance Requirements Catalogue

## Part 11 — Event Authority, Confirmation and Gap Recovery

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Client Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Grant-limited Event subscriptions, duplicate-safe processing, authoritative confirmation, Event-gap recovery and synchronisation-status tracking.

The authoritative design source remains `design-notes/13-application-and-client-compliance-model.md`.

---

# 2. Scope

This part covers Sections 51–55 and `REM-13-141–151`. Section 56 and later offline requirements are deferred.

---

# 3. Requirements

---

## REL-CLI-131

### Title

Grant-limited Event subscription

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

An Application **MUST** subscribe only to Events permitted by its Permission Grant.

### Rationale

This requirement preserves authorised, duplicate-safe and recoverable Event processing while maintaining verifiable synchronisation state.

### Source

- REM-13-141
- `design-notes/13-application-and-client-compliance-model.md`, Sections 51–55

### Related Invariants

- CI-06
- CI-07
- CI-08

---

## REL-CLI-132

### Title

Narrowest practical Event scope

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

An Application **SHOULD** request the narrowest practical Event scope.

### Rationale

This requirement preserves authorised, duplicate-safe and recoverable Event processing while maintaining verifiable synchronisation state.

### Source

- REM-13-142
- `design-notes/13-application-and-client-compliance-model.md`, Sections 51–55

### Related Invariants

- CI-06
- CI-07
- CI-08

---

## REL-CLI-133

### Title

Protected Event cessation after revocation

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

An Application **MUST** stop protected Event delivery after revocation.

### Rationale

This requirement preserves authorised, duplicate-safe and recoverable Event processing while maintaining verifiable synchronisation state.

### Source

- REM-13-143
- `design-notes/13-application-and-client-compliance-model.md`, Sections 51–55

### Related Invariants

- CI-06
- CI-07
- CI-08

---

## REL-CLI-134

### Title

Safe at-least-once Event processing

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

Applications **MUST** process at-least-once Event delivery safely.

### Rationale

This requirement preserves authorised, duplicate-safe and recoverable Event processing while maintaining verifiable synchronisation state.

### Source

- REM-13-144
- `design-notes/13-application-and-client-compliance-model.md`, Sections 51–55

### Related Invariants

- CI-06
- CI-07
- CI-08

---

## REL-CLI-135

### Title

Recommended duplicate-side-effect controls

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

To avoid duplicate side effects, an Application **SHOULD** use:

1. Event Identifier;
2. cursor;
3. canonical Record URI; and
4. Commit reference.

### Rationale

This requirement preserves authorised, duplicate-safe and recoverable Event processing while maintaining verifiable synchronisation state.

### Source

- REM-13-145
- `design-notes/13-application-and-client-compliance-model.md`, Sections 51–55

### Related Invariants

- CI-06
- CI-07
- CI-08

---

## REL-CLI-136

### Title

Authoritative confirmation of sensitive and canonical Events

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Security-sensitive and canonical Events **SHOULD** be confirmed against the authoritative service.

### Rationale

This requirement preserves authorised, duplicate-safe and recoverable Event processing while maintaining verifiable synchronisation state.

### Source

- REM-13-146
- `design-notes/13-application-and-client-compliance-model.md`, Sections 51–55

### Related Invariants

- CI-06
- CI-07
- CI-08

---

## REL-CLI-137

### Title

No blind trust in unauthenticated notification

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** blindly trust an unauthenticated notification.

### Rationale

This requirement preserves authorised, duplicate-safe and recoverable Event processing while maintaining verifiable synchronisation state.

### Source

- REM-13-148
- `design-notes/13-application-and-client-compliance-model.md`, Sections 51–55

### Related Invariants

- CI-06
- CI-07
- CI-08

---

## REL-CLI-138

### Title

No current-cache assumption after Event gap

**Level:** Operational

**Normative Keyword:** **MUST NOT**

### Statement

If an Application detects or is informed of an Event gap, it **MUST NOT** assume that its local cache is current.

### Rationale

This requirement preserves authorised, duplicate-safe and recoverable Event processing while maintaining verifiable synchronisation state.

### Source

- REM-13-149
- `design-notes/13-application-and-client-compliance-model.md`, Sections 51–55

### Related Invariants

- CI-06
- CI-07
- CI-08

---

## REL-CLI-139

### Title

Recommended Event-gap recovery

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

After detecting or being informed of an Event gap, an Application **SHOULD** perform:

1. Event replay;
2. Commit synchronisation;
3. collection refresh;
4. snapshot synchronisation; or
5. another authorised recovery process.

### Rationale

This requirement preserves authorised, duplicate-safe and recoverable Event processing while maintaining verifiable synchronisation state.

### Source

- REM-13-150
- `design-notes/13-application-and-client-compliance-model.md`, Sections 51–55

### Related Invariants

- CI-06
- CI-07
- CI-08

---

## REL-CLI-140

### Title

Synchronisation-status tracking

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

A synchronising Application **SHOULD** track:

1. source Repository;
2. authorised scope;
3. last verified Repository Head;
4. last Event cursor;
5. known gaps;
6. pending operations;
7. unresolved conflicts; and
8. last synchronisation time.

### Rationale

This requirement preserves authorised, duplicate-safe and recoverable Event processing while maintaining verifiable synchronisation state.

### Source

- REM-13-151
- `design-notes/13-application-and-client-compliance-model.md`, Sections 51–55

### Related Invariants

- CI-06
- CI-07
- CI-08

---

# 4. Non-Normative Material Accounting

- `REM-13-147`: Event-confirmation actions are non-normative examples remains non-normative.

No Event handler, transport, cursor format, replay mechanism or recovery implementation is selected by the examples.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-13-141–151` appears in a Source field. The Event-confirmation example remains accounted for. All duplicate controls, gap-recovery options and synchronisation fields remain represented.

---

# 6. Editorial QA

- Coverage: Sections 51–55; `REM-13-141–151`.
- Numbering: `REL-CLI-131–140`, continuous after `REL-CLI-130`.
- Normative entries: 10; non-normative entries: 1.
- Event subscriptions remain bounded by the Permission Grant.
- At-least-once delivery requires safe processing.
- Confirmation and gap recovery retain SHOULD strength.
- Unauthenticated notifications cannot be blindly trusted.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 11 preserves Event authority and recovery without selecting an Event transport or synchronisation implementation.

This part is ready for founder review and later canonical assembly.
