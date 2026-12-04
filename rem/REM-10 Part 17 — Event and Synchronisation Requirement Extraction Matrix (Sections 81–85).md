# REM-10 Part 17 — Event and Synchronisation Requirement Extraction Matrix (Sections 81–85)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 81–85 of `design-notes/10-event-and-synchronisation-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-10 sequence from `REM-10-243`.

---

## Extraction scope

This part covers aggregated ordering, Firehose Services, Firehose decentralisation, Event provenance and derived Events.

Requirement identifiers continue at `REM-10-244`.

---

## REM-10-244 — Aggregator delivery sequence

**Source**  
Section 81 states that an aggregator may assign its own delivery sequence.

**Requirement**  
An aggregation Service MAY assign its own sequence for Event delivery.

**Classification**  
Event aggregation; delivery sequence; permission.

---

## REM-10-245 — Aggregator sequence meaning

**Source**  
Section 81 states that the sequence represents the order observed by the aggregator.

**Requirement**  
An aggregator-assigned sequence MUST be treated as representing the order observed by that aggregator.

**Classification**  
Aggregator sequence; observation order; semantic boundary.

---

## REM-10-246 — No universal truth from aggregator order

**Source**  
Section 81 states that the aggregator sequence does not establish universal chronological truth across Repositories.

**Requirement**  
An aggregator-assigned sequence MUST NOT be treated as establishing universal chronological truth across Repositories.

**Classification**  
Aggregator ordering; cross-Repository chronology; prohibition.

---

## REM-10-247 — Original source metadata availability

**Source**  
Section 81 states that original source Event metadata must remain available.

**Requirement**  
Original Event Source metadata MUST remain available after aggregation.

**Classification**  
Event aggregation; source metadata; mandatory availability.

---

## REM-10-248 — Firehose Service

**Source**  
Section 82 states that a Firehose Service may expose a high-volume stream of public Relay activity.

**Requirement**  
A Firehose Service MAY expose a high-volume Event Stream of public Relay activity.

**Classification**  
Firehose Service; public activity; permission.

---

## REM-10-249 — Firehose uses are non-normative context

**Source**  
Section 82 lists public search, analytics, discovery, archival research and feed Services as Firehose uses.

**Requirement**  
**Non-normative Context:** a Firehose Service may support public search, analytics, discovery, archival research or feed Services.

**Classification**  
Non-normative; Firehose Service; illustrative uses.

---

## REM-10-250 — Firehose public-distribution boundary

**Source**  
Section 82 states that Firehose access must remain limited to information intentionally public and allowed for such distribution.

**Requirement**  
Firehose access MUST remain limited to information that is intentionally public and allowed for Firehose distribution.

**Classification**  
Firehose Service; public information; distribution authority.

---

## REM-10-251 — Visibility separate from usage rights and law

**Source**  
Section 82 states that usage rights and legal restrictions remain separate from technical visibility.

**Requirement**  
Technical visibility MUST be treated as separate from usage rights and legal restrictions.

**Classification**  
Visibility; usage rights; legal restriction boundary.

---

## REM-10-252 — No required single global Firehose

**Source**  
Section 83: “Relay should not require one global public firehose.”

**Requirement**  
Relay SHOULD NOT require one global public Firehose Service.

**Classification**  
Firehose decentralisation; single-service requirement; negative recommendation.

---

## REM-10-253 — Multiple aggregators

**Source**  
Section 83 states that multiple aggregators may exist.

**Requirement**  
Multiple Event aggregation Services MAY exist.

**Classification**  
Aggregation ecosystem; service plurality; permission.

---

## REM-10-254 — Application aggregation-source choice

**Source**  
Section 83 lists five Event sources Applications may choose.

**Requirement**  
Applications MAY choose:

1. direct Repository Events;
2. regional aggregators;
3. topic aggregators;
4. public-interest archives; or
5. commercial Indexing Services.

**Classification**  
Application choice; Event source; permission.

---

## REM-10-255 — Decentralisation effect is non-normative rationale

**Source**  
Section 83 states that Firehose plurality avoids creating a new indispensable graph and activity owner.

**Requirement**  
**Non-normative Rationale:** multiple Event sources can avoid creating one indispensable graph and activity owner.

**Classification**  
Non-normative; Firehose decentralisation; ownership rationale.

---

## REM-10-256 — Event-generation provenance

**Source**  
Section 84 states that an Event should identify how it was generated.

**Requirement**  
An Event SHOULD identify how it was generated.

**Classification**  
Event provenance; generation method; recommendation.

---

## REM-10-257 — Event-provenance modes are non-normative examples

**Source**  
Section 84 lists direct canonical source, Provider-derived, aggregator-republished, Application-derived and moderation-Service-issued provenance.

**Requirement**  
**Non-normative Examples:** Event provenance may identify direct canonical, Provider-derived, aggregator-republished, Application-derived or moderation-Service-issued generation.

**Classification**  
Non-normative; Event provenance; illustrative modes.

---

## REM-10-258 — Republished Event provenance retention

**Source**  
Section 84 states that a republished Event must retain the original source and Event Identifier.

**Requirement**  
A republished Event MUST retain its original Event Source and Event Identifier.

**Classification**  
Republished Event; provenance retention; mandatory identity.

---

## REM-10-259 — Derived Event examples are non-normative

**Source**  
Section 85 illustrates Application-derived Events for trending topics, recommendations and generated summaries.

**Requirement**  
**Non-normative Examples:** Applications may create derived Events describing detected trends, ready recommendations or generated summaries.

**Classification**  
Non-normative; derived Event; illustrative Event Types.

---

## REM-10-260 — Derived Events are not automatically canonical

**Source**  
Section 85 states that derived Events are not canonical Repository Events unless explicitly accepted into a Repository.

**Requirement**  
A derived Event MUST NOT be treated as a canonical Repository Event unless explicitly accepted into a Repository.

**Classification**  
Derived Event; canonical acceptance; boundary.

---

## REM-10-261 — Derived Event producer and inputs

**Source**  
Section 85 states that derived Events must identify their producer and source inputs where appropriate.

**Requirement**  
A derived Event MUST identify its producer and source inputs where appropriate.

**Classification**  
Derived Event; producer and inputs; qualified provenance.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 81–85; Section 86 and later AI-Service requirements are excluded.
- Firehose uses, provenance modes and derived Event Type strings remain non-normative.
- No aggregator sequence format, Firehose protocol or provenance vocabulary is selected.

## Numbering verification

- Previous endpoint: `REM-10-243`.
- Current range: `REM-10-244` through `REM-10-261`.
- Eighteen identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All five Application source choices and all source-attribution properties remain represented.
- Aggregator observation order and universal chronology remain independently traceable.

## Normative-language verification

- Aggregator sequencing and multiple Services remain permissions.
- Aggregator order cannot establish universal cross-Repository truth.
- Original metadata remains available.
- Firehose access remains limited by both intentional publicity and allowed distribution.
- Technical visibility remains separate from rights and legal restrictions.
- Republished and derived Events retain their applicable provenance.
- Derived canonical status requires explicit Repository acceptance.

## Non-normative verification

- No Firehose use, Event Type string, aggregation sequence or provenance label is standardised.

## Editorial verification

- Aggregation does not erase original Event identity.
- Firehose decentralisation avoids mandatory activity ownership.
- Derived Events remain distinguishable from canonical Repository Events.
