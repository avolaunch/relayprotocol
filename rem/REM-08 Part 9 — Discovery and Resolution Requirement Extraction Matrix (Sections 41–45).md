# REM-08 Part 9 — Discovery and Resolution Requirement Extraction Matrix (Sections 41–45)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 41–45 of `design-notes/08-discovery-and-resolution-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-08 sequence from `REM-08-264`.

---

## Extraction scope

This part covers Sections 41–45: compromised Root Authority, Service Descriptors, Service types, multiple endpoints and Repository authority endpoints.

Requirement identifiers continue at `REM-08-265`.

---

## REM-08-265 — Compromised-Root recovery controls are non-normative options

**Source**  
Section 41 lists recovery quorum, delay, device notification, challenge window, Checkpoint and independent publication.

**Requirement**  
**Non-normative Design Options:** compromised-Root recovery may use a configured recovery quorum, delay period, active-device notification, challenge window, trusted Checkpoint or Provider-independent publication.

**Classification**  
Non-normative; recovery options; compromised Root Authority.

---

## REM-08-266 — No instant full-state replacement from one compromised session

**Source**  
Section 41: “The system should not allow an attacker with one compromised session to replace the identity’s full resolution state instantly.”

**Requirement**  
The resolution system SHOULD NOT allow an attacker with one compromised session to replace a Relay Identity's complete resolution state instantly.

**Classification**  
Attack resistance; compromised session; resolution state.

---

## REM-08-267 — Service Descriptors permitted

**Source**  
Section 42: “An Identity Document may contain one or more Service Descriptors.”

**Requirement**  
An Identity Document MAY contain one or more Service Descriptors.

**Classification**  
Service discovery; Identity Document; permission.

---

## REM-08-268 — Service-Descriptor example is non-normative

**Source**  
Section 42 provides JSON for a Repository Service Descriptor.

**Requirement**  
**Non-normative Example:** a Service Descriptor may identify a service, type, endpoint, protocol versions and priority.

**Classification**  
Non-normative; illustrative descriptor; JSON.

---

## REM-08-269 — Service Descriptor may include service type

**Source**  
Section 42 states that a Service Descriptor may include a service type.

**Requirement**  
A Service Descriptor MAY include a service type.

**Classification**  
Optional descriptor field; service type; service discovery.

---

## REM-08-270 — Service Descriptor may include endpoint

**Source**  
Section 42 states that a Service Descriptor may include an endpoint.

**Requirement**  
A Service Descriptor MAY include an endpoint.

**Classification**  
Optional descriptor field; endpoint; service discovery.

---

## REM-08-271 — Service Descriptor may include protocol versions

**Source**  
Section 42 states that a Service Descriptor may include supported protocol versions.

**Requirement**  
A Service Descriptor MAY include supported protocol versions.

**Classification**  
Optional descriptor field; protocol versions; service discovery.

---

## REM-08-272 — Service Descriptor may include capabilities

**Source**  
Section 42 states that a Service Descriptor may include capabilities.

**Requirement**  
A Service Descriptor MAY include capabilities.

**Classification**  
Optional descriptor field; capabilities; service discovery.

---

## REM-08-273 — Service Descriptor may include priority

**Source**  
Section 42 states that a Service Descriptor may include a priority.

**Requirement**  
A Service Descriptor MAY include a priority.

**Classification**  
Optional descriptor field; priority; service discovery.

---

## REM-08-274 — Service Descriptor may include region

**Source**  
Section 42 states that a Service Descriptor may include a region.

**Requirement**  
A Service Descriptor MAY include a region.

**Classification**  
Optional descriptor field; region; service discovery.

---

## REM-08-275 — Service Descriptor may include encryption requirements

**Source**  
Section 42 states that a Service Descriptor may include encryption requirements.

**Requirement**  
A Service Descriptor MAY include encryption requirements.

**Classification**  
Optional descriptor field; encryption requirements; service discovery.

---

## REM-08-276 — Service Descriptor may include status

**Source**  
Section 42 states that a Service Descriptor may include a status.

**Requirement**  
A Service Descriptor MAY include a status.

**Classification**  
Optional descriptor field; status; service discovery.

---

## REM-08-277 — Service Descriptor may include expiration

**Source**  
Section 42 states that a Service Descriptor may include an expiration.

**Requirement**  
A Service Descriptor MAY include an expiration.

**Classification**  
Optional descriptor field; expiration; service discovery.

---

## REM-08-278 — Relay v0.1 service types permitted

**Source**  
Section 43 lists identity, repository, authorization, events, blobs, migration, recovery, credentials and public-profile types.

**Requirement**  
Relay v0.1 MAY recognise Identity, Repository, authorisation, events, Blob, migration, recovery, credential and public-profile Service types.

**Classification**  
v0.1 permission; Service type; extensibility.

**Notes**  
The source list does not establish an immutable closed vocabulary.

---

## REM-08-279 — Future Service types permitted

**Source**  
Section 43: “Future versions may add more service types.”

**Requirement**  
Future Relay versions MAY add Service types.

**Classification**  
Protocol evolution; Service type; permission.

---

## REM-08-280 — Unknown Service Descriptors preserved

**Source**  
Section 43: “Applications should ignore unknown service descriptors while preserving them.”

**Requirement**  
Applications SHOULD ignore unknown Service Descriptors for interpretation while preserving them.

**Classification**  
Forward compatibility; unknown descriptor; preservation.

---

## REM-08-281 — Multiple Service endpoints permitted

**Source**  
Section 44: “A service may expose several endpoints.”

**Requirement**  
A Relay Service MAY expose multiple endpoints.

**Classification**  
Multiple endpoints; service discovery; permission.

---

## REM-08-282 — Multiple-endpoint examples are non-normative

**Source**  
Section 44 lists primary/backup, replicas, read/write, public/private and version-specific endpoints.

**Requirement**  
**Non-normative Examples:** multiple endpoints may represent primary and backup, geographic replicas, read and write, public and private, or protocol-version-specific endpoints.

**Classification**  
Non-normative; illustrative endpoint roles; Service Descriptor.

---

## REM-08-283 — Descriptor identifies authoritative endpoint

**Source**  
Section 44 states that the descriptor must indicate which endpoint is authoritative.

**Requirement**  
A multiple-endpoint Service Descriptor MUST indicate which endpoint is authoritative.

**Classification**  
Mandatory endpoint metadata; authoritative endpoint; routing.

---

## REM-08-284 — Descriptor identifies read-only endpoints

**Source**  
Section 44 states that the descriptor must indicate which endpoints are read-only.

**Requirement**  
A multiple-endpoint Service Descriptor MUST indicate which endpoints are read-only.

**Classification**  
Mandatory endpoint metadata; read-only endpoints; routing.

---

## REM-08-285 — Descriptor identifies failover rules

**Source**  
Section 44 states that the descriptor must indicate failover rules.

**Requirement**  
A multiple-endpoint Service Descriptor MUST indicate failover rules.

**Classification**  
Mandatory endpoint metadata; failover rules; routing.

---

## REM-08-286 — Descriptor identifies priority

**Source**  
Section 44 states that the descriptor must indicate endpoint priority.

**Requirement**  
A multiple-endpoint Service Descriptor MUST indicate endpoint priority.

**Classification**  
Mandatory endpoint metadata; priority; routing.

---

## REM-08-287 — Descriptor identifies health status

**Source**  
Section 44 states that the descriptor must indicate health status where available.

**Requirement**  
A multiple-endpoint Service Descriptor MUST indicate health status where available.

**Classification**  
Mandatory endpoint metadata; health status; routing.

---

## REM-08-288 — Canonical-write Service identified

**Source**  
Section 45: “The Identity Document must clearly identify which service may accept canonical repository writes.”

**Requirement**  
The Identity Document MUST clearly identify which Service may accept canonical Repository writes.

**Classification**  
Repository authority; canonical write; Service Descriptor.

---

## REM-08-289 — Read-only mirror not canonical writer

**Source**  
Section 45: “A read-only mirror must not be mistaken for the canonical write provider.”

**Requirement**  
A read-only Repository mirror MUST NOT be represented or treated as the canonical write Provider.

**Classification**  
Authority boundary; read-only mirror; canonical Provider.

---

## REM-08-290 — Canonical-write descriptor example is non-normative

**Source**  
Section 45 provides JSON marking a Repository endpoint as `canonical-write`.

**Requirement**  
**Non-normative Example:** a Repository Service Descriptor may label its authority as `canonical-write`.

**Classification**  
Non-normative; illustrative authority label; Service Descriptor.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 41–45; Section 46 and later capability-discovery requirements are excluded.
- Recovery controls, descriptor JSON, endpoint roles and authority labels remain non-normative examples.

## Numbering verification

- Previous endpoint: `REM-08-264`.
- Current range: `REM-08-265` through `REM-08-290`.
- Twenty-six identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All nine optional descriptor fields and five required multiple-endpoint fields remain independently traceable.
- “Where available” remains explicit for health status.

## Normative-language verification

- Service Descriptors, fields and multiple endpoints remain permissions.
- Unknown descriptors are ignored for interpretation but preserved.
- Multiple-endpoint authority, read-only status, failover and priority remain mandatory metadata.
- The canonical-write Service is explicit, and a read-only mirror cannot be mistaken for it.

## Non-normative verification

- No compromised-Root recovery mechanism, descriptor schema, Service-type registry or endpoint role vocabulary is selected.
- The v0.1 Service-type list is extensible rather than closed.

## Editorial verification

- One compromised session cannot instantly replace the full resolution state.
- Service discovery remains forward compatible.
- Canonical Repository write authority remains distinguishable from read-only service.
