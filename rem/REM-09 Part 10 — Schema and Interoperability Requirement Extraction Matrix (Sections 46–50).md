# REM-09 Part 10 — Schema and Interoperability Requirement Extraction Matrix (Sections 46–50)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 46–50 of `design-notes/09-schema-and-interoperability-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-09 sequence from `REM-09-173`.

---

## Extraction scope

This part covers Sections 46–50: post, article, portable rich-text, Relationship and authority Schemas.

Requirement identifiers continue at `REM-09-174`.

---

## REM-09-174 — Core post fields are non-normative examples

**Source**  
Section 46 states that a core post Schema may define text, creation time, language, media, reply target and content warning.

**Requirement**  
**Non-normative Examples:** a core post Schema may define text, `createdAt`, language, media, `replyTo` or content warning fields.

**Classification**  
Non-normative; illustrative post fields; core post Schema.

---

## REM-09-175 — Core post Schema avoids product assumptions

**Source**  
Section 46 states that a core post Schema should not assume one maximum character length, feed algorithm, visual layout or business model.

**Requirement**  
A core post Schema SHOULD NOT assume one maximum character length, feed algorithm, visual layout or business model.

**Classification**  
Core post Schema; product independence; recommendation.

---

## REM-09-176 — Application-specific post extensions permitted

**Source**  
Section 46 states that Application-specific post features may use extensions or specialised Schemas.

**Requirement**  
Application-specific post features MAY use Record extensions or specialised Schemas.

**Classification**  
Post extension; specialised Schema; permission.

---

## REM-09-177 — Core article fields are non-normative examples

**Source**  
Section 47 states that a core article Schema may support title, summary, body, authors, publication time, media and references.

**Requirement**  
**Non-normative Examples:** a core article Schema may support title, summary, body, authors, `publishedAt`, media or references.

**Classification**  
Non-normative; illustrative article fields; core article Schema.

---

## REM-09-178 — Portable article rich text permitted

**Source**  
Section 47 states that the article body may use a defined portable rich-text format rather than proprietary editor state.

**Requirement**  
A core article body MAY use a defined portable rich-text format rather than proprietary editor state.

**Classification**  
Article body; portable rich text; permission.

---

## REM-09-179 — Application-specific editing history stored separately

**Source**  
Section 47 states that Application-specific editing history may be stored separately.

**Requirement**  
Application-specific article editing history MAY be stored separately from the portable article Record.

**Classification**  
Editing history; Application-specific state; storage separation.

---

## REM-09-180 — Raw Application HTML is not the sole portable representation

**Source**  
Section 48: “Relay should avoid making raw application-specific HTML the only portable rich-text representation.”

**Requirement**  
Relay SHOULD avoid making raw Application-specific HTML the only portable rich-text representation.

**Classification**  
Portable rich text; proprietary HTML; recommendation.

---

## REM-09-181 — Portable rich-text capabilities

**Source**  
Section 48 states that a portable rich-text model should support nine named content capabilities.

**Requirement**  
A portable rich-text model SHOULD support paragraphs, headings, emphasis, links, lists, quotations, code, media references and semantic annotations.

**Classification**  
Portable rich text; content capabilities; recommendation.

---

## REM-09-182 — Exclude unsafe executable rich-text content

**Source**  
Section 48: “It should exclude unsafe executable content.”

**Requirement**  
A portable rich-text model SHOULD exclude unsafe executable content.

**Classification**  
Rich-text security; executable content; recommendation.

---

## REM-09-183 — Rich-text representation remains open

**Source**  
Section 48: “The exact representation remains an open design question.”

**Requirement**  
**Open Question:** the exact portable rich-text representation remains unresolved.

**Classification**  
Unresolved; portable rich text; representation design.

---

## REM-09-184 — Relationship Schema semantics

**Source**  
Section 49 states that Relationship Schemas should define eight named semantic properties.

**Requirement**  
Relationship Schemas SHOULD define direction, reciprocity, consent, visibility, context, expiration, authority and uniqueness.

**Classification**  
Relationship Schema; semantic properties; recommendation.

---

## REM-09-185 — No inference from Relationship label alone

**Source**  
Section 49: “Applications must not infer these rules merely from a relationship label.”

**Requirement**  
Applications MUST NOT infer Relationship direction, reciprocity, consent, visibility, context, expiration, authority or uniqueness merely from a Relationship label.

**Classification**  
Relationship semantics; label boundary; Application prohibition.

---

## REM-09-186 — Stronger review for authority Schemas

**Source**  
Section 50: “Schemas involving authority require stronger review.”

**Requirement**  
Schemas involving authority MUST receive stronger review.

**Classification**  
Authority Schema; security review; mandatory control.

---

## REM-09-187 — Authority-Schema examples are non-normative

**Source**  
Section 50 lists permission grants, administrator relationships, guardian authority, migration approvals and recovery authority as examples.

**Requirement**  
**Non-normative Examples:** authority Schemas may describe permission grants, administrator relationships, guardian authority, migration approvals or recovery authority.

**Classification**  
Non-normative; illustrative authority Schemas; security-sensitive concepts.

---

## REM-09-188 — Authority-Schema required semantics

**Source**  
Section 50 states that authority Schemas must define capabilities, scope, revocation, expiration, signing requirements and security consequences.

**Requirement**  
An authority Schema MUST define precise capabilities, scope, revocation, expiration, signing requirements and security consequences.

**Classification**  
Authority Schema; required semantics; security.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 46–50; Section 51 and later credential-Schema requirements are excluded.
- Post, article and authority fields remain non-normative examples.
- The exact portable rich-text representation remains unresolved.

## Numbering verification

- Previous endpoint: `REM-09-173`.
- Current range: `REM-09-174` through `REM-09-188`.
- Fifteen identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All rich-text capabilities, Relationship semantics and authority-Schema semantics remain represented.
- Product-layout and business-model independence remain explicit.

## Normative-language verification

- Application-specific extensions and separate editing history remain permissions.
- Portable rich-text capabilities and executable-content exclusion retain recommendation strength.
- Relationship semantics cannot be inferred from a label.
- Authority Schemas receive stronger review and define all required security semantics.

## Non-normative and unresolved verification

- No post field vocabulary, article field vocabulary, authority-Schema set or portable rich-text representation is standardised.
- The rich-text representation remains an open question.

## Editorial verification

- Core post Schemas remain independent of feed, layout and business-model choices.
- Portable article content remains separate from proprietary editor state.
- Authority semantics remain explicit rather than label-derived.
