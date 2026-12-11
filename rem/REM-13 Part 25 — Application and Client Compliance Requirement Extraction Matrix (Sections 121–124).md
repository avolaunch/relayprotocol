# REM-13 Part 25 — Application and Client Compliance Requirement Extraction Matrix (Sections 121–124)

## Document status

**Canonical editorial extraction**

This document extracts unresolved, provisional and core-principle material from Sections 121–124 of `design-notes/13-application-and-client-compliance-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-13 sequence from `REM-13-266`.

---

## Extraction scope

This part covers two unresolved questions, twenty-one provisional Relay v0.1 decisions, the core Application principle and the non-normative handoff to the Conformance Testing Model.

Requirement identifiers continue at `REM-13-267`.

---

## Open-question accounting

### Section 121 — Shutdown obligations

It remains unresolved whether Applications with widely adopted extension Schemas must escrow or permanently archive Schema documentation.

No adoption threshold, escrow arrangement, archive, custodian or permanence rule is selected.

### Section 122 — First-party advantages

It remains unresolved which integrated capabilities a Provider's first-party Application may legitimately use without creating unfair lock-in.

No permitted advantage, parity test, competition rule or lock-in threshold is selected.

---

## REM-13-267 — Unified Application and Client compliance model

**Source**  
Section 123 provisionally assumes this Relay v0.1 Application decision.

**Requirement**  
**Provisional — Relay v0.1:** Applications and Clients **MUST** be covered by one compliance model.

**Classification**  
Provisional; v0.1; Application; Client; unified compliance model.

---

## REM-13-268 — Profile-specific compliance claims

**Source**  
Section 123 provisionally assumes this Relay v0.1 Application decision.

**Requirement**  
**Provisional — Relay v0.1:** Application and Client compliance claims **MUST** be profile-specific.

**Classification**  
Provisional; v0.1; compliance claim; profile.

---

## REM-13-269 — Identity and signed Manifest for networked non-public Applications

**Source**  
Section 123 provisionally assumes this Relay v0.1 Application decision.

**Requirement**  
**Provisional — Relay v0.1:** Every networked non-public Application **MUST** have a stable Application Identity and signed Application Manifest.

**Classification**  
Provisional; v0.1; networked Application; non-public access; Application Identity; Manifest.

---

## REM-13-270 — Limited explicit and revocable Permissions

**Source**  
Section 123 provisionally assumes this Relay v0.1 Application decision.

**Requirement**  
**Provisional — Relay v0.1:** Applications **MUST** request limited, explicit and revocable Permissions.

**Classification**  
Provisional; v0.1; Permission; limitation; explicitness; revocation.

---

## REM-13-271 — Stable Relay identifiers as canonical references

**Source**  
Section 123 provisionally assumes this Relay v0.1 Application decision.

**Requirement**  
**Provisional — Relay v0.1:** Applications **MUST** use stable Relay identifiers as canonical references and **MUST NOT** substitute internal identifiers for them.

**Classification**  
Provisional; v0.1; Relay identifier; internal identifier; canonical reference.

---

## REM-13-272 — Portable storage of user-created canonical state

**Source**  
Section 123 provisionally assumes this Relay v0.1 Application decision.

**Requirement**  
**Provisional — Relay v0.1:** User-created canonical state **MUST** be stored in Relay Records or documented portable extensions where practical.

**Classification**  
Provisional; v0.1; user-created state; Relay Record; portable extension; practicality.

---

## REM-13-273 — Material non-portable state disclosure

**Source**  
Section 123 provisionally assumes this Relay v0.1 Application decision.

**Requirement**  
**Provisional — Relay v0.1:** Material non-portable state **MUST** be disclosed.

**Classification**  
Provisional; v0.1; non-portable state; materiality; disclosure.

---

## REM-13-274 — Unknown valid Schema and extension-field preservation

**Source**  
Section 123 provisionally assumes this Relay v0.1 Application decision.

**Requirement**  
**Provisional — Relay v0.1:** Unknown valid Schemas and extension fields **MUST** be preserved.

**Classification**  
Provisional; v0.1; unknown Schema; extension field; validity; preservation.

---

## REM-13-275 — Draft and pending-operation distinction from canonical state

**Source**  
Section 123 provisionally assumes this Relay v0.1 Application decision.

**Requirement**  
**Provisional — Relay v0.1:** Local drafts and pending operations **MUST** remain clearly distinguishable from canonical state.

**Classification**  
Provisional; v0.1; local draft; pending operation; canonical state; distinction.

---

## REM-13-276 — Conflict handling for stale updates

**Source**  
Section 123 provisionally assumes this Relay v0.1 Application decision.

**Requirement**  
**Provisional — Relay v0.1:** Stale updates **MUST** receive conflict handling.

**Classification**  
Provisional; v0.1; stale update; conflict handling.

---

## REM-13-277 — Canonical Record survival after Application revocation

**Source**  
Section 123 provisionally assumes this Relay v0.1 Application decision.

**Requirement**  
**Provisional — Relay v0.1:** Application revocation **MUST NOT** remove canonical Records.

**Classification**  
Provisional; v0.1; Application revocation; canonical Record; preservation.

---

## REM-13-278 — Application moderation separate from Repository validity

**Source**  
Section 123 provisionally assumes this Relay v0.1 Application decision.

**Requirement**  
**Provisional — Relay v0.1:** Application moderation **MUST** remain separate from Repository validity.

**Classification**  
Provisional; v0.1; Application moderation; Repository validity; separation.

---

## REM-13-279 — Distinct AI Permission purposes

**Source**  
Section 123 provisionally assumes this Relay v0.1 Application decision.

**Requirement**  
**Provisional — Relay v0.1:** AI inference, embedding, fine-tuning, evaluation and general model training **MUST** remain distinct Permission purposes.

**Classification**  
Provisional; v0.1; AI; inference; embedding; fine-tuning; evaluation; training; purpose separation.

---

## REM-13-280 — Explicit authority for background Automation

**Source**  
Section 123 provisionally assumes this Relay v0.1 Application decision.

**Requirement**  
**Provisional — Relay v0.1:** Background Automation **MUST** require explicit authority.

**Classification**  
Provisional; v0.1; background Automation; explicit authority.

---

## REM-13-281 — Idempotent Event-delivery processing

**Source**  
Section 123 provisionally assumes this Relay v0.1 Application decision.

**Requirement**  
**Provisional — Relay v0.1:** Event delivery **MUST** be processed idempotently.

**Classification**  
Provisional; v0.1; Event delivery; idempotent processing.

---

## REM-13-282 — Canonical resynchronisation after Event gaps

**Source**  
Section 123 provisionally assumes this Relay v0.1 Application decision.

**Requirement**  
**Provisional — Relay v0.1:** Event gaps **MUST** trigger canonical resynchronisation.

**Classification**  
Provisional; v0.1; Event gap; canonical resynchronisation.

---

## REM-13-283 — Provider-migration following through identity resolution

**Source**  
Section 123 provisionally assumes this Relay v0.1 Application decision.

**Requirement**  
**Provisional — Relay v0.1:** Applications **MUST** follow Provider migration through identity resolution.

**Classification**  
Provisional; v0.1; Provider migration; identity resolution.

---

## REM-13-284 — First-party canonical ownership parity

**Source**  
Section 123 provisionally assumes this Relay v0.1 Application decision.

**Requirement**  
**Provisional — Relay v0.1:** First-party Applications **MUST** remain subject to the same canonical ownership principles as other Applications.

**Classification**  
Provisional; v0.1; first-party Application; canonical ownership; parity.

---

## REM-13-285 — Unrestricted proprietary experience design

**Source**  
Section 123 provisionally assumes this Relay v0.1 Application decision.

**Requirement**  
**Provisional — Relay v0.1:** Proprietary experience design **MAY** remain unrestricted.

**Classification**  
Provisional; v0.1; proprietary experience; design; permission.

---

## REM-13-286 — Canonical Record survival after Application disappearance

**Source**  
Section 123 provisionally assumes this Relay v0.1 Application decision.

**Requirement**  
**Provisional — Relay v0.1:** Application disappearance **MUST NOT** destroy supported canonical Records.

**Classification**  
Provisional; v0.1; Application disappearance; supported canonical Record; preservation.

---

## REM-13-287 — Feature portability and honest classification

**Source**  
Section 123 provisionally assumes this Relay v0.1 Application decision.

**Requirement**  
**Provisional — Relay v0.1:** Application compliance **MUST NOT** require every feature to be portable, but **MUST** require honest classification of what is and is not portable.

**Classification**  
Provisional; v0.1; feature portability; honest classification; qualification.

---

## REM-13-288 — Core Application continuity principle

**Source**  
Section 124 states the core Application and Client Compliance principle.

**Requirement**  
An Application **MAY** build any experience, workflow, algorithm or interface, but **MUST NOT** require the user to surrender identity, Records, Relationships or continuity in exchange for using it.

**Classification**  
Core Application principle; experience; workflow; algorithm; interface; Identity; Record; Relationship; continuity.

---

# Non-normative handoff accounting

Section 124's closing reference to the Relay Conformance Testing Model is a non-normative editorial handoff. It does not import a Model 14 test, certification level, observable-behaviour rule or implementation requirement into REM-13.

---

# Editorial QA record

## Scope verification

- Source content covers Sections 121–124 and completes the authoritative Application and Client Compliance design note.
- Sections 121–122 remain unresolved and unnumbered.
- All twenty-one Section 123 decisions remain individually numbered and explicitly provisional.
- Section 124's core principle is normative.
- The Model 14 handoff remains non-normative.

## Numbering verification

- Previous endpoint: `REM-13-266`.
- Current range: `REM-13-267` through `REM-13-288`.
- Twenty-two identifiers are continuous, unique and source ordered.

## Traceability verification

- Every normative or provisional entry contains **Source**, **Requirement** and **Classification**.
- All twenty-one provisional decisions remain independently traceable.
- Both open questions and the Conformance Testing handoff remain explicitly accounted for.

## Normative-language verification

- All Section 123 entries retain explicit **Provisional — Relay v0.1:** markers.
- “Where practical” remains attached to portable storage.
- Proprietary experience design remains permitted.
- Feature portability is not universally required, while honest classification remains mandatory.
- The core principle preserves both broad design freedom and the prohibition on surrendering Identity, Records, Relationships or continuity.

## Non-normative verification

- No escrow, archive, first-party advantage, competition rule or Conformance Testing mechanism is selected.

## Editorial verification

- Application and Client scope remains unified provisionally.
- First-party Applications retain canonical ownership parity.
- Application disappearance and revocation preserve supported canonical Records.
- The REM-13 sequence is complete through `REM-13-288`.
