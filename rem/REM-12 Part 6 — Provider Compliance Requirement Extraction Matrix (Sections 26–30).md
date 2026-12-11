# REM-12 Part 6 — Provider Compliance Requirement Extraction Matrix (Sections 26–30)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 26–30 of `design-notes/12-provider-compliance-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-12 sequence from `REM-12-070`.

---

## Extraction scope

This part covers export completeness declarations, export request availability, export frequency disclosure, independent export verification and secure export encryption.

Requirement identifiers continue at `REM-12-071`.

---

## REM-12-071 — Export completeness classification

**Source**  
Section 26 lists the completeness classifications every export must state.

**Requirement**  
Every Relay export **MUST** state whether it is:

1. complete;
2. partial;
3. public-only;
4. metadata-only;
5. collection-limited;
6. date-limited; or
7. a recovery export.

**Classification**  
Export compliance; completeness declaration; export classification.

---

## REM-12-072 — No false complete-export label

**Source**  
Section 26 states that a Provider must not label a partial archive as a complete Relay export.

**Requirement**  
A Provider **MUST NOT** label a partial archive as a complete Relay export.

**Classification**  
Export compliance; completeness accuracy; labelling prohibition.

---

## REM-12-073 — Export request without unreasonable friction

**Source**  
Section 27 states that the Controller must be able to request an export without unreasonable friction.

**Requirement**  
A Controller **MUST** be able to request a Relay export without unreasonable friction.

**Classification**  
Export compliance; Controller request; availability.

---

## REM-12-074 — Proportionate export controls

**Source**  
Section 27 lists proportionate controls a Provider may apply to export requests.

**Requirement**  
A Provider **MAY** apply proportionate export controls for:

1. fresh authentication;
2. private-data protection;
3. large-transfer preparation;
4. abuse prevention;
5. unpaid storage charges, where lawful; and
6. legal restrictions.

**Classification**  
Export compliance; request controls; proportionality; permission.

---

## REM-12-075 — No obstructive export delay or review

**Source**  
Section 27 states that the Provider must not use artificial delay or unnecessary manual review to obstruct departure.

**Requirement**  
A Provider **MUST NOT** use artificial delay or unnecessary manual review to obstruct departure.

**Classification**  
Export compliance; departure; obstruction prohibition.

---

## REM-12-076 — Periodic export or backup support

**Source**  
Section 28 states that a Provider should support periodic exports or backup synchronisation.

**Requirement**  
A Provider **SHOULD** support periodic exports or backup synchronisation.

**Classification**  
Export compliance; periodic export; backup synchronisation; recommendation.

---

## REM-12-077 — Provider Manifest export disclosure

**Source**  
Section 28 lists export capabilities and constraints the Provider Manifest must disclose.

**Requirement**  
A Provider Manifest **MUST** disclose:

1. whether on-demand export is supported;
2. rate limits;
3. the expected preparation method;
4. incremental-export support; and
5. recovery-export options.

**Classification**  
Export compliance; Provider Manifest; capability disclosure.

---

## REM-12-078 — Independently verifiable export data

**Source**  
Section 29 lists properties an independent tool must be able to verify from the export.

**Requirement**  
A Relay export **MUST** include enough data for an independent tool to verify:

1. Identity consistency;
2. Repository consistency;
3. Commit validity;
4. Record integrity;
5. Blob integrity;
6. export completeness; and
7. the declared Repository Head.

**Classification**  
Export compliance; independent verification; integrity data.

---

## REM-12-079 — Secure encryption support for sensitive exports

**Source**  
Section 30 states that exports containing restricted or private Records must support secure encryption.

**Requirement**  
A Relay export containing restricted or private Records **MUST** support secure encryption.

**Classification**  
Export compliance; restricted Records; private Records; encryption.

---

## REM-12-080 — Prohibited sensitive-export delivery mechanisms

**Source**  
Section 30 lists mechanisms through which the Provider must not produce sensitive exports.

**Requirement**  
A Provider **MUST NOT** produce a sensitive Relay export through:

1. a publicly accessible URL;
2. an unencrypted email attachment;
3. a permanent reusable link; or
4. a weak shared password.

**Classification**  
Export compliance; sensitive export; delivery security; prohibition.

---

## REM-12-081 — Source-independent export decryption

**Source**  
Section 30 states that the Controller must retain a usable way to decrypt the export independently of the source Provider.

**Requirement**  
A Controller **MUST** retain a usable way to decrypt a Relay export independently of the source Provider.

**Classification**  
Export compliance; Controller; decryption; Provider independence.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 26–30; Section 31 and later operational-migration requirements are excluded.
- No export transport, encryption algorithm, key format, rate limit, preparation interval or charging rule is selected.
- Export controls remain proportionate, and unpaid-storage controls remain expressly qualified by lawfulness.
- Periodic export or backup synchronisation retains source-level **SHOULD** strength.

## Numbering verification

- Previous endpoint: `REM-12-070`.
- Current range: `REM-12-071` through `REM-12-081`.
- Eleven identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All completeness classes, request controls, anti-obstruction rules, Provider Manifest disclosures, verification inputs and encryption controls remain represented.
- Permission to apply proportionate controls remains separate from the prohibition on obstructive departure.

## Normative-language verification

- Partial archives cannot be presented as complete exports.
- Controllers retain export-request access without unreasonable friction.
- Provider Manifest export disclosures remain mandatory.
- Sensitive exports require secure encryption and exclude every source-listed insecure delivery mechanism.
- Decryption remains usable independently of the source Provider.

## Non-normative verification

- No illustrative workflow, implementation mechanism or exhaustive security technology has been introduced.
- Completeness classes and security prohibitions remain closed source-derived lists for this extraction scope.

## Editorial verification

- Identity, Repository, Commit, Record, Blob, Provider Manifest, Controller and Repository Head terminology follows established capitalisation.
- “Where lawful,” “proportionate” and “without unreasonable friction” qualifications remain intact.
- No unsupported requirement about export pricing, timing, encryption strength or delivery implementation has been added.
