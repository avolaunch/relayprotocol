# REM-13 Part 6 — Application and Client Compliance Requirement Extraction Matrix (Sections 26–30)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 26–30 of `design-notes/13-application-and-client-compliance-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-13 sequence from `REM-13-079`.

---

## Extraction scope

This part covers canonical write acceptance, local-draft disclosure, pending-operation state, optimistic concurrency and distinctions among deletion, erasure, local hiding and moderation.

Requirement identifiers continue at `REM-13-080`.

---

## REM-13-080 — No premature published or saved claim

**Source**  
Section 26 prohibits telling a user that a change is safely published or saved before Repository acceptance.

**Requirement**  
An Application **MUST NOT** tell the user that a change is safely published or saved before the Repository accepts it.

**Classification**  
Canonical write; Repository acceptance; publication state; save state; prohibition.

---

## REM-13-081 — Recommended write-state distinctions

**Source**  
Section 26 recommends that the interface distinguish six write states.

**Requirement**  
An Application interface **SHOULD** distinguish:

1. local draft;
2. pending synchronisation;
3. submitted;
4. accepted into the Relay Repository;
5. rejected; and
6. conflict detected.

**Classification**  
Canonical write; interface state; synchronisation; acceptance; rejection; conflict.

---

## REM-13-082 — Local draft storage

**Source**  
Section 27 permits Applications to store local drafts.

**Requirement**  
Applications **MAY** store local drafts.

**Classification**  
Local draft; storage; permission.

---

## REM-13-083 — Accurate draft-location and canonicality disclosure

**Source**  
Section 27 requires accurate disclosure of a draft's storage and canonicality state.

**Requirement**  
An Application **MUST** accurately disclose whether a draft is:

1. only on the current device;
2. in Application cloud storage;
3. synchronised as a private Relay Record; or
4. accepted into the canonical Repository.

**Classification**  
Local draft; location; synchronisation; canonicality; disclosure.

---

## REM-13-084 — No false canonical or backup representation for local drafts

**Source**  
Section 27 prohibits presenting a local draft as canonical or fully backed up when it is not.

**Requirement**  
A local draft **MUST NOT** be presented as canonical or fully backed up when it is not.

**Classification**  
Local draft; canonicality; backup state; representation; prohibition.

---

## REM-13-085 — Pending-operation information

**Source**  
Section 28 lists information a pending operation must retain.

**Requirement**  
A pending operation **MUST** retain enough information to determine:

1. target Record URI;
2. expected Record version;
3. intended operation;
4. Application Identity;
5. local timestamp; and
6. synchronisation status.

**Classification**  
Pending operation; Record URI; version; Application Identity; timestamp; synchronisation.

---

## REM-13-086 — Conflict handling before acceptance

**Source**  
Section 28 requires conflict handling rather than silent overwrite when Repository state changes before acceptance.

**Requirement**  
If Repository state changes before acceptance, an Application **MUST** handle the conflict and **MUST NOT** silently overwrite the changed state.

**Classification**  
Pending operation; Repository state; conflict; silent overwrite; mandatory handling and prohibition.

---

## REM-13-087 — Optimistic-concurrency reference

**Source**  
Section 29 requires Editing Applications to submit the version or Repository Head against which an update was prepared.

**Requirement**  
An Editing Application **MUST** submit the Record version or Repository Head against which an update was prepared.

**Classification**  
Optimistic concurrency; Editing Application; Record version; Repository Head.

---

## REM-13-088 — Advanced-state conflict response

**Source**  
Section 29 recommends actions when canonical state has advanced.

**Requirement**  
If canonical state has advanced, an Application **SHOULD**:

1. refresh;
2. compare changes;
3. offer merge;
4. preserve the user's work; and
5. request explicit overwrite where permitted.

**Classification**  
Optimistic concurrency; advanced canonical state; merge; work preservation; explicit overwrite.

---

## REM-13-089 — No silent last-write-wins without Schema authority

**Source**  
Section 29 states that silent last-write-wins is non-compliant for canonical edits unless the Schema explicitly defines it.

**Requirement**  
An Application **MUST NOT** use silent last-write-wins behaviour for canonical edits unless the applicable Schema explicitly defines that behaviour.

**Classification**  
Canonical edit; last-write-wins; Schema-defined behaviour; prohibition and exception.

---

## REM-13-090 — Permission-qualified deletion request

**Source**  
Section 30 permits an Application to request deletion only when its Permission Grant allows it.

**Requirement**  
An Application **MAY** request deletion only when its Permission Grant allows it.

**Classification**  
Record deletion; Permission Grant; qualified permission.

---

## REM-13-091 — Recommended deletion-state explanation

**Source**  
Section 30 recommends explaining five distinct removal, deletion, erasure, hiding and moderation actions.

**Requirement**  
An Application interface **SHOULD** explain the difference between:

1. removing a Record from the Application's view;
2. deleting the canonical Record;
3. requesting content erasure;
4. hiding a Record locally; and
5. applying an Application moderation decision.

**Classification**  
Record deletion; content erasure; local hiding; moderation; interface explanation.

---

## REM-13-092 — No conflation of deletion-related actions

**Source**  
Section 30 prohibits conflating the listed deletion-related actions.

**Requirement**  
An Application **MUST NOT** conflate removal from its view, canonical Record deletion, content erasure, local hiding or an Application moderation decision.

**Classification**  
Record deletion; content erasure; local hiding; moderation; prohibition.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 26–30; Section 31 and later restoration requirements are excluded.
- Interface-state labels remain semantic distinctions rather than a fixed user-interface vocabulary.
- No merge algorithm, timestamp format, conflict-resolution strategy, deletion mechanism or moderation system is selected.

## Numbering verification

- Previous endpoint: `REM-13-079`.
- Current range: `REM-13-080` through `REM-13-092`.
- Thirteen identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All six write states, four draft states, six pending-operation fields, five advanced-state responses and five deletion-related actions remain represented.
- Repository acceptance, draft storage, pending synchronisation and canonical state remain distinct.

## Normative-language verification

- Safe publication and save claims remain contingent on Repository acceptance.
- Local draft storage remains permitted while disclosure and representation remain mandatory.
- Conflict handling prohibits silent overwrite.
- Advanced-state responses retain SHOULD strength.
- Silent last-write-wins retains the explicit Schema-defined exception.
- Deletion remains permitted only within the Permission Grant.

## Non-normative verification

- Illustrative interface labels generate no required wording, visual treatment or workflow.

## Editorial verification

- “Enough information to determine” remains attached to pending-operation fields.
- “Where permitted” remains attached to explicit overwrite.
- Canonical deletion remains distinct from content erasure, local hiding and moderation.
