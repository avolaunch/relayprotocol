# REM-01 Part 2 — Identity Requirement Extraction Matrix (Sections 6–10)

## Document status

**Status:** Reconstructed legacy extraction draft  
**Source model:** `design-notes/01-identity-model.md`  
**Source coverage:** Sections 6–10  
**Historical extraction identifiers:** `IREM-0016` through `IREM-0041`  
**Review status:** Extraction review required before EA-05-01 traceability is treated as verified

---

## REM-01 / IREM-0016 — Identity Document versioning

**Source**  
Section 6.1: “Every material change must create a new version.”

**Requirement**  
Every material change to an Identity Document MUST create a new version.

**Classification**  
Document lifecycle; versioning.

**Notes**  
The listed changes—provider changes, key rotation, handle addition, compromised-key removal and recovery-authority changes—are examples of material changes, not an exhaustive list.

---

## REM-01 / IREM-0017 — Identity Document authorisation

**Source**  
Section 6.2: “Each new Identity Document must be authorised by a currently valid authority.”

**Requirement**  
Each new Identity Document MUST be authorised by a currently valid authority.

**Classification**  
Document authority; change authorisation.

**Notes**  
The source gives active identity keys, recovery keys, recovery quorums and other authorised recovery methods as possible authorities, depending on the change. It does not require every implementation to support every listed authority type.

---

## REM-01 / IREM-0018 — Identity Document verification

**Source**  
Section 6.3: A compatible application “must be able to verify” that the document belongs to the stated Relay Identifier, has not been altered, has an authorised signer and supersedes the previous valid document.

**Requirement**  
A compatible application MUST be able to verify the Identity Document’s association with its stated Relay Identifier, its integrity, the authority of its signer and its succession from the previous valid document.

**Classification**  
Document integrity; authority verification; succession.

**Notes**  
The source specifies four verification properties. It does not prescribe the cryptographic or data formats used to establish them.

---

## REM-01 / IREM-0019 — Identity Document discovery

**Source**  
Section 6.4: “Applications must have a defined method for locating the current valid Identity Document. The discovery system must not rely permanently on the current Relay Provider.”

**Requirement**  
Applications MUST have a defined method for locating the current valid Identity Document, and that discovery method MUST NOT depend permanently on the current Relay Provider.

**Classification**  
Discovery; provider independence; current state.

**Notes**  
The source requires a defined method and provider independence. It does not specify a particular discovery mechanism.

---

## REM-01 / IREM-0020 — Historical Identity Document traceability

**Source**  
Section 6.5: “The protocol should retain enough information to verify the sequence of Identity Document changes.”

**Requirement**  
The protocol SHOULD retain enough information to verify the sequence of Identity Document changes and establish that the current document follows an authorised chain of updates.

**Classification**  
Historical integrity; document succession.

**Notes**  
The source expressly says this does not require every document to remain publicly available forever. Do not convert that qualification into a public-retention requirement.

---

## REM-01 / IREM-0021 — Controller role

**Source**  
Section 7: “The Controller is the person, organisation or authorised authority capable of making changes to the Relay Identity.”

**Requirement**  
The Controller is the person, organisation or authorised authority capable of making changes to the Relay Identity.

**Classification**  
Role definition; identity authority.

**Notes**  
The following single-human example is introduced as the simplest case. It does not limit Controller structure to one human.

---

## REM-01 / IREM-0022 — Non-single-user controller model

**Source**  
Sections 7, 7.1 and 7.2: The protocol “should also allow” several kinds of managed identities; the Controller “is not necessarily a single database user”; and the data model “must not assume that all identities are permanently controlled by one login account.”

**Requirement**  
The protocol SHOULD allow identities controlled by multiple authorised representatives, guardians, estates, brands, teams or delegated automated agents. The Controller MUST be modelled as a role rather than assumed to be one database user or one permanently controlling login account.

**Classification**  
Controller model; multi-party authority; organisational control.

**Notes**  
The source distinguishes a SHOULD-level allowance for varied controller arrangements from a MUST-level prohibition on assuming one permanent login account. The threshold examples are illustrative; the exact multi-controller model may be limited in v0.1.

---

## REM-01 / IREM-0023 — Authentication and identity authority separation

**Source**  
Section 8: “The protocol must distinguish between authentication, which proves that someone may use a session, and identity authority, which permits changes to the identity itself.”

**Requirement**  
The protocol MUST distinguish session authentication from authority to change a Relay Identity.

**Classification**  
Authentication; authority separation.

**Notes**  
The examples of operations a normal application session may allow or may not authorise are examples. This entry does not independently assign authority for migration, key rotation, recovery, transfer or deletion.

---

## REM-01 / IREM-0024 — Migration authority example

**Source**  
Section 8: “A user signing into an application does not necessarily gain authority to: migrate the identity.”

**Requirement**  
**Non-normative model example.** Signing into an application does not, by itself, demonstrate that the user has authority to migrate the identity.

**Classification**  
Non-normative authority example; migration.

**Notes**  
This is one example in a list illustrating the distinction between authentication and identity authority. It does not itself establish a complete migration-authorisation rule.

---

## REM-01 / IREM-0025 — Root-key authority example

**Source**  
Section 8: “A user signing into an application does not necessarily gain authority to: rotate root keys.”

**Requirement**  
**Non-normative model example.** Signing into an application does not, by itself, demonstrate authority to rotate root keys.

**Classification**  
Non-normative authority example; key management.

**Notes**  
The example must not be promoted into a standalone rule beyond the general authentication and identity-authority distinction in IREM-0023.

---

## REM-01 / IREM-0026 — Recovery-settings authority example

**Source**  
Section 8: “A user signing into an application does not necessarily gain authority to: change recovery settings.”

**Requirement**  
**Non-normative model example.** Signing into an application does not, by itself, demonstrate authority to change recovery settings.

**Classification**  
Non-normative authority example; recovery.

**Notes**  
This is illustrative and does not prescribe the recovery-authority model.

---

## REM-01 / IREM-0027 — Transfer-of-control authority example

**Source**  
Section 8: “A user signing into an application does not necessarily gain authority to: transfer control.”

**Requirement**  
**Non-normative model example.** Signing into an application does not, by itself, demonstrate authority to transfer identity control.

**Classification**  
Non-normative authority example; identity control.

**Notes**  
This is illustrative and does not define the conditions for an identity transfer.

---

## REM-01 / IREM-0028 — Repository-deletion authority example

**Source**  
Section 8: “A user signing into an application does not necessarily gain authority to: delete the repository.”

**Requirement**  
**Non-normative model example.** Signing into an application does not, by itself, demonstrate authority to delete the repository.

**Classification**  
Non-normative authority example; repository lifecycle.

**Notes**  
This example is retained for traceability. The source does not define repository deletion authority here.

---

## REM-01 / IREM-0029 — Stronger verification for high-authority operations

**Source**  
Section 8: “High-authority operations should require stronger verification.”

**Requirement**  
High-authority operations SHOULD require stronger verification.

**Classification**  
Authority assurance; verification strength.

**Notes**  
The source uses SHOULD. It does not enumerate all high-authority operations or define a verification-strength scale.

---

## REM-01 / IREM-0030 — Signing keys

**Source**  
Sections 9.1 and 9.5: “Signing keys authorise ordinary records and repository commits” and “may be rotated without changing the Relay Identifier.”

**Requirement**  
Signing keys authorise ordinary records and Repository commits. Their rotation MUST NOT change the Relay Identifier.

**Classification**  
Signing authority; key lifecycle; identity continuity.

**Notes**  
The source permits key rotation while preserving identity continuity. It does not state that signing keys are the only means by which records or commits may be authorised.

---

## REM-01 / IREM-0031 — Authentication keys

**Source**  
Section 9.2: “Authentication keys allow a person or device to establish a session” and “do not necessarily have authority to alter the Identity Document.”

**Requirement**  
Authentication keys may allow a person or device to establish a session; possession of an authentication key MUST NOT be presumed, by itself, to confer authority to alter the Identity Document.

**Classification**  
Authentication; key scope; authority separation.

**Notes**  
The source’s “do not necessarily” qualification is preserved as a limit on inference. The associated passkey, registered-device, hardware-key and mobile-credential examples are illustrative.

---

## REM-01 / IREM-0032 — Recovery-key separation

**Source**  
Section 9.3: “Recovery authority should be separated from everyday signing authority.”

**Requirement**  
Recovery authority SHOULD be separated from everyday signing authority.

**Classification**  
Recovery; key separation.

**Notes**  
The source uses SHOULD rather than MUST.

---

## REM-01 / IREM-0033 — Delegated application keys

**Source**  
Section 9.4: “An application may receive a limited delegated capability. Such a key may permit the application to perform only specific actions. It must not become a general identity key.”

**Requirement**  
An application MAY receive a key with limited delegated capabilities. Such a key MUST NOT become a general identity key.

**Classification**  
Delegation; application authority; capability limitation.

**Notes**  
The example permissions, record type and expiry date are illustrative, not a required capability schema.

---

## REM-01 / IREM-0034 — Adding keys

**Source**  
Section 9.5: “The protocol must support adding a new key.”

**Requirement**  
The protocol MUST support adding a new key.

**Classification**  
Key lifecycle; extensibility.

**Notes**  
The source does not specify the authorisation procedure for adding a key in this section.

---

## REM-01 / IREM-0035 — Retiring keys

**Source**  
Section 9.5: “The protocol must support retiring an old key.”

**Requirement**  
The protocol MUST support retiring an old key.

**Classification**  
Key lifecycle; retirement.

---

## REM-01 / IREM-0036 — Revoking compromised keys

**Source**  
Section 9.5: “The protocol must support revoking a compromised key.”

**Requirement**  
The protocol MUST support revoking a compromised key.

**Classification**  
Key lifecycle; compromise response.

---

## REM-01 / IREM-0037 — Key validity history

**Source**  
Section 9.5: “The protocol must support recording when a key became valid” and “recording when a key ceased to be valid.”

**Requirement**  
The protocol MUST support recording when a key became valid and when it ceased to be valid.

**Classification**  
Key lifecycle; historical verification.

**Notes**  
The source requires sufficient validity-period information to distinguish key states over time; it does not prescribe a particular timestamp format.

---

## REM-01 / IREM-0038 — Historical signature validation

**Source**  
Section 9.5: “Historical signatures must be validated against the key state that existed when the signature was created.”

**Requirement**  
Historical signatures MUST be validated against the key state that existed when they were created.

**Classification**  
Historical integrity; signature verification; key lifecycle.

---

## REM-01 / IREM-0039 — Replaceable service locations

**Source**  
Section 10: “Service locations are replaceable. Changing a service location must not alter the Relay Identifier.”

**Requirement**  
Service locations MUST be replaceable, and changing a service location MUST NOT alter the Relay Identifier.

**Classification**  
Service discovery; provider independence; identity continuity.

**Notes**  
The list of possible service endpoints in Section 10 is illustrative.

---

## REM-01 / IREM-0040 — Provider migration behaviour

**Source**  
Section 10.1: When a person changes Relay Provider, the Identity Document is updated, new service locations are published, applications discover the new location and the identity remains unchanged. The old provider “may redirect requests temporarily.”

**Requirement**  
During provider migration, the Identity Document is updated, new service locations are published, applications discover the new location and the Relay Identity remains unchanged. The old provider MAY redirect requests temporarily.

**Classification**  
Provider migration; discovery; identity continuity.

**Notes**  
The source gives a migration sequence, not a detailed hand-off protocol. Temporary redirection is explicitly optional.

---

## REM-01 / IREM-0041 — Multiple service providers and provider coupling

**Source**  
Section 10.2: “A Relay Identity may eventually use different providers for different functions.” Relay v0.1 “may begin with one primary provider,” but “the architecture should not permanently bind all services together.”

**Requirement**  
A Relay Identity MAY use different providers for different functions. Relay v0.1 MAY begin with one primary provider, but the architecture SHOULD NOT permanently bind all services to one provider.

**Classification**  
Provider independence; service decomposition; architectural evolution.

**Notes**  
The named functions and four-provider example are illustrative. Preserve the temporal qualification “may eventually” and the explicit v0.1 allowance for one primary provider.

---

## Coverage note

This part accounts for source Sections 6–10 and preserves the source’s distinctions between MUST, SHOULD and MAY, including illustrative authority examples, conditional authority language, possible service endpoints, provisional limits and the optional temporary redirect.
