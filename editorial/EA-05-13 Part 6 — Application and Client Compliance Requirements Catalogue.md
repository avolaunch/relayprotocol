# EA-05-13 — Application and Client Compliance Requirements Catalogue

## Part 6 — Canonical Writes, Drafts, Concurrency and Deletion

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Client Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines canonical write acceptance, local-draft disclosure, pending-operation state, optimistic concurrency and distinctions among deletion, erasure, local hiding and moderation.

The authoritative design source remains `design-notes/13-application-and-client-compliance-model.md`.

---

# 2. Scope

This part covers Sections 26–30 and `REM-13-080–092`. Section 31 and later restoration requirements are deferred.

---

# 3. Requirements

---

## REL-CLI-075

### Title

No premature published or saved claim

**Level:** Operational

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** tell the user that a change is safely published or saved before the Repository accepts it.

### Rationale

This requirement preserves accurate canonical-write status, draft and pending-operation traceability, conflict-safe editing and distinct deletion semantics.

### Source

- REM-13-080
- `design-notes/13-application-and-client-compliance-model.md`, Sections 26–30

### Related Invariants

- CI-05
- CI-07
- CI-10

---

## REL-CLI-076

### Title

Recommended write-state distinctions

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

An Application interface **SHOULD** distinguish:

1. local draft;
2. pending synchronisation;
3. submitted;
4. accepted into the Relay Repository;
5. rejected; and
6. conflict detected.

### Rationale

This requirement preserves accurate canonical-write status, draft and pending-operation traceability, conflict-safe editing and distinct deletion semantics.

### Source

- REM-13-081
- `design-notes/13-application-and-client-compliance-model.md`, Sections 26–30

### Related Invariants

- CI-05
- CI-07
- CI-10

---

## REL-CLI-077

### Title

Local draft storage

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

Applications **MAY** store local drafts.

### Rationale

This requirement preserves accurate canonical-write status, draft and pending-operation traceability, conflict-safe editing and distinct deletion semantics.

### Source

- REM-13-082
- `design-notes/13-application-and-client-compliance-model.md`, Sections 26–30

### Related Invariants

- CI-05
- CI-07
- CI-10

---

## REL-CLI-078

### Title

Accurate draft-location and canonicality disclosure

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

An Application **MUST** accurately disclose whether a draft is:

1. only on the current device;
2. in Application cloud storage;
3. synchronised as a private Relay Record; or
4. accepted into the canonical Repository.

### Rationale

This requirement preserves accurate canonical-write status, draft and pending-operation traceability, conflict-safe editing and distinct deletion semantics.

### Source

- REM-13-083
- `design-notes/13-application-and-client-compliance-model.md`, Sections 26–30

### Related Invariants

- CI-05
- CI-07
- CI-10

---

## REL-CLI-079

### Title

No false canonical or backup representation for local drafts

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A local draft **MUST NOT** be presented as canonical or fully backed up when it is not.

### Rationale

This requirement preserves accurate canonical-write status, draft and pending-operation traceability, conflict-safe editing and distinct deletion semantics.

### Source

- REM-13-084
- `design-notes/13-application-and-client-compliance-model.md`, Sections 26–30

### Related Invariants

- CI-05
- CI-07
- CI-10

---

## REL-CLI-080

### Title

Pending-operation information

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

A pending operation **MUST** retain enough information to determine:

1. target Record URI;
2. expected Record version;
3. intended operation;
4. Application Identity;
5. local timestamp; and
6. synchronisation status.

### Rationale

This requirement preserves accurate canonical-write status, draft and pending-operation traceability, conflict-safe editing and distinct deletion semantics.

### Source

- REM-13-085
- `design-notes/13-application-and-client-compliance-model.md`, Sections 26–30

### Related Invariants

- CI-05
- CI-07
- CI-10

---

## REL-CLI-081

### Title

Conflict handling before acceptance

**Level:** Operational

**Normative Keyword:** **MUST / MUST NOT**

### Statement

If Repository state changes before acceptance, an Application **MUST** handle the conflict and **MUST NOT** silently overwrite the changed state.

### Rationale

This requirement preserves accurate canonical-write status, draft and pending-operation traceability, conflict-safe editing and distinct deletion semantics.

### Source

- REM-13-086
- `design-notes/13-application-and-client-compliance-model.md`, Sections 26–30

### Related Invariants

- CI-05
- CI-07
- CI-10

---

## REL-CLI-082

### Title

Optimistic-concurrency reference

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

An Editing Application **MUST** submit the Record version or Repository Head against which an update was prepared.

### Rationale

This requirement preserves accurate canonical-write status, draft and pending-operation traceability, conflict-safe editing and distinct deletion semantics.

### Source

- REM-13-087
- `design-notes/13-application-and-client-compliance-model.md`, Sections 26–30

### Related Invariants

- CI-05
- CI-07
- CI-10

---

## REL-CLI-083

### Title

Advanced-state conflict response

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

If canonical state has advanced, an Application **SHOULD**:

1. refresh;
2. compare changes;
3. offer merge;
4. preserve the user's work; and
5. request explicit overwrite where permitted.

### Rationale

This requirement preserves accurate canonical-write status, draft and pending-operation traceability, conflict-safe editing and distinct deletion semantics.

### Source

- REM-13-088
- `design-notes/13-application-and-client-compliance-model.md`, Sections 26–30

### Related Invariants

- CI-05
- CI-07
- CI-10

---

## REL-CLI-084

### Title

No silent last-write-wins without Schema authority

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** use silent last-write-wins behaviour for canonical edits unless the applicable Schema explicitly defines that behaviour.

### Rationale

This requirement preserves accurate canonical-write status, draft and pending-operation traceability, conflict-safe editing and distinct deletion semantics.

### Source

- REM-13-089
- `design-notes/13-application-and-client-compliance-model.md`, Sections 26–30

### Related Invariants

- CI-05
- CI-07
- CI-10

---

## REL-CLI-085

### Title

Permission-qualified deletion request

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

An Application **MAY** request deletion only when its Permission Grant allows it.

### Rationale

This requirement preserves accurate canonical-write status, draft and pending-operation traceability, conflict-safe editing and distinct deletion semantics.

### Source

- REM-13-090
- `design-notes/13-application-and-client-compliance-model.md`, Sections 26–30

### Related Invariants

- CI-05
- CI-07
- CI-10

---

## REL-CLI-086

### Title

Recommended deletion-state explanation

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

An Application interface **SHOULD** explain the difference between:

1. removing a Record from the Application's view;
2. deleting the canonical Record;
3. requesting content erasure;
4. hiding a Record locally; and
5. applying an Application moderation decision.

### Rationale

This requirement preserves accurate canonical-write status, draft and pending-operation traceability, conflict-safe editing and distinct deletion semantics.

### Source

- REM-13-091
- `design-notes/13-application-and-client-compliance-model.md`, Sections 26–30

### Related Invariants

- CI-05
- CI-07
- CI-10

---

## REL-CLI-087

### Title

No conflation of deletion-related actions

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** conflate removal from its view, canonical Record deletion, content erasure, local hiding or an Application moderation decision.

### Rationale

This requirement preserves accurate canonical-write status, draft and pending-operation traceability, conflict-safe editing and distinct deletion semantics.

### Source

- REM-13-092
- `design-notes/13-application-and-client-compliance-model.md`, Sections 26–30

### Related Invariants

- CI-05
- CI-07
- CI-10

---

# 4. Non-Normative Material Accounting

No independently numbered non-normative entry occurs in this range. Interface-state labels remain semantic distinctions rather than mandatory wording or visual treatment.

---

# 5. Consolidation and Traceability Record

Every identifier in `REM-13-080–092` appears in a Source field. All write states, draft states, pending-operation fields, conflict responses and deletion-related actions remain represented.

---

# 6. Editorial QA

- Coverage: Sections 26–30; `REM-13-080–092`.
- Numbering: `REL-CLI-075–087`, continuous after `REL-CLI-074`.
- Normative entries: 13.
- Safe publication remains contingent on Repository acceptance.
- Silent overwrite and silent last-write-wins remain prohibited with the Schema-defined exception preserved.
- Deletion remains Permission-qualified and distinct from erasure, hiding and moderation.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 6 preserves canonical acceptance and conflict semantics without selecting an interface, merge algorithm or deletion mechanism.

This part is ready for founder review and later canonical assembly.
