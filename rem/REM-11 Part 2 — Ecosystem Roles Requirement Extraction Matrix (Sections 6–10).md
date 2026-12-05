# REM-11 Part 2 — Ecosystem Roles Requirement Extraction Matrix (Sections 6–10)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 6–10 of `design-notes/11-ecosystem-roles.md`.

The authoritative design source remains the sole normative source. This part continues the REM-11 sequence from `REM-11-023`.

---

## Extraction scope

This part covers Relay Identity, Recovery Authority, Relay Provider, Repository Service and Authorisation Service roles.

Requirement identifiers continue at `REM-11-024`.

---

## REM-11-024 — Relay Identity definition

**Source**  
Section 6 defines the Relay Identity as the persistent protocol entity represented by a Relay Identifier.

**Requirement**  
A Relay Identity **MUST** be treated as the persistent protocol entity represented by a Relay Identifier.

**Classification**  
Relay Identity; definition; Relay Identifier.

---

## REM-11-025 — Relay Identity service-operator boundary

**Source**  
Section 6 states that the Identity is not itself a service operator.

**Requirement**  
A Relay Identity **MUST NOT** be treated as itself being a service operator.

**Classification**  
Relay Identity; service role; boundary.

---

## REM-11-026 — Relay Identity authority-anchor role

**Source**  
Section 6 states that the Identity is the subject and authority anchor around which other roles operate.

**Requirement**  
A Relay Identity **MUST** remain the subject and authority anchor around which other ecosystem roles operate.

**Classification**  
Relay Identity; subject; authority anchor.

---

## REM-11-027 — Permitted Identity representations

**Source**  
Section 6 lists entities a Relay Identity may represent.

**Requirement**  
A Relay Identity **MAY** represent:

1. a person;
2. an organisation;
3. a project;
4. a publication;
5. a group;
6. an automated agent; or
7. another recognised entity.

**Classification**  
Relay Identity; represented entities; permission.

---

## REM-11-028 — Relay Identity capabilities

**Source**  
Section 6.1 lists Relay Identity capabilities.

**Requirement**  
A Relay Identity **MAY**:

1. control a Repository;
2. hold Records;
3. issue Grants;
4. participate in Relationships;
5. receive Credentials;
6. issue signed statements; and
7. delegate authority.

**Classification**  
Relay Identity; capabilities; permission.

---

## REM-11-029 — Relay Identity implication limits

**Source**  
Section 6.2 lists properties that an Identity does not automatically imply.

**Requirement**  
A Relay Identity **MUST NOT** automatically imply:

1. legal personhood;
2. verified real-world identity;
3. human control;
4. trustworthiness;
5. factual truth; or
6. eligibility for every service.

**Classification**  
Relay Identity; implication limits; prohibition.

---

## REM-11-030 — Recovery Authority definition

**Source**  
Section 7 defines a Recovery Authority.

**Requirement**  
A Recovery Authority **MUST** be treated as an actor or mechanism authorised to help restore control of a Relay Identity.

**Classification**  
Recovery Authority; definition; restored control.

---

## REM-11-031 — Permitted Recovery Authority forms

**Source**  
Section 7 lists forms a Recovery Authority may take.

**Requirement**  
A Recovery Authority **MAY** be:

1. a recovery key;
2. a trusted person;
3. a group of trusted people;
4. a managed recovery provider;
5. a hardware device;
6. an organisational quorum; or
7. a legal representative.

**Classification**  
Recovery Authority; permitted forms; recovery mechanism.

---

## REM-11-032 — Recovery Authority capabilities

**Source**  
Section 7.1 lists actions a Recovery Authority may be permitted to perform.

**Requirement**  
A Recovery Authority **MAY** be permitted to:

1. replace compromised keys;
2. recover identity control;
3. publish a replacement Identity Document;
4. authorise emergency migration; and
5. restore from a verified Repository backup.

**Classification**  
Recovery Authority; capabilities; permission.

---

## REM-11-033 — Recovery Authority automatic-access limits

**Source**  
Section 7.2 lists authority that a Recovery Authority must not automatically gain.

**Requirement**  
A Recovery Authority **MUST NOT** automatically gain:

1. routine access to Repository contents;
2. Application permission;
3. authority to create ordinary Records;
4. permanent control after recovery; or
5. the right to inspect private data.

**Classification**  
Recovery Authority; least authority; prohibition.

---

## REM-11-034 — Recovery authority separation principle

**Source**  
Section 7.3 states that the ability to restore control must not silently become ordinary control.

**Requirement**  
The ability to restore control **MUST NOT** silently become the ability to exercise ordinary control.

**Classification**  
Recovery Authority; recovery boundary; ordinary control.

---

## REM-11-035 — Relay Provider definition

**Source**  
Section 8 defines a Relay Provider.

**Requirement**  
A Relay Provider **MUST** be treated as an organisation or individual that operates one or more Relay services for Controllers.

**Classification**  
Relay Provider; definition; operated services.

---

## REM-11-036 — Permitted Provider service offerings

**Source**  
Section 8 lists services a Provider may offer.

**Requirement**  
A Relay Provider **MAY** offer:

1. identity hosting;
2. Repository hosting;
3. authorisation;
4. Events;
5. Blobs;
6. recovery;
7. migration;
8. backups; and
9. public-profile hosting.

**Classification**  
Relay Provider; service offerings; permission.

---

## REM-11-037 — Relay Provider capabilities

**Source**  
Section 8.1 lists Relay Provider capabilities.

**Requirement**  
A Relay Provider **MAY**:

1. store Repository data;
2. validate Commits;
3. serve Records;
4. operate service endpoints;
5. enforce hosting policy;
6. process migrations;
7. issue operational Credentials;
8. maintain backups; and
9. provide support.

**Classification**  
Relay Provider; capabilities; permission.

---

## REM-11-038 — Provider ownership limits

**Source**  
Section 8.2 lists objects a Provider does not automatically own.

**Requirement**  
A Relay Provider **MUST NOT** automatically own:

1. the Relay Identity;
2. the Repository Identifier;
3. Record URIs;
4. Relationships;
5. Application Grants;
6. public reputation; or
7. imported or created Records.

**Classification**  
Relay Provider; ownership boundary; prohibition.

---

## REM-11-039 — Hosting is not identity ownership

**Source**  
Section 8.2 states that a Provider must not represent hosting as identity ownership.

**Requirement**  
A Relay Provider **MUST NOT** represent hosting as identity ownership.

**Classification**  
Relay Provider; hosting; identity ownership.

---

## REM-11-040 — Provider replaceability

**Source**  
Section 8.3 states that a Relay Provider must remain replaceable.

**Requirement**  
A Relay Provider **MUST** remain replaceable.

**Classification**  
Relay Provider; replaceability; mandatory property.

---

## REM-11-041 — Controller migration continuity

**Source**  
Section 8.3 states that the Controller must be able to migrate while preserving identity continuity.

**Requirement**  
The Controller **MUST** be able to migrate to another compatible Relay Provider while preserving identity continuity.

**Classification**  
Provider migration; Controller right; identity continuity.

---

## REM-11-042 — Multi-role Provider permission

**Source**  
Section 8.4 states that a Provider may also operate an Application, Resolver or Indexer.

**Requirement**  
A Relay Provider **MAY** also operate a Relay Application, Resolver or Indexer.

**Classification**  
Relay Provider; combined roles; permission.

---

## REM-11-043 — Multi-role Provider disclosure and authority

**Source**  
Section 8.4 requires separate-role disclosure and the correct authority model.

**Requirement**  
When a Relay Provider also operates another ecosystem role, it **MUST** disclose the separate roles and **MUST** apply the correct authority model to each role.

**Classification**  
Relay Provider; combined-role disclosure; authority model.

---

## REM-11-044 — Repository Service definition

**Source**  
Section 9 defines a Repository Service.

**Requirement**  
A Repository Service **MUST** be treated as the service that stores and operates the canonical Relay Repository.

**Classification**  
Repository Service; definition; canonical Repository.

---

## REM-11-045 — Repository Service operator options

**Source**  
Section 9 states that the Repository Service may be operated by the Provider or a separate infrastructure operator.

**Requirement**  
A Repository Service **MAY** be operated by the Relay Provider or by a separate infrastructure operator.

**Classification**  
Repository Service; operator; permission.

---

## REM-11-046 — Repository Service capabilities

**Source**  
Section 9.1 lists Repository Service capabilities.

**Requirement**  
A Repository Service **MAY**:

1. accept authorised Commits;
2. validate operations;
3. maintain the Repository Head;
4. serve Records;
5. provide exports;
6. support migration;
7. generate Repository Events; and
8. produce verification proofs.

**Classification**  
Repository Service; capabilities; permission.

---

## REM-11-047 — Repository Service limitations

**Source**  
Section 9.2 lists prohibited Repository Service actions.

**Requirement**  
A Repository Service **MUST NOT**:

1. create arbitrary canonical Records without authority;
2. expand Application Grants;
3. reassign Record URIs;
4. rewrite valid history silently;
5. treat internal database identifiers as protocol identifiers; or
6. continue authoritative writes after completed migration.

**Classification**  
Repository Service; limitations; prohibitions.

---

## REM-11-048 — Repository Service canonical-authority duration

**Source**  
Section 9.3 limits canonical operation to valid designation by current authority.

**Requirement**  
A Repository Service **MUST** operate canonical state only while validly designated by the current Identity Document and Repository authority.

**Classification**  
Repository Service; canonical authority; valid designation.

---

## REM-11-049 — Authorisation Service definition

**Source**  
Section 10 defines an Authorisation Service.

**Requirement**  
An Authorisation Service **MUST** be treated as the service that manages Permission Requests, Permission Grants, tokens and Application sessions.

**Classification**  
Authorisation Service; definition; delegated access.

---

## REM-11-050 — Authorisation Service capabilities

**Source**  
Section 10.1 lists Authorisation Service capabilities.

**Requirement**  
An Authorisation Service **MAY**:

1. display Permission Requests;
2. issue Permission Grants;
3. issue access tokens;
4. validate Application identity;
5. renew valid access;
6. revoke Grants;
7. record consent receipts;
8. expose connected Applications; and
9. enforce user policies.

**Classification**  
Authorisation Service; capabilities; permission.

---

## REM-11-051 — Authorisation Service limitations

**Source**  
Section 10.2 lists prohibited Authorisation Service actions.

**Requirement**  
An Authorisation Service **MUST NOT**:

1. broaden a Grant beyond approval;
2. substitute vague consent for explicit scope;
3. give Applications hidden access;
4. treat a token as identity ownership;
5. preserve access after revocation; or
6. make itself permanently required after Provider migration.

**Classification**  
Authorisation Service; limitations; prohibitions.

---

## REM-11-052 — Authorisation Service delegated-access scope

**Source**  
Section 10.3 states that the Authorisation Service operates delegated access.

**Requirement**  
An Authorisation Service **MUST** operate only delegated access.

**Classification**  
Authorisation Service; delegated access; scope.

---

## REM-11-053 — Authorisation Service Controller boundary

**Source**  
Section 10.3 states that the Authorisation Service does not become the Controller.

**Requirement**  
An Authorisation Service **MUST NOT** become the Identity Controller merely by operating delegated access.

**Classification**  
Authorisation Service; Controller boundary; prohibition.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 6–10; Section 11 and later Blob Storage Provider requirements are excluded.
- All role definitions, capabilities, limitations and authority boundaries remain separately traceable.
- No Provider endpoint, recovery scheme, token format or Repository implementation is selected.

## Numbering verification

- Previous endpoint: `REM-11-023`.
- Current range: `REM-11-024` through `REM-11-053`.
- Thirty identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All Identity, Recovery Authority, Provider, Repository Service and Authorisation Service lists remain complete.
- Provider replacement, migration continuity and canonical designation remain independent requirements.

## Normative-language verification

- Identity implications remain expressly limited.
- Recovery capability does not silently become ordinary authority.
- Hosting does not become identity or Record ownership.
- Repository Service canonical authority remains conditional on current valid designation.
- Authorisation remains delegated and cannot survive revocation or become Controller authority.

## Non-normative verification

- No illustrative data shape, endpoint or deployment pattern is standardised.

## Editorial verification

- Role combination remains permitted only with separate authority treatment.
- Source “does not” and “must not” boundaries retain prohibitory force.
- All migration, revocation and valid-designation qualifications remain intact.
