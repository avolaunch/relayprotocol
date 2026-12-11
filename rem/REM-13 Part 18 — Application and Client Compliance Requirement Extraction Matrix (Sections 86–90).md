# REM-13 Part 18 — Application and Client Compliance Requirement Extraction Matrix (Sections 86–90)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 86–90 of `design-notes/13-application-and-client-compliance-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-13 sequence from `REM-13-208`.

---

## Extraction scope

This part covers data minimisation, onward-sharing disclosure and responsibility, cross-role data-use separation, Application moderation boundaries and accuracy when hiding valid Records.

Requirement identifiers continue at `REM-13-209`.

---

## REM-13-209 — Application data minimisation

**Source**  
Section 86 recommends retrieving and retaining only data necessary for the Application's function.

**Requirement**  
Applications **SHOULD** retrieve and retain only the data necessary for their function.

**Classification**  
Data minimisation; retrieval; retention; functional necessity; recommendation.

---

## REM-13-210 — No unrelated private-collection synchronisation from broad access

**Source**  
Section 86 recommends against synchronising unrelated private collections merely because broader access is available.

**Requirement**  
A Client **SHOULD NOT** synchronise unrelated private collections merely because broader access is available.

**Classification**  
Data minimisation; private collection; broad access; synchronisation; recommendation.

---

## REM-13-211 — Onward-sharing disclosure

**Source**  
Section 87 lists onward-sharing recipients Applications must disclose.

**Requirement**  
Applications **MUST** disclose onward sharing to:

1. processors;
2. analytics services;
3. model providers;
4. advertisers;
5. affiliates;
6. storage providers; and
7. human reviewers.

**Classification**  
Onward sharing; processor; analytics; model provider; advertiser; affiliate; storage; human review; disclosure.

---

## REM-13-212 — Responsibility for delegated processing scope

**Source**  
Section 87 states that the Application remains responsible for ensuring delegated processing stays within approved scope.

**Requirement**  
An Application **MUST** remain responsible for ensuring that delegated processing remains within the approved scope.

**Classification**  
Onward sharing; delegated processing; approved scope; retained responsibility.

---

## REM-13-213 — No cross-role use without valid authority

**Source**  
Section 88 prohibits a company operating an Application and another Relay role from using Application-authorised data for the other role without valid authority.

**Requirement**  
A company operating both an Application and another Relay role **MUST NOT** use Application-authorised data for the other role without valid authority.

**Classification**  
Role separation; Application-authorised data; cross-role use; valid authority; prohibition.

---

## REM-13-214 — Cross-role data-use examples are non-normative

**Source**  
Section 88 illustrates prohibited cross-role uses.

**Requirement**  
**Non-normative Examples:** cross-role use may include publishing-Client data used by an Indexer, private editor content used by an AI trainer or social-Client Relationships used by an advertising profile service.

**Classification**  
Non-normative; role separation; Indexer; AI trainer; advertising profile.

---

## REM-13-215 — Application display choice

**Source**  
Section 89 permits an Application to decide which Records it displays.

**Requirement**  
An Application **MAY** decide which Records it displays.

**Classification**  
Application moderation; Record display; permission.

---

## REM-13-216 — Permitted Application moderation actions

**Source**  
Section 89 lists moderation and presentation actions an Application may take.

**Requirement**  
An Application **MAY**:

1. hide content;
2. apply labels;
3. rank content;
4. block identities;
5. restrict participation; and
6. enforce community standards.

**Classification**  
Application moderation; hide; label; rank; block; participation; community standard; permission.

---

## REM-13-217 — Application moderation distinctions

**Source**  
Section 89 lists protocol and Provider actions from which Application moderation must remain distinct.

**Requirement**  
An Application **MUST** distinguish Application moderation from:

1. canonical deletion;
2. Repository invalidity;
3. Identity termination; and
4. Provider suspension.

**Classification**  
Application moderation; canonical deletion; Repository validity; Identity termination; Provider suspension.

---

## REM-13-218 — No false non-existence claim for hidden valid Record

**Source**  
Section 90 recommends against falsely stating that a hidden valid Record does not exist.

**Requirement**  
If an Application hides a valid Record, it **SHOULD NOT** falsely state that the Record does not exist.

**Classification**  
Hidden Record; validity; existence claim; accuracy; recommendation.

---

## REM-13-219 — Accurate hidden-Record status is non-normative example

**Source**  
Section 90 provides a more accurate possible status where disclosure is appropriate.

**Requirement**  
**Non-normative Example:** where disclosure is appropriate, an Application may state that a Record is not displayed under the Application's policy.

**Classification**  
Non-normative; hidden Record; policy status; disclosure qualification.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 86–90; Section 91 and later source-preservation requirements are excluded.
- Cross-role examples and hidden-Record status wording remain non-normative.
- No minimum dataset, onward-sharing ontology, moderation policy, label system or required interface wording is selected.

## Numbering verification

- Previous endpoint: `REM-13-208`.
- Current range: `REM-13-209` through `REM-13-219`.
- Eleven identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All seven onward-sharing recipients, three cross-role examples, six moderation actions and four moderation distinctions remain represented.
- Display policy remains separate from canonical deletion, validity, termination and suspension.

## Normative-language verification

- Data minimisation retains SHOULD strength.
- Unrelated private synchronisation retains SHOULD NOT strength and the broad-access qualification.
- Onward-sharing disclosure and delegated-scope responsibility remain mandatory.
- Cross-role use requires valid authority.
- Moderation and display actions remain permitted.
- Hidden-Record accuracy retains SHOULD NOT strength.

## Non-normative verification

- Cross-role and status examples generate no exhaustive prohibited-use list or required interface phrase.

## Editorial verification

- Application-authorised data remains bounded across company roles.
- Hidden status wording remains conditional on appropriate disclosure.
- A valid hidden Record is not falsely represented as nonexistent.
