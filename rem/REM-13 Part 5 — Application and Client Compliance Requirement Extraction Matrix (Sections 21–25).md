# REM-13 Part 5 — Application and Client Compliance Requirement Extraction Matrix (Sections 21–25)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 21–25 of `design-notes/13-application-and-client-compliance-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-13 sequence from `REM-13-067`.

---

## Extraction scope

This part covers Application response to revocation, canonical Record survival, durable protocol identifiers, prohibition of Record URI substitution and source labelling for cached or indexed content.

Requirement identifiers continue at `REM-13-068`.

---

## REM-13-068 — Required Application response after revocation

**Source**  
Section 21 lists actions an Application must take after revocation.

**Requirement**  
After revocation, an Application **MUST**:

1. stop requesting protected data;
2. stop background processing;
3. stop using delegated keys;
4. terminate protected subscriptions;
5. stop submitting Repository operations;
6. handle retained data according to the approved policy; and
7. update its interface to reflect the disconnected state.

**Classification**  
Revocation; protected data; background processing; delegated keys; subscriptions; Repository operations; retained data; interface state.

---

## REM-13-069 — No deceptive reconnection pressure

**Source**  
Section 21 prohibits repeatedly pressuring the user to reconnect through deceptive interface behaviour.

**Requirement**  
After revocation, an Application **MUST NOT** repeatedly pressure the user to reconnect through deceptive interface behaviour.

**Classification**  
Revocation; reconnection; interface behaviour; deception; prohibition.

---

## REM-13-070 — No canonical Record deletion merely because of revocation

**Source**  
Section 22 prohibits deleting canonical Records merely because Application access has been revoked.

**Requirement**  
An Application **MUST NOT** delete canonical Records merely because its access has been revoked.

**Classification**  
Revocation; canonical Record; deletion; prohibition.

---

## REM-13-071 — Repository authority over Application-created Records

**Source**  
Section 22 states that Records created through an Application remain under Repository authority.

**Requirement**  
Records created through an Application **MUST** remain under Repository authority.

**Classification**  
Canonical Record; Application creation; Repository authority.

---

## REM-13-072 — Application access loss after revocation

**Source**  
Section 22 states that an Application may lose access to Records after revocation.

**Requirement**  
An Application **MAY** lose access to Records after revocation.

**Classification**  
Revocation; Record access; permission consequence.

---

## REM-13-073 — No erasure authority from prior Application access

**Source**  
Section 22 states that an Application does not gain the right to erase Records.

**Requirement**  
An Application **MUST NOT** gain authority to erase canonical Records merely because it previously had access to or created them.

**Classification**  
Canonical Record; erasure authority; prior access; prohibition.

---

## REM-13-074 — Durable protocol identifiers

**Source**  
Section 23 lists protocol identifiers Applications must use as durable references to Relay objects.

**Requirement**  
Applications **MUST** use the following as durable references to Relay objects:

1. Relay Identifiers;
2. Repository Identifiers;
3. Record URIs;
4. Blob Identifiers; and
5. Schema Identifiers.

**Classification**  
Stable identifier; durable reference; Relay object.

---

## REM-13-075 — Application-internal identifier boundary

**Source**  
Section 23 permits Application-internal identifiers but prohibits them from replacing protocol-level identifiers.

**Requirement**  
Application-internal identifiers **MAY** exist, but **MUST NOT** replace protocol-level identifiers.

**Classification**  
Application-internal identifier; protocol identifier; permission and prohibition.

---

## REM-13-076 — No canonical Application-owned Record identity substitution

**Source**  
Section 24 prohibits rewriting a Record URI as an Application-owned identity and treating the latter as canonical.

**Requirement**  
An Application **MUST NOT** rewrite a Record URI into an Application-owned identity and then treat the Application-owned identity as canonical.

**Classification**  
Record URI; Application-owned identity; canonicality; prohibition.

---

## REM-13-077 — Application URL presentation boundary

**Source**  
Section 24 permits an Application URL to point to a presentation of a Record but states that the URL is not the permanent Record identity.

**Requirement**  
An Application URL **MAY** point to a presentation of a Record, but **MUST NOT** be treated as the permanent Record identity.

**Classification**  
Application URL; Record presentation; permanent Record identity; permission and prohibition.

---

## REM-13-078 — Cached or indexed source labelling

**Source**  
Section 25 recommends retaining source and observation metadata for cached or indexed content.

**Requirement**  
Where an Application displays cached or indexed content, it **SHOULD** retain:

1. source Record URI;
2. source Relay Identifier;
3. observed version;
4. observed Repository Head where relevant; and
5. retrieval time.

**Classification**  
Cached content; indexed content; source labelling; observation metadata.

---

## REM-13-079 — Qualification of stale cached content

**Source**  
Section 25 recommends against presenting stale cached content as current without appropriate qualification.

**Requirement**  
An Application **SHOULD NOT** present stale cached content as current without appropriate qualification.

**Classification**  
Cached content; staleness; current-state claim; qualification.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 21–25; Section 26 and later canonical-write-acceptance requirements are excluded.
- Example Record and Application URLs select no Identifier syntax beyond illustrating the substitution prohibition.
- No retention policy, reconnection design, cache duration or stale-content label is selected.

## Numbering verification

- Previous endpoint: `REM-13-067`.
- Current range: `REM-13-068` through `REM-13-079`.
- Twelve identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All seven required revocation actions, five durable protocol-reference types and five recommended source-observation fields remain represented.
- Record survival, Repository authority, Application access loss and erasure-authority limits remain separate effects.

## Normative-language verification

- Revocation stops protected access and operations while preserving approved retained-data policy.
- Record deletion is not implied by Application revocation.
- Application access loss remains permitted without transferring erasure authority.
- Internal identifiers remain permitted but subordinate to protocol identifiers.
- Cached-source metadata and stale-content qualification retain SHOULD strength.

## Non-normative verification

- Example identifiers and URLs generate no mandatory URI spelling, host or presentation route.

## Editorial verification

- “Merely because” remains attached to revocation-based deletion and erasure prohibitions.
- Repository authority remains distinct from Application access.
- “Where relevant” remains attached to observed Repository Head retention.
- Stale cached content may be displayed only with appropriate qualification.
