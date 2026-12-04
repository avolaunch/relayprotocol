# REM-09 Part 13 — Schema and Interoperability Requirement Extraction Matrix (Sections 61–65)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 61–65 of `design-notes/09-schema-and-interoperability-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-09 sequence from `REM-09-225`.

---

## Extraction scope

This part covers Sections 61–65: enumerated values, unknown enumeration values, Schema Migration, Record conversion and in-place versus new-Record migration.

Requirement identifiers continue at `REM-09-226`.

---

## REM-09-226 — Controlled enumerated values permitted

**Source**  
Section 61: “Schemas may define controlled values.”

**Requirement**  
Relay Schemas MAY define controlled enumerated values.

**Classification**  
Enumerated value; controlled vocabulary; permission.

---

## REM-09-227 — Enumeration values are non-normative examples

**Source**  
Section 61 illustrates public, unlisted, restricted and private values.

**Requirement**  
**Non-normative Examples:** a Schema enumeration may include values such as public, unlisted, restricted or private.

**Classification**  
Non-normative; illustrative enumeration; visibility.

---

## REM-09-228 — Preserve meaning of existing enumeration values

**Source**  
Section 61: “Publishers should avoid changing the meaning of existing values.”

**Requirement**  
Schema Publishers SHOULD avoid changing the meaning of existing enumerated values.

**Classification**  
Enumeration stability; Schema Publisher; recommendation.

---

## REM-09-229 — New-value compatibility handling permitted

**Source**  
Section 61 states that new values may require optional handling, Application fallback behaviour or a compatibility declaration.

**Requirement**  
A new enumerated value MAY require optional handling, Application fallback behaviour or a compatibility declaration.

**Classification**  
Enumeration evolution; fallback; compatibility permission.

---

## REM-09-230 — Unfamiliar enumeration value possible

**Source**  
Section 62: “Applications may encounter an unfamiliar value.”

**Requirement**  
Applications MAY encounter an unfamiliar enumerated value in a Relay Record.

**Classification**  
Unknown enumeration; Application processing; possible condition.

---

## REM-09-231 — Schema-defined enumeration fallback

**Source**  
Section 62: “They should follow schema-defined fallback rules.”

**Requirement**  
Applications encountering an unfamiliar enumerated value SHOULD follow Schema-defined fallback rules.

**Classification**  
Unknown enumeration; fallback rule; Application recommendation.

---

## REM-09-232 — Security-sensitive fallback options are non-normative

**Source**  
Section 62 lists preservation, non-rendering, access denial and upgrade request as safe behaviours for security-sensitive unknown values.

**Requirement**  
**Non-normative Design Options:** safe handling of a security-sensitive unknown value may preserve it, avoid rendering it, deny access or request an upgrade.

**Classification**  
Non-normative; security-sensitive fallback; unknown enumeration.

---

## REM-09-233 — No least-restrictive automatic mapping

**Source**  
Section 62: “It should not automatically map an unknown value to the least restrictive known value.”

**Requirement**  
An Application SHOULD NOT automatically map an unknown enumerated value to the least restrictive known value.

**Classification**  
Unknown enumeration; security fallback; recommendation against permissive mapping.

---

## REM-09-234 — Schema Migration definition

**Source**  
Section 63 defines a Schema Migration as converting a Record from one Schema version to another.

**Requirement**  
A Schema Migration MUST be treated as a conversion of a Record from one Schema version to another.

**Classification**  
Schema Migration; Record conversion; core definition.

---

## REM-09-235 — Schema Migration version example is non-normative

**Source**  
Section 63 illustrates conversion from a v1 project Schema to v2.

**Requirement**  
**Non-normative Example:** a Schema Migration may convert a Record from one major Schema version to a later major version.

**Classification**  
Non-normative; illustrative version conversion; Schema Migration.

---

## REM-09-236 — Schema Migration properties

**Source**  
Section 63 states that a migration may be lossless, lossy, reversible, irreversible, automatic or user-approved.

**Requirement**  
A Schema Migration MAY be lossless, lossy, reversible, irreversible, automatic or user-approved.

**Classification**  
Schema Migration; migration property; permission.

---

## REM-09-237 — Migration property declaration

**Source**  
Section 63: “The migration definition should declare which applies.”

**Requirement**  
A Schema Migration definition SHOULD declare which migration properties apply.

**Classification**  
Migration definition; property declaration; recommendation.

---

## REM-09-238 — Conversion provenance and result material

**Source**  
Section 64 states that a conversion operation should preserve nine named information categories.

**Requirement**  
A Record conversion operation SHOULD preserve the source Record URI, source Schema, source version, conversion tool, conversion time, resulting Record, omitted fields, warnings and provenance.

**Classification**  
Record conversion; provenance; recommended preservation.

---

## REM-09-239 — Original Record availability

**Source**  
Section 64 states that the original Record should remain available unless deletion or replacement is explicitly authorised.

**Requirement**  
The original Record SHOULD remain available after conversion unless its deletion or replacement is explicitly authorised.

**Classification**  
Original Record; conversion; explicit-authorisation exception.

---

## REM-09-240 — In-place Schema upgrade permitted

**Source**  
Section 65 states that a Schema Migration may update the existing logical Record.

**Requirement**  
A Schema Migration MAY update the existing logical Record in place.

**Classification**  
In-place upgrade; logical Record; permission.

---

## REM-09-241 — Record URI continuity for in-place upgrade

**Source**  
Section 65: for an in-place update, “The Record URI remains unchanged.”

**Requirement**  
An in-place Schema upgrade MUST preserve the Record URI.

**Classification**  
In-place upgrade; Record URI; continuity.

---

## REM-09-242 — In-place suitability is non-normative guidance

**Source**  
Section 65 states that in-place migration is suitable where the new Schema represents the same logical object and conversion is safe.

**Requirement**  
**Non-normative Guidance:** an in-place upgrade may be suitable where the new Schema represents the same logical object and conversion is safe.

**Classification**  
Non-normative; in-place suitability; logical continuity.

---

## REM-09-243 — New-Record migration permitted

**Source**  
Section 65 states that a Schema Migration may create a new Record.

**Requirement**  
A Schema Migration MAY create a new Record.

**Classification**  
New-Record migration; Schema conversion; permission.

---

## REM-09-244 — New Record references source Record

**Source**  
Section 65: “The new record references the old record as its source.”

**Requirement**  
A new Record created by Schema Migration MUST reference the old Record as its source.

**Classification**  
Migration provenance; source Record; mandatory reference.

---

## REM-09-245 — New-Record suitability is non-normative guidance

**Source**  
Section 65 states that a new Record is suitable where meaning changes materially or conversion is lossy.

**Requirement**  
**Non-normative Guidance:** a new-Record migration may be suitable where meaning changes materially or conversion is lossy.

**Classification**  
Non-normative; new-Record suitability; lossy conversion.

---

## REM-09-246 — Migration profile selects preferred behaviour

**Source**  
Section 65: “The schema migration profile should specify the preferred behaviour.”

**Requirement**  
A Schema Migration profile SHOULD specify whether in-place upgrade or new-Record creation is preferred.

**Classification**  
Migration profile; conversion mode; recommendation.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 61–65; Section 66 and later automatic-migration requirements are excluded.
- Enumeration values, safe fallbacks, version examples and migration-suitability statements remain non-normative.

## Numbering verification

- Previous endpoint: `REM-09-225`.
- Current range: `REM-09-226` through `REM-09-246`.
- Twenty-one identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All migration properties and all nine conversion-preservation items remain represented.
- The explicit deletion-or-replacement authorisation exception remains preserved.

## Normative-language verification

- Enumeration and migration forms remain permissions.
- Unknown enumeration handling follows Schema-defined fallback rules.
- Least-restrictive automatic mapping remains discouraged.
- In-place upgrades preserve Record URI.
- New Records reference their source Record.

## Non-normative verification

- No enumeration vocabulary, fallback algorithm, migration format or conversion mode is selected.

## Editorial verification

- Enumeration meaning remains stable across evolution.
- Conversion retains provenance and the original Record by default.
- In-place and new-Record migrations remain distinct.
