# EA-05-13 — Application and Client Compliance Requirements Catalogue

## Part 9 — Local State, Derived Data and Canonicalisation

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Client Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines non-canonical local state, user-expected continuity, derived-data creation and provenance, and canonicalisation of derived outputs.

The authoritative design source remains `design-notes/13-application-and-client-compliance-model.md`.

---

# 2. Scope

This part covers Sections 41–45 and `REM-13-115–125`. Section 46 and later inferred-profile requirements are deferred.

---

# 3. Requirements

---

## REL-CLI-108

### Title

Non-canonical local Application state

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

Applications **MAY** keep local state that is not canonical.

### Rationale

This requirement preserves honest local-state classification, reasonable continuity expectations and authority-based canonicalisation of derived outputs.

### Source

- REM-13-115
- `design-notes/13-application-and-client-compliance-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-07
- CI-10

---

## REL-CLI-109

### Title

Local-state portability qualification

**Level:** Operational

**Normative Keyword:** **MUST NOT**

### Statement

Local Application state **MUST NOT** be required to be portable unless the Application represents it as persistent user-owned state.

### Rationale

This requirement preserves honest local-state classification, reasonable continuity expectations and authority-based canonicalisation of derived outputs.

### Source

- REM-13-117
- `design-notes/13-application-and-client-compliance-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-07
- CI-10

---

## REL-CLI-110

### Title

Portable storage under reasonable continuity expectation

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

An Application **SHOULD** consider storing state portably when a reasonable user would expect that state to survive replacement of the Application.

### Rationale

This requirement preserves honest local-state classification, reasonable continuity expectations and authority-based canonicalisation of derived outputs.

### Source

- REM-13-118
- `design-notes/13-application-and-client-compliance-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-07
- CI-10

---

## REL-CLI-111

### Title

Substantive-work and digital-life continuity test

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

When assessing portable storage, an Application **SHOULD** consider whether loss of the state would leave the user's substantive work or ongoing digital life trapped in the Application.

### Rationale

This requirement preserves honest local-state classification, reasonable continuity expectations and authority-based canonicalisation of derived outputs.

### Source

- REM-13-120
- `design-notes/13-application-and-client-compliance-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-07
- CI-10

---

## REL-CLI-112

### Title

Derived-data creation

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

An Application **MAY** derive:

1. recommendation scores;
2. feed rankings;
3. summaries;
4. inferred topics;
5. analytics;
6. search indexes;
7. engagement estimates; and
8. reputation projections.

### Rationale

This requirement preserves honest local-state classification, reasonable continuity expectations and authority-based canonicalisation of derived outputs.

### Source

- REM-13-121
- `design-notes/13-application-and-client-compliance-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-07
- CI-10

---

## REL-CLI-113

### Title

Derived data is not automatically canonical

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Derived data **MUST NOT** be treated as automatically canonical.

### Rationale

This requirement preserves honest local-state classification, reasonable continuity expectations and authority-based canonicalisation of derived outputs.

### Source

- REM-13-122
- `design-notes/13-application-and-client-compliance-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-07
- CI-10

---

## REL-CLI-114

### Title

Recommended derived-data provenance

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

Where derived data is displayed or saved, an Application **SHOULD** identify:

1. producer;
2. source Records;
3. derivation time;
4. methodology category;
5. whether the result is current; and
6. whether the result entered the canonical Repository.

### Rationale

This requirement preserves honest local-state classification, reasonable continuity expectations and authority-based canonicalisation of derived outputs.

### Source

- REM-13-123
- `design-notes/13-application-and-client-compliance-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-07
- CI-10

---

## REL-CLI-115

### Title

Conditions for canonical derived output

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A derived output **MUST** become canonical only when:

1. the Controller approves or authorises it;
2. the Repository accepts it;
3. provenance is retained; and
4. its Schema permits canonical storage.

### Rationale

This requirement preserves honest local-state classification, reasonable continuity expectations and authority-based canonicalisation of derived outputs.

### Source

- REM-13-124
- `design-notes/13-application-and-client-compliance-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-07
- CI-10

---

## REL-CLI-116

### Title

No unauthorised inferred Records

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** fill the user's Repository with inferred Records without authority.

### Rationale

This requirement preserves honest local-state classification, reasonable continuity expectations and authority-based canonicalisation of derived outputs.

### Source

- REM-13-125
- `design-notes/13-application-and-client-compliance-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-07
- CI-10

---

# 4. Non-Normative Material Accounting

- `REM-13-116`: Local-state examples are non-normative remains non-normative.
- `REM-13-119`: Continuity-state examples are non-normative remains non-normative.

No local-state format, portable feature set, derivation method or methodology taxonomy is selected by these examples.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-13-115–125` appears in a Source field. Both non-normative entries remain accounted for. All derived-data categories, provenance fields and canonicalisation conditions remain represented.

---

# 6. Editorial QA

- Coverage: Sections 41–45; `REM-13-115–125`.
- Numbering: `REL-CLI-108–116`, continuous after `REL-CLI-107`.
- Normative entries: 9; non-normative entries: 2.
- Local-state portability retains the persistent-user-owned-state exception.
- Continuity assessment retains reasonable-user and replacement qualifications.
- Derived data is not automatically canonical.
- Controller approval, Repository acceptance, provenance and Schema permission remain cumulative.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 9 permits local and derived state without allowing it to become hidden canonical truth.

This part is ready for founder review and later canonical assembly.
