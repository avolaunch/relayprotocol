# EA-05-12 — Provider Compliance Requirements Catalogue

## Part 25 — Provisional v0.1 Decisions and Core Provider Principle

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Provider Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part records the final provisional Relay v0.1 Provider decisions and the core rule against technical Provider indispensability while preserving the remaining jurisdiction and source-code questions.

The authoritative design source remains `design-notes/12-provider-compliance-model.md`.

---

# 2. Scope

This part covers Sections 121–124 and `REM-12-230–251`.

---

# 3. Requirements

---

## REL-PRV-226

### Title

Profile-based compliance

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** Provider compliance **MUST** be profile-based.

### Rationale

This requirement preserves the explicit provisional Relay v0.1 Provider position or the core principle that Provider usefulness must not create technical indispensability.

### Source

- REM-12-230
- `design-notes/12-provider-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-227

### Title

Full Relay Provider role coverage

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** A Full Relay Provider **MUST** operate Identity, Repository, authorisation, Event, Blob, export and migration services.

### Rationale

This requirement preserves the explicit provisional Relay v0.1 Provider position or the core principle that Provider usefulness must not create technical indispensability.

### Source

- REM-12-231
- `design-notes/12-provider-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-228

### Title

Signed Provider Manifest publication

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** A Provider **MUST** publish a signed Provider Manifest.

### Rationale

This requirement preserves the explicit provisional Relay v0.1 Provider position or the core principle that Provider usefulness must not create technical indispensability.

### Source

- REM-12-232
- `design-notes/12-provider-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-229

### Title

Provider-independent Relay Identifiers

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** Relay Identifiers **MUST** remain Provider-independent.

### Rationale

This requirement preserves the explicit provisional Relay v0.1 Provider position or the core principle that Provider usefulness must not create technical indispensability.

### Source

- REM-12-233
- `design-notes/12-provider-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-230

### Title

Provider-independent Controller authority path

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** A Controller **MUST** retain a Provider-independent Identity authority path.

### Rationale

This requirement preserves the explicit provisional Relay v0.1 Provider position or the core principle that Provider usefulness must not create technical indispensability.

### Source

- REM-12-234
- `design-notes/12-provider-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-231

### Title

Unknown Schema and extension preservation

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** A Provider **MUST** preserve unknown Schemas and extensions.

### Rationale

This requirement preserves the explicit provisional Relay v0.1 Provider position or the core principle that Provider usefulness must not create technical indispensability.

### Source

- REM-12-235
- `design-notes/12-provider-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-232

### Title

Complete and independently verifiable standard export

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** A standard export **MUST** be complete, documented and independently verifiable.

### Rationale

This requirement preserves the explicit provisional Relay v0.1 Provider position or the core principle that Provider usefulness must not create technical indispensability.

### Source

- REM-12-236
- `design-notes/12-provider-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-233

### Title

Operational migration for Full Provider compliance

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** Operational migration **MUST** be supported for Full Relay Provider compliance.

### Rationale

This requirement preserves the explicit provisional Relay v0.1 Provider position or the core principle that Provider usefulness must not create technical indispensability.

### Source

- REM-12-237
- `design-notes/12-provider-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-234

### Title

Acceptable short cutover write freeze

**Level:** Conformance

**Normative Keyword:** **MAY**

### Statement

**Provisional — Relay v0.1:** A short write freeze **MAY** be used during migration cutover.

### Rationale

This requirement preserves the explicit provisional Relay v0.1 Provider position or the core principle that Provider usefulness must not create technical indispensability.

### Source

- REM-12-238
- `design-notes/12-provider-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-235

### Title

Source canonical-write cessation after activation

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** A source Provider **MUST** stop canonical writes after destination activation.

### Rationale

This requirement preserves the explicit provisional Relay v0.1 Provider position or the core principle that Provider usefulness must not create technical indispensability.

### Source

- REM-12-239
- `design-notes/12-provider-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-236

### Title

Third-party Application access requests

**Level:** Conformance

**Normative Keyword:** **MAY**

### Statement

**Provisional — Relay v0.1:** Third-party Applications **MAY** request access through documented interfaces.

### Rationale

This requirement preserves the explicit provisional Relay v0.1 Provider position or the core principle that Provider usefulness must not create technical indispensability.

### Source

- REM-12-240
- `design-notes/12-provider-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-237

### Title

First-party Applications subject to Permission Model

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** First-party Applications **MUST** remain subject to the Permission Model.

### Rationale

This requirement preserves the explicit provisional Relay v0.1 Provider position or the core principle that Provider usefulness must not create technical indispensability.

### Source

- REM-12-241
- `design-notes/12-provider-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-238

### Title

Prompt revocation enforcement

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** A Provider **MUST** enforce revocation promptly.

### Rationale

This requirement preserves the explicit provisional Relay v0.1 Provider position or the core principle that Provider usefulness must not create technical indispensability.

### Source

- REM-12-242
- `design-notes/12-provider-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-239

### Title

Cursor-based incremental synchronisation

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** A Provider **MUST** support cursor-based incremental synchronisation.

### Rationale

This requirement preserves the explicit provisional Relay v0.1 Provider position or the core principle that Provider usefulness must not create technical indispensability.

### Source

- REM-12-243
- `design-notes/12-provider-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-240

### Title

Protected Event cessation after revocation

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** Delivery of private and restricted Events **MUST** stop after revocation.

### Rationale

This requirement preserves the explicit provisional Relay v0.1 Provider position or the core principle that Provider usefulness must not create technical indispensability.

### Source

- REM-12-244
- `design-notes/12-provider-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-241

### Title

Retention and residual-copy disclosure

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** A Provider **MUST** disclose retention, residual copies and legal restrictions.

### Rationale

This requirement preserves the explicit provisional Relay v0.1 Provider position or the core principle that Provider usefulness must not create technical indispensability.

### Source

- REM-12-245
- `design-notes/12-provider-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-242

### Title

Suspension distinct from Identity termination

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** Provider suspension **MUST** remain distinct from Identity termination.

### Rationale

This requirement preserves the explicit provisional Relay v0.1 Provider position or the core principle that Provider usefulness must not create technical indispensability.

### Source

- REM-12-246
- `design-notes/12-provider-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-243

### Title

Tested profile and level in conformance claims

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** A conformance claim **MUST** identify the tested profile and level.

### Rationale

This requirement preserves the explicit provisional Relay v0.1 Provider position or the core principle that Provider usefulness must not create technical indispensability.

### Source

- REM-12-247
- `design-notes/12-provider-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-244

### Title

Independent verification for higher compliance labels

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** A higher compliance label **MUST** require independent verification.

### Rationale

This requirement preserves the explicit provisional Relay v0.1 Provider position or the core principle that Provider usefulness must not create technical indispensability.

### Source

- REM-12-248
- `design-notes/12-provider-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-245

### Title

Open implementation optional; interoperability mandatory

**Level:** Conformance

**Normative Keyword:** **MUST / MAY**

### Statement

**Provisional — Relay v0.1:** A Provider implementation **MAY** be closed source, but its formats **MUST** be open and its behaviour **MUST** be interoperable.

### Rationale

This requirement preserves the explicit provisional Relay v0.1 Provider position or the core principle that Provider usefulness must not create technical indispensability.

### Source

- REM-12-249
- `design-notes/12-provider-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-246

### Title

Deferred certification and time-based thresholds

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** Detailed certification and time-based service thresholds **MUST** be defined in the Conformance Testing Model.

### Rationale

This requirement preserves the explicit provisional Relay v0.1 Provider position or the core principle that Provider usefulness must not create technical indispensability.

### Source

- REM-12-250
- `design-notes/12-provider-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-247

### Title

No technical Provider indispensability

**Level:** Constitutional

**Normative Keyword:** **MUST NOT / MAY**

### Statement

A Provider **MAY** charge for operating, securing and supporting a Relay and **MAY** enforce lawful hosting rules, but **MUST NOT** make itself technically indispensable to the Identity it serves.

### Rationale

This requirement preserves the explicit provisional Relay v0.1 Provider position or the core principle that Provider usefulness must not create technical indispensability.

### Source

- REM-12-251
- `design-notes/12-provider-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

# 4. Open-Question and Provisional Material Accounting

- Section 121’s required jurisdiction-disclosure detail remains unresolved.
- Section 122’s long-term open-source governance question remains unresolved.
- The current Relay v0.1 open-source position is consolidated once at `REL-PRV-245`, sourced from `REM-12-249`.
- `REL-PRV-226–246` retain explicit **Provisional — Relay v0.1:** markers.
- Detailed certification and time-based service thresholds remain assigned to the Conformance Testing Model.

No disclosure granularity, certifier, threshold, jurisdiction vocabulary or long-term source-code rule is selected.

---

# 5. Consolidation and Traceability Record

Every identifier in `REM-12-230–251` appears in a Source field. Every Section 123 provisional decision remains individually represented, and the Section 124 core Provider principle retains both its operating permissions and prohibition on technical indispensability.

---

# 6. Editorial QA

- Coverage: Sections 121–124; `REM-12-230–251`.
- Numbering: `REL-PRV-226–247`.
- Normative entries: 22; explicitly provisional entries: 21.
- Jurisdiction and long-term source-code questions remain unresolved.
- The repeated Sections 122–123 open-source position is represented once.
- Open-source implementation remains optional while open formats and interoperable behaviour remain mandatory.
- Lawful charging and hosting permissions do not weaken Identity independence.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 25 completes the draft catalogue while retaining all provisional markers and unresolved governance boundaries.

This part is ready for founder review and later canonical assembly.
