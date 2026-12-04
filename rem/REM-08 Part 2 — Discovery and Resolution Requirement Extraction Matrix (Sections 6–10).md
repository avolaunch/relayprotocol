# REM-08 Part 2 — Discovery and Resolution Requirement Extraction Matrix (Sections 6–10)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 6–10 of `design-notes/08-discovery-and-resolution-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-08 sequence from `REM-08-045`.

---

## Extraction scope

This part covers:

6. Resolution trust requirements
7. Discovery versus resolution
8. Human-readable handles
9. Domain-based handles
10. DNS verification

Requirement identifiers continue at `REM-08-046`.

---

## REM-08-046 — No unauthenticated Service Location trust

**Source**  
Section 6: “A resolver must not trust a service location merely because a server returned it.”

**Requirement**  
A resolver MUST NOT trust a Service Location merely because a server returned it.

**Classification**  
Resolution trust; Service Location; server-response boundary.

---

## REM-08-047 — Resolver verifies Requested Relay Identifier match

**Source**  
Section 6 states that the resolver should verify that the Identity Document names the requested Relay Identifier.

**Requirement**  
A resolver SHOULD verify that the Identity Document names the requested Relay Identifier.

**Classification**  
Recommended trust control; Identity binding; resolution verification.

---

## REM-08-048 — Resolver verifies Identity Document signature

**Source**  
Section 6 states that the resolver should verify that the Identity Document is correctly signed.

**Requirement**  
A resolver SHOULD verify that the Identity Document is correctly signed.

**Classification**  
Recommended trust control; signature validity; resolution verification.

---

## REM-08-049 — Resolver verifies Signing-authority validity

**Source**  
Section 6 states that the resolver should verify that the signing authority was valid.

**Requirement**  
A resolver SHOULD verify that the signing authority was valid.

**Classification**  
Recommended trust control; authority validity; resolution verification.

---

## REM-08-050 — Resolver verifies Identity Document succession

**Source**  
Section 6 states that the resolver should verify that the Identity Document supersedes the previous valid document.

**Requirement**  
A resolver SHOULD verify that the Identity Document supersedes the previous valid document.

**Classification**  
Recommended trust control; document continuity; resolution verification.

---

## REM-08-051 — Resolver verifies Handle binding

**Source**  
Section 6 states that the resolver should verify that the requested Handle is genuinely linked to the Relay Identity.

**Requirement**  
A resolver SHOULD verify that the requested Handle is genuinely linked to the Relay Identity.

**Classification**  
Recommended trust control; Handle verification; resolution verification.

---

## REM-08-052 — Resolver verifies Service Location membership

**Source**  
Section 6 states that the resolver should verify that the Service Locations belong to the current Identity Document.

**Requirement**  
A resolver SHOULD verify that the Service Locations belong to the current Identity Document.

**Classification**  
Recommended trust control; service authority; resolution verification.

---

## REM-08-053 — Resolver verifies Revocation and supersession status

**Source**  
Section 6 states that the resolver should verify that the Identity Document is not known to be revoked or superseded.

**Requirement**  
A resolver SHOULD verify that the Identity Document is not known to be revoked or superseded.

**Classification**  
Recommended trust control; document status; resolution verification.

---

## REM-08-054 — Discovery and resolution distinction

**Source**  
Section 7: “Relay should distinguish” Discovery from Resolution.

**Requirement**  
Relay SHOULD distinguish Discovery from Resolution.

**Classification**  
Conceptual distinction; discovery; verified resolution.

---

## REM-08-055 — Discovery definition

**Source**  
Section 7 defines Discovery as finding possible information about an Identity.

**Requirement**  
Discovery MUST be treated as the process of finding possible information about a Relay Identity, not as cryptographic resolution.

**Classification**  
Core definition; Discovery; candidate information.

---

## REM-08-056 — Discovery examples are non-normative

**Source**  
Section 7 lists searching by visible name, finding a Handle, locating a public profile and identifying possible matching Identities.

**Requirement**  
**Non-normative Examples:** Discovery may include visible-name search, Handle discovery, public-profile location or identification of possible matching Identities.

**Classification**  
Non-normative; illustrative Discovery activities; search.

---

## REM-08-057 — Resolution definition

**Source**  
Section 7 defines Resolution as cryptographically establishing the current operational Identity Document for a specific Relay Identifier or verified Handle.

**Requirement**  
Resolution MUST be treated as cryptographically establishing the current operational Identity Document for a specific Relay Identifier or verified Handle.

**Classification**  
Core definition; Resolution; cryptographic establishment.

---

## REM-08-058 — Multiple Discovery results permitted

**Source**  
Section 7: “Discovery may return several possible results.”

**Requirement**  
Discovery MAY return several possible Identity results.

**Classification**  
Discovery result cardinality; candidate matching; permission.

---

## REM-08-059 — Verified resolution result or clear failure

**Source**  
Section 7: “Resolution should produce one verified identity result or a clear failure.”

**Requirement**  
Resolution SHOULD produce one verified Identity result or a clear failure.

**Classification**  
Resolution result; failure semantics; verified Identity.

---

## REM-08-060 — Search ranking not Identity authority

**Source**  
Section 7: “Search ranking must not become identity authority.”

**Requirement**  
Search ranking MUST NOT become Identity authority.

**Classification**  
Authority boundary; search ranking; Discovery.

---

## REM-08-061 — Human-readable Handle purpose

**Source**  
Section 8: “A Relay handle exists to make identities usable by people.”

**Requirement**  
A Relay Handle MUST be treated as a human-readable usability layer for a Relay Identity.

**Classification**  
Handle purpose; human usability; Identity reference.

---

## REM-08-062 — Handle-form examples are non-normative

**Source**  
Section 8 lists domain-like, federated and Relay-domain Handle forms.

**Requirement**  
**Non-normative Examples:** a Relay Handle may use a domain-like, federated or Relay-domain form.

**Classification**  
Non-normative; illustrative Handle syntax; naming.

---

## REM-08-063 — Final Handle syntax remains open

**Source**  
Section 8: “The final syntax remains open.”

**Requirement**  
**Open Question:** the final Relay Handle syntax remains unresolved.

**Classification**  
Open Question; Handle syntax; naming.

**Notes**  
No Handle syntax is selected by this extraction.

---

## REM-08-064 — Handle not permanent Identity anchor

**Source**  
Section 8: “A handle must not be treated as the permanent identity anchor.”

**Requirement**  
A Relay Handle MUST NOT be treated as the permanent Identity anchor.

**Classification**  
Identity permanence; Handle boundary; durable reference.

---

## REM-08-065 — Handle resolves to Relay Identifier

**Source**  
Section 8: “The handle resolves to the Relay Identifier.”

**Requirement**  
A Relay Handle MUST resolve to a Relay Identifier.

**Classification**  
Handle resolution; Relay Identifier; Identity mapping.

---

## REM-08-066 — Relay Identifier authority independent of Handle possession

**Source**  
Section 8: “The Relay Identifier does not derive its authority from continued possession of the handle alone.”

**Requirement**  
A Relay Identifier MUST NOT derive its authority solely from continued possession of a Handle.

**Classification**  
Authority boundary; Handle possession; Relay Identifier.

---

## REM-08-067 — Domain-based Handle verification permission

**Source**  
Section 9: “A domain-based handle may be verified through DNS or a well-known resource.”

**Requirement**  
A domain-based Handle MAY be verified through DNS or a well-known resource.

**Classification**  
Domain Handle; verification permission; DNS and HTTPS.

---

## REM-08-068 — Domain-Handle example is non-normative

**Source**  
Section 9 illustrates `miles.example.com` as a domain-based Handle.

**Requirement**  
**Non-normative Example:** a domain-based Relay Handle may resemble `miles.example.com`.

**Classification**  
Non-normative; illustrative Handle; domain name.

---

## REM-08-069 — Domain-verification methods are non-normative

**Source**  
Section 9 lists DNS TXT, HTTPS identity file, domain-signed challenge, delegated subdomain and DNSSEC-supported assertion as possible methods.

**Requirement**  
**Non-normative Examples:** domain control may be verified using a DNS TXT record, HTTPS-hosted identity file, domain-signed challenge, delegated subdomain record or DNSSEC-supported assertion.

**Classification**  
Non-normative; illustrative verification methods; domain control.

---

## REM-08-070 — Domain Handle Provider independence

**Source**  
Section 9 states that a domain-based Handle provides useful independence from a Relay Provider when the person controls the domain separately.

**Requirement**  
**Non-normative Design Analysis:** a separately controlled domain-based Handle can provide useful independence from a Relay Provider.

**Classification**  
Non-normative; Provider independence; domain control.

---

## REM-08-071 — DNS assertion example is non-normative

**Source**  
Section 10 illustrates a `_relay` TXT record containing a Relay Identifier.

**Requirement**  
**Non-normative Example:** a DNS assertion may use a `_relay` TXT record that identifies a Relay Identifier.

**Classification**  
Non-normative; illustrative DNS record; Handle binding.

---

## REM-08-072 — DNS verification: Expected-domain publication

**Source**  
Section 10 states that a resolver may verify that the DNS record is published under the expected domain.

**Requirement**  
A resolver MAY verify that the DNS record is published under the expected domain.

**Classification**  
DNS verification permission; domain placement; Handle binding.

---

## REM-08-073 — DNS verification: Relay-Identifier agreement

**Source**  
Section 10 states that a resolver may verify that the Relay Identifier declared in DNS matches the Identity Document.

**Requirement**  
A resolver MAY verify that the Relay Identifier declared in DNS matches the Identity Document.

**Classification**  
DNS verification permission; identifier consistency; Handle binding.

---

## REM-08-074 — DNS verification: Identity-Document Handle claim

**Source**  
Section 10 states that a resolver may verify that the Identity Document also lists the domain as a verified Handle.

**Requirement**  
A resolver MAY verify that the Identity Document also lists the domain as a verified Handle.

**Classification**  
DNS verification permission; bidirectional claim; Handle binding.

---

## REM-08-075 — Bidirectional domain-Handle verification

**Source**  
Section 10: “Verification should be bidirectional.” The domain points to the Identity and the Identity also claims the domain.

**Requirement**  
Domain-based Handle verification SHOULD establish both that the domain points to the Relay Identity and that the Relay Identity claims the domain.

**Classification**  
Recommended verification; bidirectional binding; impersonation resistance.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 6–10; Section 11 HTTPS verification and later material are excluded.
- Discovery examples, Handle forms, domain methods and DNS record syntax remain non-normative.
- The final Handle syntax remains explicitly unresolved.

## Numbering verification

- Previous endpoint: `REM-08-045`.
- Current range: `REM-08-046` through `REM-08-075`.
- Thirty identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All seven recommended resolver trust checks and all three optional DNS checks remain independently traceable.
- Bidirectional verification retains both directions.

## Normative-language verification

- A returned Service Location is not trusted merely because a server returned it.
- Trust checks retain `SHOULD`; DNS checks retain `MAY`.
- Discovery may return candidates, while Resolution should produce one verified result or clear failure.
- Search ranking and Handle possession do not become Identity authority.

## Non-normative and unresolved verification

- Search, Handle, verification-method and DNS syntax examples remain non-normative.
- The final Handle syntax remains an Open Question.
- No DNS label, record schema, HTTPS resource or Handle syntax is selected.

## Editorial verification

- Discovery remains distinct from cryptographic Resolution.
- Handles remain usability layers rather than permanent Identity anchors.
- Domain verification remains bidirectional and Provider-independent in principle.
