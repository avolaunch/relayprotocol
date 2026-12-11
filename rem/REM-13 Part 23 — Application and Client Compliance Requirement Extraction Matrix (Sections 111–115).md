# REM-13 Part 23 — Application and Client Compliance Requirement Extraction Matrix (Sections 111–115)

## Document status

**Canonical editorial extraction**

This document accounts for unresolved design questions in Sections 111–115 of `design-notes/13-application-and-client-compliance-model.md`.

The authoritative design source remains the sole normative source. This part continues after `REM-13-266` without allocating new requirement identifiers.

---

## Extraction scope

This part covers unresolved questions concerning canonical completeness, portability vocabulary, rich editing, client-side encryption and Application Identity requirements for command-line and local open-source Clients.

No ordinary requirement identifier is allocated because the source contains questions rather than settled protocol requirements.

---

## Open-question accounting

### Section 111 — Canonical completeness threshold

It remains unresolved how conformance tests determine whether an Application's Relay representation is materially complete enough for the feature it claims to support.

No completeness metric, comparison method, threshold or feature-specific rule is selected.

### Section 112 — Non-portable feature disclosure

It remains unresolved which standard vocabulary should describe Portable, Partially portable, Preserved but unsupported, Application-dependent, Local-only and Derived states.

The listed terms remain candidate vocabulary and do not become a normative enumeration.

### Section 113 — Rich editing state

It remains unresolved which collaborative editing concepts should receive common Relay Schemas rather than remain Application extensions.

No common collaborative Schema or extension boundary is selected.

### Section 114 — Client-side encryption

It remains unresolved how Applications should support end-to-end encrypted Records while preserving multi-Application interoperability.

No encryption method, key model or interoperability mechanism is selected.

### Section 115 — Application Manifests

It remains unresolved whether every command-line tool and local open-source Client requires a registered Application Identity or whether some may use user-controlled local credentials.

No registration exception, local-credential profile or Identity mechanism is selected.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 111–115; Section 116 and later questions are excluded.
- All five source sections remain unresolved.
- Candidate portability labels remain examples inside an open question.

## Numbering verification

- Previous endpoint remains `REM-13-266`.
- No identifier is allocated in this part.
- The next normative or provisional extraction, if any, will begin at `REM-13-267`.

## Traceability verification

- Every source question has an explicit accounting subsection.
- Canonical completeness, disclosure vocabulary, editing Schemas, encryption and Manifest identity remain independently traceable.

## Normative-language verification

- No question is converted into MUST, SHOULD or MAY behaviour.
- No hidden default, preferred answer or provisional settlement is introduced.

## Non-normative verification

- Candidate labels and possible Client categories remain non-normative.

## Editorial verification

- Material completeness remains tied to the feature claimed.
- Encryption retains the multi-Application interoperability constraint.
- Command-line and local open-source scope remains explicit.
