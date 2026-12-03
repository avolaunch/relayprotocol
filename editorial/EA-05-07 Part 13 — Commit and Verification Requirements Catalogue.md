# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 13 — Provider Attestation and Application Submission Evidence

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part separates optional Provider attestation and Application submission provenance from Identity authority and canonical Repository acceptance.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Sections 23–24 and verified REM-07 requirements `REM-07-206` through `REM-07-219`. Section 25 authorisation patterns are deferred.

---

# 3. Requirements

---

## REL-COM-065

### Title

Provider Commit Attestation

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Relay Provider **MAY** countersign or attest that it accepted and served a Commit.

### Rationale

Provider attestation can supply service evidence without becoming the source of Identity authority.

### Source

- REM-07-206
- `design-notes/07-commit-and-verification-model.md`, Section 23

### Related Invariants

- CI-08
- CI-10
- CI-11

---

## REL-COM-066

### Title

Provider Signature Does Not Replace Identity Authority

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Provider signature **MUST NOT** replace Relay Identity authority.

### Rationale

A hosting Provider may attest to its service actions but cannot acquire ownership or constitutional authority merely by signing.

### Source

- REM-07-207
- `design-notes/07-commit-and-verification-model.md`, Section 23

### Related Invariants

- CI-01
- CI-02
- CI-03
- CI-06
- CI-11

---

## REL-COM-067

### Title

Provider Attestation Evidence

**Level:** Compliance

**Normative Keyword:** **MAY**

### Statement

A Provider attestation **MAY** provide evidence of:

1. when the Provider accepted the Commit;
2. which Repository state the Provider served;
3. whether the Provider performed validation; and
4. which service version processed the Commit.

### Rationale

The evidence remains limited to Provider acceptance and service conduct rather than Identity authority or universal truth.

### Source

- REM-07-208
- REM-07-209
- REM-07-210
- REM-07-211
- `design-notes/07-commit-and-verification-model.md`, Section 23

### Related Invariants

- CI-08
- CI-10
- CI-11
- AI-10

---

## REL-COM-068

### Title

Post-Provider Historical Verification

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A user's Relay Repository history **MUST** remain verifiable after the user leaves the Provider.

### Rationale

Provider replaceability is incomplete if historical verification depends permanently on the former Provider.

### Source

- REM-07-212
- `design-notes/07-commit-and-verification-model.md`, Section 23

### Related Invariants

- CI-03
- CI-08
- CI-10
- AI-04

---

## REL-COM-069

### Title

Application-Signed Operation

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

An Application **MAY** sign an Operation that it submits.

### Rationale

A submission signature can preserve Application provenance before Repository validation and acceptance.

### Source

- REM-07-213
- `design-notes/07-commit-and-verification-model.md`, Section 24

### Related Invariants

- CI-04
- CI-06
- CI-08
- AI-02

---

## REL-COM-070

### Title

Application Submission Evidence

**Level:** Compliance

**Normative Keyword:** **MAY**

### Statement

An Application submission signature **MAY** provide evidence of:

1. which Application prepared the Operation;
2. which installation submitted it; and
3. whether the Operation was altered in transit.

### Rationale

The signature supports submission provenance and transit integrity without proving Repository acceptance.

### Source

- REM-07-214
- REM-07-215
- REM-07-216
- `design-notes/07-commit-and-verification-model.md`, Section 24

### Related Invariants

- CI-04
- CI-08
- CI-10
- AI-10

---

## REL-COM-071

### Title

Validated Inclusion of Application-Signed Operation

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Relay Repository **MAY** include an Application-signed Operation in an Identity-authorised Commit after applicable validation.

### Rationale

Layered signatures preserve Application provenance while canonical authority remains with the validated Repository Commit.

### Source

- REM-07-217
- `design-notes/07-commit-and-verification-model.md`, Section 24

### Related Invariants

- CI-02
- CI-04
- CI-06
- CI-07
- AI-02

---

## REL-COM-072

### Title

Submission and Acceptance Proof Separation

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

An implementation **MUST** distinguish proof of Application submission from proof of Repository acceptance.

### Rationale

The two signatures prove different events and authorities and must not be collapsed into one provenance claim.

### Source

- REM-07-218
- `design-notes/07-commit-and-verification-model.md`, Section 24

### Related Invariants

- CI-04
- CI-06
- CI-07
- AI-02
- AI-10

---

## REL-COM-073

### Title

Application Signature Alone Is Not Canonical

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An implementation **MUST NOT** treat an Application submission signature alone as making an Operation canonical.

### Rationale

Canonical state arises from authorised Repository acceptance, not merely from Application submission.

### Source

- REM-07-219
- `design-notes/07-commit-and-verification-model.md`, Section 24

### Related Invariants

- CI-04
- CI-06
- CI-07
- AI-01
- AI-02

---

# 4. Editorial QA

- Covered source: Sections 23–24; `REM-07-206`–`219`.
- Previous endpoint: `REL-COM-064`; current range: `REL-COM-065`–`073`.
- All fourteen REM entries appear in a Source field.
- Provider and Application evidence remain optional and bounded.
- Provider signatures do not replace Identity authority.
- Application submission remains distinct from canonical acceptance.
- Section 25 is not included.

---

# Editorial Review Notes

Part 13 preserves layered provenance while keeping constitutional and canonical authority separate from service and submission signatures.
