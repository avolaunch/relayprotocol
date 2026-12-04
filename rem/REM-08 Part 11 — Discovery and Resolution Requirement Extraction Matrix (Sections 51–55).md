# REM-08 Part 11 — Discovery and Resolution Requirement Extraction Matrix (Sections 51–55)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 51–55 of `design-notes/08-discovery-and-resolution-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-08 sequence from `REM-08-319`.

---

## Extraction scope

This part covers Sections 51–55: negative caching, privacy-preserving resolution, pseudonymous identities, legal-identity verification and Discovery Services.

Requirement identifiers continue at `REM-08-320`.

---

## REM-08-320 — Resolution failures may be negatively cached

**Source**  
Section 51: “Resolvers may cache failures such as: handle not found.”

**Requirement**  
Resolvers MAY cache resolution failures.

**Classification**  
Negative caching; resolver; permission.

---

## REM-08-321 — Handle-not-found cache entry is non-normative

**Source**  
Section 51 gives `handle not found` as an example of a cached failure.

**Requirement**  
**Non-normative Example:** a resolver may negatively cache a `handle not found` result.

**Classification**  
Non-normative; illustrative cache entry; Handle resolution.

---

## REM-08-322 — Negative-cache lifetimes are short

**Source**  
Section 51: “Negative caching must use short lifetimes.”

**Requirement**  
Negative cache entries MUST use short lifetimes.

**Classification**  
Cache control; negative result; mandatory lifetime constraint.

---

## REM-08-323 — Alternate-resolver retry for high-authority clients

**Source**  
Section 51: “High-authority clients should retry through another resolver when appropriate.”

**Requirement**  
High-authority clients SHOULD retry a failed resolution through another resolver when appropriate.

**Classification**  
High-authority client; alternate resolver; qualified recommendation.

---

## REM-08-324 — Public-resolution privacy exposures are non-normative examples

**Source**  
Section 52 states that public resolution may reveal current Provider, Service regions, identity activity, migration history and Handle associations.

**Requirement**  
**Non-normative Privacy Considerations:** public resolution may reveal a current Provider, Service regions, identity activity, migration history or Handle associations.

**Classification**  
Non-normative; privacy exposure; public resolution.

---

## REM-08-325 — Some identities can require privacy

**Source**  
Section 52: “Some identities may require privacy.”

**Requirement**  
A Relay Identity MAY have privacy requirements affecting resolution disclosure.

**Classification**  
Privacy requirement; Relay Identity; permission.

---

## REM-08-326 — Privacy-preserving approaches are non-normative options

**Source**  
Section 52 lists a minimal public Identity Document, restricted Service details, privacy-preserving indirection, separate public and private descriptors, encrypted endpoint disclosure and pseudonymous identities.

**Requirement**  
**Non-normative Design Options:** privacy-preserving resolution may use a minimal public Identity Document, restricted Service details, privacy-preserving indirection, separate public and private Service Descriptors, encrypted endpoint disclosure to authorised applications or pseudonymous Relay Identities.

**Classification**  
Non-normative; privacy design options; resolution disclosure.

---

## REM-08-327 — Relay v0.1 limits public resolution disclosure

**Source**  
Section 52: “Relay v0.1 should expose only information required for public interoperability.”

**Requirement**  
Relay v0.1 public resolution SHOULD expose only information required for public interoperability.

**Classification**  
v0.1 privacy; data minimisation; recommendation.

---

## REM-08-328 — Legal name not required for Relay Identity

**Source**  
Section 53: “A Relay Identity does not need to reveal a legal name.”

**Requirement**  
A Relay Identity MUST NOT be required to reveal a legal name as a condition of Relay resolution.

**Classification**  
Pseudonymity; legal name; resolution constraint.

**Notes**  
This extraction preserves the source's unqualified non-requirement and does not prohibit voluntary, authorised credential disclosure.

---

## REM-08-329 — Pseudonymous-identity properties are non-normative examples

**Source**  
Section 53 states that a pseudonymous identity may still have a stable Relay Identifier, verified pseudonymous Handle, Repository, relationships, reputation and application grants.

**Requirement**  
**Non-normative Examples:** a pseudonymous Relay Identity may have a stable Relay Identifier, verified pseudonymous Handle, Repository, relationships, reputation and application grants.

**Classification**  
Non-normative; pseudonymous identity; illustrative properties.

---

## REM-08-330 — Pseudonymous resolution proves identity continuity

**Source**  
Section 53: “Resolution proves continuity of the pseudonymous identity, not the real-world identity behind it.”

**Requirement**  
Resolution of a pseudonymous Relay Identity MUST establish continuity of that pseudonymous identity and MUST NOT, by itself, be treated as proof of the real-world identity behind it.

**Classification**  
Pseudonymous continuity; proof boundary; real-world identity.

---

## REM-08-331 — Legal-identity credentials permitted

**Source**  
Section 54: “An identity may optionally hold credentials asserting legal identity.”

**Requirement**  
A Relay Identity MAY hold credentials asserting legal identity.

**Classification**  
Legal identity; credential; permission.

---

## REM-08-332 — Legal-identity credentials remain separate from resolution

**Source**  
Section 54: “These credentials are separate from resolution.”

**Requirement**  
Credentials asserting legal identity MUST remain separate from Relay resolution.

**Classification**  
Separation of concerns; legal-identity credential; resolution.

---

## REM-08-333 — Resolver does not expose sensitive legal identity merely upon resolution

**Source**  
Section 54: “The resolver should not expose sensitive legal identity information merely because an application can resolve the Relay Identifier.”

**Requirement**  
A resolver SHOULD NOT expose sensitive legal-identity information merely because an application can resolve the Relay Identifier.

**Classification**  
Privacy; sensitive legal identity; resolver recommendation.

---

## REM-08-334 — Applications request appropriate credential access

**Source**  
Section 54: “Applications requiring identity verification should request appropriate credential access.”

**Requirement**  
Applications requiring legal-identity verification SHOULD request access to the appropriate credential.

**Classification**  
Application behaviour; identity verification; credential access.

---

## REM-08-335 — Discovery Service permitted

**Source**  
Section 55: “A Discovery Service may allow users to search by” name, Handle, organisation, topic, credential or public-profile content.

**Requirement**  
A Discovery Service MAY allow users to search by name, Handle, organisation, topic, credential or public-profile content.

**Classification**  
Discovery Service; search fields; permission.

---

## REM-08-336 — Search results include Relay Identifier

**Source**  
Section 55: “Search results should include the Relay Identifier.”

**Requirement**  
Discovery Service search results SHOULD include the Relay Identifier.

**Classification**  
Search result; Relay Identifier; recommendation.

---

## REM-08-337 — Search-result ranking permitted

**Source**  
Section 55: “The search service may rank results.”

**Requirement**  
A Discovery Service MAY rank search results.

**Classification**  
Search ranking; Discovery Service; permission.

---

## REM-08-338 — Ranking does not establish identity authority

**Source**  
Section 55: “ranking does not establish identity authority.”

**Requirement**  
Discovery Service ranking MUST NOT be treated as establishing identity authority.

**Classification**  
Authority boundary; search ranking; identity authority.

---

## REM-08-339 — Selected discovery result can be verified through resolution

**Source**  
Section 55: “A user should be able to verify the selected result through resolution.”

**Requirement**  
A user SHOULD be able to verify a selected Discovery Service result through Relay resolution.

**Classification**  
Discovery verification; user capability; recommendation.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 51–55; Section 56 and later Discovery-result requirements are excluded.
- Failure strings, public-resolution exposures, privacy mechanisms and pseudonymous-identity properties remain non-normative examples or options.

## Numbering verification

- Previous endpoint: `REM-08-319`.
- Current range: `REM-08-320` through `REM-08-339`.
- Twenty identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- Privacy exposure, disclosure minimisation, pseudonymous continuity and legal-credential access remain independently traceable.
- “High-authority” and “when appropriate” remain explicit qualifications on alternate-resolver retry.

## Normative-language verification

- Negative caching, privacy requirements, legal-identity credentials, Discovery Services and result ranking remain permissions.
- Negative-cache lifetimes remain mandatory and Relay v0.1 public disclosure remains recommended to be minimal.
- Pseudonymous continuity is separated from real-world identity proof.
- Sensitive legal identity is not exposed merely upon successful resolution; applications request appropriate credential access.

## Non-normative verification

- No negative-cache duration, privacy mechanism, pseudonymous profile shape or Discovery Service search schema is selected.
- The Handle failure string, exposure list, privacy approaches and pseudonymous properties remain illustrative.

## Editorial verification

- Ranking remains non-authoritative.
- Selected discovery results remain verifiable through resolution.
- Legal-identity credentials remain separate from resolution.
