# REM-01R-01 — Identity Requirement Extraction Review

## Document status

**Canonical requirement-extraction review**

**Source model:** `design-notes/01-identity-model.md`  
**Extraction reviewed:** REM-01 Parts 1–5  
**Source coverage:** Sections 1–22  
**Requirement range reviewed:** `IREM-0001` through `IREM-0070`

---

# 1. Purpose

This review checks the reconstructed REM-01 Identity Requirement Extraction Matrix against the authoritative Identity Model. It evaluates section coverage, identifier sequence, source attribution, normative strength, qualifications, examples, open questions, provisional decisions, duplicated invariants and the crosswalk to EA-05-01.

The source model is authoritative. Existing EA-05-01 text is used as a downstream traceability check, not as authority where it conflicts with the source.

---

# 2. Extraction sequence and source coverage

| Part | Source sections | Historical IREM range | Result |
|---|---:|---:|---|
| Part 1 | 1–5 | `IREM-0001`–`IREM-0015` | Continuous |
| Part 2 | 6–10 | `IREM-0016`–`IREM-0041` | Continuous |
| Part 3 | 11–15 | `IREM-0042`–`IREM-0060` | Continuous |
| Part 4 | 16–20 | `IREM-0061`–`IREM-0069` | Continuous |
| Part 5 | 21–22 | `IREM-0070` | Continuous |

**Numbering result:** PASS. The five parts contain 70 distinct historical identifiers in continuous order, with no gap or overlap.

**Section coverage result:** PASS. All 22 numbered source sections are represented. Section 22 is treated as explanatory source accounting, and its hand-off to the Repository Model is excluded from the Identity extraction.

---

# 3. Overall assessment

The reconstructed extraction is structurally complete and preserves the source's main distinctions: identity versus handle, authentication versus identity authority, provider service versus identity ownership, recovery versus account recovery, and provider suspension versus application moderation or identity termination.

The matrix generally retains source qualifications and modal strength. It also distinguishes illustrative examples, unresolved design questions, provisional decisions, invariants and compliance scenarios from ordinary requirements.

Two downstream catalogue crosswalk defects require correction before EA-05-01 traceability can be considered reliable. They do not require renumbering the reconstructed IREM sequence.

---

# 4. Findings

## REM-01R-F01 — Provider export and migration catalogue entries conflict with source strength and traceability

**Affected extraction entries and catalogue requirements**  
`IREM-0062`, `IREM-0064`, `IREM-0065`; `REL-ID-097`, `REL-ID-098`

**Source-model basis**  
Section 16 says that, where legally permissible, a provider SHOULD allow repository export and migration to another provider. Section 17 separately requires a compliant v0.1 implementation to support export of identity metadata and provider migration.

**Review finding**  
The matrix correctly distinguishes the conditional provider SHOULD in `IREM-0062` from the required v0.1 operations in `IREM-0064` and `IREM-0065`. EA-05-01 does not preserve that distinction: `REL-ID-097` is titled “Repository Export” and cites the identity-metadata export entry, while `REL-ID-098` expresses migration as a provider SHOULD where legally permissible and cites the required v0.1 migration operation. The catalogue therefore mislabels one source and weakens the other.

**Required correction**  
Keep the IREM entries and identifiers. Correct the catalogue crosswalk so repository export and provider migration under Section 16 retain their conditional SHOULD strength, and the Section 17 identity-metadata export and provider-migration operations retain their required v0.1 implementation strength. Do not conflate repository export with identity-metadata export.

**Severity**  
Material traceability and normative-strength defect.

---

## REM-01R-F02 — Conditional lawful-record retrieval is not represented in the catalogue crosswalk

**Affected extraction entry**  
`IREM-0067`

**Source-model basis**  
Section 16 says that, where legally permissible, the provider SHOULD allow retrieval of lawful records.

**Review finding**  
The extraction records this conditional provider SHOULD. The reviewed catalogue range `REL-ID-094`–`REL-ID-100` has no requirement corresponding to lawful-record retrieval. The related conditional list is therefore incomplete downstream.

**Required correction**  
Preserve `IREM-0067` and add or otherwise explicitly account for the lawful-record retrieval obligation in the catalogue, retaining both “where legally permissible” and SHOULD. Do not infer an unconditional access right or define “lawful records” beyond the source.

**Severity**  
Material omission in the downstream catalogue.

---

## REM-01R-F03 — Moderation-separation catalogue entry cites the wrong source entry

**Affected extraction entries and catalogue requirement**  
`IREM-0062`, `IREM-0068`; `REL-ID-095`

**Source-model basis**  
Section 16 requires distinction between provider suspension, application blocking, community moderation and protocol-level identity termination. It separately states a conditional provider-assistance list. Section 15 says identity states must not be conflated with an application's moderation decision.

**Review finding**  
The matrix captures the state-separation rule in `IREM-0068`. EA-05-01's `REL-ID-095`, “Moderation Separation,” cites `IREM-0062`, which concerns conditional provider assistance. The catalogue statement is substantively related to the source but its cited IREM entry does not support it.

**Required correction**  
Retain the extraction identifiers. Correct the catalogue source reference to the entry or entries that capture state separation, and keep the provider-assistance entry separate.

**Severity**  
Material traceability defect.

---

# 5. Items reviewed and accepted

## 5.1 Identity continuity and component separation

The extraction distinguishes the permanent Relay Identifier from handles, providers, devices, applications, service locations and authentication methods. It preserves the source's non-semantic identifier qualification and the provisional status of the exact identifier format.

## 5.2 Authority, keys and recovery

The matrix preserves the distinction between authentication and identity authority; the separate roles of signing, authentication, recovery and delegated application keys; key-state history; and the distinction between ordinary authentication recovery, identity-authority recovery and provider-account recovery.

## 5.3 Examples and illustrative material

Identifier strings, handles, JSON, recovery methods, controller arrangements and scenario-specific actors remain examples. They are not treated as a mandatory field set, required recovery method or final wire format.

## 5.4 Normative strength and qualifications

The extraction retains the source's SHOULD-level creation and recovery-event statements, SHOULD NOT identifier-reassignment statement, conditional “where legally permissible” provider assistance, and the conditional scope of transfer and deletion provisions.

## 5.5 Invariants and repeated statements

Section 18's invariants reinforce requirements captured from their originating sections. They are accounted for without introducing a second independent obligation for every repeated statement.

## 5.6 Open questions and provisional decisions

Section 20's design questions remain unresolved. Section 21's ten assumptions remain explicitly provisional, including preferred (not mandatory) passkeys, one primary provider as a v0.1 assumption, possible limited multi-controller support and separate private-vault authority design.

## 5.7 Compliance scenario and model boundary

Section 19 remains a SHOULD-level continuity scenario with illustrative values. Section 22's core principle is recorded as explanatory source accounting; the transition to the Repository Model is not extracted as an Identity requirement.

---

# 6. Omission and duplication audit

All numbered source sections are represented in the five-part series. The required v0.1 operations in Section 17 are accounted for across the matrix, including identity creation and resolution, document reading and verification, service-location updates, key and handle operations, recovery, metadata export and provider migration.

Repeated invariants and scenario checks remain traceable to their source sections. No duplicate IREM identifier or numbering collision was found. Finding F02 concerns a downstream catalogue omission, not an absent extraction entry.

---

# 7. Terminology audit

The extraction consistently distinguishes Relay Identity, Relay Identifier, Identity Document, Controller, Relay Provider, handle, service location, identity authority and application moderation. “Repository export” and “identity-metadata export” must remain distinct in catalogue titles and statements.

---

# 8. Required remediation set

1. Correct the EA-05-01 source crosswalk and normative treatment for repository export and provider migration.
2. Add or explicitly account for the conditional lawful-record retrieval recommendation.
3. Correct the moderation-separation source citation.
4. Recheck the affected catalogue entries against Sections 15–17 and IREM-0061–0068.
5. Preserve all IREM identifiers and rerun numbering and traceability checks.

---

# 9. Final review verdict

## Verdict: **Targeted catalogue remediation required**

The reconstructed REM-01 extraction is structurally complete and its 70 historical identifiers are continuous. The extraction is suitable as the reviewed source-accounting basis, subject to the three downstream EA-05-01 corrections above. The catalogue must be corrected before its traceability or normative strength is treated as verified.
