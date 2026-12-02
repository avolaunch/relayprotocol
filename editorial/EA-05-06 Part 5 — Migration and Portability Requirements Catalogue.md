# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 5 — Migration Authorisation and Authority-Attack Resistance

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the strength and source of migration authorisation and prevents application, session, account or hosting control from being escalated into migration authority.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Sections 14–15 and verified REM-06 entries `REM-06-101` through `REM-06-112`.

The enhanced-authorisation mechanism list is accounted for as non-normative. Section 16 and later export requirements are deferred.

---

# 3. Requirements

---

## REL-MIG-084

### Title

Stronger Authorisation Than Ordinary Content Actions

**Level:** Authority

**Normative Keyword:** **MUST**

### Statement

Migration authorisation **MUST** be stronger than the authorisation required for ordinary content actions.

### Rationale

Migration can transfer control of a persistent identity and therefore requires a stronger authority boundary than routine content operations.

### Source

- REM-06-101
- `design-notes/06-migration-and-portability-model.md`, Section 14

### Related Invariants

- CI-02
- CI-06
- AI-04

---

## REL-MIG-085

### Title

Combination Of Enhanced Authorisation Controls

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

The protocol **SHOULD** require an appropriate combination of enhanced authorisation controls for migration.

### Rationale

Combining appropriate controls reduces dependence on any single compromised credential while allowing implementations to adapt to their security model.

### Source

- REM-06-102
- `design-notes/06-migration-and-portability-model.md`, Section 14

### Related Invariants

- CI-02
- CI-06
- AI-04

---

## REL-MIG-086

### Title

Risk- And Sensitivity-dependent Authorisation

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

The exact migration-authorisation requirement **MAY** vary according to risk and repository sensitivity.

### Rationale

Risk- and sensitivity-dependent controls allow proportionate protection without weakening the high-authority migration boundary.

### Source

- REM-06-104
- `design-notes/06-migration-and-portability-model.md`, Section 14

### Related Invariants

- CI-02
- CI-06
- AI-04

---

## REL-MIG-087

### Title

Normal Application Token Is Insufficient

**Level:** Authority

**Normative Keyword:** **MUST NOT**

### Statement

A normal application access token **MUST NOT**, by itself, be sufficient to authorise migration.

### Rationale

An ordinary application token represents delegated application access, not authority to transfer the Identity or repository to another Provider.

### Source

- REM-06-105
- `design-notes/06-migration-and-portability-model.md`, Section 14

### Related Invariants

- CI-02
- CI-06
- AI-04

---

## REL-MIG-088

### Title

Active-session Control Is Insufficient

**Level:** Authority

**Normative Keyword:** **MUST NOT**

### Statement

A provider, application or attacker **MUST NOT** be able to migrate an identity merely by controlling an active session.

### Rationale

An active session may be stolen or delegated and therefore cannot establish migration authority by itself.

### Source

- REM-06-106
- `design-notes/06-migration-and-portability-model.md`, Section 15

### Related Invariants

- CI-02
- CI-06
- AI-04

---

## REL-MIG-089

### Title

Email-account Control Is Insufficient

**Level:** Authority

**Normative Keyword:** **MUST NOT**

### Statement

A provider, application or attacker **MUST NOT** be able to migrate an identity merely by controlling an email account.

### Rationale

Email control is external and potentially recoverable by a third party; it cannot independently authorize transfer of Relay authority.

### Source

- REM-06-107
- `design-notes/06-migration-and-portability-model.md`, Section 15

### Related Invariants

- CI-02
- CI-06
- AI-04

---

## REL-MIG-090

### Title

Handle Control Is Insufficient

**Level:** Authority

**Normative Keyword:** **MUST NOT**

### Statement

A provider, application or attacker **MUST NOT** be able to migrate an identity merely by controlling a handle.

### Rationale

A handle is a discovery label rather than a sufficient proof of Controller authority.

### Source

- REM-06-108
- `design-notes/06-migration-and-portability-model.md`, Section 15

### Related Invariants

- CI-02
- CI-06
- AI-04

---

## REL-MIG-091

### Title

Domain Control Is Insufficient

**Level:** Authority

**Normative Keyword:** **MUST NOT**

### Statement

A provider, application or attacker **MUST NOT** be able to migrate an identity merely by controlling a domain.

### Rationale

Domain control may support verification but is not equivalent to authority under the Relay Identity control model.

### Source

- REM-06-109
- `design-notes/06-migration-and-portability-model.md`, Section 15

### Related Invariants

- CI-02
- CI-06
- AI-04

---

## REL-MIG-092

### Title

Content-creation Grant Is Insufficient

**Level:** Authority

**Normative Keyword:** **MUST NOT**

### Statement

A provider, application or attacker **MUST NOT** be able to migrate an identity merely by controlling a content-creation grant.

### Rationale

A content-creation grant is purpose-limited and cannot be expanded into authority to migrate the Identity.

### Source

- REM-06-110
- `design-notes/06-migration-and-portability-model.md`, Section 15

### Related Invariants

- CI-02
- CI-06
- AI-04

---

## REL-MIG-093

### Title

Hosting-account Control Is Insufficient

**Level:** Authority

**Normative Keyword:** **MUST NOT**

### Statement

A provider, application or attacker **MUST NOT** be able to migrate an identity merely by controlling the current hosting account.

### Rationale

Current hosting-account control belongs to the service relationship and cannot independently override the Relay Identity control model.

### Source

- REM-06-111
- `design-notes/06-migration-and-portability-model.md`, Section 15

### Related Invariants

- CI-02
- CI-06
- AI-04

---

## REL-MIG-094

### Title

Migration Authority Derives From The Identity Control Model

**Level:** Authority

**Normative Keyword:** **MUST**

### Statement

Migration authority **MUST** derive from the Relay Identity’s defined control model.

### Rationale

Deriving migration authority from the defined Identity control model preserves Controller authority across Provider and application boundaries.

### Source

- REM-06-112
- `design-notes/06-migration-and-portability-model.md`, Section 15

### Related Invariants

- CI-02
- CI-06
- CI-11

---

# 4. Non-Normative Accounting

## REM-06-103 — Enhanced-authorisation mechanisms

The listed passkey, signing-key, Recovery Authority, secondary-device, time-delay and recovery-code mechanisms remain a **non-normative example**. They generate no `REL-MIG` identifier and do not prescribe a single mandatory authentication stack.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-101`–`REM-06-112`.
- All twelve entries are represented or explicitly accounted for.
- Section 16 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-083`.
- Current range: `REL-MIG-084`–`REL-MIG-094`.
- Numbering is continuous and unique.

### Normative-strength verification

- Stronger-than-ordinary authorisation remains mandatory.
- Combined enhanced controls retain `SHOULD`.
- Risk-dependent variation retains `MAY`.
- All insufficient-authority cases retain `MUST NOT`.
- The Identity control model remains the mandatory source of migration authority.
- Example mechanisms remain non-normative.

### Traceability verification

Every normative requirement cites its verified REM entry and authoritative source section. No example mechanism has been promoted into a mandatory implementation choice.

---

# Editorial Review Notes

Part 5 protects migration from authority escalation: application tokens, sessions, email, handles, domains, content grants and hosting accounts cannot independently move a Relay Identity.

This part is ready for founder review and later canonical assembly.
