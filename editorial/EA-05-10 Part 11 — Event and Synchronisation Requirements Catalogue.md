# EA-05-10 — Event and Synchronisation Requirements Catalogue

## Part 11 — Cursor Portability, Synchronisation Modes and Canonical Anchors

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Event and Synchronisation  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Provider-specific cursor limits, migration references, Synchronisation modes, verifiable anchors and ordered incremental Commit application.

The authoritative design source remains `design-notes/10-event-and-synchronisation-model.md`.

---

# 2. Scope

This part covers Sections 51–55 and `REM-10-156–167`. Section 56 and later Commit-based Synchronisation requirements are deferred.

---

# 3. Requirements

---

## REL-EVT-117

### Title

Provider-specific cursor portability boundary

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

A Provider-specific Event Cursor ****MUST** NOT** be assumed to be portable to another Provider.

### Rationale

The requirement anchors Synchronisation in verifiable canonical state rather than Provider-specific cursor continuity alone.

### Source

- REM-10-156
- `design-notes/10-event-and-synchronisation-model.md`, Sections 51–55

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-118

### Title

Migration continuity references

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

During migration, subscribers **MAY** use:

1. the final source Event Cursor;
2. the final source Repository Head;
3. the destination starting Event Cursor; and
4. migration-receipt mapping.

### Rationale

The requirement anchors Synchronisation in verifiable canonical state rather than Provider-specific cursor continuity alone.

### Source

- REM-10-157
- `design-notes/10-event-and-synchronisation-model.md`, Sections 51–55

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-119

### Title

Repository Head as stronger continuity anchor

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A migrated Repository Head **SHOULD** be preferred over a Provider-specific Event Cursor as the cross-Provider continuity anchor.

### Rationale

The requirement anchors Synchronisation in verifiable canonical state rather than Provider-specific cursor continuity alone.

### Source

- REM-10-158
- `design-notes/10-event-and-synchronisation-model.md`, Sections 51–55

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-120

### Title

Synchronisation definition

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

Synchronisation **MUST** be treated as the process of bringing a local or remote copy into agreement with canonical Repository state.

### Rationale

The requirement anchors Synchronisation in verifiable canonical state rather than Provider-specific cursor continuity alone.

### Source

- REM-10-159
- `design-notes/10-event-and-synchronisation-model.md`, Sections 51–55

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-121

### Title

Supported Synchronisation modes

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Relay **SHOULD** support:

1. full Synchronisation of the complete Repository or authorised scope;
2. incremental Synchronisation after a known Commit or Event Cursor;
3. collection Synchronisation of selected collections;
4. Record Synchronisation of one specific Record;
5. Snapshot Synchronisation at a declared Repository Head; and
6. Event-assisted Synchronisation that retrieves identified canonical objects.

### Rationale

The requirement anchors Synchronisation in verifiable canonical state rather than Provider-specific cursor continuity alone.

### Source

- REM-10-161
- `design-notes/10-event-and-synchronisation-model.md`, Sections 51–55

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-122

### Title

Verifiable Synchronisation anchor

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A synchronising system **SHOULD** store a verifiable anchor such as:

1. a Repository Head;
2. the last processed Commit;
3. an Event Cursor;
4. a Snapshot Identifier; or
5. a Record version.

### Rationale

The requirement anchors Synchronisation in verifiable canonical state rather than Provider-specific cursor continuity alone.

### Source

- REM-10-162
- `design-notes/10-event-and-synchronisation-model.md`, Sections 51–55

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-123

### Title

Preferred Repository anchor

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A synchronising system **SHOULD** use the last verified Commit Identifier as its Repository-level Synchronisation anchor.

### Rationale

The requirement anchors Synchronisation in verifiable canonical state rather than Provider-specific cursor continuity alone.

### Source

- REM-10-163
- `design-notes/10-event-and-synchronisation-model.md`, Sections 51–55

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-124

### Title

Event Cursor insufficiency qualification

**Level:** Interoperability

**Normative Keyword:** **MUST NOT**

### Statement

A synchronising system ****MUST** NOT** assume that an Event Cursor alone is sufficient when Event retention has expired or the Event Stream has changed Providers.

### Rationale

The requirement anchors Synchronisation in verifiable canonical state rather than Provider-specific cursor continuity alone.

### Source

- REM-10-164
- `design-notes/10-event-and-synchronisation-model.md`, Sections 51–55

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-EVT-125

### Title

Incremental Commit verification and ordering

**Level:** Interoperability

**Normative Keyword:** **MUST**

### Statement

A consumer performing incremental Repository Synchronisation **MUST** verify returned Commits and apply them in canonical order.

### Rationale

The requirement anchors Synchronisation in verifiable canonical state rather than Provider-specific cursor continuity alone.

### Source

- REM-10-166
- `design-notes/10-event-and-synchronisation-model.md`, Sections 51–55

### Related Invariants

- CI-03
- CI-08
- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-10-160`: Synchronising systems are non-normative examples.
- `REM-10-165`: Incremental Synchronisation example is non-normative.
- `REM-10-167`: Commit Synchronisation strength is non-normative rationale.

No cursor format, migration-receipt representation, Snapshot Identifier or Synchronisation endpoint is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-10-156–167` appears in a Source field. All non-normative entries remain accounted for. All four migration references, six Synchronisation modes and five anchor forms remain represented.

---

# 6. Editorial QA

- Coverage: Sections 51–55; `REM-10-156–167`.
- Numbering: `REL-EVT-117–125`, continuous after `REL-EVT-116`.
- Provider-specific cursors are not assumed portable.
- Repository Head and last verified Commit remain preferred anchors.
- Event Cursor insufficiency retains retention-expiry and Provider-change qualifications.
- Incremental consumers verify Commits and apply canonical order.
- Every requirement cites reviewed REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 11 keeps Event Cursors useful while placing cross-Provider and Repository continuity on stronger canonical anchors.

This part is ready for founder review and later canonical assembly.
