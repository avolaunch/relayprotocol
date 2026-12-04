# EA-05-08 — Discovery and Resolution Requirements Catalogue

## Part 23 — Compliance Scenario, Open Questions and Provisional v0.1 Decisions

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Discovery and Resolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This final part records the Discovery and Resolution compliance scenario, preserves the model's unresolved founder questions, accounts for every provisional Relay v0.1 decision without assigning ordinary catalogue identifiers to non-modal assumptions, and states the core principle.

The authoritative source remains `design-notes/08-discovery-and-resolution-model.md`.

---

# 2. Scope

This part covers Sections 86–89 and `REM-08-491` through `REM-08-536`, completing the verified REM-08 range.

---

# 3. Requirements

---

## REL-RES-242

### Title
Basic Discovery and Resolution Compliance Scenario

**Level:** Conformance  
**Normative Keyword:** **SHOULD**

### Statement

A basic Discovery and Resolution implementation **SHOULD** pass the Section 86 compliance scenario by demonstrating:

1. a Handle binding confirmed by both the Handle authority and Identity Document;
2. Handle resolution to the Relay Identifier followed by retrieval and verification of the current Identity Document;
3. Record URI resolution through the current Repository Service followed by Record retrieval;
4. a migration Identity Document retaining the existing Relay Identifier;
5. the migration Identity Document referencing its predecessor;
6. the migration Identity Document pointing Repository and authorisation Services to the destination Provider;
7. the migration Identity Document being signed by valid identity authority;
8. a stale application cache being corrected through a signed migration notice, Identity Document refresh, destination-Provider verification and cache update;
9. a preferred-Handle change that does not change the Relay Identifier;
10. existing relationships and Record URIs continuing to reference the unchanged Relay Identifier after the Handle change;
11. Handle reassignment not transferring historical Records, relationships or identity continuity to the new holder;
12. recovery from Provider failure through independent recovery authority publishing a replacement Identity Document;
13. resolver verification of the recovery chain before returning the recovery Provider as current; and
14. completion without creating a new Relay Identity or permanently depending on a former Provider.

### Rationale

The scenario tests end-to-end continuity, authority, migration, Handle and recovery behaviour without standardising its illustrative fixtures.

### Source
- REM-08-491
- REM-08-493
- REM-08-494
- REM-08-495
- REM-08-496
- REM-08-497
- REM-08-498
- REM-08-499
- REM-08-500
- REM-08-501
- REM-08-502
- REM-08-503
- REM-08-504
- REM-08-505
- REM-08-506
- `design-notes/08-discovery-and-resolution-model.md`, Section 86

### Related Invariants
- CI-01
- CI-02
- CI-03
- CI-05
- CI-08
- AI-02
- AI-06

---

## REL-RES-243

### Title
Provisional Hybrid First Implementation

**Level:** Provisional  
**Normative Keyword:** **MAY**

### Statement

**Provisional v0.1 Decision:** the first implementation **MAY** use a hybrid of domain verification, signed document chains and replicated resolver nodes.

### Rationale

The source explicitly permits a hybrid first implementation without selecting a final resolver-network architecture.

### Source
- REM-08-535
- `design-notes/08-discovery-and-resolution-model.md`, Section 88

### Related Invariants
- CI-08
- CI-12
- AI-07

---

## REL-RES-244

### Title
Core Discovery and Resolution Principle

**Level:** Constitutional  
**Normative Keyword:** **MUST / MUST NOT**

### Statement

Relay **MUST** resolve a permanent Relay Identity to its current Services and **MUST NOT** mistake the identity's current name, server or application for the identity itself.

### Rationale

The core rule separates permanent identity from every mutable discovery or hosting surface.

### Source
- REM-08-536
- `design-notes/08-discovery-and-resolution-model.md`, Section 89

### Related Invariants
- CI-01
- CI-02
- CI-03
- CI-05
- AI-01
- AI-02

---

# 4. Non-Normative, Unresolved and Provisional Accounting

## 4.1 Non-normative fixture

`REM-08-492` remains a non-normative test fixture; its named actors, Providers, identifiers, Handles and Record URI do not standardise literal values.

## 4.2 Open questions

The following remain **Open Questions** and are not resolved editorially:

- `REM-08-507`: Relay Identifier method.
- `REM-08-508`: authoritative Identity Document publication.
- `REM-08-509`: resolver-network architecture.
- `REM-08-510`: usable Provider-independent Root Authority custody.
- `REM-08-511`: standard Handle format.
- `REM-08-512`: released-Handle expiration or quarantine.
- `REM-08-513`: Handle-reassignment warning duration.
- `REM-08-514`: competing-chain resolution algorithm.
- `REM-08-515`: public-versus-authorised Service-detail disclosure.
- `REM-08-516`: recovery publication under multi-channel failure.
- `REM-08-517`: independent transparency-log use.
- `REM-08-518`: offline evidence and trust duration.

## 4.3 Provisional v0.1 decisions

The following non-modal assumptions remain explicitly **Provisional v0.1 Decisions** and generate no ordinary `REL-RES` identifier:

- `REM-08-519`: every identity has one permanent, non-semantic Relay Identifier.
- `REM-08-520`: Handles are optional, human-readable and replaceable.
- `REM-08-521`: domain-based Handles are supported.
- `REM-08-522`: Provider-issued Handles are allowed but treated as less portable.
- `REM-08-523`: Handle verification is bidirectional.
- `REM-08-524`: the Identity Document is signed and versioned.
- `REM-08-525`: each Identity Document references its predecessor.
- `REM-08-526`: Service locations are discovered through the current Identity Document.
- `REM-08-527`: applications store Relay Identifiers rather than permanent Provider URLs.
- `REM-08-528`: resolvers return independently verifiable documents.
- `REM-08-529`: multiple compatible resolver Services may exist.
- `REM-08-530`: the active Provider is not the sole identity-update authority.
- `REM-08-531`: migration notices are signed but not independently authoritative.
- `REM-08-532`: conflicting Identity Documents create a visible resolution-conflict state.
- `REM-08-533`: Record URI resolution first resolves the current Repository Service.
- `REM-08-534`: search and discovery remain separate from cryptographic resolution.

`REL-RES-243` preserves the sole explicit modal Section 88 decision, `REM-08-535`, with both its provisional status and `MAY` strength.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-08-491`–`536` appears in Source fields. The non-normative fixture, twelve open questions and sixteen non-modal provisional assumptions remain individually accounted for outside ordinary catalogue numbering. The fourteen scenario behaviours and objective are consolidated under their common SHOULD-level compliance test without changing their force.

---

# 6. Editorial QA

- Coverage: Sections 86–89; `REM-08-491`–`536`.
- Complete EA coverage: Sections 1–89; `REM-08-001`–`536`.
- Numbering: `REL-RES-242`–`244`, continuous after `REL-RES-241`.
- All fourteen scenario behaviours and its implementation objective remain represented.
- The illustrative scenario fixture remains non-normative.
- All twelve open questions remain unresolved.
- All seventeen v0.1 decisions remain explicitly provisional.
- Sixteen non-modal provisional assumptions remain unnumbered.
- The hybrid implementation retains its explicit MAY strength and provisional marker.
- The core principle retains both mandatory resolution and prohibition language.

---

# Editorial Review Notes

This part completes the Discovery and Resolution requirements catalogue without resolving founder questions or converting non-modal provisional v0.1 assumptions into ordinary protocol requirements.

The complete catalogue is ready for independent EA-05-08 review.
