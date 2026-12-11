# EA-05-12 — Provider Compliance Requirements Catalogue

## Part 8 — Recovery, Open Application Access and Permission Enforcement

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Provider Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Migration Receipt support, emergency restoration, recovery disclosure, compatible third-party Application access, first-party neutrality and Permission Grant enforcement.

The authoritative design source remains `design-notes/12-provider-compliance-model.md`.

---

# 2. Scope

This part covers Sections 36–40 and `REM-12-091–101`. Section 41 and later partial-approval requirements are deferred.

---

# 3. Requirements

---

## REL-PRV-087

### Title

Migration Receipt support

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

The source and destination Providers **SHOULD** produce or support a Migration Receipt containing:

1. the source;
2. the destination;
3. migration scope;
4. the initial snapshot head;
5. the final Repository Head;
6. the verification result;
7. activation time;
8. the residual source-data policy;
9. Grant continuity status;
10. unsupported items; and
11. signatures.

### Rationale

This requirement preserves migration evidence, truthful recovery, open Application access, first-party neutrality and exact Permission Grant enforcement.

### Source

- REM-12-091
- `design-notes/12-provider-compliance-model.md`, Sections 36–40

### Related Invariants

- CI-03
- CI-04
- CI-06
- CI-08

---

## REL-PRV-088

### Title

Emergency restoration support

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

A compliant Full Relay Provider **MUST** support restoration from a verified recovery export or replica.

### Rationale

This requirement preserves migration evidence, truthful recovery, open Application access, first-party neutrality and exact Permission Grant enforcement.

### Source

- REM-12-092
- `design-notes/12-provider-compliance-model.md`, Sections 36–40

### Related Invariants

- CI-03
- CI-04
- CI-06
- CI-08

---

## REL-PRV-089

### Title

Recovered-state disclosure

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

A compliant Full Relay Provider **MUST** accurately disclose:

1. the last recovered Repository Head;
2. any missing Commit range;
3. any missing Blobs;
4. unresolved conflicts; and
5. the restored Identity state.

### Rationale

This requirement preserves migration evidence, truthful recovery, open Application access, first-party neutrality and exact Permission Grant enforcement.

### Source

- REM-12-093
- `design-notes/12-provider-compliance-model.md`, Sections 36–40

### Related Invariants

- CI-03
- CI-04
- CI-06
- CI-08

---

## REL-PRV-090

### Title

No false continuity claim after loss

**Level:** Operational

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** claim complete continuity where data was lost.

### Rationale

This requirement preserves migration evidence, truthful recovery, open Application access, first-party neutrality and exact Permission Grant enforcement.

### Source

- REM-12-094
- `design-notes/12-provider-compliance-model.md`, Sections 36–40

### Related Invariants

- CI-03
- CI-04
- CI-06
- CI-08

---

## REL-PRV-091

### Title

Compatible third-party Application access

**Level:** Application

**Normative Keyword:** **MUST**

### Statement

A compliant Provider **MUST** permit compatible third-party Applications to request access through documented interfaces.

### Rationale

This requirement preserves migration evidence, truthful recovery, open Application access, first-party neutrality and exact Permission Grant enforcement.

### Source

- REM-12-095
- `design-notes/12-provider-compliance-model.md`, Sections 36–40

### Related Invariants

- CI-03
- CI-04
- CI-06
- CI-08

---

## REL-PRV-092

### Title

Permitted Application-access controls

**Level:** Application

**Normative Keyword:** **MAY**

### Statement

A Provider **MAY** require:

1. an Application Manifest;
2. security controls;
3. callback registration;
4. rate limits;
5. user approval;
6. abuse prevention; and
7. conformance with relevant protocol requirements.

### Rationale

This requirement preserves migration evidence, truthful recovery, open Application access, first-party neutrality and exact Permission Grant enforcement.

### Source

- REM-12-096
- `design-notes/12-provider-compliance-model.md`, Sections 36–40

### Related Invariants

- CI-03
- CI-04
- CI-06
- CI-08

---

## REL-PRV-093

### Title

No first-party-only Application access

**Level:** Application

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** restrict Application access solely to its own first-party Applications.

### Rationale

This requirement preserves migration evidence, truthful recovery, open Application access, first-party neutrality and exact Permission Grant enforcement.

### Source

- REM-12-097
- `design-notes/12-provider-compliance-model.md`, Sections 36–40

### Related Invariants

- CI-03
- CI-04
- CI-06
- CI-08

---

## REL-PRV-094

### Title

No undisclosed first-party protocol advantage

**Level:** Application

**Normative Keyword:** **MUST NOT**

### Statement

A Provider’s first-party Application **MUST NOT** receive hidden protocol access unavailable to equivalent third-party Applications, except for:

1. necessary Provider administration;
2. explicitly disclosed integrated-service features; and
3. security-sensitive internal operations that are not Application capabilities.

### Rationale

This requirement preserves migration evidence, truthful recovery, open Application access, first-party neutrality and exact Permission Grant enforcement.

### Source

- REM-12-098
- `design-notes/12-provider-compliance-model.md`, Sections 36–40

### Related Invariants

- CI-03
- CI-04
- CI-06
- CI-08

---

## REL-PRV-095

### Title

Optional-feature distinction

**Level:** Application

**Normative Keyword:** **MUST**

### Statement

Optional first-party features **MUST** remain distinguishable from mandatory hosting operations.

### Rationale

This requirement preserves migration evidence, truthful recovery, open Application access, first-party neutrality and exact Permission Grant enforcement.

### Source

- REM-12-099
- `design-notes/12-provider-compliance-model.md`, Sections 36–40

### Related Invariants

- CI-03
- CI-04
- CI-06
- CI-08

---

## REL-PRV-096

### Title

Permission Grant enforcement dimensions

**Level:** Application

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** enforce Permission Grants according to:

1. resource;
2. action;
3. duration;
4. purpose, where technically enforceable;
5. installation;
6. user-present or background mode; and
7. revocation state.

### Rationale

This requirement preserves migration evidence, truthful recovery, open Application access, first-party neutrality and exact Permission Grant enforcement.

### Source

- REM-12-100
- `design-notes/12-provider-compliance-model.md`, Sections 36–40

### Related Invariants

- CI-03
- CI-04
- CI-06
- CI-08

---

## REL-PRV-097

### Title

No broader access token than Grant

**Level:** Application

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** issue an access token broader than the approved Permission Grant.

### Rationale

This requirement preserves migration evidence, truthful recovery, open Application access, first-party neutrality and exact Permission Grant enforcement.

### Source

- REM-12-101
- `design-notes/12-provider-compliance-model.md`, Sections 36–40

### Related Invariants

- CI-03
- CI-04
- CI-06
- CI-08

---

# 4. Non-Normative Material Accounting

No non-normative REM entry occurs in this range.

No Migration Receipt encoding, recovery transport, Application protocol, access-token format or Permission Grant representation is selected.

---

# 5. Consolidation and Traceability Record

Every identifier in `REM-12-091–101` appears in a Source field. All Receipt fields, recovered-state disclosures, access-control permissions, neutrality exceptions and Permission Grant dimensions remain explicit.

---

# 6. Editorial QA

- Coverage: Sections 36–40; `REM-12-091–101`.
- Numbering: `REL-PRV-087–097`.
- Normative entries: 11.
- Migration Receipt production or support retains recommendation strength.
- Emergency restoration and accurate loss disclosure remain mandatory for the qualified Provider role.
- Compatible third-party Applications can request access through documented interfaces.
- First-party neutrality retains all source-listed exceptions.
- Purpose enforcement remains qualified by technical enforceability.
- Access tokens cannot exceed approved Permission Grants.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 8 preserves migration evidence and open Application interoperability without standardising Receipt, token or Permission encodings.

This part is ready for founder review and later canonical assembly.
