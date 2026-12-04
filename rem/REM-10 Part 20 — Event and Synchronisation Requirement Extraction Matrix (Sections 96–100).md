# REM-10 Part 20 — Event and Synchronisation Requirement Extraction Matrix (Sections 96–100)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 96–100 of `design-notes/10-event-and-synchronisation-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-10 sequence from `REM-10-289`.

---

## Extraction scope

This part covers Event-driven writes, Event loops, Correlation Identifiers, causation references and Synchronisation audit.

Requirement identifiers continue at `REM-10-290`.

---

## REM-10-290 — Event-driven Repository operation

**Source**  
Section 96 states that an Application may react to an Event by attempting another Repository operation.

**Requirement**  
An Application MAY react to an Event by attempting another Repository operation.

**Classification**  
Event-driven action; Application; Repository operation.

---

## REM-10-291 — Approval-to-publication example is non-normative

**Source**  
Section 96 illustrates publishing an article after a draft is approved.

**Requirement**  
**Non-normative Example:** an Application may attempt to publish an article after receiving a draft-approval Event.

**Classification**  
Non-normative; Event-driven action; publishing workflow.

---

## REM-10-292 — Event does not grant write authority

**Source**  
Section 96: “The event does not itself grant write authority.”

**Requirement**  
Event receipt MUST NOT be treated as granting write authority.

**Classification**  
Event receipt; write authority; prohibition.

---

## REM-10-293 — Resulting operation requires Permission Grant

**Source**  
Section 96 states that the Application still needs a valid Permission Grant for the resulting operation.

**Requirement**  
An Application MUST have a valid Permission Grant for an Event-triggered Repository operation.

**Classification**  
Event-triggered operation; Permission Grant; Application authority.

---

## REM-10-294 — Event receipt and operation authority separation

**Source**  
Section 96 states that Event receipt and operation authority remain separate.

**Requirement**  
Event-receipt authority MUST be treated as separate from Repository-operation authority.

**Classification**  
Event receipt; operation authority; permission separation.

---

## REM-10-295 — Automation-loop context is non-normative

**Source**  
Section 97 states that two automated Applications may create an unintended loop and illustrates mutually triggering Record updates.

**Requirement**  
**Non-normative Threat Context:** automated Applications may create unintended loops by reacting to one another's Event-triggered Record updates.

**Classification**  
Non-normative; Event loop; automation threat.

---

## REM-10-296 — Automation provenance

**Source**  
Section 97 states that Events should support five named provenance properties.

**Requirement**  
Events SHOULD support provenance identifying:

1. the originating Application;
2. the triggering Event;
3. the automation-chain identifier;
4. automation depth; and
5. a Correlation Identifier.

**Classification**  
Event loop; automation provenance; recommendation.

---

## REM-10-297 — Loop-prevention policy

**Source**  
Section 97 states that Applications should use loop-prevention policies.

**Requirement**  
Applications SHOULD use Event-loop-prevention policies.

**Classification**  
Application automation; Event loop; recommendation.

---

## REM-10-298 — Correlation Identifier

**Source**  
Section 98 states that a workflow may use a Correlation Identifier across several Events and Commits.

**Requirement**  
A workflow MAY use a Correlation Identifier across multiple Events and Commits.

**Classification**  
Correlation Identifier; workflow; permission.

---

## REM-10-299 — Correlation examples and uses are non-normative

**Source**  
Section 98 gives an illustrative Correlation Identifier and lists import, publishing, migration, moderation-review and automated-processing workflows.

**Requirement**  
**Non-normative Examples:** a Correlation Identifier may group Events and Commits belonging to an import, publishing, migration, moderation-review or automated-processing workflow.

**Classification**  
Non-normative; Correlation Identifier; illustrative workflow.

---

## REM-10-300 — Correlation does not replace Event or Commit identity

**Source**  
Section 98 states that the Correlation Identifier does not replace Event Identifiers or Commit Identifiers.

**Requirement**  
A Correlation Identifier MUST NOT replace an Event Identifier or Commit Identifier.

**Classification**  
Correlation Identifier; Event and Commit identity; prohibition.

---

## REM-10-301 — Causation reference

**Source**  
Section 99 states that an Event or operation may reference the Event that caused it.

**Requirement**  
An Event or Repository operation MAY reference the Event that caused it.

**Classification**  
Causation reference; Event or operation; permission.

---

## REM-10-302 — Causation JSON is non-normative

**Source**  
Section 99 provides an illustrative `causedBy` JSON field.

**Requirement**  
**Non-normative Example:** an Event or operation may encode a causation reference in a field such as `causedBy`.

**Classification**  
Non-normative; causation reference; illustrative field.

---

## REM-10-303 — Causation benefits are non-normative rationale

**Source**  
Section 99 lists workflow tracing, audit, loop detection and automation explanation as benefits of causation references.

**Requirement**  
**Non-normative Rationale:** causation references can support workflow tracing, audit, loop detection and automation explanation.

**Classification**  
Non-normative; causation reference; rationale.

---

## REM-10-304 — Known causation declaration

**Source**  
Section 99 states that causation should be declared where known.

**Requirement**  
An Event or operation SHOULD declare its causation reference where the cause is known.

**Classification**  
Causation reference; known cause; qualified recommendation.

---

## REM-10-305 — Synchronisation audit record

**Source**  
Section 100 states that a Provider or client may record nine named Synchronisation properties.

**Requirement**  
A Provider or client MAY record:

1. Synchronisation start;
2. source Repository Head;
3. target Repository Head;
4. Commits applied;
5. Records refreshed;
6. Blobs transferred;
7. conflicts;
8. result; and
9. completion time.

**Classification**  
Synchronisation audit; Provider or client; permission.

---

## REM-10-306 — Synchronisation-audit contexts are non-normative

**Source**  
Section 100 states that Synchronisation audit is especially important for migrations, backups, Mirrors and offline recovery.

**Requirement**  
**Non-normative Context:** Synchronisation audit may be especially important for migrations, backups, Mirrors and offline recovery.

**Classification**  
Non-normative; Synchronisation audit; operational context.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 96–100; Section 101 and later testing requirements are excluded.
- Publishing workflow, automation loop, correlation strings, JSON fields, benefits and audit contexts remain non-normative.
- No automation-chain format, Correlation Identifier syntax, causation field or audit schema is selected.

## Numbering verification

- Previous endpoint: `REM-10-289`.
- Current range: `REM-10-290` through `REM-10-306`.
- Seventeen identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All five automation provenance fields and nine audit properties remain represented.
- Event receipt, write authority and Permission Grant requirements remain independently traceable.

## Normative-language verification

- Event-driven operations remain permitted but require independent valid authority.
- Event receipt cannot grant write authority.
- Automation provenance and loop prevention retain recommendation strength.
- Correlation and causation references remain permissions.
- Correlation cannot replace Event or Commit identity.
- Causation declaration retains the “where known” qualification.
- Synchronisation audit remains optional.

## Non-normative verification

- No workflow, Event Type, identifier string, JSON field, automation policy or audit representation is standardised.

## Editorial verification

- Event delivery cannot create Repository-write authority.
- Automation remains traceable without conflating correlation, causation and identity.
- Audit records describe Synchronisation without becoming canonical Repository state.
