# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 8 — Incremental Transfer and Deferred Blob Migration

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines incremental migration for large repositories, permitted blob-transfer mechanisms, content-hash verification and the safeguards required when activation precedes local copying of non-essential blobs.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Sections 21–23 and verified REM-06 requirements `REM-06-154` through `REM-06-176`.

Sections 24–25 blob identity and destination verification are deferred to Part 9.

---

# 3. Requirements

---

## REL-MIG-134

### Title

Incremental Migration For Large Repositories

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Large repositories **SHOULD** support incremental migration.

### Rationale

Incremental transfer makes large migrations practical without weakening final integrity or ordering requirements.

### Source

- REM-06-154
- `design-notes/06-migration-and-portability-model.md`, Section 21

### Related Invariants

- CI-08
- CI-10
- AI-02
- AI-04

---

## REL-MIG-135

### Title

Incremental Receipt Of Repository Metadata

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

During incremental migration, the Destination Provider **MAY** receive repository metadata as a distinct transfer stage.

### Rationale

Permitting incremental receipt of repository metadata as a distinct stage supports resumable, ordered migration of large repositories.

### Source

- REM-06-155
- `design-notes/06-migration-and-portability-model.md`, Section 21

### Related Invariants

- CI-08
- CI-10
- AI-02
- AI-04

---

## REL-MIG-136

### Title

Incremental Receipt Of Commit History

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

During incremental migration, the Destination Provider **MAY** receive commit history as a distinct transfer stage.

### Rationale

Permitting incremental receipt of commit history as a distinct stage supports resumable, ordered migration of large repositories.

### Source

- REM-06-156
- `design-notes/06-migration-and-portability-model.md`, Section 21

### Related Invariants

- CI-08
- CI-10
- AI-02
- AI-04

---

## REL-MIG-137

### Title

Incremental Receipt Of Current Records

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

During incremental migration, the Destination Provider **MAY** receive current records as a distinct transfer stage.

### Rationale

Permitting incremental receipt of current records as a distinct stage supports resumable, ordered migration of large repositories.

### Source

- REM-06-157
- `design-notes/06-migration-and-portability-model.md`, Section 21

### Related Invariants

- CI-08
- CI-10
- AI-02
- AI-04

---

## REL-MIG-138

### Title

Incremental Receipt Of Smaller Blobs

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

During incremental migration, the Destination Provider **MAY** receive smaller blobs before larger blobs.

### Rationale

Permitting incremental receipt of smaller blobs as a distinct stage supports resumable, ordered migration of large repositories.

### Source

- REM-06-158
- `design-notes/06-migration-and-portability-model.md`, Section 21

### Related Invariants

- CI-08
- CI-10
- AI-02
- AI-04

---

## REL-MIG-139

### Title

Incremental Receipt Of Large Blobs

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

During incremental migration, the Destination Provider **MAY** receive large blobs as a distinct transfer stage.

### Rationale

Permitting incremental receipt of large blobs as a distinct stage supports resumable, ordered migration of large repositories.

### Source

- REM-06-159
- `design-notes/06-migration-and-portability-model.md`, Section 21

### Related Invariants

- CI-08
- CI-10
- AI-02
- AI-04

---

## REL-MIG-140

### Title

Incremental Receipt Of Later Commits

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

During incremental migration, the Destination Provider **MAY** receive commits created after earlier transfer stages as a later transfer stage.

### Rationale

Permitting incremental receipt of later commits as a distinct stage supports resumable, ordered migration of large repositories.

### Source

- REM-06-160
- `design-notes/06-migration-and-portability-model.md`, Section 21

### Related Invariants

- CI-08
- CI-10
- AI-02
- AI-04

---

## REL-MIG-141

### Title

Incremental Receipt Of Final Cutover Delta

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

During incremental migration, the Destination Provider **MAY** receive a final cutover delta as the final transfer stage.

### Rationale

Permitting incremental receipt of final cutover delta as a distinct stage supports resumable, ordered migration of large repositories.

### Source

- REM-06-161
- `design-notes/06-migration-and-portability-model.md`, Section 21

### Related Invariants

- CI-08
- CI-10
- AI-02
- AI-04

---

## REL-MIG-142

### Title

Incremental-transfer Integrity

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Incremental transfer **MUST** preserve the integrity of transferred migration content.

### Rationale

Integrity across stages prevents incremental transfer from producing a corrupted aggregate migration state.

### Source

- REM-06-162
- `design-notes/06-migration-and-portability-model.md`, Section 21

### Related Invariants

- CI-08
- CI-10
- AI-02
- AI-04

---

## REL-MIG-143

### Title

Incremental-transfer Ordering

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Incremental transfer **MUST** preserve required ordering across transfer stages and commits.

### Rationale

Required ordering preserves commit history and deterministic reconstruction across independently transferred stages.

### Source

- REM-06-163
- `design-notes/06-migration-and-portability-model.md`, Section 21

### Related Invariants

- CI-08
- CI-10
- AI-02
- AI-04

---

## REL-MIG-144

### Title

Incomplete Data Must Not Be Served As Completed Migration

**Level:** Compliance

**Normative Keyword:** **MUST NOT**

### Statement

The Destination Provider **MUST NOT** serve incomplete migration data as though migration were finished.

### Rationale

Incomplete staged data cannot be represented as a completed migration because doing so would misstate availability and authority.

### Source

- REM-06-164
- `design-notes/06-migration-and-portability-model.md`, Section 21

### Related Invariants

- CI-08
- AI-04
- AI-10

---

## REL-MIG-145

### Title

Permitted Blob-transfer Methods

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Blobs **MAY** be migrated through direct provider-to-provider transfer, Controller download and upload, temporary signed transfer URLs, shared content-addressed storage, deferred background transfer, verified remote references or another protocol-compatible method preserving equivalent integrity.

### Rationale

Multiple interoperable transfer mechanisms allow deployment flexibility while retaining equivalent integrity.

### Source

- REM-06-165
- `design-notes/06-migration-and-portability-model.md`, Section 22

### Related Invariants

- CI-08
- CI-10
- AI-02
- AI-04

---

## REL-MIG-146

### Title

Transferred Blobs Require Content-hash Verification

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

Every transferred blob **MUST** be checked against its content hash.

### Rationale

Content-hash verification establishes blob identity independently of filenames, URLs or transport.

### Source

- REM-06-166
- `design-notes/06-migration-and-portability-model.md`, Section 22

### Related Invariants

- CI-08
- CI-10
- AI-04

---

## REL-MIG-147

### Title

Matching Filename Is Insufficient Verification

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A matching filename **MUST NOT** be treated as sufficient verification of a transferred blob.

### Rationale

A filename is mutable metadata and cannot prove content identity.

### Source

- REM-06-167
- `design-notes/06-migration-and-portability-model.md`, Section 22

### Related Invariants

- CI-08
- CI-10
- AI-04

---

## REL-MIG-148

### Title

Matching File Size Is Insufficient Verification

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement

A matching file size **MUST NOT** be treated as sufficient verification of a transferred blob.

### Rationale

File size alone cannot detect substitution or same-length corruption.

### Source

- REM-06-168
- `design-notes/06-migration-and-portability-model.md`, Section 22

### Related Invariants

- CI-08
- CI-10
- AI-04

---

## REL-MIG-149

### Title

Conditional Activation Before All Non-essential Blobs Are Local

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

For a very large repository, the Destination Provider **MAY** activate before every non-essential blob is locally copied only when all safeguards in `REL-MIG-150` through `REL-MIG-155` are satisfied.

### Rationale

Early activation can reduce delay for very large repositories only when every deferred-content safeguard remains enforceable.

### Source

- REM-06-169
- `design-notes/06-migration-and-portability-model.md`, Section 23

### Related Invariants

- CI-03
- CI-08
- AI-04

---

## REL-MIG-150

### Title

Records Remain Valid During Deferred Transfer

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

If activation precedes local copying of non-essential blobs, repository records **MUST** remain valid.

### Rationale

Valid repository records preserve reference and structural continuity while non-essential blob copying continues.

### Source

- REM-06-170
- `design-notes/06-migration-and-portability-model.md`, Section 23

### Related Invariants

- CI-03
- CI-08
- AI-04

---

## REL-MIG-151

### Title

Unavailable Blobs Are Clearly Identified

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

If activation precedes local copying of non-essential blobs, every unavailable blob **MUST** be clearly identified.

### Rationale

Clear identification prevents unavailable content from being mistaken for available migrated content.

### Source

- REM-06-171
- `design-notes/06-migration-and-portability-model.md`, Section 23

### Related Invariants

- CI-03
- CI-08
- AI-04

---

## REL-MIG-152

### Title

Temporary Source Service For Deferred Blobs

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

If activation precedes local copying of non-essential blobs, the Source Provider **MUST** continue serving the unavailable blobs temporarily.

### Rationale

Temporary Source Provider service preserves access while the authorised background transfer completes.

### Source

- REM-06-172
- `design-notes/06-migration-and-portability-model.md`, Section 23

### Related Invariants

- CI-03
- CI-08
- AI-04

---

## REL-MIG-153

### Title

Verified Transfer Plan For Each Deferred Blob

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

If activation precedes local copying of non-essential blobs, each deferred blob **MUST** have a verified transfer plan.

### Rationale

A verified plan prevents deferred blobs from becoming untracked or permanently stranded.

### Source

- REM-06-173
- `design-notes/06-migration-and-portability-model.md`, Section 23

### Related Invariants

- CI-03
- CI-08
- AI-04

---

## REL-MIG-154

### Title

User Informed Of Deferred Transfer

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

If activation precedes local copying of non-essential blobs, the user **MUST** be informed of the deferred transfer state.

### Rationale

The user must know that activation occurred before all non-essential content became local.

### Source

- REM-06-174
- `design-notes/06-migration-and-portability-model.md`, Section 23

### Related Invariants

- CI-03
- CI-08
- AI-04

---

## REL-MIG-155

### Title

Deferred Migration Cannot Remain Silently Incomplete Indefinitely

**Level:** Compliance

**Normative Keyword:** **MUST NOT**

### Statement

A migration using deferred blob transfer **MUST NOT** silently remain incomplete indefinitely.

### Rationale

A migration cannot use background transfer as a silent permanent incomplete state.

### Source

- REM-06-175
- `design-notes/06-migration-and-portability-model.md`, Section 23

### Related Invariants

- CI-08
- AI-04
- AI-10

---

## REL-MIG-156

### Title

Protocol Definition Of Pre-activation Assets

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The protocol **SHOULD** define which assets must be available before activation.

### Rationale

A protocol-defined activation threshold makes early activation predictable and testable across implementations.

### Source

- REM-06-176
- `design-notes/06-migration-and-portability-model.md`, Section 23

### Related Invariants

- CI-03
- CI-08
- AI-04

---

# 4. Consolidation and Traceability Record

No normative consolidation is performed. Each REM entry maps one-to-one to a catalogue identifier.

The conditional permission in `REL-MIG-149` is inseparable from the six safeguards in `REL-MIG-150` through `REL-MIG-155`. Implementations cannot claim the early-activation permission while omitting any applicable safeguard.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-154`–`REM-06-176`.
- All 23 requirements are represented.
- Section 24 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-133`.
- Current range: `REL-MIG-134`–`REL-MIG-156`.
- Numbering is continuous and unique.

### Normative-strength verification

- Incremental migration retains `SHOULD`.
- Staged receipt and transfer methods retain `MAY`.
- Integrity, ordering and deferred-transfer safeguards retain `MUST` or `MUST NOT`.
- Early activation remains conditional on every listed safeguard.

### Traceability verification

Every catalogue requirement cites its verified REM-06 entry and authoritative source section.

---

# Editorial Review Notes

Part 8 permits scalable staged transfer without allowing partial data, deferred blobs or transport metadata to masquerade as a complete and verified migration.

This part is ready for founder review and later canonical assembly.

