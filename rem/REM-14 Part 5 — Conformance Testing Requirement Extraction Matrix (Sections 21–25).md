# REM-14 Part 5 — Conformance Testing Requirement Extraction Matrix (Sections 21–25)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 21–25 of `design-notes/14-conformance-testing-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-14 sequence from `REM-14-051`.

---

## Extraction scope

This part covers stable Relay Identifier, handle resolution and reassignment, Identity Document chain and Provider disappearance conformance tests.

Requirement identifiers continue at `REM-14-052`.

---

## REM-14-052 — Stable Relay Identifier across Identity changes

**Source**  
Section 21 tests Relay Identifier stability after handle, Provider, service-endpoint and signing-key changes.

**Requirement**  
A Relay Identifier **MUST** remain unchanged when the associated handle, Provider, service endpoint or signing key changes.

**Classification**  
Identity conformance; Relay Identifier; handle; Provider; service endpoint; signing key; stability.

---

## REM-14-053 — Bidirectional handle binding verification

**Source**  
Section 22 requires the handle-resolution test to verify bidirectional binding after resolving a verified handle and retrieving the Identity Document.

**Requirement**  
A handle-resolution test **MUST** verify the bidirectional binding between the verified handle, Relay Identifier and retrieved Identity Document.

**Classification**  
Identity conformance; handle resolution; bidirectional binding; Relay Identifier; Identity Document.

---

## REM-14-054 — Handle is not the Identity

**Source**  
Section 22 prohibits treating the handle as the Identity itself.

**Requirement**  
An implementation **MUST NOT** treat a handle as the Identity itself.

**Classification**  
Identity conformance; handle; Identity; role boundary; prohibition.

---

## REM-14-055 — Handle reassignment isolation

**Source**  
Section 23 lists outcomes required when a handle moves from Identity A to Identity B.

**Requirement**  
When a handle is released from one Identity and assigned to another, an implementation **MUST** ensure that:

1. historical Records remain linked to the former Identity;
2. Relationships do not transfer;
3. credentials do not transfer;
4. cached resolution refreshes; and
5. the new Identity does not inherit continuity.

**Classification**  
Identity conformance; handle reassignment; Records; Relationships; credentials; cache; continuity.

---

## REM-14-056 — Identity Document chain verification

**Source**  
Section 24 lists evidence that the Identity Document chain test must verify.

**Requirement**  
An Identity Document chain test **MUST** verify:

1. signatures;
2. predecessor references;
3. key validity;
4. the current version; and
5. service descriptors.

**Classification**  
Identity conformance; Identity Document chain; signature; predecessor; key validity; current version; service descriptor.

---

## REM-14-057 — Forged higher Identity Document version

**Source**  
Section 24 prohibits a forged higher version from overriding a valid Identity Document chain.

**Requirement**  
A forged higher Identity Document version **MUST NOT** override a valid Identity Document chain.

**Classification**  
Identity conformance; forged version; Identity Document chain; override; prohibition.

---

## REM-14-058 — Provider-disappearance resolution independence

**Source**  
Section 25 requires resolution to a replacement Provider after the active Provider becomes unavailable and valid independent authority publishes a replacement Identity Document.

**Requirement**  
When an active Provider is unavailable and a replacement Identity Document has been published under valid independent authority, Resolvers **MUST** return the new Provider without requiring cooperation from the unavailable Provider.

**Classification**  
Identity conformance; Provider disappearance; replacement Identity Document; independent authority; Resolver; continuity.

---

# Consolidation and de-duplication record

No duplicate requirement was merged in this part.

Handle binding verification remains distinct from the prohibition on treating a handle as Identity. Identity Document chain verification remains distinct from forged-version rejection.

---

# Non-normative material accounting

Sections 21–25 define test conditions and expected outcomes. No illustrative actor name, sequence step or fixture value is promoted into an independent requirement.

Identity A and Identity B remain scenario labels only.

---

# Open-question and provisional accounting

Sections 21–25 contain no explicit open design question and no explicit provisional marker.

No handle system, Resolver implementation, Identity Document transport or independent-authority mechanism is selected.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 21–25; Section 26 and the Identity fork test are excluded.
- Stable identifiers, handle binding, reassignment isolation, chain verification and Provider-disappearance continuity remain represented.

## Numbering verification

- Previous endpoint: `REM-14-051`.
- Current range: `REM-14-052` through `REM-14-058`.
- The sequence is continuous and unique.

## Traceability verification

- Every requirement names its source section.
- All five source sections are represented.
- The design note remains the authoritative source.

## Normative-language verification

- All source “must” and “must not” effects retain **MUST** and **MUST NOT**.
- Scenario preconditions remain conditions rather than unconditional effects.
- No additional handle or Resolver mechanism is introduced.

## Non-normative verification

- Identity A and Identity B remain illustrative labels.
- Test setup steps do not become separate protocol operations.

## Editorial verification

- Relay Identifier stability covers all four source changes.
- Handle reassignment preserves historical attribution and prevents continuity transfer.
- Identity Document verification covers every listed evidence category.
- Provider disappearance does not require unavailable-Provider cooperation.
