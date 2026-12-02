# REM-06 Part 14 — Migration and Portability Requirement Extraction Matrix (Sections 66–70)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 66–70 of `design-notes/06-migration-and-portability-model.md`.

The source model is the sole normative source for the requirements below. Explanatory wording has been added only to make each requirement independently readable, testable and traceable. Legal, jurisdictional and partial-migration examples remain non-normative, and the Relay v0.1 bundled-migration allowance remains provisional.

---

## Extraction scope

This part covers:

66. Migration and moderation
67. Legal restrictions
68. Cross-border migration
69. Service unbundling
70. Partial migration

Requirement identifiers continue from Part 13, beginning with `REM-06-423`.

---

# 66. Migration and moderation

## REM-06-423 — Destination may apply different hosting policies

**Source**  
Section 66: “A destination provider may enforce different hosting policies.”

**Requirement**  
A Destination Provider MAY enforce hosting policies that differ from those of the Source Provider.

**Classification**  
Provider-policy permission; destination hosting; moderation.

---

## REM-06-424 — Destination may reject or restrict policy-violating records

**Source**  
Section 66: “Before migration, it may reject or restrict records that violate its policies.”

**Requirement**  
Before migration, the Destination Provider MAY reject or restrict records that violate its hosting policies.

**Classification**  
Pre-migration provider permission; record restriction; moderation policy.

---

## REM-06-425 — Disclose records affected by destination policy

**Source**  
Section 66: “The provider must disclose: which records are affected”.

**Requirement**  
The Destination Provider MUST disclose which records are affected by its hosting policies.

**Classification**  
Mandatory policy disclosure; affected records; transparency.

---

## REM-06-426 — Disclose preservation without service

**Source**  
Section 66: “The provider must disclose: whether they will be preserved but not served”.

**Requirement**  
The Destination Provider MUST disclose whether affected records will be preserved but not served.

**Classification**  
Mandatory policy disclosure; preservation; service restriction.

---

## REM-06-427 — Disclose required record removal

**Source**  
Section 66: “The provider must disclose: whether they must be removed”.

**Requirement**  
The Destination Provider MUST disclose whether affected records must be removed.

**Classification**  
Mandatory policy disclosure; removal; moderation consequence.

---

## REM-06-428 — Disclose whether migration can proceed partially

**Source**  
Section 66: “The provider must disclose: whether migration can proceed partially”.

**Requirement**  
The Destination Provider MUST disclose whether migration can proceed partially despite affected records.

**Classification**  
Mandatory policy disclosure; partial migration; migration feasibility.

---

## REM-06-429 — Disclose possible provider suitability

**Source**  
Section 66: “The provider must disclose: whether another provider may be more suitable.”

**Requirement**  
The Destination Provider MUST disclose whether another provider may be more suitable for the migration.

**Classification**  
Mandatory policy disclosure; provider suitability; user choice.

---

## REM-06-430 — Portability does not compel universal hosting

**Source**  
Section 66: “Relay portability does not require every provider to host every lawful or unlawful record.”

**Requirement**  
Relay portability MUST NOT be interpreted as requiring every Provider to host every lawful or unlawful record.

**Classification**  
Protocol-scope constraint; hosting autonomy; portability boundary.

---

## REM-06-431 — Provider policy cannot silently become identity ownership

**Source**  
Section 66: “It requires that provider policy does not silently become identity ownership.”

**Requirement**  
Provider policy MUST NOT silently become ownership or control of the Relay Identity.

**Classification**  
Portability invariant; identity control; provider-policy boundary.

---

# 67. Legal restrictions

## REM-06-432 — Migration may be limited by applicable legal restrictions

**Source**  
Section 67: “A migration may be limited by” specified legal and regulatory conditions.

**Requirement**  
A migration MAY be limited by applicable legal, regulatory, contractual or evidence-preservation restrictions.

**Classification**  
Qualified migration limitation; applicable law; legal compliance.

---

## REM-06-433 — Legal limitations are non-normative examples

**Source**  
Section 67 lists court orders, sanctions, regulated records, data-localisation law, contractual obligations, evidence preservation and child-safety requirements as possible migration limitations.

**Requirement**  
**Non-normative Example:** migration may be limited by court orders, sanctions, regulated-record requirements, data-localisation law, contractual obligations, evidence-preservation duties or child-safety requirements.

**Classification**  
Non-normative; illustrative legal limitations; migration constraints.

**Notes**  
The examples neither create legal authority nor determine whether a particular restriction applies.

---

## REM-06-434 — Distinguish record-specific transfer inability

**Source**  
Section 67: “The provider should distinguish between: inability to transfer certain records”.

**Requirement**  
The Provider SHOULD distinguish an inability to transfer certain records from other legal migration restrictions.

**Classification**  
Recommended restriction classification; selected records; legal limitation.

---

## REM-06-435 — Distinguish repository-wide transfer inability

**Source**  
Section 67: “The provider should distinguish between: inability to transfer the entire repository”.

**Requirement**  
The Provider SHOULD distinguish an inability to transfer the entire repository from record-specific restrictions.

**Classification**  
Recommended restriction classification; entire repository; legal limitation.

---

## REM-06-436 — Distinguish temporary legal hold

**Source**  
Section 67: “The provider should distinguish between: temporary legal hold”.

**Requirement**  
The Provider SHOULD distinguish a temporary legal hold from a permanent prohibition.

**Classification**  
Recommended restriction classification; temporary hold; legal limitation.

---

## REM-06-437 — Distinguish permanent prohibition

**Source**  
Section 67: “The provider should distinguish between: permanent prohibition.”

**Requirement**  
The Provider SHOULD distinguish a permanent prohibition from a temporary legal hold.

**Classification**  
Recommended restriction classification; permanent prohibition; legal limitation.

---

## REM-06-438 — Protocol cannot override applicable law

**Source**  
Section 67: “The protocol cannot override applicable law.”

**Requirement**  
The protocol MUST NOT be interpreted or implemented as overriding applicable law.

**Classification**  
Legal boundary; protocol limitation; applicable law.

---

# 68. Cross-border migration

## REM-06-439 — Cross-border differences are non-normative examples

**Source**  
Section 68 states that a destination in another jurisdiction “may create different” privacy protections, government-access risks, data-transfer obligations, retention requirements and consumer remedies.

**Requirement**  
**Non-normative Example:** cross-border migration may change privacy protections, government-access risks, data-transfer obligations, retention requirements or consumer remedies.

**Classification**  
Non-normative; illustrative jurisdictional differences; cross-border migration.

---

## REM-06-440 — Disclose known jurisdictional changes

**Source**  
Section 68: “The migration interface should disclose jurisdictional changes where known.”

**Requirement**  
The migration interface SHOULD disclose jurisdictional changes where known.

**Classification**  
Qualified recommended disclosure; jurisdiction; migration interface.

**Notes**  
The source identifies this disclosure as especially important for private repositories and organisational identities without changing its normative strength.

---

# 69. Service unbundling

## REM-06-441 — Identity services may use different providers

**Source**  
Section 69: “A future Relay Identity may use different providers for” Identity resolution, public repository, private vault, blob storage, authorisation and recovery.

**Requirement**  
A future Relay Identity MAY use different Providers for Identity resolution, public-repository hosting, private-vault hosting, blob storage, authorisation and recovery.

**Classification**  
Future architecture permission; service unbundling; provider separation.

---

## REM-06-442 — Migration should be service-specific

**Source**  
Section 69: “Migration should therefore be service-specific.”

**Requirement**  
Migration SHOULD be service-specific.

**Classification**  
Recommended migration granularity; service unbundling; portability.

---

## REM-06-443 — Blob storage may move independently

**Source**  
Section 69: “A user may move blob storage without moving identity resolution.”

**Requirement**  
A user MAY move blob storage without moving Identity resolution.

**Classification**  
Independent-service migration permission; blob storage; Identity resolution.

---

## REM-06-444 — Public repository may move independently of recovery

**Source**  
Section 69: “A user may move the public repository while retaining a separate recovery provider.”

**Requirement**  
A user MAY move the public repository while retaining a separate Recovery Provider.

**Classification**  
Independent-service migration permission; public repository; recovery.

---

## REM-06-445 — Relay v0.1 may use bundled migration provisionally

**Source**  
Section 69: “Relay v0.1 may implement bundled migration while preserving this separation in the data model.”

**Requirement**  
**Provisional — Relay v0.1:** Relay v0.1 MAY implement bundled migration, provided that the data model preserves separation among Identity resolution, repositories, private vaults, blob storage, authorisation and recovery services.

**Classification**  
Provisional version allowance; bundled migration; data-model separation.

---

# 70. Partial migration

## REM-06-446 — Partial migration definition

**Source**  
Section 70: “A partial migration moves selected services or collections.”

**Requirement**  
For this model, a partial migration is a migration that moves selected services or collections rather than the entire repository-service arrangement.

**Classification**  
Definition; partial migration; selected scope.

---

## REM-06-447 — Partial-migration scopes are non-normative examples

**Source**  
Section 70 gives examples of moving public posts while retaining a private vault, moving only blob storage, moving one application-specific collection, or moving Identity resolution without repository hosting.

**Requirement**  
**Non-normative Example:** partial migration may move public posts while retaining a private vault, move only blob storage, move one application-specific collection, or move Identity resolution without repository hosting.

**Classification**  
Non-normative; illustrative partial-migration scopes; service separation.

---

## REM-06-448 — Partial migration cannot create ambiguous authority

**Source**  
Section 70: “Partial migration must not create ambiguous authority.”

**Requirement**  
Partial migration MUST NOT create ambiguous authority.

**Classification**  
Authority invariant; partial migration; unambiguous control.

---

## REM-06-449 — Each service has one discoverable current authority

**Source**  
Section 70: “Each service must have one clearly discoverable current authority unless the protocol explicitly supports replication.”

**Requirement**  
Each service MUST have one clearly discoverable current authority unless the protocol explicitly supports replication for that service.

**Classification**  
Qualified authority invariant; service discovery; explicit replication.

---

# Editorial QA record

## Scope verification

- Source content was limited to Sections 66–70 of `design-notes/06-migration-and-portability-model.md`.
- Section 71 and later migration-testing requirements were excluded.
- Hosting-policy permissions, legal qualifications, jurisdictional uncertainty, independent-service permissions and explicit-replication exceptions remain visible.

## Numbering verification

- Previous final requirement: `REM-06-422`.
- First requirement in this part: `REM-06-423`.
- Final requirement in this part: `REM-06-449`.
- Requirement identifiers are continuous, unique and ordered according to the source sections.

## Traceability verification

- Every requirement contains **Source**, **Requirement** and **Classification**.
- Moderation disclosures and legal-restriction categories were extracted separately because each is independently verifiable.
- Cross-border risks and partial-migration scopes remain explicitly non-normative examples.

## Normative-language verification

- Destination-policy actions, legally limited migration and independent service moves remain `MAY` permissions.
- Moderation disclosures, authority clarity and the applicable-law boundary remain mandatory.
- Legal-restriction distinctions, jurisdiction disclosure and service-specific migration retain `SHOULD` strength.
- The Relay v0.1 bundled-migration allowance remains explicitly provisional and conditional on data-model separation.

## Editorial verification

- Hosting autonomy is separated from ownership of a Relay Identity.
- Legal restrictions are classified without implying that the protocol can override applicable law.
- Known cross-border jurisdiction changes remain disclosable without overstating unknown information.
- Service unbundling permits independent moves while preserving model separation.
- Partial migration preserves one clearly discoverable authority unless replication is explicitly supported.
