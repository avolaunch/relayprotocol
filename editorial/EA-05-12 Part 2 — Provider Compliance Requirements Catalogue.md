# EA-05-12 — Provider Compliance Requirements Catalogue

## Part 2 — Provider Manifest and Independent Identity Authority

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Provider Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Provider Manifest publication, Provider-independent Relay Identifiers, authorised Identity Document access, authority separation and an independent replacement-document authority path.

The authoritative design source remains `design-notes/12-provider-compliance-model.md`.

---

# 2. Scope

This part covers Sections 6–10 and `REM-12-022–034`. Section 11 and later Identity-export requirements are deferred.

---

# 3. Requirements

---

## REL-PRV-021

### Title

Signed versioned Provider Manifest

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Every compliant Provider **MUST** publish a signed, versioned Provider Manifest.

### Rationale

This requirement preserves Provider-independent Identity authority, independently usable service information and verifiable migration or resolution capability.

### Source

- REM-12-022
- `design-notes/12-provider-compliance-model.md`, Sections 6–10

### Related Invariants

- CI-01
- CI-02
- CI-03
- CI-08

---

## REL-PRV-022

### Title

Provider Manifest contents

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A Provider Manifest **SHOULD** identify:

1. Provider Identity;
2. legal or accountable operator;
3. roles performed;
4. service endpoints;
5. supported Relay versions;
6. supported compliance profiles;
7. public keys;
8. jurisdictions;
9. data locations where relevant;
10. storage and size limits;
11. supported Schema behaviour;
12. migration capabilities;
13. recovery capabilities;
14. Event-retention policy;
15. export formats;
16. content-policy reference;
17. security contact;
18. incident endpoint;
19. service-status endpoint;
20. Manifest version; and
21. signature.

### Rationale

This requirement preserves Provider-independent Identity authority, independently usable service information and verifiable migration or resolution capability.

### Source

- REM-12-023
- `design-notes/12-provider-compliance-model.md`, Sections 6–10

### Related Invariants

- CI-01
- CI-02
- CI-03
- CI-08

---

## REL-PRV-023

### Title

Provider-independent Relay Identifier

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A compliant Provider **MUST NOT** make a Relay Identifier dependent on:

1. the Provider's domain;
2. an internal database key;
3. the Provider's account number;
4. the Provider's Application username;
5. a Provider-owned blockchain token; or
6. a proprietary Registry inaccessible to other implementations.

### Rationale

This requirement preserves Provider-independent Identity authority, independently usable service information and verifiable migration or resolution capability.

### Source

- REM-12-026
- `design-notes/12-provider-compliance-model.md`, Sections 6–10

### Related Invariants

- CI-01
- CI-02
- CI-03
- CI-08

---

## REL-PRV-024

### Title

Relay Identifier validity after Provider exit

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Relay Identifier **MUST** remain valid after the Controller leaves the Provider.

### Rationale

This requirement preserves Provider-independent Identity authority, independently usable service information and verifiable migration or resolution capability.

### Source

- REM-12-027
- `design-notes/12-provider-compliance-model.md`, Sections 6–10

### Related Invariants

- CI-01
- CI-02
- CI-03
- CI-08

---

## REL-PRV-025

### Title

Authorised Identity Document access

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** allow authorised access to:

1. the current Identity Document;
2. required historical Identity Documents;
3. public keys;
4. service descriptors;
5. document version;
6. document integrity data;
7. migration status; and
8. identity state.

### Rationale

This requirement preserves Provider-independent Identity authority, independently usable service information and verifiable migration or resolution capability.

### Source

- REM-12-028
- `design-notes/12-provider-compliance-model.md`, Sections 6–10

### Related Invariants

- CI-01
- CI-02
- CI-03
- CI-08

---

## REL-PRV-026

### Title

No concealment of resolution or migration information

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** conceal information required for independent resolution or migration.

### Rationale

This requirement preserves Provider-independent Identity authority, independently usable service information and verifiable migration or resolution capability.

### Source

- REM-12-029
- `design-notes/12-provider-compliance-model.md`, Sections 6–10

### Related Invariants

- CI-01
- CI-02
- CI-03
- CI-08

---

## REL-PRV-027

### Title

Identity authority distinctions

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** distinguish between:

1. Provider-account access;
2. ordinary authentication;
3. Repository signing;
4. root identity authority;
5. recovery authority; and
6. migration authority.

### Rationale

This requirement preserves Provider-independent Identity authority, independently usable service information and verifiable migration or resolution capability.

### Source

- REM-12-030
- `design-notes/12-provider-compliance-model.md`, Sections 6–10

### Related Invariants

- CI-01
- CI-02
- CI-03
- CI-08

---

## REL-PRV-028

### Title

Provider-account access authority limit

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Access to a Provider account **MUST NOT** automatically confer unrestricted identity authority.

### Rationale

This requirement preserves Provider-independent Identity authority, independently usable service information and verifiable migration or resolution capability.

### Source

- REM-12-031
- `design-notes/12-provider-compliance-model.md`, Sections 6–10

### Related Invariants

- CI-01
- CI-02
- CI-03
- CI-08

---

## REL-PRV-029

### Title

No sole Provider replacement-document authority

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** be the sole authority capable of publishing a replacement Identity Document.

### Rationale

This requirement preserves Provider-independent Identity authority, independently usable service information and verifiable migration or resolution capability.

### Source

- REM-12-032
- `design-notes/12-provider-compliance-model.md`, Sections 6–10

### Related Invariants

- CI-01
- CI-02
- CI-03
- CI-08

---

## REL-PRV-030

### Title

Provider-independent update path

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A compliant identity-hosting arrangement **MUST** support at least one Provider-independent authority path for publishing a replacement Identity Document.

### Rationale

This requirement preserves Provider-independent Identity authority, independently usable service information and verifiable migration or resolution capability.

### Source

- REM-12-033
- `design-notes/12-provider-compliance-model.md`, Sections 6–10

### Related Invariants

- CI-01
- CI-02
- CI-03
- CI-08

---

# 4. Non-Normative and Provisional Material Accounting

- `REM-12-024`: the Provider Manifest JSON object and its field names remain a non-normative serialisation example.
- `REM-12-025`: the exact Provider Manifest structure remains an unresolved **Provisional Design Boundary** and receives no ordinary requirement identifier.
- `REM-12-034`: Controller-held root authority, recovery key, trusted-device threshold, recovery quorum, independently controlled domain and external resolution authority remain non-normative examples of independent authority paths.

No Manifest encoding, Identifier syntax, update mechanism, recovery method or resolution topology is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-12-022–034` appears in a Source field. Both non-normative examples and the provisional structure boundary remain individually accounted for. All twenty-one recommended Manifest fields, six prohibited Identifier dependencies, eight authorised-access categories and six authority distinctions remain explicit.

---

# 6. Editorial QA

- Coverage: Sections 6–10; `REM-12-022–034`.
- Numbering: `REL-PRV-021–030`.
- Normative entries: 10; non-normative entries: 2; provisional boundaries: 1.
- Manifest publication remains mandatory while Manifest contents retain recommendation strength.
- Relay Identifier continuity survives Provider departure.
- Provider-account access does not confer unrestricted Identity authority.
- At least one Provider-independent replacement-document authority path remains mandatory.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 2 preserves discoverable Provider capabilities and Provider-independent Identity authority without settling Manifest encoding or recovery topology.

This part is ready for founder review and later canonical assembly.
