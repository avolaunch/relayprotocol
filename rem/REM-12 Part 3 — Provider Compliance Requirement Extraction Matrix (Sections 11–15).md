# REM-12 Part 3 — Provider Compliance Requirement Extraction Matrix (Sections 11–15)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 11–15 of `design-notes/12-provider-compliance-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-12 sequence from `REM-12-034`.

---

## Extraction scope

This part covers identity export, Handle portability, identity termination, canonical Repository identifiers and authorised Commits.

Requirement identifiers continue at `REM-12-035`.

---

## REM-12-035 — Identity continuity export

**Source**  
Section 11 lists identity metadata the Provider must allow the Controller to export.

**Requirement**  
A Provider **MUST** allow the Controller to export identity metadata required for continuity, including:

1. Relay Identifier;
2. current Identity Document;
3. relevant document history;
4. public keys;
5. key-status metadata;
6. verified-Handle Records;
7. service descriptors;
8. recovery-configuration references;
9. identity-state information; and
10. verification data.

**Classification**  
Identity compliance; export; continuity metadata.

---

## REM-12-036 — Secure private-key export boundary

**Source**  
Section 11 states that private key material must not be exported insecurely.

**Requirement**  
Private key material **MUST NOT** be exported insecurely.

**Classification**  
Identity export; private keys; security prohibition.

---

## REM-12-037 — Handle and Identifier distinctions

**Source**  
Section 12 lists identity-reference categories the Provider must distinguish.

**Requirement**  
A Provider **MUST** distinguish between Provider-issued Handles, independently controlled Handles and the Relay Identifier.

**Classification**  
Identity compliance; Handles; Relay Identifier.

---

## REM-12-038 — Provider-issued Handle departure behaviour

**Source**  
Section 12 states that a Provider-issued Handle may cease functioning after departure.

**Requirement**  
A Provider-issued Handle **MAY** cease functioning after departure from the Provider.

**Classification**  
Handle portability; Provider-issued Handle; permission.

---

## REM-12-039 — Handle loss is not identity loss

**Source**  
Section 12 states that a Provider must not imply that loss of its Handle means loss of Relay Identity.

**Requirement**  
A Provider **MUST NOT** imply that loss of a Provider-issued Handle means loss of the Relay Identity.

**Classification**  
Handle portability; identity continuity; prohibition.

---

## REM-12-040 — Temporary signed redirection

**Source**  
Section 12 states that the Provider should support temporary signed redirection after migration where policy permits.

**Requirement**  
Where policy permits, a Provider **SHOULD** support temporary signed redirection after migration.

**Classification**  
Handle portability; signed redirection; policy qualification.

---

## REM-12-041 — No identity termination from service events

**Source**  
Section 13 lists service events that must not terminate the underlying Relay Identity.

**Requirement**  
A Provider **MUST NOT** terminate the underlying Relay Identity merely because:

1. the hosting account is closed;
2. payment ends;
3. the Provider suspends service;
4. the user changes Provider; or
5. the Provider discontinues a product.

**Classification**  
Identity termination; service relationship; prohibition.

---

## REM-12-042 — Provider service-relationship termination

**Source**  
Section 13 states that the Provider may terminate its service relationship.

**Requirement**  
A Provider **MAY** terminate its service relationship.

**Classification**  
Provider service; termination; permission.

---

## REM-12-043 — Protocol-level identity-termination authority

**Source**  
Section 13 states the authority required for protocol-level identity termination.

**Requirement**  
Protocol-level identity termination **MUST** require valid Controller authority or another recognised legal and technical basis.

**Classification**  
Identity termination; Controller authority; legal and technical basis.

---

## REM-12-044 — Canonical Repository identifier preservation

**Source**  
Section 14 lists identifiers a compliant Provider must preserve.

**Requirement**  
A compliant Provider **MUST** preserve:

1. Repository Identifier;
2. Record URIs;
3. collection names;
4. Record Keys;
5. Schema Identifiers; and
6. Commit Identifiers.

**Classification**  
Repository compliance; canonical identifiers; preservation.

---

## REM-12-045 — No new canonical identifiers for migration

**Source**  
Section 14 states that Provider migration must not require new canonical identifiers.

**Requirement**  
Provider migration **MUST NOT** require new canonical identifiers.

**Classification**  
Repository compliance; migration; identifier continuity.

---

## REM-12-046 — Authorised canonical changes only

**Source**  
Section 15 states that the Repository Service must accept canonical changes only through valid authority.

**Requirement**  
A Repository Service **MUST** accept canonical changes only through valid authority.

**Classification**  
Repository compliance; canonical changes; authority.

---

## REM-12-047 — Commit and state validation

**Source**  
Section 15 lists validation the Repository Service must perform.

**Requirement**  
A Repository Service **MUST** validate:

1. Commit structure;
2. expected Repository Head;
3. signatures;
4. key validity;
5. Permission Grant validity;
6. Schema validity; and
7. Repository-state constraints.

**Classification**  
Repository compliance; Commit validation; state constraints.

---

## REM-12-048 — No administrator changes outside authority path

**Source**  
Section 15 states that Provider administrators must not change canonical user Records outside recorded authority.

**Requirement**  
Provider administrators **MUST NOT** create or rewrite canonical user Records outside a recorded authority path.

**Classification**  
Repository compliance; administrator authority; prohibition.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 11–15; Section 16 and later Repository Head requirements are excluded.
- No export format, key-export mechanism, Handle syntax, redirect duration or legal termination rule is selected.
- Identity and Repository continuity remain distinct from the Provider service relationship.

## Numbering verification

- Previous endpoint: `REM-12-034`.
- Current range: `REM-12-035` through `REM-12-048`.
- Fourteen identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All ten identity-export categories, three identity-reference categories, five non-termination events, six canonical identifiers and seven validation controls remain represented.
- Service termination permission remains separate from protocol-level identity termination.

## Normative-language verification

- Identity export preserves continuity without insecure private-key handling.
- Provider-issued Handle loss does not imply Relay Identity loss.
- Signed redirection retains its policy qualification and SHOULD strength.
- Migration preserves canonical identifiers.
- Canonical changes and administrator actions require recorded valid authority.

## Non-normative verification

- No illustrative identifier, export payload, redirect mechanism or authority implementation is standardised.

## Editorial verification

- Relevant-history and continuity qualifications remain intact.
- Protocol termination retains both legal and technical basis language.
- Provider migration remains distinct from identity termination.
