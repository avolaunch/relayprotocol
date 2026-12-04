# EA-05-09 — Schema and Interoperability Requirements Catalogue

## Part 10 — Posts, Articles, Portable Rich Text, Relationships and Authority Schemas

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Schema and Interoperability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part keeps core publishing Schemas product-independent, separates portable article content from proprietary editor state, preserves the open rich-text decision, and requires explicit Relationship and authority semantics.

The authoritative design source remains `design-notes/09-schema-and-interoperability-model.md`.

---

# 2. Scope

This part covers Sections 46–50 and `REM-09-174–188`. Section 51 and later credential-Schema requirements are deferred.

---

# 3. Requirements

---

## REL-SCH-127

### Title

Core Post Product Independence

**Level:** Interoperability

**Normative Keyword:** **SHOULD NOT**

### Statement

A core post Schema **SHOULD NOT** assume one maximum character length, feed algorithm, visual layout or business model.

### Rationale

The core format must remain independent of one product's content limits, ranking, presentation or monetisation.

### Source

- REM-09-175
- `design-notes/09-schema-and-interoperability-model.md`, Section 46

### Related Invariants

- CI-04
- CI-12

---

## REL-SCH-128

### Title

Application-Specific Post Extension

**Level:** Application

**Normative Keyword:** **MAY**

### Statement

Application-specific post features **MAY** use Record extensions or specialised Schemas.

### Rationale

Specialised behaviour can evolve outside the minimal core.

### Source

- REM-09-176
- `design-notes/09-schema-and-interoperability-model.md`, Section 46

### Related Invariants

- CI-04
- CI-12

---

## REL-SCH-129

### Title

Portable Article Rich Text

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A core article body **MAY** use a defined portable rich-text format rather than proprietary editor state.

### Rationale

Portable article content can remain independent of proprietary editor state.

### Source

- REM-09-178
- `design-notes/09-schema-and-interoperability-model.md`, Section 47

### Related Invariants

- CI-04
- CI-09

---

## REL-SCH-130

### Title

Separate Application Editing History

**Level:** Application

**Normative Keyword:** **MAY**

### Statement

Application-specific article editing history **MAY** be stored separately from the portable article Record.

### Rationale

Application-local authoring history need not redefine the portable canonical article.

### Source

- REM-09-179
- `design-notes/09-schema-and-interoperability-model.md`, Section 47

### Related Invariants

- CI-04
- CI-07

---

## REL-SCH-131

### Title

Application-Specific HTML Portability Avoidance

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Relay **SHOULD** avoid making raw Application-specific HTML the only portable rich-text representation.

### Rationale

A sole proprietary HTML representation would make rendering and editing portability depend on one Application.

### Source

- REM-09-180
- `design-notes/09-schema-and-interoperability-model.md`, Section 48

### Related Invariants

- CI-04
- CI-09

---

## REL-SCH-132

### Title

Portable Rich-Text Capability Baseline

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A portable rich-text model **SHOULD** support paragraphs, headings, emphasis, links, lists, quotations, code, media references and semantic annotations.

### Rationale

The nine capabilities provide useful semantic richness without selecting an exact encoding.

### Source

- REM-09-181
- `design-notes/09-schema-and-interoperability-model.md`, Section 48

### Related Invariants

- CI-09
- CI-12

---

## REL-SCH-133

### Title

Unsafe Executable Rich-Text Exclusion

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A portable rich-text model **SHOULD** exclude unsafe executable content.

### Rationale

Portable content should not transport unsafe executable behaviour.

### Source

- REM-09-182
- `design-notes/09-schema-and-interoperability-model.md`, Section 48

### Related Invariants

- CI-06
- CI-11

---

## REL-SCH-134

### Title

Relationship Schema Semantic Baseline

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Relationship Schemas **SHOULD** define direction, reciprocity, consent, visibility, context, expiration, authority and uniqueness.

### Rationale

Relationship meaning requires explicit semantic properties rather than labels alone.

### Source

- REM-09-184
- `design-notes/09-schema-and-interoperability-model.md`, Section 49

### Related Invariants

- CI-06
- CI-10
- AI-08

---

## REL-SCH-135

### Title

Relationship Label Inference Prohibition

**Level:** Application

**Normative Keyword:** **MUST NOT**

### Statement

Applications **MUST NOT** infer Relationship direction, reciprocity, consent, visibility, context, expiration, authority or uniqueness merely from a Relationship label.

### Rationale

A label cannot safely establish consent, reciprocity, authority or other consequential semantics.

### Source

- REM-09-185
- `design-notes/09-schema-and-interoperability-model.md`, Section 49

### Related Invariants

- CI-06
- CI-10
- AI-08

---

## REL-SCH-136

### Title

Authority Schema Stronger Review

**Level:** Governance

**Normative Keyword:** **MUST**

### Statement

Schemas involving authority **MUST** receive stronger review.

### Rationale

Authority-bearing formats require additional scrutiny because mistakes can delegate or revoke power.

### Source

- REM-09-186
- `design-notes/09-schema-and-interoperability-model.md`, Section 50

### Related Invariants

- CI-06
- CI-08

---

## REL-SCH-137

### Title

Authority Schema Required Semantics

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

An authority Schema **MUST** define precise capabilities, scope, revocation, expiration, signing requirements and security consequences.

### Rationale

The complete semantics make authority bounded, attributable and reviewable.

### Source

- REM-09-188
- `design-notes/09-schema-and-interoperability-model.md`, Section 50

### Related Invariants

- CI-06
- CI-08

---

# 4. Non-Normative and Unresolved Material Accounting

- `REM-09-174`: post fields remain illustrative.
- `REM-09-177`: article fields remain illustrative.
- `REM-09-183`: the exact portable rich-text representation remains an **Open Question** and generates no ordinary REL-SCH identifier.
- `REM-09-187`: authority-Schema categories remain illustrative.

No post vocabulary, article vocabulary, authority-Schema set or portable rich-text encoding is standardised.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-09-174–188` appears in a Source field. All three examples and the unresolved representation decision are explicitly accounted for outside ordinary catalogue numbering.

---

# 6. Editorial QA

- Coverage: Sections 46–50; `REM-09-174–188`.
- Numbering: `REL-SCH-127–137`, continuous after `REL-SCH-126`.
- Post Schemas remain independent of feed, layout and business-model choices.
- Application-specific extensions and editing history remain permissions.
- Rich-text capabilities and executable-content exclusion remain recommendations.
- The exact rich-text representation remains unresolved.
- All eight Relationship properties remain explicit.
- Relationship semantics cannot be inferred from labels.
- Authority Schemas retain stronger review and all six required semantics.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 10 preserves portable publishing and explicit authority semantics without selecting a rich-text representation or promoting illustrative field vocabularies.

This part is ready for founder review and later assembly into the eventual `EA-05-09 — Schema and Interoperability Requirements Catalogue v1.0`.
