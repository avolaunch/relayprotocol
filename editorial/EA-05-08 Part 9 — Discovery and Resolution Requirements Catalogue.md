# EA-05-08 — Discovery and Resolution Requirements Catalogue

## Part 9 — Handle Reassignment, History, Collision and Dispute

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Discovery and Resolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines bidirectional Handle evidence, protects historical identity continuity during Handle reassignment, and establishes collision and dispute boundaries.

The authoritative source remains `design-notes/08-discovery-and-resolution-model.md`.

---

# 2. Scope

This part covers Sections 16–20 and `REM-08-114` through `REM-08-144`. Section 21 and later permanent-identifier resolution requirements are deferred.

---

# 3. Requirements

---

## REL-RES-047

### Title
Bidirectional Handle Evidence

**Level:** Security  
**Normative Keyword:** **SHOULD**

### Statement

Relay **SHOULD** prefer bidirectional Handle verification containing evidence both that the Handle authority refers the Handle to the Relay Identity and that the Relay Identity claims the Handle.

### Rationale

Both directions reduce one-sided, stale or malicious Handle claims.

### Source
- REM-08-114
- REM-08-115
- REM-08-116
- `design-notes/08-discovery-and-resolution-model.md`, Section 16

### Related Invariants
- CI-01
- CI-08
- AI-01
- AI-06

---

## REL-RES-048

### Title
Handle Reassignment

**Level:** Architectural  
**Normative Keyword:** **MAY**

### Statement

A Handle **MAY** later be assigned to a different Relay Identity.

### Rationale

Handle reassignment is permitted but does not transfer protocol identity or history.

### Source
- REM-08-118
- `design-notes/08-discovery-and-resolution-model.md`, Section 17

### Related Invariants
- CI-01
- CI-05
- AI-01

---

## REL-RES-049

### Title
No Historical Transfer Through Handle Reassignment

**Level:** Constitutional  
**Normative Keyword:** **MUST NOT**

### Statement

Applications **MUST NOT** transfer the former Relay Identity's Relationships, Records, credentials, historical reputation, messages or Permissions to a new Relay Identity merely because a Handle was reassigned.

### Rationale

A Handle is a replaceable reference and cannot carry another identity's history or authority to its next holder.

### Source
- REM-08-120
- REM-08-121
- REM-08-122
- REM-08-123
- REM-08-124
- REM-08-125
- `design-notes/08-discovery-and-resolution-model.md`, Section 17

### Related Invariants
- CI-01
- CI-05
- CI-08
- AI-01

---

## REL-RES-050

### Title
Historical Object Identifier Continuity

**Level:** Constitutional  
**Normative Keyword:** **MUST**

### Statement

After Handle reassignment, historical objects **MUST** remain linked to the Relay Identifier of the Identity to which they originally belonged.

### Rationale

Stable identifier linkage preserves historical integrity independently of current Handle ownership.

### Source
- REM-08-126
- `design-notes/08-discovery-and-resolution-model.md`, Section 17

### Related Invariants
- CI-01
- CI-05
- AI-04

---

## REL-RES-051

### Title
Current Display Handle Change

**Level:** Application  
**Normative Keyword:** **MAY**

### Statement

A visible Handle **MAY** change in current displays following reassignment or another Handle lifecycle change.

### Rationale

Current presentation may follow current naming without rewriting historical identity references.

### Source
- REM-08-127
- `design-notes/08-discovery-and-resolution-model.md`, Section 17

### Related Invariants
- CI-01
- AI-01

---

## REL-RES-052

### Title
Former-Handle History

**Level:** Architectural  
**Normative Keyword:** **MAY**

### Statement

A Relay Identity **MAY** retain a history of former Handles.

### Rationale

History can explain older references while remaining distinct from current authority.

### Source
- REM-08-128
- `design-notes/08-discovery-and-resolution-model.md`, Section 18

### Related Invariants
- CI-01
- CI-08
- AI-01

---

## REL-RES-053

### Title
Historical Handle Authority Boundary

**Level:** Security  
**Normative Keyword:** **MUST NOT**

### Statement

A historical Handle **MUST NOT** continue to function as current Identity authority unless explicitly redirected.

### Rationale

Historical association alone does not establish current naming authority.

### Source
- REM-08-131
- `design-notes/08-discovery-and-resolution-model.md`, Section 18

### Related Invariants
- CI-01
- CI-08
- AI-06

---

## REL-RES-054

### Title
Handle Collision Definition

**Level:** Architectural  
**Normative Keyword:** **MUST**

### Statement

A Handle collision **MUST** be treated as the condition in which multiple Relay Identities claim the same Handle.

### Rationale

A defined collision state prevents silent selection of one conflicting claimant.

### Source
- REM-08-132
- `design-notes/08-discovery-and-resolution-model.md`, Section 19

### Related Invariants
- CI-08
- CI-10
- AI-01

---

## REL-RES-055

### Title
Prohibited Collision Selection Bases

**Level:** Security  
**Normative Keyword:** **MUST NOT**

### Statement

In a Handle collision, a resolver **MUST NOT** choose an Identity based only on search rank, Provider preference, the earliest cached result or visible profile similarity.

### Rationale

None of these signals establishes current Handle authority.

### Source
- REM-08-133
- REM-08-134
- REM-08-135
- REM-08-136
- `design-notes/08-discovery-and-resolution-model.md`, Section 19

### Related Invariants
- CI-08
- CI-10
- CI-11
- AI-06

---

## REL-RES-056

### Title
Current Collision Evidence

**Level:** Security  
**Normative Keyword:** **SHOULD**

### Statement

A resolver **SHOULD** require valid current Handle-Binding evidence when resolving a Handle collision.

### Rationale

Current authority evidence is the relevant basis for resolving conflicting claims.

### Source
- REM-08-137
- `design-notes/08-discovery-and-resolution-model.md`, Section 19

### Related Invariants
- CI-08
- AI-06

---

## REL-RES-057

### Title
Disputed Handle Status

**Level:** Interoperability  
**Normative Keyword:** **SHOULD**

### Statement

A Handle **SHOULD** be marked disputed until resolution when conflicting valid-looking claims exist.

### Rationale

A visible dispute state avoids presenting uncertain authority as verified.

### Source
- REM-08-138
- `design-notes/08-discovery-and-resolution-model.md`, Section 19

### Related Invariants
- CI-08
- CI-10
- AI-01

---

## REL-RES-058

### Title
Cryptographic Control Determination

**Level:** Architectural  
**Normative Keyword:** **MUST**

### Statement

The Discovery and Resolution Model **MUST** support determination of cryptographic control relevant to a Handle claim.

### Rationale

Technical control is the protocol-verifiable dimension of a Handle dispute.

### Source
- REM-08-140
- `design-notes/08-discovery-and-resolution-model.md`, Section 20

### Related Invariants
- CI-08
- AI-01

---

## REL-RES-059

### Title
Legal Rights Verification Boundary

**Level:** Compliance  
**Normative Keyword:** **MUST NOT**

### Statement

An implementation **MUST NOT** represent cryptographic Handle verification as necessarily settling all legal rights to a name.

### Rationale

Technical control and legal entitlement are distinct questions.

### Source
- REM-08-141
- `design-notes/08-discovery-and-resolution-model.md`, Section 20

### Related Invariants
- CI-08
- AI-10

---

## REL-RES-060

### Title
Handle Dispute Dimension Separation

**Level:** Application  
**Normative Keyword:** **SHOULD**

### Statement

Applications **SHOULD** distinguish technically verified control, Provider naming policy and legal ownership claims.

### Rationale

Separating these dimensions prevents one type of evidence or policy from being presented as another.

### Source
- REM-08-142
- REM-08-143
- REM-08-144
- `design-notes/08-discovery-and-resolution-model.md`, Section 20

### Related Invariants
- CI-08
- AI-10

---

# 4. Non-Normative Material Accounting

`REM-08-117`, `119`, `129`, `130` and `139` remain non-normative security analysis, examples, history explanations and dispute causes.

---

# 5. Consolidation and Traceability Record

All normative REM identifiers in `REM-08-114`–`144` appear in the Source fields above. Shared-strength lists are consolidated without dropping any direction, protected object, collision basis or dispute dimension.

---

# 6. Editorial QA

- Coverage: Sections 16–20; `REM-08-114`–`144`.
- Numbering: `REL-RES-047`–`060`, continuous after `REL-RES-046`.
- Reassignment remains permitted but transfers no history.
- Collision resolution remains evidence-based.
- Cryptographic control remains distinct from legal rights.
- No dispute process or legal rule is invented.

---

# Editorial Review Notes

This part preserves Handle flexibility while preventing reassignment or collision from rewriting identity history or authority.

This part is ready for founder review and later catalogue assembly.
