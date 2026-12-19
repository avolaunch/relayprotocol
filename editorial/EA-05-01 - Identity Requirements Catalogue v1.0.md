# EA-05-01 — Identity Requirements Catalogue
## Part 1 — Identity Foundations (v2)

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Identity  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the constitutional foundations of Relay Identity.

It establishes the immutable principles upon which all subsequent Identity requirements are based. Every requirement in later parts of the Identity Requirements Catalogue shall be interpreted consistently with these constitutional foundations.

---

# 2. Scope

This part defines normative requirements governing:

- Relay Identity
- Identity persistence
- Identity independence
- Identity continuity
- Constitutional separation between identity and mutable operational attributes

---

# 3. Requirements

## REL-ID-001

### Title
Relay Identity Persistence

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement
A Relay Identity **MUST** remain the same identity throughout its lifetime unless explicitly replaced through a protocol-defined identity transfer mechanism.

### Rationale
Persistent identity is the constitutional basis for long-term ownership, authority and continuity.

### Source
REM-01 — IREM-0002

### Related Invariants
- CI-01
- CI-03

---

## REL-ID-002

### Title
Provider Independence

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement
A Relay Identity **MUST NOT** permanently depend upon a single Relay Provider.

### Rationale
Changing providers must not redefine constitutional identity.

### Source
REM-01 — IREM-0002

### Related Invariants
- CI-03

---

## REL-ID-003

### Title
Application Independence

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement
A Relay Identity **MUST NOT** permanently depend upon a single Relay Application.

### Rationale
Applications consume Relay Identity but do not define it.

### Source
REM-01 — IREM-0002

### Related Invariants
- CI-03

---

## REL-ID-004

### Title
Username Independence

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement
A Relay Identity **MUST NOT** permanently depend upon a username.

### Rationale
Usernames are mutable presentation identifiers rather than constitutional identity.

### Source
REM-01 — IREM-0002

### Related Invariants
- CI-01

---

## REL-ID-005

### Title
Domain Independence

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement
A Relay Identity **MUST NOT** permanently depend upon a domain name.

### Rationale
Domain ownership may change independently of identity ownership.

### Source
REM-01 — IREM-0002

### Related Invariants
- CI-03

---

## REL-ID-006

### Title
Device Independence

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement
A Relay Identity **MUST NOT** permanently depend upon a specific device.

### Rationale
Devices are replaceable implementation artefacts and do not constitute identity.

### Source
REM-01 — IREM-0002

### Related Invariants
- CI-01

---

## REL-ID-007

### Title
Authentication Independence

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement
A Relay Identity **MUST NOT** permanently depend upon a specific authentication mechanism.

### Rationale
Authentication mechanisms may evolve throughout an identity's lifetime without altering the identity itself.

### Source
REM-01 — IREM-0002

### Related Invariants
- CI-01

---

# Editorial Review Notes

This part establishes the constitutional principles that underpin the Identity subsystem. Every subsequent requirement concerning identifiers, handles, documents, controllers, keys, migration, recovery and lifecycle derives from these foundational requirements. These requirements intentionally separate constitutional identity from providers, applications, usernames, domains, devices and authentication methods, ensuring that operational change never redefines the identity itself.


# EA-05-01 — Identity Requirements Catalogue
## Part 2 — Relay Identifier (v2)

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Identity  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the normative requirements governing the Relay Identifier.

The Relay Identifier is the permanent protocol identifier associated with a Relay Identity. It provides stable identification throughout the identity lifecycle irrespective of changes to providers, applications, handles, authentication mechanisms or hosting.

---

# 2. Scope

This part defines normative requirements governing:

- Relay Identifier assignment
- Identifier permanence
- Identifier uniqueness
- Independence from operational changes
- Provider-neutral identifiers

---

# 3. Requirements

## REL-ID-008

### Title
Relay Identifier Assignment

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement
Every Relay Identity **MUST** possess exactly one permanent Relay Identifier.

### Rationale
A stable protocol identifier is required to preserve constitutional identity.

### Source
REM-01 — IREM-0005

### Related Invariants
- CI-01
- CI-05

---

## REL-ID-009

### Title
Identifier Permanence

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement
A Relay Identifier **MUST** remain unchanged throughout the lifetime of its associated Relay Identity.

### Rationale
The identifier represents constitutional identity rather than mutable operational state.

### Source
REM-01 — IREM-0006

### Related Invariants
- CI-01
- CI-05

---

## REL-ID-010

### Title
Username Changes

**Level:** Behavioural

**Normative Keyword:** **MUST NOT**

### Statement
Changing a username **MUST NOT** alter the associated Relay Identifier.

### Rationale
Usernames are presentation-layer identifiers and are not constitutional identity.

### Source
REM-01 — IREM-0006

### Related Invariants
- CI-05

---

## REL-ID-011

### Title
Domain Changes

**Level:** Behavioural

**Normative Keyword:** **MUST NOT**

### Statement
Changing a domain name **MUST NOT** alter the associated Relay Identifier.

### Source
REM-01 — IREM-0006

### Related Invariants
- CI-05

---

## REL-ID-012

### Title
Provider Changes

**Level:** Behavioural

**Normative Keyword:** **MUST NOT**

### Statement
Changing a Relay Provider **MUST NOT** alter the associated Relay Identifier.

### Source
REM-01 — IREM-0006, IREM-0009

### Related Invariants
- CI-03
- CI-05

---

## REL-ID-013

### Title
Device Replacement

**Level:** Behavioural

**Normative Keyword:** **MUST NOT**

### Statement
Replacing a device **MUST NOT** alter the associated Relay Identifier.

### Source
REM-01 — IREM-0006

### Related Invariants
- CI-05

---

## REL-ID-014

### Title
Cryptographic Key Rotation

**Level:** Behavioural

**Normative Keyword:** **MUST NOT**

### Statement
Rotating cryptographic keys **MUST NOT** alter the associated Relay Identifier.

### Source
REM-01 — IREM-0006, IREM-0038

### Related Invariants
- CI-05

---

## REL-ID-015

### Title
Application Changes

**Level:** Behavioural

**Normative Keyword:** **MUST NOT**

### Statement
Changing Relay Applications **MUST NOT** alter the associated Relay Identifier.

### Source
REM-01 — IREM-0006

### Related Invariants
- CI-05

---

## REL-ID-016

### Title
Identifier Uniqueness

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement
Two independently created Relay Identities **MUST NOT** share the same Relay Identifier.

### Rationale
Each Relay Identifier uniquely identifies one constitutional identity.

### Source
REM-01 — IREM-0007

### Related Invariants
- CI-05

---

## REL-ID-017

### Title
Non-semantic Structure

**Level:** Architectural

**Normative Keyword:** **SHOULD NOT**

### Statement
A Relay Identifier **SHOULD NOT** encode descriptive information about the associated identity.

### Rationale
Identifiers exist to identify rather than describe.

### Source
REM-01 — IREM-0008

### Related Invariants
- CI-05

---

## REL-ID-018

### Title
Provider-specific Identifiers

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement
A Relay Identifier **MUST NOT** depend upon a provider-specific domain, address or namespace.

### Rationale
Provider independence is a constitutional property of Relay.

### Source
REM-01 — IREM-0009

### Related Invariants
- CI-03
- CI-05

---

# Editorial Review Notes

This part establishes the Relay Identifier as the permanent constitutional identifier for every Relay Identity. All operational changes—including provider migration, handle changes, key rotation, application changes and device replacement—are explicitly separated from identifier continuity. This separation allows implementations to evolve operationally while preserving a stable constitutional identity.


# EA-05-01 — Identity Requirements Catalogue
## Part 3 — Handles (v2)

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Identity  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the normative requirements governing Handles within the Relay Protocol.

Handles are human-readable identifiers that improve usability and discovery. They are intentionally distinct from the constitutional Relay Identifier and may evolve throughout the lifetime of a Relay Identity without changing the underlying identity.

---

# 2. Scope

This part defines normative requirements governing:

- Handle association
- Handle lifecycle
- Handle resolution
- Handle verification
- Historical continuity

---

# 3. Requirements

## REL-ID-019

### Title
Handle Association

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement
A Relay Identity **MAY** be associated with one or more Handles.

### Rationale
Multiple human-readable identifiers may coexist while referring to the same constitutional identity.

### Source
REM-01 — IREM-0010

### Related Invariants
- CI-01

---

## REL-ID-020

### Title
Handle Independence

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement
A Handle **MUST NOT** be treated as the Relay Identity.

### Rationale
Handles support presentation and discovery but do not constitute constitutional identity.

### Source
REM-01 — IREM-0010

### Related Invariants
- CI-01
- CI-05

---

## REL-ID-021

### Title
Handle Renaming

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement
A Controller **MAY** rename an existing Handle.

### Source
REM-01 — IREM-0011

### Related Invariants
- CI-01

---

## REL-ID-022

### Title
Handle Addition

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement
A Controller **MAY** associate additional Handles with an existing Relay Identity.

### Source
REM-01 — IREM-0011

### Related Invariants
- CI-01

---

## REL-ID-023

### Title
Handle Removal

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement
A Controller **MAY** remove an existing Handle from a Relay Identity.

### Source
REM-01 — IREM-0011

### Related Invariants
- CI-01

---

## REL-ID-024

### Title
Handle Migration

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement
A Controller **MAY** migrate a Handle in accordance with the protocol rules governing Handle ownership and verification.

### Rationale
Handle mobility supports operational flexibility while preserving identity continuity.

### Source
REM-01 — IREM-0011

### Related Invariants
- CI-01

---

## REL-ID-025

### Title
Identity Continuity During Handle Change

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement
Changing, adding, removing or migrating a Handle **MUST NOT** create a new Relay Identity.

### Rationale
Handle lifecycle events are independent of constitutional identity.

### Source
REM-01 — IREM-0011

### Related Invariants
- CI-01
- CI-05

---

## REL-ID-026

### Title
Handle Resolution

**Level:** Behavioural

**Normative Keyword:** **MUST**

### Statement
A valid Handle **MUST** resolve to its associated Relay Identifier.

### Source
REM-01 — IREM-0012

### Related Invariants
- CI-05

---

## REL-ID-027

### Title
Identity Document Resolution

**Level:** Behavioural

**Normative Keyword:** **MUST**

### Statement
A valid Handle **MUST** enable compatible implementations to determine the current Identity Document.

### Source
REM-01 — IREM-0012

### Related Invariants
- CI-08

---

## REL-ID-028

### Title
Service Location Resolution

**Level:** Behavioural

**Normative Keyword:** **MUST**

### Statement
A valid Handle **MUST** enable compatible implementations to determine the current service location or Relay Provider.

### Source
REM-01 — IREM-0012

### Related Invariants
- CI-03

---

## REL-ID-029

### Title
Verification States

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement
The protocol **SHOULD** distinguish between asserted, verified and formerly verified Handles.

### Rationale
Verification status is a property of the Handle rather than the underlying identity.

### Source
REM-01 — IREM-0013

### Related Invariants
- CI-08

---

## REL-ID-030

### Title
Verification Methods

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement
A Handle **MAY** be verified using any protocol-recognised verification method.

### Source
REM-01 — IREM-0013

### Related Invariants
- CI-08

---

## REL-ID-031

### Title
Historical Identity Preservation

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement
A reassigned Handle **MUST NOT** inherit the historical identity of a previous holder.

### Rationale
Historical continuity belongs to the Relay Identifier rather than reusable Handles.

### Source
REM-01 — IREM-0014

### Related Invariants
- CI-10

---

## REL-ID-032

### Title
Historical Record Continuity

**Level:** Behavioural

**Normative Keyword:** **MUST**

### Statement
Historical records associated with a reassigned Handle **MUST** remain linked to the permanent Relay Identifier of the original identity.

### Source
REM-01 — IREM-0014

### Related Invariants
- CI-10

---

# Editorial Review Notes

This part establishes Handles as mutable, human-readable identifiers that improve usability without redefining constitutional identity. Handle creation, renaming, migration, verification and reassignment are all designed to preserve identity continuity while allowing operational flexibility.


# EA-05-01 — Identity Requirements Catalogue
## Part 4 — Identity Documents

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Identity  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the normative requirements governing the Relay Identity Document.

It is derived from the approved REM-01 and the Identity Model sections relating to the Identity Document, versioning, authorisation, verification, discovery and history.

---

# 2. Scope

This part covers:

- Identity Document
- Document versioning
- Authorisation
- Verification
- Discovery
- Historical continuity

---

# 3. Requirements

## REL-ID-033

### Title
Identity Document Existence

### Level
Constitutional

### Normative Keyword
**MUST**

### Statement
Every Relay Identity **MUST** have an Identity Document representing its current operational state.

### Rationale
The Identity Document is the canonical protocol representation of an identity.

### Source
REM-01 — IREM-0015

### Related Invariants
- CI-08

---

## REL-ID-034

### Title
Identity Document Versioning

### Level
Behavioural

### Normative Keyword
**MUST**

### Statement
Every material change to an Identity Document **MUST** create a new document version.

### Rationale
Material changes require a verifiable history.

### Source
REM-01 — IREM-0016

### Related Invariants
- CI-08

---

## REL-ID-035

### Title
Document Authorisation

### Level
Constitutional

### Normative Keyword
**MUST**

### Statement
Every new Identity Document version **MUST** be authorised by a currently valid authority.

### Rationale
Identity state changes must be attributable to recognised authority.

### Source
REM-01 — IREM-0017

### Related Invariants
- CI-02
- CI-08

---

## REL-ID-036

### Title
Ownership Verification

### Level
Behavioural

### Normative Keyword
**MUST**

### Statement
Implementations **MUST** verify that an Identity Document belongs to the stated Relay Identifier.

### Source
REM-01 — IREM-0018

### Related Invariants
- CI-08

---

## REL-ID-037

### Title
Integrity Verification

### Level
Behavioural

### Normative Keyword
**MUST**

### Statement
Implementations **MUST** verify that an Identity Document has not been altered.

### Source
REM-01 — IREM-0018

### Related Invariants
- CI-08

---

## REL-ID-038

### Title
Authority Verification

### Level
Behavioural

### Normative Keyword
**MUST**

### Statement
Implementations **MUST** verify that the signer of an Identity Document possessed valid authority at the time of signing.

### Source
REM-01 — IREM-0018

### Related Invariants
- CI-02
- CI-08

---

## REL-ID-039

### Title
Document Succession

### Level
Behavioural

### Normative Keyword
**MUST**

### Statement
Implementations **MUST** verify that an Identity Document correctly supersedes the previous valid version.

### Source
REM-01 — IREM-0018

### Related Invariants
- CI-08

---

## REL-ID-040

### Title
Discovery Support

### Level
Behavioural

### Normative Keyword
**MUST**

### Statement
Implementations **MUST** provide a defined mechanism for discovering the current Identity Document.

### Source
REM-01 — IREM-0019

### Related Invariants
- CI-03
- CI-08

---

## REL-ID-041

### Title
Provider-Independent Discovery

### Level
Architectural

### Normative Keyword
**MUST NOT**

### Statement
Identity Document discovery **MUST NOT** permanently depend upon the current Relay Provider.

### Source
REM-01 — IREM-0019

### Related Invariants
- CI-03

---

## REL-ID-042

### Title
Historical Verification

### Level
Architectural

### Normative Keyword
**SHOULD**

### Statement
The protocol **SHOULD** retain sufficient document history to enable verification of authorised Identity Document updates.

### Rationale
Historical continuity strengthens auditability and trust.

### Source
REM-01 — IREM-0020

### Related Invariants
- CI-08

---

# Editorial Review Notes

This part establishes the Identity Document as the authoritative representation of a Relay Identity's current operational state while ensuring every material change is authorised, versioned and independently verifiable. Together these requirements provide the basis for future migration, recovery and conformance behaviour.


# EA-05-01 — Identity Requirements Catalogue
## Part 5 — Controller & Authority

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Identity  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the normative requirements governing Controllers, authority and high-authority operations within Relay Identity.

It is derived from the approved REM-01 and the Controller & Authority sections of the Identity Model.

---

# 2. Scope

This part covers:

- Controller authority
- Multi-controller identities
- Authentication versus authority
- High-authority operations
- Authority separation

---

# 3. Requirements

## REL-ID-043

### Title
Controller Requirement

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement
Every Relay Identity **MUST** have at least one Controller possessing authority over that identity.

### Rationale
Identity authority must always be attributable to a recognised Controller.

### Source
REM-01 — IREM-0021

### Related Invariants
- CI-02

---

## REL-ID-044

### Title
Controller Authority

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement
Authority to modify a Relay Identity **MUST** derive from a valid Controller.

### Rationale
Authority is an explicit protocol concept rather than an implementation detail.

### Source
REM-01 — IREM-0021

### Related Invariants
- CI-02

---

## REL-ID-045

### Title
Multiple Controllers

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement
A Relay Identity **MAY** define multiple Controllers.

### Source
REM-01 — IREM-0022

### Related Invariants
- CI-02

---

## REL-ID-046

### Title
Single-Controller Assumption

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement
Implementations **MUST NOT** assume that every Relay Identity has only one permanent Controller.

### Source
REM-01 — IREM-0022

### Related Invariants
- CI-02

---

## REL-ID-047

### Title
Authentication Separation

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement
Implementations **MUST** distinguish authentication from identity authority.

### Rationale
Authentication establishes who is interacting; authority determines what protocol actions are permitted.

### Source
REM-01 — IREM-0023

### Related Invariants
- CI-02

---

## REL-ID-048

### Title
Migration Authority

**Level:** Behavioural

**Normative Keyword:** **MUST NOT**

### Statement
Authentication alone **MUST NOT** grant authority to migrate a Relay Identity.

### Source
REM-01 — IREM-0024

### Related Invariants
- CI-02

---

## REL-ID-049

### Title
Root Key Rotation Authority

**Level:** Behavioural

**Normative Keyword:** **MUST NOT**

### Statement
Authentication alone **MUST NOT** grant authority to rotate root keys.

### Source
REM-01 — IREM-0025

### Related Invariants
- CI-02

---

## REL-ID-050

### Title
Recovery Configuration Authority

**Level:** Behavioural

**Normative Keyword:** **MUST NOT**

### Statement
Authentication alone **MUST NOT** grant authority to modify recovery configuration.

### Source
REM-01 — IREM-0026

### Related Invariants
- CI-02

---

## REL-ID-051

### Title
Identity Transfer Authority

**Level:** Behavioural

**Normative Keyword:** **MUST NOT**

### Statement
Authentication alone **MUST NOT** grant authority to transfer control of a Relay Identity.

### Source
REM-01 — IREM-0027

### Related Invariants
- CI-02

---

## REL-ID-052

### Title
Repository Deletion Authority

**Level:** Behavioural

**Normative Keyword:** **MUST NOT**

### Statement
Authentication alone **MUST NOT** grant authority to delete the associated Repository.

### Source
REM-01 — IREM-0028

### Related Invariants
- CI-02

---

## REL-ID-053

### Title
High-Authority Verification

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement
High-authority operations **SHOULD** require stronger verification than ordinary authenticated actions.

### Rationale
Operations capable of permanently affecting identity require proportionally stronger assurance.

### Source
REM-01 — IREM-0029

### Related Invariants
- CI-02

---

# Editorial Review Notes

This part formalises one of the constitutional principles of Relay: authentication and authority are distinct concepts. A user may be successfully authenticated without possessing authority to perform high-impact protocol operations. The requirements in this part therefore establish the authority model upon which migration, recovery, delegation and governance are built.


# EA-05-01 — Identity Requirements Catalogue
## Part 6 — Keys & Authority Model

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Identity  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the normative requirements governing cryptographic keys, delegated authority and key lifecycle within Relay Identity.

It is derived from the approved REM-01 and the Keys & Authority sections of the Identity Model.

---

# 2. Scope

This part covers:

- Signing keys
- Authentication keys
- Recovery authority
- Delegated application keys
- Key lifecycle

---

# 3. Requirements

## REL-ID-054

### Title
Signing Key Purpose

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement
Signing keys **MUST** be used to authorise protocol records and commits.

### Rationale
Signing authority is distinct from authentication authority.

### Source
REM-01 — IREM-0030

### Related Invariants
- CI-02

---

## REL-ID-055

### Title
Signing Key Rotation

**Level:** Behavioural

**Normative Keyword:** **MUST NOT**

### Statement
Rotation of signing keys **MUST NOT** alter the associated Relay Identifier.

### Source
REM-01 — IREM-0030

### Related Invariants
- CI-05

---

## REL-ID-056

### Title
Authentication Key Scope

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement
Authentication keys **MUST** establish authenticated sessions without implicitly granting identity authority.

### Source
REM-01 — IREM-0031

### Related Invariants
- CI-02

---

## REL-ID-057

### Title
Identity Document Authority

**Level:** Behavioural

**Normative Keyword:** **MUST NOT**

### Statement
Authentication keys **MUST NOT** by themselves authorise Identity Document changes.

### Source
REM-01 — IREM-0031

### Related Invariants
- CI-02
- CI-08

---

## REL-ID-058

### Title
Recovery Authority Separation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement
Recovery authority **SHOULD** remain separate from ordinary signing authority.

### Rationale
Independent recovery authority reduces the impact of routine credential compromise.

### Source
REM-01 — IREM-0032

### Related Invariants
- CI-02

---

## REL-ID-059

### Title
Delegated Key Capabilities

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement
Delegated application keys **MAY** be granted limited protocol capabilities.

### Source
REM-01 — IREM-0033

### Related Invariants
- CI-02

---

## REL-ID-060

### Title
Delegated Key Restriction

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement
Delegated application keys **MUST NOT** become general identity authority keys.

### Source
REM-01 — IREM-0033

### Related Invariants
- CI-02

---

## REL-ID-061

### Title
Key Addition

**Level:** Behavioural

**Normative Keyword:** **MUST**

### Statement
The protocol **MUST** support adding new keys to an identity.

### Source
REM-01 — IREM-0034

### Related Invariants
- CI-02

---

## REL-ID-062

### Title
Key Retirement

**Level:** Behavioural

**Normative Keyword:** **MUST**

### Statement
The protocol **MUST** support retiring existing keys.

### Source
REM-01 — IREM-0035

### Related Invariants
- CI-02

---

## REL-ID-063

### Title
Key Revocation

**Level:** Behavioural

**Normative Keyword:** **MUST**

### Statement
The protocol **MUST** support revocation of compromised keys.

### Source
REM-01 — IREM-0036

### Related Invariants
- CI-02

---

## REL-ID-064

### Title
Key Validity Metadata

**Level:** Behavioural

**Normative Keyword:** **MUST**

### Statement
The protocol **MUST** record sufficient validity metadata for each key to support later verification.

### Source
REM-01 — IREM-0037

### Related Invariants
- CI-08

---

## REL-ID-065

### Title
Historical Signature Validation

**Level:** Behavioural

**Normative Keyword:** **MUST**

### Statement
Historical signatures **MUST** be validated against the key state that existed when the signatures were created.

### Rationale
Historical verification must remain reliable after subsequent key changes.

### Source
REM-01 — IREM-0038

### Related Invariants
- CI-08

---

# Editorial Review Notes

This part establishes the separation of signing authority, authentication authority, recovery authority and delegated authority. It also defines the lifecycle requirements for keys, ensuring that key evolution preserves identity continuity and supports long-term verification.


# EA-05-01 — Identity Requirements Catalogue
## Part 7 — Provider Independence & Migration

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Identity  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the normative requirements governing provider independence, service locations and migration of Relay Identities.

It is derived from the approved REM-01 and the Provider Independence & Migration sections of the Identity Model.

---

# 2. Scope

This part covers:

- Service locations
- Provider independence
- Provider migration
- Multi-provider architectures
- Identity creation and hosting neutrality

---

# 3. Requirements

## REL-ID-066

### Title
Replaceable Service Locations

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement
Service locations **MUST** be replaceable without altering the associated Relay Identity.

### Rationale
Operational hosting must remain independent from constitutional identity.

### Source
REM-01 — IREM-0039

### Related Invariants
- CI-03
- CI-05

---

## REL-ID-067

### Title
Service Location Changes

**Level:** Behavioural

**Normative Keyword:** **MUST NOT**

### Statement
Changing a service location **MUST NOT** alter the associated Relay Identifier.

### Source
REM-01 — IREM-0039

### Related Invariants
- CI-03
- CI-05

---

## REL-ID-068

### Title
Migration Updates

**Level:** Behavioural

**Normative Keyword:** **MUST**

### Statement
Provider migration **MUST** update the current Identity Document to reflect the new operational state.

### Source
REM-01 — IREM-0040

### Related Invariants
- CI-08

---

## REL-ID-069

### Title
Migration Discovery

**Level:** Behavioural

**Normative Keyword:** **MUST**

### Statement
Provider migration **MUST** publish sufficient information to enable discovery of the new service location.

### Source
REM-01 — IREM-0040

### Related Invariants
- CI-03

---

## REL-ID-070

### Title
Identity Continuity During Migration

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement
Provider migration **MUST** preserve identity continuity.

### Rationale
Migration changes operational hosting, not constitutional identity.

### Source
REM-01 — IREM-0040

### Related Invariants
- CI-01
- CI-03

---

## REL-ID-071

### Title
Temporary Migration Redirection

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement
Implementations **MAY** provide temporary redirection mechanisms during provider migration.

### Source
REM-01 — IREM-0040

### Related Invariants
- CI-03

---

## REL-ID-072

### Title
Multi-Provider Support

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement
The architecture **MAY** support multiple providers delivering different identity-related services.

### Source
REM-01 — IREM-0041

### Related Invariants
- CI-03

---

## REL-ID-073

### Title
Provider Coupling

**Level:** Architectural

**Normative Keyword:** **SHOULD NOT**

### Statement
Identity-related services **SHOULD NOT** be permanently coupled to a single provider.

### Source
REM-01 — IREM-0041

### Related Invariants
- CI-03

---

## REL-ID-074

### Title
Identity Creation Outputs

**Level:** Behavioural

**Normative Keyword:** **MUST**

### Statement
Identity creation **MUST** produce the protocol artefacts required to establish a valid Relay Identity.

### Rationale
Creation establishes the initial protocol state from which all future operations derive.

### Source
REM-01 — IREM-0042

### Related Invariants
- CI-01
- CI-08

---

## REL-ID-075

### Title
Initial Trust Establishment

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement
The initial Identity Document **MUST** establish the first recognised authority for the Relay Identity.

### Source
REM-01 — IREM-0043

### Related Invariants
- CI-02
- CI-08

---

## REL-ID-076

### Title
Provider-Assisted Creation

**Level:** Behavioural

**Normative Keyword:** **MAY**

### Statement
Providers **MAY** assist in the creation of Relay Identities.

### Source
REM-01 — IREM-0044

### Related Invariants
- CI-02

---

## REL-ID-077

### Title
Creation Without Provider Lock-In

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement
Provider-assisted identity creation **MUST NOT** grant the provider exclusive authority that prevents future migration.

### Source
REM-01 — IREM-0044

### Related Invariants
- CI-03

---

## REL-ID-078

### Title
Hosting Neutrality

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement
Self-hosted and commercially hosted Relay Identities **MUST** follow the same protocol-level rules.

### Rationale
Protocol behaviour must remain independent of hosting model.

### Source
REM-01 — IREM-0045

### Related Invariants
- CI-03

---

# Editorial Review Notes

This part establishes provider independence as a constitutional property of Relay. Providers may host, assist, or facilitate identity operations, but they do not define the identity itself. Migration, hosting changes and provider-assisted creation are therefore treated as operational concerns that preserve identity continuity rather than alter it.


# EA-05-01 — Identity Requirements Catalogue
## Part 8 — Recovery

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Identity  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the normative requirements governing recovery of Relay Identities.

It covers recovery authority, recovery events, recovery records and preservation of identity continuity during recovery.

---

# 2. Scope

This part covers:

- Recovery authority
- Recovery events
- Recovery metadata
- Recovery distinctions
- Identity continuity during recovery

---

# 3. Requirements

## REL-ID-079

### Title
Recovery Requirement

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement
The Relay Protocol **MUST** provide a recovery mechanism capable of restoring authority over an existing Relay Identity.

### Rationale
Recovery is essential to long-term identity persistence.

### Source
REM-01 — IREM-0046

### Related Invariants
- CI-01
- CI-02

---

## REL-ID-080

### Title
Recovery Continuity

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement
Recovery **MUST** restore authority over the existing Relay Identifier rather than creating a replacement identity.

### Rationale
Recovery preserves identity continuity rather than replacing constitutional identity.

### Source
REM-01 — IREM-0047

### Related Invariants
- CI-01
- CI-05

---

## REL-ID-081

### Title
Replacement Identity Prohibition

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement
A recovery process **MUST NOT** create a new Relay Identity to replace the recovered identity.

### Source
REM-01 — IREM-0047

### Related Invariants
- CI-01

---

## REL-ID-082

### Title
Recovery Event

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement
Recovery operations **SHOULD** generate a signed or otherwise verifiable recovery event.

### Source
REM-01 — IREM-0048

### Related Invariants
- CI-08

---

## REL-ID-083

### Title
Recovery Metadata

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement
Recovery events **SHOULD** contain sufficient metadata to support independent verification.

### Rationale
Recovery must be auditable after completion.

### Source
REM-01 — IREM-0048

### Related Invariants
- CI-08

---

## REL-ID-084

### Title
Recovery Classification

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement
Implementations **MUST** distinguish between authentication recovery, identity-authority recovery and provider-account recovery.

### Source
REM-01 — IREM-0049

### Related Invariants
- CI-02

---

## REL-ID-085

### Title
Authentication Recovery

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement
Authentication recovery **MUST NOT** be treated as equivalent to identity-authority recovery.

### Source
REM-01 — IREM-0049

### Related Invariants
- CI-02

---

## REL-ID-086

### Title
Provider Account Recovery

**Level:** Architectural

**Normative Keyword:** **MUST NOT**

### Statement
Recovery of a provider account **MUST NOT** by itself constitute recovery of the underlying Relay Identity.

### Source
REM-01 — IREM-0049

### Related Invariants
- CI-03

---

## REL-ID-087

### Title
Recovery Auditability

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement
Recovery operations **SHOULD** leave a verifiable audit trail sufficient to demonstrate authorised restoration of identity control.

### Rationale
Auditable recovery strengthens trust and accountability.

### Source
REM-01 — Derived from IREM-0048 and IREM-0049

### Related Invariants
- CI-08

---

# Editorial Review Notes

This part establishes recovery as a constitutional capability of Relay rather than an implementation convenience. Recovery restores authority over an existing identity, preserves continuity, distinguishes between different recovery contexts, and supports verification through auditable recovery events.


# EA-05-01 — Identity Requirements Catalogue
## Part 9 — Lifecycle & Identity States

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Identity  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the normative requirements governing the lifecycle of a Relay Identity, including identity transfer, deletion, operational states, suspension and termination.

It is derived from the approved REM-01 and the Lifecycle & Identity States sections of the Identity Model.

---

# 2. Scope

This part covers:

- Identity transfer
- Identity deletion
- Operational identity states
- Provider suspension
- Hosting suspension
- Lifecycle distinctions

---

# 3. Requirements

## REL-ID-088

### Title
Explicit Identity Transfer

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement
Identity transfer **MUST** occur only through an explicit and verifiable protocol process.

### Rationale
Constitutional identity ownership cannot change implicitly.

### Source
REM-01 — IREM-0051

### Related Invariants
- CI-02

---

## REL-ID-089

### Title
Transfer by Provider Sale

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement
A Relay Identity **MUST NOT** transfer solely because a provider account is sold.

### Source
REM-01 — IREM-0052

### Related Invariants
- CI-03

---

## REL-ID-090

### Title
Transfer by Domain Change

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement
A Relay Identity **MUST NOT** transfer solely because a domain expires or changes ownership.

### Source
REM-01 — IREM-0053

### Related Invariants
- CI-03

---

## REL-ID-091

### Title
Transfer by Handle Reassignment

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement
A Relay Identity **MUST NOT** transfer solely because a username or Handle is reassigned.

### Source
REM-01 — IREM-0055

### Related Invariants
- CI-01

---

## REL-ID-092

### Title
Identifier Reassignment

**Level:** Constitutional

**Normative Keyword:** **SHOULD NOT**

### Statement
A Relay Identifier **SHOULD NOT** be reassigned to another entity after identity deletion.

### Source
REM-01 — IREM-0058

### Related Invariants
- CI-05

---

## REL-ID-093

### Title
Operational Identity States

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement
Implementations **MUST** recognise the protocol-defined operational identity states.

### Source
REM-01 — IREM-0060

### Related Invariants
- CI-01

---

## REL-ID-094

### Title
Provider Suspension

**Level:** Behavioural

**Normative Keyword:** **MUST NOT**

### Statement
Provider suspension **MUST NOT** automatically terminate the underlying Relay Identity.

### Source
REM-01 — IREM-0061

### Related Invariants
- CI-03

---

## REL-ID-095

### Title
Moderation Separation

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement
Implementations **MUST** distinguish protocol identity state from application moderation decisions.

### Source
REM-01 — IREM-0068

### Related Invariants
- CI-03

---

## REL-ID-096

### Title
Hosting Ownership Separation

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement
Provider hosting status **MUST** remain distinct from ownership of a Relay Identity.

### Source
REM-01 — IREM-0063

### Related Invariants
- CI-03

---

## REL-ID-097

### Title
Identity Metadata Export

**Level:** Behavioural

**Normative Keyword:** **MUST**

### Statement
A compliant Relay v0.1 implementation **MUST** support export of identity metadata.

### Source
REM-01 — IREM-0064

### Related Invariants
- CI-03

---

## REL-ID-098

### Title
Provider Migration Support

**Level:** Behavioural

**Normative Keyword:** **MUST**

### Statement
A compliant Relay v0.1 implementation **MUST** support provider migration.

### Source
REM-01 — IREM-0065

### Related Invariants
- CI-03

---

## REL-ID-099

### Title
Recovery Information Access

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement
Providers **SHOULD** provide access to recovery information where legally permissible.

### Source
REM-01 — IREM-0066

### Related Invariants
- CI-02

---

## REL-ID-100

### Title
Protocol State Separation

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement
Implementations **MUST** distinguish provider suspension, application blocking, community moderation and protocol-level identity termination.

### Rationale
Operational and governance states must not be conflated.

### Source
REM-01 — IREM-0068

### Related Invariants
- CI-03

---

# Editorial Review Notes

This part formalises the lifecycle boundaries of a Relay Identity. It distinguishes constitutional identity from hosting, provider accounts and application moderation, ensuring that operational events do not inadvertently redefine ownership or continuity.


# EA-05-01 — Identity Requirements Catalogue
## Part 10 — Compliance Requirements

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Identity  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the normative requirements that determine whether an implementation conforms to the Identity requirements of the Relay Protocol.

It is derived from the compliance section of the Identity Model and the approved REM-01.

---

# 2. Scope

This part covers:

- Minimum implementation obligations
- Compliance evaluation
- Traceability to normative requirements
- Treatment of provisional features

---

# 3. Requirements

## REL-ID-101

### Title
Identity Conformance

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement
An implementation claiming conformance to the Relay Identity specification **MUST** satisfy all applicable constitutional, architectural and behavioural requirements defined in Parts 1–9.

### Rationale
Conformance is measured against the approved normative catalogue rather than selected features.

### Source
REM-01 — IREM-0069

### Related Invariants
- CI-01
- CI-02
- CI-03

---

## REL-ID-102

### Title
Identity Continuity Verification

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement
A conforming implementation **MUST** demonstrate preservation of identity continuity across supported identity operations.

### Source
REM-01 — IREM-0069

### Related Invariants
- CI-01

---

## REL-ID-103

### Title
Identifier Stability Verification

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement
A conforming implementation **MUST** demonstrate that Relay Identifiers remain stable throughout supported lifecycle operations.

### Source
REM-01 — IREM-0069

### Related Invariants
- CI-05

---

## REL-ID-104

### Title
Authority Verification

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement
A conforming implementation **MUST** demonstrate correct enforcement of Controller authority for protected operations.

### Source
REM-01 — IREM-0069

### Related Invariants
- CI-02

---

## REL-ID-105

### Title
Recovery Verification

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement
A conforming implementation **MUST** demonstrate recovery of an existing Relay Identity without creating a replacement identity.

### Source
REM-01 — IREM-0069

### Related Invariants
- CI-01
- CI-05

---

## REL-ID-106

### Title
Migration Verification

**Level:** Compliance

**Normative Keyword:** **MUST**

### Statement
A conforming implementation **MUST** demonstrate provider migration while preserving identity continuity.

### Source
REM-01 — IREM-0069

### Related Invariants
- CI-03

---

## REL-ID-107

### Title
Deferred Features

**Level:** Compliance

**Normative Keyword:** **MAY**

### Statement
Features explicitly identified as provisional for Relay v0.1 **MAY** remain unimplemented without preventing conformance, provided they are clearly identified as unsupported.

### Rationale
Provisional capabilities are intentionally excluded from mandatory v0.1 conformance.

### Source
REM-01 — IREM-0070

### Related Invariants
- CI-01

---

# Editorial Review Notes

The purpose of this part is not to redefine protocol behaviour but to establish the minimum evidence required for an implementation to claim conformance with the Identity specification. It separates mandatory requirements from provisional functionality and provides the bridge between the normative catalogue and the future conformance test suite.


## REL-ID-108

### Title
Conditional Repository Export

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement
Where legally permissible, a provider **SHOULD** allow repository export.

### Source
REM-01 — IREM-0062

### Related Invariants
- CI-03

---

## REL-ID-109

### Title
Conditional Provider Migration Assistance

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement
Where legally permissible, a provider **SHOULD** allow migration to another provider.

### Source
REM-01 — IREM-0062

### Related Invariants
- CI-03

---

## REL-ID-110

### Title
Lawful Record Retrieval

**Level:** Behavioural

**Normative Keyword:** **SHOULD**

### Statement
Where legally permissible, a provider **SHOULD** allow retrieval of lawful records.

### Source
REM-01 — IREM-0067

### Related Invariants
- CI-03

---


# EA-05-01 — Identity Requirements Catalogue
## Part 11 — Final Consolidation

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Identity  
**Status:** Founder Review Draft

---

# 1. Purpose

This document completes the Identity Requirements Catalogue by recording the editorial consolidation, validation and readiness of Parts 1–10 for publication as a single normative specification.

It introduces no new protocol behaviour.

---

# 2. Consolidation Summary

The Identity Requirements Catalogue has been developed through the approved editorial workflow:

Design Corpus
→ Requirement Extraction Matrix (REM-01)
→ Normative Requirements Catalogue
→ Editorial Review
→ Consolidation

No requirement contained in this document is intended to supersede or replace the approved requirements defined in Parts 1–10.

---

# 3. Editorial Validation

The catalogue has been reviewed for:

- Constitutional consistency
- Terminology consistency
- Requirement uniqueness
- One independently testable behaviour per requirement
- Traceability to REM-01
- Alignment with constitutional invariants

No new protocol behaviour is introduced during consolidation.

---

# 4. Requirement Statistics

| Category | Summary |
|---|---|
| Parts | 10 normative sections |
| Requirement IDs | REL-ID-001 through REL-ID-110 |
| Editorial Source | REM-01 |
| Normative Language | RFC 2119 / RFC 8174 keywords |
| Scope | Identity subsystem |

---

# 5. Constitutional Cross-check

The catalogue has been structured so that requirements support, and do not replace, the constitutional invariants established during EA-03.

Where an invariant and a requirement address the same concept, the invariant remains the governing constitutional principle while the requirement defines implementable behaviour.

---

# 6. Traceability

The editorial pipeline for the Identity specification is:

Design Corpus
→ REM-01
→ EA-05-01 Parts 1–10
→ Consolidated Identity Requirements Catalogue
→ Future Relay Specification
→ Future Conformance Test Suite

This preserves bidirectional traceability between protocol intent and implementation behaviour.

---

# 7. Freeze Recommendation

Following Founder Review, this document and Parts 1–10 should be frozen as Version 1.0.

Subsequent changes should be made through documented revisions rather than direct modification of approved artefacts.

---

# 8. Assembly Instructions

The canonical document **EA-05-01 — Identity Requirements Catalogue.md** should be assembled by concatenating:

1. Part 1 — Identity Foundations
2. Part 2 — Relay Identifier
3. Part 3 — Handles
4. Part 4 — Identity Documents
5. Part 5 — Controller & Authority
6. Part 6 — Keys & Authority Model
7. Part 7 — Provider Independence & Migration
8. Part 8 — Recovery
9. Part 9 — Lifecycle & Identity States
10. Part 10 — Compliance Requirements
11. Part 11 — Final Consolidation

---

# 9. Editorial Approval Checklist

Before publication as Version 1.0:

- [ ] Founder Review completed
- [ ] Terminology verified against EA-04
- [ ] Constitutional invariants cross-checked
- [ ] Requirement numbering verified
- [ ] Traceability to REM-01 confirmed
- [ ] Markdown formatting validated
- [ ] Version assigned
- [ ] Freeze approved

---

# Document Status

**Founder Review Draft**

This document completes the Identity Requirements Catalogue editorial process. Upon approval, the eleven parts should be assembled into the canonical **EA-05-01 — Identity Requirements Catalogue v1.0**, which becomes the normative Identity specification for Relay v0.1.
