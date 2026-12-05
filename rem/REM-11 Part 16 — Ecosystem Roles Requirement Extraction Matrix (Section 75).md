# REM-11 Part 16 — Ecosystem Roles Requirement Extraction Matrix (Section 75)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Section 75 of `design-notes/11-ecosystem-roles.md`.

The authoritative design source remains the sole normative source. This part continues the REM-11 sequence from `REM-11-274`.

---

## Extraction scope

This part covers the multi-role company compliance scenario.

Requirement identifiers continue at `REM-11-275`.

---

## REM-11-275 — Scenario actors and values are non-normative

**Source**  
Section 75 uses Company A, Alice, named services and literal Permission strings as a compliance fixture.

**Requirement**  
**Non-normative Compliance Fixture:** Company A, Alice, Provider A, Provider B, Social Application A, Resolver A, Public Indexer A, AI Service A and the literal Permission strings are illustrative actors and values.

**Classification**  
Non-normative; compliance fixture; illustrative actors and values.

---

## REM-11-276 — Hosting-role capabilities

**Source**  
Section 75 states which hosting actions Provider A can perform.

**Requirement**  
A Provider operating the hosting role **MAY** validate Commits, serve Records, create exports and support migration.

**Classification**  
Compliance scenario; Provider; hosting capabilities.

---

## REM-11-277 — Hosting does not grant AI-training authority

**Source**  
Section 75 states that Provider A cannot use private Records for AI training merely because it stores them.

**Requirement**  
A Provider **MUST NOT** use hosted private Records for AI training merely because it stores them.

**Classification**  
Compliance scenario; Provider; AI training prohibition.

---

## REM-11-278 — Application Permission Request is non-normative example

**Source**  
Section 75 illustrates a Social Application requesting four scopes.

**Requirement**  
**Non-normative Example:** an Application may request permission to read a public profile, read posts, create posts and subscribe to post Events.

**Classification**  
Non-normative; compliance fixture; Permission Request.

---

## REM-11-279 — Application action within approved Grant

**Source**  
Section 75 states that the Application may act within Alice's approved Grant.

**Requirement**  
An Application **MAY** act only within its approved Permission Grant.

**Classification**  
Compliance scenario; Application; approved Grant.

---

## REM-11-280 — Shared ownership does not remove Grant requirement

**Source**  
Section 75 states that shared corporate ownership between Application and Provider does not remove the need for a Grant.

**Requirement**  
Shared corporate ownership between an Application and Provider **MUST NOT** remove the requirement for a valid Permission Grant.

**Classification**  
Compliance scenario; shared ownership; Grant requirement.

---

## REM-11-281 — Resolver returns signed Identity Document

**Source**  
Section 75 states that Resolver A resolves the Relay Identifier and returns the signed Identity Document.

**Requirement**  
A Resolver **MUST** resolve a Relay Identifier to the current signed Identity Document.

**Classification**  
Compliance scenario; Resolver; signed Identity Document.

---

## REM-11-282 — Resolver cross-Provider operation

**Source**  
Section 75 states that Resolver A also resolves identities hosted by Provider B.

**Requirement**  
A Resolver **MUST** resolve supported identities hosted by other Providers.

**Classification**  
Compliance scenario; Resolver; cross-Provider interoperability.

---

## REM-11-283 — Resolver migration accuracy

**Source**  
Section 75 states that Resolver A cannot falsely return Provider A after migration.

**Requirement**  
After migration, a Resolver **MUST NOT** falsely return the source Provider as current.

**Classification**  
Compliance scenario; Resolver; migration accuracy.

---

## REM-11-284 — Public Indexer scope

**Source**  
Section 75 states that Public Indexer A indexes Alice's public posts.

**Requirement**  
An Indexer **MAY** index public Records.

**Classification**  
Compliance scenario; Indexer; public scope.

---

## REM-11-285 — No private-draft indexing

**Source**  
Section 75 states that Public Indexer A may not index private drafts.

**Requirement**  
An Indexer **MUST NOT** index private Records without authority.

**Classification**  
Compliance scenario; Indexer; private scope.

---

## REM-11-286 — Indexer deletion processing

**Source**  
Section 75 states that the Indexer processes a deletion Event and updates its index.

**Requirement**  
When a source Repository deletes an indexed public Record, the Indexer **MUST** process the deletion Event and update its index.

**Classification**  
Compliance scenario; Indexer; deletion propagation.

---

## REM-11-287 — AI feature request is non-normative example

**Source**  
Section 75 illustrates a separately requested AI-summary scope and restrictions.

**Requirement**  
**Non-normative Example:** an optional AI summary feature may request selected-post inference with no general model training, no human review and temporary processing only.

**Classification**  
Non-normative; compliance fixture; AI Permission Request.

---

## REM-11-288 — AI summary production within approval

**Source**  
Section 75 states that AI Service A may produce the summary after approval.

**Requirement**  
An AI Service **MAY** produce an output only within its approved processing scope.

**Classification**  
Compliance scenario; AI Service; approved scope.

---

## REM-11-289 — No AI general training outside approval

**Source**  
Section 75 states that AI Service A may not use Alice's posts for general training.

**Requirement**  
An AI Service **MUST NOT** use authorised Records for general model training without separate authority.

**Classification**  
Compliance scenario; AI Service; general training prohibition.

---

## REM-11-290 — Source Provider stops canonical writes

**Source**  
Section 75 states that Provider A stops canonical writes after cutover.

**Requirement**  
The source Provider **MUST** stop canonical writes after migration cutover.

**Classification**  
Compliance scenario; migration; canonical-write termination.

---

## REM-11-291 — Application continuity after migration

**Source**  
Section 75 states that the Application may remain connected if its Grant continues.

**Requirement**  
An Application **MAY** remain connected after migration if its Permission Grant continues.

**Classification**  
Compliance scenario; Application; migration continuity.

---

## REM-11-292 — Public Indexer continuity after migration

**Source**  
Section 75 states that the Indexer continues indexing public Records from Provider B.

**Requirement**  
An Indexer **MAY** continue indexing public Records from the destination Provider after migration.

**Classification**  
Compliance scenario; Indexer; migration continuity.

---

## REM-11-293 — Resolver destination update

**Source**  
Section 75 states that Resolver A returns Provider B as current after migration.

**Requirement**  
After migration, a Resolver **MUST** return the destination Provider as current when designated by valid identity authority.

**Classification**  
Compliance scenario; Resolver; destination Provider.

---

## REM-11-294 — Shared-owner roles remain separate

**Source**  
Section 75 states that roles remain operationally separate despite shared corporate ownership.

**Requirement**  
Roles **MUST** remain operationally separate despite shared corporate ownership.

**Classification**  
Compliance scenario; combined roles; operational separation.

---

## REM-11-295 — Compliance-scenario boundary condition

**Source**  
Section 75 states that maintaining the described boundaries satisfies the basic Ecosystem Roles objective.

**Requirement**  
A system claiming compliance with the basic Ecosystem Roles objective **MUST** maintain the authority, Permission, privacy, migration and role-separation boundaries demonstrated by the scenario.

**Classification**  
Compliance scenario; objective; boundary condition.

---

# Editorial QA record

## Scope verification

- Source content is limited to Section 75; Section 76 and later open design questions are excluded.
- Literal actors, service names and Permission strings remain non-normative.
- No corporate structure, Permission encoding, AI system, migration mechanism or index implementation is selected.

## Numbering verification

- Previous endpoint: `REM-11-274`.
- Current range: `REM-11-275` through `REM-11-295`.
- Twenty-one identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- Hosting, Application, Resolver, Indexer, AI and migration boundaries remain independently traceable.
- Scenario permissions remain separate from their prohibitions and conditions.

## Normative-language verification

- Hosting does not create AI-training authority.
- Shared ownership does not remove Permission Grant requirements.
- Cross-Provider Resolution and post-migration accuracy remain mandatory.
- Indexing remains public or authorised and processes deletion.
- AI processing remains approved-scope and purpose limited.
- Source canonical writes end at cutover.
- Continued Application access remains conditional on Grant continuity.

## Non-normative verification

- Company, person, Provider, Application, Resolver, Indexer and AI Service names remain illustrative.
- Literal Permission and AI-request strings generate no fixed encoding or mandatory scope vocabulary.

## Editorial verification

- The scenario's MAY capabilities remain permissions rather than obligations.
- Migration continuity does not weaken destination designation or source-write termination.
- Corporate ownership does not collapse operational role separation.
