# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 65 — Provisional v0.1 Decision Register

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft — Provisional Decisions Preserved

---

# 1. Purpose

This part preserves the eighteen Section 88 v0.1 decisions as explicitly provisional and avoids duplicating requirements and invariants already catalogued from their substantive source sections.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 88 and verified REM-07 requirements `REM-07-638` through `REM-07-655`.

---

# 3. Provisional v0.1 Decision Register

| Source | Provisional decision | Normative treatment |
|---|---|---|
| `REM-07-638` | Commits form a signed hash-linked history. | Provisional decision; no RFC 2119 keyword added. |
| `REM-07-639` | Every non-Genesis Commit references one previous canonical Commit. | Provisional decision; no RFC 2119 keyword added. |
| `REM-07-640` | One canonical Repository Head exists at a time. | Provisional decision; no RFC 2119 keyword added. |
| `REM-07-641` | Operations in an accepted Commit are applied atomically. | Provisional decision; no RFC 2119 keyword added. |
| `REM-07-642` | Record content and Blobs use cryptographic hashes. | Provisional decision; no RFC 2119 keyword added. |
| `REM-07-643` | Each Commit contains or references a resulting Repository State Root. | Provisional decision; no RFC 2119 keyword added. |
| `REM-07-644` | Repository authority is distinct from Application submission authority. | Provisional decision; no RFC 2119 keyword added. |
| `REM-07-645` | Ordinary Repository signing MAY use a delegated Repository key. | Provisional `MAY` retained. |
| `REM-07-646` | High-authority Commits require stronger Identity authority than ordinary Commits. | Provisional decision; no RFC 2119 keyword added. |
| `REM-07-647` | Historical key-validity evidence is retained for verification. | Provisional decision; no RFC 2119 keyword added. |
| `REM-07-648` | Stale-Head submissions are rejected. | Provisional decision; no RFC 2119 keyword added. |
| `REM-07-649` | Forks are detected and require explicit resolution. | Provisional decision; no RFC 2119 keyword added. |
| `REM-07-650` | Repository exports are independently verifiable. | Provisional decision; no RFC 2119 keyword added. |
| `REM-07-651` | Full Repository history MAY later be checkpointed or archived. | Provisional `MAY` retained. |
| `REM-07-652` | Deleted content MAY be removed while hashes and tombstones remain. | Provisional `MAY` retained. |
| `REM-07-653` | External witnesses and Transparency Logs remain optional. | Provisional optionality retained. |
| `REM-07-654` | Relay v0.1 does not require a public blockchain or global consensus. | Provisional non-requirement retained. |
| `REM-07-655` | Verification tooling MUST work independently of the active Provider. | Provisional `MUST` retained. |

---

# 4. Catalogue Treatment

These entries summarise requirements, permissions, prohibitions and invariants already catalogued from the substantive Sections 1–85. No new `REL-COM` identifier is introduced because duplicating the summary statements would create parallel catalogue requirements.

The explicit `MAY` wording in `REM-07-645`, `651` and `652`, the explicit `MUST` in `REM-07-655`, optionality in `REM-07-653`, and non-requirement in `REM-07-654` remain visible and unaltered.

---

# 5. Editorial QA

- Covered source: Section 88; `REM-07-638`–`655`.
- Previous and current catalogue endpoint: `REL-COM-334`; no duplicate catalogue identifiers are introduced.
- All eighteen REM entries are represented exactly once.
- Every entry remains visibly provisional to v0.1.
- Explicit `MAY`, `MUST`, optionality and non-requirement wording is retained.
- Statements without an RFC 2119 keyword are not silently upgraded to `MUST`.
- No provisional decision is marked final or canonical.
- No blockchain, global consensus, Witness or Transparency Log requirement is invented.

---

# Editorial Review Notes

Part 65 preserves the v0.1 working assumptions as a provisional register and prevents summary duplication from obscuring their original catalogue sources.