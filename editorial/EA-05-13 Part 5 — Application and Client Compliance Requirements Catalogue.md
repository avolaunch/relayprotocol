# EA-05-13 — Application and Client Compliance Requirements Catalogue

## Part 5 — Revocation, Repository Authority and Stable References

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Client Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Application response to revocation, canonical Record survival, Repository authority, durable protocol identifiers, Record URI canonicality and cached-source labelling.

The authoritative design source remains `design-notes/13-application-and-client-compliance-model.md`.

---

# 2. Scope

This part covers Sections 21–25 and `REM-13-068–079`. Section 26 and later canonical-write requirements are deferred.

---

# 3. Requirements

---

## REL-CLI-063

### Title

Required Application response after revocation

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

After revocation, an Application **MUST**:

1. stop requesting protected data;
2. stop background processing;
3. stop using delegated keys;
4. terminate protected subscriptions;
5. stop submitting Repository operations;
6. handle retained data according to the approved policy; and
7. update its interface to reflect the disconnected state.

### Rationale

This requirement preserves revocation boundaries, Repository authority and stable canonical references while keeping cached and Application-owned presentation identifiers subordinate.

### Source

- REM-13-068
- `design-notes/13-application-and-client-compliance-model.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-05
- CI-07

---

## REL-CLI-064

### Title

No deceptive reconnection pressure

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

After revocation, an Application **MUST NOT** repeatedly pressure the user to reconnect through deceptive interface behaviour.

### Rationale

This requirement preserves revocation boundaries, Repository authority and stable canonical references while keeping cached and Application-owned presentation identifiers subordinate.

### Source

- REM-13-069
- `design-notes/13-application-and-client-compliance-model.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-05
- CI-07

---

## REL-CLI-065

### Title

No canonical Record deletion merely because of revocation

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** delete canonical Records merely because its access has been revoked.

### Rationale

This requirement preserves revocation boundaries, Repository authority and stable canonical references while keeping cached and Application-owned presentation identifiers subordinate.

### Source

- REM-13-070
- `design-notes/13-application-and-client-compliance-model.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-05
- CI-07

---

## REL-CLI-066

### Title

Repository authority over Application-created Records

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Records created through an Application **MUST** remain under Repository authority.

### Rationale

This requirement preserves revocation boundaries, Repository authority and stable canonical references while keeping cached and Application-owned presentation identifiers subordinate.

### Source

- REM-13-071
- `design-notes/13-application-and-client-compliance-model.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-05
- CI-07

---

## REL-CLI-067

### Title

Application access loss after revocation

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

An Application **MAY** lose access to Records after revocation.

### Rationale

This requirement preserves revocation boundaries, Repository authority and stable canonical references while keeping cached and Application-owned presentation identifiers subordinate.

### Source

- REM-13-072
- `design-notes/13-application-and-client-compliance-model.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-05
- CI-07

---

## REL-CLI-068

### Title

No erasure authority from prior Application access

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** gain authority to erase canonical Records merely because it previously had access to or created them.

### Rationale

This requirement preserves revocation boundaries, Repository authority and stable canonical references while keeping cached and Application-owned presentation identifiers subordinate.

### Source

- REM-13-073
- `design-notes/13-application-and-client-compliance-model.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-05
- CI-07

---

## REL-CLI-069

### Title

Durable protocol identifiers

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Applications **MUST** use the following as durable references to Relay objects:

1. Relay Identifiers;
2. Repository Identifiers;
3. Record URIs;
4. Blob Identifiers; and
5. Schema Identifiers.

### Rationale

This requirement preserves revocation boundaries, Repository authority and stable canonical references while keeping cached and Application-owned presentation identifiers subordinate.

### Source

- REM-13-074
- `design-notes/13-application-and-client-compliance-model.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-05
- CI-07

---

## REL-CLI-070

### Title

Application-internal identifier boundary

**Level:** Constitutional

**Normative Keyword:** **MAY / MUST NOT**

### Statement

Application-internal identifiers **MAY** exist, but **MUST NOT** replace protocol-level identifiers.

### Rationale

This requirement preserves revocation boundaries, Repository authority and stable canonical references while keeping cached and Application-owned presentation identifiers subordinate.

### Source

- REM-13-075
- `design-notes/13-application-and-client-compliance-model.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-05
- CI-07

---

## REL-CLI-071

### Title

No canonical Application-owned Record identity substitution

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** rewrite a Record URI into an Application-owned identity and then treat the Application-owned identity as canonical.

### Rationale

This requirement preserves revocation boundaries, Repository authority and stable canonical references while keeping cached and Application-owned presentation identifiers subordinate.

### Source

- REM-13-076
- `design-notes/13-application-and-client-compliance-model.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-05
- CI-07

---

## REL-CLI-072

### Title

Application URL presentation boundary

**Level:** Architectural

**Normative Keyword:** **MAY / MUST NOT**

### Statement

An Application URL **MAY** point to a presentation of a Record, but **MUST NOT** be treated as the permanent Record identity.

### Rationale

This requirement preserves revocation boundaries, Repository authority and stable canonical references while keeping cached and Application-owned presentation identifiers subordinate.

### Source

- REM-13-077
- `design-notes/13-application-and-client-compliance-model.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-05
- CI-07

---

## REL-CLI-073

### Title

Cached or indexed source labelling

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Where an Application displays cached or indexed content, it **SHOULD** retain:

1. source Record URI;
2. source Relay Identifier;
3. observed version;
4. observed Repository Head where relevant; and
5. retrieval time.

### Rationale

This requirement preserves revocation boundaries, Repository authority and stable canonical references while keeping cached and Application-owned presentation identifiers subordinate.

### Source

- REM-13-078
- `design-notes/13-application-and-client-compliance-model.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-05
- CI-07

---

## REL-CLI-074

### Title

Qualification of stale cached content

**Level:** Operational

**Normative Keyword:** **SHOULD NOT**

### Statement

An Application **SHOULD NOT** present stale cached content as current without appropriate qualification.

### Rationale

This requirement preserves revocation boundaries, Repository authority and stable canonical references while keeping cached and Application-owned presentation identifiers subordinate.

### Source

- REM-13-079
- `design-notes/13-application-and-client-compliance-model.md`, Sections 21–25

### Related Invariants

- CI-04
- CI-05
- CI-07

---

# 4. Non-Normative Material Accounting

No independently numbered non-normative entry occurs in this range. Example Record and Application URLs select no required URI syntax, hostname or presentation route.

---

# 5. Consolidation and Traceability Record

Every identifier in `REM-13-068–079` appears in a Source field. All revocation actions, durable protocol references and cached-source fields remain represented.

---

# 6. Editorial QA

- Coverage: Sections 21–25; `REM-13-068–079`.
- Numbering: `REL-CLI-063–074`, continuous after `REL-CLI-062`.
- Normative entries: 12.
- Revocation stops future Application authority without deleting canonical Records.
- Internal identifiers and Application URLs remain subordinate to protocol identifiers.
- Cached-source metadata and stale-content qualification retain SHOULD strength.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 5 preserves canonical Record continuity while separating Application access, presentation and erasure authority.

This part is ready for founder review and later canonical assembly.
