# EA-05-13 — Application and Client Compliance Requirements Catalogue

## Part 25 — Provisional Baseline and Core Continuity Principle

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Client Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the explicitly provisional Relay v0.1 baseline and the core Application continuity principle.

The authoritative design source remains `design-notes/13-application-and-client-compliance-model.md`.

---

# 2. Scope

This part covers Sections 121–124 and `REM-13-267–288`.

---

# 3. Requirements

---

## REL-CLI-241

### Title

Unified Application and Client compliance model

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** Applications and Clients **MUST** be covered by one compliance model.

### Rationale

This requirement preserves the marked provisional baseline or the core continuity principle without promoting it beyond the source's stated status.

### Source

- REM-13-267
- `design-notes/13-application-and-client-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-242

### Title

Provisional profile-specific compliance claims

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** Application and Client compliance claims **MUST** be profile-specific.

### Rationale

This requirement preserves the marked provisional baseline or the core continuity principle without promoting it beyond the source's stated status.

### Source

- REM-13-268
- `design-notes/13-application-and-client-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-243

### Title

Identity and signed Manifest for networked non-public Applications

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** Every networked non-public Application **MUST** have a stable Application Identity and signed Application Manifest.

### Rationale

This requirement preserves the marked provisional baseline or the core continuity principle without promoting it beyond the source's stated status.

### Source

- REM-13-269
- `design-notes/13-application-and-client-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-244

### Title

Limited explicit and revocable Permissions

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** Applications **MUST** request limited, explicit and revocable Permissions.

### Rationale

This requirement preserves the marked provisional baseline or the core continuity principle without promoting it beyond the source's stated status.

### Source

- REM-13-270
- `design-notes/13-application-and-client-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-245

### Title

Stable Relay identifiers as canonical references

**Level:** Constitutional

**Normative Keyword:** **MUST** / **MUST NOT**

### Statement

**Provisional — Relay v0.1:** Applications **MUST** use stable Relay identifiers as canonical references and **MUST NOT** substitute internal identifiers for them.

### Rationale

This requirement preserves the marked provisional baseline or the core continuity principle without promoting it beyond the source's stated status.

### Source

- REM-13-271
- `design-notes/13-application-and-client-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-246

### Title

Portable storage of user-created canonical state

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** User-created canonical state **MUST** be stored in Relay Records or documented portable extensions where practical.

### Rationale

This requirement preserves the marked provisional baseline or the core continuity principle without promoting it beyond the source's stated status.

### Source

- REM-13-272
- `design-notes/13-application-and-client-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-247

### Title

Material non-portable state disclosure

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** Material non-portable state **MUST** be disclosed.

### Rationale

This requirement preserves the marked provisional baseline or the core continuity principle without promoting it beyond the source's stated status.

### Source

- REM-13-273
- `design-notes/13-application-and-client-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-248

### Title

Unknown valid Schema and extension-field preservation

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** Unknown valid Schemas and extension fields **MUST** be preserved.

### Rationale

This requirement preserves the marked provisional baseline or the core continuity principle without promoting it beyond the source's stated status.

### Source

- REM-13-274
- `design-notes/13-application-and-client-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-249

### Title

Draft and pending-operation distinction from canonical state

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** Local drafts and pending operations **MUST** remain clearly distinguishable from canonical state.

### Rationale

This requirement preserves the marked provisional baseline or the core continuity principle without promoting it beyond the source's stated status.

### Source

- REM-13-275
- `design-notes/13-application-and-client-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-250

### Title

Conflict handling for stale updates

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** Stale updates **MUST** receive conflict handling.

### Rationale

This requirement preserves the marked provisional baseline or the core continuity principle without promoting it beyond the source's stated status.

### Source

- REM-13-276
- `design-notes/13-application-and-client-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-251

### Title

Canonical Record survival after Application revocation

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

**Provisional — Relay v0.1:** Application revocation **MUST NOT** remove canonical Records.

### Rationale

This requirement preserves the marked provisional baseline or the core continuity principle without promoting it beyond the source's stated status.

### Source

- REM-13-277
- `design-notes/13-application-and-client-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-252

### Title

Application moderation separate from Repository validity

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** Application moderation **MUST** remain separate from Repository validity.

### Rationale

This requirement preserves the marked provisional baseline or the core continuity principle without promoting it beyond the source's stated status.

### Source

- REM-13-278
- `design-notes/13-application-and-client-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-253

### Title

Distinct AI Permission purposes

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** AI inference, embedding, fine-tuning, evaluation and general model training **MUST** remain distinct Permission purposes.

### Rationale

This requirement preserves the marked provisional baseline or the core continuity principle without promoting it beyond the source's stated status.

### Source

- REM-13-279
- `design-notes/13-application-and-client-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-254

### Title

Explicit authority for background Automation

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** Background Automation **MUST** require explicit authority.

### Rationale

This requirement preserves the marked provisional baseline or the core continuity principle without promoting it beyond the source's stated status.

### Source

- REM-13-280
- `design-notes/13-application-and-client-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-255

### Title

Idempotent Event-delivery processing

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** Event delivery **MUST** be processed idempotently.

### Rationale

This requirement preserves the marked provisional baseline or the core continuity principle without promoting it beyond the source's stated status.

### Source

- REM-13-281
- `design-notes/13-application-and-client-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-256

### Title

Canonical resynchronisation after Event gaps

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** Event gaps **MUST** trigger canonical resynchronisation.

### Rationale

This requirement preserves the marked provisional baseline or the core continuity principle without promoting it beyond the source's stated status.

### Source

- REM-13-282
- `design-notes/13-application-and-client-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-257

### Title

Provider-migration following through identity resolution

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** Applications **MUST** follow Provider migration through identity resolution.

### Rationale

This requirement preserves the marked provisional baseline or the core continuity principle without promoting it beyond the source's stated status.

### Source

- REM-13-283
- `design-notes/13-application-and-client-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-258

### Title

First-party canonical ownership parity

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

**Provisional — Relay v0.1:** First-party Applications **MUST** remain subject to the same canonical ownership principles as other Applications.

### Rationale

This requirement preserves the marked provisional baseline or the core continuity principle without promoting it beyond the source's stated status.

### Source

- REM-13-284
- `design-notes/13-application-and-client-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-259

### Title

Unrestricted proprietary experience design

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

**Provisional — Relay v0.1:** Proprietary experience design **MAY** remain unrestricted.

### Rationale

This requirement preserves the marked provisional baseline or the core continuity principle without promoting it beyond the source's stated status.

### Source

- REM-13-285
- `design-notes/13-application-and-client-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-260

### Title

Provisional disappearance continuity

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

**Provisional — Relay v0.1:** Application disappearance **MUST NOT** destroy supported canonical Records.

### Rationale

This requirement preserves the marked provisional baseline or the core continuity principle without promoting it beyond the source's stated status.

### Source

- REM-13-286
- `design-notes/13-application-and-client-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-261

### Title

Feature portability and honest classification

**Level:** Conformance

**Normative Keyword:** **MUST NOT** / **MUST**

### Statement

**Provisional — Relay v0.1:** Application compliance **MUST NOT** require every feature to be portable, but **MUST** require honest classification of what is and is not portable.

### Rationale

This requirement preserves the marked provisional baseline or the core continuity principle without promoting it beyond the source's stated status.

### Source

- REM-13-287
- `design-notes/13-application-and-client-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-262

### Title

Core Application continuity principle

**Level:** Constitutional

**Normative Keyword:** **MAY** / **MUST NOT**

### Statement

An Application **MAY** build any experience, workflow, algorithm or interface, but **MUST NOT** require the user to surrender identity, Records, Relationships or continuity in exchange for using it.

### Rationale

This requirement preserves the marked provisional baseline or the core continuity principle without promoting it beyond the source's stated status.

### Source

- REM-13-288
- `design-notes/13-application-and-client-compliance-model.md`, Sections 121–124

### Related Invariants

- CI-04
- CI-06
- CI-12

---

# 4. Non-Normative Material Accounting

No non-normative source item is converted into an EA requirement in this part.

No illustrative material in this part creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-13-267–288` appears in a Source field. Any non-normative item remains explicitly accounted for and does not receive a `REL-CLI` identifier.

---

# 6. Editorial QA

- Coverage: Sections 121–124; `REM-13-267–288`.
- Numbering: `REL-CLI-241–262`, continuous after `REL-CLI-240`.
- Normative entries: 22; non-normative entries: 0.
- Modal strength, conditions, exceptions, qualifications and provisional markers are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 25 preserves the source's normative and non-normative boundaries without resolving later open questions.

This part is ready for founder review and later canonical assembly.
