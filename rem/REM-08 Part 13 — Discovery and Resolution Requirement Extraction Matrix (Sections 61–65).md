# REM-08 Part 13 — Discovery and Resolution Requirement Extraction Matrix (Sections 61–65)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 61–65 of `design-notes/08-discovery-and-resolution-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-08 sequence from `REM-08-356`.

---

## Extraction scope

This part covers Sections 61–65: resolver hints, offline identity presentation, resolution freshness, high-risk resolution and resolution-event notifications.

Requirement identifiers continue at `REM-08-357`.

---

## REM-08-357 — Non-authoritative resolver hint permitted

**Source**  
Section 61: “A Relay URI may contain a non-authoritative resolver hint.”

**Requirement**  
A Relay URI MAY contain a non-authoritative resolver hint.

**Classification**  
Relay URI; resolver hint; permission.

---

## REM-08-358 — Resolver-hint URI is non-normative

**Source**  
Section 61 provides a Relay URI with a `resolver` query parameter.

**Requirement**  
**Non-normative Example:** a Relay URI may carry a resolver hint in a `resolver` query parameter.

**Classification**  
Non-normative; illustrative URI; resolver hint.

---

## REM-08-359 — Hinted resolver may be tried first

**Source**  
Section 61: “The client may try that resolver first.”

**Requirement**  
A client MAY try the resolver identified by a resolver hint before other resolvers.

**Classification**  
Client routing; resolver hint; permission.

---

## REM-08-360 — Hinted result still verified

**Source**  
Section 61: “It must still verify the returned Identity Document.”

**Requirement**  
A client using a resolver hint MUST still verify the returned Identity Document.

**Classification**  
Identity Document verification; resolver hint; client obligation.

---

## REM-08-361 — Offline signed identity package permitted

**Source**  
Section 62: “A user may present a signed identity package offline.”

**Requirement**  
A user MAY present a signed Relay identity package offline.

**Classification**  
Offline presentation; signed package; permission.

---

## REM-08-362 — Offline-package contents are non-normative options

**Source**  
Section 62 states that an offline package could include a Relay Identifier, current Identity Document, Handle proof, freshness information, QR encoding and signature.

**Requirement**  
**Non-normative Design Options:** a signed offline identity package may include a Relay Identifier, current Identity Document, Handle proof, expiration or freshness information, QR encoding and a signature.

**Classification**  
Non-normative; offline-package contents; identity presentation.

---

## REM-08-363 — Offline package verification permitted

**Source**  
Section 62: “The receiving device may verify the package without immediate network access.”

**Requirement**  
A receiving device MAY verify a signed identity package without immediate network access.

**Classification**  
Offline verification; receiving device; permission.

---

## REM-08-364 — Online refresh before later high-risk action

**Source**  
Section 62: “It should refresh online later before high-risk actions.”

**Requirement**  
A receiving device SHOULD refresh an offline identity presentation online before a later high-risk action.

**Classification**  
Freshness; offline presentation; high-risk action.

---

## REM-08-365 — Resolution result includes freshness information

**Source**  
Section 63: “A resolution result should include freshness information.”

**Requirement**  
A resolution result SHOULD include freshness information.

**Classification**  
Resolution result; freshness metadata; recommendation.

---

## REM-08-366 — Freshness object is non-normative

**Source**  
Section 63 provides JSON with `resolvedAt`, `documentUpdatedAt` and `refreshAfter`.

**Requirement**  
**Non-normative Example:** freshness information may include resolution time, document-update time and a recommended refresh time.

**Classification**  
Non-normative; illustrative JSON; freshness fields.

---

## REM-08-367 — Risk-based refresh intervals permitted

**Source**  
Section 63: “Applications may use different refresh intervals based on risk.”

**Requirement**  
Applications MAY use different resolution-refresh intervals based on risk.

**Classification**  
Application policy; refresh interval; risk-based permission.

---

## REM-08-368 — High-risk action examples are non-normative

**Source**  
Section 64 lists Provider migration, Repository export, private-data access, key management, payment and authority delegation.

**Requirement**  
**Non-normative Examples:** high-risk actions may include Provider migration, Repository export, private-data access, key management, payment or authority delegation.

**Classification**  
Non-normative; illustrative high-risk actions; security.

---

## REM-08-369 — Fresh trusted resolution before high-risk actions

**Source**  
Section 64: “the application should perform fresh resolution through trusted sources.”

**Requirement**  
Before a high-risk action, an application SHOULD perform fresh resolution through trusted sources.

**Classification**  
High-risk action; fresh resolution; trusted source.

---

## REM-08-370 — Cached profile result insufficient for high-risk action

**Source**  
Section 64: “A cached profile result is not sufficient.”

**Requirement**  
An application MUST NOT treat a cached profile result as sufficient resolution for a high-risk action.

**Classification**  
High-risk action; cached profile; sufficiency prohibition.

---

## REM-08-371 — Identity-event subscription permitted

**Source**  
Section 65: “Applications may subscribe to identity events.”

**Requirement**  
Applications MAY subscribe to Relay Identity events.

**Classification**  
Event subscription; application; permission.

---

## REM-08-372 — Identity-event names are non-normative examples

**Source**  
Section 65 lists identity-document update, Provider change, key rotation, Handle addition or revocation, recovery and lifecycle events.

**Requirement**  
**Non-normative Examples:** identity events may report Identity Document updates, Provider changes, key rotation, Handle addition, Handle revocation, identity recovery or identity deactivation.

**Classification**  
Non-normative; illustrative event types; identity events.

---

## REM-08-373 — Event notifications do not replace fresh verification

**Source**  
Section 65 states that event notifications improve responsiveness but “do not replace fresh resolution and verification.”

**Requirement**  
Identity-event notifications MUST NOT replace fresh resolution and verification.

**Classification**  
Event notification; verification boundary; freshness.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 61–65; Section 66 and later resolver-security requirements are excluded.
- Resolver-hint syntax, offline-package contents, freshness JSON, high-risk actions and event names remain non-normative examples or options.

## Numbering verification

- Previous endpoint: `REM-08-356`.
- Current range: `REM-08-357` through `REM-08-373`.
- Seventeen identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- Hint routing and verification, offline verification and refresh, risk-based freshness, and event-notification limits remain independently traceable.
- The source qualifications “offline,” “later,” “before high-risk actions” and “based on risk” remain explicit.

## Normative-language verification

- Resolver hints, hinted-first routing, offline presentation and verification, risk-based intervals, and event subscriptions remain permissions.
- Hinted Identity Documents remain subject to verification.
- Fresh trusted resolution remains recommended before high-risk action; cached profile results remain insufficient.
- Event notifications cannot replace fresh resolution and verification.

## Non-normative verification

- No resolver-hint syntax, offline-package schema, freshness schema, exhaustive high-risk-action list or event vocabulary is standardised.
- Example URI, JSON fields and event names remain illustrative.

## Editorial verification

- Resolver hints remain non-authoritative.
- Offline presentation remains compatible with later online freshness checks.
- Responsiveness mechanisms remain subordinate to fresh resolution and verification.
