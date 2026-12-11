# EA-05-12 — Provider Compliance Requirements Catalogue

## Part 10 — Event Correctness, Gap Recovery and Migration Boundaries

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Provider Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Event acceptance ordering, reference information, duplicate-safe retry, gap recovery, protected Event access and migration stream boundaries.

The authoritative design source remains `design-notes/12-provider-compliance-model.md`.

---

# 2. Scope

This part covers Sections 46–50 and `REM-12-112–121`. Section 51 and later Blob requirements are deferred.

---

# 3. Requirements

---

## REL-PRV-108

### Title

No premature successful canonical Event

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** emit a successful canonical Event before the underlying operation is accepted.

### Rationale

This requirement preserves truthful, duplicate-safe and authority-limited Event delivery across recovery and migration boundaries.

### Source

- REM-12-112
- `design-notes/12-provider-compliance-model.md`, Sections 46–50

### Related Invariants

- CI-06
- CI-07
- CI-08

---

## REL-PRV-109

### Title

Repository Event references

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A Repository Event **SHOULD** reference:

1. the canonical Commit;
2. the Repository Head;
3. the affected Record or Collection; and
4. a stable Event Identifier.

### Rationale

This requirement preserves truthful, duplicate-safe and authority-limited Event delivery across recovery and migration boundaries.

### Source

- REM-12-113
- `design-notes/12-provider-compliance-model.md`, Sections 46–50

### Related Invariants

- CI-06
- CI-07
- CI-08

---

## REL-PRV-110

### Title

Stable Event Identifier on retry

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Where Event delivery is retried, a Provider **MUST** retain the same Event Identifier.

### Rationale

This requirement preserves truthful, duplicate-safe and authority-limited Event delivery across recovery and migration boundaries.

### Source

- REM-12-114
- `design-notes/12-provider-compliance-model.md`, Sections 46–50

### Related Invariants

- CI-06
- CI-07
- CI-08

---

## REL-PRV-111

### Title

At-least-once delivery documentation

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A Provider **SHOULD** document that Event delivery is at least once.

### Rationale

This requirement preserves truthful, duplicate-safe and authority-limited Event delivery across recovery and migration boundaries.

### Source

- REM-12-115
- `design-notes/12-provider-compliance-model.md`, Sections 46–50

### Related Invariants

- CI-06
- CI-07
- CI-08

---

## REL-PRV-112

### Title

Event-gap response and resynchronisation path

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

If requested Events are no longer available, a Provider **MUST**:

1. return a clear gap response; and
2. offer a canonical resynchronisation path.

### Rationale

This requirement preserves truthful, duplicate-safe and authority-limited Event delivery across recovery and migration boundaries.

### Source

- REM-12-116
- `design-notes/12-provider-compliance-model.md`, Sections 46–50

### Related Invariants

- CI-06
- CI-07
- CI-08

---

## REL-PRV-113

### Title

No misleading latest-Event response

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** return only the latest Event while implying that no Events were missed.

### Rationale

This requirement preserves truthful, duplicate-safe and authority-limited Event delivery across recovery and migration boundaries.

### Source

- REM-12-117
- `design-notes/12-provider-compliance-model.md`, Sections 46–50

### Related Invariants

- CI-06
- CI-07
- CI-08

---

## REL-PRV-114

### Title

Active authority for protected Events

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Access to private or restricted Events **MUST** be limited by active authority.

### Rationale

This requirement preserves truthful, duplicate-safe and authority-limited Event delivery across recovery and migration boundaries.

### Source

- REM-12-118
- `design-notes/12-provider-compliance-model.md`, Sections 46–50

### Related Invariants

- CI-06
- CI-07
- CI-08

---

## REL-PRV-115

### Title

Grant revocation stops protected Event delivery

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Revocation of the underlying Permission Grant **MUST** stop protected Event delivery.

### Rationale

This requirement preserves truthful, duplicate-safe and authority-limited Event delivery across recovery and migration boundaries.

### Source

- REM-12-119
- `design-notes/12-provider-compliance-model.md`, Sections 46–50

### Related Invariants

- CI-06
- CI-07
- CI-08

---

## REL-PRV-116

### Title

Source migration stream boundary

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

After migration, the source Provider **MUST** expose a clear final Event-stream boundary where supported.

### Rationale

This requirement preserves truthful, duplicate-safe and authority-limited Event delivery across recovery and migration boundaries.

### Source

- REM-12-120
- `design-notes/12-provider-compliance-model.md`, Sections 46–50

### Related Invariants

- CI-06
- CI-07
- CI-08

---

## REL-PRV-117

### Title

No unsolicited historical replay as new Events

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

A destination Provider **MUST NOT** replay historical Repository activity as new Events unless explicitly requested.

### Rationale

This requirement preserves truthful, duplicate-safe and authority-limited Event delivery across recovery and migration boundaries.

### Source

- REM-12-121
- `design-notes/12-provider-compliance-model.md`, Sections 46–50

### Related Invariants

- CI-06
- CI-07
- CI-08

---

# 4. Non-Normative Material Accounting

No non-normative REM entry occurs in this range.

No Event schema, transport, retry interval, gap-response encoding, resynchronisation algorithm or migration-stream representation is selected.

---

# 5. Consolidation and Traceability Record

Every identifier in `REM-12-112–121` appears in a Source field. Acceptance ordering, recommended references, retry identity, delivery documentation, gap response, authority, revocation and migration-boundary controls remain independently traceable.

---

# 6. Editorial QA

- Coverage: Sections 46–50; `REM-12-112–121`.
- Numbering: `REL-PRV-108–117`.
- Normative entries: 10.
- Successful canonical Events follow accepted operations.
- Retried delivery retains the same Event Identifier.
- Event gaps produce explicit disclosure and a canonical resynchronisation path.
- Protected delivery remains authority-limited and stops on revocation.
- Source boundaries remain support-qualified and historical replay remains request-qualified.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 10 preserves trustworthy Event delivery and migration boundaries without imposing exactly-once semantics or a mandatory transport.

This part is ready for founder review and later canonical assembly.
