# REM-13 Part 14 — Application and Client Compliance Requirement Extraction Matrix (Sections 66–70)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 66–70 of `design-notes/13-application-and-client-compliance-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-13 sequence from `REM-13-173`.

---

## Extraction scope

This part covers AI-output status, AI-purpose separation, AI provenance, Personal Agent authority and Automation Client declarations.

Requirement identifiers continue at `REM-13-174`.

---

## REM-13-174 — AI-output classification

**Source**  
Section 66 lists statuses under which AI-generated output must be classified.

**Requirement**  
AI-generated output **MUST** be clearly classified as:

1. temporary output;
2. local draft;
3. suggested edit;
4. derived Record; or
5. canonical Record.

**Classification**  
AI output; status classification; temporary output; draft; edit; derived Record; canonical Record.

---

## REM-13-175 — Repository acceptance for canonical AI output

**Source**  
Section 66 states that AI-generated output becomes canonical only after valid Repository acceptance.

**Requirement**  
AI-generated output **MUST** become canonical only after valid Repository acceptance.

**Classification**  
AI output; canonicality; Repository acceptance; validity.

---

## REM-13-176 — AI inference does not imply other AI purposes

**Source**  
Section 67 lists AI purposes not implied by Permission for inference.

**Requirement**  
Permission for AI inference **MUST NOT** imply Permission for:

1. general model training;
2. fine-tuning;
3. evaluation;
4. human review; or
5. embedding retention.

**Classification**  
AI purpose; inference; training; fine-tuning; evaluation; human review; embedding; prohibition.

---

## REM-13-177 — Authority for each materially distinct AI use

**Source**  
Section 67 requires appropriate authority for each materially distinct AI use.

**Requirement**  
Each materially distinct AI use **MUST** have appropriate authority.

**Classification**  
AI purpose; material distinction; authority.

---

## REM-13-178 — Structured AI provenance

**Source**  
Section 68 lists provenance an Application should preserve when AI-generated or AI-assisted output is saved as a Relay Record.

**Requirement**  
Where an AI-generated or AI-assisted output is saved as a Relay Record, an Application **SHOULD** preserve structured provenance including:

1. Application;
2. model service where appropriate;
3. creation mode;
4. source Records;
5. generation time; and
6. human approval status.

**Classification**  
AI provenance; Relay Record; model service; creation mode; source Record; time; approval.

---

## REM-13-179 — Valid Permission Grants for Personal Agents

**Source**  
Section 69 requires an AI Agent acting for a user to operate through valid Permission Grants.

**Requirement**  
An AI Agent acting on behalf of a user **MUST** operate through valid Permission Grants.

**Classification**  
Personal Agent; AI Agent; Permission Grant; user authority.

---

## REM-13-180 — No authority from Personal Agent description

**Source**  
Section 69 lists authority not granted merely by describing an AI Agent as the user's agent.

**Requirement**  
Describing an AI Agent as “the user's agent” **MUST NOT** grant:

1. unrestricted Repository access;
2. identity-management authority;
3. migration authority;
4. Permission to train models; or
5. authority to contact other identities.

**Classification**  
Personal Agent; Repository access; identity management; migration; training; contact authority; prohibition.

---

## REM-13-181 — Automation Client declaration

**Source**  
Section 70 lists information an Automation Client must declare.

**Requirement**  
An Automation Client **MUST** declare:

1. trigger;
2. schedule or Event source;
3. actions;
4. resources;
5. background operation;
6. duration;
7. failure behaviour; and
8. loop-prevention behaviour.

**Classification**  
Automation Client; trigger; schedule; Event; action; resource; background operation; duration; failure; loop prevention.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 66–70; Section 71 and later user-absent-action requirements are excluded.
- No AI-status vocabulary encoding, model identifier, provenance Schema, Personal Agent architecture or Automation trigger format is selected.
- “Where appropriate” remains attached to model-service provenance.

## Numbering verification

- Previous endpoint: `REM-13-173`.
- Current range: `REM-13-174` through `REM-13-181`.
- Eight identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All five AI-output statuses, five separated AI purposes, six provenance fields, five Personal Agent authority limits and eight Automation declaration fields remain represented.
- AI-output status remains separate from canonical Repository acceptance.

## Normative-language verification

- AI-output classification and valid Repository acceptance remain mandatory.
- Inference authority does not imply another AI use.
- Each materially distinct use requires authority.
- AI provenance retains SHOULD strength.
- Personal Agent terminology creates no additional authority.
- Automation declarations remain mandatory.

## Non-normative verification

- No model service, status label rendering, approval workflow or automation engine is made mandatory.

## Editorial verification

- AI-generated and AI-assisted outputs both remain within provenance scope when saved.
- Personal Agent authority remains bounded by valid Permission Grants.
- Loop-prevention behaviour remains an explicit Automation declaration field.
