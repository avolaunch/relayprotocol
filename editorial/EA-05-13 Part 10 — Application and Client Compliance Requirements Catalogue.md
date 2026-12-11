# EA-05-13 — Application and Client Compliance Requirements Catalogue

## Part 10 — Profiles, Relationships, Counters, Blocks and Mutes

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Client Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines hidden-profile controls, portable Relationships, derived Relationship counters, Relationship ownership and the scope of blocks and mutes.

The authoritative design source remains `design-notes/13-application-and-client-compliance-model.md`.

---

# 2. Scope

This part covers Sections 46–50 and `REM-13-126–140`. Section 51 and later Event requirements are deferred.

---

# 3. Requirements

---

## REL-CLI-117

### Title

No undisclosed persistent behavioural profiles

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** create undisclosed persistent behavioural profiles from Relay data.

### Rationale

This requirement preserves purpose-limited profiling, portable Relationship state and honest distinction among canonical graphs, derived counts and local preferences.

### Source

- REM-13-126
- `design-notes/13-application-and-client-compliance-model.md`, Sections 46–50

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-118

### Title

Inferred-profile disclosure and authority

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

Where an Application creates interest profiles, risk scores, inferred identity traits, advertising segments or commercial audience categories, it **MUST** disclose the processing and **MUST** obtain authority where required.

### Rationale

This requirement preserves purpose-limited profiling, portable Relationship state and honest distinction among canonical graphs, derived counts and local preferences.

### Source

- REM-13-127
- `design-notes/13-application-and-client-compliance-model.md`, Sections 46–50

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-119

### Title

No user-authored canonical status without explicit acceptance

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An inferred profile **MUST NOT** be presented as a user-authored canonical Relay Record unless the user explicitly accepts it as such.

### Rationale

This requirement preserves purpose-limited profiling, portable Relationship state and honest distinction among canonical graphs, derived counts and local preferences.

### Source

- REM-13-128
- `design-notes/13-application-and-client-compliance-model.md`, Sections 46–50

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-120

### Title

Relationship Records for replacement-surviving Relationships

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

An Application creating a Relationship **MUST** use Relay Relationship Records where the Relationship is intended to survive Application replacement.

### Rationale

This requirement preserves purpose-limited profiling, portable Relationship state and honest distinction among canonical graphs, derived counts and local preferences.

### Source

- REM-13-129
- `design-notes/13-application-and-client-compliance-model.md`, Sections 46–50

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-121

### Title

No private operational Relationship presented as Relay Relationship

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** keep an operational Relationship solely in its private database while presenting it as a Relay Relationship.

### Rationale

This requirement preserves purpose-limited profiling, portable Relationship state and honest distinction among canonical graphs, derived counts and local preferences.

### Source

- REM-13-131
- `design-notes/13-application-and-client-compliance-model.md`, Sections 46–50

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-122

### Title

Relationship counts are derived values

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Follower, reaction and membership counts **MUST** be treated as derived values.

### Rationale

This requirement preserves purpose-limited profiling, portable Relationship state and honest distinction among canonical graphs, derived counts and local preferences.

### Source

- REM-13-132
- `design-notes/13-application-and-client-compliance-model.md`, Sections 46–50

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-123

### Title

Count is not the canonical Relationship graph

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** treat a Relationship count as the canonical Relationship graph.

### Rationale

This requirement preserves purpose-limited profiling, portable Relationship state and honest distinction among canonical graphs, derived counts and local preferences.

### Source

- REM-13-133
- `design-notes/13-application-and-client-compliance-model.md`, Sections 46–50

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-124

### Title

No universal-precision implication for incomplete counts

**Level:** Conformance

**Normative Keyword:** **SHOULD NOT**

### Statement

Where a Relationship count is incomplete or index-dependent, an Application interface **SHOULD NOT** imply universal precision.

### Rationale

This requirement preserves purpose-limited profiling, portable Relationship state and honest distinction among canonical graphs, derived counts and local preferences.

### Source

- REM-13-134
- `design-notes/13-application-and-client-compliance-model.md`, Sections 46–50

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-125

### Title

No Application ownership from introducing identities

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** acquire ownership of a Relationship merely because it introduces the participating identities.

### Rationale

This requirement preserves purpose-limited profiling, portable Relationship state and honest distinction among canonical graphs, derived counts and local preferences.

### Source

- REM-13-135
- `design-notes/13-application-and-client-compliance-model.md`, Sections 46–50

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-126

### Title

Application Relationship presentation and community actions

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

An Application **MAY**:

1. render the connection;
2. facilitate the request;
3. apply community rules; and
4. choose not to display the Relationship.

### Rationale

This requirement preserves purpose-limited profiling, portable Relationship state and honest distinction among canonical graphs, derived counts and local preferences.

### Source

- REM-13-136
- `design-notes/13-application-and-client-compliance-model.md`, Sections 46–50

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-127

### Title

No blocking authorised canonical Relationship access

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** prevent compatible Clients from reading the canonical Relationship Record where authorised.

### Rationale

This requirement preserves purpose-limited profiling, portable Relationship state and honest distinction among canonical graphs, derived counts and local preferences.

### Source

- REM-13-137
- `design-notes/13-application-and-client-compliance-model.md`, Sections 46–50

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-128

### Title

Permitted block and mute models

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Blocks and mutes **MAY** be represented as:

1. canonical private Relay Records;
2. portable preference Records; or
3. Application-local settings.

### Rationale

This requirement preserves purpose-limited profiling, portable Relationship state and honest distinction among canonical graphs, derived counts and local preferences.

### Source

- REM-13-138
- `design-notes/13-application-and-client-compliance-model.md`, Sections 46–50

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-129

### Title

Block and mute model disclosure

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

An Application **MUST** disclose which model applies to a block or mute.

### Rationale

This requirement preserves purpose-limited profiling, portable Relationship state and honest distinction among canonical graphs, derived counts and local preferences.

### Source

- REM-13-139
- `design-notes/13-application-and-client-compliance-model.md`, Sections 46–50

### Related Invariants

- CI-04
- CI-06
- CI-11

---

## REL-CLI-130

### Title

No assumption of cross-Client local-block effect

**Level:** Conformance

**Normative Keyword:** **SHOULD NOT**

### Statement

A user **SHOULD NOT** be led to assume that an Application-local block automatically applies across all Relay Clients.

### Rationale

This requirement preserves purpose-limited profiling, portable Relationship state and honest distinction among canonical graphs, derived counts and local preferences.

### Source

- REM-13-140
- `design-notes/13-application-and-client-compliance-model.md`, Sections 46–50

### Related Invariants

- CI-04
- CI-06
- CI-11

---

# 4. Non-Normative Material Accounting

- `REM-13-130`: Portable-Relationship examples are non-normative remains non-normative.

No behavioural-profile taxonomy, Relationship vocabulary, counter algorithm or block/mute representation is selected by the example.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-13-126–140` appears in a Source field. The non-normative Relationship examples remain accounted for. All inferred-profile categories, counter boundaries, permitted Relationship actions and block/mute models remain represented.

---

# 6. Editorial QA

- Coverage: Sections 46–50; `REM-13-126–140`.
- Numbering: `REL-CLI-117–130`, continuous after `REL-CLI-116`.
- Normative entries: 14; non-normative entries: 1.
- Inferred profiling retains disclosure and authority qualifications.
- User-authored canonical status requires explicit acceptance.
- Counts remain derived and do not become canonical Relationship graphs.
- Local blocks do not imply cross-Client effect.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 10 preserves Relationship ownership and portability without standardising Relationship types or preference storage.

This part is ready for founder review and later canonical assembly.
