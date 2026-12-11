# EA-05-13 — Application and Client Compliance Requirements Catalogue

## Part 17 — Installation Isolation, Incident Response and Purpose Limitation

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Client Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines installation isolation, incident response and purpose limitation requirements for conforming Applications and Clients.

The authoritative design source remains `design-notes/13-application-and-client-compliance-model.md`.

---

# 2. Scope

This part covers Sections 81–85 and `REM-13-199–208`. Later requirements remain deferred to subsequent catalogue parts.

---

# 3. Requirements

---

## REL-CLI-186

### Title

Installation-compromise isolation

**Level:** Operational

**Normative Keyword:** **SHOULD NOT**

### Statement

Compromise of one Application installation **SHOULD NOT** automatically compromise:

1. every installation;
2. root identity authority;
3. recovery authority; or
4. migration authority.

### Rationale

This requirement preserves installation isolation, accountable incident response and purpose-limited processing.

### Source

- REM-13-199
- `design-notes/13-application-and-client-compliance-model.md`, Sections 81–85

### Related Invariants

- CI-06
- CI-10
- CI-11

---

## REL-CLI-187

### Title

Independent installation revocation where supported

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Where supported, each Application installation **SHOULD** have independent revocation.

### Rationale

This requirement preserves installation isolation, accountable incident response and purpose-limited processing.

### Source

- REM-13-200
- `design-notes/13-application-and-client-compliance-model.md`, Sections 81–85

### Related Invariants

- CI-06
- CI-10
- CI-11

---

## REL-CLI-188

### Title

Local restricted and private Record protection

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Applications storing restricted or private Records locally **SHOULD** use suitable device security, such as:

1. platform-secured storage;
2. encryption;
3. authenticated sessions;
4. secure deletion where practical; and
5. inactivity locking.

### Rationale

This requirement preserves installation isolation, accountable incident response and purpose-limited processing.

### Source

- REM-13-201
- `design-notes/13-application-and-client-compliance-model.md`, Sections 81–85

### Related Invariants

- CI-06
- CI-10
- CI-11

---

## REL-CLI-189

### Title

Published Application security contact

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

The Application Controller **MUST** publish a security contact.

### Rationale

This requirement preserves installation isolation, accountable incident response and purpose-limited processing.

### Source

- REM-13-202
- `design-notes/13-application-and-client-compliance-model.md`, Sections 81–85

### Related Invariants

- CI-06
- CI-10
- CI-11

---

## REL-CLI-190

### Title

Application incident-response process

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

The Application Controller **MUST** have a process for:

1. key compromise;
2. token compromise;
3. malicious release;
4. data leak;
5. unauthorised retention; and
6. sub-processor compromise.

### Rationale

This requirement preserves installation isolation, accountable incident response and purpose-limited processing.

### Source

- REM-13-203
- `design-notes/13-application-and-client-compliance-model.md`, Sections 81–85

### Related Invariants

- CI-06
- CI-10
- CI-11

---

## REL-CLI-191

### Title

Material incident notification

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

Affected users and Providers **SHOULD** be informed of an Application incident where materially necessary.

### Rationale

This requirement preserves installation isolation, accountable incident response and purpose-limited processing.

### Source

- REM-13-204
- `design-notes/13-application-and-client-compliance-model.md`, Sections 81–85

### Related Invariants

- CI-06
- CI-10
- CI-11

---

## REL-CLI-192

### Title

Compromised-Application response

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

If an Application is compromised, it **SHOULD**:

1. revoke affected keys;
2. publish an updated Application Manifest;
3. notify Providers;
4. stop unsafe processing;
5. support user review;
6. identify affected installations or Permission Grants; and
7. require re-authorisation where needed.

### Rationale

This requirement preserves installation isolation, accountable incident response and purpose-limited processing.

### Source

- REM-13-205
- `design-notes/13-application-and-client-compliance-model.md`, Sections 81–85

### Related Invariants

- CI-06
- CI-10
- CI-11

---

## REL-CLI-193

### Title

No automatic invalidation of valid canonical Records after compromise

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Application compromise **MUST NOT** automatically invalidate canonical Records previously created through valid authority.

### Rationale

This requirement preserves installation isolation, accountable incident response and purpose-limited processing.

### Source

- REM-13-206
- `design-notes/13-application-and-client-compliance-model.md`, Sections 81–85

### Related Invariants

- CI-06
- CI-10
- CI-11

---

## REL-CLI-194

### Title

Approved and lawful purpose limitation

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Applications **MUST** use Relay data only for approved and lawful purposes.

### Rationale

This requirement preserves installation isolation, accountable incident response and purpose-limited processing.

### Source

- REM-13-207
- `design-notes/13-application-and-client-compliance-model.md`, Sections 81–85

### Related Invariants

- CI-06
- CI-10
- CI-11

---

## REL-CLI-195

### Title

Record possession does not imply unrelated-use Permission

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Possession of a Record **MUST NOT** imply Permission to use it for:

1. advertising;
2. profiling;
3. resale;
4. general training;
5. unrelated analytics; or
6. identity inference.

### Rationale

This requirement preserves installation isolation, accountable incident response and purpose-limited processing.

### Source

- REM-13-208
- `design-notes/13-application-and-client-compliance-model.md`, Sections 81–85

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

Every normative identifier in `REM-13-199–208` appears in a Source field. Any non-normative item remains explicitly accounted for and does not receive a `REL-CLI` identifier.

---

# 6. Editorial QA

- Coverage: Sections 81–85; `REM-13-199–208`.
- Numbering: `REL-CLI-186–195`, continuous after `REL-CLI-185`.
- Normative entries: 10; non-normative entries: 0.
- Modal strength, conditions, exceptions and qualifications are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 17 preserves the source's normative boundaries without selecting unresolved wire formats, registries or governance policy.

This part is ready for founder review and later canonical assembly.
