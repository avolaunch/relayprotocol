# EA-05-08 — Discovery and Resolution Requirements Catalogue

## Part 18 — Resolver Hints, Offline Presentation and Freshness

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Discovery and Resolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines non-authoritative resolver hints, offline identity presentation, resolution freshness, high-risk refresh controls and identity-event notification boundaries.

The authoritative source remains `design-notes/08-discovery-and-resolution-model.md`.

---

# 2. Scope

This part covers Sections 61–65 and `REM-08-357` through `REM-08-373`. Section 66 and later resolver-security requirements are deferred.

---

# 3. Requirements

---

## REL-RES-158

### Title
Non-Authoritative Resolver Hint

**Level:** Interoperability  
**Normative Keyword:** **MAY**

### Statement

A Relay URI **MAY** contain a non-authoritative resolver hint.

### Rationale

A hint can improve routing without acquiring identity authority.

### Source
- REM-08-357
- `design-notes/08-discovery-and-resolution-model.md`, Section 61

### Related Invariants
- CI-03
- CI-08
- AI-01

---

## REL-RES-159

### Title
Hinted Resolver First

**Level:** Operational  
**Normative Keyword:** **MAY**

### Statement

A client **MAY** try the resolver identified by a resolver hint before other resolvers.

### Rationale

Trying the hinted resolver first is an optional performance optimisation.

### Source
- REM-08-359
- `design-notes/08-discovery-and-resolution-model.md`, Section 61

### Related Invariants
- CI-08
- AI-01

---

## REL-RES-160

### Title
Hinted Identity Document Verification

**Level:** Security  
**Normative Keyword:** **MUST**

### Statement

A client using a resolver hint **MUST** still verify the returned Identity Document.

### Rationale

Hint-selected routing cannot bypass authoritative document verification.

### Source
- REM-08-360
- `design-notes/08-discovery-and-resolution-model.md`, Section 61

### Related Invariants
- CI-03
- CI-08
- AI-06

---

## REL-RES-161

### Title
Offline Signed Identity Presentation

**Level:** Interoperability  
**Normative Keyword:** **MAY**

### Statement

A user **MAY** present a signed Relay identity package offline.

### Rationale

Offline presentation permits identity exchange when immediate network resolution is unavailable.

### Source
- REM-08-361
- `design-notes/08-discovery-and-resolution-model.md`, Section 62

### Related Invariants
- CI-01
- CI-08
- AI-01

---

## REL-RES-162

### Title
Offline Package Verification

**Level:** Security  
**Normative Keyword:** **MAY**

### Statement

A receiving device **MAY** verify a signed identity package without immediate network access.

### Rationale

Signed evidence can be checked offline while remaining subject to later freshness controls.

### Source
- REM-08-363
- `design-notes/08-discovery-and-resolution-model.md`, Section 62

### Related Invariants
- CI-08
- AI-06

---

## REL-RES-163

### Title
Later Online Refresh Before High-Risk Action

**Level:** Security  
**Normative Keyword:** **SHOULD**

### Statement

A receiving device **SHOULD** refresh an offline identity presentation online before a later high-risk action.

### Rationale

Later online resolution detects changes that an offline package cannot reveal.

### Source
- REM-08-364
- `design-notes/08-discovery-and-resolution-model.md`, Section 62

### Related Invariants
- CI-08
- CI-10
- AI-06

---

## REL-RES-164

### Title
Resolution Freshness Information

**Level:** Interoperability  
**Normative Keyword:** **SHOULD**

### Statement

A resolution result **SHOULD** include freshness information.

### Rationale

Freshness metadata helps clients decide when current evidence should be refreshed.

### Source
- REM-08-365
- `design-notes/08-discovery-and-resolution-model.md`, Section 63

### Related Invariants
- CI-08
- AI-01

---

## REL-RES-165

### Title
Risk-Based Refresh Intervals

**Level:** Application  
**Normative Keyword:** **MAY**

### Statement

Applications **MAY** use different resolution-refresh intervals based on risk.

### Rationale

The required freshness can vary with the consequence of the intended action.

### Source
- REM-08-367
- `design-notes/08-discovery-and-resolution-model.md`, Section 63

### Related Invariants
- CI-08
- AI-06
- AI-10

---

## REL-RES-166

### Title
Fresh Trusted Resolution Before High-Risk Action

**Level:** Security  
**Normative Keyword:** **SHOULD**

### Statement

Before a high-risk action, an application **SHOULD** perform fresh resolution through trusted sources.

### Rationale

High-consequence actions require current authoritative evidence rather than discovery or profile cache state.

### Source
- REM-08-369
- `design-notes/08-discovery-and-resolution-model.md`, Section 64

### Related Invariants
- CI-08
- AI-06

---

## REL-RES-167

### Title
Cached Profile Insufficient for High-Risk Action

**Level:** Security  
**Normative Keyword:** **MUST NOT**

### Statement

An application **MUST NOT** treat a cached profile result as sufficient resolution for a high-risk action.

### Rationale

Profile caches do not provide the freshness or authority required for high-risk decisions.

### Source
- REM-08-370
- `design-notes/08-discovery-and-resolution-model.md`, Section 64

### Related Invariants
- CI-03
- CI-08
- AI-06

---

## REL-RES-168

### Title
Identity-Event Subscription

**Level:** Application  
**Normative Keyword:** **MAY**

### Statement

Applications **MAY** subscribe to Relay Identity events.

### Rationale

Subscriptions can improve responsiveness to identity changes.

### Source
- REM-08-371
- `design-notes/08-discovery-and-resolution-model.md`, Section 65

### Related Invariants
- CI-08
- AI-01

---

## REL-RES-169

### Title
Event Notifications Do Not Replace Verification

**Level:** Security  
**Normative Keyword:** **MUST NOT**

### Statement

Identity-event notifications **MUST NOT** replace fresh resolution and verification.

### Rationale

A notification is a prompt to refresh evidence, not authoritative evidence itself.

### Source
- REM-08-373
- `design-notes/08-discovery-and-resolution-model.md`, Section 65

### Related Invariants
- CI-03
- CI-08
- AI-06

---

# 4. Non-Normative Material Accounting

`REM-08-358`, `362`, `366`, `368` and `372` remain illustrative resolver-hint URI syntax, offline-package contents, freshness fields, high-risk actions and event names. No URI parameter, package schema, freshness schema, exhaustive risk taxonomy or event vocabulary is standardised.

---

# 5. Consolidation and Traceability Record

All normative identifiers in `REM-08-357`–`373` appear in Source fields. Hint routing and verification, offline verification and later refresh, risk-based freshness, and notification limits remain independently traceable.

---

# 6. Editorial QA

- Coverage: Sections 61–65; `REM-08-357`–`373`.
- Numbering: `REL-RES-158`–`169`, continuous after `REL-RES-157`.
- Resolver hints remain expressly non-authoritative.
- Hinted Identity Documents remain subject to verification.
- The “offline,” “later,” “before a later high-risk action” and “based on risk” qualifications remain explicit.
- Fresh trusted resolution remains recommended before high-risk action.
- Cached profile results remain insufficient for high-risk action.
- Event notifications cannot replace fresh resolution and verification.
- All five non-normative entries remain outside the catalogue.

---

# Editorial Review Notes

This part permits routing and responsiveness optimisations while keeping every high-risk decision anchored in fresh, verified identity evidence.

This part is ready for founder review and later catalogue assembly.
