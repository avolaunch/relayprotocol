# REM-13 Part 21 — Application and Client Compliance Requirement Extraction Matrix (Sections 101–105)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 101–105 of `design-notes/13-application-and-client-compliance-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-13 sequence from `REM-13-237`.

---

## Extraction scope

This part covers all twenty Application compliance invariants, the Publishing Application compliance scenario and three non-compliant examples.

Requirement identifiers continue at `REM-13-238`.

---

## REM-13-238 — No Application ownership of Relay Identity through access

**Source**  
Section 101, Invariant 1 states this rule must always remain true.

**Requirement**  
An Application **MUST NOT** own a Relay Identity merely because the user accesses the Identity through that Application.

**Classification**  
Application invariant; Relay Identity; access; ownership prohibition.

---

## REM-13-239 — No Application ownership of canonical Records created under user authority

**Source**  
Section 101, Invariant 2 states this rule must always remain true.

**Requirement**  
An Application **MUST NOT** own canonical Records merely because it creates them under user authority.

**Classification**  
Application invariant; canonical Record; user authority; ownership prohibition.

---

## REM-13-240 — Stable Record URI across Application replacement

**Source**  
Section 101, Invariant 3 states this rule must always remain true.

**Requirement**  
A Record URI **MUST** remain stable across Application replacement.

**Classification**  
Application invariant; Record URI; Application replacement; stability.

---

## REM-13-241 — Interface ownership without digital-continuity ownership

**Source**  
Section 101, Invariant 4 states this rule must always remain true.

**Requirement**  
An Application **MAY** own its interface and software, but **MUST NOT** own the user's canonical digital continuity.

**Classification**  
Application invariant; interface; software; canonical digital continuity; permission and prohibition.

---

## REM-13-242 — No undisclosed superior hidden source of user-created truth

**Source**  
Section 101, Invariant 5 states this rule must always remain true.

**Requirement**  
An Application's hidden internal database **MUST NOT** become an undisclosed superior source of user-created truth.

**Classification**  
Application invariant; hidden database; user-created truth; disclosure; prohibition.

---

## REM-13-243 — Non-portable state classification and disclosure

**Source**  
Section 101, Invariant 6 states this rule must always remain true.

**Requirement**  
Non-portable feature state **MUST** be classified and disclosed.

**Classification**  
Application invariant; non-portable state; classification; disclosure.

---

## REM-13-244 — No destruction of unknown valid Schemas and extensions

**Source**  
Section 101, Invariant 7 states this rule must always remain true.

**Requirement**  
Unknown valid Schemas and extensions **MUST NOT** be destroyed.

**Classification**  
Application invariant; unknown Schema; extension; validity; preservation.

---

## REM-13-245 — Local draft not canonical before Repository acceptance

**Source**  
Section 101, Invariant 8 states this rule must always remain true.

**Requirement**  
A local draft **MUST NOT** be treated as canonical until the Repository accepts it.

**Classification**  
Application invariant; local draft; canonicality; Repository acceptance.

---

## REM-13-246 — Revocation stops authority without deleting canonical Records

**Source**  
Section 101, Invariant 9 states this rule must always remain true.

**Requirement**  
Revoking an Application **MUST** stop its future authority but **MUST NOT** delete canonical Records previously created through it.

**Classification**  
Application invariant; revocation; future authority; canonical Record; preservation.

---

## REM-13-247 — No implied Permission across actions or purposes

**Source**  
Section 101, Invariant 10 states this rule must always remain true.

**Requirement**  
Permission for one action or purpose **MUST NOT** imply Permission for another.

**Classification**  
Application invariant; Permission; action; purpose separation.

---

## REM-13-248 — No model-training Permission from AI inference

**Source**  
Section 101, Invariant 11 states this rule must always remain true.

**Requirement**  
AI inference Permission **MUST NOT** imply model-training Permission.

**Classification**  
Application invariant; AI inference; model training; Permission separation.

---

## REM-13-249 — Event receipt does not grant write authority

**Source**  
Section 101, Invariant 12 states this rule must always remain true.

**Requirement**  
Receiving an Event **MUST NOT** grant write authority.

**Classification**  
Application invariant; Event; write authority; prohibition.

---

## REM-13-250 — Cached data does not become canonical

**Source**  
Section 101, Invariant 13 states this rule must always remain true.

**Requirement**  
Cached data **MUST NOT** become canonical merely by being cached.

**Classification**  
Application invariant; cached data; canonicality; prohibition.

---

## REM-13-251 — Application moderation does not alter Repository validity

**Source**  
Section 101, Invariant 14 states this rule must always remain true.

**Requirement**  
Application moderation **MUST NOT** alter Repository validity.

**Classification**  
Application invariant; moderation; Repository validity; prohibition.

---

## REM-13-252 — Provider change does not require Application-owned identity

**Source**  
Section 101, Invariant 15 states this rule must always remain true.

**Requirement**  
Changing Relay Provider **MUST NOT** require creation of a new Application-owned identity.

**Classification**  
Application invariant; Provider change; Application-owned identity; prohibition.

---

## REM-13-253 — Derived data requires valid acceptance for canonicality

**Source**  
Section 101, Invariant 16 states this rule must always remain true.

**Requirement**  
Derived data **MUST NOT** become canonical without valid acceptance.

**Classification**  
Application invariant; derived data; canonicality; valid acceptance.

---

## REM-13-254 — Application URL does not replace Record URI

**Source**  
Section 101, Invariant 17 states this rule must always remain true.

**Requirement**  
An Application URL **MUST NOT** replace the canonical Record URI.

**Classification**  
Application invariant; Application URL; Record URI; canonicality; prohibition.

---

## REM-13-255 — Application disappearance does not destroy supported canonical Records

**Source**  
Section 101, Invariant 18 states this rule must always remain true.

**Requirement**  
Application disappearance **MUST NOT** destroy canonical supported Records.

**Classification**  
Application invariant; Application disappearance; canonical Record; continuity.

---

## REM-13-256 — First-party and third-party ownership-rule parity

**Source**  
Section 101, Invariant 19 states this rule must always remain true.

**Requirement**  
First-party and third-party Applications **MUST** be subject to the same fundamental ownership rules.

**Classification**  
Application invariant; first-party Application; third-party Application; ownership parity.

---

## REM-13-257 — Compliance-claim profile and limitation disclosure

**Source**  
Section 101, Invariant 20 states this rule must always remain true.

**Requirement**  
Application compliance claims **MUST** identify the supported profile and limitations.

**Classification**  
Application invariant; compliance claim; profile; limitation; disclosure.

---

## REM-13-258 — Publishing Application scenario is non-normative

**Source**  
Section 102 provides an end-to-end Publishing Application compliance scenario.

**Requirement**  
**Non-normative Compliance Fixture:** the scenario illustrates limited Permissions, canonical article storage, a documented revision extension, accurate offline-draft status, unknown-extension preservation, stale-update merging, revocation response, Application replacement, Provider migration and purpose-limited temporary AI inference.

**Classification**  
Non-normative; compliance scenario; Permission; canonical Record; extension; draft; conflict; revocation; replacement; migration; AI.

---

## REM-13-259 — Decorative Relay copy is a non-compliant example

**Source**  
Section 103 describes a private complete project with only a title and preview written to Relay.

**Requirement**  
**Non-normative Non-Compliant Example:** claiming portability for a private complete project represented in Relay only by a title and preview violates the Canonical Record Rule unless the limitation is clearly disclosed.

**Classification**  
Non-normative; non-compliant example; decorative copy; Canonical Record Rule; disclosure.

---

## REM-13-260 — Unknown-field destruction is a non-compliant example

**Source**  
Section 104 describes saving a Record after stripping unknown extensions.

**Requirement**  
**Non-normative Non-Compliant Example:** editing one known field and saving a Record after stripping all unknown extensions is not compliant editing behaviour.

**Classification**  
Non-normative; non-compliant example; unknown field; extension; editing.

---

## REM-13-261 — Application-owned Relationship is a non-compliant example

**Source**  
Section 105 describes private follows presented as portable Relay Relationships.

**Requirement**  
**Non-normative Non-Compliant Example:** storing follows only in a private database while presenting them as portable Relay Relationships is not Relationship compliance.

**Classification**  
Non-normative; non-compliant example; Relationship; private database; portability.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 101–105; Section 106 and later non-compliant examples are excluded.
- All twenty invariants are individually numbered and normative.
- The Publishing Application scenario, its actors, literal Permissions, identifiers, versions, Providers and status text remain non-normative.
- Sections 103–105 remain non-normative examples of non-compliance.

## Numbering verification

- Previous endpoint: `REM-13-237`.
- Current range: `REM-13-238` through `REM-13-261`.
- Twenty-four identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All twenty invariants remain individually traceable.
- The complete scenario is represented once without promoting its actors or values.
- All three non-compliant examples remain explicitly accounted for.

## Normative-language verification

- Every Section 101 rule retains mandatory invariant force.
- Permissions within compound invariants remain permissions while ownership and authority limits remain prohibitions.
- Provider change, revocation, caching, moderation, replacement and disappearance preserve their source effects.
- Non-normative scenario and violation examples generate no new protocol requirement.

## Non-normative verification

- Alice, Applications A–C, Providers Alpha and Beta, literal Permission text, Schema identifiers, Record versions and interface statuses remain illustrative.

## Editorial verification

- First-party and third-party Applications remain subject to the same fundamental ownership rules.
- Compliance claims retain both supported-profile and limitation disclosure.
- The scenario preserves hidden-lock-in, authority-expansion and canonical-state-loss boundaries without becoming normative.
