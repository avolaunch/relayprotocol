# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 44 — Blob Integrity Verification

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Blob-integrity verification controls and keeps cryptographic integrity distinct from claims about content safety, malware or content policy.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 67 and verified REM-07 requirements `REM-07-457` through `REM-07-464`.

---

# 3. Requirements

---

## REL-COM-210

### Title

Blob Content-Hash Recalculation

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A verifier **MUST** recalculate a Blob's Content Hash when cryptographically verifying the Blob.

### Rationale

Independent recalculation establishes whether the Blob bytes match their asserted integrity identifier.

### Source

- REM-07-457
- `design-notes/07-commit-and-verification-model.md`, Section 67

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-211

### Title

Blob Hash-Algorithm Confirmation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A Blob verifier **SHOULD** confirm the hash algorithm.

### Rationale

This confirmation preserves the corresponding integrity or reference evidence as an independently auditable Blob-verification control.

### Source

- REM-07-458
- `design-notes/07-commit-and-verification-model.md`, Section 67

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-212

### Title

Blob Byte-Length Confirmation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A Blob verifier **SHOULD** confirm the Blob byte length.

### Rationale

This confirmation preserves the corresponding integrity or reference evidence as an independently auditable Blob-verification control.

### Source

- REM-07-459
- `design-notes/07-commit-and-verification-model.md`, Section 67

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-213

### Title

Declared Blob Media-Type Confirmation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A Blob verifier **SHOULD** confirm the Blob media type where declared.

### Rationale

This confirmation preserves the corresponding integrity or reference evidence as an independently auditable Blob-verification control.

### Source

- REM-07-460
- `design-notes/07-commit-and-verification-model.md`, Section 67

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-214

### Title

Blob Content-Hash Confirmation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A Blob verifier **SHOULD** confirm the Blob Content Hash.

### Rationale

This confirmation preserves the corresponding integrity or reference evidence as an independently auditable Blob-verification control.

### Source

- REM-07-461
- `design-notes/07-commit-and-verification-model.md`, Section 67

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-215

### Title

Blob Record-Reference Confirmation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

A Blob verifier **SHOULD** confirm the Relay Record references to the Blob.

### Rationale

This confirmation preserves the corresponding integrity or reference evidence as an independently auditable Blob-verification control.

### Source

- REM-07-462
- `design-notes/07-commit-and-verification-model.md`, Section 67

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-216

### Title

No Media-Type Safety Claim

**Level:** Compliance

**Normative Keyword:** **MUST NOT**

### Statement

A verifier **MUST NOT** represent a declared Blob media type alone as proof of content safety.

### Rationale

Media-type metadata describes an asserted format; it does not demonstrate that the content is safe to process or consume.

### Source

- REM-07-463
- `design-notes/07-commit-and-verification-model.md`, Section 67

### Related Invariants

- CI-08
- CI-09
- AI-10

---

## REL-COM-217

### Title

Blob Integrity Separate from Malware and Policy Checks

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

An implementation **MUST** distinguish Blob-integrity verification from malware and content-policy checks.

### Rationale

A Blob can match its expected hash while remaining unsafe or contrary to policy; these outcomes require separate semantics.

### Source

- REM-07-464
- `design-notes/07-commit-and-verification-model.md`, Section 67

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

# 4. Non-Normative Material Accounting

No additional non-normative example is introduced. This part does not prescribe malware engines, content-policy rules or media-sniffing behaviour.

---

# 5. Editorial QA

- Covered source: Section 67; `REM-07-457`–`464`.
- Previous endpoint: `REL-COM-209`; current range: `REL-COM-210`–`217`.
- All eight REM entries are represented.
- Each recommended Blob confirmation remains independently traceable.
- The media-type confirmation preserves the “where declared” qualification.
- Hash recalculation remains `MUST`; media type alone remains insufficient for safety claims.
- Integrity, malware and policy checks remain distinct.
- No scanning or content-policy mechanism is invented.

---

# Editorial Review Notes

Part 44 defines what Blob integrity establishes and, equally importantly, what it does not establish.