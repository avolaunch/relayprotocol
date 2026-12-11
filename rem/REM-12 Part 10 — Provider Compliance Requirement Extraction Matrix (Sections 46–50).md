# REM-12 Part 10 — Provider Compliance Requirement Extraction Matrix (Sections 46–50)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 46–50 of `design-notes/12-provider-compliance-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-12 sequence from `REM-12-111`.

---

## Extraction scope

This part covers Event correctness, duplicate-safe delivery, Event-gap disclosure, protected Event access and migration Event boundaries.

Requirement identifiers continue at `REM-12-112`.

---

## REM-12-112 — No premature successful canonical Event

**Source**  
Section 46 states that the Provider must not emit a successful canonical Event before the underlying operation is accepted.

**Requirement**  
A Provider **MUST NOT** emit a successful canonical Event before the underlying operation is accepted.

**Classification**  
Event compliance; canonical Event; operation acceptance; prohibition.

---

## REM-12-113 — Repository Event references

**Source**  
Section 46 lists information Repository Events should reference.

**Requirement**  
A Repository Event **SHOULD** reference:

1. the canonical Commit;
2. the Repository Head;
3. the affected Record or Collection; and
4. a stable Event Identifier.

**Classification**  
Event compliance; Repository Event; reference data; recommendation.

---

## REM-12-114 — Stable Event Identifier on retry

**Source**  
Section 47 states that, where Event delivery is retried, the Provider must retain the same Event Identifier.

**Requirement**  
Where Event delivery is retried, a Provider **MUST** retain the same Event Identifier.

**Classification**  
Event compliance; delivery retry; Event Identifier; duplicate safety.

---

## REM-12-115 — At-least-once delivery documentation

**Source**  
Section 47 states that the Provider should document that delivery is at least once.

**Requirement**  
A Provider **SHOULD** document that Event delivery is at least once.

**Classification**  
Event compliance; delivery semantics; documentation; recommendation.

---

## REM-12-116 — Event-gap response and resynchronisation path

**Source**  
Section 48 states that, if requested Events are no longer available, the Provider must return a clear gap response and offer a canonical resynchronisation path.

**Requirement**  
If requested Events are no longer available, a Provider **MUST**:

1. return a clear gap response; and
2. offer a canonical resynchronisation path.

**Classification**  
Event compliance; Event gap; canonical resynchronisation.

---

## REM-12-117 — No misleading latest-Event response

**Source**  
Section 48 states that the Provider must not return only the latest Event while implying that no Events were missed.

**Requirement**  
A Provider **MUST NOT** return only the latest Event while implying that no Events were missed.

**Classification**  
Event compliance; Event gap; misleading response prohibition.

---

## REM-12-118 — Active authority for protected Events

**Source**  
Section 49 states that private or restricted Events must be limited by active authority.

**Requirement**  
Access to private or restricted Events **MUST** be limited by active authority.

**Classification**  
Event compliance; protected Event; active authority.

---

## REM-12-119 — Grant revocation stops protected Event delivery

**Source**  
Section 49 states that revocation of the underlying Grant must stop protected Event delivery.

**Requirement**  
Revocation of the underlying Permission Grant **MUST** stop protected Event delivery.

**Classification**  
Event compliance; Permission Grant; revocation; delivery cessation.

---

## REM-12-120 — Source migration stream boundary

**Source**  
Section 50 states that, after migration, the source Provider must expose a clear final stream boundary where supported.

**Requirement**  
After migration, the source Provider **MUST** expose a clear final Event-stream boundary where supported.

**Classification**  
Event compliance; migration; source Provider; stream boundary; qualified requirement.

---

## REM-12-121 — No unsolicited historical replay as new Events

**Source**  
Section 50 states that the destination must avoid replaying historical Repository activity as new Events unless explicitly requested.

**Requirement**  
A destination Provider **MUST NOT** replay historical Repository activity as new Events unless explicitly requested.

**Classification**  
Event compliance; migration; destination Provider; historical replay; qualified prohibition.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 46–50; Section 51 and later Blob requirements are excluded.
- No Event schema, delivery transport, retry interval, gap-response encoding, resynchronisation algorithm or migration-stream representation is selected.
- Repository Event references and at-least-once documentation retain source-level **SHOULD** strength.
- Source stream-boundary exposure remains qualified by support, and destination replay remains permitted only on explicit request.

## Numbering verification

- Previous endpoint: `REM-12-111`.
- Current range: `REM-12-112` through `REM-12-121`.
- Ten identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All Event acceptance, reference, retry, gap, authority, revocation and migration-boundary controls remain represented.
- Gap disclosure remains separate from the prohibition on a misleading latest-Event response.

## Normative-language verification

- Successful canonical Events follow acceptance of their underlying operation.
- Retried delivery retains a stable Event Identifier.
- Unavailable Event ranges produce both explicit gap disclosure and a canonical resynchronisation path.
- Protected Event delivery is authority-limited and stops on Grant revocation.
- Migration boundaries do not create unsolicited false-new historical activity.

## Non-normative verification

- No illustrative Event payload, transport or recovery workflow has been introduced.
- Source-listed Repository Event references remain a recommended source-derived set rather than a new mandatory schema.

## Editorial verification

- Event, Repository Event, Commit, Repository Head, Record, Collection, Event Identifier, Permission Grant and Provider terminology follows established capitalisation.
- “Where supported,” “unless explicitly requested” and source-level recommendation strengths remain intact.
- No unsupported exactly-once guarantee or mandatory Event transport has been added.
