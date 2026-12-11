# EA-05-12 — Provider Compliance Requirements Catalogue

## Part 19 — Conformance Reporting, Audit and Ownership Language

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Provider Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part consolidates conformance reporting, audit and ownership language from the verified Provider Compliance extraction.

The authoritative design source remains `design-notes/12-provider-compliance-model.md`.

---

# 2. Scope

This part covers Sections 91–95 and `REM-12-196–203`. The next source section is deferred.

---

# 3. Requirements

---

## REL-PRV-192

### Title

Conformance-report identification

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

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

### Rationale

This requirement preserves continuous, evidence-based and profile-accurate compliance without exposing sensitive customer data.

### Source

- REM-12-196
- `design-notes/12-provider-compliance-model.md`, Sections 91–95

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-193

### Title

No permanent-compliance inference from one test

**Level:** Conformance

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** treat passage of one test as a guarantee of permanent Relay compliance.

### Rationale

This requirement preserves continuous, evidence-based and profile-accurate compliance without exposing sensitive customer data.

### Source

- REM-12-197
- `design-notes/12-provider-compliance-model.md`, Sections 91–95

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-194

### Title

Material-change retesting

**Level:** Conformance

**Normative Keyword:** **MAY**

### Statement

A material Provider change **MAY** require conformance retesting.

### Rationale

This requirement preserves continuous, evidence-based and profile-accurate compliance without exposing sensitive customer data.

### Source

- REM-12-198
- `design-notes/12-provider-compliance-model.md`, Sections 91–95

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-195

### Title

Independent-audit support

**Level:** Conformance

**Normative Keyword:** **MAY**

### Statement

A Provider **MAY** support independent audit through:

1. signed Provider Manifests;
2. Migration Receipts;
3. verification receipts;
4. export samples;
5. conformance logs;
6. security reports;
7. incident history; and
8. availability history.

### Rationale

This requirement preserves continuous, evidence-based and profile-accurate compliance without exposing sensitive customer data.

### Source

- REM-12-199
- `design-notes/12-provider-compliance-model.md`, Sections 91–95

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-196

### Title

No customer-data exposure merely for audit

**Level:** Conformance

**Normative Keyword:** **MUST NOT**

### Statement

Sensitive customer data **MUST NOT** be exposed merely for audit.

### Rationale

This requirement preserves continuous, evidence-based and profile-accurate compliance without exposing sensitive customer data.

### Source

- REM-12-200
- `design-notes/12-provider-compliance-model.md`, Sections 91–95

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-197

### Title

No full-compliance claim for selected features

**Level:** Conformance

**Normative Keyword:** **MUST NOT**

### Statement

An operator **MUST NOT** claim full Relay compliance when it supports only selected features.

### Rationale

This requirement preserves continuous, evidence-based and profile-accurate compliance without exposing sensitive customer data.

### Source

- REM-12-201
- `design-notes/12-provider-compliance-model.md`, Sections 91–95

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-198

### Title

Profile and level in compliance claims

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A Relay compliance claim **MUST** identify the relevant profile and level.

### Rationale

This requirement preserves continuous, evidence-based and profile-accurate compliance without exposing sensitive customer data.

### Source

- REM-12-202
- `design-notes/12-provider-compliance-model.md`, Sections 91–95

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-199

### Title

Accurate Relay-ownership interface language

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

A Provider interface **SHOULD** accurately explain that:

1. the Provider hosts the Relay;
2. the Controller retains the Relay Identity;
3. Applications receive limited access;
4. migration is available;
5. Provider-issued handles may not be permanent; and
6. public visibility does not equal unlimited usage permission.

### Rationale

This requirement preserves continuous, evidence-based and profile-accurate compliance without exposing sensitive customer data.

### Source

- REM-12-203
- `design-notes/12-provider-compliance-model.md`, Sections 91–95

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

# 4. Non-Normative Material Accounting

Repository-engine replacement, migration-flow changes, authorisation redesign, key-management changes, new private-data processing, Manifest-role expansion and major protocol upgrades remain non-normative examples of material changes. Example claim strings remain illustrative.

No illustrative actor, Identifier, implementation, operation name or test fixture becomes normative.

---

# 5. Consolidation and Traceability Record

Every identifier in `REM-12-196–203` appears in a Source field. Source qualifications and complete lists remain represented without unsupported promotion.

---

# 6. Editorial QA

- Coverage: Sections 91–95; `REM-12-196–203`.
- Numbering: `REL-PRV-192–199`.
- Normative entries: 8.
- Normative keyword strength remains source-faithful.
- Non-normative scenarios and examples remain outside catalogue numbering.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 19 consolidates its source block without importing later sections or resolving open questions.

This part is ready for founder review and later canonical assembly.
