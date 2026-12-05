# EA-05-11 — Ecosystem Roles Requirements Catalogue

## Part 17 — Open Questions, Provisional Decisions and Core Principle

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Ecosystem Roles  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the unresolved questions, provisional v0.1 role decisions, core ecosystem principle and Provider Compliance handoff.

The authoritative design source remains `design-notes/11-ecosystem-roles.md`.

---

# 2. Scope

This part covers Sections 76–88 and `REM-11-296–327`. There are no later sections in the authoritative Ecosystem Roles design note.

---

# 3. Requirements

---

## REL-ECO-265

### Title

Core ecosystem authority principle

**Level:** Architectural

**Normative Keyword:** **MUST / MUST NOT**

### Statement

In Relay, authority **MUST** belong only to the role explicitly granted to an actor, and a company **MUST NOT** gain control over a person's digital continuity merely by performing several useful services around it.

### Rationale

This requirement preserves explicit role authority, bounded delegation, portable identity and verifiable responsibility across the Relay ecosystem.

### Source

- REM-11-326
- `design-notes/11-ecosystem-roles.md`, Sections 76–88

### Related Invariants

- CI-04
- CI-08
- CI-12

---

# 4. Non-Normative, Unresolved and Provisional Material Accounting

- `REM-11-296`: Role identity format remains unresolved.
- `REM-11-297`: Role manifest format remains unresolved.
- `REM-11-298`: Combined-role enforcement remains unresolved.
- `REM-11-299`: Governance Body structure remains unresolved.
- `REM-11-300`: Service certification remains unresolved.
- `REM-11-301`: AI Service identity remains unresolved.
- `REM-11-302`: Sub-processor visibility remains unresolved.
- `REM-11-303`: Role-specific legal responsibility remains unresolved.
- `REM-11-304`: Role reputation remains unresolved.
- `REM-11-305`: Recovery Authority safeguards remains unresolved.
- `REM-11-306`: Service exit remains unresolved.
- `REM-11-307`: Multi-role organisation assumption remains provisional.
- `REM-11-308`: Separate role declaration assumption remains provisional.
- `REM-11-309`: Role-bound and purpose-bound authority assumption remains provisional.
- `REM-11-310`: Stable Application identity and Manifest assumption remains provisional.
- `REM-11-311`: Replaceable Provider assumption remains provisional.
- `REM-11-312`: Designated Repository Service assumption remains provisional.
- `REM-11-313`: Verifiable Resolver-result assumption remains provisional.
- `REM-11-314`: Derived Indexer and Feed views assumption remains provisional.
- `REM-11-315`: Non-canonical Mirror and Backup assumption remains provisional.
- `REM-11-316`: Controller-authorised Migration Service assumption remains provisional.
- `REM-11-317`: Recovery and ordinary access separation assumption remains provisional.
- `REM-11-318`: Schema Publisher ownership boundary assumption remains provisional.
- `REM-11-319`: Verifier and Witness authority boundary assumption remains provisional.
- `REM-11-320`: Credential-role separation assumption remains provisional.
- `REM-11-321`: AI activity separation assumption remains provisional.
- `REM-11-322`: First-party Application parity assumption remains provisional.
- `REM-11-323`: Cross-role data-use disclosure assumption remains provisional.
- `REM-11-324`: Non-global-Provider Governance Body assumption remains provisional.
- `REM-11-325`: Subsequent compliance-requirement assumption remains provisional.
- `REM-11-327`: Provider Compliance Model handoff is non-normative remains non-normative.

Open questions remain unresolved. Provisional v0.1 decisions remain explicitly provisional and outside ordinary requirement numbering. The Provider Compliance handoff remains non-normative.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-11-296–327` appears in a Source field. Every non-normative, unresolved or provisional entry remains explicitly accounted for. Conditions, exceptions, lists and authority qualifications remain source ordered.

---

# 6. Editorial QA

- Coverage: Sections 76–88; `REM-11-296–327`.
- Numbering: `REL-ECO-265–265`, continuous after `REL-ECO-264`.
- Normative entries: 1; accounted non-normative, unresolved or provisional entries: 31.
- Statements preserve source modals, conditions, prohibitions and qualifications.
- No non-normative example, open question or provisional decision is promoted.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 17 preserves role-bound authority and keeps canonicality, ownership, purpose limitation, migration and digital continuity boundaries explicit.

This part is ready for founder review and later canonical assembly.
