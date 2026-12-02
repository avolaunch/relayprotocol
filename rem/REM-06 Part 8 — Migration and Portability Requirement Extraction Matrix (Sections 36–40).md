# REM-06 Part 8 — Migration and Portability Requirement Extraction Matrix (Sections 36–40)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 36–40 of `design-notes/06-migration-and-portability-model.md`.

The source model is the sole normative source for the requirements below. Explanatory wording has been added only to make each requirement independently readable, testable and traceable. Provider-independence qualifications, re-authorisation examples, event mechanisms and cursor examples retain their original status.

---

## Extraction scope

This part covers:

36. Permission Grant continuity
37. Grants requiring re-authorisation
38. Application token invalidation
39. Event subscription continuity
40. Event cursor migration

Requirement identifiers continue from Part 7, beginning with `REM-06-254`.

---

# 36. Permission Grant continuity

## REM-06-254 — Provider-independent Permission Grants where possible

**Source**  
Section 36: “Permission Grants should be conceptually provider-independent where possible.”

**Requirement**  
Permission Grants SHOULD be conceptually provider-independent where possible.

**Classification**  
Recommended grant design; provider independence; qualification.

---

## REM-06-255 — Grant issued by Relay Identity

**Source**  
Section 36: “A grant should be issued by the Relay Identity”.

**Requirement**  
A Permission Grant SHOULD be issued by the Relay Identity.

**Classification**  
Recommended grant authority; identity issuance; application continuity.

---

## REM-06-256 — Grant not owned solely by Source Provider

**Source**  
Section 36: a grant should be issued by the Relay Identity, “not owned solely by the source provider.”

**Requirement**  
A Permission Grant SHOULD NOT be owned solely by the Source Provider.

**Classification**  
Recommended provider-independence rule; grant ownership; anti-lock-in.

---

## REM-06-257 — Provider-specific tokens must not be copied

**Source**  
Section 36: “However, provider-specific access tokens must not simply be copied to the destination.”

**Requirement**  
Provider-specific access tokens MUST NOT simply be copied to the Destination Provider.

**Classification**  
Token security; provider specificity; credential transition.

---

## REM-06-258 — Destination verifies continuing grant

**Source**  
Section 36: “The destination should verify the continuing grant”.

**Requirement**  
The Destination Provider SHOULD verify a continuing Permission Grant before relying on it.

**Classification**  
Recommended destination control; grant verification; access continuity.

---

## REM-06-259 — Destination issues new credentials

**Source**  
Section 36: “The destination should verify the continuing grant and issue new credentials.”

**Requirement**  
After verifying a continuing Permission Grant, the Destination Provider SHOULD issue new destination-specific credentials.

**Classification**  
Recommended destination control; credential issuance; token transition.

---

# 37. Grants requiring re-authorisation

## REM-06-260 — Some grants may require renewed approval

**Source**  
Section 37: “Some grants may require renewed approval after migration.”

**Requirement**  
A Permission Grant MAY require renewed approval after migration.

**Classification**  
Qualified grant transition; re-authorisation; security policy.

---

## REM-06-261 — Re-authorisation cases are non-normative examples

**Source**  
Section 37 introduces private encrypted records, provider-specific services, high-authority permissions, unsupported applications, source-key-bound grants and changed security policy with “Examples include”.

**Requirement**  
**Non-normative Example:** re-authorisation may be appropriate for access to private encrypted records, provider-specific services, high-authority permissions, applications unsupported by the destination, grants tied to a Source Provider key or grants affected by changed security policy.

**Classification**  
Non-normative; illustrative re-authorisation cases; grant transition.

**Notes**  
The examples do not create an exhaustive or automatically mandatory re-authorisation list.

---

## REM-06-262 — Identify re-authorisation before cutover where possible

**Source**  
Section 37: “The migration interface must identify these before cutover where possible.”

**Requirement**  
The migration interface MUST identify Permission Grants requiring renewed approval before cutover where possible.

**Classification**  
Migration disclosure; re-authorisation; feasibility qualification.

---

# 38. Application token invalidation

## REM-06-263 — Source access tokens stop new actions after activation

**Source**  
Section 38: once activation is complete, “source-provider access tokens should stop authorising new actions”.

**Requirement**  
After activation, Source Provider access tokens SHOULD stop authorising new actions.

**Classification**  
Recommended token invalidation; source authority; post-activation security.

---

## REM-06-264 — Source refresh tokens invalidated after activation

**Source**  
Section 38: once activation is complete, “source refresh tokens should be invalidated”.

**Requirement**  
After activation, Source Provider refresh tokens SHOULD be invalidated.

**Classification**  
Recommended token invalidation; refresh credentials; post-activation security.

---

## REM-06-265 — Delegated keys revalidated or replaced

**Source**  
Section 38: once activation is complete, “delegated keys should be revalidated or replaced”.

**Requirement**  
After activation, delegated keys SHOULD be revalidated or replaced.

**Classification**  
Recommended key transition; delegation; post-activation security.

---

## REM-06-266 — New tokens issued only by Destination Provider

**Source**  
Section 38: once activation is complete, “new tokens should be issued only by the destination.”

**Requirement**  
After activation, new provider-specific access tokens SHOULD be issued only by the Destination Provider.

**Classification**  
Recommended token authority; destination issuance; post-activation security.

---

## REM-06-267 — Temporary read-only transition period

**Source**  
Section 38: “A temporary transition period may be permitted for read-only access”.

**Requirement**  
A temporary transition period MAY permit read-only access through the Source Provider.

**Classification**  
Qualified transition permission; read-only access; continuity.

---

## REM-06-268 — Transition period cannot permit competing canonical writes

**Source**  
Section 38: a temporary transition period may be permitted for read-only access, “but not for competing canonical writes.”

**Requirement**  
A temporary transition period MUST NOT permit competing canonical writes through the Source Provider and Destination Provider.

**Classification**  
Split-brain prevention; canonical writes; transition boundary.

---

# 39. Event subscription continuity

## REM-06-269 — Event subscribers informed of provider change

**Source**  
Section 39: “Applications subscribed to repository events must be informed of the provider change.”

**Requirement**  
Applications subscribed to repository events MUST be informed of the provider change.

**Classification**  
Event continuity; subscriber notification; provider transition.

---

## REM-06-270 — Event-transition mechanisms are non-normative examples

**Source**  
Section 39 introduces a signed migration event, final source event, resolution refresh, destination renewal and cursor handover as “Possible mechanisms”.

**Requirement**  
**Non-normative Example:** event continuity may use a signed migration event, final Source Provider event, identity-resolution refresh, destination subscription renewal or event-cursor handover.

**Classification**  
Non-normative; illustrative mechanisms; event continuity.

**Notes**  
The examples are alternatives and do not establish the final event-transition mechanism.

---

## REM-06-271 — Avoid replaying historical events as new

**Source**  
Section 39: “The destination should avoid replaying all historical events as though they were new.”

**Requirement**  
The Destination Provider SHOULD avoid replaying historical repository events as though they were new events.

**Classification**  
Recommended event behaviour; replay prevention; subscriber correctness.

---

# 40. Event cursor migration

## REM-06-272 — Preserve event cursor or final marker where supported

**Source**  
Section 40: “Where supported, the migration may preserve an event cursor or final source event marker.”

**Requirement**  
Where supported, migration MAY preserve an event cursor or final Source Provider event marker.

**Classification**  
Qualified event continuity; cursor migration; implementation support.

---

## REM-06-273 — Event-cursor JSON is non-normative

**Source**  
Section 40 introduces a cursor and destination-starting-head JSON object with “Example”.

**Requirement**  
**Non-normative Example:** event migration may associate a final Source Provider cursor with a Destination Provider starting Repository Head as illustrated in Section 40.

**Classification**  
Non-normative; illustrative structure; event cursor.

**Notes**  
The example does not establish final field names, cursor syntax or serialisation.

---

## REM-06-274 — Resume from correct repository state

**Source**  
Section 40: “Applications can then resume from the correct repository state.”

**Requirement**  
An application MAY use a preserved event cursor or final source marker to resume event processing from the correct repository state.

**Classification**  
Application permission; event resumption; repository state continuity.

---

# Editorial QA record

## Scope verification

- Source content was limited to Sections 36–40 of `design-notes/06-migration-and-portability-model.md`.
- Section 41 and later relationship-continuity requirements were excluded as independent requirements.
- Re-authorisation cases, event mechanisms and cursor JSON remain explicitly non-normative examples.

## Numbering verification

- Previous final requirement: `REM-06-253`.
- First requirement in this part: `REM-06-254`.
- Final requirement in this part: `REM-06-274`.
- Requirement identifiers are continuous, unique and ordered according to the source sections.

## Traceability verification

- Every requirement contains **Source**, **Requirement** and **Classification**.
- Grant authority, token transition and event-continuity obligations were separated where independently testable.
- Notes preserve provider-independence, re-authorisation, feasibility and implementation-support qualifications.

## Normative-language verification

- Grant-design and token-transition recommendations remain `SHOULD` or `SHOULD NOT`.
- Re-authorisation and read-only transition remain `MAY` permissions.
- Provider-specific token copying and competing writes remain prohibited.
- Event subscriber notification remains mandatory.
- Examples remain explicitly non-normative.

## Editorial verification

- Permission Grants remain conceptually identity-issued and provider-independent where possible.
- Provider-specific credentials are replaced rather than copied.
- Grants needing renewed approval are disclosed before cutover where feasible.
- Source credentials cannot continue authorising competing canonical writes.
- Event subscribers can transition without historical events being misrepresented as new.
