# REM-01 Part 4 — Identity Requirement Extraction Matrix (Sections 16–20)

## Document status

**Status:** Reconstructed legacy extraction draft  
**Source model:** `design-notes/01-identity-model.md`  
**Source coverage:** Sections 16–20  
**Historical extraction identifiers:** `IREM-0061` through `IREM-0069`  
**Review status:** Extraction review required before EA-05-01 traceability is treated as verified

---

## REM-01 / IREM-0061 — Provider suspension boundary

**Source**  
Section 16: “A Relay Provider may suspend hosting for legal, security or contractual reasons. However, the provider is suspending its service, not claiming ownership over the identity.”

**Requirement**  
A Relay Provider MAY suspend hosting for legal, security or contractual reasons. Such a suspension concerns the provider’s service and MUST NOT be treated as the provider claiming ownership over the Relay Identity.

**Classification**  
Provider service; identity ownership boundary.

**Notes**  
The permission to suspend service does not establish authority to terminate or own the underlying identity.

---

## REM-01 / IREM-0062 — Conditional provider assistance

**Source**  
Section 16: “Where legally permissible, the provider should allow” repository export, migration to another provider, access to recovery information and retrieval of lawful records.

**Requirement**  
Where legally permissible, a provider SHOULD allow repository export, migration to another provider, access to recovery information and retrieval of lawful records.

**Classification**  
Provider obligations; portability; recovery access.

**Notes**  
The legal-permissibility qualification and SHOULD strength are preserved. The list is not converted into an unconditional obligation.

---

## REM-01 / IREM-0063 — Hosting does not establish identity ownership

**Source**  
Section 16, read with Invariant 5 in Section 18: a provider suspends its service rather than claiming ownership; “A provider cannot become the permanent owner of an identity merely because it hosts the repository.”

**Requirement**  
Hosting the repository MUST NOT, by itself, make a Relay Provider the permanent owner of the Relay Identity.

**Classification**  
Provider independence; identity ownership; hosting boundary.

**Notes**  
The source uses “owner” in the model’s constitutional sense. This entry does not make a claim about legal ownership under external law.

---

## REM-01 / IREM-0064 — Identity metadata export

**Source**  
Section 17: “Export identity metadata.”

**Requirement**  
A compliant Relay v0.1 implementation MUST support export of identity metadata.

**Classification**  
Portability; identity export.

**Notes**  
Section 16 separately says that, where legally permissible, a provider SHOULD allow repository export. Keep that conditional provider obligation distinct from this required implementation operation.

---

## REM-01 / IREM-0065 — Provider migration support

**Source**  
Section 17: “Migrate provider.”

**Requirement**  
A compliant Relay v0.1 implementation MUST support provider migration.

**Classification**  
Provider independence; portability; v0.1 operation.

**Notes**  
The operation’s detailed continuity conditions are specified in earlier source entries. This entry records its inclusion in the required v0.1 operation set.

---

## REM-01 / IREM-0066 — Recovery information access

**Source**  
Section 16: “Where legally permissible, the provider should allow” access to recovery information.

**Requirement**  
Where legally permissible, a provider SHOULD allow access to recovery information.

**Classification**  
Provider obligations; recovery; portability.

**Notes**  
The legal-permissibility qualification and SHOULD strength are preserved.

---

## REM-01 / IREM-0067 — Retrieval of lawful records

**Source**  
Section 16: “Where legally permissible, the provider should allow” retrieval of lawful records.

**Requirement**  
Where legally permissible, a provider SHOULD allow retrieval of lawful records.

**Classification**  
Provider obligations; record access; legal qualification.

**Notes**  
The source does not define the meaning of “lawful records” here. Preserve the qualification and avoid adding a broader access right.

---

## REM-01 / IREM-0068 — Identity, service, application and moderation state separation

**Source**  
Section 16 requires distinction between provider suspension, application blocking, community moderation and protocol-level identity termination. Section 15 also states that provider suspension must not automatically terminate the underlying identity and that identity states must not be conflated with an application moderation decision.

**Requirement**  
The protocol MUST distinguish provider suspension, application blocking, community moderation and protocol-level identity termination. Provider suspension MUST NOT automatically terminate the underlying Relay Identity.

**Classification**  
State separation; provider boundary; moderation boundary.

**Notes**  
The source distinguishes conditions that may coexist but have different authority and consequences. It does not prescribe a particular status vocabulary beyond the states named in Section 15.

---

## REM-01 / IREM-0069 — Identity continuity compliance scenario

**Source**  
Section 19 says a basic identity implementation “should pass” a scenario involving a handle update, key rotation, provider migration and application replacement without breaking continuity.

**Requirement**  
A basic identity implementation SHOULD demonstrate that handle update, key rotation, provider migration and application replacement can occur without breaking Relay Identity continuity.

**Classification**  
Compliance scenario; identity continuity.

**Notes**  
The source uses SHOULD. The sample identifier, handle, provider and applications are illustrative. The scenario is a continuity check, not a new specification of the detailed operations.

---

## Coverage note

This part accounts for source Sections 16–20. Section 17 also lists the required v0.1 operations for identity creation and resolution; current-document reading and verification; service-location updates; key addition, revocation and rotation; handle addition, removal and verification; recovery initiation and completion; identity-metadata export; and provider migration. Detailed operations are accounted for in their corresponding source entries across REM-01, with export and migration identified above. Section 18 repeats invariants already captured by the underlying entries and must be cross-checked without promoting duplicates. Section 20’s questions about identifier format, discovery, recovery authority, provider disappearance, handle conflicts, organisational control and transfer remain open and non-normative. The compliance scenario retains its SHOULD strength.
