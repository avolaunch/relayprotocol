# EA-05-10 — Event and Synchronisation Requirements Catalogue

## Part 27 — Compliance Scenario

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Event and Synchronisation  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the normative obligations demonstrated by the end-to-end Event and Synchronisation compliance scenario.

The authoritative design source remains `design-notes/10-event-and-synchronisation-model.md`.

---

# 2. Scope

This part covers Section 124 and `REM-10-420–440`. Sections 125–127 open questions, provisional decisions and core principle are deferred.

---

# 3. Requirements

---

## REL-EVT-338

### Title

Basic Event and Synchronisation compliance scenario

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A basic Event and Synchronisation implementation **SHOULD** pass the Section 124 compliance scenario.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-420
- `design-notes/10-event-and-synchronisation-model.md`, Section 124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-339

### Title

Initial verified Repository state

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

The compliance scenario **SHOULD** begin from a declared Repository Head that participating consumers can treat as the initial verified state.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-422
- `design-notes/10-event-and-synchronisation-model.md`, Section 124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-340

### Title

Distinct Application authority scopes

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

The compliance scenario **SHOULD** demonstrate distinct Application authority scopes for public read and Event Subscription, and for Record update plus post and Permission Event Subscription.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-423
- `design-notes/10-event-and-synchronisation-model.md`, Section 124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-341

### Title

Scoped separate Subscription creation

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

The compliance scenario **SHOULD** demonstrate each Application creating a separate Subscription from a known Event Cursor, limited to its approved Event scope.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-424
- `design-notes/10-event-and-synchronisation-model.md`, Section 124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-342

### Title

Accepted Record update and Commit

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

The compliance scenario **SHOULD** demonstrate an authorised Application update being accepted as a new canonical Commit.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-425
- `design-notes/10-event-and-synchronisation-model.md`, Section 124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-343

### Title

Commit-referenced update Event

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

The compliance scenario **SHOULD** demonstrate the Repository publishing a Record-update Event referencing the accepted Commit and new Repository Head.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-426
- `design-notes/10-event-and-synchronisation-model.md`, Section 124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-344

### Title

Retry retains Event identity

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

The compliance scenario **SHOULD** demonstrate a lost webhook Acknowledgement causing retry of the same Event with the same Event Identifier.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-427
- `design-notes/10-event-and-synchronisation-model.md`, Section 124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-345

### Title

Duplicate-safe Application processing

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

The compliance scenario **SHOULD** demonstrate the Application recognising the retried Event and avoiding duplicate side effects.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-428
- `design-notes/10-event-and-synchronisation-model.md`, Section 124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-346

### Title

Offline cursor continuation

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

The compliance scenario **SHOULD** demonstrate an offline Application returning and requesting Events after its last acknowledged Event Cursor.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-429
- `design-notes/10-event-and-synchronisation-model.md`, Section 124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-347

### Title

Canonical refresh after offline period

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

The compliance scenario **SHOULD** demonstrate the returning Application receiving intervening Events and refreshing the relevant canonical Records.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-430
- `design-notes/10-event-and-synchronisation-model.md`, Section 124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-348

### Title

Retention Gap reporting

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

The compliance scenario **SHOULD** demonstrate an unavailable expired Event Cursor producing a reported Gap.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-431
- `design-notes/10-event-and-synchronisation-model.md`, Section 124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-349

### Title

Canonical recovery after retention Gap

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

The compliance scenario **SHOULD** demonstrate recovery through a scoped Snapshot plus subsequent canonical Commits and verification of the resulting Repository Head.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-432
- `design-notes/10-event-and-synchronisation-model.md`, Section 124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-350

### Title

Immediate canonical Permission revocation

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

The compliance scenario **SHOULD** demonstrate the authorisation Service immediately enforcing Permission Grant revocation and emitting a revocation Event.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-433
- `design-notes/10-event-and-synchronisation-model.md`, Section 124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-351

### Title

Revoked Application capability termination

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

The compliance scenario **SHOULD** demonstrate that a revoked Application cannot obtain new tokens, submit Repository updates or receive protected Events.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-434
- `design-notes/10-event-and-synchronisation-model.md`, Section 124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-352

### Title

Revocation Event enforcement boundary

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

The compliance scenario **SHOULD** demonstrate that a revocation Event assists session cleanup but is not the only enforcement mechanism.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-435
- `design-notes/10-event-and-synchronisation-model.md`, Section 124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-353

### Title

Final source migration Event

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

The compliance scenario **SHOULD** demonstrate the source Provider publishing a final Event containing the final Event Cursor, final Repository Head and destination Identity Document reference.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-436
- `design-notes/10-event-and-synchronisation-model.md`, Section 124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-354

### Title

Destination stream resubscription

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

The compliance scenario **SHOULD** demonstrate an Application refreshing Identity resolution and subscribing to the destination Provider's Event Stream from the migration boundary.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-437
- `design-notes/10-event-and-synchronisation-model.md`, Section 124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-355

### Title

No migration-history replay as new activity

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

The compliance scenario **SHOULD** demonstrate that historical Events are not replayed as new activity after migration.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-438
- `design-notes/10-event-and-synchronisation-model.md`, Section 124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-356

### Title

Fork-safe Synchronisation pause

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

The compliance scenario **SHOULD** demonstrate that a non-descendant Repository Head causes Synchronisation to pause and a possible fork to be reported rather than silently applied.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-439
- `design-notes/10-event-and-synchronisation-model.md`, Section 124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-357

### Title

Basic Event and Synchronisation objective

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A basic implementation **SHOULD** complete the compliance scenario without duplicate side effects, silent Gaps, unauthorised delivery or confusion between Events and canonical state.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-440
- `design-notes/10-event-and-synchronisation-model.md`, Section 124

### Related Invariants

- CI-03
- CI-08
- CI-12

---

# 4. Non-Normative, Unresolved and Provisional Material Accounting

- `REM-10-421` — **Non-normative material:** **Non-normative Test Fixture:** Alice, Applications A and B, Providers A and B, the example Repository Heads, Event Cursors, Commit numbers, Record URI and Event Type strings illustrate roles and values only.

Open design questions remain unresolved. Non-modal provisional decisions remain recorded as provisional editorial evidence and are not converted into settled normative catalogue entries. No illustrative value, payload, endpoint, transport binding or Provider-specific mechanism is selected.

---

# 5. Consolidation and Traceability Record

Every settled normative or explicitly modal provisional identifier in `REM-10-420–440` appears in a Source field. Every non-normative, unresolved or non-modal provisional entry remains explicitly accounted for. Conditions, exceptions, qualifications and provisional markers remain source ordered.

---

# 6. Editorial QA

- Coverage: Section 124; `REM-10-420–440`.
- Numbering: `REL-EVT-338–357`, continuous after `REL-EVT-337`.
- Normative or explicitly modal provisional entries: 20; accounted non-normative, unresolved or non-modal provisional entries: 1.
- Statements preserve source modals, lists, conditions and qualifications.
- Explicitly modal provisional decisions remain visibly marked as provisional.
- Open questions and non-modal provisional decisions are not promoted to settled requirements.
- Every requirement cites reviewed REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 27 preserves verification and traceability while keeping unresolved and provisional material at its source-defined editorial strength.

This part is ready for founder review and later canonical assembly.
