# REM-14 Part 24 — Conformance Testing Requirement Extraction Matrix (Sections 116–120)

## Document status

**Canonical editorial extraction**

This document accounts for unresolved design questions in Sections 116–120 of `design-notes/14-conformance-testing-model.md`.

The authoritative design source remains the sole normative source. This part continues after `REM-14-195` without allocating a new requirement identifier.

---

## Extraction scope

This part covers unresolved questions concerning privacy review, security review, Canonical Record Rule measurement, interoperability matrices and test-suite governance.

No ordinary requirement identifier is allocated because the source contains questions rather than settled protocol requirements.

---

## Open-question accounting

### Section 116 — Privacy review

It remains unresolved whether Full Relay Provider certification includes privacy and role-separation review beyond black-box protocol tests. No privacy-review scope or assurance level is selected.

### Section 117 — Security review

It remains unresolved which profiles require penetration testing or cryptographic implementation review. No profile mapping, testing depth or review method is selected.

### Section 118 — Canonical Record Rule measurement

It remains unresolved how the suite determines whether an Application has kept materially important state outside Relay. Automated inspection, declared feature maps, manual review and export comparison remain candidate methods only.

### Section 119 — Interoperability matrix

It remains unresolved whether Relay governance publishes a matrix of direct Provider and Application interoperability results. No publication duty, matrix format or inclusion criterion is selected.

### Section 120 — Test-suite governance

It remains unresolved who may add, modify or remove conformance tests. No maintainer, voting rule or change-control procedure is selected.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 116–120.
- All five source sections remain unresolved.

## Numbering verification

- Previous endpoint remains `REM-14-195`.
- No identifier is allocated in this part.
- The next normative or provisional extraction begins at `REM-14-196`.

## Traceability verification

- Every source question has an explicit accounting subsection.
- Privacy, security, canonical-state measurement, interoperability reporting and suite governance remain independently traceable.

## Normative-language verification

- No question is converted into **MUST**, **SHOULD** or **MAY** behaviour.
- No hidden default, preferred answer or provisional settlement is introduced.

## Non-normative verification

- Candidate Canonical Record Rule measurement methods remain non-normative.

## Editorial verification

- Privacy and role separation remain distinct from black-box testing.
- Security review remains profile-dependent and unresolved.
- Test-suite governance remains unassigned.
