# REM-09 Part 18 — Schema and Interoperability Requirement Extraction Matrix (Sections 86–90)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 86–90 of `design-notes/09-schema-and-interoperability-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-09 sequence from `REM-09-308`.

---

## Extraction scope

This part covers Sections 86–90: localisation, accessibility, deletion, historical versions and Record transfer.

Requirement identifiers continue at `REM-09-309`.

---

## REM-09-309 — Localisation support

**Source**  
Section 86 states that Schemas should support five named localisation capabilities.

**Requirement**  
Relay Schemas SHOULD support localisation through language tags, translated fields, directionality, locale-sensitive formatting and alternative text.

**Classification**  
Localisation; Schema capability; recommendation.

---

## REM-09-310 — No English or left-to-right assumption

**Source**  
Section 86: “Applications must not assume all content is English or left-to-right.”

**Requirement**  
Applications MUST NOT assume that all content is English or left-to-right.

**Classification**  
Localisation; language and directionality; Application prohibition.

---

## REM-09-311 — Accessibility metadata support

**Source**  
Section 87 states that Schemas involving visual or audio media should support accessibility metadata where appropriate.

**Requirement**  
Schemas involving visual or audio media SHOULD support accessibility metadata where appropriate.

**Classification**  
Accessibility; media Schema; qualified recommendation.

---

## REM-09-312 — Accessibility fields are non-normative examples

**Source**  
Section 87 lists alternative text, captions, transcripts, content warnings, language and reading order.

**Requirement**  
**Non-normative Examples:** accessibility metadata may include alternative text, captions, transcripts, content warnings, language or reading order.

**Classification**  
Non-normative; illustrative accessibility fields; media Schema.

---

## REM-09-313 — Portable accessibility fields

**Source**  
Section 87: “Accessibility fields should remain portable rather than trapped inside one application.”

**Requirement**  
Accessibility fields SHOULD remain portable rather than trapped inside one Application.

**Classification**  
Accessibility; field portability; Application independence.

---

## REM-09-314 — Schema deletion semantics

**Source**  
Section 88 states that Schemas should define five named deletion properties.

**Requirement**  
Relay Schemas SHOULD define whether deletion is allowed, whether tombstones are required, whether restoration is allowed, whether Records must instead be revoked and the minimum retained metadata.

**Classification**  
Schema deletion; lifecycle semantics; recommendation.

---

## REM-09-315 — Credential revocation example is non-normative

**Source**  
Section 88 states that an immutable credential may use revocation rather than deletion.

**Requirement**  
**Non-normative Example:** an immutable credential may use revocation rather than deletion.

**Classification**  
Non-normative; credential lifecycle; revocation.

---

## REM-09-316 — Post deletion example is non-normative

**Source**  
Section 88 states that a normal post may support deletion and restoration.

**Requirement**  
**Non-normative Example:** a normal post may support deletion and restoration.

**Classification**  
Non-normative; post lifecycle; deletion and restoration.

---

## REM-09-317 — Historical-version treatment

**Source**  
Section 89 states that Schemas should define five possible treatments of prior versions.

**Requirement**  
Relay Schemas SHOULD define whether prior Record versions are fully retained, hash-retained, non-retrievable, privacy-sensitive or externally archived.

**Classification**  
Historical version; retention treatment; recommendation.

---

## REM-09-318 — Repository retention policy remains applicable

**Source**  
Section 89: “The repository’s broader retention policy still applies.”

**Requirement**  
The Repository's broader retention policy MUST continue to apply to historical Record versions.

**Classification**  
Repository retention; historical version; policy boundary.

---

## REM-09-319 — Controlling-Repository transfer declaration

**Source**  
Section 90 states that a Schema should declare whether a Record may change controlling Repository.

**Requirement**  
A Relay Schema SHOULD declare whether a Record may change its controlling Repository.

**Classification**  
Record transfer; controlling Repository; recommendation.

---

## REM-09-320 — Transfer cases are non-normative examples

**Source**  
Section 90 lists transferable assets, assigned projects, organisational Records and non-transferable personal posts.

**Requirement**  
**Non-normative Examples:** a Schema may describe a transferable asset, assigned project, organisational Record or non-transferable personal post.

**Classification**  
Non-normative; illustrative transfer cases; Record control.

---

## REM-09-321 — Transfer preserves provenance and authority history

**Source**  
Section 90: “Where transfer is permitted, the protocol must preserve provenance and authority history.”

**Requirement**  
Where Record transfer is permitted, the protocol MUST preserve provenance and authority history.

**Classification**  
Record transfer; provenance; authority history.

---

## REM-09-322 — General Record transfer deferral permitted

**Source**  
Section 90: “Relay v0.1 may defer general record transfer.”

**Requirement**  
Relay v0.1 MAY defer general Record transfer.

**Classification**  
v0.1; Record transfer; deferral permission.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 86–90; Section 91 and later Schema-test requirements are excluded.
- Accessibility fields, deletion behaviours and transfer cases remain non-normative examples.

## Numbering verification

- Previous endpoint: `REM-09-308`.
- Current range: `REM-09-309` through `REM-09-322`.
- Fourteen identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All localisation, deletion, historical-version and transfer properties remain represented.
- “Where appropriate” and “where transfer is permitted” remain explicit qualifications.

## Normative-language verification

- Localisation, accessibility and lifecycle declarations retain recommendation strength.
- English and left-to-right assumptions remain prohibited.
- Repository retention policy remains applicable.
- Transfer preserves provenance and authority history.
- General v0.1 transfer may be deferred.

## Non-normative verification

- No accessibility vocabulary, deletion policy, historical-retention policy or transfer-class vocabulary is standardised.

## Editorial verification

- Accessibility metadata remains portable.
- Schema deletion rules coexist with broader Repository retention.
- Record transfer does not erase provenance or authority history.
