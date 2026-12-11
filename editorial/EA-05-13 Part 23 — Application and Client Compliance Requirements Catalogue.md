# EA-05-13 — Application and Client Compliance Requirements Catalogue

## Part 23 — Canonical Completeness, Portability and Client Identity Open Questions

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Client Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part preserves unresolved design questions without selecting answers or manufacturing normative requirements.

The authoritative design source remains `design-notes/13-application-and-client-compliance-model.md`.

---

# 2. Scope

This part covers Sections 111–115. It follows `REM-13-266` without allocating a new REM or `REL-CLI` identifier.

---

# 3. Requirements

No `REL-CLI` identifier is allocated because these sections contain questions rather than settled protocol requirements.

---

# 4. Open-Question Accounting

### Section 111 — Canonical completeness threshold

It remains unresolved how conformance tests determine whether an Application's Relay representation is materially complete enough for the feature it claims to support. No completeness metric, comparison method, threshold or feature-specific rule is selected.

### Section 112 — Non-portable feature disclosure

It remains unresolved which standard vocabulary should describe Portable, Partially portable, Preserved but unsupported, Application-dependent, Local-only and Derived states. The listed terms remain candidate vocabulary and do not become a normative enumeration.

### Section 113 — Rich editing state

It remains unresolved which collaborative editing concepts should receive common Relay Schemas rather than remain Application extensions. No common collaborative Schema or extension boundary is selected.

### Section 114 — Client-side encryption

It remains unresolved how Applications should support end-to-end encrypted Records while preserving multi-Application interoperability. No encryption method, key model or interoperability mechanism is selected.

### Section 115 — Application Manifests

It remains unresolved whether every command-line tool and local open-source Client requires a registered Application Identity or whether some may use user-controlled local credentials. No registration exception, local-credential profile or Identity mechanism is selected.

---

# 5. Consolidation and Traceability Record

Every source question in Sections 111–115 has an explicit accounting subsection. No hidden default, preferred answer or provisional settlement is introduced.

---

# 6. Editorial QA

- Coverage: Sections 111–115.
- Numbering: no allocation; the previous endpoint remains `REL-CLI-240`.
- Normative entries: 0; unresolved questions: 5.
- Candidate terms, mechanisms and assurance modes remain non-normative.
- The next normative allocation remains `REL-CLI-241`.

---

# Editorial Review Notes

Part 23 is an accounting-only catalogue part and is ready for founder review and later canonical assembly.
