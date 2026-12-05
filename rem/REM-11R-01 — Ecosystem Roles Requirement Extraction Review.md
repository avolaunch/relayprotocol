# REM-11R-01 — Ecosystem Roles Requirement Extraction Review

## Document status

**Canonical requirement-extraction review**

This document reviews the completed REM-11 extraction series against the authoritative source model, `design-notes/11-ecosystem-roles.md`.

The review covers all seventeen extraction parts, Sections 1–88 and identifiers `REM-11-001` through `REM-11-327`.

The source model is authoritative. The extraction matrices do not override source wording where the two differ.

---

# 1. Review objectives

The review verifies:

1. complete source-section coverage;
2. continuous and unique requirement numbering;
3. traceability to source statements;
4. preservation of mandatory, recommended, permitted and negative modal strength;
5. absence of unsupported normative promotion;
6. absence of material omission;
7. independent traceability of core-role definitions, capabilities and limitations;
8. preservation of identity, ownership, canonicality, Permission, privacy, migration and revocation boundaries;
9. preservation of non-normative examples, contexts, rationales and compliance fixtures;
10. preservation of unresolved questions;
11. preservation of provisional Relay v0.1 assumptions;
12. separation of technical access from role authority;
13. separation of combined operational roles from combined authority;
14. independent traceability of required capabilities and all fifteen role invariants; and
15. separation of the Ecosystem Roles Model from the Provider Compliance handoff.

The review does not redesign the Ecosystem Roles Model or resolve its open questions.

---

# 2. Coverage and numbering audit

| Parts | Source sections | Requirement range | Result |
|---|---:|---:|---|
| 1–5 | 1–25 | REM-11-001–127 | Covered |
| 6–10 | 26–50 | REM-11-128–207 | Covered |
| 11–14 | 51–70 | REM-11-208–255 | Covered |
| 15–17 | 71–88 | REM-11-256–327 | Covered |

## Numbering result

- 327 identifiers are present.
- The sequence is continuous from `REM-11-001` through `REM-11-327`.
- No duplicate identifier is present.
- Every entry contains **Source**, **Requirement** and **Classification**.
- All seventeen part ranges and QA endpoints agree with the cross-file sequence.

## Section coverage result

All 88 numbered source sections are represented.

Section 88's core ecosystem principle is extracted. Its closing handoff to the Relay Provider Compliance Model remains non-normative editorial context.

---

# 3. Review findings and completed remediations

## Finding REM-11R-F01 — Duplicate verification-scope title

The initial extraction used the title “Verification-scope declaration” for two distinct requirements:

- `REM-11-127`, concerning the Independent Verifier's declared verification mode; and
- `REM-11-200`, concerning the subject of role verification.

The identifiers, source statements and requirements were distinct, but the repeated title weakened title-level auditability.

## Remediation

The titles now read:

- `REM-11-127 — Independent Verifier scope declaration`; and
- `REM-11-200 — Role-verification scope declaration`.

Requirement text, normative strength, source traceability and classifications are unchanged.

Remediation commits:

- `915af6ac476642431af026a603e9d125f295e35d`;
- `878b11c137dc044106a95be220fdccc421f1276e`.

## Verification

The remediated series was rechecked across all seventeen parts:

- 327 identifiers;
- no gaps;
- no duplicate identifiers;
- no duplicate titles;
- no duplicate requirement text;
- no missing Source, Requirement or Classification fields;
- all twenty-eight primary v0.1 roles represented;
- all nine Controller capabilities independently preserved;
- all ten service-role capabilities independently preserved;
- all six audit facts independently preserved;
- all fifteen role invariants independently traceable;
- all eleven open questions preserved unresolved;
- all twenty provisional entries visibly marked; and
- all downstream QA ranges consistent.

No remaining remediation is required.

---

# 4. Overall assessment

REM-11 is structurally complete and substantively faithful across all 327 entries.

The review confirmed correct treatment of:

- Relay Ecosystem definition, purpose and role separation;
- all twenty-eight primary v0.1 roles;
- Identity Controller, Relay Identity and Recovery Authority boundaries;
- Provider, Repository Service, Authorisation Service and Blob Storage Provider authority;
- Mirrors, Backups, Migration Services and Applications;
- Application Controllers, Automation Services and AI Services;
- Resolvers, Discovery Services, Indexers and Feed Generators;
- Schema Publishers, Schema Registries and Independent Verifiers;
- Witnesses, Transparency Services and Credential roles;
- Moderation Label Providers and Relay Governance;
- combined roles, role-bound access and first-party Applications;
- explicit authority, least authority, delegation and sub-processors;
- role identity, Manifests, verification, reputation and actor interactions;
- all prohibited-role-confusion cases;
- minimum, multi-role, material-change and undeclared-role declarations;
- required Controller, service-role and audit capabilities;
- all fifteen Ecosystem Roles invariants;
- the multi-role company compliance scenario;
- all eleven open design questions;
- all nineteen Section 87 provisional decisions;
- the provisional exact role-Identifier boundary; and
- the Section 88 core ecosystem principle.

---

# 5. Normative-strength review

## Mandatory requirements

Source “must”, “cannot” and declarative authority boundaries remain mandatory. These include:

- no silent cross-role authority;
- explicit role and valid-delegation authority;
- Provider replaceability and migration continuity;
- canonical Repository Service designation;
- Permission, revocation and purpose limitations;
- independent verification evidence;
- role-bound access and disclosure;
- no authority merely from technical possession;
- limited, attributable and revocable delegation;
- required Controller capabilities; and
- all fifteen invariants.

## Recommended requirements

Source “should” statements retain recommendation strength, including:

- anti-lock-in purpose;
- Automation attribution;
- Transparency Service optionality;
- governance and commercial separation;
- combined-role disclosure;
- least authority;
- stable role identity where appropriate;
- role-Manifest publication;
- no universal service-reputation score;
- service-role declarations and capabilities; and
- role-audit capability.

## Permissions

Source “may” statements remain permissions and do not become obligations. Capability lists do not imply authority outside explicit role, Grant, designation or public-access scope.

## Negative requirements

Source prohibitions remain explicit. Hosting, storage, replication, indexing, verification, Schema publication, moderation, AI processing and shared corporate ownership do not create ownership, canonicality, broader purpose authority or identity control.

---

# 6. Non-normative material review

Thirty-one entries remain explicitly non-normative.

These include:

- multi-role organisation and role-confusion examples;
- Blob, Application, Discovery, Indexer and Credential Issuer examples;
- internal-barrier and technical-access illustrations;
- role-Identifier, verification-state and trust-label examples;
- least-authority, delegation and sub-processor examples;
- role-change and undeclared-role illustrations;
- literal compliance-scenario actors and Permission strings; and
- the Provider Compliance editorial handoff.

No illustrative actor, identifier, payload, service, policy, algorithm, deployment structure or legal classification becomes normative.

---

# 7. Open-question review

All eleven questions in Sections 76–86 remain unresolved:

1. role identity format;
2. role Manifest format;
3. combined-role enforcement;
4. Governance Body structure;
5. service certification;
6. AI Service identity;
7. sub-processor visibility;
8. role-specific legal responsibility;
9. role reputation;
10. Recovery Authority safeguards; and
11. service exit.

No answer, preferred option or hidden default is introduced.

---

# 8. Provisional-decision review

Twenty entries retain provisional status:

- `REM-11-195`: exact role-Identifier scheme; and
- `REM-11-307` through `REM-11-325`: all nineteen Section 87 v0.1 assumptions.

No provisional entry is described as settled permanent design.

---

# 9. Role-boundary review

The extraction consistently preserves these boundaries:

1. technical access does not create authority;
2. one role does not inherit another role's authority;
3. hosting does not create identity or Record ownership;
4. Application control does not create user identity control;
5. replication and indexing do not create canonical authority;
6. verification and witnessing do not create factual truth or ownership;
7. Schema publication does not create Record ownership;
8. moderation policy does not create protocol invalidity;
9. inference permission does not create training permission;
10. recovery authority does not become ordinary access;
11. governance does not become ecosystem ownership; and
12. shared corporate ownership does not remove role-specific Permission requirements.

---

# 10. Capability, invariant and scenario review

## Required capabilities

The extraction preserves:

- all nine Controller capabilities in Section 71;
- all ten recommended service-role capabilities in Section 72; and
- all six recommended audit facts in Section 73.

## Invariants

All fifteen Section 74 invariants remain individually numbered and mandatory.

## Compliance scenario

Section 75 preserves role-specific Provider, Application, Resolver, Indexer, AI and migration effects. Company names, person names, service names and literal Permission strings remain non-normative fixtures.

---

# 11. Review verdict

## Result: VERIFIED

The REM-11 extraction series is complete, continuous, traceable and faithful to the authoritative Ecosystem Roles Model.

The review found no unresolved extraction defect after the two title remediations.

REM-11 is ready to serve as the verified traceability basis for EA-05-11 catalogue drafting.

---

# Document status

**VERIFIED**
