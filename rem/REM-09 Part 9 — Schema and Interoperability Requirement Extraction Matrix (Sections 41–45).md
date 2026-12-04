# REM-09 Part 9 — Schema and Interoperability Requirement Extraction Matrix (Sections 41–45)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 41–45 of `design-notes/09-schema-and-interoperability-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-09 sequence from `REM-09-157`.

---

## Extraction scope

This part covers Sections 41–45: Schema withdrawal, security advisories, Schema governance, minimal core and the core profile Schema.

Requirement identifiers continue at `REM-09-158`.

---

## REM-09-158 — Schema withdrawal permitted

**Source**  
Section 41 states that a Schema may need to be withdrawn for severe reasons.

**Requirement**  
A Schema Publisher MAY withdraw a Schema for a severe reason.

**Classification**  
Schema withdrawal; Publisher permission; severe condition.

---

## REM-09-159 — Withdrawal reasons are non-normative examples

**Source**  
Section 41 lists a security flaw, dangerous executable behaviour, legal prohibition and namespace compromise as examples.

**Requirement**  
**Non-normative Examples:** severe Schema-withdrawal reasons may include a security flaw, dangerous executable behaviour, legal prohibition or namespace compromise.

**Classification**  
Non-normative; illustrative withdrawal reasons; Schema security.

---

## REM-09-160 — Withdrawal preserves historical integrity

**Source**  
Section 41: “Withdrawal should still preserve historical integrity.”

**Requirement**  
Schema withdrawal SHOULD preserve historical integrity.

**Classification**  
Schema withdrawal; historical integrity; recommendation.

---

## REM-09-161 — Restricted handling of withdrawn-Schema Records

**Source**  
Section 41 states that Applications may refuse to render or create affected Records while retaining them for export or forensic review where lawful.

**Requirement**  
For a withdrawn Schema, Applications MAY refuse to render or create affected Records while retaining existing Records for export or forensic review where lawful.

**Classification**  
Withdrawn Schema; Application restriction; lawful retention qualification.

---

## REM-09-162 — Schema security advisory permitted

**Source**  
Section 42 states that a Registry or Publisher may issue an advisory containing eight named information categories.

**Requirement**  
A Schema Registry or Schema Publisher MAY issue a security advisory containing the affected Schema, affected versions, risk description, recommended handling, replacement Schema, mitigation, publication time and signature.

**Classification**  
Schema advisory; Registry or Publisher; permitted content.

---

## REM-09-163 — Advisory-based unsafe-behaviour restriction

**Source**  
Section 42 states that Providers and Applications may use advisories to restrict unsafe behaviour.

**Requirement**  
Providers and Applications MAY use Schema security advisories to restrict unsafe behaviour.

**Classification**  
Security advisory; unsafe behaviour; Provider and Application permission.

---

## REM-09-164 — Core Schema governance process

**Source**  
Section 43: “Core Relay schemas require a governance process.”

**Requirement**  
Core Relay Schemas MUST have a governance process.

**Classification**  
Core Schema; governance; mandatory process.

---

## REM-09-165 — Core Schema governance controls

**Source**  
Section 43 states that the governance process should define eight named controls.

**Requirement**  
The core Schema governance process SHOULD define:

1. who may propose changes;
2. the review period;
3. compatibility requirements;
4. security review;
5. public discussion;
6. approval threshold;
7. release procedure; and
8. deprecation process.

**Classification**  
Schema governance; process controls; recommendation.

---

## REM-09-166 — Transparent core Schema governance

**Source**  
Section 43: “Core schema governance should be transparent.”

**Requirement**  
Core Schema governance SHOULD be transparent.

**Classification**  
Governance transparency; core Schema; recommendation.

---

## REM-09-167 — Governance independent of one commercial client

**Source**  
Section 43 states that core Schema governance should be separate from any one commercial client.

**Requirement**  
Core Schema governance SHOULD remain separate from any one commercial client.

**Classification**  
Governance independence; commercial client; recommendation.

---

## REM-09-168 — Deliberately small core Schema set

**Source**  
Section 44: “Relay should keep the core schema set deliberately small.”

**Requirement**  
Relay SHOULD keep the core Schema set deliberately small.

**Classification**  
Minimal core; Schema set; recommendation.

---

## REM-09-169 — Core-Schema inclusion conditions

**Source**  
Section 44 states that a Schema belongs in the core only where four conditions hold.

**Requirement**  
A Schema MUST NOT be included in the Relay core unless:

1. several unrelated Applications need shared meaning;
2. portability materially depends on standardisation;
3. the concept is stable enough to define; and
4. failure to standardise would create ecosystem fragmentation.

**Classification**  
Core inclusion; minimal core; necessary conditions.

---

## REM-09-170 — Specialised Records remain externally namespaced

**Source**  
Section 44: “Specialised records should remain in external namespaces.”

**Requirement**  
Specialised Record Schemas SHOULD remain in external Schema Namespaces.

**Classification**  
Specialised Schema; external namespace; recommendation.

---

## REM-09-171 — Core profile fields are non-normative examples

**Source**  
Section 45 states that a core profile Schema may define display name, description, avatar, preferred Handle, links and languages.

**Requirement**  
**Non-normative Examples:** a core profile Schema may define display name, description, avatar, preferred Handle, links or languages.

**Classification**  
Non-normative; illustrative profile fields; core profile Schema.

---

## REM-09-172 — Avoid mandatory sensitive profile fields

**Source**  
Section 45 states that a core profile Schema should avoid requiring legal name, date of birth, gender, address, employer or government identifier.

**Requirement**  
A core profile Schema SHOULD avoid requiring legal name, date of birth, gender, address, employer or government identifier.

**Classification**  
Profile minimisation; sensitive field; recommendation.

---

## REM-09-173 — Additional profile Records permitted where necessary

**Source**  
Section 45 states that Applications may request or define additional profile Records where necessary.

**Requirement**  
Applications MAY request or define additional profile Records where necessary.

**Classification**  
Application profile; additional Record; necessity-qualified permission.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 41–45; Section 46 and later post-Schema requirements are excluded.
- Withdrawal reasons and profile fields remain non-normative examples.

## Numbering verification

- Previous endpoint: `REM-09-157`.
- Current range: `REM-09-158` through `REM-09-173`.
- Sixteen identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All eight governance controls and all four core-inclusion conditions remain represented.
- “Where lawful” and “where necessary” remain explicit qualifications.

## Normative-language verification

- Withdrawal and advisories remain permissions.
- Historical integrity retains recommendation strength.
- Core Schemas require governance.
- Core inclusion is prohibited unless all source conditions hold.
- Sensitive profile fields remain recommended against rather than absolutely prohibited.

## Non-normative verification

- No exhaustive withdrawal-reason taxonomy, advisory schema or profile-field vocabulary is standardised.

## Editorial verification

- Schema withdrawal does not erase historical integrity.
- Core governance remains transparent and commercially independent.
- Specialised Records remain outside the deliberately small core.
