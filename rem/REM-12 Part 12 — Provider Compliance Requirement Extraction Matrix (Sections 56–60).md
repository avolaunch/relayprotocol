# REM-12 Part 12 — Provider Compliance Requirement Extraction Matrix (Sections 56–60)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 56–60 of `design-notes/12-provider-compliance-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-12 sequence from `REM-12-131`.

---

## Extraction scope

This part covers secure transport, key protection and custody disclosure, key rotation, least privilege and attributable administrative actions.

Requirement identifiers continue at `REM-12-132`.

---

## REM-12-132 — Current secure transport for sensitive communications

**Source**  
Section 56 states that all sensitive Relay service communications must use current secure transport.

**Requirement**  
All sensitive Relay service communications **MUST** use current secure transport.

**Classification**  
Security compliance; sensitive communication; secure transport.

---

## REM-12-133 — Transport-threat protection

**Source**  
Section 56 lists threats against which Providers must protect Relay service communications.

**Requirement**  
A Provider **MUST** protect against:

1. credential interception;
2. callback substitution;
3. replay;
4. session fixation;
5. unauthorised endpoint redirection; and
6. downgrade attacks.

**Classification**  
Security compliance; transport threat; attack protection.

---

## REM-12-134 — Provider key and secret protection

**Source**  
Section 57 lists keys and secrets the Provider must protect.

**Requirement**  
A Provider **MUST** protect:

1. Repository signing keys;
2. Provider signing keys;
3. delegated Application keys;
4. token-signing keys;
5. encryption keys; and
6. recovery-related secrets.

**Classification**  
Security compliance; key protection; recovery secret.

---

## REM-12-135 — Key-custody disclosure

**Source**  
Section 57 lists key-custody characteristics the Provider Manifest or security documentation should describe.

**Requirement**  
The Provider Manifest or Provider security documentation **SHOULD** describe whether keys are:

1. software-held;
2. hardware-backed;
3. user-held; or
4. Provider-held under delegation.

**Classification**  
Security compliance; Provider Manifest; key custody; recommended disclosure.

---

## REM-12-136 — Secure operational-key rotation

**Source**  
Section 58 states that the Provider must support secure rotation of its operational keys.

**Requirement**  
A Provider **MUST** support secure rotation of its operational keys.

**Classification**  
Security compliance; operational key; secure rotation.

---

## REM-12-137 — Key-rotation continuity

**Source**  
Section 58 lists information and properties key rotation must preserve.

**Requirement**  
Operational-key rotation **MUST** preserve:

1. historical verification;
2. Provider Manifest continuity;
3. valid transition periods; and
4. revocation information.

**Classification**  
Security compliance; key rotation; verification continuity.

---

## REM-12-138 — Internal least privilege

**Source**  
Section 59 states that internal Provider systems and personnel should receive only access necessary for their role.

**Requirement**  
Internal Provider systems and personnel **SHOULD** receive only the access necessary for their role.

**Classification**  
Security compliance; internal access; least privilege; recommendation.

---

## REM-12-139 — No automatic high-authority support access

**Source**  
Section 59 lists high-authority capabilities a customer-support account should not automatically possess.

**Requirement**  
A customer-support account **SHOULD NOT** automatically possess:

1. raw private-vault access;
2. root Identity authority;
3. unrestricted Repository signing; or
4. migration authority.

**Classification**  
Security compliance; customer support; high authority; recommendation.

---

## REM-12-140 — Attributable material administrative actions

**Source**  
Section 60 states that material administrative actions affecting a user’s Relay service should be attributable.

**Requirement**  
A material Provider administrative action affecting a user’s Relay service **SHOULD** be attributable.

**Classification**  
Security compliance; administrative action; attribution; recommendation.

---

## REM-12-141 — Internal administrative audit trail

**Source**  
Section 60 states that the Provider should retain an internal audit trail.

**Requirement**  
A Provider **SHOULD** retain an internal audit trail of material administrative actions.

**Classification**  
Security compliance; administrative action; internal audit trail; recommendation.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 56–60; Section 61 and later incident-reporting requirements are excluded.
- No transport protocol, cryptographic suite, key storage technology, rotation interval, organisational role or audit-log retention period is selected.
- Key-custody disclosure, least privilege, support-account restriction, attribution and audit-trail controls retain source-level **SHOULD** strength.
- Section 60’s administrative-action examples remain illustrative rather than exhaustive.

## Numbering verification

- Previous endpoint: `REM-12-131`.
- Current range: `REM-12-132` through `REM-12-141`.
- Ten identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All secure-transport, key-protection, key-rotation, least-privilege, attribution and audit controls remain represented.
- Mandatory key protection remains separate from recommended key-custody disclosure.

## Normative-language verification

- Sensitive communications use current secure transport.
- Provider-controlled keys and recovery secrets receive mandatory protection.
- Rotation preserves historical verification, Manifest continuity, transition periods and revocation information.
- Internal access remains role-necessary and support access is not automatically elevated.
- Material administrative actions remain attributable and auditable at source-level recommendation strength.

## Non-normative verification

- Provider suspension, legal restriction, manual Record removal, migration override, recovery intervention and account-access reset remain non-normative examples of material administrative actions.
- No illustrative cryptographic, staffing or audit implementation has been introduced.

## Editorial verification

- Relay service, Repository, Provider, Application, Provider Manifest, Identity and Record terminology follows established capitalisation.
- “Current,” “necessary for their role,” “automatically,” “material” and “internal” qualifications remain intact.
- No unsupported mandatory hardware-key, access-control or audit-retention requirement has been added.
