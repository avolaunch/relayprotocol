# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 64 — Open Design Question Register

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft — Open Questions Preserved

---

# 1. Purpose

This part preserves the twelve unresolved Section 87 design questions without selecting answers or creating normative catalogue requirements from undecided design space.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 87 and verified REM-07 requirements `REM-07-626` through `REM-07-637`.

---

# 3. Open Question Register

| Source | Unresolved question | Status |
|---|---|---|
| `REM-07-626` | Deterministic canonical Commit encoding (canonical JSON, CBOR, DAG-CBOR or another encoding). | Open Question |
| `REM-07-627` | Authenticated data structure balancing proofs, updates, partial synchronisation and simplicity. | Open Question |
| `REM-07-628` | Usual Repository Commit signing-key custody model. | Open Question |
| `REM-07-629` | When individual Record signatures supplement Commit-level signing. | Open Question |
| `REM-07-630` | Checkpoint frequency and checkpoint-signing authority. | Open Question |
| `REM-07-631` | Minimum evidence surviving pruning for Relay v0.1 compliance. | Open Question |
| `REM-07-632` | Required, recommended or optional status of independent witnessing. | Open Question |
| `REM-07-633` | Whether Relay specifies an optional trusted timestamp profile. | Open Question |
| `REM-07-634` | Required and optional v0.1 hash-algorithm profile. | Open Question |
| `REM-07-635` | Plaintext, ciphertext or layered permanent encrypted-Blob identity. | Open Question |
| `REM-07-636` | Fork-resolution authority after compromise, equivocation or split-brain migration. | Open Question |
| `REM-07-637` | v0.1 complexity accepted for offline and multi-device Commit creation. | Open Question |

---

# 4. Non-Normative Material Accounting

All twelve entries remain unresolved design questions. This part adds no `REL-COM` identifier because doing so would falsely present an undecided option as a normative requirement.

---

# 5. Editorial QA

- Covered source: Section 87; `REM-07-626`–`637`.
- Previous and current catalogue endpoint: `REL-COM-334`; no new catalogue identifier is introduced.
- All twelve REM entries are represented exactly once in the register.
- Every entry remains marked Open Question.
- No encoding, authenticated data structure, key-custody model, signature policy, Checkpoint policy, pruning minimum, witnessing status, timestamp profile, hash profile, encrypted-Blob identity, Fork authority or local-first complexity choice is selected.
- The existing encrypted-Blob question remains consistent with Part 45.

---

# Editorial Review Notes

Part 64 is an unresolved-question register, not a normative catalogue expansion. Founder decisions remain necessary before any of these choices can be canonicalised.