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

## REM-01 / IREM-0064 — Required v0.1 identity operations

**Source**  
Section 17: “A compliant Relay v0.1 implementation must support” identity creation, resolution, current Identity Document reading and verification, service-location updates, key and handle operations, recovery initiation and completion, identity-metadata export and provider migration.

**Requirement**  
A compliant Relay v0.1 implementation MUST support the listed identity operations: create and resolve an identity; read and verify its current Identity Document; update service locations; add, revoke and rotate keys; add, remove and verify handles; initiate and complete recovery; export identity metadata; and migrate providers.

**Classification**  
v0.1 implementation capability; interoperability; lifecycle.

**Notes**  
This is an aggregate minimum-operation list. Detailed behaviour is addressed by the corresponding source entries elsewhere in REM-01. Do not infer support for identity transfer or permanent termination from this list.

---

## REM-01 / IREM-0065 — Identity transfer and permanent termination remain provisional

**Source**  
Section 17: “Identity transfer and permanent termination may remain provisional until their security models are more fully defined.”

**Requirement**  
Identity transfer and permanent termination MAY remain provisional until their security models are more fully defined.

**Classification**  
Provisional v0.1 scope; open security design.

**Notes**  
The source does not mandate implementation of these operations in v0.1. Preserve the conditional “may remain provisional.”

---

## REM-01 / IREM-0066 — Identity invariants

**Source**  
Section 18 lists invariants concerning handle, provider and key changes; application and provider authority; historical attribution; handle reassignment; recovery continuity; provider suspension; and the distinction between high-authority identity operations and ordinary application actions.

**Requirement**  
The Section 18 invariants restate controlling identity constraints and MUST remain true across compliant identity operations.

**Classification**  
Invariant summary; continuity; authority separation.

**Notes**  
These invariants largely restate requirements extracted from earlier source sections. They are retained here for traceability and are not automatically treated as additional behaviours or as permission to strengthen the earlier source wording. Each invariant must be cross-checked against its underlying source entry during review.

---

## REM-01 / IREM-0067 — Open identity design questions

**Source**  
Section 20 lists unresolved questions about identifier format, Identity Document discovery, recovery authority, provider disappearance, handle conflicts, organisational control and identity transfer.

**Requirement**  
**Non-normative open design issues.** The listed identity questions remain unresolved and are not requirements to select a particular identifier, discovery, recovery, conflict-resolution, multi-controller or transfer design.

**Classification**  
Open design issues; non-normative.

**Notes**  
These questions must remain visible as unresolved. They must not be converted into mandatory design decisions by catalogue generation.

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

This part accounts for source Sections 16–20. The Section 18 invariants are explicitly treated as a summary and cross-reference set; the open questions in Section 20 remain non-normative; the compliance scenario retains its SHOULD strength.
