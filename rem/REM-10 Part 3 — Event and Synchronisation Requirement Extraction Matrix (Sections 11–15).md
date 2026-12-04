# REM-10 Part 3 — Event and Synchronisation Requirement Extraction Matrix (Sections 11–15)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 11–15 of `design-notes/10-event-and-synchronisation-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-10 sequence from `REM-10-029`.

---

## Extraction scope

This part covers Event Cursor, Event ordering, Event Stream, stream separation and Event payload.

Requirement identifiers continue at `REM-10-030`.

---

## REM-10-030 — Event Cursor definition

**Source**  
Section 11 defines an Event Cursor as identifying a position within an ordered Event Stream.

**Requirement**  
An Event Cursor MUST identify a position within an ordered Event Stream.

**Classification**  
Event Cursor; stream position; core definition.

---

## REM-10-031 — Cursor representations are non-normative options

**Source**  
Section 11 lists a sequence number, opaque token, Commit identifier and compound stream position as possible cursor representations.

**Requirement**  
**Non-normative Design Options:** an Event Cursor may be represented by a sequence number, opaque token, Commit identifier or compound stream position.

**Classification**  
Non-normative; cursor representation; design options.

---

## REM-10-032 — Cursor-based continuation request

**Source**  
Section 11 states that a consumer may use a cursor to request Events after that position.

**Requirement**  
An Event consumer MAY use an Event Cursor to request Events after the identified stream position.

**Classification**  
Event consumption; cursor continuation; permission.

---

## REM-10-033 — Cursor ordering scope

**Source**  
Section 11 states that a cursor must not be treated as global across unrelated Event Streams unless the protocol explicitly defines a shared ordering.

**Requirement**  
An Event Cursor MUST NOT be treated as global across unrelated Event Streams unless the protocol explicitly defines a shared ordering for those streams.

**Classification**  
Cursor scope; unrelated streams; explicit shared-order qualification.

---

## REM-10-034 — Deterministic source ordering

**Source**  
Section 12 states that Events emitted by one Repository or authority source should have a deterministic order corresponding to canonical state changes.

**Requirement**  
Events emitted by one Repository or authority source SHOULD have a deterministic order corresponding to canonical state changes.

**Classification**  
Event ordering; single source; canonical-state sequence.

---

## REM-10-035 — Repository Commit sequence ordering anchor

**Source**  
Section 12 states that the preferred ordering anchor for a Repository is its Commit sequence.

**Requirement**  
A Repository Event Stream SHOULD use the Repository Commit sequence as its ordering anchor.

**Classification**  
Repository ordering; Commit sequence; preferred anchor.

---

## REM-10-036 — Commit-to-cursor mapping is non-normative

**Source**  
Section 12 illustrates Commit numbers mapping directly to Event Cursor values.

**Requirement**  
**Non-normative Example:** a Repository may map successive Commit positions to corresponding Event Cursor values.

**Classification**  
Non-normative; illustrative ordering; Commit-to-cursor mapping.

---

## REM-10-037 — No universal cross-Repository order

**Source**  
Section 12 states that Events from different Repositories do not necessarily have one universal order.

**Requirement**  
Consumers MUST NOT assume that Events from different Repositories have one universal order.

**Classification**  
Cross-Repository ordering; universal-order prohibition; consumer behaviour.

---

## REM-10-038 — Timestamp-only global sequence prohibition

**Source**  
Section 12: “Timestamp comparison alone must not be used to infer a globally authoritative sequence.”

**Requirement**  
Timestamp comparison alone MUST NOT be used to infer a globally authoritative Event sequence.

**Classification**  
Event ordering; timestamp limitation; global authority.

---

## REM-10-039 — Event Stream definition

**Source**  
Section 13 defines an Event Stream as an ordered sequence of Events published by one source or Service.

**Requirement**  
An Event Stream MUST be an ordered sequence of Events published by one Event Source or Service.

**Classification**  
Event Stream; ordered sequence; source or Service.

---

## REM-10-040 — Event Stream examples are non-normative

**Source**  
Section 13 lists Repository, identity-authority, authorisation, public-activity, private-security and migration Event Streams as examples.

**Requirement**  
**Non-normative Examples:** Event Streams may include Repository, identity-authority, authorisation, public-activity, private-security or migration streams.

**Classification**  
Non-normative; illustrative stream purposes; Event Stream.

---

## REM-10-041 — Multiple streams by visibility and retention

**Source**  
Section 13 states that a source may expose several streams with different visibility and retention policies.

**Requirement**  
An Event Source MAY expose multiple Event Streams with different visibility and retention policies.

**Classification**  
Event Source; multiple streams; visibility and retention.

---

## REM-10-042 — No single public stream recommendation

**Source**  
Section 14: “Relay should avoid placing all events into one public stream.”

**Requirement**  
Relay SHOULD NOT place all Events into one public Event Stream.

**Classification**  
Stream separation; public disclosure; recommendation.

---

## REM-10-043 — Stream classes are non-normative options

**Source**  
Section 14 describes public, Application, private-controller, administrative and security stream classes.

**Requirement**  
**Non-normative Design Options:** Event Streams may be separated into public, Application, private-controller, administrative or security classes according to their audience and purpose.

**Classification**  
Non-normative; stream classes; audience separation.

---

## REM-10-044 — Purpose-limited Event payload

**Source**  
Section 15 states that an Event payload should contain only the information necessary for its purpose.

**Requirement**  
An Event payload SHOULD contain only the information necessary for the Event's purpose.

**Classification**  
Event payload; data minimisation; purpose limitation.

---

## REM-10-045 — Public Record-update payload example is non-normative

**Source**  
Section 15 lists Record URI, collection, new version, Commit and Repository Head as possible public Record-update Event fields.

**Requirement**  
**Non-normative Example:** a public Record-update Event may contain a Record URI, collection, new version, Commit and Repository Head.

**Classification**  
Non-normative; illustrative Event payload; Record update.

---

## REM-10-046 — Entire Record body may be omitted

**Source**  
Section 15 states that a public Record-update Event need not contain the entire Record body.

**Requirement**  
A public Record-update Event MAY omit the entire Record body.

**Classification**  
Event payload; Record body; omission permission.

---

## REM-10-047 — Canonical Record retrieval after Event

**Source**  
Section 15 states that an authorised Application can retrieve the current canonical Record after receiving the Event.

**Requirement**  
An authorised Application MUST be able to retrieve the current canonical Record after receiving a Record-update Event.

**Classification**  
Authorised Application; canonical Record retrieval; Event follow-up.

---

## REM-10-048 — Payload-minimisation effects are non-normative rationale

**Source**  
Section 15 states that limited Event payloads reduce payload size, privacy exposure, duplication and stale embedded content.

**Requirement**  
**Non-normative Rationale:** limiting Event payloads can reduce payload size, privacy exposure, duplication and stale embedded content.

**Classification**  
Non-normative; payload minimisation; operational rationale.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 11–15; Section 16 and later Event-envelope requirements are excluded.
- Cursor forms, Commit-to-cursor mapping, stream classes, payload fields and minimisation effects remain non-normative.
- No cursor encoding, cross-stream clock or stream taxonomy is selected.

## Numbering verification

- Previous endpoint: `REM-10-029`.
- Current range: `REM-10-030` through `REM-10-048`.
- Nineteen identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- Cursor position and scope, source ordering, stream definition and payload minimisation remain independently traceable.
- All stated payload example fields and minimisation effects remain represented.

## Normative-language verification

- Cursor continuation retains permission strength.
- Cross-stream globality remains prohibited absent explicitly shared ordering.
- Deterministic single-source ordering and Commit anchoring retain recommendation strength.
- Timestamp-only global authority inference remains prohibited.
- Stream separation and payload minimisation retain recommendation strength.
- Canonical Record retrieval remains limited to an authorised Application.

## Non-normative verification

- No literal cursor value, stream name, stream class or public payload shape is standardised.
- Rationale is not promoted into an additional obligation.

## Editorial verification

- Ordered positions remain scoped to their Event Streams.
- Event payloads remain signals rather than embedded canonical Record replacements.
- Visibility and retention may differ across streams.
