# REM-12 Part 21 — Provider Compliance Requirement Extraction Matrix (Sections 101–105)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 101–105 of `design-notes/12-provider-compliance-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-12 sequence from `REM-12-209`.

---

## Extraction scope

This part extracts all twenty Provider compliance invariants in Section 101. Section 102 is a non-normative compliance scenario, and Sections 103–105 are non-compliant examples; they are accounted for without creating duplicate requirements.

Requirement identifiers continue at `REM-12-210`.

---

## REM-12-210 — No Provider ownership from hosting

**Source**  
Section 101 invariant 1 states that hosting a Relay Identity does not give the Provider ownership of it.

**Requirement**  
Hosting a Relay Identity **MUST NOT** give the Provider ownership of that Identity.

**Classification**  
Provider invariant; Relay Identity; hosting; ownership prohibition.

---

## REM-12-211 — Provider replacement with stable Relay Identifier

**Source**  
Section 101 invariant 2 states that a Controller can replace the Provider without changing the Relay Identifier.

**Requirement**  
A Controller **MUST** be able to replace the Provider without changing the Relay Identifier.

**Classification**  
Provider invariant; Controller; Provider replacement; Relay Identifier stability.

---

## REM-12-212 — Migration preserves Repository Identifiers and Record URIs

**Source**  
Section 101 invariant 3 states that migration does not change Repository Identifiers or Record URIs.

**Requirement**  
Migration **MUST NOT** change Repository Identifiers or Record URIs.

**Classification**  
Provider invariant; migration; Repository Identifier; Record URI stability.

---

## REM-12-213 — No default sole Provider root authority

**Source**  
Section 101 invariant 4 states that the Provider does not become the sole root authority by default.

**Requirement**  
A Provider **MUST NOT** become the sole root authority by default.

**Classification**  
Provider invariant; root authority; default authority prohibition.

---

## REM-12-214 — Authorised Commits only alter canonical Repository state

**Source**  
Section 101 invariant 5 states that only authorised Commits alter canonical Repository state.

**Requirement**  
Canonical Repository state **MUST** be altered only by authorised Commits.

**Classification**  
Provider invariant; authorised Commit; canonical Repository state.

---

## REM-12-215 — Unknown valid Schema and extension survival

**Source**  
Section 101 invariant 6 states that unknown valid Schemas and extensions survive storage, export and migration.

**Requirement**  
Unknown valid Schemas and extensions **MUST** survive storage, export and migration.

**Classification**  
Provider invariant; unknown Schema; extension; preservation.

---

## REM-12-216 — Independently readable and verifiable standard export

**Source**  
Section 101 invariant 7 states that a standard export is independently readable and verifiable.

**Requirement**  
A standard Relay export **MUST** be independently readable and verifiable.

**Classification**  
Provider invariant; standard export; independent readability; verification.

---

## REM-12-217 — No export-only operational-migration claim

**Source**  
Section 101 invariant 8 states that an export alone is not represented as completed operational migration.

**Requirement**  
An export alone **MUST NOT** be represented as completed operational migration.

**Classification**  
Provider invariant; export; operational migration; representation prohibition.

---

## REM-12-218 — Canonical writes stop after migration cutover

**Source**  
Section 101 invariant 9 states that the Provider stops canonical writes after migration cutover.

**Requirement**  
A source Provider **MUST** stop canonical writes after migration cutover.

**Classification**  
Provider invariant; source Provider; migration cutover; write cessation.

---

## REM-12-219 — No portable Identity authority from Provider token

**Source**  
Section 101 invariant 10 states that Provider-specific tokens do not constitute portable Identity authority.

**Requirement**  
A Provider-specific token **MUST NOT** constitute portable Identity authority.

**Classification**  
Provider invariant; Provider token; portable Identity authority; prohibition.

---

## REM-12-220 — Application revocation preserves prior canonical Records

**Source**  
Section 101 invariant 11 states that revoking an Application stops future access but does not delete its previous canonical Records.

**Requirement**  
Revoking an Application **MUST** stop future access and **MUST NOT** delete the Application’s previous canonical Records.

**Classification**  
Provider invariant; Application revocation; future access; canonical Record preservation.

---

## REM-12-221 — First-party Application and Provider-infrastructure distinction

**Source**  
Section 101 invariant 12 states that first-party Applications remain distinguishable from Provider infrastructure.

**Requirement**  
First-party Applications **MUST** remain distinguishable from Provider infrastructure.

**Classification**  
Provider invariant; first-party Application; Provider infrastructure; distinction.

---

## REM-12-222 — No unrelated optional use from private hosting access

**Source**  
Section 101 invariant 13 states that private hosting access does not authorise unrelated indexing, advertising or model training.

**Requirement**  
Private hosting access **MUST NOT** authorise unrelated indexing, advertising or model training.

**Classification**  
Provider invariant; private hosting; secondary use; authorisation prohibition.

---

## REM-12-223 — No protocol-invalidity representation for Provider policy

**Source**  
Section 101 invariant 14 states that a Provider policy decision must not be misrepresented as protocol invalidity.

**Requirement**  
A Provider policy decision **MUST NOT** be misrepresented as protocol invalidity.

**Classification**  
Provider invariant; Provider policy; protocol invalidity; representation prohibition.

---

## REM-12-224 — Suspension does not automatically terminate Relay Identity

**Source**  
Section 101 invariant 15 states that a suspended hosting service does not automatically terminate the Relay Identity.

**Requirement**  
Suspension of a hosting service **MUST NOT** automatically terminate the Relay Identity.

**Classification**  
Provider invariant; hosting suspension; Relay Identity continuity.

---

## REM-12-225 — Independent verification of Repository and export claims

**Source**  
Section 101 invariant 16 states that independent tools can verify the Provider’s Repository and export claims.

**Requirement**  
Independent tools **MUST** be able to verify a Provider’s Repository and export claims.

**Classification**  
Provider invariant; independent tool; Repository claim; export claim.

---

## REM-12-226 — No canonical Backup or Mirror without activation authority

**Source**  
Section 101 invariant 17 states that a Backup or Mirror does not become canonical without valid activation authority.

**Requirement**  
A Backup or Mirror **MUST NOT** become canonical without valid activation authority.

**Classification**  
Provider invariant; Backup; Mirror; activation authority; prohibition.

---

## REM-12-227 — Incomplete, lost or unsupported migration-data disclosure

**Source**  
Section 101 invariant 18 states that a Provider must disclose incomplete, lost or unsupported migration data.

**Requirement**  
A Provider **MUST** disclose incomplete, lost or unsupported migration data.

**Classification**  
Provider invariant; migration data; incompleteness; loss; disclosure.

---

## REM-12-228 — No unusable lawful migration from Provider-only encryption

**Source**  
Section 101 invariant 19 states that Provider-only encryption must not make lawful migration unusable.

**Requirement**  
Provider-only encryption **MUST NOT** make lawful migration unusable.

**Classification**  
Provider invariant; Provider-only encryption; lawful migration; usability.

---

## REM-12-229 — Exact compliance profile and validation level

**Source**  
Section 101 invariant 20 states that compliance claims identify their exact profile and validation level.

**Requirement**  
A Relay compliance claim **MUST** identify its exact profile and validation level.

**Classification**  
Provider invariant; compliance claim; profile; validation level.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 101–105; Section 106 and later non-compliant examples are excluded.
- All twenty Section 101 invariants are extracted individually.
- The Section 102 Provider Alpha scenario remains non-normative and is not converted into duplicate requirements.
- Sections 103–105 remain non-compliant examples and are not treated as additional normative sources.

## Numbering verification

- Previous endpoint: `REM-12-209`.
- Current range: `REM-12-210` through `REM-12-229`.
- Twenty identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- Each Section 101 invariant maps to exactly one requirement identifier.
- Identity, Repository, Record, Application, export, migration, authority, policy, encryption and compliance-claim invariants remain represented.

## Normative-language verification

- The source statement that the rules “must always remain true” is preserved as mandatory invariant strength.
- Stable identifiers and portable authority remain independent of Provider-specific hosting and tokens.
- Revocation stops future access without deleting prior canonical Records.
- Backup and Mirror activation, migration disclosure and lawful-decryption portability retain their source constraints.
- Compliance claims retain exact profile and validation-level identification.

## Non-normative verification

- The complete Provider Alpha scenario in Section 102 remains non-normative, including Identity creation, Record creation, unknown-Schema preservation, export, revocation, Application replacement, migration, residual-data handling and independent testing.
- Download-only portability, Provider-owned Identity and proprietary-Record loss in Sections 103–105 remain non-compliant examples rather than standalone normative requirements.

## Editorial verification

- Relay Identity, Relay Identifier, Repository Identifier, Record URI, Schema, Commit, Application, Backup, Mirror, Provider and Controller terminology follows established capitalisation.
- “By default,” “valid,” “authorised,” “lawful,” “exact profile” and “validation level” qualifications remain intact.
- No scenario-specific Provider, duration, Identifier value or implementation detail has been promoted into a requirement.
