# REM-13 Part 20 — Application and Client Compliance Requirement Extraction Matrix (Sections 96–100)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 96–100 of `design-notes/13-application-and-client-compliance-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-13 sequence from `REM-13-230`.

---

## Extraction scope

This part covers minimum Application compliance, Application conformance-test scope, Canonical Record Rule evidence, round-trip testing and Application replacement testing.

Requirement identifiers continue at `REM-13-231`.

---

## REM-13-231 — Minimum Relay-compatible Application compliance

**Source**  
Section 96 lists minimum obligations for a Relay-compatible Application.

**Requirement**  
A Relay-compatible Application **MUST**:

1. publish a valid Application Manifest;
2. request explicit limited Permissions;
3. use stable Relay identifiers;
4. distinguish local from canonical state;
5. preserve unknown valid extensions;
6. handle revocation;
7. avoid hidden canonical substitutes;
8. disclose non-portable features;
9. follow migration and resolution updates;
10. process Events safely;
11. preserve provenance;
12. protect credentials; and
13. accurately state its support level.

**Classification**  
Minimum compliance; Manifest; Permission; identifier; canonicality; extension; revocation; portability; migration; Event; provenance; credential; support level.

---

## REM-13-232 — Application conformance-test scope

**Source**  
Section 97 lists behaviours the conformance suite may test.

**Requirement**  
The conformance suite **MAY** test:

1. partial Permission Grant behaviour;
2. revoked-Grant enforcement;
3. Record URI preservation;
4. unknown-field round trip;
5. unsupported-Schema preservation;
6. stale-update conflict handling;
7. local-versus-canonical status;
8. duplicate Event handling;
9. Event-gap recovery;
10. Provider-migration reconnection;
11. AI-purpose separation;
12. background-authority enforcement;
13. Application replacement; and
14. shutdown continuity.

**Classification**  
Conformance test; Permission; Record URI; unknown field; Schema; conflict; canonicality; Event; migration; AI; background authority; replacement; shutdown; permission.

---

## REM-13-233 — Canonical Record Rule demonstration

**Source**  
Section 98 lists matters a test Application may be required to demonstrate.

**Requirement**  
A test Application **MAY** be required to demonstrate that:

1. material user-created state is written to canonical Relay Records;
2. portable extension Records are documented;
3. derived state can be rebuilt;
4. local-only state is classified; and
5. non-portable state is disclosed.

**Classification**  
Canonical Record Rule; conformance test; user-created state; extension; derived state; local state; non-portable state.

---

## REM-13-234 — Internal-feature and exported-representation comparison

**Source**  
Section 98 permits comparison of internal user-facing features with the exported Relay representation.

**Requirement**  
A Canonical Record Rule test **MAY** compare the Application's internal user-facing features with the exported Relay representation.

**Classification**  
Canonical Record Rule; conformance test; internal feature; exported representation; permission.

---

## REM-13-235 — Editing-Application round-trip test

**Source**  
Section 99 lists actions a compliant Editing Application should perform in a round-trip test.

**Requirement**  
A compliant Editing Application **SHOULD**:

1. read a Record containing known and unknown extensions;
2. edit a supported field;
3. submit the update;
4. preserve unsupported valid data;
5. retain the Record URI;
6. retain provenance; and
7. produce a valid canonical update.

**Classification**  
Round-trip test; Editing Application; extension; Record update; preservation; Record URI; provenance; canonicality.

---

## REM-13-236 — Replacement-test actors and sequence are non-normative

**Source**  
Section 100 describes an Application A and Application B replacement-test sequence.

**Requirement**  
**Non-normative Test Fixture:** one Application may create and edit supported canonical Records, after which another Application independently connects, reads and edits supported fields, preserves unknown extensions and continues supported Relationships.

**Classification**  
Non-normative; replacement test; Application actor; canonical Record; extension; Relationship.

---

## REM-13-237 — Replaced Application not required for continuation

**Source**  
Section 100 requires the replacement Application to continue without requiring the original Application.

**Requirement**  
The original Application **MUST NOT** be required for a replacement Application to continue supported canonical Record and Relationship activity.

**Classification**  
Replacement test; Application independence; canonical Record; Relationship; prohibition.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 96–100; Section 101 and later Application invariants are excluded.
- Application A and Application B remain non-normative test actors.
- No conformance suite implementation, test harness, scoring rule, export format or support-profile threshold is selected.

## Numbering verification

- Previous endpoint: `REM-13-230`.
- Current range: `REM-13-231` through `REM-13-237`.
- Seven identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All thirteen minimum obligations, fourteen test areas, five Canonical Record Rule demonstrations, seven round-trip actions and five replacement-test behaviours remain represented.
- Test permissions remain separate from the minimum compliance obligations.

## Normative-language verification

- Minimum compliance remains mandatory.
- Test scope and comparison remain permitted rather than universally required.
- Canonical Record Rule demonstration retains “may be required” strength.
- Round-trip testing retains SHOULD strength.
- Replacement continuation cannot depend on the original Application.

## Non-normative verification

- Application A, Application B and their sequence create no literal actor or required product arrangement.

## Editorial verification

- Unknown extensions and unsupported valid data remain preserved.
- Support-level accuracy remains part of minimum compliance.
- Replacement independence applies to supported canonical Record and Relationship activity.
