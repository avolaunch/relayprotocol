# EA-05-13 — Application and Client Compliance Requirements Catalogue

## Part 24 — Authority, Certification, Proprietary Formats and Agent Open Questions

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Client Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part preserves unresolved design questions without selecting answers or manufacturing normative requirements.

The authoritative design source remains `design-notes/13-application-and-client-compliance-model.md`.

---

# 2. Scope

This part covers Sections 116–120. It follows `REM-13-266` without allocating a new REM or `REL-CLI` identifier.

---

# 3. Requirements

No `REL-CLI` identifier is allocated because these sections contain questions rather than settled protocol requirements.

---

# 4. Open-Question Accounting

### Section 116 — Local-first authority

It remains unresolved how locally signed offline Commits interact with Provider-issued Permission Grants and multi-device conflict resolution. No offline-authority hierarchy, signature rule, Permission reconciliation method or conflict algorithm is selected.

### Section 117 — Application certification

It remains unresolved which compliance profiles require automated testing, independent review or full certification. No profile-to-assurance mapping, certifier or certification threshold is selected.

### Section 118 — Proprietary formats

It remains unresolved what minimum documentation or export obligation applies when an Application uses a proprietary canonical Blob format. No documentation minimum, export format or conversion requirement is selected.

### Section 119 — Derived profiling

It remains unresolved which inferred profiles require explicit consent and which may remain transient Application behaviour. No profile taxonomy, consent threshold or transience duration is selected.

### Section 120 — AI Agent autonomy

It remains unresolved which additional safeguards apply when an AI Client acts continuously across several Relay collections. No autonomy profile, collection limit, supervision rule or additional safeguard is selected.

---

# 5. Consolidation and Traceability Record

Every source question in Sections 116–120 has an explicit accounting subsection. No hidden default, preferred answer or provisional settlement is introduced.

---

# 6. Editorial QA

- Coverage: Sections 116–120.
- Numbering: no allocation; the previous endpoint remains `REL-CLI-240`.
- Normative entries: 0; unresolved questions: 5.
- Candidate terms, mechanisms and assurance modes remain non-normative.
- The next normative allocation remains `REL-CLI-241`.

---

# Editorial Review Notes

Part 24 is an accounting-only catalogue part and is ready for founder review and later canonical assembly.
