# EA-05-13 — Application and Client Compliance Requirements Catalogue

## Part 3 — Canonical Substitutes, Application Identity and Manifests

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Client Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the prohibition on concealed canonical substitutes, stable Application Identity, signed and versioned Manifests, Manifest accuracy and material-change review.

The authoritative design source remains `design-notes/13-application-and-client-compliance-model.md`.

---

# 2. Scope

This part covers Sections 11–15 and `REM-13-041–054`. Section 16 and later Permission-request requirements are deferred.

---

# 3. Requirements

---

## REL-CLI-036

### Title

No concealed private source of user-created truth

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** maintain a private internal database as the real source of user-created truth while writing only a reduced or decorative copy to Relay.

### Rationale

This requirement prevents concealed canonical substitution while preserving stable Application identity, accurate Manifest disclosure and proportionate re-authorisation.

### Source

- REM-13-041
- `design-notes/13-application-and-client-compliance-model.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-037

### Title

Prohibited reduced-copy patterns

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** conceal materially complete user-created state through patterns such as:

1. storing the full article privately while placing only a summary in Relay;
2. storing Relationship membership privately while exporting only follower counts;
3. storing complete design documents privately while writing only preview images; or
4. keeping comments and revisions privately while claiming the Relay post is fully portable.

### Rationale

This requirement prevents concealed canonical substitution while preserving stable Application identity, accurate Manifest disclosure and proportionate re-authorisation.

### Source

- REM-13-042
- `design-notes/13-application-and-client-compliance-model.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-038

### Title

Conditions for a reduced Relay representation

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A reduced Relay representation **MAY** be used only where:

1. the limitation is inherent to the feature;
2. the user is informed;
3. the Application identifies what is non-portable;
4. the Application offers export where practical; and
5. the Application does not falsely claim full Relay compatibility for that feature.

### Rationale

This requirement prevents concealed canonical substitution while preserving stable Application identity, accurate Manifest disclosure and proportionate re-authorisation.

### Source

- REM-13-043
- `design-notes/13-application-and-client-compliance-model.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-039

### Title

Stable Application Identity for non-public access

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Every Application requesting non-public access **MUST** have a stable Application Identity.

### Rationale

This requirement prevents concealed canonical substitution while preserving stable Application identity, accurate Manifest disclosure and proportionate re-authorisation.

### Source

- REM-13-044
- `design-notes/13-application-and-client-compliance-model.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-040

### Title

Application Identity distinctions

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

An Application Identity **MUST** remain distinguishable from:

1. visible product name;
2. company name;
3. domain;
4. installation;
5. software version;
6. OAuth client identifier; and
7. internal account identifier.

### Rationale

This requirement prevents concealed canonical substitution while preserving stable Application identity, accurate Manifest disclosure and proportionate re-authorisation.

### Source

- REM-13-045
- `design-notes/13-application-and-client-compliance-model.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-041

### Title

Branding and infrastructure change continuity

**Level:** Operational

**Normative Keyword:** **MUST NOT**

### Statement

A branding or infrastructure change **MUST NOT** automatically be treated as creating a new Application Identity.

### Rationale

This requirement prevents concealed canonical substitution while preserving stable Application identity, accurate Manifest disclosure and proportionate re-authorisation.

### Source

- REM-13-046
- `design-notes/13-application-and-client-compliance-model.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-042

### Title

Controller or material-trust change response

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

A change of Application Controller or a material trust change **MAY** require a new Application Identity or re-authorisation.

### Rationale

This requirement prevents concealed canonical substitution while preserving stable Application identity, accurate Manifest disclosure and proportionate re-authorisation.

### Source

- REM-13-047
- `design-notes/13-application-and-client-compliance-model.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-043

### Title

Signed versioned Application Manifest

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A compliant Application **MUST** publish a signed, versioned Application Manifest.

### Rationale

This requirement prevents concealed canonical substitution while preserving stable Application identity, accurate Manifest disclosure and proportionate re-authorisation.

### Source

- REM-13-048
- `design-notes/13-application-and-client-compliance-model.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-044

### Title

Recommended Application Manifest contents

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

An Application Manifest **SHOULD** include:

1. Application Identity;
2. visible name;
3. accountable operator;
4. verified domains;
5. Application category;
6. protocol versions;
7. redirect locations;
8. public keys;
9. supported Schemas;
10. support levels;
11. requested capability catalogue;
12. data-retention practices;
13. onward-sharing practices;
14. AI usage;
15. background operation;
16. sub-processors;
17. security contact;
18. incident endpoint;
19. Manifest version; and
20. signature.

### Rationale

This requirement prevents concealed canonical substitution while preserving stable Application identity, accurate Manifest disclosure and proportionate re-authorisation.

### Source

- REM-13-049
- `design-notes/13-application-and-client-compliance-model.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-045

### Title

Manifest behaviour accuracy

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

The Application Manifest **MUST** accurately describe current Application behaviour.

### Rationale

This requirement prevents concealed canonical substitution while preserving stable Application identity, accurate Manifest disclosure and proportionate re-authorisation.

### Source

- REM-13-050
- `design-notes/13-application-and-client-compliance-model.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-046

### Title

Prohibited inaccurate Manifest behaviour

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT**:

1. request one purpose while performing another;
2. omit a material sub-processor;
3. declare temporary retention while retaining indefinitely;
4. declare no AI training while conducting model training;
5. describe background access as session-only; or
6. claim full Schema support where only partial rendering exists.

### Rationale

This requirement prevents concealed canonical substitution while preserving stable Application identity, accurate Manifest disclosure and proportionate re-authorisation.

### Source

- REM-13-051
- `design-notes/13-application-and-client-compliance-model.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-047

### Title

New Manifest version for material changes

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A material Application change **MUST** produce a new Application Manifest version.

### Rationale

This requirement prevents concealed canonical substitution while preserving stable Application identity, accurate Manifest disclosure and proportionate re-authorisation.

### Source

- REM-13-052
- `design-notes/13-application-and-client-compliance-model.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-048

### Title

User review or re-authorisation for material changes

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

The following changes **SHOULD** normally require user review or re-authorisation:

1. expanded data access;
2. new write capabilities;
3. new deletion capabilities;
4. general model training;
5. new human review;
6. onward sharing;
7. new background access;
8. changed Application Controller;
9. materially longer retention;
10. new private-data categories; or
11. added high-authority operations.

### Rationale

This requirement prevents concealed canonical substitution while preserving stable Application identity, accurate Manifest disclosure and proportionate re-authorisation.

### Source

- REM-13-053
- `design-notes/13-application-and-client-compliance-model.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-049

### Title

No renewed approval requirement for non-material changes

**Level:** Conformance

**Normative Keyword:** **MUST NOT**

### Statement

Cosmetic or non-material changes **MUST NOT** be required to trigger renewed approval merely because a Manifest version changes.

### Rationale

This requirement prevents concealed canonical substitution while preserving stable Application identity, accurate Manifest disclosure and proportionate re-authorisation.

### Source

- REM-13-054
- `design-notes/13-application-and-client-compliance-model.md`, Sections 11–15

### Related Invariants

- CI-04
- CI-06
- CI-11

---

# 4. Non-Normative Material Accounting

No independently numbered non-normative entry occurs in this range. The reduced-copy patterns remain examples governed by the concealed-substitute prohibition and do not create an exhaustive feature taxonomy.

---

# 5. Consolidation and Traceability Record

Every identifier in `REM-13-041–054` appears in a Source field. All reduced-representation conditions, Application Identity distinctions, Manifest fields, accuracy prohibitions and material-change categories remain represented.

---

# 6. Editorial QA

- Coverage: Sections 11–15; `REM-13-041–054`.
- Numbering: `REL-CLI-036–049`, continuous after `REL-CLI-035`.
- Normative entries: 14.
- Reduced representations retain every qualification, including practical export.
- Manifest contents and material-change review retain SHOULD strength.
- Cosmetic and non-material changes do not automatically trigger renewed approval.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 3 separates stable Application identity and accurate disclosure from branding, infrastructure and non-material change.

This part is ready for founder review and later canonical assembly.
