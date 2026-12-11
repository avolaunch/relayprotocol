# EA-05-13 — Application and Client Compliance Requirements Catalogue

## Part 14 — AI Output, Purpose Separation, Personal Agents and Automation

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Client Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines ai output, purpose separation, personal agents and automation requirements for conforming Applications and Clients.

The authoritative design source remains `design-notes/13-application-and-client-compliance-model.md`.

---

# 2. Scope

This part covers Sections 66–70 and `REM-13-174–181`. Later requirements remain deferred to subsequent catalogue parts.

---

# 3. Requirements

---

## REL-CLI-162

### Title

AI-output classification

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

AI-generated output **MUST** be clearly classified as:

1. temporary output;
2. local draft;
3. suggested edit;
4. derived Record; or
5. canonical Record.

### Rationale

This requirement preserves AI-output disclosure, purpose separation, user-controlled personal-agent authority and accountable automation.

### Source

- REM-13-174
- `design-notes/13-application-and-client-compliance-model.md`, Sections 66–70

### Related Invariants

- CI-06
- CI-07
- CI-11

---

## REL-CLI-163

### Title

Repository acceptance for canonical AI output

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

AI-generated output **MUST** become canonical only after valid Repository acceptance.

### Rationale

This requirement preserves AI-output disclosure, purpose separation, user-controlled personal-agent authority and accountable automation.

### Source

- REM-13-175
- `design-notes/13-application-and-client-compliance-model.md`, Sections 66–70

### Related Invariants

- CI-06
- CI-07
- CI-11

---

## REL-CLI-164

### Title

AI inference does not imply other AI purposes

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Permission for AI inference **MUST NOT** imply Permission for:

1. general model training;
2. fine-tuning;
3. evaluation;
4. human review; or
5. embedding retention.

### Rationale

This requirement preserves AI-output disclosure, purpose separation, user-controlled personal-agent authority and accountable automation.

### Source

- REM-13-176
- `design-notes/13-application-and-client-compliance-model.md`, Sections 66–70

### Related Invariants

- CI-06
- CI-07
- CI-11

---

## REL-CLI-165

### Title

Authority for each materially distinct AI use

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Each materially distinct AI use **MUST** have appropriate authority.

### Rationale

This requirement preserves AI-output disclosure, purpose separation, user-controlled personal-agent authority and accountable automation.

### Source

- REM-13-177
- `design-notes/13-application-and-client-compliance-model.md`, Sections 66–70

### Related Invariants

- CI-06
- CI-07
- CI-11

---

## REL-CLI-166

### Title

Structured AI provenance

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

Where an AI-generated or AI-assisted output is saved as a Relay Record, an Application **SHOULD** preserve structured provenance including:

1. Application;
2. model service where appropriate;
3. creation mode;
4. source Records;
5. generation time; and
6. human approval status.

### Rationale

This requirement preserves AI-output disclosure, purpose separation, user-controlled personal-agent authority and accountable automation.

### Source

- REM-13-178
- `design-notes/13-application-and-client-compliance-model.md`, Sections 66–70

### Related Invariants

- CI-06
- CI-07
- CI-11

---

## REL-CLI-167

### Title

Valid Permission Grants for Personal Agents

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

An AI Agent acting on behalf of a user **MUST** operate through valid Permission Grants.

### Rationale

This requirement preserves AI-output disclosure, purpose separation, user-controlled personal-agent authority and accountable automation.

### Source

- REM-13-179
- `design-notes/13-application-and-client-compliance-model.md`, Sections 66–70

### Related Invariants

- CI-06
- CI-07
- CI-11

---

## REL-CLI-168

### Title

No authority from Personal Agent description

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Describing an AI Agent as “the user's agent” **MUST NOT** grant:

1. unrestricted Repository access;
2. identity-management authority;
3. migration authority;
4. Permission to train models; or
5. authority to contact other identities.

### Rationale

This requirement preserves AI-output disclosure, purpose separation, user-controlled personal-agent authority and accountable automation.

### Source

- REM-13-180
- `design-notes/13-application-and-client-compliance-model.md`, Sections 66–70

### Related Invariants

- CI-06
- CI-07
- CI-11

---

## REL-CLI-169

### Title

Automation Client declaration

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

An Automation Client **MUST** declare:

1. trigger;
2. schedule or Event source;
3. actions;
4. resources;
5. background operation;
6. duration;
7. failure behaviour; and
8. loop-prevention behaviour.

### Rationale

This requirement preserves AI-output disclosure, purpose separation, user-controlled personal-agent authority and accountable automation.

### Source

- REM-13-181
- `design-notes/13-application-and-client-compliance-model.md`, Sections 66–70

### Related Invariants

- CI-06
- CI-07
- CI-11

---

# 4. Non-Normative Material Accounting

No non-normative source item is converted into an EA requirement in this part.

No illustrative material in this part creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-13-174–181` appears in a Source field. Any non-normative item remains explicitly accounted for and does not receive a `REL-CLI` identifier.

---

# 6. Editorial QA

- Coverage: Sections 66–70; `REM-13-174–181`.
- Numbering: `REL-CLI-162–169`, continuous after `REL-CLI-161`.
- Normative entries: 8; non-normative entries: 0.
- Modal strength, conditions, exceptions and qualifications are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 14 preserves the source's normative boundaries without selecting unresolved wire formats, registries or governance policy.

This part is ready for founder review and later canonical assembly.
