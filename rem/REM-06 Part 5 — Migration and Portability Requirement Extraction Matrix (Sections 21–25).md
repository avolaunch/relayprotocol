# REM-06 Part 5 — Migration and Portability Requirement Extraction Matrix (Sections 21–25)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 21–25 of `design-notes/06-migration-and-portability-model.md`.

The source model is the sole normative source for the requirements below. Explanatory wording has been added only to make each requirement independently readable, testable and traceable. Alternative transfer methods, conditional early activation and example identifiers retain their original status.

---

## Extraction scope

This part covers:

21. Incremental transfer
22. Blob migration
23. Deferred blob transfer
24. Blob reference continuity
25. Repository verification

Requirement identifiers continue from Part 4, beginning with `REM-06-154`.

---

# 21. Incremental transfer

## REM-06-154 — Incremental migration for large repositories

**Source**  
Section 21: “Large repositories should support incremental migration.”

**Requirement**  
Large repositories SHOULD support incremental migration.

**Classification**  
Recommended capability; scalability; incremental transfer.

---

## REM-06-155 — Incremental receipt of repository metadata

**Source**  
Section 21: “The destination may receive: repository metadata”.

**Requirement**  
During incremental migration, the Destination Provider MAY receive repository metadata as a distinct transfer stage.

**Classification**  
Qualified transfer stage; repository metadata; incremental migration.

---

## REM-06-156 — Incremental receipt of commit history

**Source**  
Section 21: “The destination may receive: commit history”.

**Requirement**  
During incremental migration, the Destination Provider MAY receive commit history as a distinct transfer stage.

**Classification**  
Qualified transfer stage; commit history; incremental migration.

---

## REM-06-157 — Incremental receipt of current records

**Source**  
Section 21: “The destination may receive: current records”.

**Requirement**  
During incremental migration, the Destination Provider MAY receive current records as a distinct transfer stage.

**Classification**  
Qualified transfer stage; records; incremental migration.

---

## REM-06-158 — Incremental receipt of smaller blobs

**Source**  
Section 21: “The destination may receive: smaller blobs”.

**Requirement**  
During incremental migration, the Destination Provider MAY receive smaller blobs before larger blobs.

**Classification**  
Qualified transfer stage; blobs; transfer ordering.

---

## REM-06-159 — Incremental receipt of large blobs

**Source**  
Section 21: “The destination may receive: large blobs”.

**Requirement**  
During incremental migration, the Destination Provider MAY receive large blobs as a distinct transfer stage.

**Classification**  
Qualified transfer stage; large blobs; incremental migration.

---

## REM-06-160 — Incremental receipt of later commits

**Source**  
Section 21: “The destination may receive: later commits”.

**Requirement**  
During incremental migration, the Destination Provider MAY receive commits created after earlier transfer stages as a later transfer stage.

**Classification**  
Qualified transfer stage; commit delta; incremental migration.

---

## REM-06-161 — Incremental receipt of final cutover delta

**Source**  
Section 21: “The destination may receive: final cutover delta.”

**Requirement**  
During incremental migration, the Destination Provider MAY receive a final cutover delta as the final transfer stage.

**Classification**  
Qualified transfer stage; cutover delta; final synchronisation.

---

## REM-06-162 — Incremental-transfer integrity

**Source**  
Section 21: “Incremental transfer must preserve integrity and ordering.”

**Requirement**  
Incremental transfer MUST preserve the integrity of transferred migration content.

**Classification**  
Transfer invariant; integrity; incremental migration.

---

## REM-06-163 — Incremental-transfer ordering

**Source**  
Section 21: “Incremental transfer must preserve integrity and ordering.”

**Requirement**  
Incremental transfer MUST preserve required ordering across transfer stages and commits.

**Classification**  
Transfer invariant; ordering; incremental migration.

---

## REM-06-164 — Incomplete data must not be served as completed migration

**Source**  
Section 21: “The destination must not serve incomplete data as though migration were finished.”

**Requirement**  
The Destination Provider MUST NOT serve incomplete migration data as though migration were finished.

**Classification**  
Truthful service state; completeness; destination responsibility.

---

# 22. Blob migration

## REM-06-165 — Permitted blob-transfer methods

**Source**  
Section 22: “Blobs may be migrated through” direct provider transfer, controller download and upload, signed URLs, shared content-addressed storage, deferred background transfer or verified remote references.

**Requirement**  
Blobs MAY be migrated through direct provider-to-provider transfer, Controller download and upload, temporary signed transfer URLs, shared content-addressed storage, deferred background transfer, verified remote references or another protocol-compatible method preserving equivalent integrity.

**Classification**  
Qualified transfer alternatives; blobs; implementation flexibility.

**Notes**  
The listed mechanisms are alternatives rather than cumulative requirements. Any extension remains subject to blob verification and continuity requirements.

---

## REM-06-166 — Transferred blobs require content-hash verification

**Source**  
Section 22: “Every transferred blob must be checked against its content hash.”

**Requirement**  
Every transferred blob MUST be checked against its content hash.

**Classification**  
Blob integrity; content addressing; verification.

---

## REM-06-167 — Matching filename is insufficient verification

**Source**  
Section 22: “A matching filename or file size is not sufficient.”

**Requirement**  
A matching filename MUST NOT be treated as sufficient verification of a transferred blob.

**Classification**  
Verification boundary; filename limitation; blob integrity.

---

## REM-06-168 — Matching file size is insufficient verification

**Source**  
Section 22: “A matching filename or file size is not sufficient.”

**Requirement**  
A matching file size MUST NOT be treated as sufficient verification of a transferred blob.

**Classification**  
Verification boundary; file-size limitation; blob integrity.

---

# 23. Deferred blob transfer

## REM-06-169 — Conditional activation before all non-essential blobs are local

**Source**  
Section 23: “For very large repositories, a destination may activate before every non-essential blob is locally copied, provided” specified safeguards hold.

**Requirement**  
For a very large repository, the Destination Provider MAY activate before every non-essential blob is locally copied only when all safeguards in `REM-06-170` through `REM-06-175` are satisfied.

**Classification**  
Conditional permission; deferred blob transfer; activation.

---

## REM-06-170 — Records remain valid during deferred transfer

**Source**  
Section 23 condition: “repository records remain valid”.

**Requirement**  
If activation precedes local copying of non-essential blobs, repository records MUST remain valid.

**Classification**  
Deferred-transfer condition; record validity; integrity.

---

## REM-06-171 — Unavailable blobs are clearly identified

**Source**  
Section 23 condition: “unavailable blobs are clearly identified”.

**Requirement**  
If activation precedes local copying of non-essential blobs, every unavailable blob MUST be clearly identified.

**Classification**  
Deferred-transfer condition; availability disclosure; transparency.

---

## REM-06-172 — Temporary source service for deferred blobs

**Source**  
Section 23 condition: “the source continues serving them temporarily”.

**Requirement**  
If activation precedes local copying of non-essential blobs, the Source Provider MUST continue serving the unavailable blobs temporarily.

**Classification**  
Deferred-transfer condition; source continuity; temporary availability.

---

## REM-06-173 — Verified transfer plan for each deferred blob

**Source**  
Section 23 condition: “each blob has a verified transfer plan”.

**Requirement**  
If activation precedes local copying of non-essential blobs, each deferred blob MUST have a verified transfer plan.

**Classification**  
Deferred-transfer condition; transfer planning; verification.

---

## REM-06-174 — User informed of deferred transfer

**Source**  
Section 23 condition: “the user is informed”.

**Requirement**  
If activation precedes local copying of non-essential blobs, the user MUST be informed of the deferred transfer state.

**Classification**  
Deferred-transfer condition; user disclosure; transparency.

---

## REM-06-175 — Deferred migration cannot remain silently incomplete indefinitely

**Source**  
Section 23 condition: “the migration cannot silently remain incomplete indefinitely.”

**Requirement**  
A migration using deferred blob transfer MUST NOT silently remain incomplete indefinitely.

**Classification**  
Deferred-transfer condition; completion; anti-stagnation.

---

## REM-06-176 — Protocol definition of pre-activation assets

**Source**  
Section 23: “The protocol should define which assets are required before activation.”

**Requirement**  
The protocol SHOULD define which assets must be available before activation.

**Classification**  
Recommended protocol rule; activation threshold; asset availability.

---

# 24. Blob reference continuity

## REM-06-177 — Permanent blob identity is storage-URL independent

**Source**  
Section 24: “A blob’s permanent identity must not depend on its current storage URL.”

**Requirement**  
A blob’s permanent identity MUST NOT depend on its current storage URL.

**Classification**  
Blob identity; reference continuity; storage independence.

---

## REM-06-178 — Content-addressed blob identifier is non-normative example

**Source**  
Section 24 illustrates a blob identifier as `blob:sha256:84b3...`.

**Requirement**  
**Non-normative Example:** a blob may use a content-addressed identifier resembling `blob:sha256:84b3...`.

**Classification**  
Non-normative; illustrative identifier; content addressing.

**Notes**  
The example does not establish the final blob-identifier grammar.

---

## REM-06-179 — Destination may change blob-serving URL without changing references

**Source**  
Section 24: “the destination may serve it from a new URL without changing records that reference it.”

**Requirement**  
The Destination Provider MAY serve a permanently identified blob from a new URL without changing records that reference that blob.

**Classification**  
Storage relocation; reference continuity; destination flexibility.

---

## REM-06-180 — Temporary source URLs should not become canonical identifiers

**Source**  
Section 24: “Temporary source URLs should not become permanent canonical identifiers.”

**Requirement**  
Temporary Source Provider URLs SHOULD NOT become permanent canonical blob identifiers.

**Classification**  
Recommended identifier rule; source independence; canonical references.

---

# 25. Repository verification

## REM-06-181 — Verify Relay Identifier consistency

**Source**  
Section 25: “The destination must verify: Relay Identifier consistency”.

**Requirement**  
The Destination Provider MUST verify Relay Identifier consistency.

**Classification**  
Repository verification; identity continuity; destination responsibility.

---

## REM-06-182 — Verify Repository Identifier consistency

**Source**  
Section 25: “The destination must verify: Repository Identifier consistency”.

**Requirement**  
The Destination Provider MUST verify Repository Identifier consistency.

**Classification**  
Repository verification; repository continuity; destination responsibility.

---

## REM-06-183 — Verify Identity Document chain

**Source**  
Section 25: “The destination must verify: Identity Document chain”.

**Requirement**  
The Destination Provider MUST verify the Identity Document chain.

**Classification**  
Repository verification; identity history; cryptographic continuity.

---

## REM-06-184 — Verify commit signatures

**Source**  
Section 25: “The destination must verify: commit signatures”.

**Requirement**  
The Destination Provider MUST verify commit signatures.

**Classification**  
Repository verification; commits; signature validation.

---

## REM-06-185 — Verify commit ordering

**Source**  
Section 25: “The destination must verify: commit ordering”.

**Requirement**  
The Destination Provider MUST verify commit ordering.

**Classification**  
Repository verification; commit history; ordering.

---

## REM-06-186 — Verify Repository Head

**Source**  
Section 25: “The destination must verify: Repository Head”.

**Requirement**  
The Destination Provider MUST verify the Repository Head.

**Classification**  
Repository verification; canonical state; integrity.

---

## REM-06-187 — Verify record hashes

**Source**  
Section 25: “The destination must verify: record hashes”.

**Requirement**  
The Destination Provider MUST verify record hashes.

**Classification**  
Repository verification; records; integrity.

---

## REM-06-188 — Verify record schemas

**Source**  
Section 25: “The destination must verify: record schemas”.

**Requirement**  
The Destination Provider MUST verify record schemas.

**Classification**  
Repository verification; schemas; interoperability.

---

## REM-06-189 — Verify tombstones

**Source**  
Section 25: “The destination must verify: tombstones”.

**Requirement**  
The Destination Provider MUST verify tombstones.

**Classification**  
Repository verification; deletion history; canonical state.

---

## REM-06-190 — Verify blob hashes

**Source**  
Section 25: “The destination must verify: blob hashes”.

**Requirement**  
The Destination Provider MUST verify blob hashes.

**Classification**  
Repository verification; blobs; integrity.

---

## REM-06-191 — Verify export integrity root

**Source**  
Section 25: “The destination must verify: export integrity root”.

**Requirement**  
The Destination Provider MUST verify the export integrity root.

**Classification**  
Repository verification; export integrity; cryptographic assurance.

---

## REM-06-192 — Verify migration authority

**Source**  
Section 25: “The destination must verify: migration authority.”

**Requirement**  
The Destination Provider MUST verify migration authority.

**Classification**  
Repository verification; authority; forced-migration protection.

---

## REM-06-193 — Unverifiable repository must not activate

**Source**  
Section 25: “A destination must not activate a repository it cannot verify.”

**Requirement**  
The Destination Provider MUST NOT activate a repository it cannot verify.

**Classification**  
Activation gate; verification failure; migration safety.

---

# Editorial QA record

## Scope verification

- Source content was limited to Sections 21–25 of `design-notes/06-migration-and-portability-model.md`.
- Section 26 and later verification-report and cutover requirements were excluded as independent requirements.
- Blob-transfer mechanisms remain qualified alternatives, and the sample blob identifier remains non-normative.

## Numbering verification

- Previous final requirement: `REM-06-153`.
- First requirement in this part: `REM-06-154`.
- Final requirement in this part: `REM-06-193`.
- Requirement identifiers are continuous, unique and ordered according to the source sections.

## Traceability verification

- Every requirement contains **Source**, **Requirement** and **Classification**.
- Incremental stages, early-activation safeguards and repository-verification checks were extracted separately because each is independently testable.
- Notes preserve alternative-method, conditional-activation and identifier-example boundaries.

## Normative-language verification

- Large-repository incremental support and protocol asset definitions remain `SHOULD` requirements.
- Alternative transfer stages and methods remain `MAY` permissions.
- Deferred activation remains conditional on every source safeguard.
- Hash checks and repository-verification controls remain mandatory.
- The blob identifier example remains explicitly non-normative.

## Editorial verification

- Incremental migration preserves integrity and ordering without representing incomplete data as completed migration.
- Blob verification remains content-hash based rather than filename- or size-based.
- Deferred blobs remain visible, planned, temporarily available and bounded toward completion.
- Permanent blob identity remains independent of storage location.
- Repository activation remains prohibited until all required verification succeeds.
