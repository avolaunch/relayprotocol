# REM-10 Part 13 — Event and Synchronisation Requirement Extraction Matrix (Sections 61–65)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 61–65 of `design-notes/10-event-and-synchronisation-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-10 sequence from `REM-10-181`.

---

## Extraction scope

This part covers Synchronisation filtering, atomic Commits and partial clients, Local Views, Gap Detection and Gap indicators.

Requirement identifiers continue at `REM-10-182`.

---

## REM-10-182 — Filtered-collection example is non-normative

**Source**  
Section 61 illustrates a client synchronising only post and article collections.

**Requirement**  
**Non-normative Example:** a filtered client may synchronise only selected collections such as posts and articles.

**Classification**  
Non-normative; collection filtering; illustrative scope.

---

## REM-10-183 — Filtered-client change-detection state

**Source**  
Section 61 states that a filtered client should still track the Repository Head or collection-specific state needed to detect missed changes.

**Requirement**  
A filtered client SHOULD track the Repository Head or collection-specific state needed to detect missed changes.

**Classification**  
Filtered Synchronisation; change detection; client state.

---

## REM-10-184 — Cross-collection atomic-Commit filtering semantics

**Source**  
Section 61 states that the protocol must define how collection filtering interacts with atomic Commits containing operations across several collections.

**Requirement**  
The Relay Protocol MUST define how collection filtering interacts with an atomic Commit containing operations across multiple collections.

**Classification**  
Collection filtering; atomic Commit; protocol semantics.

---

## REM-10-185 — Partial-client Commit example is non-normative

**Source**  
Section 62 illustrates one Commit creating an article, updating a project and attaching a Blob.

**Requirement**  
**Non-normative Example:** one atomic Commit may contain Record and Blob operations spanning multiple collections.

**Classification**  
Non-normative; atomic Commit; cross-collection operations.

---

## REM-10-186 — Relevant-result application by partial client

**Source**  
Section 62 states that a client synchronising only articles may apply only the article-relevant result.

**Requirement**  
A partial client MAY apply only the result relevant to its authorised Synchronisation scope.

**Classification**  
Partial client; scoped result; permission.

---

## REM-10-187 — Partial-client Commit context

**Source**  
Section 62 states that a partial client must preserve three named facts.

**Requirement**  
A partial client MUST preserve enough information to know:

1. which Commit produced the applied result;
2. that the full Commit contained additional operations; and
3. that the client's Local View is partial.

**Classification**  
Partial client; Commit context; completeness awareness.

---

## REM-10-188 — Partial client cannot claim complete state

**Source**  
Section 62: “It must not claim to hold the complete repository state.”

**Requirement**  
A partial client MUST NOT claim to hold the complete Repository state.

**Classification**  
Partial client; Repository completeness; prohibition.

---

## REM-10-189 — Local View definition

**Source**  
Section 63 defines a Local View as a partial or derived representation maintained by an Application.

**Requirement**  
A Local View MUST be treated as a partial or derived representation maintained by an Application.

**Classification**  
Local View; Application representation; core definition.

---

## REM-10-190 — Local View metadata

**Source**  
Section 63 states that a Local View should record eight named properties.

**Requirement**  
A Local View SHOULD record:

1. the source Repository;
2. the authorised scope;
3. the last verified Repository Head;
4. included collections;
5. excluded collections;
6. the last Event Cursor;
7. Synchronisation time; and
8. known Gaps.

**Classification**  
Local View; Synchronisation metadata; recommendation.

---

## REM-10-191 — Local-view distinction is non-normative rationale

**Source**  
Section 63 states that Local View metadata helps prevent an Application cache from being mistaken for the canonical Repository.

**Requirement**  
**Non-normative Rationale:** Local View metadata can help prevent an Application cache from being mistaken for the canonical Repository.

**Classification**  
Non-normative; Local View; canonical-state rationale.

---

## REM-10-192 — Gap definition

**Source**  
Section 64 defines a Gap as occurring when a consumer may have missed one or more Events or Commits.

**Requirement**  
A Gap MUST be treated as a condition in which a consumer may have missed one or more Events or Commits.

**Classification**  
Gap; missed Event or Commit; core definition.

---

## REM-10-193 — Gap causes are non-normative examples

**Source**  
Section 64 lists expired Event retention, failed webhook delivery, cursor mismatch, Provider migration, offline clients, queue corruption and stream reset as possible Gap causes.

**Requirement**  
**Non-normative Examples:** a Gap may result from expired Event retention, failed webhook delivery, cursor mismatch, Provider migration, a client offline period, queue corruption or Event Stream reset.

**Classification**  
Non-normative; Gap causes; operational failures.

---

## REM-10-194 — Gap Detection before uncertain continuation

**Source**  
Section 64 states that a consumer must detect Gaps rather than silently continuing from an uncertain state.

**Requirement**  
A consumer MUST detect Gaps and MUST NOT silently continue from an uncertain Synchronisation state.

**Classification**  
Gap Detection; uncertain state; consumer obligation and prohibition.

---

## REM-10-195 — Gap indicators

**Source**  
Section 65 lists six conditions under which a Gap may be detected.

**Requirement**  
A consumer MAY detect a Gap when:

1. a received Event Cursor jumps unexpectedly;
2. a previous Event hash does not match;
3. the earliest retained Event Cursor is later than the requested cursor;
4. the known Repository Head does not appear in ancestry;
5. migration changed Event Stream identity; or
6. the Event count differs from Commit changes.

**Classification**  
Gap Detection; indicators; permission.

---

## REM-10-196 — Gap recovery

**Source**  
Section 65 states that the consumer should then initiate Backfill or resynchronisation.

**Requirement**  
After detecting a Gap, the consumer SHOULD initiate Backfill or resynchronisation.

**Classification**  
Gap recovery; Backfill; recommendation.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 61–65; Section 66 and later Backfill requirements are excluded.
- Collection names, multi-operation Commit contents, Gap causes and Local View rationale remain non-normative.
- No collection-filter syntax, Local View encoding or Gap-detection algorithm is selected.

## Numbering verification

- Previous endpoint: `REM-10-181`.
- Current range: `REM-10-182` through `REM-10-196`.
- Fifteen identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All three partial-client facts, eight Local View fields, seven Gap causes and six Gap indicators remain represented.
- Atomic filtering and Gap recovery remain independently traceable.

## Normative-language verification

- Filtered clients retain the source's tracking recommendation.
- Cross-collection atomic-Commit behaviour remains a required protocol definition.
- Scoped application remains permitted but Commit context and partiality remain mandatory.
- Partial clients cannot claim complete Repository state.
- Gap Detection retains both positive detection and negative silent-continuation effects.
- Backfill or resynchronisation retains recommendation strength.

## Non-normative verification

- No literal collection, Commit shape, cursor rule, hash-chain rule or recovery algorithm is standardised.

## Editorial verification

- Atomic Commit context survives partial Synchronisation.
- Local Views remain distinct from canonical Repository state.
- Consumers recover from uncertainty rather than silently accepting it.
