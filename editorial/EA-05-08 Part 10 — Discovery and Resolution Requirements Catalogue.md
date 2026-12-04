# EA-05-08 — Discovery and Resolution Requirements Catalogue

## Part 10 — Permanent-Identifier Resolution and Identity Document Continuity

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Discovery and Resolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines reliable Relay-Identifier resolution, Provider-independent Identity Document publication, linked document updates and authoritative current-document determination.

The authoritative source remains `design-notes/08-discovery-and-resolution-model.md`.

---

# 2. Scope

This part covers Sections 21–25 and `REM-08-145` through `REM-08-172`. Section 26 and later sequence-number requirements are deferred.

---

# 3. Requirements

---

## REL-RES-061

### Title
Relay-Identifier Resolution Priority

**Level:** Constitutional  
**Normative Keyword:** **SHOULD**

### Statement

A resolver **SHOULD** prioritise reliable Relay-Identifier resolution over Handle-only resolution.

### Rationale

The permanent identifier is the durable basis of identity continuity beneath replaceable Handles.

### Source
- REM-08-145
- `design-notes/08-discovery-and-resolution-model.md`, Section 21

### Related Invariants
- CI-01
- AI-01

---

## REL-RES-062

### Title
Current Valid Identity Document Retrieval

**Level:** Architectural  
**Normative Keyword:** **MUST**

### Statement

A resolver **MUST** obtain the current valid Identity Document for the requested Relay Identifier.

### Rationale

Current authenticated operational state is required before Services or authority can be trusted.

### Source
- REM-08-146
- `design-notes/08-discovery-and-resolution-model.md`, Section 21

### Related Invariants
- CI-01
- CI-08
- AI-01

---

## REL-RES-063

### Title
Provider-Change Resolution Continuity

**Level:** Constitutional  
**Normative Keyword:** **MUST**

### Statement

Relay-Identifier resolution **MUST** remain operational when the current Provider changes.

### Rationale

Resolution cannot deliver Provider independence if changing Provider breaks the permanent identifier.

### Source
- REM-08-147
- `design-notes/08-discovery-and-resolution-model.md`, Section 21

### Related Invariants
- CI-01
- CI-03
- AI-04

---

## REL-RES-064

### Title
Active Provider Is Not Sole Publication Path

**Level:** Constitutional  
**Normative Keyword:** **MUST NOT**

### Statement

The current Relay Provider **MUST NOT** hold the only method of publishing a new Identity Document.

### Rationale

A sole Provider-controlled publication path would allow the Provider to block migration or recovery.

### Source
- REM-08-156
- `design-notes/08-discovery-and-resolution-model.md`, Section 23

### Related Invariants
- CI-03
- CI-11
- AI-04
- AI-06

---

## REL-RES-065

### Title
Provider-Independent Controller Authority Path

**Level:** Constitutional  
**Normative Keyword:** **MUST**

### Statement

The Controller **MUST** have at least one Identity Document publication authority path independent of the active Provider.

### Rationale

Independent authority preserves recovery and migration when the active Provider is unavailable, compromised or uncooperative.

### Source
- REM-08-157
- `design-notes/08-discovery-and-resolution-model.md`, Section 23

### Related Invariants
- CI-03
- CI-11
- AI-04
- AI-06

---

## REL-RES-066

### Title
Identity Document Predecessor Reference

**Level:** Architectural  
**Normative Keyword:** **SHOULD**

### Statement

Each Identity Document version **SHOULD** reference the previous Identity Document version.

### Rationale

Predecessor linkage supplies a verifiable continuity chain across operational updates.

### Source
- REM-08-159
- `design-notes/08-discovery-and-resolution-model.md`, Section 24

### Related Invariants
- CI-08
- CI-10
- AI-02

---

## REL-RES-067

### Title
Identity Document Update Information

**Level:** Architectural  
**Normative Keyword:** **SHOULD**

### Statement

A new Identity Document **SHOULD** include:

1. the Relay Identifier;
2. the document version;
3. the previous Identity Document hash;
4. updated keys;
5. updated Services;
6. the update time; and
7. the authorising signature.

### Rationale

These elements bind the update to the identity, sequence, predecessor, current operations, time and valid authority.

### Source
- REM-08-161
- REM-08-162
- REM-08-163
- REM-08-164
- REM-08-165
- REM-08-166
- REM-08-167
- `design-notes/08-discovery-and-resolution-model.md`, Section 24

### Related Invariants
- CI-01
- CI-08
- CI-10
- AI-02

---

## REL-RES-068

### Title
Multiple Identity Document Evaluation

**Level:** Architectural  
**Normative Keyword:** **MAY**

### Statement

A resolver **MAY** encounter and evaluate several Identity Document versions for one Relay Identity.

### Rationale

Caching, replication, migration and recovery can expose multiple versions that require authority-aware comparison.

### Source
- REM-08-169
- `design-notes/08-discovery-and-resolution-model.md`, Section 25

### Related Invariants
- CI-08
- CI-10
- AI-01

---

## REL-RES-069

### Title
Current Valid Document Determination

**Level:** Architectural  
**Normative Keyword:** **MUST**

### Statement

A resolver **MUST** determine which valid Identity Document is current.

### Rationale

Returning several versions without identifying current authority would not complete resolution.

### Source
- REM-08-170
- `design-notes/08-discovery-and-resolution-model.md`, Section 25

### Related Invariants
- CI-08
- CI-10
- AI-01

---

## REL-RES-070

### Title
Version Number Alone Is Insufficient

**Level:** Security  
**Normative Keyword:** **MUST NOT**

### Statement

A resolver **MUST NOT** treat a higher Identity Document version number alone as sufficient evidence of current authority when the update was not validly authorised.

### Rationale

Version monotonicity cannot replace authority validation.

### Source
- REM-08-172
- `design-notes/08-discovery-and-resolution-model.md`, Section 25

### Related Invariants
- CI-08
- CI-10
- AI-06

---

# 4. Non-Normative and Provisional Material Accounting

- `REM-08-148`–`154`: architecture significance and six resolution architectures remain non-normative, unselected options.
- `REM-08-155`: hybrid resolution remains a provisional v0.1 direction, not a final topology.
- `REM-08-158`, `160`, `168` and `171`: publication paths, chain examples, continuity analysis and current-document criteria remain non-normative.

---

# 5. Consolidation and Traceability Record

All normative identifiers in `REM-08-145`–`172` appear in the Source fields above. Shared-strength update fields are consolidated without dropping any field. Architecture choices remain outside the normative catalogue.

---

# 6. Editorial QA

- Coverage: Sections 21–25; `REM-08-145`–`172`.
- Numbering: `REL-RES-061`–`070`, continuous after `REL-RES-060`.
- Current-document retrieval and Provider-change continuity remain mandatory.
- Provider-independent publication retains both prohibition and Controller requirement.
- Update linkage and fields remain recommendations.
- Hybrid architecture remains provisional and unselected.
- A higher version number cannot replace valid authority.

---

# Editorial Review Notes

This part establishes the Provider-independent path from permanent Relay Identifier to the current authorised Identity Document.

This part is ready for founder review and later catalogue assembly.
