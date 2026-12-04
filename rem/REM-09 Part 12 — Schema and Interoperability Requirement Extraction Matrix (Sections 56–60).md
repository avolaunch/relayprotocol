# REM-09 Part 12 — Schema and Interoperability Requirement Extraction Matrix (Sections 56–60)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 56–60 of `design-notes/09-schema-and-interoperability-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-09 sequence from `REM-09-207`.

---

## Extraction scope

This part covers Sections 56–60: Record granularity, Schema uniqueness, mutability, state machines and default values.

Requirement identifiers continue at `REM-09-208`.

---

## REM-09-208 — Avoid Record-granularity extremes

**Source**  
Section 56 states that Schemas should avoid both one enormous Record and excessive fragmentation.

**Requirement**  
Relay Schemas SHOULD avoid both one enormous Record containing an entire digital presence and excessive fragmentation into many tiny Records.

**Classification**  
Record granularity; Schema design; recommendation.

---

## REM-09-209 — Enormous-Record drawbacks are non-normative analysis

**Source**  
Section 56 explains that one Record containing a person's entire digital life becomes difficult to update, permission and verify.

**Requirement**  
**Non-normative Risk Analysis:** one enormous Record can be difficult to update, permission and verify.

**Classification**  
Non-normative; Record granularity; monolithic-Record risk.

---

## REM-09-210 — Excessive-fragmentation drawbacks are non-normative analysis

**Source**  
Section 56 explains that thousands of tiny Records may create unnecessary complexity and transaction overhead.

**Requirement**  
**Non-normative Risk Analysis:** excessive Record fragmentation can create unnecessary complexity and transaction overhead.

**Classification**  
Non-normative; Record granularity; fragmentation risk.

---

## REM-09-211 — Meaningful independently addressable object

**Source**  
Section 56: “A schema should define a meaningful independently addressable object.”

**Requirement**  
A Relay Schema SHOULD define a meaningful, independently addressable object.

**Classification**  
Record granularity; addressable object; recommendation.

---

## REM-09-212 — Schema uniqueness constraints permitted

**Source**  
Section 57: “A schema may define uniqueness constraints.”

**Requirement**  
A Relay Schema MAY define uniqueness constraints.

**Classification**  
Schema uniqueness; constraint; permission.

---

## REM-09-213 — Uniqueness examples are non-normative

**Source**  
Section 57 gives one primary profile, one active follow and one current permission grant as examples.

**Requirement**  
**Non-normative Examples:** uniqueness rules may allow one primary profile per Repository, one active follow per source-target pair or one current permission grant per grant identifier.

**Classification**  
Non-normative; illustrative uniqueness rules; Record constraint.

---

## REM-09-214 — Deterministic enforceable uniqueness

**Source**  
Section 57: “Uniqueness rules must be deterministic and enforceable by the repository.”

**Requirement**  
Schema uniqueness rules MUST be deterministic and enforceable by the Repository.

**Classification**  
Uniqueness rule; determinism; Repository enforcement.

---

## REM-09-215 — Schema mutability declaration

**Source**  
Section 58 states that a Schema should declare whether Records are mutable, immutable, append-only, superseding or state-machine-controlled.

**Requirement**  
A Relay Schema SHOULD declare whether its Records are mutable, immutable, append-only, superseding or state-machine-controlled.

**Classification**  
Schema mutability; lifecycle declaration; recommendation.

---

## REM-09-216 — Record-lifecycle examples are non-normative

**Source**  
Section 58 illustrates a mutable post, immutable but revocable credential, append-only audit event and superseding policy.

**Requirement**  
**Non-normative Examples:** a post may be mutable, a credential immutable but revocable, an audit event append-only, or a policy superseded by a new Record.

**Classification**  
Non-normative; illustrative lifecycle rules; Record mutability.

---

## REM-09-217 — Applications follow Schema lifecycle

**Source**  
Section 58: “Applications must follow the schema’s lifecycle.”

**Requirement**  
Applications MUST follow the Record lifecycle declared by the Schema.

**Classification**  
Application behaviour; Schema lifecycle; mandatory conformance.

---

## REM-09-218 — Schema state machine permitted

**Source**  
Section 59: “Some schemas may define allowed transitions.”

**Requirement**  
A Relay Schema MAY define allowed Record-state transitions.

**Classification**  
Schema state machine; state transition; permission.

---

## REM-09-219 — State-transition examples are non-normative

**Source**  
Section 59 illustrates draft-to-published-to-archived and pending-to-accepted-to-revoked transitions.

**Requirement**  
**Non-normative Examples:** a Schema state machine may define transitions from draft to published to archived, or from pending to accepted to revoked.

**Classification**  
Non-normative; illustrative state transitions; Schema state machine.

---

## REM-09-220 — Reject invalid shared-semantic transitions

**Source**  
Section 59 states that invalid transitions must be rejected at Repository-validation level where they affect shared semantics.

**Requirement**  
Invalid Schema state transitions MUST be rejected at the Repository-validation level where they affect shared semantics.

**Classification**  
State transition; Repository validation; shared-semantics qualification.

---

## REM-09-221 — Default values permitted

**Source**  
Section 60: “Schemas may define default values.”

**Requirement**  
Relay Schemas MAY define default values.

**Classification**  
Schema default; field value; permission.

---

## REM-09-222 — Deterministic defaults

**Source**  
Section 60: “Defaults must be deterministic.”

**Requirement**  
Schema default values MUST be deterministic.

**Classification**  
Default value; determinism; mandatory rule.

---

## REM-09-223 — Conservative security-sensitive defaults

**Source**  
Section 60: “Security-sensitive defaults should be conservative.”

**Requirement**  
Security-sensitive Schema defaults SHOULD be conservative.

**Classification**  
Security-sensitive default; conservative behaviour; recommendation.

---

## REM-09-224 — Missing-visibility example is non-normative

**Source**  
Section 60 states that a missing visibility field should not silently make a Record public.

**Requirement**  
**Non-normative Security Example:** a missing visibility field should not silently make a Record public.

**Classification**  
Non-normative; visibility default; privacy consideration.

---

## REM-09-225 — Explicit visibility permitted for private-capable Schemas

**Source**  
Section 60 states that Relay may require explicit visibility for Schemas capable of containing private information.

**Requirement**  
Relay MAY require an explicit visibility value for Schemas capable of containing private information.

**Classification**  
Visibility; private information; protocol permission.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 56–60; Section 61 and later enumeration requirements are excluded.
- Granularity risks, uniqueness rules, lifecycle states, transitions and visibility behaviour remain non-normative examples or analysis where the source presents them illustratively.

## Numbering verification

- Previous endpoint: `REM-09-207`.
- Current range: `REM-09-208` through `REM-09-225`.
- Eighteen identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- Record granularity, uniqueness, mutability, state transitions and defaults remain independently traceable.
- The “where they affect shared semantics” and private-capable-Schema qualifications remain explicit.

## Normative-language verification

- Granularity and mutability declarations retain recommendation strength.
- Uniqueness and default-value definition remain permissions.
- Uniqueness and defaults remain deterministic.
- Applications follow Schema lifecycle.
- Invalid shared-semantic transitions remain rejected at Repository-validation level.

## Non-normative verification

- No Record size, fragmentation threshold, uniqueness vocabulary, lifecycle vocabulary, transition graph or visibility default is standardised.

## Editorial verification

- Schemas define meaningful independently addressable objects.
- State-machine enforcement remains limited to shared-semantic effects.
- Security-sensitive defaults remain conservative.
