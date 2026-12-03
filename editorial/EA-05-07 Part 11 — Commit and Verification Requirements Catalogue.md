# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 11 — Commit Signature Coverage and Evidence

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part requires every Relay Commit to carry a valid cryptographic signature, defines the information bound by that signature, and states the evidence the signature provides.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 20 and verified REM-07 requirements `REM-07-184` through `REM-07-192`. Section 21 signing-authority requirements are deferred.

---

# 3. Requirements

---

## REL-COM-056

### Title

Valid Commit Signature

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Every Relay Commit **MUST** contain a valid cryptographic signature.

### Rationale

A Commit requires cryptographic evidence of authorisation before it can function as an accepted canonical history entry.

### Source

- REM-07-184
- `design-notes/07-commit-and-verification-model.md`, Section 20

### Related Invariants

- CI-02
- CI-06
- CI-07
- CI-08
- CI-10
- AI-02

---

## REL-COM-057

### Title

Commit Signature Coverage

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Commit Signature **MUST** bind into the signed Commit representation:

1. the Repository;
2. the previous-Commit reference;
3. the Operation set;
4. the resulting Repository State Root;
5. authorisation information;
6. timestamp or sequence information; and
7. the protocol version.

### Rationale

The signature must cover Repository identity, ancestry, requested changes, resulting state, authority, ordering metadata and protocol interpretation so none can change without invalidating the signed representation.

### Source

- REM-07-185
- REM-07-186
- REM-07-187
- REM-07-188
- REM-07-189
- REM-07-190
- REM-07-191
- `design-notes/07-commit-and-verification-model.md`, Section 20

### Related Invariants

- CI-05
- CI-06
- CI-07
- CI-08
- CI-10
- AI-01
- AI-02
- AI-03

---

## REL-COM-058

### Title

Private-Key Authorisation Evidence

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

A valid Commit Signature **MUST** provide cryptographic evidence that the holder of the relevant private key authorised the signed Commit representation.

### Rationale

The signature proves control of the relevant private key over the exact signed representation; broader identity, intent and factual-truth claims remain subject to separate authority and evidence rules.

### Source

- REM-07-192
- `design-notes/07-commit-and-verification-model.md`, Section 20

### Related Invariants

- CI-02
- CI-06
- CI-08
- CI-10
- AI-10

---

# 4. Editorial QA

- Covered source: Section 20; `REM-07-184`–`192`.
- Previous endpoint: `REL-COM-055`; current range: `REL-COM-056`–`058`.
- All nine REM entries appear in a Source field.
- Signature presence, coverage and evidence remain mandatory.
- The evidence statement remains limited to the relevant private key and signed representation.
- Section 21 authority rules are not imported.

---

# Editorial Review Notes

Part 11 completes signature mechanics before the catalogue turns to which keys possess valid signing authority.
