# REM-13 Part 10 — Application and Client Compliance Requirement Extraction Matrix (Sections 46–50)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 46–50 of `design-notes/13-application-and-client-compliance-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-13 sequence from `REM-13-125`.

---

## Extraction scope

This part covers hidden behavioural profiles, portable Relationships, derived Relationship counters, Relationship ownership and the scope of blocks and mutes.

Requirement identifiers continue at `REM-13-126`.

---

## REM-13-126 — No undisclosed persistent behavioural profiles

**Source**  
Section 46 prohibits undisclosed persistent behavioural profiles created from Relay data.

**Requirement**  
An Application **MUST NOT** create undisclosed persistent behavioural profiles from Relay data.

**Classification**  
Behavioural profile; Relay data; persistence; disclosure; prohibition.

---

## REM-13-127 — Inferred-profile disclosure and authority

**Source**  
Section 46 requires disclosure and authority where required for listed inferred-profile categories.

**Requirement**  
Where an Application creates interest profiles, risk scores, inferred identity traits, advertising segments or commercial audience categories, it **MUST** disclose the processing and **MUST** obtain authority where required.

**Classification**  
Inferred profile; interest; risk; identity trait; advertising; audience; disclosure; authority qualification.

---

## REM-13-128 — No user-authored canonical status without explicit acceptance

**Source**  
Section 46 prohibits presenting inferred profiles as user-authored canonical Relay Records unless explicitly accepted.

**Requirement**  
An inferred profile **MUST NOT** be presented as a user-authored canonical Relay Record unless the user explicitly accepts it as such.

**Classification**  
Inferred profile; user authorship; canonical Record; explicit acceptance; prohibition and exception.

---

## REM-13-129 — Relationship Records for replacement-surviving Relationships

**Source**  
Section 47 requires Relay Relationship Records when a Relationship is intended to survive Application replacement.

**Requirement**  
An Application creating a Relationship **MUST** use Relay Relationship Records where the Relationship is intended to survive Application replacement.

**Classification**  
Relationship portability; Relationship Record; Application replacement; conditional requirement.

---

## REM-13-130 — Portable-Relationship examples are non-normative

**Source**  
Section 47 lists examples of Relationships that may be intended to survive replacement.

**Requirement**  
**Non-normative Examples:** portable Relationships may include follows, subscriptions, collaborators, memberships or endorsements.

**Classification**  
Non-normative; Relationship; portability; illustrative type.

---

## REM-13-131 — No private operational Relationship presented as Relay Relationship

**Source**  
Section 47 prohibits keeping an operational Relationship solely in a private database while presenting it as a Relay Relationship.

**Requirement**  
An Application **MUST NOT** keep an operational Relationship solely in its private database while presenting it as a Relay Relationship.

**Classification**  
Relationship portability; private database; Relay Relationship; prohibition.

---

## REM-13-132 — Relationship counts are derived values

**Source**  
Section 48 states that follower, reaction and membership counts are derived values.

**Requirement**  
Follower, reaction and membership counts **MUST** be treated as derived values.

**Classification**  
Relationship counter; follower; reaction; membership; derived value.

---

## REM-13-133 — Count is not the canonical Relationship graph

**Source**  
Section 48 prohibits treating a count as the canonical Relationship graph.

**Requirement**  
An Application **MUST NOT** treat a Relationship count as the canonical Relationship graph.

**Classification**  
Relationship counter; canonical graph; prohibition.

---

## REM-13-134 — No universal-precision implication for incomplete counts

**Source**  
Section 48 recommends against implying universal precision where a count is incomplete or index-dependent.

**Requirement**  
Where a Relationship count is incomplete or index-dependent, an Application interface **SHOULD NOT** imply universal precision.

**Classification**  
Relationship counter; incomplete data; index dependency; precision claim; recommendation.

---

## REM-13-135 — No Application ownership from introducing identities

**Source**  
Section 49 states that an Application introducing two identities does not own their Relationship.

**Requirement**  
An Application **MUST NOT** acquire ownership of a Relationship merely because it introduces the participating identities.

**Classification**  
Relationship ownership; identity introduction; prohibition.

---

## REM-13-136 — Application Relationship presentation and community actions

**Source**  
Section 49 lists actions an Application may take concerning a Relationship.

**Requirement**  
An Application **MAY**:

1. render the connection;
2. facilitate the request;
3. apply community rules; and
4. choose not to display the Relationship.

**Classification**  
Relationship; rendering; facilitation; community rule; display; permission.

---

## REM-13-137 — No blocking authorised canonical Relationship access

**Source**  
Section 49 prohibits preventing compatible Clients from reading an authorised canonical Relationship Record.

**Requirement**  
An Application **MUST NOT** prevent compatible Clients from reading the canonical Relationship Record where authorised.

**Classification**  
Relationship Record; compatible Client; authorised access; prohibition.

---

## REM-13-138 — Permitted block and mute models

**Source**  
Section 50 permits blocks and mutes to use three state models.

**Requirement**  
Blocks and mutes **MAY** be represented as:

1. canonical private Relay Records;
2. portable preference Records; or
3. Application-local settings.

**Classification**  
Block; mute; private Record; portable preference; local setting; permission.

---

## REM-13-139 — Block and mute model disclosure

**Source**  
Section 50 requires the Application to disclose which block or mute model applies.

**Requirement**  
An Application **MUST** disclose which model applies to a block or mute.

**Classification**  
Block; mute; state model; disclosure.

---

## REM-13-140 — No assumption of cross-Client local-block effect

**Source**  
Section 50 states that a user should not assume an Application-local block applies automatically across all Relay Clients.

**Requirement**  
A user **SHOULD NOT** be led to assume that an Application-local block automatically applies across all Relay Clients.

**Classification**  
Application-local block; Relay Client; cross-Client scope; user expectation.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 46–50; Section 51 and later Event-subscription requirements are excluded.
- Relationship-type examples remain non-normative.
- No behavioural-profile taxonomy, consent mechanism, Relationship Schema, counter algorithm or block/mute representation is selected.

## Numbering verification

- Previous endpoint: `REM-13-125`.
- Current range: `REM-13-126` through `REM-13-140`.
- Fifteen identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All five inferred-profile categories, five illustrative Relationship types, three count categories, four permitted Relationship actions and three block/mute models remain represented.
- Relationship Records, counters, ownership and display policy remain distinct.

## Normative-language verification

- Persistent behavioural profiling requires disclosure and authority where required.
- User-authored canonical status retains the explicit-acceptance exception.
- Relationship portability remains conditional on intended survival across replacement.
- Derived counts do not become canonical graphs.
- Incomplete-count presentation retains SHOULD NOT strength.
- Application-local blocks do not imply automatic cross-Client effect.

## Non-normative verification

- Relationship examples generate no mandatory Relationship vocabulary or Schema.

## Editorial verification

- “Where required” remains attached to inferred-profile authority.
- “Where authorised” remains attached to canonical Relationship access.
- Community rules and display choices remain permitted without creating Relationship ownership.
