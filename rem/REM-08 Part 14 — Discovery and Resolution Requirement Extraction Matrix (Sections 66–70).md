# REM-08 Part 14 — Discovery and Resolution Requirement Extraction Matrix (Sections 66–70)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 66–70 of `design-notes/08-discovery-and-resolution-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-08 sequence from `REM-08-373`.

---

## Extraction scope

This part covers Sections 66–70: resolver security, authentication and transparency, resolution rate limits, and bulk resolution.

Requirement identifiers continue at `REM-08-374`.

---

## REM-08-374 — Resolver protects against forged documents

**Source**  
Section 66 states that a resolver should protect against forged documents.

**Requirement**  
A resolver SHOULD protect against forged documents.

**Classification**  
Resolver security; document forgery; recommendation.

---

## REM-08-375 — Resolver protects against cache poisoning

**Source**  
Section 66 states that a resolver should protect against cache poisoning.

**Requirement**  
A resolver SHOULD protect against cache poisoning.

**Classification**  
Resolver security; cache poisoning; recommendation.

---

## REM-08-376 — Resolver protects against old-document replay

**Source**  
Section 66 states that a resolver should protect against replay of old documents.

**Requirement**  
A resolver SHOULD protect against replay of old documents.

**Classification**  
Resolver security; replay resistance; recommendation.

---

## REM-08-377 — Resolver protects against downgrade attacks

**Source**  
Section 66 states that a resolver should protect against downgrade attacks.

**Requirement**  
A resolver SHOULD protect against downgrade attacks.

**Classification**  
Resolver security; downgrade attack; recommendation.

---

## REM-08-378 — Resolver protects against malicious redirects

**Source**  
Section 66 states that a resolver should protect against malicious redirects.

**Requirement**  
A resolver SHOULD protect against malicious redirects.

**Classification**  
Resolver security; malicious redirect; recommendation.

---

## REM-08-379 — Resolver protects against denial of service

**Source**  
Section 66 states that a resolver should protect against denial of service.

**Requirement**  
A resolver SHOULD protect against denial-of-service attacks.

**Classification**  
Resolver security; denial of service; recommendation.

---

## REM-08-380 — Resolver protects against inconsistent responses

**Source**  
Section 66 states that a resolver should protect against inconsistent responses.

**Requirement**  
A resolver SHOULD protect against inconsistent responses.

**Classification**  
Resolver security; inconsistent response; recommendation.

---

## REM-08-381 — Resolver protects against privacy leakage

**Source**  
Section 66 states that a resolver should protect against privacy leakage.

**Requirement**  
A resolver SHOULD protect against privacy leakage.

**Classification**  
Resolver security; privacy leakage; recommendation.

---

## REM-08-382 — Resolver protects against identifier-enumeration abuse

**Source**  
Section 66 states that a resolver should protect against identifier enumeration abuse.

**Requirement**  
A resolver SHOULD protect against Relay Identifier enumeration abuse.

**Classification**  
Resolver security; identifier enumeration; recommendation.

---

## REM-08-383 — Resolver publishes supported methods

**Source**  
Section 66 states that resolvers should publish supported methods.

**Requirement**  
A resolver SHOULD publish its supported resolution methods.

**Classification**  
Resolver transparency; supported methods; recommendation.

---

## REM-08-384 — Resolver publishes caching policy

**Source**  
Section 66 states that resolvers should publish their caching policy.

**Requirement**  
A resolver SHOULD publish its caching policy.

**Classification**  
Resolver transparency; caching policy; recommendation.

---

## REM-08-385 — Resolver publishes audit policy

**Source**  
Section 66 states that resolvers should publish their audit policy.

**Requirement**  
A resolver SHOULD publish its audit policy.

**Classification**  
Resolver transparency; audit policy; recommendation.

---

## REM-08-386 — Resolver publishes signing keys

**Source**  
Section 66 states that resolvers should publish signing keys.

**Requirement**  
A resolver SHOULD publish its signing keys.

**Classification**  
Resolver authentication; signing keys; recommendation.

---

## REM-08-387 — Resolver publishes incident contact

**Source**  
Section 66 states that resolvers should publish an incident contact.

**Requirement**  
A resolver SHOULD publish an incident contact.

**Classification**  
Resolver operations; incident contact; recommendation.

---

## REM-08-388 — Resolver publishes availability status

**Source**  
Section 66 states that resolvers should publish availability status.

**Requirement**  
A resolver SHOULD publish its availability status.

**Classification**  
Resolver operations; availability status; recommendation.

---

## REM-08-389 — Signed resolver response permitted

**Source**  
Section 67: “A resolver may sign its response.”

**Requirement**  
A resolver MAY sign its response.

**Classification**  
Resolver authentication; response signature; permission.

---

## REM-08-390 — Resolver signature identifies the responding resolver

**Source**  
Section 67: “This proves which resolver provided the result.”

**Requirement**  
A valid resolver-response signature MUST establish which resolver provided the result.

**Classification**  
Resolver provenance; response signature; proof semantics.

---

## REM-08-391 — Application primarily verifies enclosed identity evidence

**Source**  
Section 67: “the application should primarily verify the enclosed identity evidence.”

**Requirement**  
An application SHOULD primarily verify the identity evidence enclosed in a resolver response.

**Classification**  
Application verification; identity evidence; recommendation.

---

## REM-08-392 — Resolver-signature uses are non-normative examples

**Source**  
Section 67 lists audit, dispute, inconsistent-behaviour detection and Service accountability as uses for a resolver signature.

**Requirement**  
**Non-normative Examples:** a resolver signature may support audit, dispute handling, detection of inconsistent resolver behaviour or Service accountability.

**Classification**  
Non-normative; signature uses; resolver accountability.

---

## REM-08-393 — Independent-resolver transparency publication permitted

**Source**  
Section 68: “An independent resolver may publish transparency information.”

**Requirement**  
An independent resolver MAY publish transparency information.

**Classification**  
Resolver transparency; independent resolver; permission.

---

## REM-08-394 — Transparency information is non-normative

**Source**  
Section 68 lists observed Identity Document versions, update times, conflict reports, resolver software version and signed Checkpoints.

**Requirement**  
**Non-normative Examples:** resolver transparency information may include observed Identity Document versions, update times, conflict reports, resolver software version or signed Checkpoints.

**Classification**  
Non-normative; transparency fields; inconsistency detection.

---

## REM-08-395 — Private identity details not exposed unnecessarily

**Source**  
Section 68: “Private identity details should not be exposed unnecessarily.”

**Requirement**  
Resolver transparency information SHOULD NOT expose private identity details unnecessarily.

**Classification**  
Privacy; resolver transparency; recommendation.

---

## REM-08-396 — Public-resolution rate limits permitted

**Source**  
Section 69: “Public resolution services may impose rate limits to prevent abuse.”

**Requirement**  
Public resolution Services MAY impose rate limits to prevent abuse.

**Classification**  
Rate limiting; abuse prevention; permission.

---

## REM-08-397 — Rate limiting cannot impose expensive proprietary dependency

**Source**  
Section 69: “Rate limiting must not make basic identity portability dependent on expensive proprietary access.”

**Requirement**  
Resolution rate limiting MUST NOT make basic identity portability dependent on expensive proprietary access.

**Classification**  
Portability; rate limiting; proprietary-access prohibition.

---

## REM-08-398 — Ecosystem permits diverse resolution paths

**Source**  
Section 69 states that the ecosystem should permit local, public and Provider-operated resolvers, cached verified documents and direct identity discovery.

**Requirement**  
The Relay ecosystem SHOULD permit local resolvers, multiple public resolvers, Provider-operated resolvers, cached verified documents and direct identity discovery.

**Classification**  
Resolver diversity; portability; ecosystem recommendation.

---

## REM-08-399 — Bulk-resolution need is non-normative context

**Source**  
Section 70 states that indexers and large applications may need bulk resolution.

**Requirement**  
**Non-normative Context:** indexers and large applications may require bulk resolution.

**Classification**  
Non-normative; deployment context; bulk resolution.

---

## REM-08-400 — Bulk-resolution operations permitted

**Source**  
Section 70 states that bulk resolution may support multiple Relay Identifiers, version checks, changed-since queries, batched key updates and migration detection.

**Requirement**  
A bulk-resolution interface MAY support multiple Relay Identifiers, document-version checks, changed-since queries, batched key updates or migration detection.

**Classification**  
Bulk resolution; interface operations; permission.

---

## REM-08-401 — Bulk resolution preserves individual verification guarantees

**Source**  
Section 70: “Bulk interfaces must preserve the same verification guarantees as individual resolution.”

**Requirement**  
Bulk-resolution interfaces MUST preserve the same verification guarantees as individual resolution.

**Classification**  
Bulk resolution; verification equivalence; mandatory invariant.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 66–70; Section 71 and later blocking requirements are excluded.
- Resolver-signature uses, transparency fields and bulk-resolution deployment context remain non-normative.

## Numbering verification

- Previous endpoint: `REM-08-373`.
- Current range: `REM-08-374` through `REM-08-401`.
- Twenty-eight identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All nine resolver threats and all six publication items remain independently traceable.
- The “independent” resolver scope and “unnecessarily” privacy qualification remain explicit.

## Normative-language verification

- Resolver signing, transparency publication, rate limiting and bulk operations remain permissions.
- Resolver security and operational publication controls remain recommendations.
- Identity evidence remains the application's primary verification target.
- Rate limiting cannot create expensive proprietary dependence; bulk resolution preserves individual verification guarantees.

## Non-normative verification

- No resolver implementation, signature-use policy, transparency schema, rate-limit value or bulk API shape is selected.
- Example uses, fields and deployment context remain illustrative.

## Editorial verification

- Resolver provenance is distinguished from enclosed identity-evidence verification.
- Transparency remains subject to privacy.
- Resolver diversity and portability remain protected under rate limiting.
