# REM-02R-01 — Repository Extraction Matrix Review

## Document status

**Updated source-alignment review**  
**Subsystem:** Repository  
**Authoritative source:** `design-notes/02-repository-model.md`  
**Historical extraction reviewed:** REM-02 Parts 1–10, `RREM-0001`–`RREM-0232`  
**Catalogue cross-check:** `editorial/EA-05-02 - Repository Requirements Catalogue v1.0.md`

This review supersedes the broad “Accept with Minor Editorial Refinements” assessment reproduced in the historical chat archive. That assessment checked section presence and overall form but did not test several entries against the specific source passages.

---

# 1. Review scope and numbering

| Part | Source sections | Historical RREM range | Rows |
|---|---:|---:|---:|
| 1 | 1–5 | `RREM-0001`–`RREM-0030` | 30 |
| 2 | 6–9 | `RREM-0031`–`RREM-0060` | 30 |
| 3 | 10–11 | `RREM-0061`–`RREM-0080` | 20 |
| 4 | 12–15 | `RREM-0081`–`RREM-0102` | 22 |
| 5 | 16–19 | `RREM-0103`–`RREM-0125` | 23 |
| 6 | 20–22 | `RREM-0126`–`RREM-0147` | 22 |
| 7 | 23–24 | `RREM-0148`–`RREM-0170` | 23 |
| 8 | 25–28 | `RREM-0171`–`RREM-0192` | 22 |
| 9 | 29–32 | `RREM-0193`–`RREM-0214` | 22 |
| 10 | 33–37 | `RREM-0215`–`RREM-0232` | 18 |

**Numbering result:** PASS. The archive contains 232 unique, consecutive rows. `RREM-0001`–`RREM-0224` are classified as protocol or compliance entries; `RREM-0225`–`RREM-0232` are editorial entries and are not normative protocol requirements.

**Source-section index result:** PARTIAL. All section numbers appear, but section presence alone does not establish that the section’s content has been faithfully extracted.

---

# 2. Findings

## REM-02R-F01 — Sections 17–19 are misaligned and Section 19 encryption is unextracted

**Affected entries:** `RREM-0116`–`RREM-0125`  
**Affected catalogue entries:** `REL-REP-068`–`REL-REP-072`

**Source basis:** Section 17.1 is “Content addressing”; Section 18 is “Public, restricted and private records”; Section 19 is “Encryption.”

**Finding:** The matrix labels `RREM-0116`–`RREM-0119` as Section 18 content addressing and `RREM-0120`–`RREM-0125` as Section 19 record classification. The content-addressing material belongs under Section 17.1, and the access-classification material belongs under Section 18. The matrix contains no extraction of Section 19’s encryption rules. EA-05-02 consequently has no requirements for the source’s encryption distinctions or its requirement to preserve authorised decryption capability through export and migration.

**Required correction:** Correct the source-section attribution; retain the original identifiers where their meanings can be made faithful; add separately numbered extraction entries after the historical range for the omitted Section 19 content. Preserve the source’s SHOULD/MAY strengths and the qualification that Relay v0.1 need not standardise every encryption mode.

**Severity:** High — source coverage and downstream security/portability requirements are affected.

---

## REM-02R-F02 — Content-addressing recommendation is strengthened to MUST

**Affected entry:** `RREM-0116`

**Source basis:** Section 17 says a blob “should be identified by a content hash” and that its protocol identity “should be derived” from that hash “where practical.”

**Finding:** `RREM-0116` states that content-addressed objects are identified by a content-derived identity with normative intent MUST. This removes “where practical” and strengthens SHOULD to MUST. `RREM-0117`–`RREM-0119` also require checks that must be confirmed against the exact Blob text rather than inferred from the label “content addressing.”

**Required correction:** Restore SHOULD and “where practical” for the source-derived hash identity rule. Reclassify any further content-addressing statements that the source does not state as non-normative explanation or remove them while retaining historical identifiers as traceability records.

**Severity:** Material modal-strength defect.

---

## REM-02R-F03 — Access-classification entries add unsupported categories and portability obligations

**Affected entries:** `RREM-0120`–`RREM-0125`

**Source basis:** Section 18 requires a defined access classification, describes Public/Restricted/Private, says the first reference implementation may focus on public and restricted records, separates public access from ownership and legal usage rights, and explains the limits of later classification changes.

**Finding:** `RREM-0122` and `RREM-0123` require preservation of “unknown record classifications” during migration and export, which Section 18 does not state. `RREM-0125` permits extension of classifications without altering protocol semantics, also unstated there. `RREM-0121` overstates implementation-independence. The matrix also omits the source’s classification-change rule: changing a record’s classification governs future access and cannot ensure removal of copies already obtained.

**Required correction:** Keep access-classification definitions and the ownership distinction; remove or reclassify unsupported portability/extensibility statements; capture the classification-change consequence. Do not turn the source’s v0.1 focus into a permanent protocol restriction.

**Severity:** Material unsupported promotion and omission.

---

## REM-02R-F04 — Derived-record requirements lose source strength and qualifications

**Affected entries:** `RREM-0134`, `RREM-0135`, `RREM-0139`; related catalogue entries `REL-REP-077`–`REL-REP-080`

**Source basis:** Section 21 says the repository “should distinguish” canonical and derived records. It says derived records must identify their source records “where possible,” along with the producing system, derivation time, and canonical-versus-cache status.

**Finding:** `RREM-0134` upgrades SHOULD to MUST. `RREM-0135` and `RREM-0139` omit “where possible” and turn the qualified source-identification statement into an unconditional requirement. The matrix also does not separately account for the producing-system, derivation-time and canonical/cache indicators.

**Required correction:** Preserve SHOULD for the distinction and preserve “where possible” for source-record attribution. Account for the other source fields at the source’s stated strength. Keep the prohibition on silently promoting an external inference without permission distinct from the general status of derived records.

**Severity:** Material normative-strength and qualification defect.

---

## REM-02R-F05 — External-reference metadata retention changes MAY into MUST

**Affected entries:** `RREM-0146`–`RREM-0147`; related catalogue entry `REL-REP-083`

**Source basis:** Section 22 says a repository “may retain” an external URI, content hash, limited quoted context, timestamp and relationship type. Sections 23–24 separately define export and migration behaviour.

**Finding:** The Section 22 rows require export and migration to preserve external-reference metadata with MUST strength, although the Section 22 list is optional. The extraction does not establish whether Sections 23–24 independently require those same metadata items to be preserved.

**Required correction:** Separate optional reference metadata from any mandatory export/migration preservation requirement. Trace the latter only to an explicit source statement in Sections 23–24; otherwise preserve the source’s MAY qualification.

**Severity:** Material modal-strength and attribution defect.

---

## REM-02R-F06 — Repository deletion and operating responsibilities are incompletely extracted

**Affected entries:** `RREM-0193`–`RREM-0214`

**Source basis:** Sections 29–32 define deletion/deactivation/archive/erasure/identity-termination distinctions; a SHOULD for verified export or explicit waiver before managed-provider erasure; provider and application obligation lists; and twenty required v0.1 operations.

**Finding:** Section 29’s verified-export-or-waiver safeguard is absent. Sections 30–31 contain multi-item obligation lists, while the extraction captures only a subset as standalone entries and does not map the remainder to equivalent earlier entries. Section 32’s twenty named operations are reduced to seven broad statements; the matrix provides no operation-by-operation traceability. Some deletion entries (including auditability and independently verifiable deletion events) are not directly stated in Section 29 as written.

**Required correction:** Add the conditional SHOULD safeguard for destructive erasure. For Sections 30–32, either cite the earlier extraction entries that already cover each obligation/operation or add a source-aligned entry; do not leave list items unaccounted for or create duplicate requirements unnecessarily. Remove or qualify deletion obligations not supported by the source.

**Severity:** High — operational coverage and source fidelity are not demonstrated.

---

## REM-02R-F07 — Invariants, scenario, open questions and provisional decisions are only generically represented

**Affected entries:** `RREM-0215`–`RREM-0232`

**Source basis:** Section 33 has twelve named invariants; Section 34 is a “should pass” scenario; Section 35 has ten specific open questions; Section 36 provisionally assumes fourteen design choices; Section 37 is a core principle and model hand-off.

**Finding:** The five Section 33 entries do not show coverage of all twelve invariants or cross-reference their existing extraction counterparts. Section 34’s SHOULD scenario is not represented as a scenario. The two generic Section 35 rows do not record the ten unresolved questions, and the three generic Section 36 rows do not preserve the fourteen provisional decisions. Section 37’s principle and hand-off should remain explanatory source accounting, not independent protocol obligations.

**Required correction:** Preserve all twelve invariants through explicit cross-references or non-duplicating source accounting; retain the Section 34 scenario at SHOULD strength; record each open question as unresolved; and record each provisional decision with its provisional marker. Keep editorial tracking outside the normative catalogue.

**Severity:** High — unresolved and provisional source content is not traceably preserved.

---

# 3. Items reviewed

- The ten-part sequence and historical numbering are complete and continuous.
- Parts 1–4 and 7–8 show no numbering gap at their part boundaries.
- The final eight rows are explicitly editorial in the historical matrix and should not enter the normative catalogue.
- The Repository Model, not the catalogue, remains authoritative when wording or scope differs.
- Some repeated operational statements may properly cross-reference earlier RREM entries rather than become duplicates; that mapping must be explicit.

---

# 4. Required remediation

1. Correct Part 5 section attribution and modal strength for content addressing and access classification.
2. Add Section 19 encryption extractions with new identifiers after the historical range.
3. Correct derived-record strength and qualifications.
4. Reconcile optional Section 22 metadata with the explicit export/migration rules.
5. Restore the Section 29 safeguard and complete operation/obligation crosswalks for Sections 30–32.
6. Add source accounting for the Section 34 scenario, all Section 35 questions, all Section 36 provisional decisions, and all Section 33 invariants.
7. Reconcile EA-05-02 against the corrected matrix and keep `RREM-0225`–`RREM-0232` outside the normative requirement count.
8. Recheck continuous numbering, unique identifiers, source coverage, classification totals and all catalogue citations.

---

# 5. Review verdict

## Verdict: **Targeted remediation required before REM-02 or EA-05-02 is treated as verified**

The historical matrix is complete as a transcription and continuously numbered, but the original approval did not establish source-level fidelity. The findings above affect modal strength, source attribution, encryption coverage, operation-level traceability and preservation of open/provisional material. Preserve the historical rows and identifiers; correct them and append new identifiers only where the original matrix omitted source requirements.
