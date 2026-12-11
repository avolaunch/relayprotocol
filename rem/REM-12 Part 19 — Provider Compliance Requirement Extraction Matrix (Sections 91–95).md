# REM-12 Part 19 — Provider Compliance Requirement Extraction Matrix (Sections 91–95)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 91–95 of `design-notes/12-provider-compliance-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-12 sequence from `REM-12-195`.

---

## Extraction scope

This part covers conformance-report content, continuous compliance, audit evidence, false compliance claims and clear Relay-ownership language.

Requirement identifiers continue at `REM-12-196`.

---

## REM-12-196 — Conformance-report identification

**Source**  
Section 91 lists information a conformance report should identify.

**Requirement**  
A conformance report **SHOULD** identify:

1. the Provider;
2. the Provider Manifest version;
3. the tested Relay version;
4. tested profiles;
5. the test-suite version;
6. pass and failure results;
7. the test date;
8. the tester;
9. known limitations; and
10. certification status.

**Classification**  
Conformance compliance; conformance report; identification; recommendation.

---

## REM-12-197 — No permanent-compliance inference from one test

**Source**  
Section 92 states that passing one test does not guarantee permanent compliance.

**Requirement**  
A Provider **MUST NOT** treat passage of one test as a guarantee of permanent Relay compliance.

**Classification**  
Conformance compliance; test result; continuous compliance; inference prohibition.

---

## REM-12-198 — Material-change retesting

**Source**  
Section 92 states that material changes may require retesting and gives examples.

**Requirement**  
A material Provider change **MAY** require conformance retesting.

**Classification**  
Conformance compliance; material change; retesting; permission.

---

## REM-12-199 — Independent-audit support

**Source**  
Section 93 lists evidence through which a Provider may support independent audit.

**Requirement**  
A Provider **MAY** support independent audit through:

1. signed Provider Manifests;
2. Migration Receipts;
3. verification receipts;
4. export samples;
5. conformance logs;
6. security reports;
7. incident history; and
8. availability history.

**Classification**  
Conformance compliance; independent audit; audit evidence; permission.

---

## REM-12-200 — No customer-data exposure merely for audit

**Source**  
Section 93 states that sensitive customer data must not be exposed merely for audit.

**Requirement**  
Sensitive customer data **MUST NOT** be exposed merely for audit.

**Classification**  
Conformance compliance; audit; sensitive customer data; exposure prohibition.

---

## REM-12-201 — No full-compliance claim for selected features

**Source**  
Section 94 states that an operator must not claim full Relay compliance when it supports only selected features.

**Requirement**  
An operator **MUST NOT** claim full Relay compliance when it supports only selected features.

**Classification**  
Conformance compliance; compliance claim; selected feature; prohibition.

---

## REM-12-202 — Profile and level in compliance claims

**Source**  
Section 94 states that compliance claims must identify the relevant profile and level.

**Requirement**  
A Relay compliance claim **MUST** identify the relevant profile and level.

**Classification**  
Conformance compliance; compliance claim; profile; level.

---

## REM-12-203 — Accurate Relay-ownership interface language

**Source**  
Section 95 lists ownership and access facts the Provider interface should explain accurately.

**Requirement**  
A Provider interface **SHOULD** accurately explain that:

1. the Provider hosts the Relay;
2. the Controller retains the Relay Identity;
3. Applications receive limited access;
4. migration is available;
5. Provider-issued handles may not be permanent; and
6. public visibility does not equal unlimited usage permission.

**Classification**  
User-experience compliance; ownership language; Provider interface; recommendation.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 91–95; Section 96 and later connected-service dashboard requirements are excluded.
- No report format, retesting trigger algorithm, audit procedure, certification authority or interface wording is selected.
- Conformance-report content and interface language retain source-level **SHOULD** strength.
- Material-change retesting remains conditional, and audit-data protection remains mandatory.

## Numbering verification

- Previous endpoint: `REM-12-195`.
- Current range: `REM-12-196` through `REM-12-203`.
- Eight identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All report, continuous-compliance, audit, claim-accuracy and ownership-language controls remain represented.
- Audit-support permission remains separate from mandatory sensitive-data protection.

## Normative-language verification

- One passed test cannot be treated as a permanent compliance guarantee.
- Material Provider changes may require retesting without creating an automatic trigger not present in source.
- Full-compliance claims cannot rest on selected feature support and must identify profile and level.
- Ownership language preserves Controller Identity and limited Application access.
- Public visibility remains distinct from unlimited usage permission.

## Non-normative verification

- Repository-engine replacement, migration-flow changes, authorisation redesign, key-management changes, new private-data processing, Manifest-role expansion and major protocol upgrade remain non-normative examples of material changes.
- “Supports Relay Record import” and “Relay-compatible Provider” remain illustrative claim language rather than prescribed labels.

## Editorial verification

- Provider, Provider Manifest, Relay, Migration Receipt, Controller, Relay Identity, Application and Record terminology follows established capitalisation.
- “Material,” “may require,” “relevant profile and level,” and limited-access qualifications remain intact.
- No unsupported certification, retesting or interface-copy requirement has been added.
