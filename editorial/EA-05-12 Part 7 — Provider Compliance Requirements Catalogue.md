# EA-05-12 — Provider Compliance Requirements Catalogue

## Part 7 — Operational Migration Duties, Charges and Refusal

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Provider Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines operational migration, source and destination duties, migration charging boundaries and reasoned refusal.

The authoritative design source remains `design-notes/12-provider-compliance-model.md`.

---

# 2. Scope

This part covers Sections 31–35 and `REM-12-082–090`. Section 36 and later Migration Receipt requirements are deferred.

---

# 3. Requirements

---

## REL-PRV-078

### Title

Operational migration support

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

A compliant Provider **MUST** support operational migration, not merely export, including:

1. destination authorisation;
2. Repository transfer;
3. Blob transfer or verified reference transfer;
4. integrity verification;
5. incremental synchronisation;
6. cutover;
7. Identity Document update;
8. source-write deactivation; and
9. transitional redirection, where supported.

### Rationale

This requirement preserves operational migration, explicit source and destination responsibility, non-obstructive charging and safely reasoned refusal.

### Source

- REM-12-082
- `design-notes/12-provider-compliance-model.md`, Sections 31–35

### Related Invariants

- CI-03
- CI-08

---

## REL-PRV-079

### Title

Source Provider migration duties

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

A Provider acting as a migration source **MUST**:

1. verify migration authority;
2. produce the required export;
3. expose the Migration Snapshot Head;
4. transfer or expose required data;
5. preserve changes created during transfer;
6. provide final synchronisation;
7. participate in final-head agreement;
8. stop accepting canonical writes after cutover; and
9. disclose residual-data retention.

### Rationale

This requirement preserves operational migration, explicit source and destination responsibility, non-obstructive charging and safely reasoned refusal.

### Source

- REM-12-083
- `design-notes/12-provider-compliance-model.md`, Sections 31–35

### Related Invariants

- CI-03
- CI-08

---

## REL-PRV-080

### Title

Destination Provider migration duties

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

A Provider acting as a migration destination **MUST**:

1. verify migration authority;
2. declare capabilities;
3. disclose unsupported features;
4. preserve unknown Schemas;
5. verify imported history;
6. verify Blobs;
7. confirm the final Repository Head;
8. avoid serving incomplete state as complete;
9. issue new operational credentials; and
10. activate only after valid cutover.

### Rationale

This requirement preserves operational migration, explicit source and destination responsibility, non-obstructive charging and safely reasoned refusal.

### Source

- REM-12-084
- `design-notes/12-provider-compliance-model.md`, Sections 31–35

### Related Invariants

- CI-03
- CI-08

---

## REL-PRV-081

### Title

No technical migration lock-in

**Level:** Operational

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** make migration technically impossible as a retention mechanism.

### Rationale

This requirement preserves operational migration, explicit source and destination responsibility, non-obstructive charging and safely reasoned refusal.

### Source

- REM-12-085
- `design-notes/12-provider-compliance-model.md`, Sections 31–35

### Related Invariants

- CI-03
- CI-08

---

## REL-PRV-082

### Title

Permitted reasonable migration charges

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

Reasonable migration charges **MAY** be permitted for:

1. very large data transfer;
2. physical media;
3. exceptional support; and
4. lawful outstanding obligations.

### Rationale

This requirement preserves operational migration, explicit source and destination responsibility, non-obstructive charging and safely reasoned refusal.

### Source

- REM-12-086
- `design-notes/12-provider-compliance-model.md`, Sections 31–35

### Related Invariants

- CI-03
- CI-08

---

## REL-PRV-083

### Title

Migration-charge disclosure

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** disclose migration charges.

### Rationale

This requirement preserves operational migration, explicit source and destination responsibility, non-obstructive charging and safely reasoned refusal.

### Source

- REM-12-087
- `design-notes/12-provider-compliance-model.md`, Sections 31–35

### Related Invariants

- CI-03
- CI-08

---

## REL-PRV-084

### Title

No artificial migration lock-in penalty

**Level:** Operational

**Normative Keyword:** **MUST NOT**

### Statement

Migration charges **MUST NOT** function as an artificial lock-in penalty.

### Rationale

This requirement preserves operational migration, explicit source and destination responsibility, non-obstructive charging and safely reasoned refusal.

### Source

- REM-12-088
- `design-notes/12-provider-compliance-model.md`, Sections 31–35

### Related Invariants

- CI-03
- CI-08

---

## REL-PRV-085

### Title

Reasoned migration refusal

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

Where a Provider cannot perform all or part of a migration, it **MUST** identify the reason.

### Rationale

This requirement preserves operational migration, explicit source and destination responsibility, non-obstructive charging and safely reasoned refusal.

### Source

- REM-12-089
- `design-notes/12-provider-compliance-model.md`, Sections 31–35

### Related Invariants

- CI-03
- CI-08

---

## REL-PRV-086

### Title

No avoidably generic migration refusal

**Level:** Operational

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** give only a generic migration-refusal explanation where a more precise explanation can safely be provided.

### Rationale

This requirement preserves operational migration, explicit source and destination responsibility, non-obstructive charging and safely reasoned refusal.

### Source

- REM-12-090
- `design-notes/12-provider-compliance-model.md`, Sections 31–35

### Related Invariants

- CI-03
- CI-08

---

# 4. Non-Normative Material Accounting

Section 35’s legal prohibition, invalid authority, unresolved Identity compromise, destination incompatibility, active Repository fork, unavailable encryption key and temporary infrastructure failure remain illustrative possible refusal reasons.

The literal “Migration unavailable” text remains an example of an insufficient generic refusal, not a prescribed response string.

---

# 5. Consolidation and Traceability Record

Every identifier in `REM-12-082–090` appears in a Source field. Operational-migration components, source duties, destination duties, charging permission, charge disclosure, lock-in prohibition and refusal precision remain independently traceable.

---

# 6. Editorial QA

- Coverage: Sections 31–35; `REM-12-082–090`.
- Numbering: `REL-PRV-078–086`.
- Normative entries: 9.
- Migration support remains operational rather than export-only.
- Source and destination duties retain their complete source-derived sets.
- Reasonable charges remain separate from mandatory disclosure and the lock-in-penalty prohibition.
- Refusal precision remains qualified by safe provision.
- No possible refusal reason becomes a mandatory or exhaustive ground.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 7 preserves operational cutover integrity and non-obstructive departure without choosing migration protocols, prices or refusal codes.

This part is ready for founder review and later canonical assembly.
