# EA-05-13 — Application and Client Compliance Requirements Catalogue

## Part 16 — Import Verification, Export Integrity and Credential Security

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Client Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines import verification, export integrity and credential security requirements for conforming Applications and Clients.

The authoritative design source remains `design-notes/13-application-and-client-compliance-model.md`.

---

# 2. Scope

This part covers Sections 76–80 and `REM-13-190–198`. Later requirements remain deferred to subsequent catalogue parts.

---

# 3. Requirements

---

## REL-CLI-178

### Title

No cryptographic-verification claim merely from import

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Imported data **MUST NOT** be represented as cryptographically verified merely because it was imported.

### Rationale

This requirement preserves import verification, complete and faithful export, and secure handling of credentials.

### Source

- REM-13-190
- `design-notes/13-application-and-client-compliance-model.md`, Sections 76–80

### Related Invariants

- CI-08
- CI-10
- CI-11

---

## REL-CLI-179

### Title

Controlled duplicate behaviour for repeated import

**Level:** Operational

**Normative Keyword:** **SHOULD NOT**

### Statement

Repeated import of the same source data **SHOULD NOT** create uncontrolled duplicates where the Import Client can recognise prior import.

### Rationale

This requirement preserves import verification, complete and faithful export, and secure handling of credentials.

### Source

- REM-13-192
- `design-notes/13-application-and-client-compliance-model.md`, Sections 76–80

### Related Invariants

- CI-08
- CI-10
- CI-11

---

## REL-CLI-180

### Title

Source identifiers and import history

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

An Import Client **SHOULD** retain source identifiers and import history.

### Rationale

This requirement preserves import verification, complete and faithful export, and secure handling of credentials.

### Source

- REM-13-193
- `design-notes/13-application-and-client-compliance-model.md`, Sections 76–80

### Related Invariants

- CI-08
- CI-10
- CI-11

---

## REL-CLI-181

### Title

Export Client preservation

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

An Export Client **MUST** preserve:

1. protocol identifiers;
2. Schemas;
3. Records;
4. Blobs;
5. provenance;
6. integrity data; and
7. completeness declaration.

### Rationale

This requirement preserves import verification, complete and faithful export, and secure handling of credentials.

### Source

- REM-13-194
- `design-notes/13-application-and-client-compliance-model.md`, Sections 76–80

### Related Invariants

- CI-08
- CI-10
- CI-11

---

## REL-CLI-182

### Title

No incomplete flattening labelled complete

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Export Client **MUST NOT** flatten a complete Relay export into an incomplete format while labelling the result complete.

### Rationale

This requirement preserves import verification, complete and faithful export, and secure handling of credentials.

### Source

- REM-13-195
- `design-notes/13-application-and-client-compliance-model.md`, Sections 76–80

### Related Invariants

- CI-08
- CI-10
- CI-11

---

## REL-CLI-183

### Title

Application credential protection

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

Applications **MUST** protect:

1. access tokens;
2. refresh authority;
3. delegated keys;
4. device credentials;
5. local private caches; and
6. encryption keys.

### Rationale

This requirement preserves import verification, complete and faithful export, and secure handling of credentials.

### Source

- REM-13-196
- `design-notes/13-application-and-client-compliance-model.md`, Sections 76–80

### Related Invariants

- CI-08
- CI-10
- CI-11

---

## REL-CLI-184

### Title

No sensitive-credential exposure

**Level:** Operational

**Normative Keyword:** **SHOULD NOT**

### Statement

Sensitive credentials **SHOULD NOT** be exposed in:

1. logs;
2. URLs;
3. analytics;
4. crash reports; or
5. browser storage without appropriate controls.

### Rationale

This requirement preserves import verification, complete and faithful export, and secure handling of credentials.

### Source

- REM-13-197
- `design-notes/13-application-and-client-compliance-model.md`, Sections 76–80

### Related Invariants

- CI-08
- CI-10
- CI-11

---

## REL-CLI-185

### Title

Browser-authorisation redirect protection

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

Applications using browser-based authorisation **MUST** protect against:

1. callback substitution;
2. state manipulation;
3. replay;
4. malicious redirects;
5. session fixation; and
6. intercepted authorisation codes.

### Rationale

This requirement preserves import verification, complete and faithful export, and secure handling of credentials.

### Source

- REM-13-198
- `design-notes/13-application-and-client-compliance-model.md`, Sections 76–80

### Related Invariants

- CI-08
- CI-10
- CI-11

---

# 4. Non-Normative Material Accounting

- `REM-13-191`: Imported-username example is non-normative remains non-normative.

No illustrative material in this part creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-13-190–198` appears in a Source field. Any non-normative item remains explicitly accounted for and does not receive a `REL-CLI` identifier.

---

# 6. Editorial QA

- Coverage: Sections 76–80; `REM-13-190–198`.
- Numbering: `REL-CLI-178–185`, continuous after `REL-CLI-177`.
- Normative entries: 8; non-normative entries: 1.
- Modal strength, conditions, exceptions and qualifications are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 16 preserves the source's normative boundaries without selecting unresolved wire formats, registries or governance policy.

This part is ready for founder review and later canonical assembly.
