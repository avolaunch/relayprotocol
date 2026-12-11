# EA-05-13 — Application and Client Compliance Requirements Catalogue

## Part 12 — Offline State, Migration, Caching and Deletion Handling

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Client Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines offline operation, post-migration reconnection, cache classification and freshness, and deletion handling under declared retention policy.

The authoritative design source remains `design-notes/13-application-and-client-compliance-model.md`.

---

# 2. Scope

This part covers Sections 56–60 and `REM-13-152–162`. Section 61 and later visibility-change requirements are deferred.

---

# 3. Requirements

---

## REL-CLI-141

### Title

Offline change permission

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

A local-first or offline Application **MAY** allow changes without an active connection.

### Rationale

This requirement preserves honest offline and cache state, migration continuity and policy-consistent deletion handling.

### Source

- REM-13-152
- `design-notes/13-application-and-client-compliance-model.md`, Sections 56–60

### Related Invariants

- CI-03
- CI-05
- CI-07

---

## REL-CLI-142

### Title

Offline-state distinctions

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

A local-first or offline Application **MUST** distinguish:

1. local-only state;
2. queued operations;
3. Repository-accepted state; and
4. conflicts.

### Rationale

This requirement preserves honest offline and cache state, migration continuity and policy-consistent deletion handling.

### Source

- REM-13-153
- `design-notes/13-application-and-client-compliance-model.md`, Sections 56–60

### Related Invariants

- CI-03
- CI-05
- CI-07

---

## REL-CLI-143

### Title

No offline canonical-publication implication

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** imply successful canonical publication while offline.

### Rationale

This requirement preserves honest offline and cache state, migration continuity and policy-consistent deletion handling.

### Source

- REM-13-154
- `design-notes/13-application-and-client-compliance-model.md`, Sections 56–60

### Related Invariants

- CI-03
- CI-05
- CI-07

---

## REL-CLI-144

### Title

Post-migration Application reconnection

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

After Provider migration, an Application **MUST**:

1. refresh identity resolution;
2. verify the new Identity Document;
3. identify the new service endpoints;
4. validate its continuing Permission Grant;
5. obtain new Provider-issued credentials;
6. re-establish Event subscriptions; and
7. resume from the migration boundary.

### Rationale

This requirement preserves honest offline and cache state, migration continuity and policy-consistent deletion handling.

### Source

- REM-13-155
- `design-notes/13-application-and-client-compliance-model.md`, Sections 56–60

### Related Invariants

- CI-03
- CI-05
- CI-07

---

## REL-CLI-145

### Title

No permanent binding to cached Provider URL

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** bind the user permanently to a cached Provider URL.

### Rationale

This requirement preserves honest offline and cache state, migration continuity and policy-consistent deletion handling.

### Source

- REM-13-156
- `design-notes/13-application-and-client-compliance-model.md`, Sections 56–60

### Related Invariants

- CI-03
- CI-05
- CI-07

---

## REL-CLI-146

### Title

Recommended cache classifications

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Applications **SHOULD** distinguish:

1. temporary cache;
2. offline working copy;
3. retained external copy;
4. derived index; and
5. canonical Relay Record.

### Rationale

This requirement preserves honest offline and cache state, migration continuity and policy-consistent deletion handling.

### Source

- REM-13-157
- `design-notes/13-application-and-client-compliance-model.md`, Sections 56–60

### Related Invariants

- CI-03
- CI-05
- CI-07

---

## REL-CLI-147

### Title

No interchangeable cache-category representation

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Temporary cache, offline working copy, retained external copy, derived index and canonical Relay Record **MUST NOT** be represented interchangeably.

### Rationale

This requirement preserves honest offline and cache state, migration continuity and policy-consistent deletion handling.

### Source

- REM-13-158
- `design-notes/13-application-and-client-compliance-model.md`, Sections 56–60

### Related Invariants

- CI-03
- CI-05
- CI-07

---

## REL-CLI-148

### Title

Recommended cached-Record metadata

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Cached Records **SHOULD** retain:

1. Record URI;
2. observed version;
3. retrieval time; and
4. source Repository Head where relevant.

### Rationale

This requirement preserves honest offline and cache state, migration continuity and policy-consistent deletion handling.

### Source

- REM-13-159
- `design-notes/13-application-and-client-compliance-model.md`, Sections 56–60

### Related Invariants

- CI-03
- CI-05
- CI-07

---

## REL-CLI-149

### Title

Risk- and expectation-based cache refresh

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

An Application **SHOULD** refresh cached Records according to risk and user expectations.

### Rationale

This requirement preserves honest offline and cache state, migration continuity and policy-consistent deletion handling.

### Source

- REM-13-160
- `design-notes/13-application-and-client-compliance-model.md`, Sections 56–60

### Related Invariants

- CI-03
- CI-05
- CI-07

---

## REL-CLI-150

### Title

Declared retention policy after canonical deletion

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

After receiving or discovering canonical deletion, an Application **MUST** follow its declared retention policy.

### Rationale

This requirement preserves honest offline and cache state, migration continuity and policy-consistent deletion handling.

### Source

- REM-13-161
- `design-notes/13-application-and-client-compliance-model.md`, Sections 56–60

### Related Invariants

- CI-03
- CI-05
- CI-07

---

## REL-CLI-151

### Title

Recommended deletion-response actions

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

After receiving or discovering canonical deletion, an Application **SHOULD**:

1. remove the Record from active views;
2. stop distributing it;
3. update indexes;
4. retain only permitted metadata; and
5. disclose legal or archival exceptions.

### Rationale

This requirement preserves honest offline and cache state, migration continuity and policy-consistent deletion handling.

### Source

- REM-13-162
- `design-notes/13-application-and-client-compliance-model.md`, Sections 56–60

### Related Invariants

- CI-03
- CI-05
- CI-07

---

# 4. Non-Normative Material Accounting

No independently numbered non-normative entry occurs in this range. No offline merge algorithm, credential flow, cache duration or retention period is selected.

---

# 5. Consolidation and Traceability Record

Every identifier in `REM-13-152–162` appears in a Source field. All offline states, migration actions, cache categories, freshness fields and deletion responses remain represented.

---

# 6. Editorial QA

- Coverage: Sections 56–60; `REM-13-152–162`.
- Numbering: `REL-CLI-141–151`, continuous after `REL-CLI-140`.
- Normative entries: 11.
- Offline changes remain permitted while publication accuracy remains mandatory.
- All migration-reconnection actions remain mandatory.
- Cache classification and freshness retain SHOULD strength.
- Declared retention policy remains binding after canonical deletion.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 12 preserves migration and offline continuity without conflating local, cached and canonical state.

This part is ready for founder review and later canonical assembly.
