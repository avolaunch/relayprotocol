# REM-08 Part 6 — Discovery and Resolution Requirement Extraction Matrix (Sections 26–30)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 26–30 of `design-notes/08-discovery-and-resolution-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-08 sequence from `REM-08-172`.

---

## Extraction scope

This part covers Sections 26–30: document sequence numbers, document expiry, resolution caching, cache refresh and stale resolution.

Requirement identifiers continue at `REM-08-173`.

---

## REM-08-173 — Monotonic document version permitted

**Source**  
Section 26: “Identity Documents may use a monotonically increasing version number.”

**Requirement**  
Identity Documents MAY use a monotonically increasing version number.

**Classification**  
Document versioning; monotonic sequence; permission.

---

## REM-08-174 — Document-version example is non-normative

**Source**  
Section 26 illustrates `version: 12`.

**Requirement**  
**Non-normative Example:** an Identity Document may represent its version as an increasing integer.

**Classification**  
Non-normative; illustrative version; Identity Document.

---

## REM-08-175 — Stale-document detection benefit is non-normative

**Source**  
Section 26 states that version numbers help detect stale documents.

**Requirement**  
**Non-normative Design Analysis:** increasing document versions can help detect stale Identity Documents.

**Classification**  
Non-normative; stale detection; version number.

---

## REM-08-176 — Version protected by signed chain

**Source**  
Section 26: “version numbers must be protected by the signed document chain.”

**Requirement**  
Identity Document version numbers MUST be protected by the signed Identity Document chain.

**Classification**  
Document security; signed chain; version authority.

---

## REM-08-177 — No larger-number authority override

**Source**  
Section 26 states that an attacker must not override legitimate authority merely with a larger version number.

**Requirement**  
An attacker-controlled Identity Document MUST NOT override legitimate authority merely by presenting a larger version number.

**Classification**  
Attack resistance; version number; authority validation.

---

## REM-08-178 — Document expiration or revalidation time permitted

**Source**  
Section 27: “An Identity Document may include an expiration or revalidation time.”

**Requirement**  
An Identity Document MAY include an expiration or revalidation time.

**Classification**  
Document lifecycle; expiration; permission.

---

## REM-08-179 — Expiration benefit is non-normative

**Source**  
Section 27 states that expiration can reduce indefinite trust in stale documents.

**Requirement**  
**Non-normative Security Analysis:** expiration or revalidation can reduce the risk of stale Identity Documents remaining trusted indefinitely.

**Classification**  
Non-normative; stale-document risk; expiry.

---

## REM-08-180 — Expiration example is non-normative

**Source**  
Section 27 illustrates a `validUntil` timestamp.

**Requirement**  
**Non-normative Example:** an Identity Document may express expiration using a `validUntil` value.

**Classification**  
Non-normative; illustrative field; expiration.

---

## REM-08-181 — Expiration availability risk is non-normative

**Source**  
Section 27 states that expiry creates availability risks when the Controller cannot publish an update.

**Requirement**  
**Non-normative Risk Analysis:** document expiry can create availability risk if the Controller cannot publish an update.

**Classification**  
Non-normative; availability risk; Controller publication.

---

## REM-08-182 — Provisional preference for non-expiring documents

**Source**  
Section 27: “Relay v0.1 may prefer non-expiring documents with revocation and update status, while allowing optional refresh guidance.”

**Requirement**  
**Provisional v0.1 Direction:** Relay v0.1 MAY prefer non-expiring Identity Documents with revocation and update status while allowing optional refresh guidance.

**Classification**  
Provisional; document expiry model; revocation and refresh.

**Notes**  
No final expiration model is selected.

---

## REM-08-183 — Identity Document caching permitted

**Source**  
Section 28: “Applications and resolvers may cache Identity Documents.”

**Requirement**  
Applications and resolvers MAY cache Identity Documents.

**Classification**  
Caching; performance; permission.

---

## REM-08-184 — Resolution cache retains Relay Identifier

**Source**  
Section 28 states that a cache should retain the Relay Identifier.

**Requirement**  
A resolution cache SHOULD retain the Relay Identifier.

**Classification**  
Recommended cache metadata; Relay Identifier; resolution cache.

---

## REM-08-185 — Resolution cache retains document version

**Source**  
Section 28 states that a cache should retain the Identity Document version.

**Requirement**  
A resolution cache SHOULD retain the Identity Document version.

**Classification**  
Recommended cache metadata; document version; resolution cache.

---

## REM-08-186 — Resolution cache retains document hash

**Source**  
Section 28 states that a cache should retain the Identity Document hash.

**Requirement**  
A resolution cache SHOULD retain the Identity Document hash.

**Classification**  
Recommended cache metadata; document hash; resolution cache.

---

## REM-08-187 — Resolution cache retains retrieval time

**Source**  
Section 28 states that a cache should retain the retrieval time.

**Requirement**  
A resolution cache SHOULD retain the retrieval time.

**Classification**  
Recommended cache metadata; retrieval time; resolution cache.

---

## REM-08-188 — Resolution cache retains expiry or refresh time

**Source**  
Section 28 states that a cache should retain the expiry or refresh time.

**Requirement**  
A resolution cache SHOULD retain the expiry or refresh time.

**Classification**  
Recommended cache metadata; expiry or refresh time; resolution cache.

---

## REM-08-189 — Resolution cache retains verification status

**Source**  
Section 28 states that a cache should retain the verification status.

**Requirement**  
A resolution cache SHOULD retain the verification status.

**Classification**  
Recommended cache metadata; verification status; resolution cache.

---

## REM-08-190 — Resolution cache retains source resolver

**Source**  
Section 28 states that a cache should retain the source Resolver.

**Requirement**  
A resolution cache SHOULD retain the source Resolver.

**Classification**  
Recommended cache metadata; source resolver; resolution cache.

---

## REM-08-191 — Caching trade-off is non-normative

**Source**  
Section 28 states that caching improves performance but creates stale-resolution risk.

**Requirement**  
**Non-normative Design Analysis:** Identity Document caching can improve performance while creating stale-resolution risk.

**Classification**  
Non-normative; caching trade-off; stale resolution.

---

## REM-08-192 — Refresh resolution after cache staleness

**Source**  
Section 29 states that an Application should refresh resolution when the cache becomes stale.

**Requirement**  
An Application SHOULD refresh resolution when the cache becomes stale.

**Classification**  
Recommended refresh trigger; cache staleness; cache validity.

---

## REM-08-193 — Refresh resolution after request failure

**Source**  
Section 29 states that an Application should refresh resolution when a request fails.

**Requirement**  
An Application SHOULD refresh resolution when a request fails.

**Classification**  
Recommended refresh trigger; request failure; cache validity.

---

## REM-08-194 — Refresh resolution after reported migration

**Source**  
Section 29 states that an Application should refresh resolution when migration is reported.

**Requirement**  
An Application SHOULD refresh resolution when migration is reported.

**Classification**  
Recommended refresh trigger; reported migration; cache validity.

---

## REM-08-195 — Refresh resolution after signature-key change

**Source**  
Section 29 states that an Application should refresh resolution when a signature key changes.

**Requirement**  
An Application SHOULD refresh resolution when a signature key changes.

**Classification**  
Recommended refresh trigger; signature-key change; cache validity.

---

## REM-08-196 — Refresh resolution after high-authority action

**Source**  
Section 29 states that an Application should refresh resolution when a high-authority action is about to occur.

**Requirement**  
An Application SHOULD refresh resolution when a high-authority action is about to occur.

**Classification**  
Recommended refresh trigger; high-authority action; cache validity.

---

## REM-08-197 — Refresh resolution after security event

**Source**  
Section 29 states that an Application should refresh resolution when a security event is received.

**Requirement**  
An Application SHOULD refresh resolution when a security event is received.

**Classification**  
Recommended refresh trigger; security event; cache validity.

---

## REM-08-198 — Refresh resolution after advertised new document version

**Source**  
Section 29 states that an Application should refresh resolution when the Identity Document advertises a new version.

**Requirement**  
An Application SHOULD refresh resolution when the Identity Document advertises a new version.

**Classification**  
Recommended refresh trigger; advertised new document version; cache validity.

---

## REM-08-199 — No indefinite cache reliance for high-risk operations

**Source**  
Section 29: “High-risk operations should not rely indefinitely on cached resolution.”

**Requirement**  
High-risk operations SHOULD NOT rely indefinitely on cached resolution information.

**Classification**  
Risk control; cached resolution; high-authority operation.

---

## REM-08-200 — Stale-Provider result is non-normative example

**Source**  
Section 30 illustrates a stale resolver returning Provider A after migration to Provider B.

**Requirement**  
**Non-normative Example:** a stale resolver may return a former Provider after the Relay Identity has migrated.

**Classification**  
Non-normative; stale resolution; migration.

---

## REM-08-201 — Former Provider migration notice permitted

**Source**  
Section 30: “Provider A may assist by returning a signed migration notice.”

**Requirement**  
A former Provider MAY return a signed migration notice to assist recovery from stale resolution.

**Classification**  
Migration evidence; former Provider; permission.

---

## REM-08-202 — Verify migration notice

**Source**  
Section 30 states that the Application should verify the signed migration notice after receiving a migration notice.

**Requirement**  
After receiving a signed migration notice, an Application SHOULD verify the signed migration notice.

**Classification**  
Recommended migration-resolution step; Verify migration notice; stale recovery.

---

## REM-08-203 — Refresh Identity Document

**Source**  
Section 30 states that the Application should refresh the Identity Document after receiving a migration notice.

**Requirement**  
After receiving a signed migration notice, an Application SHOULD refresh the Identity Document.

**Classification**  
Recommended migration-resolution step; Refresh Identity Document; stale recovery.

---

## REM-08-204 — Verify new Provider

**Source**  
Section 30 states that the Application should verify the new Provider against current authority after receiving a migration notice.

**Requirement**  
After receiving a signed migration notice, an Application SHOULD verify the new Provider against current authority.

**Classification**  
Recommended migration-resolution step; Verify new Provider; stale recovery.

---

## REM-08-205 — Update resolution cache

**Source**  
Section 30 states that the Application should update its resolution cache after receiving a migration notice.

**Requirement**  
After receiving a signed migration notice, an Application SHOULD update its resolution cache.

**Classification**  
Recommended migration-resolution step; Update resolution cache; stale recovery.

---

## REM-08-206 — Resume through new Provider

**Source**  
Section 30 states that the Application should resume interaction through the new Provider after receiving a migration notice.

**Requirement**  
After receiving a signed migration notice, an Application SHOULD resume interaction through the new Provider.

**Classification**  
Recommended migration-resolution step; Resume through new Provider; stale recovery.

---

## REM-08-207 — No blind redirect following

**Source**  
Section 30: “A redirect must not be followed blindly.”

**Requirement**  
An Application MUST NOT follow a resolution redirect without verifying its authority and destination.

**Classification**  
Redirect safety; migration; authority verification.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 26–30; Section 31 and later signed-migration-notice requirements are excluded.
- Version, expiry, caching and stale-Provider examples remain non-normative.
- The v0.1 non-expiring-document preference remains provisional.

## Numbering verification

- Previous endpoint: `REM-08-172`.
- Current range: `REM-08-173` through `REM-08-207`.
- Thirty-five identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All seven cache fields, seven refresh triggers and five post-notice steps remain independently traceable.

## Normative-language verification

- Document versions remain optional but must be protected by the signed chain.
- Larger version numbers alone cannot override legitimate authority.
- Caching remains optional; cache metadata and refresh triggers retain `SHOULD`.
- High-risk operations do not rely indefinitely on cached resolution.
- Redirects are never followed blindly.

## Non-normative and provisional verification

- Expiry benefits, availability risks and caching trade-offs remain non-normative.
- Non-expiring documents remain a provisional v0.1 preference, not a final expiry model.
- No cache duration, refresh interval or redirect transport is selected.

## Editorial verification

- Signed migration notices remain evidence requiring verification.
- Provider change does not authorise an unverified redirect.
- Cache recovery preserves Identity Document and new-Provider verification.
