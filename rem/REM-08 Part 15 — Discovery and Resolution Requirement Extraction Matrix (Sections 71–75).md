# REM-08 Part 15 — Discovery and Resolution Requirement Extraction Matrix (Sections 71–75)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 71–75 of `design-notes/08-discovery-and-resolution-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-08 sequence from `REM-08-401`.

---

## Extraction scope

This part covers Sections 71–75: blocking, moderation, Provider suspension, identity deactivation and identity termination.

Requirement identifiers continue at `REM-08-402`.

---

## REM-08-402 — Blocked identity may still be resolved

**Source**  
Section 71: “An application may resolve an identity even when the user has blocked it.”

**Requirement**  
An application MAY resolve a Relay Identity even when the user has blocked that identity.

**Classification**  
Blocking; resolution; permission.

---

## REM-08-403 — Resolution distinct from interaction permission

**Source**  
Section 71: “Resolution is distinct from interaction permission.”

**Requirement**  
Applications MUST treat Relay Identity resolution as distinct from interaction permission.

**Classification**  
Separation of concerns; resolution; interaction permission.

---

## REM-08-404 — Block effects permitted

**Source**  
Section 71 states that a block may prevent display, event delivery, messages, relationship requests and Repository access.

**Requirement**  
A user block MAY prevent identity display, event delivery, messages, relationship requests or Repository access.

**Classification**  
Blocking; interaction controls; permission.

---

## REM-08-405 — Block does not erase Relay Identifier

**Source**  
Section 71: “It does not erase the target Relay Identifier from existence.”

**Requirement**  
A user block MUST NOT be treated as erasing the target Relay Identifier from existence.

**Classification**  
Identifier persistence; blocking; existence invariant.

---

## REM-08-406 — Moderated non-display or non-interaction permitted

**Source**  
Section 72: “An application may refuse to display or interact with a resolved identity under its moderation policy.”

**Requirement**  
An application MAY refuse to display or interact with a resolved Relay Identity under the application's moderation policy.

**Classification**  
Application moderation; resolved identity; permission.

---

## REM-08-407 — Moderation distinguished from cryptographic failure

**Source**  
Section 72 states that an application should distinguish a valid identity blocked by the application from an identity that could not be cryptographically resolved.

**Requirement**  
An application SHOULD distinguish a valid Relay Identity blocked by application policy from an identity that could not be cryptographically resolved.

**Classification**  
Moderation; cryptographic resolution; condition distinction.

---

## REM-08-408 — Moderation-status strings are non-normative examples

**Source**  
Section 72 provides text contrasting an application-blocked valid identity with cryptographic-resolution failure.

**Requirement**  
**Non-normative Examples:** an application may report that an identity is valid but application-blocked, or that an identity could not be cryptographically resolved.

**Classification**  
Non-normative; illustrative status text; moderation.

---

## REM-08-409 — Moderation status is not resolution status

**Source**  
Section 72: “Moderation status is not resolution status.”

**Requirement**  
An application MUST NOT treat moderation status as resolution status.

**Classification**  
Status semantics; moderation; resolution.

---

## REM-08-410 — Provider suspension can coexist with valid identity

**Source**  
Section 73: “A provider may suspend a repository while the Relay Identity remains valid.”

**Requirement**  
A Provider MAY suspend a Repository while the Relay Identity remains valid.

**Classification**  
Provider suspension; Repository; identity validity.

---

## REM-08-411 — Suspension-state result permitted

**Source**  
Section 73 states that resolution may return an active identity status and Provider-suspended Repository status.

**Requirement**  
Resolution MAY return distinct identity and Repository suspension states.

**Classification**  
Resolution result; Provider suspension; status separation.

---

## REM-08-412 — Suspension-state JSON is non-normative

**Source**  
Section 73 provides JSON with `identityStatus` set to `active` and `repositoryStatus` set to `provider-suspended`.

**Requirement**  
**Non-normative Example:** a resolution result may report an active identity and a Provider-suspended Repository using separate status fields.

**Classification**  
Non-normative; illustrative JSON; suspension state.

---

## REM-08-413 — Migration after suspension permitted where allowed

**Source**  
Section 73: “Where permitted, the controller may migrate to another provider.”

**Requirement**  
Where permitted, the controller MAY migrate a suspended Repository to another Provider.

**Classification**  
Qualified permission; Provider suspension; migration.

---

## REM-08-414 — Deactivated identity may publish final state

**Source**  
Section 74: “A deactivated identity may publish a final Identity Document state.”

**Requirement**  
A deactivated Relay Identity MAY publish a final Identity Document state.

**Classification**  
Identity deactivation; final state; permission.

---

## REM-08-415 — Final deactivation-state indicators permitted

**Source**  
Section 74 states that the final state may indicate no active Repository Service, read-only archival Service, no new application authorisations and optional reactivation authority.

**Requirement**  
A final deactivation state MAY indicate no active Repository Service, a read-only archival Service, no new application authorisations or optional reactivation authority.

**Classification**  
Identity deactivation; final-state metadata; permission.

---

## REM-08-416 — External references remain valid historical references

**Source**  
Section 74: “External references to the Relay Identifier remain valid historical references.”

**Requirement**  
After identity deactivation, external references to the Relay Identifier MUST remain valid as historical references.

**Classification**  
Historical reference; Relay Identifier; deactivation invariant.

---

## REM-08-417 — Terminated identity resolves to signed terminal status

**Source**  
Section 75: “A terminated identity should resolve to a signed terminal status.”

**Requirement**  
A terminated Relay Identity SHOULD resolve to a signed terminal status.

**Classification**  
Identity termination; signed terminal status; recommendation.

---

## REM-08-418 — Terminal-status JSON is non-normative

**Source**  
Section 75 provides JSON with identifier, termination status and time, final-document hash and private reason visibility.

**Requirement**  
**Non-normative Example:** a signed terminal status may include the Relay Identifier, termination time, final Identity Document reference and reason-visibility policy.

**Classification**  
Non-normative; illustrative JSON; terminal status.

---

## REM-08-419 — Relay Identifier never reassigned

**Source**  
Section 75: “The Relay Identifier must never be reassigned.”

**Requirement**  
A terminated Relay Identifier MUST NEVER be reassigned.

**Classification**  
Identifier permanence; termination; absolute prohibition.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 71–75; Section 76 and later migration-status requirements are excluded.
- Status strings and JSON objects remain non-normative examples.

## Numbering verification

- Previous endpoint: `REM-08-401`.
- Current range: `REM-08-402` through `REM-08-419`.
- Eighteen identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- Blocking, moderation, Repository suspension, deactivation and termination remain independently traceable.
- “Where permitted” remains explicit on post-suspension migration.

## Normative-language verification

- Resolution of blocked identities, moderation refusal, Provider suspension, suspension-state reporting, qualified migration and final-state publication remain permissions.
- Blocking and moderation remain distinct from resolution and identifier existence.
- Historical references remain valid after deactivation.
- Terminal status remains recommended and terminated Relay Identifier reassignment remains absolutely prohibited.

## Non-normative verification

- No block-policy effects, moderation wording, suspension-result schema, deactivation-state schema or terminal-status schema is standardised.
- Example strings and fields remain illustrative.

## Editorial verification

- Identity validity is separated from Repository and moderation status.
- Deactivation preserves historical reference validity.
- Termination preserves Relay Identifier permanence.
