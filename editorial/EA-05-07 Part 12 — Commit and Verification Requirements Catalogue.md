# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 12 — Signing Authority and Key Separation

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines permitted Commit-signing authority paths and separates Identity keys from ordinary Repository keys.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Sections 21–22 and verified REM-07 requirements `REM-07-193` through `REM-07-205`. Provider-signing rules are deferred.

---

# 3. Requirements

---

## REL-COM-059

### Title

Permitted Commit Signing Paths

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Relay Commit **MAY** be signed through:

1. an active Identity signing key;
2. a Repository signing key authorised by the Relay Identity;
3. a delegated Application key operating only within its valid Permission Grant;
4. a multi-party authority satisfying a defined threshold; or
5. a Recovery Authority during an authorised recovery operation.

### Rationale

The model supports direct, delegated, threshold and recovery authority while retaining the grant, threshold and authorised-recovery conditions of each path.

### Source

- REM-07-193
- REM-07-194
- REM-07-195
- REM-07-196
- REM-07-197
- `design-notes/07-commit-and-verification-model.md`, Section 21

### Related Invariants

- CI-02
- CI-06
- CI-07
- CI-08
- AI-02

---

## REL-COM-060

### Title

Commit Authority-Path Identification

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A Relay Commit **MUST** identify the authority path used to sign it.

### Rationale

A verifier must be able to determine which direct, delegated, threshold or recovery rule supplied Commit authority.

### Source

- REM-07-198
- `design-notes/07-commit-and-verification-model.md`, Section 21

### Related Invariants

- CI-02
- CI-06
- CI-08
- AI-10

---

## REL-COM-061

### Title

Identity and Repository Key Separation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Relay **SHOULD** distinguish Identity keys from Repository keys.

### Rationale

Key-role separation limits the consequences of ordinary Repository-key compromise and reserves high-authority identity changes for appropriate authority.

### Source

- REM-07-199
- `design-notes/07-commit-and-verification-model.md`, Section 22

### Related Invariants

- CI-01
- CI-02
- CI-06
- CI-11

---

## REL-COM-062

### Title

Ordinary Repository Commit Key

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A Repository key **SHOULD** be usable for ordinary Relay Repository Commits.

### Rationale

Delegating routine signing avoids requiring the highest-authority Identity key for every ordinary state change.

### Source

- REM-07-201
- `design-notes/07-commit-and-verification-model.md`, Section 22

### Related Invariants

- CI-02
- CI-06
- CI-07
- AI-02

---

## REL-COM-063

### Title

Repository-Key Rotation Without Identity Change

**Level:** Constitutional

**Normative Keyword:** **MAY**

### Statement

A Repository key **MAY** be rotated without changing the Relay Identity.

### Rationale

Operational key lifecycle must not force replacement of the persistent protocol identity.

### Source

- REM-07-202
- `design-notes/07-commit-and-verification-model.md`, Section 22

### Related Invariants

- CI-01
- CI-05
- CI-10

---

## REL-COM-064

### Title

Repository-Key Compromise Authority Boundary

**Level:** Constitutional

**Normative Keyword:** **SHOULD NOT**

### Statement

Compromise of a Repository key **SHOULD NOT** automatically authorise:

1. migration of the Relay Identity;
2. replacement of the Recovery Authority; or
3. transfer of Relay Identity control.

### Rationale

An ordinary Repository key must not silently carry the high-authority powers needed to relocate, recover or transfer the identity.

### Source

- REM-07-203
- REM-07-204
- REM-07-205
- `design-notes/07-commit-and-verification-model.md`, Section 22

### Related Invariants

- CI-01
- CI-02
- CI-03
- CI-06
- CI-11
- AI-04

---

# 4. Non-Normative Material Accounting

`REM-07-200` remains a non-normative list of illustrative high-authority Identity-key uses and generates no catalogue identifier.

---

# 5. Editorial QA

- Covered source: Sections 21–22; `REM-07-193`–`205`.
- Previous endpoint: `REL-COM-058`; current range: `REL-COM-059`–`064`.
- All thirteen REM entries are represented or explicitly accounted for.
- Grant, threshold and authorised-recovery conditions remain explicit.
- Key distinction and ordinary-key use remain `SHOULD`; compromise boundaries remain `SHOULD NOT`.
- No Section 23 Provider attestation is included.

---

# Editorial Review Notes

Part 12 permits flexible signing while applying least-authority separation to routine Repository keys.
