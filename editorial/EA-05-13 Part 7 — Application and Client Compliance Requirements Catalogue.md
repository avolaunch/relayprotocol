# EA-05-13 — Application and Client Compliance Requirements Catalogue

## Part 7 — Restoration, Unsupported Records and Round-Trip Safety

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Client Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Record restoration, unsupported-Schema handling, preserve-only support, unknown-field preservation and round-trip safety.

The authoritative design source remains `design-notes/13-application-and-client-compliance-model.md`.

---

# 2. Scope

This part covers Sections 31–35 and `REM-13-093–101`. Section 36 and later extension-Schema requirements are deferred.

---

# 3. Requirements

---

## REL-CLI-088

### Title

Restoration as a new canonical operation

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

If Record restoration is supported, an Application **MUST** treat restoration as a new canonical operation.

### Rationale

This requirement preserves historical integrity, unsupported-Record safety, preserve-only scope and lossless cross-Application editing.

### Source

- REM-13-093
- `design-notes/13-application-and-client-compliance-model.md`, Sections 31–35

### Related Invariants

- CI-07
- CI-09
- CI-10

---

## REL-CLI-089

### Title

Historical deletion-event preservation

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** erase the historical deletion Event when restoring a Record.

### Rationale

This requirement preserves historical integrity, unsupported-Record safety, preserve-only scope and lossless cross-Application editing.

### Source

- REM-13-094
- `design-notes/13-application-and-client-compliance-model.md`, Sections 31–35

### Related Invariants

- CI-07
- CI-09
- CI-10

---

## REL-CLI-090

### Title

Unsupported-Schema handling

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

An Application encountering an unsupported Schema **MUST**:

1. preserve the Record;
2. avoid destructive editing;
3. display safe metadata where possible;
4. explain that the format is unsupported; and
5. offer an appropriate compatible Application where available.

### Rationale

This requirement preserves historical integrity, unsupported-Record safety, preserve-only scope and lossless cross-Application editing.

### Source

- REM-13-095
- `design-notes/13-application-and-client-compliance-model.md`, Sections 31–35

### Related Invariants

- CI-07
- CI-09
- CI-10

---

## REL-CLI-091

### Title

No silent reduced-format conversion

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** silently convert an unsupported Record into a reduced format.

### Rationale

This requirement preserves historical integrity, unsupported-Record safety, preserve-only scope and lossless cross-Application editing.

### Source

- REM-13-096
- `design-notes/13-application-and-client-compliance-model.md`, Sections 31–35

### Related Invariants

- CI-07
- CI-09
- CI-10

---

## REL-CLI-092

### Title

Preserve-only support obligations

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

An Application claiming preserve-only support **MUST** preserve:

1. Record URI;
2. Schema;
3. content;
4. extensions;
5. Blob references;
6. provenance;
7. visibility; and
8. version metadata.

### Rationale

This requirement preserves historical integrity, unsupported-Record safety, preserve-only scope and lossless cross-Application editing.

### Source

- REM-13-097
- `design-notes/13-application-and-client-compliance-model.md`, Sections 31–35

### Related Invariants

- CI-07
- CI-09
- CI-10

---

## REL-CLI-093

### Title

No render or edit obligation for preserve-only support

**Level:** Operational

**Normative Keyword:** **MUST NOT**

### Statement

An Application claiming preserve-only support **MUST NOT** be required to render or edit the preserved Record merely to satisfy preserve-only support.

### Rationale

This requirement preserves historical integrity, unsupported-Record safety, preserve-only scope and lossless cross-Application editing.

### Source

- REM-13-098
- `design-notes/13-application-and-client-compliance-model.md`, Sections 31–35

### Related Invariants

- CI-07
- CI-09
- CI-10

---

## REL-CLI-094

### Title

Unknown valid extension-field preservation

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

When editing a Record it otherwise supports, an Application **MUST** preserve unknown valid extension fields.

### Rationale

This requirement preserves historical integrity, unsupported-Record safety, preserve-only scope and lossless cross-Application editing.

### Source

- REM-13-099
- `design-notes/13-application-and-client-compliance-model.md`, Sections 31–35

### Related Invariants

- CI-07
- CI-09
- CI-10

---

## REL-CLI-095

### Title

No stripping another Application's fields

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** parse, rewrite and save a Record in a manner that strips fields belonging to another Application.

### Rationale

This requirement preserves historical integrity, unsupported-Record safety, preserve-only scope and lossless cross-Application editing.

### Source

- REM-13-100
- `design-notes/13-application-and-client-compliance-model.md`, Sections 31–35

### Related Invariants

- CI-07
- CI-09
- CI-10

---

## REL-CLI-096

### Title

Round-trip safety test

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

A compliant Editing Application **SHOULD** pass a round-trip test that:

1. retrieves a Record containing known and unknown fields;
2. modifies a supported field;
3. submits an update;
4. preserves all unknown fields that remain valid; and
5. retains the same Record URI and Schema.

### Rationale

This requirement preserves historical integrity, unsupported-Record safety, preserve-only scope and lossless cross-Application editing.

### Source

- REM-13-101
- `design-notes/13-application-and-client-compliance-model.md`, Sections 31–35

### Related Invariants

- CI-07
- CI-09
- CI-10

---

# 4. Non-Normative Material Accounting

No independently numbered non-normative entry occurs in this range. No example payload, renderer, editor or test implementation is selected.

---

# 5. Consolidation and Traceability Record

Every identifier in `REM-13-093–101` appears in a Source field. All unsupported-Schema actions, preserve-only fields and round-trip steps remain represented.

---

# 6. Editorial QA

- Coverage: Sections 31–35; `REM-13-093–101`.
- Numbering: `REL-CLI-088–096`, continuous after `REL-CLI-087`.
- Normative entries: 9.
- Restoration remains conditional on support and preserves deletion history.
- Preserve-only support creates no rendering or editing obligation.
- Unknown-field duties retain validity and otherwise-supported qualifications.
- Round-trip testing retains SHOULD strength.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 7 preserves unsupported data and historical integrity without requiring interpretation or editing support.

This part is ready for founder review and later canonical assembly.
