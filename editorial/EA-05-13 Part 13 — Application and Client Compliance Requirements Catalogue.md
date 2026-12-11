# EA-05-13 — Application and Client Compliance Requirements Catalogue

## Part 13 — Visibility, External Retention and AI Context

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Client Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines visibility-change handling, external-retention declarations, distinct AI-purpose disclosure, external model-provider disclosure and AI context minimisation.

The authoritative design source remains `design-notes/13-application-and-client-compliance-model.md`.

---

# 2. Scope

This part covers Sections 61–65 and `REM-13-163–173`. Section 66 and later AI-output requirements are deferred.

---

# 3. Requirements

---

## REL-CLI-152

### Title

Future access and distribution after visibility restriction

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

If a Record changes from public to restricted or private, an Application **MUST** update future access and distribution.

### Rationale

This requirement preserves visibility authority, accurate external-retention disclosure and purpose-specific, minimised AI processing.

### Source

- REM-13-163
- `design-notes/13-application-and-client-compliance-model.md`, Sections 61–65

### Related Invariants

- CI-06
- CI-07
- CI-11

---

## REL-CLI-153

### Title

No indefinite public-display authority from prior cache

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A previously public cache **MUST NOT** grant indefinite authority to continue displaying a restricted or private Record as public under Relay compliance.

### Rationale

This requirement preserves visibility authority, accurate external-retention disclosure and purpose-specific, minimised AI processing.

### Source

- REM-13-164
- `design-notes/13-application-and-client-compliance-model.md`, Sections 61–65

### Related Invariants

- CI-06
- CI-07
- CI-11

---

## REL-CLI-154

### Title

Separate legal and archival exceptions

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

Legal and archival exceptions **MAY** apply separately to visibility-change handling.

### Rationale

This requirement preserves visibility authority, accurate external-retention disclosure and purpose-specific, minimised AI processing.

### Source

- REM-13-165
- `design-notes/13-application-and-client-compliance-model.md`, Sections 61–65

### Related Invariants

- CI-06
- CI-07
- CI-11

---

## REL-CLI-155

### Title

External Relay-data retention declaration

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

An Application **MUST** declare whether it retains Relay data outside the source Repository.

### Rationale

This requirement preserves visibility authority, accurate external-retention disclosure and purpose-specific, minimised AI processing.

### Source

- REM-13-166
- `design-notes/13-application-and-client-compliance-model.md`, Sections 61–65

### Related Invariants

- CI-06
- CI-07
- CI-11

---

## REL-CLI-156

### Title

Retention declaration accuracy

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

An Application's external-retention declaration **MUST** match its actual behaviour.

### Rationale

This requirement preserves visibility authority, accurate external-retention disclosure and purpose-specific, minimised AI processing.

### Source

- REM-13-168
- `design-notes/13-application-and-client-compliance-model.md`, Sections 61–65

### Related Invariants

- CI-06
- CI-07
- CI-11

---

## REL-CLI-157

### Title

AI-purpose disclosure

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

An Application invoking AI **MUST** disclose whether it performs:

1. inference;
2. summarisation;
3. generation;
4. personalisation;
5. embedding;
6. retrieval;
7. fine-tuning;
8. evaluation;
9. general model training; or
10. human review.

### Rationale

This requirement preserves visibility authority, accurate external-retention disclosure and purpose-specific, minimised AI processing.

### Source

- REM-13-169
- `design-notes/13-application-and-client-compliance-model.md`, Sections 61–65

### Related Invariants

- CI-06
- CI-07
- CI-11

---

## REL-CLI-158

### Title

No combined permission for all AI uses

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** combine all AI uses under one Permission.

### Rationale

This requirement preserves visibility authority, accurate external-retention disclosure and purpose-specific, minimised AI processing.

### Source

- REM-13-170
- `design-notes/13-application-and-client-compliance-model.md`, Sections 61–65

### Related Invariants

- CI-06
- CI-07
- CI-11

---

## REL-CLI-159

### Title

External model-provider disclosure

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

Where an external model provider receives Relay data, an Application **SHOULD** identify:

1. the provider;
2. data categories sent;
3. processing purpose;
4. retention;
5. training policy;
6. region where relevant; and
7. whether humans may review data.

### Rationale

This requirement preserves visibility authority, accurate external-retention disclosure and purpose-specific, minimised AI processing.

### Source

- REM-13-171
- `design-notes/13-application-and-client-compliance-model.md`, Sections 61–65

### Related Invariants

- CI-06
- CI-07
- CI-11

---

## REL-CLI-160

### Title

AI context minimisation

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

An AI Client **MUST** send only the Records reasonably necessary for the requested task.

### Rationale

This requirement preserves visibility authority, accurate external-retention disclosure and purpose-specific, minimised AI processing.

### Source

- REM-13-172
- `design-notes/13-application-and-client-compliance-model.md`, Sections 61–65

### Related Invariants

- CI-06
- CI-07
- CI-11

---

## REL-CLI-161

### Title

No whole-Repository transmission when a limited set suffices

**Level:** Operational

**Normative Keyword:** **SHOULD NOT**

### Statement

An AI Client **SHOULD NOT** transmit the entire Repository when a limited Record set is sufficient.

### Rationale

This requirement preserves visibility authority, accurate external-retention disclosure and purpose-specific, minimised AI processing.

### Source

- REM-13-173
- `design-notes/13-application-and-client-compliance-model.md`, Sections 61–65

### Related Invariants

- CI-06
- CI-07
- CI-11

---

# 4. Non-Normative Material Accounting

- `REM-13-167`: Retention declarations are non-normative options remains non-normative.

Possible retention labels remain illustrative and select no mandatory vocabulary or retention outcome.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-13-163–173` appears in a Source field. The non-normative retention options remain accounted for. All AI activities and model-provider disclosure fields remain represented.

---

# 6. Editorial QA

- Coverage: Sections 61–65; `REM-13-163–173`.
- Numbering: `REL-CLI-152–161`, continuous after `REL-CLI-151`.
- Normative entries: 10; non-normative entries: 1.
- Prior public caching creates no indefinite display authority.
- Legal and archival exceptions remain separately permitted.
- Retention declarations must match actual behaviour.
- AI purposes remain distinct and context remains task-limited.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 13 preserves visibility and AI-purpose boundaries without selecting retention vocabulary or a model-provider registry.

This part is ready for founder review and later canonical assembly.
