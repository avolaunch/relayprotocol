# EA-05-12 — Provider Compliance Requirements Catalogue

## Part 6 — Export Availability, Verification and Encryption

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Provider Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines export completeness declarations, request availability, proportionate controls, Provider Manifest disclosures, independent verification and secure encryption.

The authoritative design source remains `design-notes/12-provider-compliance-model.md`.

---

# 2. Scope

This part covers Sections 26–30 and `REM-12-071–081`. Section 31 and later operational-migration requirements are deferred.

---

# 3. Requirements

---

## REL-PRV-067

### Title

Export completeness classification

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Every Relay export **MUST** state whether it is:

1. complete;
2. partial;
3. public-only;
4. metadata-only;
5. collection-limited;
6. date-limited; or
7. a recovery export.

### Rationale

This requirement preserves usable, accurately described and independently verifiable exports without weakening security or Controller portability.

### Source

- REM-12-071
- `design-notes/12-provider-compliance-model.md`, Sections 26–30

### Related Invariants

- CI-03
- CI-08
- CI-10

---

## REL-PRV-068

### Title

No false complete-export label

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** label a partial archive as a complete Relay export.

### Rationale

This requirement preserves usable, accurately described and independently verifiable exports without weakening security or Controller portability.

### Source

- REM-12-072
- `design-notes/12-provider-compliance-model.md`, Sections 26–30

### Related Invariants

- CI-03
- CI-08
- CI-10

---

## REL-PRV-069

### Title

Export request without unreasonable friction

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A Controller **MUST** be able to request a Relay export without unreasonable friction.

### Rationale

This requirement preserves usable, accurately described and independently verifiable exports without weakening security or Controller portability.

### Source

- REM-12-073
- `design-notes/12-provider-compliance-model.md`, Sections 26–30

### Related Invariants

- CI-03
- CI-08
- CI-10

---

## REL-PRV-070

### Title

Proportionate export controls

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A Provider **MAY** apply proportionate export controls for:

1. fresh authentication;
2. private-data protection;
3. large-transfer preparation;
4. abuse prevention;
5. unpaid storage charges, where lawful; and
6. legal restrictions.

### Rationale

This requirement preserves usable, accurately described and independently verifiable exports without weakening security or Controller portability.

### Source

- REM-12-074
- `design-notes/12-provider-compliance-model.md`, Sections 26–30

### Related Invariants

- CI-03
- CI-08
- CI-10

---

## REL-PRV-071

### Title

No obstructive export delay or review

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** use artificial delay or unnecessary manual review to obstruct departure.

### Rationale

This requirement preserves usable, accurately described and independently verifiable exports without weakening security or Controller portability.

### Source

- REM-12-075
- `design-notes/12-provider-compliance-model.md`, Sections 26–30

### Related Invariants

- CI-03
- CI-08
- CI-10

---

## REL-PRV-072

### Title

Periodic export or backup support

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A Provider **SHOULD** support periodic exports or backup synchronisation.

### Rationale

This requirement preserves usable, accurately described and independently verifiable exports without weakening security or Controller portability.

### Source

- REM-12-076
- `design-notes/12-provider-compliance-model.md`, Sections 26–30

### Related Invariants

- CI-03
- CI-08
- CI-10

---

## REL-PRV-073

### Title

Provider Manifest export disclosure

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A Provider Manifest **MUST** disclose:

1. whether on-demand export is supported;
2. rate limits;
3. the expected preparation method;
4. incremental-export support; and
5. recovery-export options.

### Rationale

This requirement preserves usable, accurately described and independently verifiable exports without weakening security or Controller portability.

### Source

- REM-12-077
- `design-notes/12-provider-compliance-model.md`, Sections 26–30

### Related Invariants

- CI-03
- CI-08
- CI-10

---

## REL-PRV-074

### Title

Independently verifiable export data

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A Relay export **MUST** include enough data for an independent tool to verify:

1. Identity consistency;
2. Repository consistency;
3. Commit validity;
4. Record integrity;
5. Blob integrity;
6. export completeness; and
7. the declared Repository Head.

### Rationale

This requirement preserves usable, accurately described and independently verifiable exports without weakening security or Controller portability.

### Source

- REM-12-078
- `design-notes/12-provider-compliance-model.md`, Sections 26–30

### Related Invariants

- CI-03
- CI-08
- CI-10

---

## REL-PRV-075

### Title

Secure encryption support for sensitive exports

**Level:** Security

**Normative Keyword:** **MUST**

### Statement

A Relay export containing restricted or private Records **MUST** support secure encryption.

### Rationale

This requirement preserves usable, accurately described and independently verifiable exports without weakening security or Controller portability.

### Source

- REM-12-079
- `design-notes/12-provider-compliance-model.md`, Sections 26–30

### Related Invariants

- CI-03
- CI-08
- CI-10

---

## REL-PRV-076

### Title

Prohibited sensitive-export delivery mechanisms

**Level:** Security

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** produce a sensitive Relay export through:

1. a publicly accessible URL;
2. an unencrypted email attachment;
3. a permanent reusable link; or
4. a weak shared password.

### Rationale

This requirement preserves usable, accurately described and independently verifiable exports without weakening security or Controller portability.

### Source

- REM-12-080
- `design-notes/12-provider-compliance-model.md`, Sections 26–30

### Related Invariants

- CI-03
- CI-08
- CI-10

---

## REL-PRV-077

### Title

Source-independent export decryption

**Level:** Security

**Normative Keyword:** **MUST**

### Statement

A Controller **MUST** retain a usable way to decrypt a Relay export independently of the source Provider.

### Rationale

This requirement preserves usable, accurately described and independently verifiable exports without weakening security or Controller portability.

### Source

- REM-12-081
- `design-notes/12-provider-compliance-model.md`, Sections 26–30

### Related Invariants

- CI-03
- CI-08
- CI-10

---

# 4. Non-Normative Material Accounting

No non-normative REM entry occurs in this range.

No export transport, encryption algorithm, key format, rate limit, preparation interval or charging rule is selected.

---

# 5. Consolidation and Traceability Record

Every identifier in `REM-12-071–081` appears in a Source field. All completeness classes, request controls, anti-obstruction rules, Manifest disclosures, verification inputs and prohibited sensitive-export delivery mechanisms remain explicit.

---

# 6. Editorial QA

- Coverage: Sections 26–30; `REM-12-071–081`.
- Numbering: `REL-PRV-067–077`.
- Normative entries: 11.
- Partial archives cannot be labelled complete.
- Export controls remain proportionate, and unpaid-storage controls remain qualified by lawfulness.
- Periodic export and backup support retain recommendation strength.
- Sensitive exports require secure encryption and exclude all source-listed insecure delivery mechanisms.
- Controllers retain a source-Provider-independent decryption path.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 6 preserves practical export access and independent verification while leaving timing, transport, pricing and cryptographic mechanisms open.

This part is ready for founder review and later canonical assembly.
