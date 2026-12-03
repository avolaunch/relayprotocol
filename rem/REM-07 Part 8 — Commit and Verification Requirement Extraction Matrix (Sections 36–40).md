# REM-07 Part 8 — Commit and Verification Requirement Extraction Matrix (Sections 36–40)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 36–40 of `design-notes/07-commit-and-verification-model.md`.

The authoritative design source remains the sole normative source. This part continues the verified REM-07 sequence from `REM-07-288`.

---

## Extraction scope

This part covers Sections 36–40: system-generated Commits, deterministic state calculation, verification modes, Full verification and Checkpoints.

Requirement identifiers continue at `REM-07-289`.

---

# 36. System-generated commits

## REM-07-289 — Provider-generated Commit permission

**Source**  
Section 36: “A provider may need to generate commits...”

**Requirement**  
A Provider MAY generate a Commit when acting under valid delegated authority.

**Classification**  
Provider operation; system-generated Commit; delegated authority.

---

## REM-07-290 — System-generated action examples are non-normative

**Source**  
Section 36 lists retention expiry, restoration, migration normalisation, Controller-requested conflict resolution and approved-policy deletion as examples.

**Requirement**  
**Non-normative Example:** a Provider-generated Commit may implement retention expiry, restoration, migration normalisation, Controller-requested conflict resolution or approved-policy deletion.

**Classification**  
Non-normative; illustrative system actions; Provider Commit.

---

## REM-07-291 — System-generated Commit requires delegated authority

**Source**  
Section 36: “A system-generated commit still requires valid delegated authority.”

**Requirement**  
A system-generated Commit MUST have valid delegated authority.

**Classification**  
Authority requirement; Provider action; canonical acceptance.

---

## REM-07-292 — Provider identified as submitter

**Source**  
Section 36: “The provider must identify itself as submitter...”

**Requirement**  
A Provider-generated Commit MUST identify the Provider as submitter.

**Classification**  
Attribution; Provider accountability; Commit metadata.

---

## REM-07-293 — Provider states authority used

**Source**  
Section 36: the Provider must “state the authority used.”

**Requirement**  
A Provider-generated Commit MUST state the authority used.

**Classification**  
Authority traceability; delegated action; auditability.

---

# 37. Deterministic state calculation

## REM-07-294 — Deterministic canonical state derivation

**Source**  
Section 37: given the same Genesis Commit, ordered valid Commits, Schemas and deterministic rules, two compliant implementations should derive the same canonical Repository state.

**Requirement**  
Given the same Genesis Commit, same ordered valid Commits, same Schemas and same deterministic rules, two compliant implementations SHOULD derive the same canonical Relay Repository state.

**Classification**  
Deterministic state calculation; interoperability; canonical state.

---

## REM-07-295 — Non-determinism cannot affect protocol state

**Source**  
Section 37: “Where schema behaviour is non-deterministic or application-specific, it must not affect protocol-level repository state calculation.”

**Requirement**  
Non-deterministic or Application-specific Schema behaviour MUST NOT affect protocol-level Repository state calculation.

**Classification**  
Determinism boundary; Application independence; Schema behaviour.

---

# 38. Verification modes

## REM-07-296 — Full verification mode support

**Source**  
Section 38.1 defines Full verification as one Relay verification mode.

**Requirement**  
Relay SHOULD support a Full verification mode.

**Classification**  
Recommended verification mode; complete history; strongest assurance.

---

## REM-07-297 — Full history verification

**Source**  
Section 38.1: in Full verification, “The verifier checks” complete commit history.

**Requirement**  
Full verification MUST check the complete Commit history.

**Classification**  
Full-verification control; history completeness; independent assurance.

---

## REM-07-298 — Every-signature verification

**Source**  
Section 38.1: in Full verification, “The verifier checks” every signature.

**Requirement**  
Full verification MUST check every Commit Signature.

**Classification**  
Full-verification control; signature validity; independent assurance.

---

## REM-07-299 — Every-Operation verification

**Source**  
Section 38.1: in Full verification, “The verifier checks” every operation.

**Requirement**  
Full verification MUST check every Operation.

**Classification**  
Full-verification control; operation validity; independent assurance.

---

## REM-07-300 — Every-State-Root verification

**Source**  
Section 38.1: in Full verification, “The verifier checks” every resulting state root.

**Requirement**  
Full verification MUST check every resulting Repository State Root.

**Classification**  
Full-verification control; state integrity; independent assurance.

---

## REM-07-301 — All-Record-and-Blob verification

**Source**  
Section 38.1: in Full verification, “The verifier checks” all records and blobs.

**Requirement**  
Full verification MUST check all Relay Records and Blobs.

**Classification**  
Full-verification control; content completeness; independent assurance.

---

## REM-07-302 — Snapshot verification mode support

**Source**  
Section 38.2 defines Snapshot verification as one Relay verification mode.

**Requirement**  
Relay SHOULD support a Snapshot verification mode.

**Classification**  
Recommended verification mode; Checkpoint; incremental history.

---

## REM-07-303 — Trusted-Checkpoint validation

**Source**  
Section 38.2: Snapshot verification validates a trusted checkpoint.

**Requirement**  
Snapshot verification MUST validate the selected trusted Checkpoint.

**Classification**  
Snapshot-verification control; trust anchor; current assurance.

---

## REM-07-304 — Post-Checkpoint Commit validation

**Source**  
Section 38.2: Snapshot verification validates all commits after that checkpoint.

**Requirement**  
Snapshot verification MUST validate all Commits after the selected Checkpoint.

**Classification**  
Snapshot-verification control; incremental history; current assurance.

---

## REM-07-305 — Snapshot current-state validation

**Source**  
Section 38.2: Snapshot verification validates current state.

**Requirement**  
Snapshot verification MUST validate the current Repository state.

**Classification**  
Snapshot-verification control; state integrity; current assurance.

---

## REM-07-306 — Record verification mode support

**Source**  
Section 38.3 defines Record verification as one Relay verification mode.

**Requirement**  
Relay SHOULD support a Record verification mode.

**Classification**  
Recommended verification mode; selective Record proof; inclusion.

---

## REM-07-307 — Record verification uses Inclusion Proof

**Source**  
Section 38.3: “The verifier checks one record against a Repository Head using an inclusion proof.”

**Requirement**  
Record verification MUST check the selected Relay Record against a Repository Head using an Inclusion Proof.

**Classification**  
Record-verification control; Repository Head; Inclusion Proof.

---

## REM-07-308 — Export verification mode support

**Source**  
Section 38.4 defines Export verification as one Relay verification mode.

**Requirement**  
Relay SHOULD support an Export verification mode.

**Classification**  
Recommended verification mode; export integrity; portability.

---

## REM-07-309 — Export matches manifest and Head

**Source**  
Section 38.4: “The verifier confirms that an export matches its manifest and Repository Head.”

**Requirement**  
Export verification MUST confirm that the Repository export matches its manifest and declared Repository Head.

**Classification**  
Export-verification control; manifest; Repository Head.

---

## REM-07-310 — Migration verification mode support

**Source**  
Section 38.5 defines Migration verification as one Relay verification mode.

**Requirement**  
Relay SHOULD support a Migration verification mode.

**Classification**  
Recommended verification mode; migration integrity; Provider replacement.

---

## REM-07-311 — Imported state matches source state

**Source**  
Section 38.5: “The destination confirms that the imported state matches the source state.”

**Requirement**  
Migration verification MUST confirm that the imported Repository state matches the source state.

**Classification**  
Migration-verification control; state comparison; destination verification.

---

## REM-07-312 — Use-case-specific verification levels

**Source**  
Section 38: “Different use cases may require different levels.”

**Requirement**  
A Relay use case MAY require a verification level appropriate to its assurance needs.

**Classification**  
Verification policy; proportional assurance; use-case variation.

---

# 39. Full verification

## REM-07-313 — Full verification strongest assurance

**Source**  
Section 39: “Full verification provides the strongest independent assurance...”

**Requirement**  
Full verification SHOULD be treated as the strongest independent Relay Repository verification mode.

**Classification**  
Assurance level; full verification; independent evidence.

---

## REM-07-314 — Full-verification inputs are non-normative

**Source**  
Section 39 lists Identity Document history, Commit history, Schemas, Record versions, Blob hashes and revocation records as material Full verification may require.

**Requirement**  
**Non-normative Example:** Full verification may require Identity Document and Commit history, Schemas, Record versions, Blob hashes and revocation records.

**Classification**  
Non-normative; illustrative verification inputs; completeness.

**Notes**  
The source also notes that Full verification may be expensive for large Repositories.

---

## REM-07-315 — Reference implementation full-verification interface

**Source**  
Section 39: “The reference implementation should provide a command or service capable of full verification.”

**Requirement**  
The Relay reference implementation SHOULD provide a command or service capable of Full verification.

**Classification**  
Reference implementation; verification interface; conformance support.

---

# 40. Checkpoint

## REM-07-316 — Checkpoint definition

**Source**  
Section 40: “A Checkpoint is a signed assertion about repository state at a particular Commit Identifier.”

**Requirement**  
A Checkpoint MUST be a signed assertion about Relay Repository state at a specified Commit Identifier.

**Classification**  
Core object definition; signed state assertion; verification anchor.

---

## REM-07-317 — Checkpoint JSON is non-normative

**Source**  
Section 40 provides an example JSON Checkpoint with Repository, Commit, State Root, time, signer and signature.

**Requirement**  
**Non-normative Example:** a Checkpoint may contain Repository, Commit, State Root, creation-time, signer and signature data.

**Classification**  
Non-normative; illustrative JSON; Checkpoint representation.

---

## REM-07-318 — Verifier may trust Checkpoint

**Source**  
Section 40: “A verifier may trust a checkpoint and validate only later commits.”

**Requirement**  
A verifier MAY select a trusted Checkpoint and validate only Commits after that Checkpoint.

**Classification**  
Verification optimisation; trust decision; incremental validation.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 36–40; Section 41 and later Checkpoint-purpose requirements are excluded.
- System-action, Full-verification-input and Checkpoint JSON examples remain illustrative.

## Numbering verification

- Previous endpoint: `REM-07-288`.
- Current range: `REM-07-289` through `REM-07-318`.
- Thirty identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- Each verification mode and its required checks remain independently traceable.
- Delegated-authority, deterministic-input and trusted-Checkpoint qualifications remain explicit.

## Normative-language verification

- Provider generation remains optional but delegated authority and attribution remain mandatory.
- Cross-implementation deterministic state remains `SHOULD`.
- Non-deterministic Application behaviour cannot alter protocol state.
- Verification-mode support remains `SHOULD`; controls inside a selected mode remain mandatory.
- Checkpoint trust remains a verifier decision expressed as `MAY`.

## Non-normative verification

- Provider actions, Full-verification inputs and JSON fields remain non-normative.
- No Checkpoint trust source or representation is selected.

## Editorial verification

- Full, Snapshot, Record, Export and Migration verification remain distinct.
- A Provider-generated Commit remains attributable and authorised.
- Checkpoints optimise verification without silently replacing the verifier's trust decision.
