# REM-12 Part 25 — Provider Compliance Requirement Extraction Matrix (Sections 121–124)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements and accounts for open questions from Sections 121–124 of `design-notes/12-provider-compliance-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-12 sequence from `REM-12-229`.

---

## Extraction scope

Section 121 is an unresolved jurisdiction-disclosure question. Section 122 contains an unresolved source-code question and a current provisional assumption repeated and expanded in Section 123. Section 123 contains twenty-one provisional Relay v0.1 Provider decisions. Section 124 states the core Provider principle and points to the next model.

The repeated open-source decision is extracted once with traceability to Sections 122 and 123.

Requirement identifiers continue at `REM-12-230`.

---

## Open-question register

### Section 121 — Jurisdiction disclosure

**Unresolved question:** How detailed a Provider’s data-location and jurisdiction disclosure must be.

**Editorial treatment:** No disclosure granularity, location vocabulary or jurisdiction-detail threshold selected.

### Section 122 — Source-code requirements

**Unresolved question:** Whether Relay compliance should require open-source Provider software or whether open protocol behaviour and conformance are sufficient.

**Editorial treatment:** The general governance question remains open. The explicit current Relay v0.1 assumption—open source desirable but not mandatory, with open formats and interoperable behaviour mandatory—is extracted once at `REM-12-249`.

---

## REM-12-230 — Profile-based compliance

**Source**  
Section 123 provisionally assumes that compliance is profile-based.

**Requirement**  
**Provisional — Relay v0.1:** Provider compliance **MUST** be profile-based.

**Classification**  
Provider compliance; profile-based compliance; provisional decision.

---

## REM-12-231 — Full Relay Provider role coverage

**Source**  
Section 123 provisionally lists the roles operated by a Full Relay Provider.

**Requirement**  
**Provisional — Relay v0.1:** A Full Relay Provider **MUST** operate Identity, Repository, authorisation, Event, Blob, export and migration services.

**Classification**  
Provider compliance; Full Relay Provider role coverage; provisional decision.

---

## REM-12-232 — Signed Provider Manifest publication

**Source**  
Section 123 provisionally assumes that Providers publish signed Manifests.

**Requirement**  
**Provisional — Relay v0.1:** A Provider **MUST** publish a signed Provider Manifest.

**Classification**  
Provider compliance; signed Provider Manifest; provisional decision.

---

## REM-12-233 — Provider-independent Relay Identifiers

**Source**  
Section 123 provisionally assumes that Relay Identifiers remain Provider-independent.

**Requirement**  
**Provisional — Relay v0.1:** Relay Identifiers **MUST** remain Provider-independent.

**Classification**  
Provider compliance; Relay Identifier independence; provisional decision.

---

## REM-12-234 — Provider-independent Controller authority path

**Source**  
Section 123 provisionally assumes that Controllers retain a Provider-independent Identity authority path.

**Requirement**  
**Provisional — Relay v0.1:** A Controller **MUST** retain a Provider-independent Identity authority path.

**Classification**  
Provider compliance; Controller Identity authority; provisional decision.

---

## REM-12-235 — Unknown Schema and extension preservation

**Source**  
Section 123 provisionally assumes that Providers preserve unknown Schemas and extensions.

**Requirement**  
**Provisional — Relay v0.1:** A Provider **MUST** preserve unknown Schemas and extensions.

**Classification**  
Provider compliance; unknown Schema and extension preservation; provisional decision.

---

## REM-12-236 — Complete and independently verifiable standard export

**Source**  
Section 123 provisionally describes standard exports as complete, documented and independently verifiable.

**Requirement**  
**Provisional — Relay v0.1:** A standard export **MUST** be complete, documented and independently verifiable.

**Classification**  
Provider compliance; standard export integrity; provisional decision.

---

## REM-12-237 — Operational migration for Full Provider compliance

**Source**  
Section 123 provisionally requires operational migration for Full Provider compliance.

**Requirement**  
**Provisional — Relay v0.1:** Operational migration **MUST** be supported for Full Relay Provider compliance.

**Classification**  
Provider compliance; operational migration; provisional decision.

---

## REM-12-238 — Acceptable short cutover write freeze

**Source**  
Section 123 provisionally states that a short write freeze is acceptable during cutover.

**Requirement**  
**Provisional — Relay v0.1:** A short write freeze **MAY** be used during migration cutover.

**Classification**  
Provider compliance; cutover write freeze; provisional decision.

---

## REM-12-239 — Source canonical-write cessation after activation

**Source**  
Section 123 provisionally assumes that source Providers stop canonical writes after activation.

**Requirement**  
**Provisional — Relay v0.1:** A source Provider **MUST** stop canonical writes after destination activation.

**Classification**  
Provider compliance; source-write cessation; provisional decision.

---

## REM-12-240 — Third-party Application access requests

**Source**  
Section 123 provisionally assumes that third-party Applications may request access through documented interfaces.

**Requirement**  
**Provisional — Relay v0.1:** Third-party Applications **MAY** request access through documented interfaces.

**Classification**  
Provider compliance; third-party Application access; provisional decision.

---

## REM-12-241 — First-party Applications subject to Permission Model

**Source**  
Section 123 provisionally assumes that first-party Applications remain subject to the Permission Model.

**Requirement**  
**Provisional — Relay v0.1:** First-party Applications **MUST** remain subject to the Permission Model.

**Classification**  
Provider compliance; first-party Application; Permission Model; provisional decision.

---

## REM-12-242 — Prompt revocation enforcement

**Source**  
Section 123 provisionally assumes that revocation is enforced promptly.

**Requirement**  
**Provisional — Relay v0.1:** A Provider **MUST** enforce revocation promptly.

**Classification**  
Provider compliance; prompt revocation enforcement; provisional decision.

---

## REM-12-243 — Cursor-based incremental synchronisation

**Source**  
Section 123 provisionally requires cursor-based incremental synchronisation.

**Requirement**  
**Provisional — Relay v0.1:** A Provider **MUST** support cursor-based incremental synchronisation.

**Classification**  
Provider compliance; incremental synchronisation; provisional decision.

---

## REM-12-244 — Protected Event cessation after revocation

**Source**  
Section 123 provisionally assumes that private and restricted Event delivery stops after revocation.

**Requirement**  
**Provisional — Relay v0.1:** Delivery of private and restricted Events **MUST** stop after revocation.

**Classification**  
Provider compliance; protected Event delivery; provisional decision.

---

## REM-12-245 — Retention and residual-copy disclosure

**Source**  
Section 123 provisionally assumes that Providers disclose retention, residual copies and legal restrictions.

**Requirement**  
**Provisional — Relay v0.1:** A Provider **MUST** disclose retention, residual copies and legal restrictions.

**Classification**  
Provider compliance; retention and residual-copy disclosure; provisional decision.

---

## REM-12-246 — Suspension distinct from Identity termination

**Source**  
Section 123 provisionally assumes that Provider suspension remains distinct from Identity termination.

**Requirement**  
**Provisional — Relay v0.1:** Provider suspension **MUST** remain distinct from Identity termination.

**Classification**  
Provider compliance; suspension and Identity termination; provisional decision.

---

## REM-12-247 — Tested profile and level in conformance claims

**Source**  
Section 123 provisionally assumes that conformance claims identify the tested profile and level.

**Requirement**  
**Provisional — Relay v0.1:** A conformance claim **MUST** identify the tested profile and level.

**Classification**  
Provider compliance; conformance profile and level; provisional decision.

---

## REM-12-248 — Independent verification for higher compliance labels

**Source**  
Section 123 provisionally requires independent verification for higher compliance labels.

**Requirement**  
**Provisional — Relay v0.1:** A higher compliance label **MUST** require independent verification.

**Classification**  
Provider compliance; higher compliance label; independent verification; provisional decision.

---

## REM-12-249 — Open implementation optional; interoperability mandatory

**Source**  
Sections 122 and 123 provisionally state that open-source implementation is desirable but not mandatory, while open formats and interoperable behaviour are required.

**Requirement**  
**Provisional — Relay v0.1:** A Provider implementation **MAY** be closed source, but its formats **MUST** be open and its behaviour **MUST** be interoperable.

**Classification**  
Provider compliance; source code; open format; interoperability; provisional decision.

---

## REM-12-250 — Deferred certification and time-based thresholds

**Source**  
Section 123 provisionally assigns detailed certification and time-based service thresholds to the Conformance Testing Model.

**Requirement**  
**Provisional — Relay v0.1:** Detailed certification and time-based service thresholds **MUST** be defined in the Conformance Testing Model.

**Classification**  
Provider compliance; certification; service threshold; Conformance Testing Model; provisional decision.

---

## REM-12-251 — No technical Provider indispensability

**Source**  
Section 124 states the core Provider principle: a Provider may charge for operating, securing and supporting a Relay and enforce lawful hosting rules, but cannot make itself technically indispensable to the Identity it serves.

**Requirement**  
A Provider **MAY** charge for operating, securing and supporting a Relay and **MAY** enforce lawful hosting rules, but **MUST NOT** make itself technically indispensable to the Identity it serves.

**Classification**  
Provider compliance; lawful hosting; Provider service; Identity independence; core principle.

---

# Editorial QA record

## Scope verification

- Source content covers the final Sections 121–124.
- The jurisdiction-disclosure and general source-code governance questions remain unresolved.
- All twenty-one provisional Section 123 decisions are extracted individually.
- The Section 122/123 open-source decision is consolidated once rather than duplicated.
- The Section 124 core Provider principle is preserved without importing obligations from the next model.

## Numbering verification

- Previous endpoint: `REM-12-229`.
- Current range: `REM-12-230` through `REM-12-251`.
- Twenty-two identifiers are continuous, unique and source ordered.

## Traceability verification

- Every requirement entry contains **Source**, **Requirement** and **Classification**.
- Every Section 123 bullet maps to exactly one requirement identifier.
- Open questions have explicit editorial treatments.
- The core Provider principle maps to one requirement preserving its permissions and prohibition.

## Normative-language verification

- Every Section 123 decision retains an explicit **Provisional — Relay v0.1:** marker.
- Profile, role, Manifest, Identifier, authority, preservation, export, migration, Application, revocation, Event, retention, suspension and conformance decisions retain their source strength.
- Open-source implementation remains optional; open formats and interoperable behaviour remain mandatory.
- Lawful Provider operation and charging permissions do not weaken the prohibition on technical indispensability.

## Non-normative verification

- No implementation, certification body, threshold, jurisdiction vocabulary or interface design has been introduced.
- The pointer to the Relay Application Compliance Model is not converted into a Provider requirement.

## Open-question verification

- Jurisdiction-disclosure detail remains unresolved.
- The long-term open-source requirement remains unresolved beyond the explicit provisional v0.1 position.
- Detailed certification and time-based thresholds remain assigned to the Conformance Testing Model rather than selected here.

## Editorial verification

- Relay v0.1, Full Relay Provider, Provider Manifest, Relay Identifier, Controller, Identity, Schema, Application, Permission Model, Event and Conformance Testing Model terminology follows established capitalisation.
- “Provisionally,” “short,” “promptly,” “higher compliance labels,” “lawful,” and profile qualifications remain intact.
- No founder decision or unsupported threshold has been inferred.
