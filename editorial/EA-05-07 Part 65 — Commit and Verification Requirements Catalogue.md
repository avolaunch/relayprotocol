# EA-05-07 — Commit and Verification Requirements Catalogue

## Part 65 — Provisional v0.1 Decision Register

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Commit and Verification  
**Status:** Founder Review Draft — Provisional Decisions Preserved

---

# 1. Purpose

This part preserves all eighteen Section 88 v0.1 decisions as explicitly provisional. Consistent with established EA treatment, only decisions carrying an explicit RFC 2119 keyword generate catalogue identifiers; non-modal provisional assumptions remain traceable but unnumbered.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`.

---

# 2. Scope

This part covers source Section 88 and verified REM-07 requirements `REM-07-638` through `REM-07-655`.

---

# 3. Requirements

---

## REL-COM-335

### Title

Provisional Delegated Repository Signing Key

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

**Provisional v0.1:** ordinary Repository signing **MAY** use a delegated Repository key.

### Rationale

Delegation is permitted for ordinary signing while the design continues to distinguish ordinary Repository authority from stronger high-authority control.

### Source

- REM-07-645
- `design-notes/07-commit-and-verification-model.md`, Section 88

### Related Invariants

- CI-08
- CI-09
- AI-10

---

## REL-COM-336

### Title

Provisional History Checkpointing or Archiving

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

**Provisional v0.1:** full Repository history **MAY** later be checkpointed or archived.

### Rationale

The provisional design permits future storage optimisation without deciding the checkpoint or archival mechanism.

### Source

- REM-07-651
- `design-notes/07-commit-and-verification-model.md`, Section 88

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-12

---

## REL-COM-337

### Title

Provisional Erasure with Residual Integrity Evidence

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

**Provisional v0.1:** deleted content **MAY** be removed while hashes and tombstones remain as integrity evidence.

### Rationale

The provisional design reconciles content erasure with bounded evidence of prior existence and deletion.

### Source

- REM-07-652
- `design-notes/07-commit-and-verification-model.md`, Section 88

### Related Invariants

- CI-08
- CI-09
- CI-10
- AI-10

---

## REL-COM-338

### Title

Provisional Active-Provider-Independent Verification Tooling

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

**Provisional v0.1:** verification tooling **MUST** work independently of the active Provider.

### Rationale

Provider-independent tooling is the provisional implementation expression of Relay's core verification and portability objective.

### Source

- REM-07-655
- `design-notes/07-commit-and-verification-model.md`, Section 88

### Related Invariants

- CI-08
- CI-09
- CI-10
- CI-11
- AI-10

---

# 4. Provisional v0.1 Decision Register

| Source | Provisional decision | Catalogue treatment |
|---|---|---|
| `REM-07-638` | Commits form a signed hash-linked history. | Unnumbered non-modal provisional assumption. |
| `REM-07-639` | Every non-Genesis Commit references one previous canonical Commit. | Unnumbered non-modal provisional assumption. |
| `REM-07-640` | One canonical Repository Head exists at a time. | Unnumbered non-modal provisional assumption. |
| `REM-07-641` | Operations in an accepted Commit are applied atomically. | Unnumbered non-modal provisional assumption. |
| `REM-07-642` | Record content and Blobs use cryptographic hashes. | Unnumbered non-modal provisional assumption. |
| `REM-07-643` | Each Commit contains or references a resulting Repository State Root. | Unnumbered non-modal provisional assumption. |
| `REM-07-644` | Repository authority is distinct from Application submission authority. | Unnumbered non-modal provisional assumption. |
| `REM-07-645` | Ordinary Repository signing MAY use a delegated Repository key. | `REL-COM-335`; provisional `MAY`. |
| `REM-07-646` | High-authority Commits require stronger Identity authority than ordinary Commits. | Unnumbered non-modal provisional assumption. |
| `REM-07-647` | Historical key-validity evidence is retained for verification. | Unnumbered non-modal provisional assumption. |
| `REM-07-648` | Stale-Head submissions are rejected. | Unnumbered non-modal provisional assumption. |
| `REM-07-649` | Forks are detected and require explicit resolution. | Unnumbered non-modal provisional assumption. |
| `REM-07-650` | Repository exports are independently verifiable. | Unnumbered non-modal provisional assumption. |
| `REM-07-651` | Full Repository history MAY later be checkpointed or archived. | `REL-COM-336`; provisional `MAY`. |
| `REM-07-652` | Deleted content MAY be removed while hashes and tombstones remain. | `REL-COM-337`; provisional `MAY`. |
| `REM-07-653` | External witnesses and Transparency Logs remain optional. | Unnumbered non-modal provisional assumption. |
| `REM-07-654` | Relay v0.1 does not require a public blockchain or global consensus. | Unnumbered non-modal provisional assumption. |
| `REM-07-655` | Verification tooling MUST work independently of the active Provider. | `REL-COM-338`; provisional `MUST`. |

---

# 5. Editorial QA

- Covered source: Section 88; `REM-07-638`–`655`.
- Previous endpoint: `REL-COM-334`; current range: `REL-COM-335`–`338`.
- All eighteen REM entries are represented exactly once in the decision register.
- The four explicit modal decisions generate requirements with their source `MAY` or `MUST` strength.
- The fourteen non-modal decisions remain unnumbered provisional assumptions.
- Every entry remains visibly provisional to v0.1.
- No provisional decision is marked final or canonical.
- No blockchain, global consensus, Witness or Transparency Log requirement is invented.

---

# Editorial Review Notes

Part 65 preserves the complete v0.1 decision register while applying the established boundary between explicit modal requirements and unnumbered non-modal provisional assumptions.