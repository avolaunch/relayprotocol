# REM-06 Part 6 — Migration and Portability Requirement Extraction Matrix (Sections 26–30)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 26–30 of `design-notes/06-migration-and-portability-model.md`.

The source model is the sole normative source for the requirements below. Explanatory wording has been added only to make each requirement independently readable, testable and traceable. Verification-report examples, controlled-state examples and optional zero-downtime techniques retain their original status.

---

## Extraction scope

This part covers:

26. Verification report
27. Verification failure
28. Final synchronisation
29. Write freeze
30. Zero-downtime migration

Requirement identifiers continue from Part 5, beginning with `REM-06-194`.

---

# 26. Verification report

## REM-06-194 — Signed verification report

**Source**  
Section 26: “The destination should produce a signed verification report.”

**Requirement**  
The Destination Provider SHOULD produce a signed verification report.

**Classification**  
Recommended verification artefact; destination accountability; signature.

---

## REM-06-195 — Verification-report JSON is non-normative

**Source**  
Section 26 introduces a verification-report JSON object with “Example”.

**Requirement**  
**Non-normative Example:** a verification report may identify the migration and repository, verified head, record and blob totals, preserved unknown schemas, errors, status, verification time and destination signature as illustrated in Section 26.

**Classification**  
Non-normative; illustrative structure; verification report.

**Notes**  
The example does not establish final field names, serialisation or a closed report schema.

---

## REM-06-196 — Human-readable verification summary before activation

**Source**  
Section 26: “The controller should be able to inspect a human-readable summary before activation.”

**Requirement**  
The Controller SHOULD be able to inspect a human-readable verification summary before activation.

**Classification**  
Recommended disclosure; controller review; activation readiness.

---

# 27. Verification failure

## REM-06-197 — Missing commits trigger pause or failure

**Source**  
Section 27: “A migration must pause or fail when verification detects: missing commits”.

**Requirement**  
A migration MUST pause or fail when verification detects missing commits.

**Classification**  
Verification failure; commit completeness; migration safety.

---

## REM-06-198 — Invalid signatures trigger pause or failure

**Source**  
Section 27: “A migration must pause or fail when verification detects: invalid signatures”.

**Requirement**  
A migration MUST pause or fail when verification detects invalid signatures.

**Classification**  
Verification failure; signature validity; migration safety.

---

## REM-06-199 — Mismatched Repository Identifiers trigger pause or failure

**Source**  
Section 27: “A migration must pause or fail when verification detects: mismatched repository identifiers”.

**Requirement**  
A migration MUST pause or fail when verification detects mismatched Repository Identifiers.

**Classification**  
Verification failure; repository identity; migration safety.

---

## REM-06-200 — Altered records trigger pause or failure

**Source**  
Section 27: “A migration must pause or fail when verification detects: altered records”.

**Requirement**  
A migration MUST pause or fail when verification detects altered records.

**Classification**  
Verification failure; record integrity; migration safety.

---

## REM-06-201 — Missing tombstones trigger pause or failure

**Source**  
Section 27: “A migration must pause or fail when verification detects: missing tombstones”.

**Requirement**  
A migration MUST pause or fail when verification detects missing tombstones.

**Classification**  
Verification failure; deletion history; migration safety.

---

## REM-06-202 — Blob hash mismatches trigger pause or failure

**Source**  
Section 27: “A migration must pause or fail when verification detects: blob hash mismatches”.

**Requirement**  
A migration MUST pause or fail when verification detects blob hash mismatches.

**Classification**  
Verification failure; blob integrity; migration safety.

---

## REM-06-203 — Falsely complete export triggers pause or failure

**Source**  
Section 27: “A migration must pause or fail when verification detects: incomplete export represented as complete”.

**Requirement**  
A migration MUST pause or fail when verification detects an incomplete export represented as complete.

**Classification**  
Verification failure; completeness claim; migration safety.

---

## REM-06-204 — Unsupported encryption triggers pause or failure

**Source**  
Section 27: “A migration must pause or fail when verification detects: unsupported encryption”.

**Requirement**  
A migration MUST pause or fail when verification detects unsupported encryption that prevents required preservation, verification or operation.

**Classification**  
Verification failure; encryption compatibility; migration safety.

**Notes**  
The qualification identifies the operational reason for failure without converting all unfamiliar encryption into an automatic data-rejection rule.

---

## REM-06-205 — Conflicting repository histories trigger pause or failure

**Source**  
Section 27: “A migration must pause or fail when verification detects: conflicting repository histories.”

**Requirement**  
A migration MUST pause or fail when verification detects conflicting repository histories.

**Classification**  
Verification failure; repository history; conflict detection.

---

## REM-06-206 — Invalid data must not be silently repaired

**Source**  
Section 27: “The destination must not silently repair or omit invalid data without explicit approval and a recorded remediation process.”

**Requirement**  
The Destination Provider MUST NOT silently repair invalid data.

**Classification**  
Remediation control; transparency; destination responsibility.

---

## REM-06-207 — Invalid data must not be silently omitted

**Source**  
Section 27: “The destination must not silently repair or omit invalid data without explicit approval and a recorded remediation process.”

**Requirement**  
The Destination Provider MUST NOT omit invalid data unless the omission has explicit approval and is documented through a recorded remediation process.

**Classification**  
Remediation control; explicit approval; auditability.

**Notes**  
Any approved repair is likewise required to be explicit and recorded; `REM-06-206` prohibits silent repair in all cases.

---

# 28. Final synchronisation

## REM-06-208 — Destination receives all valid post-snapshot commits

**Source**  
Section 28: “Before cutover, the destination must receive all valid commits created after the Migration Snapshot.”

**Requirement**  
Before cutover, the Destination Provider MUST receive every valid commit created after the Migration Snapshot.

**Classification**  
Final synchronisation; commit completeness; cutover precondition.

---

## REM-06-209 — Source enters a controlled state

**Source**  
Section 28: “The source should then enter a controlled state”.

**Requirement**  
After post-snapshot commits have been prepared for final synchronisation, the Source Provider SHOULD enter a controlled state that prevents conflicting canonical writes.

**Classification**  
Recommended cutover control; source state; split-brain prevention.

---

## REM-06-210 — Controlled-state labels are non-normative examples

**Source**  
Section 28 introduces `migration-freeze` and `read-only` with “such as”.

**Requirement**  
**Non-normative Example:** a Source Provider controlled state may be labelled `migration-freeze` or `read-only`.

**Classification**  
Non-normative; illustrative state labels; cutover.

**Notes**  
The labels do not establish the final state vocabulary.

---

## REM-06-211 — Final delta transfer

**Source**  
Section 28: “The final delta is transferred and verified.”

**Requirement**  
The final migration delta MUST be transferred to the Destination Provider.

**Classification**  
Final synchronisation; delta transfer; migration completeness.

---

## REM-06-212 — Final delta verification

**Source**  
Section 28: “The final delta is transferred and verified.”

**Requirement**  
The final migration delta MUST be verified before activation.

**Classification**  
Final synchronisation; delta verification; activation precondition.

---

## REM-06-213 — Final Repository Head agreement

**Source**  
Section 28: “The source and destination must agree on the same final Repository Head before activation.”

**Requirement**  
The Source Provider and Destination Provider MUST agree on the same final Repository Head before activation.

**Classification**  
Cutover invariant; Repository Head; split-brain prevention.

---

# 29. Write freeze

## REM-06-214 — Short write freeze may be required

**Source**  
Section 29: “A short write freeze may be required during final cutover.”

**Requirement**  
A short write freeze MAY be required during final cutover.

**Classification**  
Qualified cutover control; write freeze; availability.

---

## REM-06-215 — Reads may continue during freeze

**Source**  
Section 29: “During the freeze: applications may read”.

**Requirement**  
Applications MAY continue reading during a final-cutover write freeze.

**Classification**  
Qualified freeze behaviour; read availability; cutover.

---

## REM-06-216 — New writes may be queued

**Source**  
Section 29: “During the freeze: new writes may be queued or temporarily rejected”.

**Requirement**  
New writes MAY be queued during a final-cutover write freeze.

**Classification**  
Qualified freeze behaviour; write queue; cutover.

---

## REM-06-217 — New writes may be temporarily rejected

**Source**  
Section 29: “During the freeze: new writes may be queued or temporarily rejected”.

**Requirement**  
New writes MAY be temporarily rejected during a final-cutover write freeze.

**Classification**  
Qualified freeze behaviour; temporary rejection; cutover.

---

## REM-06-218 — Users informed of write freeze

**Source**  
Section 29: “During the freeze: users must be informed”.

**Requirement**  
Users MUST be informed of a final-cutover write freeze.

**Classification**  
User disclosure; availability; cutover transparency.

---

## REM-06-219 — Write-freeze duration minimised

**Source**  
Section 29: “During the freeze: the duration should be minimised.”

**Requirement**  
The duration of a final-cutover write freeze SHOULD be minimised.

**Classification**  
Recommended availability control; duration; user impact.

---

## REM-06-220 — Queued writes cannot be accepted independently by both providers

**Source**  
Section 29: “Queued writes must not be accepted by both providers independently.”

**Requirement**  
A queued write MUST NOT be accepted independently as canonical by both the Source Provider and Destination Provider.

**Classification**  
Split-brain prevention; queued writes; canonical state.

---

# 30. Zero-downtime migration

## REM-06-221 — Optional zero-downtime support

**Source**  
Section 30: “More advanced implementations may support zero-downtime migration.”

**Requirement**  
An advanced implementation MAY support zero-downtime migration.

**Classification**  
Optional capability; zero downtime; advanced implementation.

---

## REM-06-222 — Zero-downtime methods are non-normative examples

**Source**  
Section 30 introduces dual delivery, forwarded writes, shadow replication, write-routing authority and temporary migration coordination as “Possible methods”.

**Requirement**  
**Non-normative Example:** zero-downtime migration may use dual delivery of commits, Source Provider-forwarded writes, destination shadow replication, short-lived write-routing authority or consensus over a temporary migration coordinator.

**Classification**  
Non-normative; illustrative methods; zero-downtime migration.

**Notes**  
The examples are alternatives and do not establish a required zero-downtime architecture.

---

## REM-06-223 — v0.1 should not require zero downtime

**Source**  
Section 30: “Relay v0.1 should not require zero downtime.”

**Requirement**  
**PROVISIONAL v0.1:** Relay v0.1 SHOULD NOT require zero-downtime migration.

**Classification**  
Provisional v0.1 decision; implementation scope; zero downtime.

---

## REM-06-224 — Brief controlled freeze permitted in first reference implementation

**Source**  
Section 30: “A brief controlled write freeze is acceptable for the first reference implementation.”

**Requirement**  
**PROVISIONAL v0.1:** the first reference implementation MAY use a brief, controlled write freeze during migration cutover.

**Classification**  
Provisional v0.1 permission; reference implementation; write freeze.

---

# Editorial QA record

## Scope verification

- Source content was limited to Sections 26–30 of `design-notes/06-migration-and-portability-model.md`.
- Section 31 and later activation requirements were excluded as independent requirements.
- Verification-report JSON, controlled-state labels and zero-downtime mechanisms remain explicitly non-normative examples.

## Numbering verification

- Previous final requirement: `REM-06-193`.
- First requirement in this part: `REM-06-194`.
- Final requirement in this part: `REM-06-224`.
- Requirement identifiers are continuous, unique and ordered according to the source sections.

## Traceability verification

- Every requirement contains **Source**, **Requirement** and **Classification**.
- Verification-failure conditions and freeze behaviours were extracted separately because each is independently testable.
- Notes preserve approval, remediation, compatibility and example boundaries.

## Normative-language verification

- Verification reporting and human-readable review introduced by “should” remain `SHOULD` requirements.
- Every source verification-failure trigger remains mandatory.
- Optional freeze and zero-downtime behaviours remain `MAY` permissions.
- The v0.1 zero-downtime position and first-reference allowance remain explicitly **PROVISIONAL v0.1**.
- Illustrative techniques and state labels remain non-normative.

## Editorial verification

- Verification failures block progress rather than being silently repaired or omitted.
- Final synchronisation requires all valid post-snapshot commits, verified delta transfer and common final head.
- Write freezes preserve read availability where supported and prevent dual canonical acceptance.
- Zero-downtime migration remains optional and does not strengthen the v0.1 baseline.
