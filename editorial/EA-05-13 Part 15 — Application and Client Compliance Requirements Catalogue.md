# EA-05-13 — Application and Client Compliance Requirements Catalogue

## Part 15 — Background Authority, Automation Attribution and Import Provenance

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Client Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines background authority, automation attribution and import provenance requirements for conforming Applications and Clients.

The authoritative design source remains `design-notes/13-application-and-client-compliance-model.md`.

---

# 2. Scope

This part covers Sections 71–75 and `REM-13-182–189`. Later requirements remain deferred to subsequent catalogue parts.

---

# 3. Requirements

---

## REL-CLI-170

### Title

Explicit background authority for user-absent action

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

An Application acting while the user is absent **MUST** have explicit background authority.

### Rationale

This requirement preserves bounded background authority, attributable automation and verifiable import provenance.

### Source

- REM-13-182
- `design-notes/13-application-and-client-compliance-model.md`, Sections 71–75

### Related Invariants

- CI-06
- CI-10
- CI-11

---

## REL-CLI-171

### Title

No silent conversion of interactive Grant to permanent automation

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A normal interactive Permission Grant **MUST NOT** be silently converted into permanent automation authority.

### Rationale

This requirement preserves bounded background authority, attributable automation and verifiable import provenance.

### Source

- REM-13-183
- `design-notes/13-application-and-client-compliance-model.md`, Sections 71–75

### Related Invariants

- CI-06
- CI-10
- CI-11

---

## REL-CLI-172

### Title

Event receipt does not grant write authority

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Receiving an Event **MUST NOT** itself grant Permission to perform a write.

### Rationale

This requirement preserves bounded background authority, attributable automation and verifiable import provenance.

### Source

- REM-13-184
- `design-notes/13-application-and-client-compliance-model.md`, Sections 71–75

### Related Invariants

- CI-06
- CI-10
- CI-11

---

## REL-CLI-173

### Title

Separate authority for triggered operation

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

An Automation Client **MUST** separately possess authority for an operation resulting from an Event trigger.

### Rationale

This requirement preserves bounded background authority, attributable automation and verifiable import provenance.

### Source

- REM-13-185
- `design-notes/13-application-and-client-compliance-model.md`, Sections 71–75

### Related Invariants

- CI-06
- CI-10
- CI-11

---

## REL-CLI-174

### Title

Canonical Automation attribution

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

Canonical Records created through Automation **SHOULD** identify:

1. controlling Relay Identity;
2. Automation Application;
3. triggering Event or schedule;
4. Permission Grant; and
5. correlation or workflow identifier.

### Rationale

This requirement preserves bounded background authority, attributable automation and verifiable import provenance.

### Source

- REM-13-186
- `design-notes/13-application-and-client-compliance-model.md`, Sections 71–75

### Related Invariants

- CI-06
- CI-10
- CI-11

---

## REL-CLI-175

### Title

Automation loop-prevention controls

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Automation Clients **SHOULD** support:

1. causation references;
2. correlation identifiers;
3. workflow depth limits;
4. duplicate-Event detection;
5. rate limits; and
6. user-visible pause controls.

### Rationale

This requirement preserves bounded background authority, attributable automation and verifiable import provenance.

### Source

- REM-13-187
- `design-notes/13-application-and-client-compliance-model.md`, Sections 71–75

### Related Invariants

- CI-06
- CI-10
- CI-11

---

## REL-CLI-176

### Title

Import Client definition

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

An Import Client **MUST** be treated as a Client that converts external data into Relay Records.

### Rationale

This requirement preserves bounded background authority, attributable automation and verifiable import provenance.

### Source

- REM-13-188
- `design-notes/13-application-and-client-compliance-model.md`, Sections 71–75

### Related Invariants

- CI-06
- CI-10
- CI-11

---

## REL-CLI-177

### Title

Import provenance preservation

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

An Import Client **MUST** preserve provenance including:

1. source service;
2. source identifier;
3. import time;
4. conversion tool;
5. information loss;
6. matching confidence; and
7. user confirmation.

### Rationale

This requirement preserves bounded background authority, attributable automation and verifiable import provenance.

### Source

- REM-13-189
- `design-notes/13-application-and-client-compliance-model.md`, Sections 71–75

### Related Invariants

- CI-06
- CI-10
- CI-11

---

# 4. Non-Normative Material Accounting

No non-normative source item is converted into an EA requirement in this part.

No illustrative material in this part creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-13-182–189` appears in a Source field. Any non-normative item remains explicitly accounted for and does not receive a `REL-CLI` identifier.

---

# 6. Editorial QA

- Coverage: Sections 71–75; `REM-13-182–189`.
- Numbering: `REL-CLI-170–177`, continuous after `REL-CLI-169`.
- Normative entries: 8; non-normative entries: 0.
- Modal strength, conditions, exceptions and qualifications are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 15 preserves the source's normative boundaries without selecting unresolved wire formats, registries or governance policy.

This part is ready for founder review and later canonical assembly.
