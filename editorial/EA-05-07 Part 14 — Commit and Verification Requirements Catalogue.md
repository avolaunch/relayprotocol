# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 14 — Commit Authorisation Patterns

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines permitted direct, delegated, Application-scoped and threshold Commit-authorisation patterns and requires their authority paths to remain inspectable.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 25 and verified REM-07 requirements `REM-07-220` through `REM-07-228`. Section 26 timestamp requirements are deferred.

---

# 3. Requirements

---

## REL-COM-074

### Title

Direct Identity Signing Pattern

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Relay **MAY** support a direct Identity signing pattern in which the Relay Identity signs each Commit.

### Rationale

Direct signing remains available for deployments that choose direct Identity authority without making it the universal pattern.

### Source

- REM-07-220
- `design-notes/07-commit-and-verification-model.md`, Section 25.1

### Related Invariants

- CI-02
- CI-06
- CI-07
- AI-02

---

## REL-COM-075

### Title

Delegated Repository Signing Pattern

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Relay **MAY** support delegated Repository signing in which the Relay Identity authorises a Repository key operated by a Provider or user device.

### Rationale

Delegation supports routine managed or device-based operation while preserving Identity-authorised key scope.

### Source

- REM-07-222
- `design-notes/07-commit-and-verification-model.md`, Section 25.2

### Related Invariants

- CI-02
- CI-03
- CI-06
- CI-07
- AI-02

---

## REL-COM-076

### Title

Application-Scoped Signing Pattern

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Relay **MAY** support Application-scoped signing in which an Application signs Operations using a delegated key.

### Rationale

Application-scoped signing preserves submission provenance and bounded delegated operation without making the Application the canonical Repository authority.

### Source

- REM-07-224
- `design-notes/07-commit-and-verification-model.md`, Section 25.3

### Related Invariants

- CI-04
- CI-06
- CI-07
- AI-02

---

## REL-COM-077

### Title

Application-Scoped Grant Validation

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Relay Repository **MUST** validate the applicable Permission Grant before accepting an Application-scoped signed Operation.

### Rationale

The delegated key proves signature control, while the Permission Grant determines whether the requested Operation falls within authorised scope.

### Source

- REM-07-225
- `design-notes/07-commit-and-verification-model.md`, Section 25.3

### Related Invariants

- CI-04
- CI-06
- CI-07
- AI-02

---

## REL-COM-078

### Title

Threshold Signing Pattern

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Relay **MAY** support threshold signing in which several authorised parties approve a high-authority Commit.

### Rationale

Threshold authority permits multi-party control for sensitive decisions without imposing it on ordinary Commit processing.

### Source

- REM-07-226
- `design-notes/07-commit-and-verification-model.md`, Section 25.4

### Related Invariants

- CI-02
- CI-06
- CI-07

---

## REL-COM-079

### Title

Inspectable Commit Authority Path

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A Relay Commit **MUST** make its authority path inspectable.

### Rationale

A verifier must be able to determine which authorisation pattern and rule produced the Commit's authority.

### Source

- REM-07-228
- `design-notes/07-commit-and-verification-model.md`, Section 25

### Related Invariants

- CI-02
- CI-06
- CI-08
- AI-10

---

# 4. Non-Normative Material Accounting

- `REM-07-221`: direct-signing deployment uses remain illustrative.
- `REM-07-223`: delegated-signing deployment uses remain illustrative.
- `REM-07-227`: threshold-signing suitability examples remain illustrative.

No suitability example generates a `REL-COM` identifier or selects one mandatory Relay v0.1 pattern.

---

# 5. Editorial QA

- Covered source: Section 25; `REM-07-220`–`228`.
- Previous endpoint: `REL-COM-073`; current range: `REL-COM-074`–`079`.
- All nine REM entries are represented or explicitly accounted for.
- All four patterns remain `MAY`.
- Grant validation and authority-path inspection remain `MUST`.
- No pattern is selected as mandatory.
- Section 26 is not included.

---

# Editorial Review Notes

Part 14 completes the authorisation-pattern catalogue while preserving authority transparency and bounded delegation.
