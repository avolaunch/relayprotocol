# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 15 — Commit Time and Sequence Semantics

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Commit timestamp evidence, distinguishes sources of time claims, and keeps optional sequence metadata subordinate to cryptographic ancestry.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Sections 26–27 and verified REM-07 requirements `REM-07-229` through `REM-07-240`. Clock uncertainty is deferred to Part 16.

---

# 3. Requirements

---

## REL-COM-080

### Title

Commit Timestamp

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A Relay Commit **SHOULD** include a timestamp.

### Rationale

Timestamp metadata assists audit and observation while remaining distinct from cryptographic ancestry and exact real-world time proof.

### Source

- REM-07-229
- `design-notes/07-commit-and-verification-model.md`, Section 26

### Related Invariants

- CI-08
- CI-10

---

## REL-COM-081

### Title

Self-Declared Timestamp Evidence Boundary

**Level:** Compliance

**Normative Keyword:** **MUST / MUST NOT**

### Statement

An ordinary self-declared Commit timestamp **MUST** be treated as evidence only that the signer included the timestamp value and **MUST NOT** be represented as independent proof of exact real-world creation time.

### Rationale

A signed time claim establishes inclusion and attribution, not independent clock accuracy.

### Source

- REM-07-230
- REM-07-231
- `design-notes/07-commit-and-verification-model.md`, Section 26

### Related Invariants

- CI-08
- CI-10
- AI-10

---

## REL-COM-082

### Title

Commit Time-Claim Classification

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Relay **SHOULD** distinguish:

1. signer-claimed Commit time;
2. Provider-observed time;
3. Witness-observed time; and
4. externally anchored time.

### Rationale

Different time sources provide different evidence and must not be collapsed into one undifferentiated timestamp claim.

### Source

- REM-07-232
- REM-07-233
- REM-07-234
- REM-07-235
- `design-notes/07-commit-and-verification-model.md`, Section 26

### Related Invariants

- CI-08
- CI-10
- CI-11
- AI-10

---

## REL-COM-083

### Title

Optional Monotonic Commit Sequence

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Relay Repository **MAY** use a monotonically increasing Commit sequence number in addition to cryptographic hashes.

### Rationale

Sequence metadata can assist operational processing without replacing cryptographic ordering evidence.

### Source

- REM-07-236
- `design-notes/07-commit-and-verification-model.md`, Section 27

### Related Invariants

- CI-08
- CI-10
- AI-06

---

## REL-COM-084

### Title

Authoritative Cryptographic Ordering

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

The cryptographic previous-Commit reference **MUST** remain the authoritative Repository ordering mechanism.

### Rationale

Canonical order derives from signed ancestry rather than mutable counters or clocks.

### Source

- REM-07-239
- `design-notes/07-commit-and-verification-model.md`, Section 27

### Related Invariants

- CI-07
- CI-08
- CI-10
- AI-01
- AI-02

---

## REL-COM-085

### Title

Sequence Number Alone Is Not Proof

**Level:** Compliance

**Normative Keyword:** **MUST NOT**

### Statement

An implementation **MUST NOT** treat a Commit sequence number alone as sufficient cryptographic proof of ordering or validity.

### Rationale

A counter can support operations but lacks the signed ancestry and authority evidence needed for canonical verification.

### Source

- REM-07-240
- `design-notes/07-commit-and-verification-model.md`, Section 27

### Related Invariants

- CI-07
- CI-08
- CI-10
- AI-10

---

# 4. Non-Normative Material Accounting

- `REM-07-237`: the example sequence value remains illustrative.
- `REM-07-238`: synchronisation, debugging, gap detection, pagination and Event-delivery uses remain non-normative examples.

---

# 5. Editorial QA

- Covered source: Sections 26–27; `REM-07-229`–`240`.
- Previous endpoint: `REL-COM-079`; current range: `REL-COM-080`–`085`.
- All twelve REM entries are represented or explicitly accounted for.
- Timestamp inclusion and time distinctions remain `SHOULD`.
- Sequence metadata remains `MAY`.
- Cryptographic ancestry remains authoritative and sequence-only proof remains prohibited.
- Section 28 is not included.

---

# Editorial Review Notes

Part 15 preserves useful temporal and sequence metadata without overstating either as cryptographic truth.
