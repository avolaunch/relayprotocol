# REM-08 Part 18 — Discovery and Resolution Requirement Extraction Matrix (Sections 86–89)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 86–89 of `design-notes/08-discovery-and-resolution-model.md`.

The authoritative design source remains the sole normative source. This final REM-08 part continues the sequence from `REM-08-490`.

---

## Extraction scope

This part covers the compliance scenario, open design questions, provisional Relay v0.1 decisions and the core Discovery and Resolution principle.

Requirement identifiers continue at `REM-08-491`.

---

## REM-08-491 — Basic implementation passes the compliance scenario

**Source**  
Section 86: “A basic Discovery and Resolution implementation should pass the following test.”

**Requirement**  
A basic Discovery and Resolution implementation SHOULD pass the Section 86 compliance scenario.

**Classification**  
Compliance scenario; implementation; recommendation.

---

## REM-08-492 — Scenario identities and values are non-normative fixtures

**Source**  
Section 86 uses Alice, Application X, Providers A–C, example identifiers, Handles and a Record URI.

**Requirement**  
**Non-normative Test Fixture:** the named actors, Providers, Relay Identifier, Handles and Record URI illustrate the compliance scenario and do not standardise literal values.

**Classification**  
Non-normative; compliance fixture; illustrative values.

---

## REM-08-493 — Compliance scenario verifies bidirectional Handle binding

**Source**  
Section 86 states that Alice's domain and Identity Document both confirm the Handle binding.

**Requirement**  
The compliance scenario SHOULD demonstrate a Handle binding confirmed by both the Handle authority and the Identity Document.

**Classification**  
Compliance scenario; bidirectional Handle verification; recommendation.

---

## REM-08-494 — Compliance scenario resolves Handle and verifies current document

**Source**  
Section 86 states that Application X resolves Alice's Handle to her Relay Identifier, then retrieves and verifies her current Identity Document.

**Requirement**  
The compliance scenario SHOULD demonstrate Handle resolution to the Relay Identifier followed by retrieval and verification of the current Identity Document.

**Classification**  
Compliance scenario; Handle resolution; Identity Document verification.

---

## REM-08-495 — Compliance scenario resolves Record URI through current Repository

**Source**  
Section 86 states that Application X resolves Alice's current Repository Service and retrieves the Record identified by a Record URI.

**Requirement**  
The compliance scenario SHOULD demonstrate Record URI resolution through the Relay Identity's current Repository Service followed by Record retrieval.

**Classification**  
Compliance scenario; Record URI; Repository resolution.

---

## REM-08-496 — Migration document retains Relay Identifier

**Source**  
Section 86 states that the post-migration Identity Document retains `rid:relay:alice`.

**Requirement**  
In the compliance scenario, a migration Identity Document SHOULD retain the existing Relay Identifier.

**Classification**  
Compliance scenario; migration; identifier continuity.

---

## REM-08-497 — Migration document references predecessor

**Source**  
Section 86 states that the post-migration Identity Document references the previous document.

**Requirement**  
In the compliance scenario, a migration Identity Document SHOULD reference its predecessor.

**Classification**  
Compliance scenario; migration; document chain.

---

## REM-08-498 — Migration document updates Service locations

**Source**  
Section 86 states that the post-migration Identity Document points Repository and authorisation Services to Provider B.

**Requirement**  
In the compliance scenario, a migration Identity Document SHOULD point Repository and authorisation Services to the destination Provider.

**Classification**  
Compliance scenario; migration; Service location.

---

## REM-08-499 — Migration document signed by valid identity authority

**Source**  
Section 86 states that the post-migration Identity Document is signed by valid identity authority.

**Requirement**  
In the compliance scenario, a migration Identity Document SHOULD be signed by valid identity authority.

**Classification**  
Compliance scenario; migration; authority signature.

---

## REM-08-500 — Stale application cache is refreshed and verified

**Source**  
Section 86 states that Provider A returns a signed migration notice and Application X refreshes the Identity Document, verifies Provider B and updates its cache.

**Requirement**  
The compliance scenario SHOULD demonstrate that a stale application cache is corrected by using a signed migration notice to trigger Identity Document refresh, destination-Provider verification and cache update.

**Classification**  
Compliance scenario; stale cache; migration notice.

---

## REM-08-501 — Handle change preserves Relay Identifier

**Source**  
Section 86 states that Alice changes her preferred Handle while her Relay Identifier remains unchanged.

**Requirement**  
The compliance scenario SHOULD demonstrate that a preferred-Handle change does not change the Relay Identifier.

**Classification**  
Compliance scenario; Handle change; identifier continuity.

---

## REM-08-502 — Existing references survive Handle change

**Source**  
Section 86 states that existing relationships and Record URIs continue to refer to Alice's Relay Identifier after her Handle changes.

**Requirement**  
The compliance scenario SHOULD demonstrate that existing relationships and Record URIs continue to reference the unchanged Relay Identifier after a Handle change.

**Classification**  
Compliance scenario; persistent reference; Handle change.

---

## REM-08-503 — Handle reassignment does not transfer history

**Source**  
Section 86 states that historical Records and relationships remain linked to Alice's Relay Identifier and do not transfer to the old Handle's new holder.

**Requirement**  
The compliance scenario SHOULD demonstrate that Handle reassignment does not transfer historical Records, relationships or identity continuity to the new Handle holder.

**Classification**  
Compliance scenario; Handle reassignment; historical continuity.

---

## REM-08-504 — Provider failure recovery remains independently authoritative

**Source**  
Section 86 states that Alice uses independent recovery authority to publish a new Identity Document pointing to Provider C.

**Requirement**  
The compliance scenario SHOULD demonstrate recovery from Provider failure through independent recovery authority publishing a replacement Identity Document.

**Classification**  
Compliance scenario; Provider failure; recovery authority.

---

## REM-08-505 — Resolvers verify recovery chain before returning new Provider

**Source**  
Section 86 states that resolvers verify the recovery chain and return Provider C as current.

**Requirement**  
The compliance scenario SHOULD demonstrate resolver verification of the recovery chain before returning the recovery Provider as current.

**Classification**  
Compliance scenario; recovery chain; resolver verification.

---

## REM-08-506 — Basic objective preserves identity and Provider independence

**Source**  
Section 86 states that the basic objective is satisfied when the events occur without creating a new identity or depending permanently on a former Provider.

**Requirement**  
A basic Discovery and Resolution implementation SHOULD complete the compliance scenario without creating a new Relay Identity and without permanent dependence on a former Provider.

**Classification**  
Compliance objective; identity continuity; Provider independence.

---

## REM-08-507 — Relay Identifier method remains unresolved

**Source**  
Section 87.1 asks whether Relay should define a new identifier method or adopt an existing decentralised identifier format.

**Requirement**  
**Open Question:** whether Relay defines a new identifier method or adopts an existing decentralised identifier format remains unresolved.

**Classification**  
Unresolved; Relay Identifier method; design choice.

---

## REM-08-508 — Authoritative document publication remains unresolved

**Source**  
Section 87.2 asks where the current Identity Document is published so the active Provider cannot block migration.

**Requirement**  
**Open Question:** the authoritative publication location for the current Identity Document, including resistance to active-Provider migration blocking, remains unresolved.

**Classification**  
Unresolved; document publication; migration independence.

---

## REM-08-509 — Resolver network architecture remains unresolved

**Source**  
Section 87.3 asks whether Relay should use replicated resolvers, a transparency log, domain resolution, an existing identifier network or a hybrid.

**Requirement**  
**Open Question:** the resolver-network architecture remains unresolved, including independent replication, transparency logging, domain-based resolution, an existing identifier network or a hybrid.

**Classification**  
Unresolved; resolver network; architecture.

---

## REM-08-510 — Root Authority custody remains unresolved

**Source**  
Section 87.4 asks how ordinary users retain Provider-independent identity authority without managing raw cryptographic keys.

**Requirement**  
**Open Question:** usable custody of Provider-independent Root Authority without requiring ordinary users to manage raw cryptographic keys remains unresolved.

**Classification**  
Unresolved; Root Authority; key custody.

---

## REM-08-511 — Handle format remains unresolved

**Source**  
Section 87.5 asks whether Relay should standardise domain Handles, `@user@domain` Handles, both or another form.

**Requirement**  
**Open Question:** the standard Relay Handle format remains unresolved.

**Classification**  
Unresolved; Handle format; standardisation.

---

## REM-08-512 — Handle expiration remains unresolved

**Source**  
Section 87.6 asks how quickly a released Handle should become available for reassignment.

**Requirement**  
**Open Question:** the expiration or quarantine interval before released-Handle reassignment remains unresolved.

**Classification**  
Unresolved; Handle expiration; reassignment.

---

## REM-08-513 — Handle-reassignment warning duration remains unresolved

**Source**  
Section 87.7 asks how long applications should warn that a Handle has changed owners.

**Requirement**  
**Open Question:** the duration of application warnings following Handle reassignment remains unresolved.

**Classification**  
Unresolved; reassignment warning; application behaviour.

---

## REM-08-514 — Resolver-disagreement algorithm remains unresolved

**Source**  
Section 87.8 asks which exact algorithm clients should use for competing document chains.

**Requirement**  
**Open Question:** the exact client algorithm for resolving competing Identity Document chains remains unresolved.

**Classification**  
Unresolved; resolver disagreement; conflict algorithm.

---

## REM-08-515 — Identity Document privacy boundary remains unresolved

**Source**  
Section 87.9 asks which Service details must be public and which may be disclosed only to authorised applications.

**Requirement**  
**Open Question:** the public-versus-authorised disclosure boundary for Identity Document Service details remains unresolved.

**Classification**  
Unresolved; Identity Document privacy; Service disclosure.

---

## REM-08-516 — Recovery publication fallback remains unresolved

**Source**  
Section 87.10 asks how a controller publishes a recovery Identity Document when the Provider is gone, the domain expired and normal devices are lost.

**Requirement**  
**Open Question:** recovery-document publication when the Provider, domain and normal devices are unavailable remains unresolved.

**Classification**  
Unresolved; recovery publication; multi-channel failure.

---

## REM-08-517 — Transparency-log use remains unresolved

**Source**  
Section 87.11 asks whether high-authority Identity Document updates should be published to independent transparency logs.

**Requirement**  
**Open Question:** whether high-authority Identity Document updates are published to independent transparency logs remains unresolved.

**Classification**  
Unresolved; transparency log; high-authority update.

---

## REM-08-518 — Offline evidence and trust duration remain unresolved

**Source**  
Section 87.12 asks what minimum evidence an offline identity package should contain and how long it may be trusted.

**Requirement**  
**Open Question:** the minimum offline identity evidence and maximum offline trust duration remain unresolved.

**Classification**  
Unresolved; offline resolution; evidence and freshness.

---

## REM-08-519 — Permanent non-semantic identifier is provisional

**Source**  
Section 88 provisionally assumes every identity has one permanent, non-semantic Relay Identifier.

**Requirement**  
**Provisional v0.1 Decision:** every Relay Identity has one permanent, non-semantic Relay Identifier.

**Classification**  
Provisional; v0.1; identifier permanence.

---

## REM-08-520 — Handle properties are provisional

**Source**  
Section 88 provisionally assumes Handles are optional, human-readable and replaceable.

**Requirement**  
**Provisional v0.1 Decision:** Handles are optional, human-readable and replaceable.

**Classification**  
Provisional; v0.1; Handle properties.

---

## REM-08-521 — Domain Handles are provisionally supported

**Source**  
Section 88 provisionally assumes domain-based Handles are supported.

**Requirement**  
**Provisional v0.1 Decision:** Relay supports domain-based Handles.

**Classification**  
Provisional; v0.1; domain Handle.

---

## REM-08-522 — Provider-issued Handles are provisionally less portable

**Source**  
Section 88 provisionally assumes Provider-issued Handles are allowed but treated as less portable.

**Requirement**  
**Provisional v0.1 Decision:** Provider-issued Handles are permitted but treated as less portable.

**Classification**  
Provisional; v0.1; Provider-issued Handle.

---

## REM-08-523 — Bidirectional Handle verification is provisional

**Source**  
Section 88 provisionally assumes Handle verification is bidirectional.

**Requirement**  
**Provisional v0.1 Decision:** Handle verification is bidirectional.

**Classification**  
Provisional; v0.1; Handle verification.

---

## REM-08-524 — Signed and versioned Identity Document is provisional

**Source**  
Section 88 provisionally assumes the Identity Document is signed and versioned.

**Requirement**  
**Provisional v0.1 Decision:** the Identity Document is signed and versioned.

**Classification**  
Provisional; v0.1; Identity Document.

---

## REM-08-525 — Predecessor reference is provisional

**Source**  
Section 88 provisionally assumes each Identity Document references its predecessor.

**Requirement**  
**Provisional v0.1 Decision:** each Identity Document references its predecessor.

**Classification**  
Provisional; v0.1; document chain.

---

## REM-08-526 — Service discovery through current document is provisional

**Source**  
Section 88 provisionally assumes Service locations are discovered through the current Identity Document.

**Requirement**  
**Provisional v0.1 Decision:** Service locations are discovered through the current Identity Document.

**Classification**  
Provisional; v0.1; Service discovery.

---

## REM-08-527 — Applications store Relay Identifiers provisionally

**Source**  
Section 88 provisionally assumes applications store Relay Identifiers rather than permanent Provider URLs.

**Requirement**  
**Provisional v0.1 Decision:** applications store Relay Identifiers rather than treating Provider URLs as permanent references.

**Classification**  
Provisional; v0.1; application storage.

---

## REM-08-528 — Independently verifiable resolver documents are provisional

**Source**  
Section 88 provisionally assumes resolvers return independently verifiable documents.

**Requirement**  
**Provisional v0.1 Decision:** resolvers return independently verifiable documents.

**Classification**  
Provisional; v0.1; resolver output.

---

## REM-08-529 — Multiple compatible resolvers are provisional

**Source**  
Section 88 provisionally assumes several compatible resolver Services may exist.

**Requirement**  
**Provisional v0.1 Decision:** multiple compatible resolver Services may exist.

**Classification**  
Provisional; v0.1; resolver diversity.

---

## REM-08-530 — Active Provider is not sole update authority provisionally

**Source**  
Section 88 provisionally assumes the active Provider is not the sole identity-update authority.

**Requirement**  
**Provisional v0.1 Decision:** the active Provider is not the sole identity-update authority.

**Classification**  
Provisional; v0.1; Provider independence.

---

## REM-08-531 — Signed migration notices remain non-authoritative provisionally

**Source**  
Section 88 provisionally assumes migration notices are signed but not independently authoritative.

**Requirement**  
**Provisional v0.1 Decision:** migration notices are signed but are not independently authoritative.

**Classification**  
Provisional; v0.1; migration notice.

---

## REM-08-532 — Visible conflict state is provisional

**Source**  
Section 88 provisionally assumes conflicting Identity Documents create a visible resolution-conflict state.

**Requirement**  
**Provisional v0.1 Decision:** conflicting Identity Documents create a visible resolution-conflict state.

**Classification**  
Provisional; v0.1; conflict visibility.

---

## REM-08-533 — Record URI resolution order is provisional

**Source**  
Section 88 provisionally assumes Record URIs are resolved by first resolving the identity's current Repository Service.

**Requirement**  
**Provisional v0.1 Decision:** Record URI resolution first resolves the Relay Identity's current Repository Service.

**Classification**  
Provisional; v0.1; Record URI resolution.

---

## REM-08-534 — Discovery remains separate from cryptographic resolution provisionally

**Source**  
Section 88 provisionally assumes search and discovery remain separate from cryptographic resolution.

**Requirement**  
**Provisional v0.1 Decision:** search and discovery remain separate from cryptographic resolution.

**Classification**  
Provisional; v0.1; separation of concerns.

---

## REM-08-535 — Hybrid first implementation is provisionally permitted

**Source**  
Section 88 provisionally assumes the first implementation may combine domain verification, signed document chains and replicated resolver nodes.

**Requirement**  
**Provisional v0.1 Decision:** the first implementation MAY use a hybrid of domain verification, signed document chains and replicated resolver nodes.

**Classification**  
Provisional; v0.1; implementation architecture.

---

## REM-08-536 — Core Discovery and Resolution principle

**Source**  
Section 89 states the model's core rule.

**Requirement**  
Relay MUST resolve a permanent Relay Identity to its current Services and MUST NOT mistake the identity's current name, server or application for the identity itself.

**Classification**  
Core principle; permanent identity; current Service resolution.

---

# Editorial QA record

## Scope verification

- Source coverage completes Sections 86–89 and therefore the complete Discovery and Resolution design note.
- The transition sentence introducing Model 09 is contextual and creates no REM-08 requirement.
- Compliance fixtures remain non-normative; test behaviours retain the source's recommendation strength.

## Numbering verification

- Previous endpoint: `REM-08-490`.
- Current range: `REM-08-491` through `REM-08-536`.
- Forty-six identifiers are continuous, unique and source ordered.
- Complete REM-08 range: `REM-08-001` through `REM-08-536`.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All compliance phases, 12 open questions, 17 provisional v0.1 decisions and the core principle remain independently traceable.
- Provider independence, identity continuity and non-transfer of Handle history remain explicit.

## Normative-language verification

- The compliance scenario remains a SHOULD-level test.
- No open question is resolved editorially.
- Every v0.1 assumption remains explicitly provisional.
- The core principle retains mandatory resolution and prohibition language.

## Non-normative verification

- Scenario actors, identifiers, Handles, Providers and Record URI remain test fixtures rather than standardised literal values.
- Resolver-network and first-implementation options are not promoted beyond their source status.

## Editorial verification

- Complete source coverage ends at Section 89.
- The next editorial control is an independent REM-08 extraction review, not additional extraction.
