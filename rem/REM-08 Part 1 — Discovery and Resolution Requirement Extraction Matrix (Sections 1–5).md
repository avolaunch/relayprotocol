# REM-08 Part 1 — Discovery and Resolution Requirement Extraction Matrix (Sections 1–5)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 1–5 of `design-notes/08-discovery-and-resolution-model.md`.

The authoritative design source remains the sole normative source. Explanatory wording is added only to make each requirement independently readable, testable and traceable.

---

## Extraction scope

This part covers:

1. Definition
2. Purpose
3. Core distinction
4. Resolution inputs
5. Resolution outputs

Requirement identifiers begin with `REM-08-001`.

---

## REM-08-001 — Discovery and Resolution translation

**Source**  
Section 1 defines Relay Discovery and Resolution as translating a human-readable handle or permanent Relay Identifier into current, verifiable operational information.

**Requirement**  
Relay Discovery and Resolution MUST translate a human-readable handle or permanent Relay Identifier into the current, verifiable operational information required to interact with the Relay Identity.

**Classification**  
Core definition; resolution; verifiable operational information.

---

## REM-08-002 — Operational-information examples are non-normative

**Source**  
Section 1 lists Identity Document, Provider, repository location, endpoints, versions, keys, handles, status and capabilities as information that may be returned.

**Requirement**  
**Non-normative Example:** resolved operational information may include the current Identity Document, Provider, repository location, authorisation and event endpoints, protocol versions, public keys, verified handles, migration status and service capabilities.

**Classification**  
Non-normative; illustrative output categories; resolution data.

**Notes**  
The list is introduced by “may include” and does not close the resolution-output vocabulary.

---

## REM-08-003 — Resolution continuity after Provider change

**Source**  
Section 1 requires resolution to continue working when the Identity changes Provider.

**Requirement**  
Resolution MUST continue working when a Relay Identity changes Provider.

**Classification**  
Resolution continuity; provider portability; operational reachability.

---

## REM-08-004 — Resolution continuity after Handle change

**Source**  
Section 1 requires resolution to continue working when the Identity changes handle.

**Requirement**  
Resolution MUST continue working when a Relay Identity changes handle.

**Classification**  
Resolution continuity; handle portability; operational reachability.

---

## REM-08-005 — Resolution continuity after Key rotation

**Source**  
Section 1 requires resolution to continue working when the Identity rotates keys.

**Requirement**  
Resolution MUST continue working when a Relay Identity rotates keys.

**Classification**  
Resolution continuity; key lifecycle; operational reachability.

---

## REM-08-006 — Resolution continuity after Service movement

**Source**  
Section 1 requires resolution to continue working when the Identity moves services.

**Requirement**  
Resolution MUST continue working when a Relay Identity moves services.

**Classification**  
Resolution continuity; service portability; operational reachability.

---

## REM-08-007 — Resolution continuity after Temporary Provider loss

**Source**  
Section 1 requires resolution to continue working when the Identity temporarily loses a Provider.

**Requirement**  
Resolution MUST continue working when a Relay Identity temporarily loses a Provider.

**Classification**  
Resolution continuity; Provider failure; operational reachability.

---

## REM-08-008 — Resolution continuity after Compromised-service recovery

**Source**  
Section 1 requires resolution to continue working when the Identity recovers from a compromised service.

**Requirement**  
Resolution MUST continue working when a Relay Identity recovers from a compromised service.

**Classification**  
Resolution continuity; recovery; operational reachability.

---

## REM-08-009 — Resolution continuity after Function-specific Providers

**Source**  
Section 1 requires resolution to continue working when the Identity uses different Providers for different functions.

**Requirement**  
Resolution MUST continue working when a Relay Identity uses different Providers for different functions.

**Classification**  
Resolution continuity; service unbundling; operational reachability.

---

## REM-08-010 — No permanent resolution gatekeeper

**Source**  
Section 1: “The resolution system must not make one application or hosting provider the permanent gatekeeper of the identity.”

**Requirement**  
The resolution system MUST NOT make one Application or hosting Provider the permanent gatekeeper of a Relay Identity.

**Classification**  
Gatekeeper resistance; Provider replaceability; Application independence.

---

## REM-08-011 — Persistent-Identity determination

**Source**  
Section 2 asks which persistent Relay Identity a visible name refers to.

**Requirement**  
The Discovery and Resolution Model MUST enable determination of which persistent Relay Identity a visible name refers to.

**Classification**  
Resolution purpose; visible name; persistent Identity.

---

## REM-08-012 — Current authorised-service determination

**Source**  
Section 2 asks where the Identity's current authorised services are located.

**Requirement**  
The Discovery and Resolution Model MUST enable determination of where a Relay Identity's current authorised services are located.

**Classification**  
Resolution purpose; service discovery; current authority.

---

## REM-08-013 — Resolution-failure risks are non-normative

**Source**  
Section 2 lists provider coupling, broken references, identity confusion, inherited history, malicious redirection, unreachability and source-dependent migration as consequences of unreliable resolution.

**Requirement**  
**Non-normative Risk Analysis:** unreliable resolution can cause permanent Provider URLs, broken incoming references, handle and Identity confusion, inherited historical relationships, malicious redirection, unreachable Identities and migration dependence on the former Provider.

**Classification**  
Non-normative; failure analysis; resolution reliability.

---

## REM-08-014 — Persistent Identity to replaceable infrastructure bridge

**Source**  
Section 2: “Resolution is therefore the bridge between persistent identity and replaceable infrastructure.”

**Requirement**  
The Discovery and Resolution Model MUST preserve the operational connection between persistent Relay Identity and replaceable infrastructure.

**Classification**  
Core purpose; infrastructure replaceability; Identity continuity.

---

## REM-08-015 — Core object distinction

**Source**  
Section 3: “Relay must distinguish between” Identity, Handle, Identity Document and Service Location.

**Requirement**  
Relay MUST distinguish Identity, Handle, Identity Document and Service Location as separate, non-interchangeable concepts.

**Classification**  
Conceptual distinction; canonical terminology; resolution safety.

---

## REM-08-016 — Identity definition

**Source**  
Section 3 defines Identity as “The permanent protocol-level entity.”

**Requirement**  
A Relay Identity MUST be treated as the permanent protocol-level entity.

**Classification**  
Core definition; Identity; permanence.

---

## REM-08-017 — Handle definition

**Source**  
Section 3 defines Handle as “A human-readable name associated with the identity.”

**Requirement**  
A Relay Handle MUST be treated as a human-readable name associated with a Relay Identity, not as the Identity itself.

**Classification**  
Core definition; Handle; human-readable naming.

---

## REM-08-018 — Identity Document definition

**Source**  
Section 3 defines Identity Document as “The signed operational description of the identity.”

**Requirement**  
An Identity Document MUST be treated as the signed operational description of a Relay Identity.

**Classification**  
Core definition; Identity Document; signed operations.

---

## REM-08-019 — Service Location definition

**Source**  
Section 3 defines Service Location as “A current endpoint where a Relay service can be reached.”

**Requirement**  
A Service Location MUST be treated as a current endpoint where a Relay service can be reached.

**Classification**  
Core definition; Service Location; endpoint.

---

## REM-08-020 — Core-object examples are non-normative

**Source**  
Section 3 illustrates a Relay Identifier, domain Handle and Provider repository URL.

**Requirement**  
**Non-normative Example:** a Relay Identifier may resemble `rid:relay:7fs82k9m4v`, a Handle may resemble `miles.example.com`, and a Service Location may be a Provider repository URL.

**Classification**  
Non-normative; illustrative syntax; core concepts.

---

## REM-08-021 — Handle change permitted

**Source**  
Section 3: “A handle may change.”

**Requirement**  
A Relay Handle MAY change without changing the underlying Relay Identity.

**Classification**  
Handle lifecycle; Identity continuity; permission.

---

## REM-08-022 — Service Location change permitted

**Source**  
Section 3: “A service location may change.”

**Requirement**  
A Service Location MAY change without changing the underlying Relay Identity.

**Classification**  
Service portability; Identity continuity; permission.

---

## REM-08-023 — Identity Document update permitted

**Source**  
Section 3: “An Identity Document may be updated.”

**Requirement**  
An Identity Document MAY be updated while continuing to describe the same Relay Identity.

**Classification**  
Identity Document lifecycle; update; Identity continuity.

---

## REM-08-024 — Relay Identifier stability

**Source**  
Section 3: “The Relay Identifier remains stable.”

**Requirement**  
A Relay Identifier MUST remain stable when Handles, Service Locations or Identity Documents change.

**Classification**  
Identifier permanence; portability; Identity continuity.

---

## REM-08-025 — Resolution-input examples are non-normative

**Source**  
Section 4 lists Relay Identifier, human-readable Handle, Record URI, historical service URL and Application-specific alias as possible resolver inputs.

**Requirement**  
**Non-normative Example:** a Relay resolver may receive a Relay Identifier, human-readable Handle, Record URI, historical Service URL or Application-specific alias.

**Classification**  
Non-normative; illustrative input categories; resolver interface.

**Notes**  
The list does not require every resolver profile to expose every input form.

---

## REM-08-026 — Direct Relay-Identifier resolution

**Source**  
Section 4: a Relay Identifier “should resolve directly to the current valid Identity Document.”

**Requirement**  
A Relay Identifier SHOULD resolve directly to its current valid Identity Document.

**Classification**  
Resolution sequence; Relay Identifier; Identity Document.

---

## REM-08-027 — Handle resolution sequence

**Source**  
Section 4: a human-readable Handle “must first resolve to a Relay Identifier, then to the current Identity Document.”

**Requirement**  
A human-readable Handle MUST first resolve to a Relay Identifier and then to the current valid Identity Document.

**Classification**  
Resolution sequence; Handle; Identity authority.

---

## REM-08-028 — Record-URI resolution sequence

**Source**  
Section 4 states that the resolver extracts the Relay Identifier, resolves the current repository service and then requests the Record.

**Requirement**  
When resolving a Record URI, a resolver MUST extract the Relay Identifier, resolve the current Repository Service Location and then request the Relay Record.

**Classification**  
Resolution sequence; Record URI; Repository location.

---

## REM-08-029 — Historical-service migration response

**Source**  
Section 4: a former Provider “may return a signed migration response” pointing to the current Identity Document or Service Location.

**Requirement**  
A former Provider MAY return a signed migration response that points from a historical Service URL to the current Identity Document or Service Location.

**Classification**  
Migration continuity; signed redirect; former Provider.

---

## REM-08-030 — Application-local alias permission

**Source**  
Section 4: “An application may store a local alias...”

**Requirement**  
An Application MAY store a local alias for a Relay Identity.

**Classification**  
Application alias; local naming; permission.

---

## REM-08-031 — Application alias resolves to Relay Identifier

**Source**  
Section 4: an Application alias “must ultimately resolve to a Relay Identifier”.

**Requirement**  
An Application-specific alias MUST ultimately resolve to a Relay Identifier.

**Classification**  
Alias resolution; durable Identity reference; Application.

---

## REM-08-032 — Application alias not separate authority

**Source**  
Section 4: an Application alias must not “become a separate identity authority.”

**Requirement**  
An Application-specific alias MUST NOT become a separate Identity authority.

**Classification**  
Authority boundary; Application independence; alias.

---

## REM-08-033 — Resolution output: Relay Identifier

**Source**  
Section 5 states that successful Identity resolution should return or reference the Relay Identifier.

**Requirement**  
A successful Identity resolution SHOULD return or reference the Relay Identifier.

**Classification**  
Recommended resolution output; identity reference; interoperability.

---

## REM-08-034 — Resolution output: Current Identity Document

**Source**  
Section 5 states that successful Identity resolution should return or reference the current Identity Document.

**Requirement**  
A successful Identity resolution SHOULD return or reference the current Identity Document.

**Classification**  
Recommended resolution output; operational authority; interoperability.

---

## REM-08-035 — Resolution output: Identity Document version

**Source**  
Section 5 states that successful Identity resolution should return or reference the Identity Document version.

**Requirement**  
A successful Identity resolution SHOULD return or reference the Identity Document version.

**Classification**  
Recommended resolution output; document versioning; interoperability.

---

## REM-08-036 — Resolution output: Document integrity hash

**Source**  
Section 5 states that successful Identity resolution should return or reference the Identity Document integrity hash.

**Requirement**  
A successful Identity resolution SHOULD return or reference the Identity Document integrity hash.

**Classification**  
Recommended resolution output; document integrity; interoperability.

---

## REM-08-037 — Resolution output: Current valid keys

**Source**  
Section 5 states that successful Identity resolution should return or reference the current valid keys.

**Requirement**  
A successful Identity resolution SHOULD return or reference the current valid keys.

**Classification**  
Recommended resolution output; key authority; interoperability.

---

## REM-08-038 — Resolution output: Current Service Locations

**Source**  
Section 5 states that successful Identity resolution should return or reference the current Service Locations.

**Requirement**  
A successful Identity resolution SHOULD return or reference the current Service Locations.

**Classification**  
Recommended resolution output; service discovery; interoperability.

---

## REM-08-039 — Resolution output: Verified Handles

**Source**  
Section 5 states that successful Identity resolution should return or reference the verified Handles.

**Requirement**  
A successful Identity resolution SHOULD return or reference the verified Handles.

**Classification**  
Recommended resolution output; handle verification; interoperability.

---

## REM-08-040 — Resolution output: Protocol versions

**Source**  
Section 5 states that successful Identity resolution should return or reference the supported protocol versions.

**Requirement**  
A successful Identity resolution SHOULD return or reference the supported protocol versions.

**Classification**  
Recommended resolution output; version negotiation; interoperability.

---

## REM-08-041 — Resolution output: Resolution time

**Source**  
Section 5 states that successful Identity resolution should return or reference the resolution time.

**Requirement**  
A successful Identity resolution SHOULD return or reference the resolution time.

**Classification**  
Recommended resolution output; temporal evidence; interoperability.

---

## REM-08-042 — Resolution output: Migration or recovery status

**Source**  
Section 5 states that successful Identity resolution should return or reference the migration or recovery status.

**Requirement**  
A successful Identity resolution SHOULD return or reference the migration or recovery status.

**Classification**  
Recommended resolution output; continuity status; interoperability.

---

## REM-08-043 — Resolution output: Verification evidence

**Source**  
Section 5 states that successful Identity resolution should return or reference the verification evidence.

**Requirement**  
A successful Identity resolution SHOULD return or reference the verification evidence.

**Classification**  
Recommended resolution output; resolution trust; interoperability.

---

## REM-08-044 — Resolution-output example is non-normative

**Source**  
Section 5 provides an example JSON result containing Identity Document, Handle, Service Location and status data.

**Requirement**  
**Non-normative Example:** a resolution result may use a structured document containing Identity, document-version, Handle, service and status data.

**Classification**  
Non-normative; illustrative result structure; JSON.

---

## REM-08-045 — Resolution transport remains provisional

**Source**  
Section 5: “The exact transport format remains provisional.”

**Requirement**  
**Provisional Design Boundary:** the exact transport format for Discovery and Resolution remains unresolved.

**Classification**  
Provisional; transport format; unresolved design.

**Notes**  
No transport, encoding, endpoint or response schema is selected by this extraction.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 1–5; Section 6 trust requirements and later material are excluded.
- Illustrative identifiers, URLs, input lists, output lists and JSON remain non-normative where the source does not impose them.
- The exact transport format remains explicitly provisional and unresolved.

## Numbering verification

- Current range: `REM-08-001` through `REM-08-045`.
- Forty-five identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All seven resolution-continuity conditions and all eleven recommended output fields remain independently traceable.
- Input-specific resolution sequences retain their source order.

## Normative-language verification

- Resolution continuity and gatekeeper resistance retain `MUST` or `MUST NOT`.
- Direct Relay-Identifier resolution and successful output fields retain `SHOULD`.
- Handle and Record-URI resolution sequencing retains mandatory strength.
- Historical migration responses and local aliases remain permissions.

## Non-normative and provisional verification

- Syntax, failure-risk, input and JSON examples remain non-normative.
- No Handle syntax, transport, encoding, endpoint or response schema is selected.
- The Section 5 transport-format boundary remains provisional.

## Editorial verification

- Identity, Handle, Identity Document and Service Location remain distinct.
- Handles, Service Locations and Identity Documents may change while the Relay Identifier remains stable.
- Application aliases do not become Identity authority.
