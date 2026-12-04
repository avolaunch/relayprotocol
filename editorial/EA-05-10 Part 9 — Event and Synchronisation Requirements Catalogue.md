# EA-05-10 — Event and Synchronisation Requirements Catalogue

## Part 9 — Event Privacy, Encryption, Public Streams and Deletion Propagation

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Event and Synchronisation  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines private Event minimisation, authorised encryption, public-stream disclosure limits, canonical Index retrieval and deletion propagation.

The authoritative design source remains `design-notes/10-event-and-synchronisation-model.md`.

---

# 2. Scope

This part covers Sections 41–45 and `REM-10-128–142`. Section 46 and later deletion-policy requirements are deferred.

---

# 3. Requirements

---

## REL-EVT-095

### Title

Private Event metadata minimisation and authorised streams

**Level:** Implementation

**Normative Keyword:** **SHOULD**

### Statement

Private Events **SHOULD** minimise metadata and **SHOULD** use authorised Event Streams.

### Rationale

The requirement limits Event metadata exposure while retaining authorised Synchronisation, verification and deletion effects.

### Source

- REM-10-130
- `design-notes/10-event-and-synchronisation-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-EVT-096

### Title

Intended-subscriber Event encryption

**Level:** Implementation

**Normative Keyword:** **MAY**

### Statement

Restricted or private Events **MAY** be encrypted for the intended subscriber.

### Rationale

The requirement limits Event metadata exposure while retaining authorised Synchronisation, verification and deletion effects.

### Source

- REM-10-132
- `design-notes/10-event-and-synchronisation-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-EVT-097

### Title

Minimal encrypted Event envelope

**Level:** Implementation

**Normative Keyword:** **MAY**

### Statement

An encrypted Event envelope **MAY** expose only:

1. the Event Source;
2. the Subscription;
3. the Event Cursor;
4. the encrypted payload; and
5. delivery metadata.

### Rationale

The requirement limits Event metadata exposure while retaining authorised Synchronisation, verification and deletion effects.

### Source

- REM-10-133
- `design-notes/10-event-and-synchronisation-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-EVT-098

### Title

Decryption authority

**Level:** Privacy

**Normative Keyword:** **MUST**

### Statement

A receiver of an encrypted Event **MUST** possess appropriate decryption authority.

### Rationale

The requirement limits Event metadata exposure while retaining authorised Synchronisation, verification and deletion effects.

### Source

- REM-10-134
- `design-notes/10-event-and-synchronisation-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-EVT-099

### Title

Encryption preserves duplicate and order detection

**Level:** Privacy

**Normative Keyword:** **MUST NOT**

### Statement

Event encryption ****MUST** NOT** prevent the authorised receiver from detecting duplicate Events or Event Stream order.

### Rationale

The requirement limits Event metadata exposure while retaining authorised Synchronisation, verification and deletion effects.

### Source

- REM-10-135
- `design-notes/10-event-and-synchronisation-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-EVT-100

### Title

Public Event Streams

**Level:** Implementation

**Normative Keyword:** **MAY**

### Statement

A public Repository **MAY** publish a public Event Stream.

### Rationale

The requirement limits Event metadata exposure while retaining authorised Synchronisation, verification and deletion effects.

### Source

- REM-10-136
- `design-notes/10-event-and-synchronisation-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-EVT-101

### Title

Public-stream disclosure exclusions

**Level:** Implementation

**Normative Keyword:** **SHOULD NOT**

### Statement

A public Event Stream ****SHOULD** NOT** expose:

1. the existence of private Records;
2. private Relationship changes;
3. Application Grants;
4. recovery secrets; or
5. internal Provider data.

### Rationale

The requirement limits Event metadata exposure while retaining authorised Synchronisation, verification and deletion effects.

### Source

- REM-10-138
- `design-notes/10-event-and-synchronisation-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-EVT-102

### Title

Indexer retrieves canonical Record separately

**Level:** Privacy

**Normative Keyword:** **MUST**

### Statement

An Indexer receiving a public indexing Event **MUST** retrieve the current canonical Record separately when it requires the Record content.

### Rationale

The requirement limits Event metadata exposure while retaining authorised Synchronisation, verification and deletion effects.

### Source

- REM-10-140
- `design-notes/10-event-and-synchronisation-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-EVT-103

### Title

Deletion Event receiver capabilities

**Level:** Implementation

**Normative Keyword:** **SHOULD**

### Statement

A deletion Event **SHOULD** allow authorised systems to:

1. remove the Record from active Indexes;
2. stop serving cached content;
3. update feeds;
4. retain only permitted Tombstone data; and
5. stop future notification.

### Rationale

The requirement limits Event metadata exposure while retaining authorised Synchronisation, verification and deletion effects.

### Source

- REM-10-141
- `design-notes/10-event-and-synchronisation-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-08
- CI-12

---

## REL-EVT-104

### Title

Deletion Event information

**Level:** Implementation

**Normative Keyword:** **SHOULD**

### Statement

A deletion Event **SHOULD** identify:

1. the Record URI;
2. the deleted version;
3. the deletion Commit;
4. the visibility; and
5. the cache-handling instruction where applicable.

### Rationale

The requirement limits Event metadata exposure while retaining authorised Synchronisation, verification and deletion effects.

### Source

- REM-10-142
- `design-notes/10-event-and-synchronisation-model.md`, Sections 41–45

### Related Invariants

- CI-04
- CI-08
- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-10-128`: Event metadata sensitivity is non-normative threat context.
- `REM-10-129`: Health-related Event example is non-normative.
- `REM-10-131`: Event-privacy protections are non-normative options.
- `REM-10-137`: Public-stream consumers are non-normative examples.
- `REM-10-139`: Public indexing Event is non-normative.

No encryption scheme, opaque-subject format, health-data Event Type, public Index payload or cache-instruction vocabulary is selected.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-10-128–142` appears in a Source field. All five non-normative entries remain accounted for. Minimal encrypted-envelope fields, public exclusions and deletion fields remain complete.

---

# 6. Editorial QA

- Coverage: Sections 41–45; `REM-10-128–142`.
- Numbering: `REL-EVT-095–104`, continuous after `REL-EVT-094`.
- Private Events minimise metadata and use authorised streams.
- Encryption retains duplicate and stream-order detectability.
- Public streams exclude five sensitive categories.
- Indexers retrieve canonical content separately where required.
- Deletion propagation retains permitted Tombstone and cache-handling qualifications.
- Every requirement cites reviewed REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 9 keeps Event visibility useful without making metadata or public delivery a privacy bypass.

This part is ready for founder review and later canonical assembly.
