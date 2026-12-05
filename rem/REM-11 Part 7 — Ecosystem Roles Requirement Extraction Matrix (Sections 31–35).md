# REM-11 Part 7 — Ecosystem Roles Requirement Extraction Matrix (Sections 31–35)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 31–35 of `design-notes/11-ecosystem-roles.md`.

The authoritative design source remains the sole normative source. This part continues the REM-11 sequence from `REM-11-147`.

---

## Extraction scope

This part covers Moderation Label Provider, Relay Governance Body, combined roles, role-bound access and first-party Applications.

Requirement identifiers continue at `REM-11-148`.

---

## REM-11-148 — Moderation Label Provider definition

**Source**  
Section 31 defines a Moderation Label Provider.

**Requirement**  
A Moderation Label Provider **MUST** be treated as an actor that issues labels or assessments about identities or Records.

**Classification**  
Moderation Label Provider; definition; labels and assessments.

---

## REM-11-149 — Permitted moderation labels

**Source**  
Section 31 lists possible label categories.

**Requirement**  
A Moderation Label Provider **MAY** issue labels for spam, malware, graphic content, impersonation, misinformation category, age restriction or community-policy status.

**Classification**  
Moderation Label Provider; label categories; permission.

---

## REM-11-150 — Moderation Label Provider capabilities

**Source**  
Section 31.1 lists Moderation Label Provider capabilities.

**Requirement**  
A Moderation Label Provider **MAY**:

1. issue labels;
2. revoke labels;
3. attach reason codes;
4. provide evidence;
5. publish label feeds; and
6. process appeals.

**Classification**  
Moderation Label Provider; capabilities; permission.

---

## REM-11-151 — Moderation Label Provider limitations

**Source**  
Section 31.2 lists prohibited Moderation Label Provider actions.

**Requirement**  
A Moderation Label Provider **MUST NOT**:

1. alter the target Record;
2. claim universal authority over moderation;
3. present Application policy as protocol invalidity;
4. conceal Issuer identity; or
5. use one label outside its declared context.

**Classification**  
Moderation Label Provider; limitations; prohibitions.

---

## REM-11-152 — Multiple moderation-label systems

**Source**  
Section 31.3 states that Applications may choose which Label Providers to trust.

**Requirement**  
Applications **MAY** choose which Moderation Label Providers to trust.

**Classification**  
Moderation Label Provider; plurality; Application choice.

---

## REM-11-153 — Relay Governance Body definition

**Source**  
Section 32 defines a Relay Governance Body.

**Requirement**  
A Relay Governance Body **MUST** be treated as an organisation or process responsible for maintaining the Relay specification and core namespace.

**Classification**  
Relay Governance Body; definition; specification maintenance.

---

## REM-11-154 — Permitted governance structures

**Source**  
Section 32 lists forms a Relay Governance Body may take.

**Requirement**  
A Relay Governance Body **MAY** be a foundation, standards consortium, open technical committee or another transparent governance structure.

**Classification**  
Relay Governance Body; structure; permission.

---

## REM-11-155 — Relay Governance Body capabilities

**Source**  
Section 32.1 lists Relay Governance Body capabilities.

**Requirement**  
A Relay Governance Body **MAY**:

1. publish protocol versions;
2. maintain core Schemas;
3. coordinate security advisories;
4. define conformance tests;
5. manage reserved namespaces;
6. publish implementation guidance; and
7. oversee specification-change procedures.

**Classification**  
Relay Governance Body; capabilities; permission.

---

## REM-11-156 — Relay Governance Body limitations

**Source**  
Section 32.2 lists prohibited Relay Governance Body actions.

**Requirement**  
A Relay Governance Body **MUST NOT**:

1. own Relay Identities;
2. operate as the mandatory global Provider;
3. access user Repositories by default;
4. approve every third-party Schema;
5. require all Applications to use one commercial service; or
6. convert protocol governance into ecosystem ownership.

**Classification**  
Relay Governance Body; limitations; prohibitions.

---

## REM-11-157 — Governance commercial separation

**Source**  
Section 32.3 states that the organisation governing Relay should be structurally distinguishable from companies selling hosting or Applications.

**Requirement**  
The organisation governing Relay **SHOULD** be structurally distinguishable from companies selling Relay hosting or Applications.

**Classification**  
Relay governance; structural separation; recommendation.

---

## REM-11-158 — Combined-role permission

**Source**  
Section 33 states that one organisation may perform several roles.

**Requirement**  
One organisation **MAY** perform several Relay ecosystem roles.

**Classification**  
Combined roles; organisation; permission.

---

## REM-11-159 — Combined-role company example is non-normative

**Source**  
Section 33 illustrates one company operating Provider, Application, Resolver and Indexer roles.

**Requirement**  
**Non-normative Example:** one company may operate a Relay Provider, Application, Resolver and Indexer.

**Classification**  
Non-normative; combined roles; illustrative company.

---

## REM-11-160 — No cross-role authority reuse

**Source**  
Section 33 states that an organisation must not use authority obtained in one role as though granted in another.

**Requirement**  
An organisation **MUST NOT** use authority obtained in one role as though it were granted in another role.

**Classification**  
Combined roles; authority separation; prohibition.

---

## REM-11-161 — Role-bound access

**Source**  
Section 34 states that access must be tied to the role under which it is exercised.

**Requirement**  
Access **MUST** be tied to the role under which it is exercised.

**Classification**  
Role-bound access; authority scope; mandatory binding.

---

## REM-11-162 — Role-bound access examples are non-normative

**Source**  
Section 34 illustrates Provider, Application and Indexer access boundaries.

**Requirement**  
**Non-normative Examples:** a Provider may store encrypted private Records for hosting; an Application may read them only under a valid Permission Grant; and an Indexer may index public Records but not private Records merely because the same organisation hosts them.

**Classification**  
Non-normative; role-bound access; illustrative authority.

---

## REM-11-163 — Action-role attribution

**Source**  
Section 34 states that the system should record which role performed an action.

**Requirement**  
A Relay system **SHOULD** record which role performed an action.

**Classification**  
Role attribution; action audit; recommendation.

---

## REM-11-164 — First-party Application permission

**Source**  
Section 35 states that a Provider may offer its own first-party Application.

**Requirement**  
A Relay Provider **MAY** offer its own first-party Application.

**Classification**  
First-party Application; Provider; permission.

---

## REM-11-165 — First-party Application obligations

**Source**  
Section 35 lists obligations that a first-party Application must retain.

**Requirement**  
A first-party Application **MUST**:

1. publish an Application Manifest;
2. request Permissions;
3. respect revocation;
4. separate optional Application processing from required hosting operations; and
5. identify its data-retention practices.

**Classification**  
First-party Application; obligations; role separation.

---

## REM-11-166 — No hidden Application access

**Source**  
Section 35 states that the Provider must not hide Application access inside infrastructure access.

**Requirement**  
A Relay Provider **MUST NOT** hide Application access inside infrastructure access.

**Classification**  
First-party Application; infrastructure access; prohibition.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 31–35; Section 36 and later Provider-operated Resolver requirements are excluded.
- Combined-role and role-bound-access examples remain non-normative.
- No moderation taxonomy, governance entity, audit-log format or Application implementation is selected.

## Numbering verification

- Previous endpoint: `REM-11-147`.
- Current range: `REM-11-148` through `REM-11-166`.
- Nineteen identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- Moderation, governance, combined-role, access and first-party Application boundaries remain independently traceable.
- Governance separation and action-role attribution retain their separate SHOULD strength.

## Normative-language verification

- Moderation labels do not alter Records or create universal protocol authority.
- Governance does not become identity, Repository, Provider or commercial-service ownership.
- Authority obtained in one role cannot be reused as authority in another.
- First-party Applications retain Manifest, Permission, revocation, separation and retention obligations.
- Infrastructure access cannot conceal Application access.

## Non-normative verification

- Company-combination and role-access examples generate no required deployment or access architecture.

## Editorial verification

- Multiple label systems and combined roles remain permitted.
- Source SHOULD language remains recommended rather than mandatory.
- Public, private and valid-Grant qualifications remain intact.
