# REM-06 Part 9 — Migration and Portability Requirement Extraction Matrix (Sections 41–45)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 41–45 of `design-notes/06-migration-and-portability-model.md`.

The source model is the sole normative source for the requirements below. Explanatory wording has been added only to make each requirement independently readable, testable and traceable. Identifier examples, provider-handle limitations and source-failure cases retain their original status and qualifications.

---

## Extraction scope

This part covers:

41. Relationship continuity
42. Record-reference continuity
43. Handle continuity
44. Provider-specific handles
45. Migration without source cooperation

Requirement identifiers continue from Part 8, beginning with `REM-06-275`.

---

# 41. Relationship continuity

## REM-06-275 — Relationships survive migration automatically

**Source**  
Section 41: “Relationships should survive migration automatically because they reference stable Relay Identifiers and Record URIs.”

**Requirement**  
Relationships SHOULD survive migration automatically.

**Classification**  
Recommended continuity behaviour; relationships; migration.

---

## REM-06-276 — Relationship references remain stable across migration

**Source**  
Section 41: relationships survive migration because “they reference stable Relay Identifiers and Record URIs.”

**Requirement**  
Relationship continuity SHOULD be anchored to stable Relay Identifiers and Record URIs rather than provider locations.

**Classification**  
Recommended reference model; stable identifiers; provider independence.

---

## REM-06-277 — Follow relationship is a non-normative example

**Source**  
Section 41 introduces “Alice follows: `rid:relay:bob`” with “For example”.

**Requirement**  
**Non-normative Example:** a follow relationship may identify its target using a stable Relay Identifier such as `rid:relay:bob`.

**Classification**  
Non-normative; illustrative relationship; stable target.

---

## REM-06-278 — Provider change does not change relationship target identity

**Source**  
Section 41: “Bob’s provider may change. The target remains the same identity.”

**Requirement**  
A provider change MUST NOT, by itself, change the Relay Identity targeted by an existing relationship.

**Classification**  
Relationship invariant; target identity; provider independence.

---

## REM-06-279 — Provider change does not require a new relationship record

**Source**  
Section 41: after the target provider changes, “No new follow record is required.”

**Requirement**  
A target identity’s provider change MUST NOT, by itself, require creation of a new relationship record.

**Classification**  
Relationship continuity; record stability; provider migration.

---

# 42. Record-reference continuity

## REM-06-280 — External Record URI is a non-normative example

**Source**  
Section 42 introduces `relay://rid:relay:alice/com.relay.post/post_123` as a URI to which external records may refer.

**Requirement**  
**Non-normative Example:** an external record may refer to a Relay Record using a stable URI resembling `relay://rid:relay:alice/com.relay.post/post_123`.

**Classification**  
Non-normative; illustrative Record URI; external reference.

**Notes**  
The example does not establish the final Record URI grammar.

---

## REM-06-281 — Record URI continues resolving after provider change

**Source**  
Section 42: “That URI must continue resolving after Alice changes providers.”

**Requirement**  
An existing Record URI MUST continue resolving after the referenced identity changes providers.

**Classification**  
Record-reference invariant; resolution continuity; migration.

---

## REM-06-282 — Referring records need not change for physical relocation

**Source**  
Section 42: “The referring record must not be updated merely because the physical hosting location changed.”

**Requirement**  
A referring record MUST NOT require updating merely because the referenced record’s physical hosting location changed.

**Classification**  
Reference stability; location independence; record continuity.

---

# 43. Handle continuity

## REM-06-283 — Handle may remain unchanged

**Source**  
Section 43: “A handle may remain unchanged during migration.”

**Requirement**  
A handle MAY remain unchanged during migration.

**Classification**  
Qualified continuity; handle; migration.

---

## REM-06-284 — Independently controlled handle may need only resolution update

**Source**  
Section 43: “If the handle is controlled independently through a domain or separate naming service, only its resolution target may need updating.”

**Requirement**  
Where a handle is controlled independently through a domain or separate naming service, migration MAY require only an update to the handle’s resolution target.

**Classification**  
Qualified handle transition; independent naming; resolution.

---

## REM-06-285 — Provider-based handle may not survive without redirection

**Source**  
Section 43: a provider-based handle “may not remain usable after migration unless the source supports continued redirection.”

**Requirement**  
A provider-based handle MAY cease to be usable after migration unless the Source Provider supports continued redirection.

**Classification**  
Qualified limitation; provider-specific handle; redirection dependency.

**Notes**  
The source example `alice.provider-a.example` is illustrative and does not establish a handle format.

---

## REM-06-286 — Relay Identifier is the authoritative continuity anchor

**Source**  
Section 43: “The Relay Identifier remains the authoritative continuity anchor.”

**Requirement**  
The Relay Identifier MUST remain the authoritative continuity anchor when handle availability or resolution changes.

**Classification**  
Identity invariant; continuity anchor; handle independence.

---

# 44. Provider-specific handles

## REM-06-287 — Warn users about provider-specific handle portability

**Source**  
Section 44: “Users should be warned that provider-specific handles are less portable than independently controlled handles.”

**Requirement**  
Users SHOULD be warned that provider-specific handles are less portable than independently controlled handles.

**Classification**  
Recommended warning; handle portability; informed choice.

---

## REM-06-288 — Destination may assign a new display handle

**Source**  
Section 44: “The destination may assign a new display handle while preserving” specified continuity properties.

**Requirement**  
The Destination Provider MAY assign a new display handle during migration.

**Classification**  
Qualified destination behaviour; display handle; identity continuity.

---

## REM-06-289 — Preserve Relay Identifier when assigning new handle

**Source**  
Section 44: a new display handle may be assigned while preserving the “Relay Identifier”.

**Requirement**  
If the Destination Provider assigns a new display handle, it MUST preserve the Relay Identifier.

**Classification**  
Conditional continuity requirement; stable identity; display handle.

---

## REM-06-290 — Preserve verified external handles

**Source**  
Section 44: a new display handle may be assigned while preserving “verified external handles”.

**Requirement**  
If the Destination Provider assigns a new display handle, it MUST preserve verified external handles within the migration scope.

**Classification**  
Conditional continuity requirement; external handles; verification.

---

## REM-06-291 — Preserve historical handle metadata

**Source**  
Section 44: a new display handle may be assigned while preserving “historical handle metadata”.

**Requirement**  
If the Destination Provider assigns a new display handle, it MUST preserve applicable historical handle metadata.

**Classification**  
Conditional continuity requirement; handle history; provenance.

---

## REM-06-292 — Preserve repository continuity when assigning new handle

**Source**  
Section 44: a new display handle may be assigned while preserving “repository continuity.”

**Requirement**  
If the Destination Provider assigns a new display handle, it MUST preserve repository continuity.

**Classification**  
Conditional continuity requirement; repository; display handle.

---

## REM-06-293 — Changed visible handle is not a changed identity

**Source**  
Section 44: “Applications must not mistake a changed visible handle for a changed identity.”

**Requirement**  
Applications MUST NOT treat a changed visible handle as evidence that the Relay Identity has changed.

**Classification**  
Application requirement; identity continuity; handle interpretation.

---

# 45. Migration without source cooperation

## REM-06-294 — Portability must consider source failure or refusal

**Source**  
Section 45: “A critical portability system must consider source-provider failure or refusal.”

**Requirement**  
A critical portability system MUST account for Source Provider failure or refusal.

**Classification**  
Resilience; non-cooperative migration; portability design.

---

## REM-06-295 — Source-failure cases are non-normative examples

**Source**  
Section 45 introduces provider closure, insolvency, outage, malicious lockout, lost infrastructure, refusal to export and legal restriction as “Possible cases”.

**Requirement**  
**Non-normative Example:** non-cooperative migration may arise from provider closure, insolvency, service outage, malicious lockout, lost infrastructure, refusal to export or legal restriction.

**Classification**  
Non-normative; illustrative failure cases; resilience.

---

## REM-06-296 — Migration from independently held export or replica where possible

**Source**  
Section 45: “Relay should support migration using the most recent independently held export or replica where possible.”

**Requirement**  
Relay SHOULD support migration using the most recent independently held export or replica where possible.

**Classification**  
Recommended recovery capability; independent copy; feasibility qualification.

---

# Editorial QA record

## Scope verification

- Source content was limited to Sections 41–45 of `design-notes/06-migration-and-portability-model.md`.
- Section 46 and later recovery-export requirements were excluded as independent requirements.
- Relationship, Record URI and source-failure examples remain explicitly non-normative.

## Numbering verification

- Previous final requirement: `REM-06-274`.
- First requirement in this part: `REM-06-275`.
- Final requirement in this part: `REM-06-296`.
- Requirement identifiers are continuous, unique and ordered according to the source sections.

## Traceability verification

- Every requirement contains **Source**, **Requirement** and **Classification**.
- Handle-preservation properties were extracted separately because each is independently verifiable.
- Notes preserve provider-redirection, example-format and feasibility qualifications.

## Normative-language verification

- Relationship survival and recovery support introduced by “should” remain `SHOULD` requirements.
- Handle possibilities remain `MAY` permissions.
- Stable identity and reference-continuity statements remain mandatory.
- Examples remain explicitly non-normative.
- Recovery from independent copies retains the source qualification “where possible”.

## Editorial verification

- Relationships and Record URIs remain anchored to stable identities rather than provider locations.
- Visible handles may change without changing the underlying Relay Identity.
- Provider-specific handle limitations are disclosed without weakening Relay Identifier continuity.
- Non-cooperative migration remains supported through independently held state where feasible.
