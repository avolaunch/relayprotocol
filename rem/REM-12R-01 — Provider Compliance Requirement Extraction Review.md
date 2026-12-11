# REM-12R-01 — Provider Compliance Requirement Extraction Review

## Document status

**Canonical requirement-extraction review**

This document reviews the completed REM-12 extraction series against the authoritative source model, `design-notes/12-provider-compliance-model.md`.

The review covers all twenty-five extraction parts, Sections 1–124 and identifiers `REM-12-001` through `REM-12-251`.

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
7. preservation of Provider replaceability and Provider-independent Identity authority;
8. preservation of Repository, export, migration, Application, Event, Blob and security controls;
9. preservation of privacy, operational, policy, version and conformance boundaries;
10. preservation of non-normative scenarios and non-compliant examples;
11. preservation of unresolved questions;
12. preservation of provisional Relay v0.1 decisions;
13. independent traceability of all twenty Provider invariants;
14. preservation of Full Relay Provider and specialised-profile distinctions; and
15. separation of the Provider Compliance Model from the Application Compliance handoff.

The review does not redesign the Provider Compliance Model or resolve its open questions.

---

# 2. Coverage and numbering audit

| Parts | Source sections | Requirement range | Result |
|---|---:|---:|---|
| 1–5 | 1–25 | REM-12-001–070 | Covered |
| 6–10 | 26–50 | REM-12-071–121 | Covered |
| 11–15 | 51–75 | REM-12-122–169 | Covered |
| 16–20 | 76–100 | REM-12-170–209 | Covered |
| 21–25 | 101–124 | REM-12-210–251 | Covered |

## Numbering result

- 251 identifiers are present.
- The sequence is continuous from `REM-12-001` through `REM-12-251`.
- No duplicate identifier is present.
- No duplicate title is present.
- No duplicate requirement text is present.
- Every normative entry contains **Source**, **Requirement** and **Classification**.
- All part ranges and QA endpoints agree with the cross-file sequence.

Parts 22–24 correctly allocate no identifiers because their source blocks contain only non-compliant examples and unresolved questions. Each source section in those parts has an explicit accounting or open-question record.

## Section coverage result

All 124 source sections are represented.

Section 124’s core Provider principle is extracted. Its closing handoff to the Relay Application Compliance Model remains non-normative editorial context.

---

# 3. Review findings

No extraction defect requiring remediation was found.

The completed series was checked across all twenty-five parts:

- 251 continuous, unique identifiers;
- no duplicate titles or requirement text;
- no missing Source, Requirement or Classification fields;
- all 124 source sections covered;
- all twenty Provider invariants independently traceable;
- all thirty-six Full Relay Provider operation equivalents preserved;
- all seven non-compliant examples retained as examples;
- the Provider Alpha compliance scenario retained as non-normative;
- all thirteen open questions preserved unresolved;
- all twenty-two provisional entries visibly marked; and
- all zero-identifier source-accounting parts explicitly justified.

No remediation commit is required.

---

# 4. Overall assessment

REM-12 is structurally complete and substantively faithful across all 251 entries.

The review confirmed correct treatment of:

- Provider definition, purpose, profiles, compliance levels and Manifest disclosure;
- Provider-independent Identity, authority, export, handle and termination controls;
- canonical Repository identifiers, authorised Commits, Repository Heads and history integrity;
- unknown Schema, extension and Record-version preservation;
- deletion accuracy, fork handling and independent verification;
- standard export, completeness, availability, verification and encryption;
- operational migration, source and destination duties, charging and refusal;
- Migration Receipts, emergency restoration and continuity disclosure;
- third-party Application access, first-party neutrality and Permission enforcement;
- partial approval, revocation, activity visibility and Application replacement;
- Event availability, correctness, retry safety, gap recovery and migration boundaries;
- Blob integrity, portability, access, deletion and decryption authority;
- secure transport, key protection, rotation, least privilege and administrative audit;
- incident reporting, compromise containment, recovery and abuse prevention;
- role-separated processing, minimisation, confidentiality, logging and retention;
- backup, recovery, shutdown, retirement and disappearance resilience;
- Provider policy, suspension, moderation and portability;
- version negotiation, deprecation, backward preservation and extensions;
- conformance testing, reports, continuous compliance, audit and claim accuracy;
- user-facing ownership, connected-service, export, migration and suspension interfaces;
- required Full Relay Provider operations and specialised-profile limits;
- all twenty Provider invariants;
- the compliance scenario and seven non-compliant examples;
- all thirteen open design questions;
- all twenty-one Section 123 provisional decisions;
- the additional provisional Event-capability entry at `REM-12-110`; and
- the Section 124 core Provider principle.

---

# 5. Normative-strength review

## Mandatory requirements

Source “must”, “cannot”, “required” and invariant statements remain mandatory. These include:

- Provider replaceability and Identifier continuity;
- authority separation and authorised Commit control;
- preservation of unknown valid data;
- independently verifiable export;
- operational migration and cutover integrity;
- Permission and revocation enforcement;
- protected Event and Blob access;
- secure transport and key handling;
- accurate suspension, policy and compliance representations;
- Full Relay Provider operation coverage; and
- all twenty Provider invariants.

## Recommended requirements

Source “should” statements retain recommendation strength, including:

- fork-safety capabilities;
- periodic export and backup synchronisation;
- Migration Receipt support;
- Application activity visibility;
- least privilege and administrative attribution;
- incident disclosure and recovery safeguards;
- data minimisation and practical access logging;
- read-only failure handling;
- shutdown, retirement and disappearance resilience;
- deprecation and backward preservation;
- sandbox support and interface disclosures.

## Permissions

Source “may” statements remain permissions. They include proportionate export controls, reasonable migration charges, abuse controls, policy enforcement, lawful suspension restrictions, Record-service refusal, profile-specific thresholds and audit support.

Permissions do not create authority beyond the applicable role, law, security requirement, profile, Permission Grant or Controller decision.

## Negative requirements

Source prohibitions remain explicit. Provider hosting, tokens, policy, suspension, proprietary extensions, first-party Applications, encryption and technical possession do not create Identity ownership, portable authority, protocol invalidity, broader Permission, canonicality or lawful migration lock-in.

---

# 6. Non-normative material review

The extraction preserves non-normative material without promoting it into requirements.

This includes:

- evidence, state, refusal, resilience and moderation examples;
- possible service-status values;
- administrative-action and compromise-containment scenarios;
- optional-service and transparency-metric examples;
- the complete Provider Alpha compliance scenario;
- download-only portability;
- Provider-owned Identity;
- proprietary-Record loss;
- first-party lock-in;
- hidden AI processing;
- migration without cutover integrity; and
- unverifiable export.

No illustrative actor, Provider, Identifier, duration, payload, algorithm, implementation, policy or certification structure becomes normative.

---

# 7. Open-question review

All thirteen questions in Sections 110–122 remain unresolved:

1. minimum compliance profile;
2. mandatory recovery independence;
3. export timing;
4. migration pricing;
5. Event retention;
6. Commit and Tombstone history retention;
7. private encryption and key portability;
8. Provider transparency metrics;
9. certification governance;
10. legitimate first-party advantages;
11. suspension portability;
12. jurisdiction disclosure; and
13. long-term source-code requirements.

No answer, threshold, preferred governance body or hidden default is introduced.

The current provisional Relay v0.1 open-source position remains separately traceable without resolving the long-term source-code question.

---

# 8. Provisional-decision review

Twenty-two normative entries retain explicit provisional status:

- `REM-12-110`: provisional Relay v0.1 Event capabilities; and
- `REM-12-230` through `REM-12-250`: all twenty-one Section 123 Provider decisions.

No provisional entry is described as settled permanent design.

---

# 9. Provider-boundary review

The extraction consistently preserves these boundaries:

1. hosting does not create Identity ownership;
2. Provider-specific tokens do not create portable Identity authority;
3. Provider policy does not become protocol invalidity;
4. first-party Applications do not receive hidden protocol authority;
5. Application revocation does not delete prior canonical Records;
6. technical storage access does not authorise unrelated secondary processing;
7. export is not represented as completed operational migration;
8. source writes stop after valid migration cutover;
9. Backup and Mirror state is not canonical without valid activation authority;
10. suspension does not automatically terminate Identity;
11. proprietary extensions do not become Relay core;
12. sandbox behaviour does not prove production compliance; and
13. lawful Provider operation does not permit technical indispensability.

---

# 10. Operations, invariants and scenario review

## Required operations

All thirty-six Section 100 Full Relay Provider operation equivalents remain present in `REM-12-208`.

The specialised-profile limitation remains independently preserved in `REM-12-209`.

## Invariants

All twenty Section 101 invariants remain individually numbered and mandatory as `REM-12-210` through `REM-12-229`.

## Compliance scenario

Section 102 remains a non-normative end-to-end fixture covering Identity creation, Record creation, unknown-Schema preservation, export, revocation, Application replacement, migration, residual-data handling and independent testing.

No literal actor, Provider, Identifier, Record URI, retention duration or sequence is made normative.

---

# 11. Review verdict

## Result: VERIFIED

The REM-12 extraction series is complete, continuous, traceable and faithful to the authoritative Provider Compliance Model.

The review found no extraction defect requiring remediation.

REM-12 is ready to serve as the verified traceability basis for EA-05-12 catalogue drafting.

---

# Document status

**VERIFIED**
