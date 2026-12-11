# EA-05-12 — Provider Compliance Requirements Catalogue

## Part 12 — Transport, Key and Administrative Security

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Provider Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part consolidates the verified Provider Compliance requirements for transport, key and administrative security.

The authoritative design source remains `design-notes/12-provider-compliance-model.md`.

---

# 2. Scope

This part covers Sections 56–60 and `REM-12-132–141`. The next source section is deferred.

---

# 3. Requirements

---

## REL-PRV-128

### Title

Current secure transport for sensitive communications

**Level:** Security

**Normative Keyword:** **MUST**

### Statement

All sensitive Relay service communications **MUST** use current secure transport.

### Rationale

This requirement preserves current secure transport, protected operational authority, rotation continuity, least privilege and attributable administration.

### Source

- REM-12-132
- `design-notes/12-provider-compliance-model.md`, Sections 56–60

### Related Invariants

- CI-02
- CI-06
- CI-08

---

## REL-PRV-129

### Title

Transport-threat protection

**Level:** Security

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** protect against:

1. credential interception;
2. callback substitution;
3. replay;
4. session fixation;
5. unauthorised endpoint redirection; and
6. downgrade attacks.

### Rationale

This requirement preserves current secure transport, protected operational authority, rotation continuity, least privilege and attributable administration.

### Source

- REM-12-133
- `design-notes/12-provider-compliance-model.md`, Sections 56–60

### Related Invariants

- CI-02
- CI-06
- CI-08

---

## REL-PRV-130

### Title

Provider key and secret protection

**Level:** Security

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** protect:

1. Repository signing keys;
2. Provider signing keys;
3. delegated Application keys;
4. token-signing keys;
5. encryption keys; and
6. recovery-related secrets.

### Rationale

This requirement preserves current secure transport, protected operational authority, rotation continuity, least privilege and attributable administration.

### Source

- REM-12-134
- `design-notes/12-provider-compliance-model.md`, Sections 56–60

### Related Invariants

- CI-02
- CI-06
- CI-08

---

## REL-PRV-131

### Title

Key-custody disclosure

**Level:** Security

**Normative Keyword:** **SHOULD**

### Statement

The Provider Manifest or Provider security documentation **SHOULD** describe whether keys are:

1. software-held;
2. hardware-backed;
3. user-held; or
4. Provider-held under delegation.

### Rationale

This requirement preserves current secure transport, protected operational authority, rotation continuity, least privilege and attributable administration.

### Source

- REM-12-135
- `design-notes/12-provider-compliance-model.md`, Sections 56–60

### Related Invariants

- CI-02
- CI-06
- CI-08

---

## REL-PRV-132

### Title

Secure operational-key rotation

**Level:** Security

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** support secure rotation of its operational keys.

### Rationale

This requirement preserves current secure transport, protected operational authority, rotation continuity, least privilege and attributable administration.

### Source

- REM-12-136
- `design-notes/12-provider-compliance-model.md`, Sections 56–60

### Related Invariants

- CI-02
- CI-06
- CI-08

---

## REL-PRV-133

### Title

Key-rotation continuity

**Level:** Security

**Normative Keyword:** **MUST**

### Statement

Operational-key rotation **MUST** preserve:

1. historical verification;
2. Provider Manifest continuity;
3. valid transition periods; and
4. revocation information.

### Rationale

This requirement preserves current secure transport, protected operational authority, rotation continuity, least privilege and attributable administration.

### Source

- REM-12-137
- `design-notes/12-provider-compliance-model.md`, Sections 56–60

### Related Invariants

- CI-02
- CI-06
- CI-08

---

## REL-PRV-134

### Title

Internal least privilege

**Level:** Security

**Normative Keyword:** **SHOULD**

### Statement

Internal Provider systems and personnel **SHOULD** receive only the access necessary for their role.

### Rationale

This requirement preserves current secure transport, protected operational authority, rotation continuity, least privilege and attributable administration.

### Source

- REM-12-138
- `design-notes/12-provider-compliance-model.md`, Sections 56–60

### Related Invariants

- CI-02
- CI-06
- CI-08

---

## REL-PRV-135

### Title

No automatic high-authority support access

**Level:** Security

**Normative Keyword:** **SHOULD NOT**

### Statement

A customer-support account **SHOULD NOT** automatically possess:

1. raw private-vault access;
2. root Identity authority;
3. unrestricted Repository signing; or
4. migration authority.

### Rationale

This requirement preserves current secure transport, protected operational authority, rotation continuity, least privilege and attributable administration.

### Source

- REM-12-139
- `design-notes/12-provider-compliance-model.md`, Sections 56–60

### Related Invariants

- CI-02
- CI-06
- CI-08

---

## REL-PRV-136

### Title

Attributable material administrative actions

**Level:** Security

**Normative Keyword:** **SHOULD**

### Statement

A material Provider administrative action affecting a user’s Relay service **SHOULD** be attributable.

### Rationale

This requirement preserves current secure transport, protected operational authority, rotation continuity, least privilege and attributable administration.

### Source

- REM-12-140
- `design-notes/12-provider-compliance-model.md`, Sections 56–60

### Related Invariants

- CI-02
- CI-06
- CI-08

---

## REL-PRV-137

### Title

Internal administrative audit trail

**Level:** Security

**Normative Keyword:** **SHOULD**

### Statement

A Provider **SHOULD** retain an internal audit trail of material administrative actions.

### Rationale

This requirement preserves current secure transport, protected operational authority, rotation continuity, least privilege and attributable administration.

### Source

- REM-12-141
- `design-notes/12-provider-compliance-model.md`, Sections 56–60

### Related Invariants

- CI-02
- CI-06
- CI-08

---

# 4. Non-Normative Material Accounting

Provider suspension, legal restriction, manual Record removal, migration override, recovery intervention and account-access reset remain non-normative examples of material administrative actions.

No example selects an encoding, algorithm, service implementation, organisational structure or legal classification.

---

# 5. Consolidation and Traceability Record

Every identifier in `REM-12-132–141` appears in a Source field. Source lists, qualifications, permissions, recommendations and prohibitions remain represented without unsupported promotion.

---

# 6. Editorial QA

- Coverage: Sections 56–60; `REM-12-132–141`.
- Numbering: `REL-PRV-128–137`.
- Normative entries: 10.
- Normative keyword strength remains source-faithful.
- Source qualifications and exceptions remain attached to the applicable requirements.
- Non-normative examples remain outside ordinary catalogue numbering.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 12 consolidates its source block without resolving open design choices or importing later sections.

This part is ready for founder review and later canonical assembly.
