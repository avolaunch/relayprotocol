# REM-01 Part 1 — Identity Requirement Extraction Matrix (Sections 1–5)

## Document status

**Status:** Reconstructed legacy extraction draft  
**Source model:** `design-notes/01-identity-model.md`  
**Source coverage:** Sections 1–5  
**Historical extraction identifiers:** `IREM-0001` through `IREM-0015`  
**Review status:** Extraction review required before EA-05-01 traceability is treated as verified

This part reconstructs the early Identity extraction represented by the IREM identifiers already cited in EA-05-01. The original IREM matrix files are not present in the repository. The source model is authoritative; the earlier catalogue is used only as a historical cross-reference.

---

## REM-01 / IREM-0001 — Relay Identity definition

**Source**  
Section 1, paragraph 1: “A Relay Identity is the persistent protocol-level entity through which a person or organisation exercises authority over records, relationships and application permissions.”

**Requirement**  
A Relay Identity is the persistent protocol-level entity through which a person or organisation exercises authority over records, relationships and application permissions.

**Classification**  
Core object definition; authority; identity association.

**Notes**  
This is a declarative definition. It identifies the Relay Identity as the subject exercising authority; it does not independently specify an implementation mechanism for that authority.

---

## REM-01 / IREM-0002 — Identity independence and continuity

**Source**  
Section 1, paragraphs 2–3: “A Relay Identity must not depend permanently on: a single application; a single hosting provider; a single username; a single domain; a single device; a single authentication method. The identity must remain recognisable as the same identity when any of those elements change.”

**Requirement**  
A Relay Identity MUST NOT depend permanently on any single application, hosting provider, username, domain, device or authentication method, and MUST remain recognisable as the same identity when any of those elements changes.

**Classification**  
Identity persistence; independence; continuity.

**Notes**  
The source expresses one independence principle with six enumerated dependencies and an associated continuity condition. The earlier EA-05-01 Part 1 catalogue decomposes this source entry into REL-ID-001 through REL-ID-007. The decomposition is a catalogue decision, not seven separate source statements.

---

## REM-01 / IREM-0003 — Identity components

**Source**  
Section 2: “A Relay Identity consists of five distinct components: Relay Identifier; Identity Document; Controller; Keys; Service Locations.”

**Requirement**  
A Relay Identity consists of the five listed components: Relay Identifier, Identity Document, Controller, Keys and Service Locations.

**Classification**  
Structural definition; component model.

**Notes**  
The list defines the components named by this section. It does not, by itself, define the full behaviour or data structure of any component.

---

## REM-01 / IREM-0004 — Separation of identity components

**Source**  
Section 2: “These components must remain conceptually separate.”

**Requirement**  
The Relay Identity components MUST remain conceptually separate.

**Classification**  
Architectural separation; component boundaries.

**Notes**  
“Conceptually separate” is the source strength and wording. This entry does not infer separate databases, services, processes or physical systems.

---

## REM-01 / IREM-0005 — Relay Identifier definition

**Source**  
Section 3: “The Relay Identifier is the permanent machine-readable identifier for the identity.”

**Requirement**  
A Relay Identity MUST have a permanent machine-readable Relay Identifier.

**Classification**  
Identity addressing; identifier definition.

**Notes**  
The example identifier `rid:relay:7fs82k9m4v...` is illustrative. The source explicitly leaves the exact identifier format provisional.

---

## REM-01 / IREM-0006 — Identifier permanence

**Source**  
Section 3.1: “The identifier must remain unchanged when the person changes username, changes domain, changes Relay Provider, replaces a device, rotates cryptographic keys or changes applications.”

**Requirement**  
The Relay Identifier MUST remain unchanged when its subject changes a username, domain, Relay Provider, device, cryptographic keys or applications.

**Classification**  
Identifier stability; identity continuity; provider independence.

**Notes**  
The six listed changes are source-defined conditions. This extraction preserves them as one permanence rule; the catalogue may split them into separately testable requirements while retaining a source link to this entry.

---

## REM-01 / IREM-0007 — Identifier uniqueness

**Source**  
Section 3.2: “Two independently created Relay Identities must not produce the same identifier.”

**Requirement**  
Two independently created Relay Identities MUST NOT have the same Relay Identifier.

**Classification**  
Uniqueness; identifier integrity.

**Notes**  
The source states uniqueness for independently created identities. It does not specify a collision-resolution algorithm in this section.

---

## REM-01 / IREM-0008 — Non-semantic identifier structure

**Source**  
Section 3.3: “The identifier should not contain information such as the person's name, nationality, provider, email address, account type or creation location. An identifier should identify an entity without describing it.”

**Requirement**  
A Relay Identifier SHOULD identify its subject without encoding descriptive information such as a person’s name, nationality, provider, email address, account type or creation location.

**Classification**  
Identifier privacy; non-semantic structure.

**Notes**  
The source uses SHOULD-level language. The list is introduced by “such as,” so it is illustrative rather than an exhaustive prohibition.

---

## REM-01 / IREM-0009 — Provider-independent identifier

**Source**  
Section 3.4: “The identifier must not contain the Relay Provider's domain as an essential part of the identity.”

**Requirement**  
A Relay Identifier MUST NOT depend on a Relay Provider’s domain as an essential part of the identity.

**Classification**  
Provider independence; identifier stability.

**Notes**  
The provider email address and provider URL shown later in Section 3.4 are examples of unsuitable permanent identifiers. They illustrate the rule and do not establish additional required identifier formats.

---

## REM-01 / IREM-0010 — Human-readable handles

**Source**  
Section 4: “A Relay Identity may have one or more human-readable handles. A handle exists to make an identity understandable and discoverable by people. It is not the identity itself.”

**Requirement**  
A Relay Identity MAY have one or more human-readable handles for human understanding and discovery. A handle MUST NOT itself be treated as the Relay Identity.

**Classification**  
Presentation identifier; human discovery; identity separation.

**Notes**  
The examples `@miles`, `@miles.jacoby` and `miles.example.com` are illustrative handle forms, not a closed syntax.

---

## REM-01 / IREM-0011 — Handle changes

**Source**  
Section 4.1: “A person may rename a handle, add another handle, remove a handle, move a domain-based handle or use different handles in different contexts. Changing a handle must not create a new Relay Identity.”

**Requirement**  
A person MAY rename, add or remove a handle, move a domain-based handle, or use different handles in different contexts. A handle change MUST NOT create a new Relay Identity.

**Classification**  
Handle lifecycle; identity continuity.

**Notes**  
The listed operations are permissions, not mandatory capabilities for every handle or implementation. The continuity sentence is a separate mandatory condition and must retain its MUST strength.

---

## REM-01 / IREM-0012 — Handle resolution

**Source**  
Section 4.2: “A valid handle must provide a way for compatible applications to determine the associated Relay Identifier, the current Identity Document, and the current Relay Provider or service location.”

**Requirement**  
A valid handle MUST provide a way for compatible applications to determine the associated Relay Identifier, current Identity Document and current Relay Provider or service location.

**Classification**  
Discovery; resolution; interoperability.

**Notes**  
The source requires a way to determine these three items. It does not prescribe a particular lookup protocol or guarantee that every application can resolve every handle.

---

## REM-01 / IREM-0013 — Handle verification

**Source**  
Section 4.3: “A person may prove control over a handle through methods such as DNS records, domain-hosted verification files, signed challenges, email-domain verification or provider-issued verification. The protocol should distinguish between an asserted handle, a verified handle and a formerly verified handle.”

**Requirement**  
A person MAY prove control over a handle using verification methods. The protocol SHOULD distinguish asserted, verified and formerly verified handles.

**Classification**  
Handle verification; status representation.

**Notes**  
The verification methods are introduced as examples and are not a mandatory or exhaustive method set. The distinction between the three handle states is SHOULD-level, not MUST-level.

---

## REM-01 / IREM-0014 — Handle reassignment

**Source**  
Section 4.4: “If a handle is released and later assigned to another identity, applications must not treat the new holder as the previous identity. Historical records must remain linked to the permanent Relay Identifier, not merely the visible handle.”

**Requirement**  
If a released handle is later assigned to another identity, applications MUST NOT treat its new holder as the previous identity. Historical records MUST remain linked to the permanent Relay Identifier rather than only to the visible handle.

**Classification**  
Handle reassignment; identity continuity; historical record linkage.

**Notes**  
The source establishes two related safeguards: prevent identity conflation after reassignment and preserve historical linkage through the permanent Relay Identifier.

---

## REM-01 / IREM-0015 — Identity Document

**Source**  
Section 5: “Each Relay Identity has an Identity Document. The Identity Document is a signed machine-readable record describing the current operational state of the identity.”

**Requirement**  
Each Relay Identity MUST have an Identity Document that is a signed machine-readable record describing the identity’s current operational state.

**Classification**  
Identity document; machine-readable state; signature.

**Notes**  
The fields listed after this definition are introduced with “may contain” and therefore remain possible document content, not mandatory fields. The JSON object is explicitly illustrative rather than final. Neither the field list nor the example is treated here as a fixed schema.

---

## Coverage note

This part accounts for source Sections 1–5. The exact identifier format remains provisional as stated in Section 3. The identity document field list, handle formats, verification methods and JSON representation retain their source qualifications and illustrative status.
