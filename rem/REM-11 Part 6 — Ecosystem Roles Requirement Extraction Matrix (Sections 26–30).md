# REM-11 Part 6 — Ecosystem Roles Requirement Extraction Matrix (Sections 26–30)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 26–30 of `design-notes/11-ecosystem-roles.md`.

The authoritative design source remains the sole normative source. This part continues the REM-11 sequence from `REM-11-127`.

---

## Extraction scope

This part covers Witness, Transparency Service, Credential Issuer, Credential Holder and Credential Verifier roles.

Requirement identifiers continue at `REM-11-128`.

---

## REM-11-128 — Witness definition

**Source**  
Section 26 defines a Witness.

**Requirement**  
A Witness **MUST** be treated as an actor that observes and signs a Repository state, Identity Document or checkpoint.

**Classification**  
Witness; definition; signed observation.

---

## REM-11-129 — Witness capabilities

**Source**  
Section 26.1 lists Witness capabilities.

**Requirement**  
A Witness **MAY**:

1. attest that it observed a state;
2. publish observation time;
3. help detect equivocation;
4. retain signed checkpoints; and
5. support recovery evidence.

**Classification**  
Witness; capabilities; permission.

---

## REM-11-130 — Witness limitations

**Source**  
Section 26.2 lists prohibited Witness actions.

**Requirement**  
A Witness **MUST NOT**:

1. control the identity;
2. make Repository changes;
3. become the sole source of validity;
4. inspect private contents unnecessarily; or
5. claim factual truth beyond what it observed.

**Classification**  
Witness; limitations; prohibitions.

---

## REM-11-131 — Witness observation boundary

**Source**  
Section 26.3 states that a Witness proves observation, not ownership or authorship.

**Requirement**  
A Witness statement **MUST** prove only observation and **MUST NOT** be treated as proof of ownership or authorship.

**Classification**  
Witness; observation proof; ownership boundary.

---

## REM-11-132 — Transparency Service definition

**Source**  
Section 27 defines a Transparency Service.

**Requirement**  
A Transparency Service **MUST** be treated as a service that maintains an append-only log of selected high-authority Relay Events.

**Classification**  
Transparency Service; definition; append-only log.

---

## REM-11-133 — Permitted Transparency log events

**Source**  
Section 27 lists Events a Transparency Service may log.

**Requirement**  
A Transparency Service **MAY** log:

1. Identity Document updates;
2. key changes;
3. Provider migrations;
4. Repository checkpoints;
5. Application Manifest changes; and
6. Schema releases.

**Classification**  
Transparency Service; logged Events; permission.

---

## REM-11-134 — Transparency Service capabilities

**Source**  
Section 27.1 lists Transparency Service capabilities.

**Requirement**  
A Transparency Service **MAY**:

1. publish append-only entries;
2. provide inclusion proofs;
3. expose signed checkpoints;
4. detect inconsistent histories; and
5. support public auditing.

**Classification**  
Transparency Service; capabilities; permission.

---

## REM-11-135 — Transparency Service limitations

**Source**  
Section 27.2 lists prohibited Transparency Service actions.

**Requirement**  
A Transparency Service **MUST NOT**:

1. control the identities it logs;
2. require public disclosure of private Record contents;
3. become a mandatory global ledger; or
4. rewrite or remove valid historical entries silently.

**Classification**  
Transparency Service; limitations; prohibitions.

---

## REM-11-136 — Multiple Transparency Services

**Source**  
Section 27.3 states that Relay may support several Transparency Services.

**Requirement**  
Relay **MAY** support several Transparency Services.

**Classification**  
Transparency Service; plurality; permission.

---

## REM-11-137 — No permanently mandatory Transparency Service

**Source**  
Section 27.3 states that no single Transparency Service should be permanently mandatory.

**Requirement**  
No single Transparency Service **SHOULD** be permanently mandatory.

**Classification**  
Transparency Service; optionality; decentralisation.

---

## REM-11-138 — Credential Issuer definition

**Source**  
Section 28 defines a Credential Issuer.

**Requirement**  
A Credential Issuer **MUST** be treated as an actor that creates signed claims about a subject.

**Classification**  
Credential Issuer; definition; signed claims.

---

## REM-11-139 — Credential Issuer examples are non-normative

**Source**  
Section 28 lists examples of Credential Issuers.

**Requirement**  
**Non-normative Examples:** a Credential Issuer may be a university, employer, professional body, government, community or certification authority.

**Classification**  
Non-normative; Credential Issuer; illustrative issuers.

---

## REM-11-140 — Credential Issuer capabilities

**Source**  
Section 28.1 lists Credential Issuer capabilities.

**Requirement**  
A Credential Issuer **MAY**:

1. issue Credentials;
2. define expiration;
3. revoke Credentials;
4. publish status;
5. sign claims; and
6. provide supporting evidence.

**Classification**  
Credential Issuer; capabilities; permission.

---

## REM-11-141 — Credential Issuer limitations

**Source**  
Section 28.2 lists prohibited Credential Issuer actions.

**Requirement**  
A Credential Issuer **MUST NOT**:

1. control the Holder's Relay Identity;
2. rewrite a Holder's Repository;
3. force a Holder to display a Credential;
4. make unrelated claims through one Credential; or
5. prevent the Holder from retaining historical proof of issuance.

**Classification**  
Credential Issuer; limitations; prohibitions.

---

## REM-11-142 — Credential Holder definition

**Source**  
Section 29 defines a Credential Holder.

**Requirement**  
A Credential Holder **MUST** be treated as the identity that receives, stores or presents a Credential.

**Classification**  
Credential Holder; definition; Credential custody.

---

## REM-11-143 — Credential Holder capabilities

**Source**  
Section 29 lists Credential Holder capabilities.

**Requirement**  
A Credential Holder **MAY**:

1. store the Credential;
2. present it;
3. hide it;
4. grant selective access;
5. prove possession; and
6. remove it from active display.

**Classification**  
Credential Holder; capabilities; permission.

---

## REM-11-144 — Credential integrity under Holder control

**Source**  
Section 29 states that the Holder may not alter the Issuer's signed claim without invalidating it.

**Requirement**  
A Credential Holder **MUST NOT** alter the Issuer's signed claim without invalidating the Credential.

**Classification**  
Credential Holder; signed claim; integrity.

---

## REM-11-145 — Credential Verifier definition

**Source**  
Section 30 defines a Credential Verifier.

**Requirement**  
A Credential Verifier **MUST** be treated as an actor that evaluates a Credential presented by a Holder.

**Classification**  
Credential Verifier; definition; presented Credential.

---

## REM-11-146 — Credential Verifier capabilities

**Source**  
Section 30.1 lists checks a Credential Verifier may perform.

**Requirement**  
A Credential Verifier **MAY** check:

1. Issuer signature;
2. subject;
3. expiration;
4. revocation;
5. Schema;
6. evidence; and
7. applicability.

**Classification**  
Credential Verifier; capabilities; permission.

---

## REM-11-147 — Credential Verifier limitations

**Source**  
Section 30.2 lists prohibited Credential Verifier actions.

**Requirement**  
A Credential Verifier **MUST NOT**:

1. infer unrelated facts;
2. retain Credential data without authority;
3. present validation as universal trustworthiness;
4. modify the Credential; or
5. make itself the owner of the claim.

**Classification**  
Credential Verifier; limitations; prohibitions.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 26–30; Section 31 and later Moderation Label Provider requirements are excluded.
- Credential Issuer examples remain non-normative.
- No Transparency log topology, Credential format, trust framework or verification implementation is selected.

## Numbering verification

- Previous endpoint: `REM-11-127`.
- Current range: `REM-11-128` through `REM-11-147`.
- Twenty identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All role definitions, capabilities, limitations and observation or integrity boundaries remain independently traceable.
- Transparency plurality and non-mandatory status remain separate requirements.

## Normative-language verification

- Witness observation does not become ownership, authorship or factual truth.
- Transparency logging does not create identity control or a mandatory global ledger.
- Credential issuance does not create Holder identity or Repository control.
- Holder presentation control does not permit alteration of the Issuer's signed claim.
- Credential validation does not establish universal trustworthiness.

## Non-normative verification

- Issuer examples generate no approved-Issuer list or mandatory trust framework.

## Editorial verification

- Private-content and authority qualifications remain intact.
- The source SHOULD for Transparency Service optionality retains recommended strength.
- Historical proof of issuance remains protected.
