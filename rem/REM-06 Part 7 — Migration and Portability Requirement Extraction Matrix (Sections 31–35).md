# REM-06 Part 7 — Migration and Portability Requirement Extraction Matrix (Sections 31–35)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 31–35 of `design-notes/06-migration-and-portability-model.md`.

The source model is the sole normative source for the requirements below. Explanatory wording has been added only to make each requirement independently readable, testable and traceable. Example objects, cache-dependent redirection and safe-continuity qualifications retain their original status.

---

## Extraction scope

This part covers:

31. Activation
32. Identity Document update
33. Resolution update
34. Source-provider redirect
35. Application discovery after migration

Requirement identifiers continue from Part 6, beginning with `REM-06-225`.

---

# 31. Activation

## REM-06-225 — Activation is a high-authority step

**Source**  
Section 31: “Activation is the high-authority step that makes the destination provider operationally authoritative.”

**Requirement**  
An implementation MUST treat activation as the high-authority step that makes the Destination Provider operationally authoritative.

**Classification**  
Activation definition; high authority; operational authority.

---

## REM-06-226 — Verified import before activation

**Source**  
Section 31: “Activation should require: verified import”.

**Requirement**  
Activation SHOULD require a verified import.

**Classification**  
Recommended activation precondition; import verification; integrity.

---

## REM-06-227 — Final Repository Head agreement before activation

**Source**  
Section 31: “Activation should require: final Repository Head agreement”.

**Requirement**  
Activation SHOULD require agreement on the final Repository Head.

**Classification**  
Recommended activation precondition; Repository Head; cutover integrity.

---

## REM-06-228 — Destination readiness before activation

**Source**  
Section 31: “Activation should require: destination readiness”.

**Requirement**  
Activation SHOULD require confirmed Destination Provider readiness.

**Classification**  
Recommended activation precondition; destination readiness; service continuity.

---

## REM-06-229 — Controller approval before activation

**Source**  
Section 31: “Activation should require: controller approval”.

**Requirement**  
Activation SHOULD require Controller approval.

**Classification**  
Recommended activation precondition; controller authority; approval.

---

## REM-06-230 — Updated Identity Document before activation

**Source**  
Section 31: “Activation should require: updated Identity Document”.

**Requirement**  
Activation SHOULD require an updated Identity Document.

**Classification**  
Recommended activation precondition; identity resolution; service update.

---

## REM-06-231 — Updated service locations before activation

**Source**  
Section 31: “Activation should require: updated service locations”.

**Requirement**  
Activation SHOULD require updated service locations.

**Classification**  
Recommended activation precondition; service resolution; destination routing.

---

## REM-06-232 — Destination acknowledgement before activation

**Source**  
Section 31: “Activation should require: destination acknowledgement.”

**Requirement**  
Activation SHOULD require Destination Provider acknowledgement.

**Classification**  
Recommended activation precondition; destination acknowledgement; accountability.

---

## REM-06-233 — Signed activation event

**Source**  
Section 31: “The activation event should be signed and historically traceable.”

**Requirement**  
The activation event SHOULD be signed.

**Classification**  
Recommended activation evidence; signature; authority.

---

## REM-06-234 — Historically traceable activation event

**Source**  
Section 31: “The activation event should be signed and historically traceable.”

**Requirement**  
The activation event SHOULD be historically traceable.

**Classification**  
Recommended activation evidence; historical traceability; auditability.

---

# 32. Identity Document update

## REM-06-235 — Identity Document points to destination

**Source**  
Section 32: “The Identity Document must be updated to point to the destination provider.”

**Requirement**  
The Identity Document MUST be updated to point to the Destination Provider.

**Classification**  
Identity update; destination routing; authoritative cutover.

---

## REM-06-236 — Updated Identity Document JSON is non-normative

**Source**  
Section 32 introduces an updated Identity Document JSON object with “Example”.

**Requirement**  
**Non-normative Example:** an updated Identity Document may identify destination repository, authorisation and event services, the previous document hash, migration reference and signature as illustrated in Section 32.

**Classification**  
Non-normative; illustrative structure; Identity Document update.

**Notes**  
The example does not establish final field names or a complete Identity Document schema.

---

## REM-06-237 — Relay Identifier remains unchanged

**Source**  
Section 32: “The Relay Identifier remains unchanged.”

**Requirement**  
The Relay Identifier MUST remain unchanged during activation and Identity Document update.

**Classification**  
Identity invariant; stable identifier; migration continuity.

---

# 33. Resolution update

## REM-06-238 — Resolution returns destination service locations

**Source**  
Section 33: “After activation, identity resolution must return the new service locations.”

**Requirement**  
After activation, identity resolution MUST return the Destination Provider’s current service locations.

**Classification**  
Resolution update; service discovery; activation effect.

---

## REM-06-239 — Applications rediscover providers through identity resolution

**Source**  
Section 33: “Applications should discover the new provider through identity resolution rather than permanently storing the former repository URL.”

**Requirement**  
Applications SHOULD discover the current provider through identity resolution rather than permanently storing the former repository URL.

**Classification**  
Recommended application behaviour; provider discovery; location independence.

---

## REM-06-240 — Temporary caches may retain former locations

**Source**  
Section 33: “Temporary caches may continue to hold old service locations”.

**Requirement**  
Temporary caches MAY continue to hold former service locations during migration transition.

**Classification**  
Qualified transition state; caching; resolution propagation.

---

## REM-06-241 — Transitional redirection may be required

**Source**  
Section 33: because caches may hold old locations, “transitional redirection may be required.”

**Requirement**  
Transitional redirection MAY be required while cached former service locations remain in use.

**Classification**  
Qualified transition mechanism; redirection; cache continuity.

---

# 34. Source-provider redirect

## REM-06-242 — Signed source migration response

**Source**  
Section 34: “After migration, the source provider may expose a signed migration response”.

**Requirement**  
After migration, the Source Provider MAY expose a signed migration response.

**Classification**  
Optional transition mechanism; source redirect; signed response.

---

## REM-06-243 — Migration-response JSON is non-normative

**Source**  
Section 34 introduces a signed migration-response JSON object with “such as”.

**Requirement**  
**Non-normative Example:** a signed migration response may report moved status, identity, destination, effective time, new Identity Document reference and signature as illustrated in Section 34.

**Classification**  
Non-normative; illustrative structure; migration redirect.

**Notes**  
The example does not establish final response fields or serialisation.

---

## REM-06-244 — Redirect is a transition aid

**Source**  
Section 34: “A redirect is a transition aid.”

**Requirement**  
A source migration redirect MUST be treated as a transition aid rather than as a transfer of permanent identity authority to the Source Provider.

**Classification**  
Transition semantics; source role; identity continuity.

---

## REM-06-245 — Redirect cannot be the permanent continuity foundation

**Source**  
Section 34: “It must not become the permanent foundation of identity continuity.”

**Requirement**  
A source migration redirect MUST NOT become the permanent foundation of identity continuity.

**Classification**  
Provider independence; redirect limitation; identity continuity.

---

# 35. Application discovery after migration

## REM-06-246 — Resolve identity before beginning or renewing access

**Source**  
Section 35: “Applications should resolve the Relay Identity before beginning or renewing access.”

**Requirement**  
Applications SHOULD resolve the Relay Identity before beginning or renewing access.

**Classification**  
Recommended application behaviour; identity resolution; access renewal.

---

## REM-06-247 — Detect provider change

**Source**  
Section 35: after migration, an application “should: detect the provider change”.

**Requirement**  
After migration, an application SHOULD detect the provider change.

**Classification**  
Recommended transition behaviour; provider change; application continuity.

---

## REM-06-248 — Verify new Identity Document

**Source**  
Section 35: after migration, an application “should: verify the new Identity Document”.

**Requirement**  
After migration, an application SHOULD verify the new Identity Document.

**Classification**  
Recommended transition behaviour; Identity Document verification; security.

---

## REM-06-249 — Locate new authorisation service

**Source**  
Section 35: after migration, an application “should: locate the new authorisation service”.

**Requirement**  
After migration, an application SHOULD locate the new authorisation service.

**Classification**  
Recommended transition behaviour; authorisation discovery; application continuity.

---

## REM-06-250 — Validate continuing Permission Grant

**Source**  
Section 35: after migration, an application “should: validate whether its Permission Grant remains active”.

**Requirement**  
After migration, an application SHOULD validate whether its Permission Grant remains active.

**Classification**  
Recommended transition behaviour; Permission Grant validation; access continuity.

---

## REM-06-251 — Obtain destination-issued token

**Source**  
Section 35: after migration, an application “should: obtain a destination-issued token”.

**Requirement**  
After migration, an application SHOULD obtain a Destination Provider-issued token before resuming provider-authorised operations.

**Classification**  
Recommended transition behaviour; token issuance; destination authority.

---

## REM-06-252 — Resume access

**Source**  
Section 35: after migration, an application “should: resume access.”

**Requirement**  
After completing the required migration-discovery and authorisation steps, an application SHOULD resume authorised access through the Destination Provider.

**Classification**  
Recommended transition behaviour; access continuity; application portability.

---

## REM-06-253 — Avoid manual reconnection where safe continuity is possible

**Source**  
Section 35: “The user should not need to manually reconnect every compatible application where safe continuity is possible.”

**Requirement**  
The user SHOULD NOT be required to reconnect every compatible application manually where safe continuity is possible.

**Classification**  
Recommended user experience; application continuity; safety qualification.

---

# Editorial QA record

## Scope verification

- Source content was limited to Sections 31–35 of `design-notes/06-migration-and-portability-model.md`.
- Section 36 and later Permission Grant requirements were excluded as independent requirements.
- Identity Document and redirect JSON objects remain explicitly non-normative examples.

## Numbering verification

- Previous final requirement: `REM-06-224`.
- First requirement in this part: `REM-06-225`.
- Final requirement in this part: `REM-06-253`.
- Requirement identifiers are continuous, unique and ordered according to the source sections.

## Traceability verification

- Every requirement contains **Source**, **Requirement** and **Classification**.
- Activation preconditions and application transition steps were extracted separately because each is independently verifiable.
- Notes preserve example, cache, transition and safe-continuity boundaries.

## Normative-language verification

- Activation prerequisites and application transition steps introduced by “should” remain `SHOULD` requirements.
- Mandatory Identity Document, identifier and resolution statements remain `MUST` requirements.
- Cache and redirect possibilities remain `MAY` permissions.
- Example objects remain explicitly non-normative.
- Manual reconnection avoidance retains the source qualification “where safe continuity is possible”.

## Editorial verification

- Activation remains the high-authority cutover into destination authority.
- The Relay Identifier remains unchanged while service locations move.
- Identity resolution, rather than permanent storage of old provider URLs, drives rediscovery.
- Source redirection remains transitional and cannot become the basis of permanent continuity.
- Applications revalidate identity, grant and destination-issued credentials before resuming access.
