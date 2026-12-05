# REM-11 Part 8 — Ecosystem Roles Requirement Extraction Matrix (Sections 36–40)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 36–40 of `design-notes/11-ecosystem-roles.md`.

The authoritative design source remains the sole normative source. This part continues the REM-11 sequence from `REM-11-166`.

---

## Extraction scope

This part covers Provider-operated Resolver and Indexer roles, combined-role disclosure, internal data barriers and explicit authority.

Requirement identifiers continue at `REM-11-167`.

---

## REM-11-167 — Provider-operated Resolver permission

**Source**  
Section 36 states that a Provider may operate a Resolver.

**Requirement**  
A Relay Provider **MAY** operate a Resolver.

**Classification**  
Relay Provider; Resolver; combined-role permission.

---

## REM-11-168 — Provider-operated Resolver interoperability

**Source**  
Section 36 requires a Provider-operated Resolver to resolve identities hosted by other Providers where supported by the protocol.

**Requirement**  
A Provider-operated Resolver **MUST** be capable of resolving identities hosted by other Providers where the Relay protocol supports those identities.

**Classification**  
Resolver; cross-Provider resolution; interoperability qualification.

---

## REM-11-169 — No anti-migration Resolver degradation

**Source**  
Section 36 prohibits preferentially false or incomplete results intended to discourage migration.

**Requirement**  
A Provider-operated Resolver **MUST NOT** return preferentially false or incomplete results merely to discourage migration.

**Classification**  
Resolver; migration; anti-preference prohibition.

---

## REM-11-170 — Provider-operated public Indexer permission

**Source**  
Section 37 states that a Provider may index public content hosted by itself and others.

**Requirement**  
A Relay Provider **MAY** index public content hosted by itself and other Providers.

**Classification**  
Relay Provider; Indexer; public content.

---

## REM-11-171 — Provider-operated Indexer data distinctions

**Source**  
Section 37 lists data categories a Provider-operated Indexer must distinguish.

**Requirement**  
A Provider-operated Indexer **MUST** distinguish:

1. canonical Repository data;
2. indexed copies;
3. Provider-internal administrative data; and
4. private hosting data.

**Classification**  
Indexer; data categories; mandatory distinction.

---

## REM-11-172 — Hosting access does not grant private indexing authority

**Source**  
Section 37 states that hosting access does not grant indexing authority over private Records.

**Requirement**  
Hosting access **MUST NOT** grant indexing authority over private Records.

**Classification**  
Provider; Indexer; private-data authority.

---

## REM-11-173 — Combined-role disclosure

**Source**  
Section 38 lists information a multi-role organisation should disclose.

**Requirement**  
An organisation performing several Relay roles **SHOULD** disclose:

1. each role;
2. which legal entity operates each role;
3. which data each role accesses;
4. which Permissions apply;
5. whether data crosses role boundaries;
6. how users can disable optional roles; and
7. whether the roles share infrastructure.

**Classification**  
Combined roles; disclosure; recommendation.

---

## REM-11-174 — Internal-barrier need is non-normative context

**Source**  
Section 39 states that a multi-role organisation may need technical and organisational barriers.

**Requirement**  
**Non-normative Context:** an organisation performing several roles may need technical and organisational barriers between those roles.

**Classification**  
Non-normative; combined roles; internal barriers.

---

## REM-11-175 — Internal-barrier examples are non-normative

**Source**  
Section 39 lists examples of technical and organisational barriers.

**Requirement**  
**Non-normative Examples:** internal barriers may include separate service Credentials, audit logs, encryption scopes, access-control boundaries, role-specific retention and internal purpose restrictions.

**Classification**  
Non-normative; internal barriers; illustrative controls.

---

## REM-11-176 — Policy-only insufficiency is non-normative consideration

**Source**  
Section 39 states that a policy statement alone may be insufficient for high-risk role combinations.

**Requirement**  
**Non-normative Consideration:** a policy statement alone may be insufficient for high-risk role combinations.

**Classification**  
Non-normative; high-risk combined roles; policy limitation.

---

## REM-11-177 — No authority from technical access

**Source**  
Section 40 states that no role receives authority merely because it possesses technical access.

**Requirement**  
A Relay ecosystem role **MUST NOT** receive authority merely because it possesses technical access.

**Classification**  
Explicit authority; technical access; prohibition.

---

## REM-11-178 — Technical-access examples are non-normative

**Source**  
Section 40 illustrates technical access that does not create authority.

**Requirement**  
**Non-normative Examples:** storing a Record does not grant publishing rights; seeing an Event does not grant write authority; holding a backup does not grant activation rights; indexing a post does not grant editing rights; and verifying a Credential does not grant retention rights.

**Classification**  
Non-normative; technical access; illustrative boundaries.

---

## REM-11-179 — Valid authority bases

**Source**  
Section 40 lists bases by which authority must be established.

**Requirement**  
Relay authority **MUST** be established by one or more of:

1. protocol role;
2. Permission Grant;
3. Controller delegation;
4. public-access rule;
5. signed Credential;
6. service designation; or
7. lawful requirement.

**Classification**  
Explicit authority; valid bases; mandatory establishment.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 36–40; Section 41 and later least-authority requirements are excluded.
- Internal-barrier and technical-access examples remain non-normative.
- No Resolver implementation, index structure, corporate form or internal-control framework is selected.

## Numbering verification

- Previous endpoint: `REM-11-166`.
- Current range: `REM-11-167` through `REM-11-179`.
- Thirteen identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- Cross-Provider resolution, anti-migration behaviour, Indexer data distinctions and private-indexing limits remain independently traceable.
- All seven combined-role disclosures and seven authority bases remain represented.

## Normative-language verification

- Provider-operated Resolution remains cross-Provider where protocol support exists.
- Resolution cannot degrade results to discourage migration.
- Public indexing permission does not create private indexing authority.
- Technical access does not create role authority.
- Authority remains established by an explicit listed basis.

## Non-normative verification

- Barrier controls, policy sufficiency and access examples generate no mandatory implementation architecture.

## Editorial verification

- The source SHOULD for combined-role disclosure retains recommended strength.
- “May need” and “may be insufficient” language remains non-normative rather than being promoted.
- Migration and protocol-support qualifications remain intact.
