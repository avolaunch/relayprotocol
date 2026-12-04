# REM-10 Part 21 — Event and Synchronisation Requirement Extraction Matrix (Sections 101–105)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 101–105 of `design-notes/10-event-and-synchronisation-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-10 sequence from `REM-10-306`.

---

## Extraction scope

This part covers Synchronisation receipts, failures, forks, recovery and Schema Synchronisation.

Requirement identifiers continue at `REM-10-307`.

---

## REM-10-307 — Synchronisation receipt is non-normative example

**Source**  
Section 101 provides illustrative JSON recording source, consumer, starting and ending heads, applied Commit count, verification status and completion time.

**Requirement**  
**Non-normative Example:** a successful Synchronisation receipt may identify the source, consumer, starting and ending Repository Heads, applied Commit count, verification status and completion time.

**Classification**  
Non-normative; Synchronisation receipt; illustrative serialisation.

---

## REM-10-308 — Synchronisation receipt claim evidence

**Source**  
Section 101 states that the receipt proves what the consumer claims to have synchronised.

**Requirement**  
A Synchronisation receipt MUST be treated as evidence of what the consumer claims to have synchronised.

**Classification**  
Synchronisation receipt; consumer claim; evidence boundary.

---

## REM-10-309 — Synchronisation-failure report

**Source**  
Section 102 states that a Synchronisation failure should report eight named properties.

**Requirement**  
A Synchronisation failure SHOULD report:

1. last verified Repository Head;
2. expected target Repository Head;
3. missing Commits;
4. invalid signatures;
5. unavailable Blobs;
6. Schema failures;
7. authority failure; and
8. retry status.

**Classification**  
Synchronisation failure; diagnostic report; recommendation.

---

## REM-10-310 — No verified-head advancement beyond verification

**Source**  
Section 102 states that the consumer must not advance its recorded verified head beyond the last successfully verified Commit.

**Requirement**  
A consumer MUST NOT advance its recorded verified Repository Head beyond the last successfully verified Commit.

**Classification**  
Synchronisation failure; verified Repository Head; prohibition.

---

## REM-10-311 — Fork-safe Synchronisation handling

**Source**  
Section 103 states that a consumer encountering a fork must stop linear canonical Synchronisation and lists four further required safeguards.

**Requirement**  
If a consumer encounters a Repository fork, it MUST:

1. stop linear canonical Synchronisation;
2. preserve both branch references;
3. report the fork;
4. avoid silently selecting a branch; and
5. await canonical resolution.

**Classification**  
Repository fork; Synchronisation; mandatory safeguards.

---

## REM-10-312 — Synchronisation after Resolution Commit

**Source**  
Section 103 states that after a Resolution Commit, Synchronisation may resume from the resolved branch.

**Requirement**  
After a valid Resolution Commit, Synchronisation MAY resume from the resolved branch.

**Classification**  
Resolution Commit; fork resolution; Synchronisation permission.

---

## REM-10-313 — Post-recovery client Synchronisation

**Source**  
Section 104 states that after Relay Identity recovery, a client must perform six named actions.

**Requirement**  
After Relay Identity recovery, a client MUST:

1. refresh the Identity Document;
2. validate replacement keys;
3. identify the recognised Repository Head;
4. discard or quarantine invalid branch updates;
5. revalidate its Permission Grant; and
6. resume from the recovery state.

**Classification**  
Identity recovery; client Synchronisation; mandatory actions.

---

## REM-10-314 — Recovery Event priority

**Source**  
Section 104 states that recovery Events should receive high priority.

**Requirement**  
Recovery Events SHOULD receive high delivery priority.

**Classification**  
Recovery Event; delivery priority; recommendation.

---

## REM-10-315 — Schema retrieval before Record application

**Source**  
Section 105 states that a consumer may need to retrieve a new Schema before applying a Record change.

**Requirement**  
A consumer MAY retrieve a new Schema before applying a Record change that depends on that Schema.

**Classification**  
Schema Synchronisation; Record change; permission.

---

## REM-10-316 — Schema references in Event or Commit

**Source**  
Section 105 states that an Event or Commit may reference three Schema properties.

**Requirement**  
An Event or Commit MAY reference:

1. Schema Identifier;
2. Schema revision; and
3. Schema hash.

**Classification**  
Schema Synchronisation; Event or Commit reference; permission.

---

## REM-10-317 — Schema-dependent Record processing

**Source**  
Section 105 states that the consumer should perform four named actions.

**Requirement**  
For a newly referenced Schema, the consumer SHOULD:

1. retrieve the Schema from a verified source;
2. verify its integrity;
3. validate the Record; and
4. preserve the Record if the Schema is unsupported.

**Classification**  
Schema Synchronisation; consumer validation; unsupported preservation.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 101–105; Section 106 and later Event-test requirements are excluded.
- Receipt JSON remains non-normative.
- No receipt format, fork-resolution algorithm, recovery transport or Schema-discovery mechanism is selected.

## Numbering verification

- Previous endpoint: `REM-10-306`.
- Current range: `REM-10-307` through `REM-10-317`.
- Eleven identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All eight failure fields, five fork safeguards, six recovery actions, three Schema references and four Schema-processing actions remain represented.
- Receipt evidence and canonical verification remain distinct.

## Normative-language verification

- Failure reporting retains recommendation strength.
- Verified heads cannot advance beyond successfully verified Commits.
- Fork handling retains mandatory stop, preservation, reporting, non-selection and resolution-waiting effects.
- Resumption remains conditioned on a valid Resolution Commit.
- All six recovery actions remain mandatory.
- Schema retrieval and references remain permissions; processing retains recommendation strength.

## Non-normative verification

- No literal receipt field, fork branch, recovery Event Type or Schema-reference encoding is standardised.

## Editorial verification

- Consumer claims do not bypass canonical Commit verification.
- Forks halt linear canonical Synchronisation until resolved.
- Recovery revalidates Identity, Repository and Permission authority before resumption.
