# REM-06 Part 3 — Migration and Portability Requirement Extraction Matrix (Sections 11–15)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 11–15 of `design-notes/06-migration-and-portability-model.md`.

The source model is the sole normative source for the requirements below. Explanatory wording has been added only to make each requirement independently readable, testable and traceable. Suggested controls, examples and risk-dependent qualifications retain their original strength.

---

## Extraction scope

This part covers:

11. Migration initiation
12. Destination capability declaration
13. Compatibility check
14. Migration authorisation
15. Protection against forced migration

Requirement identifiers continue from Part 2, beginning with `REM-06-073`.

---

# 11. Migration initiation

## REM-06-073 — Controller initiates migration by destination selection or authorisation

**Source**  
Section 11: “A migration begins when the controller selects or authorises a destination provider.”

**Requirement**  
A migration MUST begin through the Controller’s selection or authorisation of a Destination Provider.

**Classification**  
Initiation; controller authority; destination selection.

---

## REM-06-074 — Destination identity verification during initiation

**Source**  
Section 11: the initiation process “should include: destination identity verification”.

**Requirement**  
The migration-initiation process SHOULD include verification of the Destination Provider’s identity.

**Classification**  
Recommended initiation control; destination verification; security.

---

## REM-06-075 — Destination capability check during initiation

**Source**  
Section 11: the initiation process “should include: destination capability check”.

**Requirement**  
The migration-initiation process SHOULD include a check of the Destination Provider’s capabilities.

**Classification**  
Recommended initiation control; capability assessment; compatibility.

---

## REM-06-076 — Migration scope review during initiation

**Source**  
Section 11: the initiation process “should include: migration scope review”.

**Requirement**  
The migration-initiation process SHOULD include review of the proposed migration scope.

**Classification**  
Recommended initiation control; scope review; least authority.

---

## REM-06-077 — Storage and feature compatibility check

**Source**  
Section 11: the initiation process “should include: storage and feature compatibility check”.

**Requirement**  
The migration-initiation process SHOULD include a storage and feature compatibility check.

**Classification**  
Recommended initiation control; storage compatibility; feature compatibility.

---

## REM-06-078 — Transfer-size estimate

**Source**  
Section 11: the initiation process “should include: estimated transfer size”.

**Requirement**  
The migration-initiation process SHOULD include an estimate of the migration transfer size.

**Classification**  
Recommended initiation control; transfer planning; resource assessment.

---

## REM-06-079 — Unsupported-schema warning

**Source**  
Section 11: the initiation process “should include: unsupported schema warning”.

**Requirement**  
The migration-initiation process SHOULD warn the Controller about schemas unsupported by the Destination Provider.

**Classification**  
Recommended initiation control; schema compatibility; user warning.

---

## REM-06-080 — Private-data handling review

**Source**  
Section 11: the initiation process “should include: private-data handling review”.

**Requirement**  
The migration-initiation process SHOULD include review of how private data will be handled.

**Classification**  
Recommended initiation control; privacy; data handling.

---

## REM-06-081 — Residual-data policy review

**Source**  
Section 11: the initiation process “should include: residual-data policy”.

**Requirement**  
The migration-initiation process SHOULD identify and review the applicable residual-data policy.

**Classification**  
Recommended initiation control; residual data; policy transparency.

---

## REM-06-082 — Application-continuity options

**Source**  
Section 11: the initiation process “should include: application continuity options”.

**Requirement**  
The migration-initiation process SHOULD identify available application-continuity options.

**Classification**  
Recommended initiation control; application portability; continuity planning.

---

## REM-06-083 — No broad destination access before approval

**Source**  
Section 11: “The destination must not receive broad access before the controller approves the migration request.”

**Requirement**  
The Destination Provider MUST NOT receive broad access to the Relay environment before the Controller approves the migration request.

**Classification**  
Access control; controller approval; least authority.

---

# 12. Destination capability declaration

## REM-06-084 — Pre-migration capability declaration

**Source**  
Section 12: “Before migration, the destination provider should declare its capabilities.”

**Requirement**  
Before migration, the Destination Provider SHOULD declare its relevant capabilities.

**Classification**  
Recommended declaration; destination capability; transparency.

---

## REM-06-085 — Capability declaration example is non-normative

**Source**  
Section 12 introduces a capability-declaration JSON object with “Example”.

**Requirement**  
**Non-normative Example:** a destination capability declaration may describe supported protocol versions and services, maximum blob size, private-record support, unknown-schema preservation and rollback support as illustrated by the Section 12 JSON object.

**Classification**  
Non-normative; illustrative structure; capability declaration.

**Notes**  
The example does not establish final field names, serialisation or a closed capability vocabulary.

---

## REM-06-086 — Warning where operational behaviour cannot be fully preserved

**Source**  
Section 12: “The controller must be warned where the destination cannot fully preserve operational behaviour.”

**Requirement**  
The Controller MUST be warned wherever the Destination Provider cannot fully preserve operational behaviour within the proposed migration scope.

**Classification**  
Mandatory warning; behavioural compatibility; informed approval.

---

## REM-06-087 — Preservation without display or interpretation

**Source**  
Section 12: “A destination may preserve unsupported records without being able to display or interpret them.”

**Requirement**  
A Destination Provider MAY preserve unsupported records without displaying or interpreting them.

**Classification**  
Preservation without understanding; forward compatibility; qualified capability.

**Notes**  
Inability to interpret a record does not authorise alteration, silent omission or a false claim of full operational support.

---

# 13. Compatibility check

## REM-06-088 — Protocol-version compatibility evaluation

**Source**  
Section 13: before transfer, the destination “should evaluate: protocol version compatibility”.

**Requirement**  
Before transfer begins, the Destination Provider SHOULD evaluate protocol-version compatibility.

**Classification**  
Recommended compatibility check; protocol version; interoperability.

---

## REM-06-089 — Repository-size evaluation

**Source**  
Section 13: before transfer, the destination “should evaluate: repository size”.

**Requirement**  
Before transfer begins, the Destination Provider SHOULD evaluate repository size.

**Classification**  
Recommended compatibility check; repository capacity; transfer planning.

---

## REM-06-090 — Commit-history support evaluation

**Source**  
Section 13: before transfer, the destination “should evaluate: commit-history support”.

**Requirement**  
Before transfer begins, the Destination Provider SHOULD evaluate its support for the repository’s commit history.

**Classification**  
Recommended compatibility check; commit history; integrity.

---

## REM-06-091 — Blob media-type evaluation

**Source**  
Section 13: before transfer, the destination “should evaluate: blob media types”.

**Requirement**  
Before transfer begins, the Destination Provider SHOULD evaluate the blob media types within the migration scope.

**Classification**  
Recommended compatibility check; blobs; media support.

---

## REM-06-092 — Encryption-requirement evaluation

**Source**  
Section 13: before transfer, the destination “should evaluate: encryption requirements”.

**Requirement**  
Before transfer begins, the Destination Provider SHOULD evaluate applicable encryption requirements.

**Classification**  
Recommended compatibility check; encryption; security.

---

## REM-06-093 — Schema-preservation evaluation

**Source**  
Section 13: before transfer, the destination “should evaluate: schema preservation”.

**Requirement**  
Before transfer begins, the Destination Provider SHOULD evaluate whether it can preserve the schemas and schema-governed data within scope.

**Classification**  
Recommended compatibility check; schema preservation; forward compatibility.

---

## REM-06-094 — Private-record support evaluation

**Source**  
Section 13: before transfer, the destination “should evaluate: private-record support”.

**Requirement**  
Before transfer begins, the Destination Provider SHOULD evaluate its support for private records within scope.

**Classification**  
Recommended compatibility check; private records; privacy.

---

## REM-06-095 — Application-grant compatibility evaluation

**Source**  
Section 13: before transfer, the destination “should evaluate: application grant compatibility”.

**Requirement**  
Before transfer begins, the Destination Provider SHOULD evaluate application-grant compatibility.

**Classification**  
Recommended compatibility check; Permission Grants; application continuity.

---

## REM-06-096 — Event-subscription support evaluation

**Source**  
Section 13: before transfer, the destination “should evaluate: event-subscription support”.

**Requirement**  
Before transfer begins, the Destination Provider SHOULD evaluate its support for event subscriptions within scope.

**Classification**  
Recommended compatibility check; events; subscription continuity.

---

## REM-06-097 — Recovery-configuration evaluation

**Source**  
Section 13: before transfer, the destination “should evaluate: recovery configuration”.

**Requirement**  
Before transfer begins, the Destination Provider SHOULD evaluate the applicable recovery configuration.

**Classification**  
Recommended compatibility check; recovery; control continuity.

---

## REM-06-098 — Unsupported information must not be silently discarded

**Source**  
Section 13: “A migration must not silently discard unsupported information.”

**Requirement**  
A migration MUST NOT silently discard unsupported information.

**Classification**  
Information preservation; transparency; migration integrity.

---

## REM-06-099 — Clear compatibility result

**Source**  
Section 13: “The user should receive a clear result”.

**Requirement**  
The user SHOULD receive a clear compatibility result before transfer proceeds.

**Classification**  
Recommended disclosure; informed decision; compatibility result.

---

## REM-06-100 — Compatibility-result categories are non-normative examples

**Source**  
Section 13 introduces “Fully supported”, “Preserved but not displayed”, “Requires conversion”, “Cannot be migrated” and “Requires separate service” with “such as”.

**Requirement**  
**Non-normative Example:** a compatibility result may classify content or service behaviour as fully supported, preserved but not displayed, requiring conversion, unable to be migrated or requiring a separate service.

**Classification**  
Non-normative; illustrative result vocabulary; compatibility reporting.

**Notes**  
The categories are illustrative and do not establish a final exhaustive result vocabulary.

---

# 14. Migration authorisation

## REM-06-101 — Stronger authorisation than ordinary content actions

**Source**  
Section 14: “Migration requires stronger authorisation than ordinary content actions.”

**Requirement**  
Migration authorisation MUST be stronger than the authorisation required for ordinary content actions.

**Classification**  
High-authority operation; authentication assurance; security.

---

## REM-06-102 — Combination of enhanced authorisation controls

**Source**  
Section 14: “The protocol should require some combination of” enhanced authorisation mechanisms.

**Requirement**  
The protocol SHOULD require an appropriate combination of enhanced authorisation controls for migration.

**Classification**  
Recommended security control; multi-factor authority; risk assurance.

---

## REM-06-103 — Enhanced-authorisation mechanisms are non-normative examples

**Source**  
Section 14 lists fresh passkey authentication, an identity signing key, recovery-authority confirmation, secondary-device approval, time-delayed confirmation and a provider-independent recovery code after “some combination of”.

**Requirement**  
**Non-normative Example:** enhanced migration authorisation may combine fresh passkey authentication, an identity signing key, recovery-authority confirmation, secondary-device approval, time-delayed confirmation or a provider-independent recovery code.

**Classification**  
Non-normative; illustrative security mechanisms; migration authorisation.

**Notes**  
The list does not mandate every mechanism or establish a final authentication profile.

---

## REM-06-104 — Risk- and sensitivity-dependent authorisation

**Source**  
Section 14: “The exact requirement may depend on risk and repository sensitivity.”

**Requirement**  
The exact migration-authorisation requirement MAY vary according to risk and repository sensitivity.

**Classification**  
Risk-based control; repository sensitivity; qualified authorisation.

---

## REM-06-105 — Normal application token is insufficient

**Source**  
Section 14: “A normal application access token must not be sufficient.”

**Requirement**  
A normal application access token MUST NOT, by itself, be sufficient to authorise migration.

**Classification**  
Authority separation; token limitation; forced-migration protection.

---

# 15. Protection against forced migration

## REM-06-106 — Active-session control is insufficient

**Source**  
Section 15: a party “must not be able to migrate an identity merely because it controls: an active session”.

**Requirement**  
A provider, application or attacker MUST NOT be able to migrate an identity merely by controlling an active session.

**Classification**  
Forced-migration protection; session limitation; identity control.

---

## REM-06-107 — Email-account control is insufficient

**Source**  
Section 15: a party “must not be able to migrate an identity merely because it controls: an email account”.

**Requirement**  
A provider, application or attacker MUST NOT be able to migrate an identity merely by controlling an email account.

**Classification**  
Forced-migration protection; email limitation; identity control.

---

## REM-06-108 — Handle control is insufficient

**Source**  
Section 15: a party “must not be able to migrate an identity merely because it controls: a handle”.

**Requirement**  
A provider, application or attacker MUST NOT be able to migrate an identity merely by controlling a handle.

**Classification**  
Forced-migration protection; handle limitation; identity control.

---

## REM-06-109 — Domain control is insufficient

**Source**  
Section 15: a party “must not be able to migrate an identity merely because it controls: a domain”.

**Requirement**  
A provider, application or attacker MUST NOT be able to migrate an identity merely by controlling a domain.

**Classification**  
Forced-migration protection; domain limitation; identity control.

---

## REM-06-110 — Content-creation grant is insufficient

**Source**  
Section 15: a party “must not be able to migrate an identity merely because it controls: a content-creation grant”.

**Requirement**  
A provider, application or attacker MUST NOT be able to migrate an identity merely by controlling a content-creation grant.

**Classification**  
Forced-migration protection; grant limitation; authority separation.

---

## REM-06-111 — Hosting-account control is insufficient

**Source**  
Section 15: a party “must not be able to migrate an identity merely because it controls: the current hosting account.”

**Requirement**  
A provider, application or attacker MUST NOT be able to migrate an identity merely by controlling the current hosting account.

**Classification**  
Forced-migration protection; hosting limitation; provider independence.

---

## REM-06-112 — Migration authority derives from the identity control model

**Source**  
Section 15: “Migration authority must derive from the Relay Identity’s defined control model.”

**Requirement**  
Migration authority MUST derive from the Relay Identity’s defined control model.

**Classification**  
Controller authority; identity control model; migration security.

---

# Editorial QA record

## Scope verification

- Source content was limited to Sections 11–15 of `design-notes/06-migration-and-portability-model.md`.
- Section 16 and later export requirements were excluded as independent requirements.
- Capability, compatibility and authorisation examples remain explicitly non-normative.

## Numbering verification

- Previous final requirement: `REM-06-072`.
- First requirement in this part: `REM-06-073`.
- Final requirement in this part: `REM-06-112`.
- Requirement identifiers are continuous, unique and ordered according to the source sections.

## Traceability verification

- Every requirement contains **Source**, **Requirement** and **Classification**.
- Notes preserve qualifications and distinguish illustrative mechanisms from settled protocol obligations.
- Each initiation and compatibility-list entry was extracted separately because each is independently verifiable.

## Normative-language verification

- Initiation and compatibility checks introduced by “should” remain `SHOULD` requirements.
- Capability preservation introduced by “may” remains a `MAY` permission.
- Example JSON, result categories and authorisation mechanisms remain non-normative.
- Risk-dependent authorisation remains conditional and is not replaced by a fixed authentication profile.
- Explicit “must not” protections remain `MUST NOT` requirements.

## Editorial verification

- Controller approval precedes broad destination access.
- Compatibility limitations must be disclosed and unsupported information cannot be silently discarded.
- Preservation without understanding remains permitted without being misrepresented as full support.
- Ordinary application access and tokens remain insufficient for migration authority.
- Migration authority remains anchored in the Relay Identity’s defined control model.
