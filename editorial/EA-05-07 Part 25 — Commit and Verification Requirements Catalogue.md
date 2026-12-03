# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 25 — Witness Role and Observation Evidence

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the independent Witness role, optional detection capabilities, non-ownership boundary and time-qualified observation evidence.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Sections 43–44 and verified REM-07 requirements `REM-07-334` through `REM-07-342`. Witness privacy is deferred to Part 26.

---

# 3. Requirements

---

## REL-COM-133

### Title

Witness Definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Witness **MUST** be an independent service capable of observing and signing a Repository state or Commit.

### Rationale

Independence and signed observation distinguish Witness evidence from the active Provider's own service assertion.

### Source

- REM-07-334
- `design-notes/07-commit-and-verification-model.md`, Section 43

### Related Invariants

- CI-08
- CI-10
- CI-11

---

## REL-COM-134

### Title

Witness Detection Capabilities

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Witness **MAY** help detect:

1. Provider equivocation;
2. hidden Repository forks;
3. retroactive history rewriting; and
4. inconsistent Repository states served to different observers.

### Rationale

Independent observation can reveal split views and rewritten history without making every Witness responsible for every detection function.

### Source

- REM-07-335
- REM-07-336
- REM-07-337
- REM-07-338
- `design-notes/07-commit-and-verification-model.md`, Section 43

### Related Invariants

- CI-08
- CI-10
- CI-11
- AI-01
- AI-10

---

## REL-COM-135

### Title

Witness Non-Ownership and Non-Control

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Witness **MUST NOT** be treated as owning the Relay Repository it observes and **MUST NOT** control the Repository merely because it observes or signs Repository state.

### Rationale

Observation and evidence do not transfer Controller or Provider authority to the Witness.

### Source

- REM-07-339
- REM-07-340
- `design-notes/07-commit-and-verification-model.md`, Section 43

### Related Invariants

- CI-01
- CI-02
- CI-03
- CI-11

---

## REL-COM-136

### Title

Witness Observation Evidence

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A valid Witness statement **MUST** provide evidence that the Witness observed the stated Commit by the stated time according to the Witness's own clock.

### Rationale

The statement proves a signed observation qualified by the Witness's clock, not independent exact real-world time.

### Source

- REM-07-342
- `design-notes/07-commit-and-verification-model.md`, Section 44

### Related Invariants

- CI-08
- CI-10
- AI-10

---

# 4. Non-Normative Material Accounting

`REM-07-341` remains illustrative Witness-statement JSON and does not select canonical fields or representation.

---

# 5. Editorial QA

- Covered source: Sections 43–44; `REM-07-334`–`342`.
- Previous endpoint: `REL-COM-132`; current range: `REL-COM-133`–`136`.
- All nine REM entries are represented or explicitly accounted for.
- Witness detection remains optional.
- Observation does not confer ownership or control.
- Time evidence retains the Witness-own-clock qualification.
- Section 45 is not included.

---

# Editorial Review Notes

Part 25 makes Witnesses useful independent observers without converting observation into authority or exact-time proof.
