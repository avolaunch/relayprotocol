# REM-13 Part 24 — Application and Client Compliance Requirement Extraction Matrix (Sections 116–120)

## Document status

**Canonical editorial extraction**

This document accounts for unresolved design questions in Sections 116–120 of `design-notes/13-application-and-client-compliance-model.md`.

The authoritative design source remains the sole normative source. This part continues after `REM-13-266` without allocating new requirement identifiers.

---

## Extraction scope

This part covers unresolved questions concerning local-first authority, Application certification, proprietary canonical Blob formats, derived profiling and continuous AI Agent autonomy.

No ordinary requirement identifier is allocated because the source contains questions rather than settled protocol requirements.

---

## Open-question accounting

### Section 116 — Local-first authority

It remains unresolved how locally signed offline Commits interact with Provider-issued Permission Grants and multi-device conflict resolution.

No offline-authority hierarchy, signature rule, Permission reconciliation method or conflict algorithm is selected.

### Section 117 — Application certification

It remains unresolved which compliance profiles require automated testing, independent review or full certification.

No profile-to-assurance mapping, certifier or certification threshold is selected.

### Section 118 — Proprietary formats

It remains unresolved what minimum documentation or export obligation applies when an Application uses a proprietary canonical Blob format.

No documentation minimum, export format or conversion requirement is selected.

### Section 119 — Derived profiling

It remains unresolved which inferred profiles require explicit consent and which may remain transient Application behaviour.

No profile taxonomy, consent threshold or transience duration is selected.

### Section 120 — AI Agent autonomy

It remains unresolved which additional safeguards apply when an AI Client acts continuously across several Relay collections.

No autonomy profile, collection limit, supervision rule or additional safeguard is selected.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 116–120; Section 121 and later questions are excluded.
- All five source sections remain unresolved.

## Numbering verification

- Previous endpoint remains `REM-13-266`.
- No identifier is allocated in this part.
- The next normative or provisional extraction, if any, will begin at `REM-13-267`.

## Traceability verification

- Every source question has an explicit accounting subsection.
- Offline authority, certification, proprietary formats, profiling and Agent autonomy remain independently traceable.

## Normative-language verification

- No question is converted into MUST, SHOULD or MAY behaviour.
- No hidden default, preferred answer or provisional settlement is introduced.

## Non-normative verification

- Possible assurance modes and consent outcomes remain unresolved rather than selected.

## Editorial verification

- Local-first authority retains both Provider-Grant and multi-device-conflict dimensions.
- Proprietary-format scope remains tied to canonical Blobs.
- AI autonomy remains scoped to continuous cross-collection action.
