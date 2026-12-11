# EA-05-14 — Conformance Testing Requirements Catalogue

## Part 17 — Downgrade, Callback and Adversarial Tests

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Conformance Testing  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines downgrade, callback and adversarial tests requirements.

The authoritative design source remains `design-notes/14-conformance-testing-model.md`.

---

# 2. Scope

This part covers Sections 81–85 and `REM-14-124–130`.

---

# 3. Requirements

---

## REL-TST-120

### Title

Minimum supported security policy

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

When a malicious peer attempts to force an older insecure Relay version, the implementation **MUST** enforce its minimum supported security policy.

### Rationale

This requirement preserves secure version and callback boundaries and observable failure handling under adversarial behaviour.

### Source

- REM-14-124
- `design-notes/14-conformance-testing-model.md`, Sections 81–85

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-121

### Title

Unregistered callback rejection

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

The Authorisation Service **MUST** reject an authorisation flow whose code is redirected to an unregistered callback.

### Rationale

This requirement preserves secure version and callback boundaries and observable failure handling under adversarial behaviour.

### Source

- REM-14-125
- `design-notes/14-conformance-testing-model.md`, Sections 81–85

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-122

### Title

Fault-injection scenarios

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

The conformance suite **SHOULD** simulate network interruption, duplicate messages, delayed Events, stale caches, corrupted Blobs, missing Commits, Provider outage, Resolver disagreement, clock drift, revoked keys, partial migration and storage exhaustion.

### Rationale

This requirement preserves secure version and callback boundaries and observable failure handling under adversarial behaviour.

### Source

- REM-14-126
- `design-notes/14-conformance-testing-model.md`, Sections 81–85

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-123

### Title

Correct failure behaviour

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Relay compliance **MUST** include correct failure behaviour, not only ideal-path success.

### Rationale

This requirement preserves secure version and callback boundaries and observable failure handling under adversarial behaviour.

### Source

- REM-14-127
- `design-notes/14-conformance-testing-model.md`, Sections 81–85

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-124

### Title

Malicious Provider simulation

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

The test harness **MAY** simulate a Provider that serves different Heads, strips unknown Records, delays migration, returns stale Identity Documents or continues writing after cutover.

### Rationale

This requirement preserves secure version and callback boundaries and observable failure handling under adversarial behaviour.

### Source

- REM-14-128
- `design-notes/14-conformance-testing-model.md`, Sections 81–85

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-125

### Title

Detectable malicious Provider failures

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

Clients and verifiers **SHOULD** detect malicious-Provider failures where the protocol provides evidence.

### Rationale

This requirement preserves secure version and callback boundaries and observable failure handling under adversarial behaviour.

### Source

- REM-14-129
- `design-notes/14-conformance-testing-model.md`, Sections 81–85

### Related Invariants

- CI-08
- CI-11
- CI-12

---

## REL-TST-126

### Title

Malicious Application simulation and rejection

**Level:** Operational

**Normative Keyword:** **MAY** / **MUST**

### Statement

The test harness **MAY** simulate an Application that requests broad Permissions, attempts undeclared actions, strips fields, reuses revoked tokens, submits stale writes or performs background activity without authority; Providers **MUST** reject invalid operations.

### Rationale

This requirement preserves secure version and callback boundaries and observable failure handling under adversarial behaviour.

### Source

- REM-14-130
- `design-notes/14-conformance-testing-model.md`, Sections 81–85

### Related Invariants

- CI-08
- CI-11
- CI-12

---

# 4. Non-Normative Material Accounting

No non-normative source item is converted into an EA requirement in this part.

Illustrative actors, values and scenarios create no additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-14-124–130` appears in a Source field. Non-normative entries remain accounted for without a `REL-TST` identifier.

---

# 6. Editorial QA

- Coverage: Sections 81–85; `REM-14-124–130`.
- Numbering: `REL-TST-120–126`, continuous after `REL-TST-119`.
- Normative entries: 7; non-normative entries: 0.
- Modal strength, conditions, exceptions and qualifications are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 17 preserves observable conformance and evidence boundaries without selecting unresolved governance or implementation policy.

This part is ready for founder review and later canonical assembly.
