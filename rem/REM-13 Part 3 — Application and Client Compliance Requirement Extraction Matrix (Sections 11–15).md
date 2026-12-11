# REM-13 Part 3 — Application and Client Compliance Requirement Extraction Matrix (Sections 11–15)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 11–15 of `design-notes/13-application-and-client-compliance-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-13 sequence from `REM-13-040`.

---

## Extraction scope

This part covers concealed canonical substitutes, stable Application Identity, signed and versioned Application Manifests, Manifest accuracy and review or re-authorisation for material changes.

Requirement identifiers continue at `REM-13-041`.

---

## REM-13-041 — No concealed private source of user-created truth

**Source**  
Section 11 prohibits a private internal database from serving as the real source of user-created truth while Relay receives only a reduced or decorative copy.

**Requirement**  
An Application **MUST NOT** maintain a private internal database as the real source of user-created truth while writing only a reduced or decorative copy to Relay.

**Classification**  
Canonical state; internal database; concealed substitute; prohibition.

---

## REM-13-042 — Prohibited reduced-copy patterns

**Source**  
Section 11 lists prohibited examples of concealed canonical substitution.

**Requirement**  
An Application **MUST NOT** conceal materially complete user-created state through patterns such as:

1. storing the full article privately while placing only a summary in Relay;
2. storing Relationship membership privately while exporting only follower counts;
3. storing complete design documents privately while writing only preview images; or
4. keeping comments and revisions privately while claiming the Relay post is fully portable.

**Classification**  
Canonical state; reduced Relay copy; prohibited patterns; portability claims.

---

## REM-13-043 — Conditions for a reduced Relay representation

**Source**  
Section 11 permits a reduced Relay representation only under listed conditions.

**Requirement**  
A reduced Relay representation **MAY** be used only where:

1. the limitation is inherent to the feature;
2. the user is informed;
3. the Application identifies what is non-portable;
4. the Application offers export where practical; and
5. the Application does not falsely claim full Relay compatibility for that feature.

**Classification**  
Reduced representation; portability limitation; disclosure; qualified permission.

---

## REM-13-044 — Stable Application Identity for non-public access

**Source**  
Section 12 requires every Application requesting non-public access to have a stable Application Identity.

**Requirement**  
Every Application requesting non-public access **MUST** have a stable Application Identity.

**Classification**  
Application Identity; non-public access; stability.

---

## REM-13-045 — Application Identity distinctions

**Source**  
Section 12 lists concepts from which an Application Identity must remain distinguishable.

**Requirement**  
An Application Identity **MUST** remain distinguishable from:

1. visible product name;
2. company name;
3. domain;
4. installation;
5. software version;
6. OAuth client identifier; and
7. internal account identifier.

**Classification**  
Application Identity; terminology; required distinctions.

---

## REM-13-046 — Branding and infrastructure change continuity

**Source**  
Section 12 states that a branding or infrastructure change does not necessarily create a new Application Identity.

**Requirement**  
A branding or infrastructure change **MUST NOT** automatically be treated as creating a new Application Identity.

**Classification**  
Application Identity; branding; infrastructure; continuity qualification.

---

## REM-13-047 — Controller or material-trust change response

**Source**  
Section 12 states that a Controller change or material trust change may require a new identity or re-authorisation.

**Requirement**  
A change of Application Controller or a material trust change **MAY** require a new Application Identity or re-authorisation.

**Classification**  
Application Identity; Controller change; trust change; re-authorisation; permission.

---

## REM-13-048 — Signed versioned Application Manifest

**Source**  
Section 13 requires a compliant Application to publish a signed, versioned Application Manifest.

**Requirement**  
A compliant Application **MUST** publish a signed, versioned Application Manifest.

**Classification**  
Application Manifest; publication; signature; versioning.

---

## REM-13-049 — Recommended Application Manifest contents

**Source**  
Section 13 lists information the Application Manifest should include.

**Requirement**  
An Application Manifest **SHOULD** include:

1. Application Identity;
2. visible name;
3. accountable operator;
4. verified domains;
5. Application category;
6. protocol versions;
7. redirect locations;
8. public keys;
9. supported Schemas;
10. support levels;
11. requested capability catalogue;
12. data-retention practices;
13. onward-sharing practices;
14. AI usage;
15. background operation;
16. sub-processors;
17. security contact;
18. incident endpoint;
19. Manifest version; and
20. signature.

**Classification**  
Application Manifest; recommended contents; disclosure.

---

## REM-13-050 — Manifest behaviour accuracy

**Source**  
Section 14 requires the Application Manifest to describe current behaviour accurately.

**Requirement**  
The Application Manifest **MUST** accurately describe current Application behaviour.

**Classification**  
Application Manifest; accuracy; current behaviour.

---

## REM-13-051 — Prohibited inaccurate Manifest behaviour

**Source**  
Section 14 lists behaviour the Application must not misrepresent or omit.

**Requirement**  
An Application **MUST NOT**:

1. request one purpose while performing another;
2. omit a material sub-processor;
3. declare temporary retention while retaining indefinitely;
4. declare no AI training while conducting model training;
5. describe background access as session-only; or
6. claim full Schema support where only partial rendering exists.

**Classification**  
Application Manifest; purpose; sub-processors; retention; AI; background access; Schema support; prohibition.

---

## REM-13-052 — New Manifest version for material changes

**Source**  
Section 14 requires a new Manifest version for material changes.

**Requirement**  
A material Application change **MUST** produce a new Application Manifest version.

**Classification**  
Application Manifest; material change; versioning.

---

## REM-13-053 — User review or re-authorisation for material changes

**Source**  
Section 15 lists changes that should normally require user review or re-authorisation.

**Requirement**  
The following changes **SHOULD** normally require user review or re-authorisation:

1. expanded data access;
2. new write capabilities;
3. new deletion capabilities;
4. general model training;
5. new human review;
6. onward sharing;
7. new background access;
8. changed Application Controller;
9. materially longer retention;
10. new private-data categories; or
11. added high-authority operations.

**Classification**  
Material change; user review; re-authorisation; recommendation.

---

## REM-13-054 — No renewed approval requirement for non-material changes

**Source**  
Section 15 states that cosmetic or non-material changes need not require renewed approval.

**Requirement**  
Cosmetic or non-material changes **MUST NOT** be required to trigger renewed approval merely because a Manifest version changes.

**Classification**  
Non-material change; renewed approval; limitation.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 11–15; Section 16 and later Permission-request requirements are excluded.
- Prohibited reduced-copy patterns remain examples of the governing concealed-substitute prohibition rather than a complete feature taxonomy.
- No Application Identity syntax, Manifest encoding, signing algorithm, re-authorisation mechanism or materiality threshold is selected.

## Numbering verification

- Previous endpoint: `REM-13-040`.
- Current range: `REM-13-041` through `REM-13-054`.
- Fourteen identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All five reduced-representation conditions, seven Application Identity distinctions, twenty recommended Manifest fields, six prohibited Manifest inaccuracies and eleven material-change categories remain represented.
- Manifest publication, contents, accuracy, prohibited behaviour and versioning remain separate requirements.

## Normative-language verification

- Concealed canonical substitution remains prohibited.
- Reduced representations remain permitted only when every source condition is satisfied.
- Stable Application Identity remains limited to Applications requesting non-public access.
- Manifest contents retain SHOULD strength.
- User review or re-authorisation retains SHOULD strength and the “normally” qualification.
- Cosmetic and non-material changes do not automatically trigger renewed approval.

## Non-normative verification

- Prohibited reduced-copy patterns do not select a universal feature model or imply that unlisted concealment is permitted.

## Editorial verification

- Application Identity continuity does not suppress the possible need for a new identity or re-authorisation after Controller or material trust change.
- “Where practical” remains attached to reduced-representation export.
- Full Schema support remains distinct from partial rendering.
- Material Manifest changes remain distinct from cosmetic or non-material changes.
