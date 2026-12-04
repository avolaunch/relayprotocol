# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 59 — Verification and Moderation Separation

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part separates cryptographic validity from legal, policy and moderation decisions and prevents moderation removal from being misrepresented as cryptographic invalidity.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 82 and verified REM-07 requirements `REM-07-550` through `REM-07-553`.

---

# 3. Requirements

---

## REL-COM-287

### Title

Cryptographic Validity Does Not Establish Policy Acceptability

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An implementation **MUST NOT** treat cryptographic validity as proof that a Relay Record complies with law, Provider policy, community standards or Application rules.

### Rationale

Cryptography establishes integrity and authority evidence, not the legal or policy acceptability of content.

### Source

- REM-07-550
- `design-notes/07-commit-and-verification-model.md`, Section 82

### Related Invariants

- CI-08
- CI-09
- AI-10

---

## REL-COM-288

### Title

Verification and Moderation Process Separation

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

An implementation **MUST** treat cryptographic verification and content moderation as separate processes.

### Rationale

Keeping the processes distinct preserves accurate verification results while allowing independent policy enforcement.

### Source

- REM-07-551
- `design-notes/07-commit-and-verification-model.md`, Section 82

### Related Invariants

- CI-08
- CI-09
- AI-10

---

## REL-COM-289

### Title

No Moderation-as-Cryptographic-Invalidity Claim

**Level:** Compliance

**Normative Keyword:** **SHOULD NOT**

### Statement

An Application **SHOULD NOT** represent removal by moderation as cryptographic invalidity.

### Rationale

A Record may be authentic to its Repository while separately being hidden or removed under policy.

### Source

- REM-07-553
- `design-notes/07-commit-and-verification-model.md`, Section 82

### Related Invariants

- CI-08
- CI-09
- AI-10

---

# 4. Non-Normative Material Accounting

`REM-07-552` illustrates an accurate user-facing distinction: a Record may be authentic to its Repository but hidden under Application policy. The wording is not a mandated message format.

---

# 5. Editorial QA

- Covered source: Section 82; `REM-07-550`–`553`.
- Previous endpoint: `REL-COM-286`; current range: `REL-COM-287`–`289`.
- All four REM entries are represented or explicitly accounted for.
- Legal and policy acceptability remain outside cryptographic validity.
- Verification and moderation remain mandatory separate processes.
- Moderation removal retains the `SHOULD NOT` claim boundary.
- The authentic-but-hidden statement remains non-normative.
- No moderation policy or workflow is selected.

---

# Editorial Review Notes

Part 59 prevents policy enforcement from corrupting the meaning of cryptographic verification.