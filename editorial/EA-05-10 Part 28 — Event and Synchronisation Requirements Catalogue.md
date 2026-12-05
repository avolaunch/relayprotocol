# EA-05-10 — Event and Synchronisation Requirements Catalogue

## Part 28 — Open Questions, Provisional Decisions and Core Principle

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Event and Synchronisation  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the final core Event principle while preserving unresolved questions and provisional v0.1 decisions without promoting them to settled protocol requirements.

The authoritative design source remains `design-notes/10-event-and-synchronisation-model.md`.

---

# 2. Scope

This part covers Sections 125–127 and `REM-10-441–472`. There are no later sections in the authoritative Event and Synchronisation design note.

---

# 3. Requirements

---

## REL-EVT-358

### Title

Additional signed webhooks

**Level:** Interoperability

**Normative Keyword:** **MAY**

**Editorial Status:** Provisional v0.1 decision; not settled permanent design

### Statement

**Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that Providers **MAY** additionally support signed webhooks.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-459
- `design-notes/10-event-and-synchronisation-model.md`, Sections 125–127

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-359

### Title

Deferrable encrypted private Event payloads

**Level:** Interoperability

**Normative Keyword:** **MAY**

**Editorial Status:** Provisional v0.1 decision; not settled permanent design

### Statement

**Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that encrypted private Event payloads **MAY** be deferred beyond the first reference implementation.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-471
- `design-notes/10-event-and-synchronisation-model.md`, Sections 125–127

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-360

### Title

Event awareness with canonical proof

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Relay Events **MUST** tell authorised systems that canonical state has changed, while signed Repositories and Identity Documents **MUST** remain the authority that proves what changed.

### Rationale

This requirement preserves testable Event and Synchronisation behaviour while keeping canonical Repository state and explicit authority boundaries controlling.

### Source

- REM-10-472
- `design-notes/10-event-and-synchronisation-model.md`, Sections 125–127

### Related Invariants

- CI-03
- CI-08
- CI-12

---

# 4. Non-Normative, Unresolved and Provisional Material Accounting

- `REM-10-441` — **Unresolved open design question:** **Open Design Question:** Which Event transports SHOULD Relay v0.1 require?
- `REM-10-442` — **Unresolved open design question:** **Open Design Question:** Which representation SHOULD Event Cursors use?
- `REM-10-443` — **Unresolved open design question:** **Open Design Question:** What minimum Event retention SHOULD compliant Providers offer for public, Application and security Events?
- `REM-10-444` — **Unresolved open design question:** **Open Design Question:** SHOULD each Event be signed individually, or MAY a signed delivery batch be sufficient?
- `REM-10-445` — **Unresolved open design question:** **Open Design Question:** SHOULD encrypted Event payloads be included in Relay v0.1 or deferred?
- `REM-10-446` — **Unresolved open design question:** **Open Design Question:** How SHOULD partial clients verify collection completeness without downloading the full Repository State Root?
- `REM-10-447` — **Unresolved open design question:** **Open Design Question:** What exact mechanism SHOULD map a final source Event Stream position to a destination starting position?
- `REM-10-448` — **Unresolved open design question:** **Open Design Question:** SHOULD Relay define a standard public aggregation stream in v0.1?
- `REM-10-449` — **Unresolved open design question:** **Open Design Question:** Which Event Types SHOULD belong in the Relay core namespace?
- `REM-10-450` — **Unresolved open design question:** **Open Design Question:** Which Events MAY be safely coalesced, and which MUST always be delivered individually?
- `REM-10-451` — **Unresolved open design question:** **Open Design Question:** How SHOULD locally signed Pending Commits integrate with Event-driven multi-device Synchronisation?
- `REM-10-452` — **Unresolved open design question:** **Open Design Question:** SHOULD high-risk Relay Identity and revocation Events require delivery to an independently registered recovery channel?
- `REM-10-453` — **Non-modal provisional v0.1 decision:** **Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that canonical Repository changes generate structured Events.
- `REM-10-454` — **Non-modal provisional v0.1 decision:** **Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that Events reference canonical Commits or objects.
- `REM-10-455` — **Non-modal provisional v0.1 decision:** **Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that Event Identifiers remain stable across retries.
- `REM-10-456` — **Non-modal provisional v0.1 decision:** **Provisional v0.1 Decision:** Relay v0.1 provisionally assumes at-least-once Event delivery.
- `REM-10-457` — **Non-modal provisional v0.1 decision:** **Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that receivers process Events idempotently.
- `REM-10-458` — **Non-modal provisional v0.1 decision:** **Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that Providers support a cursor-based pull interface.
- `REM-10-460` — **Non-modal provisional v0.1 decision:** **Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that Subscriptions are limited by Permission Grants.
- `REM-10-461` — **Non-modal provisional v0.1 decision:** **Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that protected Subscriptions terminate after revocation.
- `REM-10-462` — **Non-modal provisional v0.1 decision:** **Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that Event Gaps are detectable.
- `REM-10-463` — **Non-modal provisional v0.1 decision:** **Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that canonical Commit Synchronisation repairs missing Event history.
- `REM-10-464` — **Non-modal provisional v0.1 decision:** **Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that one Event Stream has one ordered Event Cursor domain.
- `REM-10-465` — **Non-modal provisional v0.1 decision:** **Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that cross-Repository Events have no universal total order.
- `REM-10-466` — **Non-modal provisional v0.1 decision:** **Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that security-critical Events receive durable treatment.
- `REM-10-467` — **Non-modal provisional v0.1 decision:** **Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that public and private Event Streams remain separate.
- `REM-10-468` — **Non-modal provisional v0.1 decision:** **Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that migration establishes an explicit source and destination Event Stream boundary.
- `REM-10-469` — **Non-modal provisional v0.1 decision:** **Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that Repository Head remains the primary Synchronisation anchor.
- `REM-10-470` — **Non-modal provisional v0.1 decision:** **Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that full public Firehose aggregation is optional.

Open design questions remain unresolved. Non-modal provisional decisions remain recorded as provisional editorial evidence and are not converted into settled normative catalogue entries. No illustrative value, payload, endpoint, transport binding or Provider-specific mechanism is selected.

---

# 5. Consolidation and Traceability Record

Every settled normative or explicitly modal provisional identifier in `REM-10-441–472` appears in a Source field. Every non-normative, unresolved or non-modal provisional entry remains explicitly accounted for. Conditions, exceptions, qualifications and provisional markers remain source ordered.

---

# 6. Editorial QA

- Coverage: Sections 125–127; `REM-10-441–472`.
- Numbering: `REL-EVT-358–360`, continuous after `REL-EVT-357`.
- Normative or explicitly modal provisional entries: 3; accounted non-normative, unresolved or non-modal provisional entries: 29.
- Statements preserve source modals, lists, conditions and qualifications.
- Explicitly modal provisional decisions remain visibly marked as provisional.
- Open questions and non-modal provisional decisions are not promoted to settled requirements.
- Every requirement cites reviewed REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 28 preserves verification and traceability while keeping unresolved and provisional material at its source-defined editorial strength.

This part is ready for founder review and later canonical assembly.
