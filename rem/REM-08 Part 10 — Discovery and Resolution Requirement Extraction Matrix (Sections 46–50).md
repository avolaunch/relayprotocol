# REM-08 Part 10 — Discovery and Resolution Requirement Extraction Matrix (Sections 46–50)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 46–50 of `design-notes/08-discovery-and-resolution-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-08 sequence from `REM-08-290`.

---

## Extraction scope

This part covers Sections 46–50: Service capability discovery, protocol-version negotiation, downgrade protection, Service unavailability and resolution failure classes.

Requirement identifiers continue at `REM-08-291`.

---

## REM-08-291 — Capability-discovery topics are non-normative examples

**Source**  
Section 46 lists private records, Blob size, event subscriptions, migration APIs, protocol versions, delegated application keys and schema operations as capabilities an application may need to discover.

**Requirement**  
**Non-normative Examples:** capability discovery may describe support for private records, Blobs above a size threshold, event subscriptions, migration APIs, specific protocol versions, delegated application keys or particular schema operations.

**Classification**  
Non-normative; illustrative capabilities; Service discovery.

---

## REM-08-292 — Signed capability document permitted

**Source**  
Section 46: “The service endpoint may publish a signed capability document.”

**Requirement**  
A Service endpoint MAY publish a signed capability document.

**Classification**  
Capability discovery; signed document; permission.

---

## REM-08-293 — Capabilities cannot override Identity Document authority

**Source**  
Section 46: “Capabilities must not override the Identity Document’s authority assignments.”

**Requirement**  
A capability document or capability claim MUST NOT override authority assignments in the Identity Document.

**Classification**  
Authority boundary; capability document; Identity Document.

---

## REM-08-294 — Different supported Relay versions are permitted

**Source**  
Section 47: “An application and provider may support different Relay versions.”

**Requirement**  
An application and Provider MAY support different Relay protocol versions.

**Classification**  
Version support; application; Provider; permission.

---

## REM-08-295 — Resolution exposes supported versions

**Source**  
Section 47: “Resolution should expose supported versions.”

**Requirement**  
Resolution SHOULD expose supported Relay protocol versions.

**Classification**  
Version discovery; resolution result; recommendation.

---

## REM-08-296 — Protocol-version document example is non-normative

**Source**  
Section 47 provides JSON containing `protocolVersions` values `relay-0.1` and `relay-0.2`.

**Requirement**  
**Non-normative Example:** a resolved document may expose supported versions in a `protocolVersions` array.

**Classification**  
Non-normative; illustrative JSON; protocol versions.

---

## REM-08-297 — Client selects a mutually supported version

**Source**  
Section 47: “The client selects a mutually supported version.”

**Requirement**  
The client MUST select a Relay protocol version supported by both the client and the Provider.

**Classification**  
Version negotiation; mutual support; client obligation.

**Notes**  
The source states this selection as an unqualified protocol behaviour rather than an optional strategy.

---

## REM-08-298 — No silent incompatible reinterpretation

**Source**  
Section 47: “A provider must not silently reinterpret data using incompatible semantics.”

**Requirement**  
A Provider MUST NOT silently reinterpret data using semantics incompatible with the selected Relay protocol version.

**Classification**  
Semantic integrity; version negotiation; Provider prohibition.

---

## REM-08-299 — Minimum accepted version identified for downgrade protection

**Source**  
Section 48 states that the Identity Document or Service Descriptor should identify the minimum accepted version.

**Requirement**  
For downgrade protection, the Identity Document or Service Descriptor SHOULD identify the minimum accepted Relay protocol version.

**Classification**  
Downgrade protection; minimum version; recommended metadata.

---

## REM-08-300 — Deprecated versions identified for downgrade protection

**Source**  
Section 48 states that the Identity Document or Service Descriptor should identify deprecated versions.

**Requirement**  
For downgrade protection, the Identity Document or Service Descriptor SHOULD identify deprecated Relay protocol versions.

**Classification**  
Downgrade protection; deprecated versions; recommended metadata.

---

## REM-08-301 — Transition period identified for downgrade protection

**Source**  
Section 48 states that the Identity Document or Service Descriptor should identify the transition period.

**Requirement**  
For downgrade protection, the Identity Document or Service Descriptor SHOULD identify the applicable version-transition period.

**Classification**  
Downgrade protection; transition period; recommended metadata.

---

## REM-08-302 — Required security profile identified for downgrade protection

**Source**  
Section 48 states that the Identity Document or Service Descriptor should identify the required security profile.

**Requirement**  
For downgrade protection, the Identity Document or Service Descriptor SHOULD identify the required security profile.

**Classification**  
Downgrade protection; security profile; recommended metadata.

---

## REM-08-303 — Unsafe downgrades rejected

**Source**  
Section 48: “Clients should reject unsafe downgrades.”

**Requirement**  
Clients SHOULD reject unsafe Relay protocol downgrades.

**Classification**  
Downgrade protection; client validation; recommendation.

---

## REM-08-304 — Resolution can succeed while a Service is unavailable

**Source**  
Section 49: “Resolution may succeed even when a service is unavailable.”

**Requirement**  
Resolution MAY succeed while a resolved Service is unavailable.

**Classification**  
Partial availability; successful resolution; permission.

---

## REM-08-305 — Service-availability conditions distinguished

**Source**  
Section 49 states that the result should distinguish identity resolution, Repository unavailability, authorisation unavailability, Provider migration and Service suspension.

**Requirement**  
A resolution result SHOULD distinguish successful identity resolution from Repository unavailability, authorisation-Service unavailability, Provider migration and Service suspension.

**Classification**  
Resolution result; availability state; condition distinction.

---

## REM-08-306 — Availability-condition strings are non-normative examples

**Source**  
Section 49 provides text labels for identity resolution and four Service conditions.

**Requirement**  
**Non-normative Examples:** condition labels may include `identity resolved`, `repository unavailable`, `authorization unavailable`, `provider migrating` and `service suspended`.

**Classification**  
Non-normative; illustrative labels; availability state.

---

## REM-08-307 — Service unavailability does not negate identity existence

**Source**  
Section 49: “An unavailable service does not mean the identity does not exist.”

**Requirement**  
A resolver or application MUST NOT interpret Service unavailability as proof that the Relay Identity does not exist.

**Classification**  
Existence invariant; Service unavailability; interpretation.

---

## REM-08-308 — Applications display the correct availability condition

**Source**  
Section 49: “Applications should display the correct condition.”

**Requirement**  
Applications SHOULD display the correct resolved availability condition.

**Classification**  
Application behaviour; condition display; recommendation.

---

## REM-08-309 — Unknown identity failure distinguished

**Source**  
Section 50 defines “Unknown identity” as failure to find any valid Identity Document.

**Requirement**  
A resolver SHOULD distinguish an **unknown identity** failure when no valid Identity Document can be found.

**Classification**  
Failure class; unknown identity; Identity Document.

---

## REM-08-310 — Invalid identifier failure distinguished

**Source**  
Section 50 defines “Invalid identifier” as input that does not follow a supported identifier format.

**Requirement**  
A resolver SHOULD distinguish an **invalid identifier** failure when the input does not follow a supported identifier format.

**Classification**  
Failure class; invalid identifier; input validation.

---

## REM-08-311 — Handle-not-found failure distinguished

**Source**  
Section 50 defines “Handle not found” as absence of a valid current handle binding.

**Requirement**  
A resolver SHOULD distinguish a **handle not found** failure when no valid current handle binding exists.

**Classification**  
Failure class; Handle; binding absence.

---

## REM-08-312 — Handle-disputed failure distinguished

**Source**  
Section 50 defines “Handle disputed” as the existence of conflicting valid-looking bindings.

**Requirement**  
A resolver SHOULD distinguish a **handle disputed** failure when conflicting valid-looking Handle bindings exist.

**Classification**  
Failure class; Handle dispute; conflicting bindings.

---

## REM-08-313 — Invalid-document-signature failure distinguished

**Source**  
Section 50 defines “Invalid document signature” as inability to authenticate the document.

**Requirement**  
A resolver SHOULD distinguish an **invalid document signature** failure when the resolved document cannot be authenticated.

**Classification**  
Failure class; document signature; authentication.

---

## REM-08-314 — Stale-document failure distinguished

**Source**  
Section 50 defines “Stale document” as a document for which a newer valid document is known.

**Requirement**  
A resolver SHOULD distinguish a **stale document** failure when a newer valid document is known.

**Classification**  
Failure class; stale document; freshness.

---

## REM-08-315 — Resolution-conflict failure distinguished

**Source**  
Section 50 defines “Resolution conflict” as competing valid-looking current documents.

**Requirement**  
A resolver SHOULD distinguish a **resolution conflict** failure when competing valid-looking current documents exist.

**Classification**  
Failure class; resolution conflict; competing documents.

---

## REM-08-316 — Service-unavailable failure distinguished

**Source**  
Section 50 defines “Service unavailable” as successful identity resolution with a Service that cannot currently be reached.

**Requirement**  
A resolver SHOULD distinguish a **Service unavailable** failure when the Relay Identity resolves but a Service cannot currently be reached.

**Classification**  
Failure class; Service unavailable; partial resolution.

---

## REM-08-317 — Identity-deactivated failure distinguished

**Source**  
Section 50 defines “Identity deactivated” as an intentionally inactive identity.

**Requirement**  
A resolver SHOULD distinguish an **identity deactivated** failure when the Relay Identity is intentionally inactive.

**Classification**  
Failure class; identity deactivation; lifecycle state.

---

## REM-08-318 — Identity-terminated failure distinguished

**Source**  
Section 50 defines “Identity terminated” as an identity that has been permanently retired.

**Requirement**  
A resolver SHOULD distinguish an **identity terminated** failure when the Relay Identity has been permanently retired.

**Classification**  
Failure class; identity termination; lifecycle state.

---

## REM-08-319 — Resolution-restricted failure distinguished

**Source**  
Section 50 defines “Resolution restricted” as legal, policy or privacy restrictions preventing a complete result.

**Requirement**  
A resolver SHOULD distinguish a **resolution restricted** failure when legal, policy or privacy restrictions prevent a complete resolution result.

**Classification**  
Failure class; restricted resolution; legal, policy or privacy constraint.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 46–50; Section 51 and later negative-caching requirements are excluded.
- Capability topics, JSON field names and availability-condition strings remain non-normative examples.

## Numbering verification

- Previous endpoint: `REM-08-290`.
- Current range: `REM-08-291` through `REM-08-319`.
- Twenty-nine identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All four recommended downgrade-protection metadata items and all eleven resolution failure classes remain independently traceable.
- Failure-class definitions preserve their source qualifications, including “valid-looking,” “current,” “currently” and the legal, policy or privacy alternatives.

## Normative-language verification

- Publishing a signed capability document and supporting different versions remain permissions.
- Capability claims cannot override Identity Document authority assignments.
- Version exposure, downgrade metadata, unsafe-downgrade rejection, availability distinction, condition display and failure-class distinction remain recommendations.
- Mutually supported version selection is retained as an unqualified client obligation; incompatible silent reinterpretation remains prohibited.

## Non-normative verification

- No capability vocabulary, capability-document schema, protocol-version JSON schema or availability-label vocabulary is standardised.
- The listed capability topics and example strings remain illustrative.

## Editorial verification

- Service availability is separated from Relay Identity existence.
- Partial Service failure remains distinguishable from identity-resolution failure.
- Version negotiation and downgrade protection retain separate controls.
