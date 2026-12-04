# REM-10 Part 28 — Event and Synchronisation Requirement Extraction Matrix (Sections 125–127)

## Document status

**Canonical editorial extraction**

This document extracts the open design questions, provisional v0.1 decisions and core principle from Sections 125–127 of `design-notes/10-event-and-synchronisation-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-10 sequence from `REM-10-440`.

---

## Extraction scope

This part covers all twelve Section 125 open questions, all nineteen Section 126 provisional assumptions and the Section 127 core Event principle. The contextual handoff to the Provider and Service Compliance Model is excluded.

Requirement identifiers continue at `REM-10-441`.

---

## REM-10-441 — Event transport

**Source**  
Section 125.1 poses this unresolved design question.

**Requirement**  
**Open Design Question:** Which Event transports SHOULD Relay v0.1 require?

**Classification**  
Open design question; Event and Synchronisation Model; unresolved decision.

---

## REM-10-442 — Event Cursor format

**Source**  
Section 125.2 poses this unresolved design question.

**Requirement**  
**Open Design Question:** Which representation SHOULD Event Cursors use?

**Classification**  
Open design question; Event and Synchronisation Model; unresolved decision.

---

## REM-10-443 — Event retention

**Source**  
Section 125.3 poses this unresolved design question.

**Requirement**  
**Open Design Question:** What minimum Event retention SHOULD compliant Providers offer for public, Application and security Events?

**Classification**  
Open design question; Event and Synchronisation Model; unresolved decision.

---

## REM-10-444 — Event signing

**Source**  
Section 125.4 poses this unresolved design question.

**Requirement**  
**Open Design Question:** SHOULD each Event be signed individually, or MAY a signed delivery batch be sufficient?

**Classification**  
Open design question; Event and Synchronisation Model; unresolved decision.

---

## REM-10-445 — Private-Event encryption

**Source**  
Section 125.5 poses this unresolved design question.

**Requirement**  
**Open Design Question:** SHOULD encrypted Event payloads be included in Relay v0.1 or deferred?

**Classification**  
Open design question; Event and Synchronisation Model; unresolved decision.

---

## REM-10-446 — Collection Synchronisation verification

**Source**  
Section 125.6 poses this unresolved design question.

**Requirement**  
**Open Design Question:** How SHOULD partial clients verify collection completeness without downloading the full Repository State Root?

**Classification**  
Open design question; Event and Synchronisation Model; unresolved decision.

---

## REM-10-447 — Migration cursor mapping

**Source**  
Section 125.7 poses this unresolved design question.

**Requirement**  
**Open Design Question:** What exact mechanism SHOULD map a final source Event Stream position to a destination starting position?

**Classification**  
Open design question; Event and Synchronisation Model; unresolved decision.

---

## REM-10-448 — Public Firehose

**Source**  
Section 125.8 poses this unresolved design question.

**Requirement**  
**Open Design Question:** SHOULD Relay define a standard public aggregation stream in v0.1?

**Classification**  
Open design question; Event and Synchronisation Model; unresolved decision.

---

## REM-10-449 — Event Schema governance

**Source**  
Section 125.9 poses this unresolved design question.

**Requirement**  
**Open Design Question:** Which Event Types SHOULD belong in the Relay core namespace?

**Classification**  
Open design question; Event and Synchronisation Model; unresolved decision.

---

## REM-10-450 — Event coalescing boundary

**Source**  
Section 125.10 poses this unresolved design question.

**Requirement**  
**Open Design Question:** Which Events MAY be safely coalesced, and which MUST always be delivered individually?

**Classification**  
Open design question; Event and Synchronisation Model; unresolved decision.

---

## REM-10-451 — Offline local Commits

**Source**  
Section 125.11 poses this unresolved design question.

**Requirement**  
**Open Design Question:** How SHOULD locally signed Pending Commits integrate with Event-driven multi-device Synchronisation?

**Classification**  
Open design question; Event and Synchronisation Model; unresolved decision.

---

## REM-10-452 — Security Event recovery-channel delivery

**Source**  
Section 125.12 poses this unresolved design question.

**Requirement**  
**Open Design Question:** SHOULD high-risk Relay Identity and revocation Events require delivery to an independently registered recovery channel?

**Classification**  
Open design question; Event and Synchronisation Model; unresolved decision.

---

## REM-10-453 — Canonical changes generate structured Events

**Source**  
Section 126 provisionally assumes this Relay v0.1 behaviour.

**Requirement**  
**Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that canonical Repository changes generate structured Events.

**Classification**  
Provisional v0.1 decision; Event and Synchronisation Model; not settled permanent design.

---

## REM-10-454 — Events reference canonical changes

**Source**  
Section 126 provisionally assumes this Relay v0.1 behaviour.

**Requirement**  
**Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that Events reference canonical Commits or objects.

**Classification**  
Provisional v0.1 decision; Event and Synchronisation Model; not settled permanent design.

---

## REM-10-455 — Stable retry Event Identifiers

**Source**  
Section 126 provisionally assumes this Relay v0.1 behaviour.

**Requirement**  
**Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that Event Identifiers remain stable across retries.

**Classification**  
Provisional v0.1 decision; Event and Synchronisation Model; not settled permanent design.

---

## REM-10-456 — At-least-once delivery

**Source**  
Section 126 provisionally assumes this Relay v0.1 behaviour.

**Requirement**  
**Provisional v0.1 Decision:** Relay v0.1 provisionally assumes at-least-once Event delivery.

**Classification**  
Provisional v0.1 decision; Event and Synchronisation Model; not settled permanent design.

---

## REM-10-457 — Idempotent receiver processing

**Source**  
Section 126 provisionally assumes this Relay v0.1 behaviour.

**Requirement**  
**Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that receivers process Events idempotently.

**Classification**  
Provisional v0.1 decision; Event and Synchronisation Model; not settled permanent design.

---

## REM-10-458 — Cursor-based pull interface

**Source**  
Section 126 provisionally assumes this Relay v0.1 behaviour.

**Requirement**  
**Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that Providers support a cursor-based pull interface.

**Classification**  
Provisional v0.1 decision; Event and Synchronisation Model; not settled permanent design.

---

## REM-10-459 — Additional signed webhooks

**Source**  
Section 126 provisionally assumes this Relay v0.1 behaviour.

**Requirement**  
**Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that Providers MAY additionally support signed webhooks.

**Classification**  
Provisional v0.1 decision; Event and Synchronisation Model; not settled permanent design.

---

## REM-10-460 — Permission-limited Subscriptions

**Source**  
Section 126 provisionally assumes this Relay v0.1 behaviour.

**Requirement**  
**Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that Subscriptions are limited by Permission Grants.

**Classification**  
Provisional v0.1 decision; Event and Synchronisation Model; not settled permanent design.

---

## REM-10-461 — Revocation terminates protected Subscriptions

**Source**  
Section 126 provisionally assumes this Relay v0.1 behaviour.

**Requirement**  
**Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that protected Subscriptions terminate after revocation.

**Classification**  
Provisional v0.1 decision; Event and Synchronisation Model; not settled permanent design.

---

## REM-10-462 — Detectable Event Gaps

**Source**  
Section 126 provisionally assumes this Relay v0.1 behaviour.

**Requirement**  
**Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that Event Gaps are detectable.

**Classification**  
Provisional v0.1 decision; Event and Synchronisation Model; not settled permanent design.

---

## REM-10-463 — Canonical repair of missing Event history

**Source**  
Section 126 provisionally assumes this Relay v0.1 behaviour.

**Requirement**  
**Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that canonical Commit Synchronisation repairs missing Event history.

**Classification**  
Provisional v0.1 decision; Event and Synchronisation Model; not settled permanent design.

---

## REM-10-464 — One ordered cursor domain per stream

**Source**  
Section 126 provisionally assumes this Relay v0.1 behaviour.

**Requirement**  
**Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that one Event Stream has one ordered Event Cursor domain.

**Classification**  
Provisional v0.1 decision; Event and Synchronisation Model; not settled permanent design.

---

## REM-10-465 — No universal cross-Repository total order

**Source**  
Section 126 provisionally assumes this Relay v0.1 behaviour.

**Requirement**  
**Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that cross-Repository Events have no universal total order.

**Classification**  
Provisional v0.1 decision; Event and Synchronisation Model; not settled permanent design.

---

## REM-10-466 — Durable security-critical Event treatment

**Source**  
Section 126 provisionally assumes this Relay v0.1 behaviour.

**Requirement**  
**Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that security-critical Events receive durable treatment.

**Classification**  
Provisional v0.1 decision; Event and Synchronisation Model; not settled permanent design.

---

## REM-10-467 — Public/private stream separation

**Source**  
Section 126 provisionally assumes this Relay v0.1 behaviour.

**Requirement**  
**Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that public and private Event Streams remain separate.

**Classification**  
Provisional v0.1 decision; Event and Synchronisation Model; not settled permanent design.

---

## REM-10-468 — Explicit migration stream boundary

**Source**  
Section 126 provisionally assumes this Relay v0.1 behaviour.

**Requirement**  
**Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that migration establishes an explicit source and destination Event Stream boundary.

**Classification**  
Provisional v0.1 decision; Event and Synchronisation Model; not settled permanent design.

---

## REM-10-469 — Repository Head primary anchor

**Source**  
Section 126 provisionally assumes this Relay v0.1 behaviour.

**Requirement**  
**Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that Repository Head remains the primary Synchronisation anchor.

**Classification**  
Provisional v0.1 decision; Event and Synchronisation Model; not settled permanent design.

---

## REM-10-470 — Optional public Firehose aggregation

**Source**  
Section 126 provisionally assumes this Relay v0.1 behaviour.

**Requirement**  
**Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that full public Firehose aggregation is optional.

**Classification**  
Provisional v0.1 decision; Event and Synchronisation Model; not settled permanent design.

---

## REM-10-471 — Deferrable encrypted private Event payloads

**Source**  
Section 126 provisionally assumes this Relay v0.1 behaviour.

**Requirement**  
**Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that encrypted private Event payloads MAY be deferred beyond the first reference implementation.

**Classification**  
Provisional v0.1 decision; Event and Synchronisation Model; not settled permanent design.

---

## REM-10-472 — Event awareness with canonical proof

**Source**  
Section 127 states the core Event principle: Events tell authorised systems that canonical state changed, while signed Repositories and Identity Documents remain the authority proving what changed.

**Requirement**  
Relay Events MUST tell authorised systems that canonical state has changed, while signed Repositories and Identity Documents MUST remain the authority that proves what changed.

**Classification**  
Core Event principle; authorised awareness; canonical proof authority.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 125–127.
- All twelve open design questions and all nineteen provisional v0.1 assumptions are represented individually.
- The Provider and Service Compliance Model handoff is excluded as programme context.

## Numbering verification

- Previous endpoint: `REM-10-440`.
- Current range: `REM-10-441` through `REM-10-472`.
- Thirty-two identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- Each open question remains traceable to its numbered Section 125 subsection.
- Each provisional assumption remains independently traceable to Section 126.
- The core principle remains independently traceable to Section 127.

## Normative-language verification

- Open questions remain unresolved and select no outcome.
- Section 126 statements remain explicitly provisional.
- The two explicit provisional MAY permissions remain visible for signed webhooks and deferred private-Event encryption.
- The core principle preserves both authorised change awareness and signed canonical proof authority.

## Provisional and unresolved verification

- Twelve entries are marked **Open Design Question**.
- Nineteen entries are marked **Provisional v0.1 Decision**.
- No transport set, cursor format, retention minimum, signing unit, encryption scope, collection proof, migration mapping, Firehose standard, core Event Type set, coalescing rule, offline-Commit integration or recovery channel is selected.

## Editorial verification

- At-least-once delivery and idempotency remain provisional assumptions rather than permanent settled design.
- Firehose aggregation remains optional.
- Event awareness does not replace signed Repository or Identity Document authority.
- No Provider and Service Compliance requirement is imported from the closing handoff.
