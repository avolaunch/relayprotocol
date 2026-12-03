# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 30 — Hosting Policy, Legal Restrictions and Jurisdiction

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines destination hosting-policy autonomy, mandatory policy disclosures, legal-boundary classification and known cross-border jurisdiction disclosure.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Sections 66–68 and verified REM-06 entries `REM-06-423` through `REM-06-440`.

Illustrative legal restrictions and jurisdictional differences remain non-normative and determine neither applicable law nor authority in a particular case.

---

# 3. Requirements

---

## REL-MIG-384

### Title

Destination May Apply Different Hosting Policies

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

A Destination Provider **MAY** enforce hosting policies that differ from those of the Source Provider.

### Rationale

Portability does not eliminate provider autonomy over the services a destination operates.

### Source

- REM-06-423
- `design-notes/06-migration-and-portability-model.md`, Section 66

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-385

### Title

Destination May Reject Or Restrict Policy-violating Records

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Before migration, the Destination Provider **MAY** reject or restrict records that violate its hosting policies.

### Rationale

Pre-migration assessment allows policy consequences to be disclosed before authority or data moves.

### Source

- REM-06-424
- `design-notes/06-migration-and-portability-model.md`, Section 66

### Related Invariants

- CI-03
- CI-11
- AI-04

---

## REL-MIG-386

### Title

Disclose Records Affected By Destination Policy

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

The Destination Provider **MUST** disclose which records are affected by its hosting policies.

### Rationale

Affected-record disclosure lets the Controller evaluate the actual migration scope and consequences.

### Source

- REM-06-425
- `design-notes/06-migration-and-portability-model.md`, Section 66

### Related Invariants

- CI-03
- CI-11
- CI-12

---

## REL-MIG-387

### Title

Disclose Preservation Without Service

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

The Destination Provider **MUST** disclose whether affected records will be preserved but not served.

### Rationale

The disclosure distinguishes retained portable state from content the destination will actively serve.

### Source

- REM-06-426
- `design-notes/06-migration-and-portability-model.md`, Section 66

### Related Invariants

- CI-03
- CI-11
- CI-12

---

## REL-MIG-388

### Title

Disclose Required Record Removal

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

The Destination Provider **MUST** disclose whether affected records must be removed.

### Rationale

Removal disclosure makes destructive or excluding consequences visible before migration.

### Source

- REM-06-427
- `design-notes/06-migration-and-portability-model.md`, Section 66

### Related Invariants

- CI-03
- CI-11
- CI-12

---

## REL-MIG-389

### Title

Disclose Whether Migration Can Proceed Partially

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

The Destination Provider **MUST** disclose whether migration can proceed partially despite affected records.

### Rationale

Partial-migration disclosure identifies whether unaffected state can move without hiding excluded records.

### Source

- REM-06-428
- `design-notes/06-migration-and-portability-model.md`, Section 66

### Related Invariants

- CI-03
- CI-11
- CI-12

---

## REL-MIG-390

### Title

Disclose Possible Provider Suitability

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement

The Destination Provider **MUST** disclose whether another provider may be more suitable for the migration.

### Rationale

Suitability disclosure supports informed provider choice where destination policy materially limits migration.

### Source

- REM-06-429
- `design-notes/06-migration-and-portability-model.md`, Section 66

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-391

### Title

Portability Does Not Compel Universal Hosting

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Relay portability **MUST NOT** be interpreted as requiring every Provider to host every lawful or unlawful record.

### Rationale

Portability preserves user identity and state movement without imposing universal hosting obligations.

### Source

- REM-06-430
- `design-notes/06-migration-and-portability-model.md`, Section 66

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-392

### Title

Provider Policy Cannot Become Identity Ownership

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Provider policy **MUST NOT** silently become ownership or control of the Relay Identity.

### Rationale

Hosting-policy autonomy cannot convert into authority over the user's stable protocol identity.

### Source

- REM-06-431
- `design-notes/06-migration-and-portability-model.md`, Section 66

### Related Invariants

- CI-01
- CI-03
- AI-01

---

## REL-MIG-393

### Title

Migration May Be Limited By Applicable Restrictions

**Level:** Compliance

**Normative Keyword:** **MAY**

### Statement

A migration **MAY** be limited by applicable legal, regulatory, contractual or evidence-preservation restrictions.

### Rationale

The permission recognises restrictions that apply independently of protocol capability.

### Source

- REM-06-432
- `design-notes/06-migration-and-portability-model.md`, Section 67

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-394

### Title

Distinguish Record-specific Transfer Inability

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The Provider **SHOULD** distinguish an inability to transfer certain records from other legal migration restrictions.

### Rationale

Record-specific classification prevents a limited restriction from being presented as repository-wide.

### Source

- REM-06-434
- `design-notes/06-migration-and-portability-model.md`, Section 67

### Related Invariants

- CI-03
- CI-11
- CI-12

---

## REL-MIG-395

### Title

Distinguish Repository-wide Transfer Inability

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The Provider **SHOULD** distinguish an inability to transfer the entire repository from record-specific restrictions.

### Rationale

Repository-wide classification accurately communicates the scope of the legal limitation.

### Source

- REM-06-435
- `design-notes/06-migration-and-portability-model.md`, Section 67

### Related Invariants

- CI-03
- CI-11
- CI-12

---

## REL-MIG-396

### Title

Distinguish Temporary Legal Hold

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The Provider **SHOULD** distinguish a temporary legal hold from a permanent prohibition.

### Rationale

Temporary status affects whether migration may resume after the hold ends.

### Source

- REM-06-436
- `design-notes/06-migration-and-portability-model.md`, Section 67

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-397

### Title

Distinguish Permanent Prohibition

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The Provider **SHOULD** distinguish a permanent prohibition from a temporary legal hold.

### Rationale

Permanent status communicates that waiting alone will not remove the stated restriction.

### Source

- REM-06-437
- `design-notes/06-migration-and-portability-model.md`, Section 67

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-398

### Title

Protocol Cannot Override Applicable Law

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

The protocol **MUST NOT** be interpreted or implemented as overriding applicable law.

### Rationale

Protocol rules operate within, rather than supersede, applicable legal authority.

### Source

- REM-06-438
- `design-notes/06-migration-and-portability-model.md`, Section 67

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-399

### Title

Disclose Known Jurisdictional Changes

**Level:** Compliance

**Normative Keyword:** **SHOULD**

### Statement

The migration interface **SHOULD** disclose jurisdictional changes where known.

### Rationale

Known jurisdiction changes may materially affect protections and obligations, especially for private repositories and organisational identities.

### Source

- REM-06-440
- `design-notes/06-migration-and-portability-model.md`, Section 68

### Related Invariants

- CI-04
- CI-05
- CI-12

---

# 4. Non-Normative Accounting

## REM-06-433 — Legal limitations

Court orders, sanctions, regulated-record requirements, data-localisation law, contractual obligations, evidence-preservation duties and child-safety requirements remain **non-normative examples**. They neither create legal authority nor determine whether a restriction applies.

## REM-06-439 — Cross-border differences

Changes to privacy protection, government-access risk, data-transfer obligations, retention requirements and consumer remedies remain **non-normative examples**. They generate no catalogue identifier.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-423`–`REM-06-440`.
- All eighteen entries are represented or explicitly accounted for.
- Section 69 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-383`.
- Current range: `REL-MIG-384`–`REL-MIG-399`.
- The sixteen identifiers are continuous and unique.

### Normative-strength verification

- Provider actions and applicable restrictions retain `MAY`.
- Policy disclosures retain `MUST`; ownership and legal-boundary prohibitions retain `MUST NOT`.
- Restriction classification and known-jurisdiction disclosure retain `SHOULD`.
- “Where known” remains explicit.
- Legal and jurisdictional examples remain non-normative.

### Traceability verification

Every normative requirement cites its verified REM-06 entry and source section. Example entries remain outside normative numbering.

---

# Editorial Review Notes

Part 30 preserves provider hosting autonomy without allowing policy to become identity ownership, and makes policy, legal-scope and known jurisdictional consequences visible.

This part is ready for founder review and later canonical assembly.
