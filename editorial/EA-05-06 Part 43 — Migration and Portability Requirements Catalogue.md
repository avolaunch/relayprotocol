# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 43 — Emergency Scenario, Open Questions and Provisional v0.1 Decisions

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part accounts for the final emergency scenario, unresolved design questions, provisional Relay v0.1 decisions and the controlling Provider-replaceability principle.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Sections 86–89 and verified REM-06 entries `REM-06-573` through `REM-06-604`.

The emergency scenario remains non-normative. All twelve open questions remain unresolved. Provisional assumptions without explicit RFC 2119 wording remain unnumbered rather than receiving invented normative strength.

---

# 3. Requirements

---

## REL-MIG-524

### Title

Compatible Permission Grants May Continue

**Level:** Architectural — **PROVISIONAL v0.1**

**Normative Keyword:** **MAY**

### Statement

**PROVISIONAL v0.1:** compatible Permission Grants **MAY** continue after migration.

### Rationale

The permission allows compatible delegated authority to survive while retaining provisional status for the v0.1 grant model.

### Source

- REM-06-595
- `design-notes/06-migration-and-portability-model.md`, Section 88

### Related Invariants

- CI-04
- CI-05
- CI-12

---

## REL-MIG-525

### Title

Unknown Schemas Must Be Preserved

**Level:** Constitutional — **PROVISIONAL v0.1**

**Normative Keyword:** **MUST**

### Statement

**PROVISIONAL v0.1:** unknown schemas **MUST** be preserved during migration.

### Rationale

Provisional v0.1 preservation prevents destination capability from destroying valid portable state.

### Source

- REM-06-596
- `design-notes/06-migration-and-portability-model.md`, Section 88

### Related Invariants

- CI-03
- CI-11
- CI-12

---

## REL-MIG-526

### Title

Source May Provide Temporary Signed Redirects

**Level:** Architectural — **PROVISIONAL v0.1**

**Normative Keyword:** **MAY**

### Statement

**PROVISIONAL v0.1:** the Source Provider **MAY** provide temporary signed redirects.

### Rationale

Temporary signed redirection can bridge stale discovery without becoming permanent identity authority.

### Source

- REM-06-598
- `design-notes/06-migration-and-portability-model.md`, Section 88

### Related Invariants

- CI-01
- CI-03
- AI-04

---

## REL-MIG-527

### Title

Loss Of Unreplicated Recent Commits Is Disclosed

**Level:** Compliance — **PROVISIONAL v0.1**

**Normative Keyword:** **MUST**

### Statement

**PROVISIONAL v0.1:** loss of unreplicated recent commits **MUST** be disclosed.

### Rationale

The disclosure prevents emergency recovery from implying complete record continuity where recent history is unavailable.

### Source

- REM-06-602
- `design-notes/06-migration-and-portability-model.md`, Section 88

### Related Invariants

- CI-03
- CI-07
- CI-12

---

## REL-MIG-528

### Title

Advanced Migration Modes May Be Deferred

**Level:** Architectural — **PROVISIONAL v0.1**

**Normative Keyword:** **MAY**

### Statement

**PROVISIONAL v0.1:** advanced zero-downtime migration and partial-service migration **MAY** be deferred.

### Rationale

The deferral bounds initial implementation scope without converting advanced modes into rejected architecture.

### Source

- REM-06-603
- `design-notes/06-migration-and-portability-model.md`, Section 88

### Related Invariants

- CI-03
- CI-07
- AI-04

---

## REL-MIG-529

### Title

Provider Must Remain Technically Replaceable

**Level:** Constitutional

**Normative Keyword:** **MAY / MUST**

### Statement

A Relay Provider **MAY** operate a person's digital continuity, but it **MUST** remain technically replaceable without requiring the person to become someone new.

### Rationale

The principle permits Provider operation while making replaceability and continuing identity the controlling portability constraint.

### Source

- REM-06-604
- `design-notes/06-migration-and-portability-model.md`, Section 89

### Related Invariants

- CI-01
- CI-03
- AI-04

---

# 4. Non-Normative Scenario Accounting

## REM-06-573 — Emergency restore scenario

Alice's restoration from Repository Head 98, disclosure of unavailable commits 99 and 100, stable Relay Identifier and application reconnection remain a **non-normative compliance scenario**. It demonstrates identity continuity with incomplete record continuity and generates no catalogue identifier.

---

# 5. Open Questions

The following questions remain unresolved and generate no canonical identifiers:

- `REM-06-574` — mechanism for publishing a replacement Identity Document after Provider disappearance.
- `REM-06-575` — exact keys, devices or Recovery Authorities required for migration.
- `REM-06-576` — portable signed Permission Grants versus destination re-authorisation.
- `REM-06-577` — duration of Source Provider redirects and read-only token support.
- `REM-06-578` — safe transfer or rewrapping of private-encryption keys.
- `REM-06-579` — whether every blob must transfer before cutover.
- `REM-06-580` — eventual temporary dual-provider coordination.
- `REM-06-581` — mandatory independent backup or user-held recovery export.
- `REM-06-582` — evidence determining valid branch authority during split brain.
- `REM-06-583` — representation of records legally unable to move jurisdiction.
- `REM-06-584` — timing for independent Identity, repository, vault and blob Providers.
- `REM-06-585` — reasonable transfer costs and expression of anti-lock-in rules.

---

# 6. Non-Modal Provisional Assumptions

The following Relay v0.1 assumptions remain provisional and unnumbered because the source assigns no explicit RFC 2119 strength:

- `REM-06-586` — one primary active Relay Provider at a time.
- `REM-06-587` — high-authority Controller approval for migration.
- `REM-06-588` — complete provider-independent source export.
- `REM-06-589` — destination repository verification before activation.
- `REM-06-590` — incremental synchronisation after initial transfer.
- `REM-06-591` — acceptability of a short write freeze.
- `REM-06-592` — Identity Document update as authoritative cutover.
- `REM-06-593` — preservation of stable Relay Identifiers, Repository Identifiers and Record URIs.
- `REM-06-594` — replacement of Provider-specific tokens after migration.
- `REM-06-597` — content-hash verification of blobs.
- `REM-06-599` — cessation of Source Provider canonical writes after activation.
- `REM-06-600` — user receipt of a Migration Receipt.
- `REM-06-601` — emergency restoration from a verified export.

The explicit modal decisions `REM-06-595`, `596`, `598`, `602` and `603` are catalogued as `REL-MIG-524`–`528` with visible provisional markers.

---

# 7. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-573`–`REM-06-604`.
- All thirty-two entries are represented or explicitly accounted for.
- Section 89 is the final numbered source section.

### Numbering verification

- Previous final identifier: `REL-MIG-523`.
- Current range: `REL-MIG-524`–`REL-MIG-529`.
- The six identifiers are continuous and unique.

### Normative-strength verification

- No open question receives a normative requirement or identifier.
- Non-modal provisional assumptions receive no invented RFC 2119 keyword.
- Explicit provisional `MAY` and `MUST` decisions retain their source strength and provisional markers.
- The final core principle preserves its `MAY` permission and controlling `MUST` replaceability constraint.

### Traceability verification

Every canonical requirement cites its verified REM-06 entry and source section. The scenario, open questions and non-modal assumptions remain individually traceable outside normative numbering.

---

# Editorial Review Notes

Part 43 closes the extraction catalogue while preserving incomplete emergency recovery, twelve unresolved questions, revisable v0.1 assumptions and Provider replaceability as the controlling migration principle.

This part is ready for founder review and later canonical assembly.
