# REM-14 Part 12 — Conformance Testing Requirement Extraction Matrix (Sections 56–60)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 56–60 of `design-notes/14-conformance-testing-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-14 sequence from `REM-14-096`.

---

## Extraction scope

This part covers duplicate Event delivery, cursor resumption, gap detection, canonical backfill and revoked subscriptions.

Requirement identifiers continue at `REM-14-097`.

---

## REM-14-097 — Idempotent duplicate Event processing

**Source**  
Section 56 defines the associated conformance condition or expected outcome.

**Requirement**  
When the same Event is delivered more than once, the receiving Client **MUST** process it idempotently.

**Classification**  
Event conformance; duplicate delivery; Client; idempotence.

---

## REM-14-098 — Ordered cursor resumption

**Source**  
Section 57 defines the associated conformance condition or expected outcome.

**Requirement**  
When a subscriber reconnects and requests Events after its last cursor, the Provider **MUST** return the correct ordered continuation.

**Classification**  
Event conformance; cursor; resumption; Provider; ordering.

---

## REM-14-099 — Expired-cursor gap response

**Source**  
Section 58 defines the associated conformance condition or expected outcome.

**Requirement**  
When a requested cursor has expired from retention, the Provider **MUST** report a gap and provide a canonical resynchronisation path.

**Classification**  
Event conformance; expired cursor; retention; gap; canonical resynchronisation.

---

## REM-14-100 — No false continuity across Event gap

**Source**  
Section 58 defines the associated conformance condition or expected outcome.

**Requirement**  
A Provider **MUST NOT** imply continuity where Events are missing.

**Classification**  
Event conformance; missing Event; continuity; prohibition.

---

## REM-14-101 — Canonical backfill outcome

**Source**  
Section 59 defines the associated conformance condition or expected outcome.

**Requirement**  
After an Event gap, the Client **MUST** retrieve a snapshot or Commits and reach the current verified Repository Head.

**Classification**  
Event conformance; gap; Client; snapshot; Commit; Repository Head; backfill.

---

## REM-14-102 — Revoked-subscription effects

**Source**  
Section 60 defines the associated conformance condition or expected outcome.

**Requirement**  
After an Application's Permission Grant is revoked, protected Event delivery **MUST** stop and historical replay under the revoked Grant **MUST** be denied.

**Classification**  
Event conformance; Application; Permission Grant; revocation; protected delivery; historical replay.

---

# Consolidation and de-duplication record

No duplicate requirement was merged in this part.

Related test effects remain consolidated where they share one source condition and remain separate where they establish independently verifiable outcomes.

---

# Non-normative material accounting

Sections 56–60 define test conditions and expected outcomes. Provider labels, cursor values, revision numbers, actor labels and procedural order remain contextual and create no additional requirement.

---

# Open-question and provisional accounting

Sections 56–60 contain no explicit open design question and no explicit provisional marker.

No retention duration, cryptographic algorithm, resolution policy, Blob transport, Schema registry or conversion format is selected.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 56–60.
- Every required observable outcome in those sections remains represented.

## Numbering verification

- Previous endpoint: `REM-14-096`.
- Current range: `REM-14-097` through `REM-14-102`.
- The sequence is continuous and unique.

## Traceability verification

- Every requirement names its source section.
- All five source sections are represented.
- The design note remains the authoritative source.

## Normative-language verification

- All source mandatory and prohibited outcomes retain **MUST** and **MUST NOT**.
- Scenario conditions and failure predicates remain explicit.
- No example value becomes a protocol-wide default.

## Non-normative verification

- Scenario labels and values remain contextual.
- No implementation mechanism is promoted from a test fixture.

## Editorial verification

- Integrity, authority, continuity and verifiability boundaries retain their source meaning.
- Cross-model terminology remains aligned with the canonical terminology map.
