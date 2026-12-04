# EA-05-09 — Schema and Interoperability Requirements Catalogue

## Part 16 — Safe Fallback, Open-With Discovery, Encryption, Blobs and Executable Records

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Schema and Interoperability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part governs safe handling of unsupported Records, prevents Application-support and encryption lock-in, preserves specialised Blobs and establishes security boundaries for executable Records.

The authoritative design source remains `design-notes/09-schema-and-interoperability-model.md`.

---

# 2. Scope

This part covers Sections 76–80 and `REM-09-277–293`. Section 81 and later permission-Schema requirements are deferred.

---

# 3. Requirements

---

## REL-SCH-203

### Title

Safe Unsupported Record Read Fallback

**Level:** Application

**Normative Keyword:** **MAY**

### Statement

An Application that cannot understand a Record fully **MAY** provide a safe read fallback.

### Rationale

A safe fallback gives users intelligible handling without pretending full semantic support.

### Source

- REM-09-277
- `design-notes/09-schema-and-interoperability-model.md`, Section 76

### Related Invariants

- CI-04
- CI-09

---

## REL-SCH-204

### Title

Safe Fallback Metadata

**Level:** Application

**Normative Keyword:** **MAY**

### Statement

A safe read fallback **MAY** show the Schema name, Schema Publisher, creation time, safe metadata and an option to open a supporting Application.

### Rationale

The permitted metadata supports identification and safe handoff to a capable Application.

### Source

- REM-09-279
- `design-notes/09-schema-and-interoperability-model.md`, Section 76

### Related Invariants

- CI-04
- CI-09

---

## REL-SCH-205

### Title

Corrupted or Misleading Fallback Prohibition

**Level:** Application

**Normative Keyword:** **MUST NOT**

### Statement

A read fallback **MUST NOT** display corrupted or misleading content.

### Rationale

Fallback mode cannot justify false or corrupted presentation.

### Source

- REM-09-280
- `design-notes/09-schema-and-interoperability-model.md`, Section 76

### Related Invariants

- CI-09
- CI-10

---

## REL-SCH-206

### Title

Open-With Application Discovery

**Level:** Provider

**Normative Keyword:** **MAY**

### Statement

A Provider **MAY** help a user discover Applications that support a Schema.

### Rationale

Discovery may improve usability without making the Provider or Publisher an exclusive gatekeeper.

### Source

- REM-09-281
- `design-notes/09-schema-and-interoperability-model.md`, Section 77

### Related Invariants

- CI-04
- CI-11

---

## REL-SCH-207

### Title

Optional Application-Support Directory

**Level:** Provider

**Normative Keyword:** **MAY**

### Statement

An Application-support directory **MAY** be omitted.

### Rationale

The directory remains optional infrastructure.

### Source

- REM-09-283
- `design-notes/09-schema-and-interoperability-model.md`, Section 77

### Related Invariants

- CI-11

---

## REL-SCH-208

### Title

Schema Publisher Application Exclusivity Prohibition

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Schema Publisher **MUST NOT** have exclusive control over which Applications may support the Schema format.

### Rationale

Open implementation requires independent Applications to support a format without Publisher permission.

### Source

- REM-09-284
- `design-notes/09-schema-and-interoperability-model.md`, Section 77

### Related Invariants

- CI-04
- CI-12

---

## REL-SCH-209

### Title

Client-Lock-In Encryption Prohibition

**Level:** Application

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** deliberately encrypt ordinary user Records solely to prevent other compatible clients from reading them.

### Rationale

The sole-purpose qualification targets deliberate format lock-in rather than legitimate confidentiality.

### Source

- REM-09-285
- `design-notes/09-schema-and-interoperability-model.md`, Section 78

### Related Invariants

- CI-04
- CI-09

---

## REL-SCH-210

### Title

Qualified Record Encryption

**Level:** Application

**Normative Keyword:** **MAY**

### Statement

Encryption **MAY** be used where required for privacy, user security, protected intellectual property or legal restrictions.

### Rationale

The four purposes preserve legitimate privacy, security, intellectual-property and legal uses.

### Source

- REM-09-286
- `design-notes/09-schema-and-interoperability-model.md`, Section 78

### Related Invariants

- CI-06
- CI-11

---

## REL-SCH-211

### Title

Portable Application-Specific Decryption or Transfer

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Where Application-specific encryption is used, the user **MUST** retain a portable way to decrypt or transfer the Record.

### Rationale

Application-specific encryption cannot remove the user's ability to move or recover data.

### Source

- REM-09-287
- `design-notes/09-schema-and-interoperability-model.md`, Section 78

### Related Invariants

- CI-04
- CI-09

---

## REL-SCH-212

### Title

Specialised Binary Schema Reference

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A Relay Schema **MAY** reference specialised binary formats.

### Rationale

Specialised content remains possible without universal native support.

### Source

- REM-09-288
- `design-notes/09-schema-and-interoperability-model.md`, Section 79

### Related Invariants

- CI-09
- CI-12

---

## REL-SCH-213

### Title

Binary Format Documentation Disclosure

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Schema documentation **SHOULD** disclose the file format, version, media type, whether the format is documented, required software, conversion options and licensing restrictions.

### Rationale

All seven disclosures expose interoperability, software and licensing dependencies.

### Source

- REM-09-289
- `design-notes/09-schema-and-interoperability-model.md`, Section 79

### Related Invariants

- CI-09
- CI-12

---

## REL-SCH-214

### Title

Unsupported Blob Preservation

**Level:** Provider

**Normative Keyword:** **MUST**

### Statement

Providers **MUST** preserve a referenced Blob even when they cannot open it.

### Rationale

Interpretation failure does not permit data loss.

### Source

- REM-09-290
- `design-notes/09-schema-and-interoperability-model.md`, Section 79

### Related Invariants

- CI-03
- CI-09

---

## REL-SCH-215

### Title

Executable Schema Heightened Safeguards

**Level:** Security

**Normative Keyword:** **MUST**

### Statement

Schemas containing executable code or automation **MUST** receive heightened safeguards.

### Rationale

Executable content can exercise authority or create side effects and therefore requires stronger controls.

### Source

- REM-09-291
- `design-notes/09-schema-and-interoperability-model.md`, Section 80

### Related Invariants

- CI-06
- CI-11

---

## REL-SCH-216

### Title

Executable Schema Security Declarations

**Level:** Security

**Normative Keyword:** **SHOULD**

### Statement

A Schema containing executable code or automation **SHOULD** declare the execution environment, permissions, network access, filesystem access, side effects, signature requirements and sandbox expectations.

### Rationale

The seven declarations expose the execution and containment model.

### Source

- REM-09-292
- `design-notes/09-schema-and-interoperability-model.md`, Section 80

### Related Invariants

- CI-06
- CI-08

---

## REL-SCH-217

### Title

Schema Validity Execution Boundary

**Level:** Provider

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** execute an unknown Record merely because it is Schema-valid.

### Rationale

Structural validity alone never grants execution authority or establishes safety.

### Source

- REM-09-293
- `design-notes/09-schema-and-interoperability-model.md`, Section 80

### Related Invariants

- CI-06
- CI-10

---

# 4. Non-Normative Material Accounting

- `REM-09-278`: fallback wording remains illustrative.
- `REM-09-282`: Application-directory listings remain illustrative.

No fallback text, directory interface, encryption method, binary format or executable environment is standardised.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-09-277–293` appears in a Source field. The two examples remain explicitly non-normative. All five fallback metadata items, seven binary-format disclosures and seven executable-Schema declarations remain present.

---

# 6. Editorial QA

- Coverage: Sections 76–80; `REM-09-277–293`.
- Numbering: `REL-SCH-203–217`, continuous after `REL-SCH-202`.
- Safe fallback remains optional but cannot show corrupted or misleading content.
- Application-support directories remain optional.
- Publishers cannot control supporting Applications exclusively.
- Encryption preserves the “solely” and “where required” qualifications.
- Users retain portable decryption or transfer.
- Unsupported Blobs remain preserved.
- Executable Schemas receive heightened safeguards and all seven declarations.
- Schema validity alone cannot authorise execution.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 16 protects open client support and preservation while separating legitimate encryption and Schema validity from lock-in and executable authority.

This part is ready for founder review and later assembly into the eventual `EA-05-09 — Schema and Interoperability Requirements Catalogue v1.0`.
