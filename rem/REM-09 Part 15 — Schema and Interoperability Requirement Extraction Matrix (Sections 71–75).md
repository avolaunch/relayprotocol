# REM-09 Part 15 — Schema and Interoperability Requirement Extraction Matrix (Sections 71–75)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 71–75 of `design-notes/09-schema-and-interoperability-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-09 sequence from `REM-09-259`.

---

## Extraction scope

This part covers Sections 71–75: canonical versus derived translation, Interoperability Profiles, profile compliance, Schema negotiation and write-format selection.

Requirement identifiers continue at `REM-09-260`.

---

## REM-09-260 — Translation representation forms

**Source**  
Section 71 states that a translated representation may be a temporary projection, cached derived Record or canonical converted Record.

**Requirement**  
A translated representation MAY be a temporary projection, cached derived Record or canonical converted Record.

**Classification**  
Translation output; representation form; permission.

---

## REM-09-261 — Temporary projection remains outside Repository

**Source**  
Section 71 defines a temporary projection as display-only and states that it does not enter the Repository.

**Requirement**  
A temporary translation projection MUST be used only for display and MUST NOT enter the Repository.

**Classification**  
Temporary projection; display; Repository exclusion.

---

## REM-09-262 — Cached derived Record

**Source**  
Section 71 defines a cached derived Record as stored for performance with provenance.

**Requirement**  
A cached derived Record MAY be stored for performance and MUST retain provenance.

**Classification**  
Derived Record; performance cache; provenance requirement.

---

## REM-09-263 — Controller acceptance of canonical converted Record

**Source**  
Section 71 defines a canonical converted Record as explicitly accepted into the Repository by the Controller.

**Requirement**  
A canonical converted Record MUST be explicitly accepted into the Repository by the Controller.

**Classification**  
Canonical conversion; Controller acceptance; Repository entry.

---

## REM-09-264 — Only canonical conversion enters canonical history

**Source**  
Section 71: “Only the third becomes part of canonical repository history.”

**Requirement**  
Only a Controller-accepted canonical converted Record MAY become part of canonical Repository history.

**Classification**  
Canonical history; translated representation; authority boundary.

---

## REM-09-265 — Interoperability Profile permitted

**Source**  
Section 72: “A group of schemas may form an Interoperability Profile.”

**Requirement**  
A group of Schemas MAY form an Interoperability Profile.

**Classification**  
Interoperability Profile; Schema group; permission.

---

## REM-09-266 — Social-profile example is non-normative

**Source**  
Section 72 illustrates a Relay Social Profile requiring profile, post, follow, reply, reaction and media support.

**Requirement**  
**Non-normative Example:** a social Interoperability Profile may require support for profile, post, follow, reply, reaction and media Schemas.

**Classification**  
Non-normative; illustrative profile; social Schemas.

---

## REM-09-267 — Profile support requirements permitted

**Source**  
Section 72 states that an Interoperability Profile may require support for a group of Schemas.

**Requirement**  
An Interoperability Profile MAY require support for specified Schemas.

**Classification**  
Interoperability Profile; required Schema support; permission.

---

## REM-09-268 — Professional-profile example is non-normative

**Source**  
Section 72 illustrates a professional profile with profile, project, credential-reference, organisation-membership and article Schemas.

**Requirement**  
**Non-normative Example:** a professional Interoperability Profile may include profile, project, credential-reference, organisation-membership and article Schemas.

**Classification**  
Non-normative; illustrative profile; professional Schemas.

---

## REM-09-269 — Profile compatibility benefit is non-normative

**Source**  
Section 72 explains that Profiles help Applications declare meaningful compatibility without supporting every Relay Schema.

**Requirement**  
**Non-normative Rationale:** Interoperability Profiles can help Applications declare meaningful compatibility without supporting every Relay Schema.

**Classification**  
Non-normative; profile rationale; compatibility declaration.

---

## REM-09-270 — Interoperability Profile compliance declaration

**Source**  
Section 73 states that an Application claiming Profile compliance must identify five named categories.

**Requirement**  
An Application claiming compliance with an Interoperability Profile MUST identify its supported Schemas, support level, protocol version, known limitations and unsupported optional features.

**Classification**  
Profile compliance; Application claim; mandatory disclosure.

---

## REM-09-271 — Plain-text import does not establish full compatibility

**Source**  
Section 73: “A provider or application must not claim full compatibility merely because it can import plain text.”

**Requirement**  
A Provider or Application MUST NOT claim full compatibility merely because it can import plain text.

**Classification**  
Compatibility claim; plain-text import; prohibition.

---

## REM-09-272 — Shared-format negotiation permitted

**Source**  
Section 74: “When two applications interact, they may negotiate shared formats.”

**Requirement**  
When two Applications interact, they MAY negotiate shared Schema formats.

**Classification**  
Schema negotiation; shared format; permission.

---

## REM-09-273 — Schema-negotiation example is non-normative

**Source**  
Section 74 illustrates two Applications selecting post v1 as their shared format.

**Requirement**  
**Non-normative Example:** Applications supporting different post-Schema versions may negotiate an older mutually supported version.

**Classification**  
Non-normative; illustrative negotiation; shared version.

---

## REM-09-274 — No lossy downgrade without approval

**Source**  
Section 74: “The negotiation must not downgrade a record in a way that loses information without approval.”

**Requirement**  
Schema negotiation MUST NOT downgrade a Record in a way that loses information without approval.

**Classification**  
Schema negotiation; lossy downgrade; approval requirement.

---

## REM-09-275 — New-Record write-format selection

**Source**  
Section 75 states that an Application creating a new Record should choose a Schema supported by four named parties or preferences.

**Requirement**  
An Application creating a new Record SHOULD choose a Schema supported by the Repository, the Application, expected interoperating clients and the user's selected compatibility preference.

**Classification**  
Write-format selection; ecosystem support; user preference.

---

## REM-09-276 — Latest-Schema limitation is non-normative analysis

**Source**  
Section 75 explains that the latest Schema is not always the best choice when ecosystem support is limited.

**Requirement**  
**Non-normative Guidance:** the latest Schema may not be the best write-format choice when ecosystem support is limited.

**Classification**  
Non-normative; write-format guidance; ecosystem compatibility.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 71–75; Section 76 and later read-fallback requirements are excluded.
- Interoperability Profile contents, negotiation and latest-Schema guidance remain non-normative examples or rationale where presented illustratively.

## Numbering verification

- Previous endpoint: `REM-09-259`.
- Current range: `REM-09-260` through `REM-09-276`.
- Seventeen identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- Temporary, cached-derived and canonical-converted outputs remain independently traceable.
- All five Profile-compliance disclosure categories and four write-format inputs remain represented.

## Normative-language verification

- Translation forms, Profiles, Profile requirements and negotiation remain permissions.
- Temporary projections stay outside the Repository.
- Cached derived Records retain provenance.
- Canonical conversion requires Controller acceptance.
- Lossy downgrade requires approval.

## Non-normative verification

- No Profile vocabulary, Schema bundle, negotiation algorithm or preferred latest-version rule is standardised.

## Editorial verification

- Only Controller-accepted conversion enters canonical history.
- Plain-text import does not establish full compatibility.
- Write-format selection accounts for Repository, Application, client and user preference.
