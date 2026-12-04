# REM-09 Part 8 — Schema and Interoperability Requirement Extraction Matrix (Sections 36–40)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 36–40 of `design-notes/09-schema-and-interoperability-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-09 sequence from `REM-09-134`.

---

## Extraction scope

This part covers Sections 36–40: Registry decentralisation, Registry disagreement, Schema Publisher identity, Publisher disappearance and Schema deprecation.

Requirement identifiers continue at `REM-09-135`.

---

## REM-09-135 — No permanently required global Schema Registry

**Source**  
Section 36: “Relay should not require one permanent global schema registry.”

**Requirement**  
Relay SHOULD NOT require one permanent global Schema Registry.

**Classification**  
Registry decentralisation; permanent dependency; recommendation.

---

## REM-09-136 — Registry models are non-normative options

**Source**  
Section 36 lists a reference Registry, mirrors, Publisher hosting, content-addressed retrieval, signed indexes and Application-bundled copies.

**Requirement**  
**Non-normative Design Options:** Schema discovery may use one reference Registry, multiple mirrored Registries, Publisher-hosted Schemas, content-addressed retrieval, signed Registry indexes or Application-bundled Schema copies.

**Classification**  
Non-normative; Registry topology; Schema retrieval options.

---

## REM-09-137 — Registry-independent Schema verification

**Source**  
Section 36: “Applications should be able to verify schemas independently of the registry that delivered them.”

**Requirement**  
Applications SHOULD be able to verify Schemas independently of the Schema Registry that delivered them.

**Classification**  
Independent verification; Schema Registry; Application recommendation.

---

## REM-09-138 — Registry disagreement possible

**Source**  
Section 37: “Two registries may return different definitions for the same schema identifier.”

**Requirement**  
Two Schema Registries MAY return different definitions for the same Schema Identifier.

**Classification**  
Registry disagreement; Schema definition; possible conflict.

---

## REM-09-139 — Conflicting-definition comparison evidence

**Source**  
Section 37 states that an Application should compare Schema hash, Publisher signature, revision, namespace authority and publication history.

**Requirement**  
When Schema Registries disagree, an Application SHOULD compare the Schema hash, Schema Publisher signature, revision, namespace authority and publication history.

**Classification**  
Registry conflict; comparison evidence; Application recommendation.

---

## REM-09-140 — No silent acceptance of conflicting Schema

**Source**  
Section 37: “A conflicting schema definition must not be silently accepted.”

**Requirement**  
A conflicting Schema definition MUST NOT be silently accepted.

**Classification**  
Schema conflict; silent acceptance; prohibition.

---

## REM-09-141 — Stable Schema Publisher identity

**Source**  
Section 38: “A Schema Publisher should have a stable identity.”

**Requirement**  
A Schema Publisher SHOULD have a stable identity.

**Classification**  
Schema Publisher; stable identity; recommendation.

---

## REM-09-142 — Publisher-identity forms are non-normative options

**Source**  
Section 38 states that the Publisher identity may be a Relay Identity, verified domain authority, organisation identity or standards body.

**Requirement**  
**Non-normative Design Options:** a Schema Publisher identity may be a Relay Identity, verified domain authority, organisation identity or standards body.

**Classification**  
Non-normative; Publisher identity; authority forms.

---

## REM-09-143 — Publisher signs Schema releases

**Source**  
Section 38: “The publisher identity should sign schema releases.”

**Requirement**  
The Schema Publisher identity SHOULD sign Schema releases.

**Classification**  
Publisher signature; Schema release; recommendation.

---

## REM-09-144 — Infrastructure change preserves Publisher identity

**Source**  
Section 38: “Changing infrastructure should not change the publisher identity.”

**Requirement**  
Changing infrastructure SHOULD NOT change the Schema Publisher identity.

**Classification**  
Publisher continuity; infrastructure change; recommendation.

---

## REM-09-145 — Existing Schemas remain valid after Publisher disappearance

**Source**  
Section 39 states that if the Publisher disappears, existing Schemas remain valid.

**Requirement**  
If a Schema Publisher disappears, existing Schemas MUST remain valid.

**Classification**  
Publisher disappearance; Schema validity; continuity.

---

## REM-09-146 — Historical Schema copies remain usable

**Source**  
Section 39 states that historical Schema copies remain usable after Publisher disappearance.

**Requirement**  
If a Schema Publisher disappears, historical Schema copies MUST remain usable.

**Classification**  
Historical Schema; Publisher disappearance; usability.

---

## REM-09-147 — Records remain preserved after Publisher disappearance

**Source**  
Section 39 states that Records continue to be preserved after Publisher disappearance.

**Requirement**  
If a Schema Publisher disappears, Records using its Schemas MUST continue to be preserved.

**Classification**  
Record preservation; Publisher disappearance; portability.

---

## REM-09-148 — Fork or adoption under new namespace permitted

**Source**  
Section 39 states that another party may fork or adopt the Schema under a new namespace.

**Requirement**  
If a Schema Publisher disappears, another party MAY fork or adopt the Schema under a new controlled namespace.

**Classification**  
Schema fork; namespace change; permission.

---

## REM-09-149 — Original namespace not silently reassigned

**Source**  
Section 39: “the original namespace must not be silently reassigned.”

**Requirement**  
A disappeared Schema Publisher's original namespace MUST NOT be silently reassigned.

**Classification**  
Namespace continuity; Publisher disappearance; prohibition.

---

## REM-09-150 — Vanished Application cannot make user data unreadable

**Source**  
Section 39: “A vanished application must not make user data unreadable by design.”

**Requirement**  
A vanished Application MUST NOT make user data unreadable by design.

**Classification**  
Application disappearance; user data; readability invariant.

---

## REM-09-151 — Schema deprecation permitted

**Source**  
Section 40: “A publisher may mark a schema as deprecated.”

**Requirement**  
A Schema Publisher MAY mark a Schema as deprecated.

**Classification**  
Schema deprecation; Publisher permission; lifecycle status.

---

## REM-09-152 — Replacement preferred for new Records

**Source**  
Section 40 states that after deprecation, new Records should preferably use a replacement.

**Requirement**  
After Schema deprecation, new Records SHOULD preferably use a replacement Schema.

**Classification**  
Deprecation; replacement Schema; qualified recommendation.

---

## REM-09-153 — Existing Records remain valid after deprecation

**Source**  
Section 40 states that existing Records remain valid after deprecation.

**Requirement**  
Schema deprecation MUST NOT invalidate existing Records.

**Classification**  
Deprecation; existing Record validity; prohibition.

---

## REM-09-154 — Providers preserve deprecated Schema Records

**Source**  
Section 40 states that Providers continue preserving the deprecated Schema.

**Requirement**  
Providers MUST continue preserving Records using a deprecated Schema.

**Classification**  
Deprecation; Provider preservation; mandatory continuity.

---

## REM-09-155 — Deprecation warning permitted

**Source**  
Section 40 states that Applications may warn users after Schema deprecation.

**Requirement**  
Applications MAY warn users that a Schema is deprecated.

**Classification**  
Deprecation warning; Application; permission.

---

## REM-09-156 — Deprecation migration guidance

**Source**  
Section 40 states that migration guidance should be provided.

**Requirement**  
A Schema Publisher SHOULD provide migration guidance for a deprecated Schema.

**Classification**  
Deprecation; migration guidance; Publisher recommendation.

---

## REM-09-157 — No automatic deletion or rewrite on deprecation

**Source**  
Section 40: “Deprecation must not automatically delete or rewrite records.”

**Requirement**  
Schema deprecation MUST NOT automatically delete or rewrite Records.

**Classification**  
Deprecation; Record preservation; prohibition.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 36–40; Section 41 and later Schema-withdrawal requirements are excluded.
- Registry topologies and Publisher-identity forms remain non-normative design options.

## Numbering verification

- Previous endpoint: `REM-09-134`.
- Current range: `REM-09-135` through `REM-09-157`.
- Twenty-three identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All five Registry-disagreement comparison inputs remain represented.
- Publisher-disappearance and deprecation effects remain independently traceable.

## Normative-language verification

- Permanent global Registry dependence remains discouraged.
- Registry-independent verification retains recommendation strength.
- Conflicting definitions cannot be silently accepted.
- Publisher disappearance preserves Schema validity, historical copies and Records.
- Deprecation remains permitted but cannot invalidate, delete or rewrite existing Records.

## Non-normative verification

- No Registry topology, Publisher-identity form or conflict-resolution algorithm is selected.

## Editorial verification

- Infrastructure change does not change Publisher identity.
- Forking after Publisher disappearance requires a new namespace.
- Deprecated Schemas remain portable and preserved.
