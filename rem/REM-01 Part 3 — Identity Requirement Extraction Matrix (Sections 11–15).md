# REM-01 Part 3 — Identity Requirement Extraction Matrix (Sections 11–15)

## Document status

**Status:** Reconstructed legacy extraction draft  
**Source model:** `design-notes/01-identity-model.md`  
**Source coverage:** Sections 11–15  
**Historical extraction identifiers:** `IREM-0042` through `IREM-0060`  
**Review status:** Extraction review required before EA-05-01 traceability is treated as verified

---

## REM-01 / IREM-0042 — Identity creation outputs

**Source**  
Section 11: “Creating a Relay Identity should produce” a Relay Identifier, initial Identity Document, at least one valid identity authority, recovery configuration, repository location and signed initial identity event.

**Requirement**  
Creating a Relay Identity SHOULD produce all six listed outputs: a Relay Identifier, initial Identity Document, at least one valid identity authority, recovery configuration, repository location and signed initial identity event.

**Classification**  
Identity creation; initial state; authority.

**Notes**  
The source uses SHOULD. The six outputs are listed as the expected creation result and must remain together in traceability.

---

## REM-01 / IREM-0043 — Initial trust

**Source**  
Section 11.1: “The initial Identity Document establishes the first recognised authority for the identity. That document becomes the root from which future authorised changes are verified.”

**Requirement**  
The initial Identity Document establishes the first recognised authority for the Relay Identity and MUST serve as the basis for verifying later authorised changes.

**Classification**  
Initial trust; document succession; authority.

**Notes**  
The source defines the initial document’s role. It does not prescribe a specific trust anchor or key format here.

---

## REM-01 / IREM-0044 — Hosted identity creation

**Source**  
Section 11.2: “A Relay Provider may assist with identity creation. However, the provider must not secretly retain exclusive authority that prevents the person from migrating.”

**Requirement**  
A Relay Provider MAY assist with identity creation, but MUST NOT secretly retain exclusive authority that prevents the person from migrating.

**Classification**  
Hosted creation; provider independence; migration authority.

**Notes**  
The permission to assist and the prohibition on hidden exclusive authority are distinct parts of the source statement.

---

## REM-01 / IREM-0045 — Self-hosted and hosted rule parity

**Source**  
Section 11.3: “A technically capable person or organisation may create and host a Relay Identity independently. A self-hosted identity and a commercially hosted identity must use the same protocol-level rules.”

**Requirement**  
A technically capable person or organisation MAY create and host a Relay Identity independently. Self-hosted and commercially hosted identities MUST use the same protocol-level rules.

**Classification**  
Self-hosting; implementation neutrality; interoperability.

---

## REM-01 / IREM-0046 — Recovery as a protocol requirement

**Source**  
Section 12: “Recovery is a core protocol requirement, not an optional hosting feature.”

**Requirement**  
Identity recovery MUST be treated as a core protocol requirement rather than an optional hosting feature.

**Classification**  
Recovery; protocol capability.

**Notes**  
The recovery methods listed in Section 12 are possible approaches, not required methods.

---

## REM-01 / IREM-0047 — Recovery continuity

**Source**  
Section 12.1: “A successful recovery operation restores control over the existing Relay Identifier. It must not create a replacement identity and merely copy visible data.”

**Requirement**  
A successful recovery MUST restore control over the existing Relay Identifier and MUST NOT replace the identity with a new identity that merely copies its visible data.

**Classification**  
Recovery; identity continuity; replacement prevention.

---

## REM-01 / IREM-0048 — Recovery event record

**Source**  
Section 12.2: “A successful recovery should create a signed or otherwise verifiable identity event” indicating that recovery occurred, which authority approved it, which keys were replaced or revoked, and when the change became effective.

**Requirement**  
A successful recovery SHOULD create a signed or otherwise verifiable identity event recording that recovery occurred, the approving authority, the keys replaced or revoked and the effective time.

**Classification**  
Recovery auditability; event provenance.

**Notes**  
The source uses SHOULD. Preserve “signed or otherwise verifiable”; do not strengthen it to signed-only.

---

## REM-01 / IREM-0049 — Recovery methods

**Source**  
Section 12 lists recovery codes, secondary passkeys, trusted devices, trusted contacts, provider-assisted identity verification, delayed recovery, multi-party approval and offline recovery keys.

**Requirement**  
**Non-normative model examples.** Possible recovery methods include recovery codes, secondary passkeys, trusted devices, trusted contacts, provider-assisted verification, delayed recovery, multi-party approval and offline recovery keys.

**Classification**  
Non-normative examples; recovery mechanisms.

**Notes**  
The source says a practical recovery system “may use one or more” of these methods. It does not require any particular method or the complete list.

---

## REM-01 / IREM-0050 — Recovery process distinction

**Source**  
Section 12.3: “Relay implementations must therefore distinguish clearly between ordinary authentication recovery, identity-authority recovery and provider-account recovery. These are not necessarily the same process.”

**Requirement**  
Relay implementations MUST distinguish ordinary authentication recovery, identity-authority recovery and provider-account recovery. These processes MUST NOT be presumed to be the same.

**Classification**  
Recovery; authority separation; provider-account boundary.

**Notes**  
The source’s qualification “not necessarily” is preserved as a limit on equivalence; the required distinction is explicit.

---

## REM-01 / IREM-0051 — Explicit identity transfer

**Source**  
Section 13: “The protocol may permit a Relay Identity to be transferred to another controller” and “Transfer must be explicit and verifiable.”

**Requirement**  
The protocol MAY permit transfer of a Relay Identity to another Controller. Any such transfer MUST be explicit and verifiable.

**Classification**  
Controller change; transfer; authority.

**Notes**  
The source permits transfer but requires explicit and verifiable execution if supported.

---

## REM-01 / IREM-0052 — Provider-account sale is not identity transfer

**Source**  
Section 13: Transfer “must not occur merely because a provider account was sold.”

**Requirement**  
A Relay Identity MUST NOT be treated as transferred merely because a provider account was sold.

**Classification**  
Transfer conditions; provider independence.

**Notes**  
This is one item in a non-exhaustive list of events that do not, by themselves, establish transfer.

---

## REM-01 / IREM-0053 — Domain expiry is not identity transfer

**Source**  
Section 13: Transfer “must not occur merely because a domain expired.”

**Requirement**  
A Relay Identity MUST NOT be treated as transferred merely because a domain expired.

**Classification**  
Transfer conditions; handle and domain separation.

---

## REM-01 / IREM-0054 — Email change is not identity transfer

**Source**  
Section 13: Transfer “must not occur merely because an email address changed.”

**Requirement**  
A Relay Identity MUST NOT be treated as transferred merely because an email address changed.

**Classification**  
Transfer conditions; authentication and contact information.

---

## REM-01 / IREM-0055 — Username reassignment is not identity transfer

**Source**  
Section 13: Transfer “must not occur merely because a username was reassigned.”

**Requirement**  
A Relay Identity MUST NOT be treated as transferred merely because a username was reassigned.

**Classification**  
Transfer conditions; handle reassignment; identity continuity.

---

## REM-01 / IREM-0056 — Transfer design remains open

**Source**  
Section 13: “The transfer rules require further design and may be restricted in v0.1.”

**Requirement**  
**Open design status.** The transfer rules require further design, and support for transfer may be restricted in v0.1.

**Classification**  
Open design issue; provisional scope.

**Notes**  
This entry records unresolved scope and must not be converted into a complete transfer procedure or an unconditional v0.1 capability.

---

## REM-01 / IREM-0057 — Identity deletion scope

**Source**  
Section 14: “Deleting a Relay Identity is not equivalent to deleting a provider account.” The deletion process “must define what happens to” the Identity Document, repository, public and private records, relationships, application permissions, credentials, historical signatures and identifiers referenced by others.

**Requirement**  
The protocol’s identity-deletion process MUST define the treatment of the listed identity, repository, record, relationship, permission, credential, signature and reference state. Deleting a Relay Identity MUST NOT be treated as equivalent to deleting a provider account.

**Classification**  
Deletion; lifecycle; historical references; provider boundary.

**Notes**  
The source requires that treatment be defined but does not itself decide the retention or erasure outcome for each item.

---

## REM-01 / IREM-0058 — Identifier non-reassignment

**Source**  
Section 14: “A Relay Identifier should not later be reassigned to another entity.”

**Requirement**  
A Relay Identifier SHOULD NOT later be reassigned to another entity.

**Classification**  
Identifier permanence; termination; historical integrity.

**Notes**  
The source uses SHOULD, not MUST.

---

## REM-01 / IREM-0059 — Deletion states and unresolved deletion model

**Source**  
Section 14: The protocol “may support” a deactivated or terminated identity state rather than pretending all historical references can disappear. “The exact deletion model will be defined after the repository and relationship models are complete.”

**Requirement**  
The protocol MAY support deactivated or terminated identity states. The exact deletion model remains deferred until the Repository and Relationship models are complete.

**Classification**  
Possible lifecycle states; open design issue; deferred dependency.

**Notes**  
The source does not select between the listed states or resolve the deletion model. Preserve the stated dependency.

---

## REM-01 / IREM-0060 — Identity states

**Source**  
Section 15 lists Active, Migrating, Recovery pending, Suspended, Deactivated and Terminated states, with descriptions of each state.

**Requirement**  
The source defines six possible Relay Identity states: Active, Migrating, Recovery pending, Suspended, Deactivated and Terminated.

**Classification**  
Identity lifecycle; state model.

**Notes**  
The listed descriptions are part of the source model and should be preserved during catalogue treatment. The source expressly requires that provider suspension not automatically terminate the underlying identity and that these identity/service states not be conflated with an application's moderation decision. Further treatment of those boundaries continues in the following source section.

---

## Coverage note

This part accounts for source Sections 11–15. It preserves the SHOULD-level creation and recovery-event statements, the possible recovery methods, unresolved transfer and deletion design, the SHOULD-level identifier non-reassignment rule and the six named lifecycle states.
