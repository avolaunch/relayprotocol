# REM-08 Part 7 — Discovery and Resolution Requirement Extraction Matrix (Sections 31–35)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 31–35 of `design-notes/08-discovery-and-resolution-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-08 sequence from `REM-08-207`.

---

## Extraction scope

This part covers Sections 31–35: signed migration notices, Resolver Services, Resolver-output verification, Resolver disagreement and resolution-conflict state.

Requirement identifiers continue at `REM-08-208`.

---

## REM-08-208 — Signed migration-notice example is non-normative

**Source**  
Section 31 provides example JSON for a former Provider's moved notice.

**Requirement**  
**Non-normative Example:** a signed migration notice may contain moved status, Relay Identifier, new Identity Document reference, effective time and signature.

**Classification**  
Non-normative; illustrative notice; migration.

---

## REM-08-209 — New Identity Document independently verified

**Source**  
Section 31: “The application must still verify the new Identity Document through an accepted authority path.”

**Requirement**  
An Application receiving a migration notice MUST verify the new Identity Document through an accepted authority path.

**Classification**  
Migration verification; Identity Document; accepted authority.

---

## REM-08-210 — Former-Provider notice not ultimate authority

**Source**  
Section 31: “The former provider’s notice is useful evidence, not ultimate authority.”

**Requirement**  
An Application MUST NOT treat a former Provider's migration notice as ultimate Identity authority.

**Classification**  
Authority boundary; former Provider; migration evidence.

---

## REM-08-211 — Resolver Service definition

**Source**  
Section 32 defines a Resolver Service as accepting a Relay Identifier or Handle and returning verifiable resolution information.

**Requirement**  
A Resolver Service MUST accept a Relay Identifier or Handle and return verifiable resolution information for supported input forms.

**Classification**  
Core definition; Resolver Service; verifiable output.

---

## REM-08-212 — Resolver operators are non-normative examples

**Source**  
Section 32 lists Provider, company, public-interest organisation, Application, user and distributed network operators.

**Requirement**  
**Non-normative Examples:** a Resolver Service may be operated by a Relay Provider, independent company, public-interest organisation, Application, user or distributed network.

**Classification**  
Non-normative; illustrative operators; Resolver Service.

---

## REM-08-213 — Resolver choice

**Source**  
Section 32: “Applications should be able to choose among compatible resolvers.”

**Requirement**  
Applications SHOULD be able to choose among compatible Resolver Services.

**Classification**  
Resolver choice; interoperability; Provider independence.

---

## REM-08-214 — No blind Resolver trust

**Source**  
Section 33: “Applications should not need to trust the resolver blindly.”

**Requirement**  
Applications SHOULD NOT be required to trust a Resolver Service blindly.

**Classification**  
Trust reduction; Resolver Service; Application verification.

---

## REM-08-215 — Resolver returns signed Identity Document

**Source**  
Section 33 states that the Resolver should return a signed Identity Document.

**Requirement**  
A Resolver Service SHOULD return a signed Identity Document.

**Classification**  
Recommended Resolver output; signed Identity Document; verification evidence.

---

## REM-08-216 — Resolver returns verification chain

**Source**  
Section 33 states that the Resolver should return a verification chain.

**Requirement**  
A Resolver Service SHOULD return a verification chain.

**Classification**  
Recommended Resolver output; verification chain; verification evidence.

---

## REM-08-217 — Resolver returns Handle proof

**Source**  
Section 33 states that the Resolver should return Handle proof where applicable.

**Requirement**  
A Resolver Service SHOULD return Handle proof where applicable.

**Classification**  
Recommended Resolver output; Handle proof; verification evidence.

---

## REM-08-218 — Resolver returns update or Checkpoint evidence

**Source**  
Section 33 states that the Resolver should return update or Checkpoint evidence.

**Requirement**  
A Resolver Service SHOULD return update or Checkpoint evidence.

**Classification**  
Recommended Resolver output; update or Checkpoint evidence; verification evidence.

---

## REM-08-219 — Resolver returns observation metadata

**Source**  
Section 33 states that the Resolver should return Resolver observation metadata.

**Requirement**  
A Resolver Service SHOULD return Resolver observation metadata.

**Classification**  
Recommended Resolver output; observation metadata; verification evidence.

---

## REM-08-220 — Application or SDK verifies Resolver evidence

**Source**  
Section 33: “The application or SDK should verify the cryptographic evidence itself.”

**Requirement**  
The Application or Relay SDK SHOULD verify Resolver-supplied cryptographic evidence itself.

**Classification**  
Client verification; cryptographic evidence; Resolver trust reduction.

---

## REM-08-221 — Resolver disagreement permitted

**Source**  
Section 34: “Two resolvers may return different Identity Documents.”

**Requirement**  
Two Resolver Services MAY return different Identity Documents for the same Relay Identity.

**Classification**  
Resolver disagreement; document divergence; permission.

---

## REM-08-222 — Resolver-disagreement causes are non-normative

**Source**  
Section 34 lists stale cache, network delay, malicious Resolver, unresolved Fork, recovery and Provider equivocation.

**Requirement**  
**Non-normative Examples:** Resolver disagreement may result from stale cache, network delay, malicious behaviour, unresolved Fork, recovery event or hidden Provider equivocation.

**Classification**  
Non-normative; illustrative causes; Resolver disagreement.

---

## REM-08-223 — Client compares document versions

**Source**  
Section 34 states that the client should compare Identity Document versions.

**Requirement**  
When Resolver Services disagree, the client SHOULD compare Identity Document versions.

**Classification**  
Recommended disagreement control; document versions; conflict analysis.

---

## REM-08-224 — Client compares document ancestry

**Source**  
Section 34 states that the client should compare Identity Document ancestry.

**Requirement**  
When Resolver Services disagree, the client SHOULD compare Identity Document ancestry.

**Classification**  
Recommended disagreement control; document ancestry; conflict analysis.

---

## REM-08-225 — Client compares signatures

**Source**  
Section 34 states that the client should compare signatures.

**Requirement**  
When Resolver Services disagree, the client SHOULD compare signatures.

**Classification**  
Recommended disagreement control; signatures; conflict analysis.

---

## REM-08-226 — Client compares Checkpoints

**Source**  
Section 34 states that the client should compare Checkpoints.

**Requirement**  
When Resolver Services disagree, the client SHOULD compare Checkpoints.

**Classification**  
Recommended disagreement control; Checkpoints; conflict analysis.

---

## REM-08-227 — Client compares transparency evidence

**Source**  
Section 34 states that the client should compare transparency evidence.

**Requirement**  
When Resolver Services disagree, the client SHOULD compare transparency evidence.

**Classification**  
Recommended disagreement control; transparency evidence; conflict analysis.

---

## REM-08-228 — Client compares observation times

**Source**  
Section 34 states that the client should compare observation times.

**Requirement**  
When Resolver Services disagree, the client SHOULD compare observation times.

**Classification**  
Recommended disagreement control; observation times; conflict analysis.

---

## REM-08-229 — No arbitrary disagreement resolution

**Source**  
Section 34: “A disagreement must not be silently resolved through arbitrary preference.”

**Requirement**  
Resolver disagreement MUST NOT be silently resolved through arbitrary preference.

**Classification**  
Conflict safety; Resolver choice; transparency.

---

## REM-08-230 — Resolution-conflict status permitted

**Source**  
Section 35 states that an Identity may be marked `resolution-conflict` when current documents cannot be reconciled.

**Requirement**  
A Relay Identity MAY be marked as having a resolution conflict when conflicting current Identity Documents cannot be reconciled.

**Classification**  
Conflict status; Identity Document; permission.

---

## REM-08-231 — Resolution-conflict label is non-normative

**Source**  
Section 35 illustrates the label `resolution-conflict`.

**Requirement**  
**Non-normative Example:** an implementation may label an unresolved Identity Document conflict as `resolution-conflict`.

**Classification**  
Non-normative; illustrative status label; conflict.

---

## REM-08-232 — Conflict response: cautious read-only access

**Source**  
Section 35 states that Applications may allow cautious read-only access.

**Requirement**  
During an unresolved resolution conflict, an Application MAY allow cautious read-only access.

**Classification**  
Conflict response; cautious read-only access; Application permission.

---

## REM-08-233 — Conflict response: high-authority suspension

**Source**  
Section 35 states that Applications may suspend high-authority operations.

**Requirement**  
During an unresolved resolution conflict, an Application MAY suspend high-authority operations.

**Classification**  
Conflict response; high-authority suspension; Application permission.

---

## REM-08-234 — Conflict response: warning display

**Source**  
Section 35 states that Applications may display a warning.

**Requirement**  
During an unresolved resolution conflict, an Application MAY display a warning.

**Classification**  
Conflict response; warning display; Application permission.

---

## REM-08-235 — Conflict response: Controller intervention

**Source**  
Section 35 states that Applications may request Controller intervention.

**Requirement**  
During an unresolved resolution conflict, an Application MAY request Controller intervention.

**Classification**  
Conflict response; Controller intervention; Application permission.

---

## REM-08-236 — Conflict response: additional evidence consultation

**Source**  
Section 35 states that Applications may consult additional Resolvers or Witnesses.

**Requirement**  
During an unresolved resolution conflict, an Application MAY consult additional Resolvers or Witnesses.

**Classification**  
Conflict response; additional evidence consultation; Application permission.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 31–35; Section 36 and later Identity Document Fork requirements are excluded.
- Notice structure, operator types, disagreement causes and conflict labels remain non-normative.

## Numbering verification

- Previous endpoint: `REM-08-207`.
- Current range: `REM-08-208` through `REM-08-236`.
- Twenty-nine identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All five Resolver outputs, six disagreement comparisons and five conflict responses remain independently traceable.

## Normative-language verification

- A former-Provider notice remains evidence rather than ultimate authority.
- Applications verify the new Identity Document through an accepted authority path.
- Resolver choice and client-side cryptographic verification retain `SHOULD`.
- Disagreement is never silently resolved through arbitrary preference.
- Conflict responses remain permissions rather than mandatory policy.

## Non-normative verification

- Migration-notice JSON, operator classes, disagreement causes and status labels remain illustrative.
- No Resolver operator, network topology, conflict label or response policy is selected.

## Editorial verification

- Resolver outputs remain independently verifiable.
- Resolver disagreement remains visible and evidence-driven.
- High-authority operations may be suspended without mandating one conflict policy.
