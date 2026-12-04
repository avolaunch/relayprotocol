# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 52 — Provider-Trust Reduction Boundaries

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part states the bounded protection supplied by cryptographic verification: it reduces but does not eliminate Provider trust, primarily protects integrity and continuity, and requires additional safeguards for availability and privacy.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 75 and verified REM-07 requirements `REM-07-503` through `REM-07-511`.

---

# 3. Requirements

---

## REL-COM-250

### Title

No Elimination-of-Provider-Trust Claim

**Level:** Compliance

**Normative Keyword:** **MUST NOT**

### Statement

An implementation **MUST NOT** represent the Commit and Verification Model as eliminating all trust in a Provider.

### Rationale

Cryptographic evidence constrains undetected misconduct but cannot ensure service availability, policy fairness, deletion of every copy or truthful legal conduct.

### Source

- REM-07-503
- `design-notes/07-commit-and-verification-model.md`, Section 75

### Related Invariants

- CI-08
- CI-09
- CI-11
- AI-10

---

## REL-COM-251

### Title

Bounded Cryptographic Protection Description

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

An implementation **MUST** describe cryptographic verification primarily as protection against undetected alteration and false continuity claims.

### Rationale

This wording accurately bounds the guarantee and prevents integrity evidence from being presented as a complete solution to all Provider risks.

### Source

- REM-07-510
- `design-notes/07-commit-and-verification-model.md`, Section 75

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-252

### Title

Additional Availability and Privacy Safeguards

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

An implementation **MUST** use safeguards beyond cryptographic verification to address availability and privacy.

### Rationale

Integrity and continuity evidence cannot by itself prevent service refusal, loss, censorship, unauthorised retention or privacy exposure.

### Source

- REM-07-511
- `design-notes/07-commit-and-verification-model.md`, Section 75

### Related Invariants

- CI-08
- CI-09
- CI-11
- AI-09
- AI-10

---

# 4. Non-Normative Material Accounting

The following remain non-normative residual-risk statements rather than protocol permissions:

- `REM-07-504`: a Provider may refuse service;
- `REM-07-505`: a Provider may delay writes;
- `REM-07-506`: a Provider may censor Records under its policy;
- `REM-07-507`: a Provider may lose unreplicated data;
- `REM-07-508`: a Provider may retain unauthorised copies; and
- `REM-07-509`: a Provider may misrepresent legal compliance.

These statements do not grant protocol permission for misconduct.

---

# 5. Editorial QA

- Covered source: Section 75; `REM-07-503`–`511`.
- Previous endpoint: `REL-COM-249`; current range: `REL-COM-250`–`252`.
- All nine REM entries are represented or explicitly accounted for.
- Provider-trust elimination remains a prohibited claim.
- Protection remains qualified as primarily addressing undetected alteration and false continuity.
- Availability and privacy retain an explicit additional-safeguards requirement.
- Each residual Provider risk remains non-normative analysis, not an invented permission.
- No availability or privacy mechanism is selected.

---

# Editorial Review Notes

Part 52 accurately limits the security claim of cryptographic verification and keeps operational, privacy and legal risks visible.