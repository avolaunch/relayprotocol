# EA-05-11 — Ecosystem Roles Requirements Catalogue

## Part 6 — Witness, Transparency and Credential Roles

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Ecosystem Roles  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Witness, Transparency Service, Credential Issuer, Credential Holder and Credential Verifier roles.

The authoritative design source remains `design-notes/11-ecosystem-roles.md`.

---

# 2. Scope

This part covers Sections 26–30 and `REM-11-128–147`. Section 31 and later Moderation Label Provider requirements are deferred.

---

# 3. Requirements

---

## REL-ECO-120

### Title

Witness definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Witness **MUST** be treated as an actor that observes and signs a Repository state, Identity Document or checkpoint.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-128
- `design-notes/11-ecosystem-roles.md`, Sections 26–30

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-121

### Title

Witness capabilities

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Witness **MAY**:

1. attest that it observed a state;
2. publish observation time;
3. help detect equivocation;
4. retain signed checkpoints; and
5. support recovery evidence.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-129
- `design-notes/11-ecosystem-roles.md`, Sections 26–30

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-122

### Title

Witness limitations

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Witness **MUST NOT**:

1. control the identity;
2. make Repository changes;
3. become the sole source of validity;
4. inspect private contents unnecessarily; or
5. claim factual truth beyond what it observed.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-130
- `design-notes/11-ecosystem-roles.md`, Sections 26–30

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-123

### Title

Witness observation boundary

**Level:** Architectural

**Normative Keyword:** **MUST / MUST NOT**

### Statement

A Witness statement **MUST** prove only observation and **MUST NOT** be treated as proof of ownership or authorship.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-131
- `design-notes/11-ecosystem-roles.md`, Sections 26–30

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-124

### Title

Transparency Service definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Transparency Service **MUST** be treated as a service that maintains an append-only log of selected high-authority Relay Events.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-132
- `design-notes/11-ecosystem-roles.md`, Sections 26–30

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-125

### Title

Permitted Transparency log events

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Transparency Service **MAY** log:

1. Identity Document updates;
2. key changes;
3. Provider migrations;
4. Repository checkpoints;
5. Application Manifest changes; and
6. Schema releases.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-133
- `design-notes/11-ecosystem-roles.md`, Sections 26–30

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-126

### Title

Transparency Service capabilities

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Transparency Service **MAY**:

1. publish append-only entries;
2. provide inclusion proofs;
3. expose signed checkpoints;
4. detect inconsistent histories; and
5. support public auditing.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-134
- `design-notes/11-ecosystem-roles.md`, Sections 26–30

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-127

### Title

Transparency Service limitations

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Transparency Service **MUST NOT**:

1. control the identities it logs;
2. require public disclosure of private Record contents;
3. become a mandatory global ledger; or
4. rewrite or remove valid historical entries silently.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-135
- `design-notes/11-ecosystem-roles.md`, Sections 26–30

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-128

### Title

Multiple Transparency Services

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Relay **MAY** support several Transparency Services.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-136
- `design-notes/11-ecosystem-roles.md`, Sections 26–30

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-129

### Title

No permanently mandatory Transparency Service

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

No single Transparency Service **SHOULD** be permanently mandatory.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-137
- `design-notes/11-ecosystem-roles.md`, Sections 26–30

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-130

### Title

Credential Issuer definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Credential Issuer **MUST** be treated as an actor that creates signed claims about a subject.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-138
- `design-notes/11-ecosystem-roles.md`, Sections 26–30

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-131

### Title

Credential Issuer capabilities

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Credential Issuer **MAY**:

1. issue Credentials;
2. define expiration;
3. revoke Credentials;
4. publish status;
5. sign claims; and
6. provide supporting evidence.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-140
- `design-notes/11-ecosystem-roles.md`, Sections 26–30

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-132

### Title

Credential Issuer limitations

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Credential Issuer **MUST NOT**:

1. control the Holder's Relay Identity;
2. rewrite a Holder's Repository;
3. force a Holder to display a Credential;
4. make unrelated claims through one Credential; or
5. prevent the Holder from retaining historical proof of issuance.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-141
- `design-notes/11-ecosystem-roles.md`, Sections 26–30

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-133

### Title

Credential Holder definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Credential Holder **MUST** be treated as the identity that receives, stores or presents a Credential.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-142
- `design-notes/11-ecosystem-roles.md`, Sections 26–30

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-134

### Title

Credential Holder capabilities

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Credential Holder **MAY**:

1. store the Credential;
2. present it;
3. hide it;
4. grant selective access;
5. prove possession; and
6. remove it from active display.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-143
- `design-notes/11-ecosystem-roles.md`, Sections 26–30

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-135

### Title

Credential integrity under Holder control

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Credential Holder **MUST NOT** alter the Issuer's signed claim without invalidating the Credential.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-144
- `design-notes/11-ecosystem-roles.md`, Sections 26–30

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-136

### Title

Credential Verifier definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

A Credential Verifier **MUST** be treated as an actor that evaluates a Credential presented by a Holder.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-145
- `design-notes/11-ecosystem-roles.md`, Sections 26–30

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-137

### Title

Credential Verifier capabilities

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Credential Verifier **MAY** check:

1. Issuer signature;
2. subject;
3. expiration;
4. revocation;
5. Schema;
6. evidence; and
7. applicability.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-146
- `design-notes/11-ecosystem-roles.md`, Sections 26–30

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-ECO-138

### Title

Credential Verifier limitations

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A Credential Verifier **MUST NOT**:

1. infer unrelated facts;
2. retain Credential data without authority;
3. present validation as universal trustworthiness;
4. modify the Credential; or
5. make itself the owner of the claim.

### Rationale

This requirement preserves explicit role authority, least privilege and independently verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-147
- `design-notes/11-ecosystem-roles.md`, Sections 26–30

### Related Invariants

- CI-04
- CI-08
- CI-12

---

# 4. Non-Normative, Unresolved and Provisional Material Accounting

- `REM-11-139`: Credential Issuer examples are non-normative remains non-normative.

No illustrative actor, identifier, payload, implementation, deployment structure or legal classification is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-11-128–147` appears in a Source field. Every non-normative, unresolved or provisional entry remains explicitly accounted for. Conditions, exceptions, lists and authority qualifications remain source ordered.

---

# 6. Editorial QA

- Coverage: Sections 26–30; `REM-11-128–147`.
- Numbering: `REL-ECO-120–138`, continuous after `REL-ECO-119`.
- Normative entries: 19; accounted non-normative, unresolved or provisional entries: 1.
- Statements preserve source modals, conditions, prohibitions and qualifications.
- No non-normative example or provisional boundary is promoted.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 6 preserves operational role permissions without allowing technical access, shared ownership or service combination to create unstated authority.

This part is ready for founder review and later canonical assembly.
