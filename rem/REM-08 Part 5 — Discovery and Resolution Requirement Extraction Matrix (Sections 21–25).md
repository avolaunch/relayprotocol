# REM-08 Part 5 — Discovery and Resolution Requirement Extraction Matrix (Sections 21–25)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 21–25 of `design-notes/08-discovery-and-resolution-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-08 sequence from `REM-08-144`.

---

## Extraction scope

This part covers Sections 21–25: permanent Relay-Identifier resolution, architecture options, Provider independence, Identity Document update chains and current-document resolution.

Requirement identifiers continue at `REM-08-145`.

---

## REM-08-145 — Relay-Identifier resolution priority

**Source**  
Section 21 states that resolving a Relay Identifier is more important than resolving a Handle.

**Requirement**  
A resolver SHOULD prioritise reliable Relay-Identifier resolution over Handle-only resolution.

**Classification**  
Resolution priority; Relay Identifier; Handle boundary.

---

## REM-08-146 — Current valid Identity Document retrieval

**Source**  
Section 21: “The resolver must obtain the current valid Identity Document...”

**Requirement**  
A resolver MUST obtain the current valid Identity Document for the requested Relay Identifier.

**Classification**  
Permanent-Identifier resolution; current document; resolver.

---

## REM-08-147 — Provider-change resolution continuity

**Source**  
Section 21: “This mechanism must remain operational when the current provider changes.”

**Requirement**  
Relay-Identifier resolution MUST remain operational when the current Provider changes.

**Classification**  
Provider independence; resolution continuity; migration.

---

## REM-08-148 — Resolution architecture importance is non-normative

**Source**  
Section 21 describes the resolution method as one of Relay v0.1's most important architectural decisions.

**Requirement**  
**Non-normative Design Analysis:** the Relay-Identifier resolution method is a foundational Relay v0.1 architectural decision.

**Classification**  
Non-normative; architecture significance; resolution.

---

## REM-08-149 — Provider-based resolution is an unresolved architecture option

**Source**  
Section 22 presents Provider-based resolution and describes that direct Provider reference is simple but undermines Provider independence.

**Requirement**  
**Non-normative Design Option:** Provider-based resolution remains a possible Relay resolution architecture.

**Classification**  
Non-normative; architecture option; Provider-based resolution.

---

## REM-08-150 — Domain-based resolution is an unresolved architecture option

**Source**  
Section 22 presents Domain-based resolution and describes that a user-controlled domain offers independence but creates ownership and expiry risks.

**Requirement**  
**Non-normative Design Option:** Domain-based resolution remains a possible Relay resolution architecture.

**Classification**  
Non-normative; architecture option; Domain-based resolution.

---

## REM-08-151 — Distributed resolver network is an unresolved architecture option

**Source**  
Section 22 presents Distributed resolver network and describes that replicated signed documents reduce single-Provider dependence but add governance and consistency challenges.

**Requirement**  
**Non-normative Design Option:** Distributed resolver network remains a possible Relay resolution architecture.

**Classification**  
Non-normative; architecture option; Distributed resolver network.

---

## REM-08-152 — Transparency Log is an unresolved architecture option

**Source**  
Section 22 presents Transparency Log and describes that append-only publication supports auditability but may require another lookup layer.

**Requirement**  
**Non-normative Design Option:** Transparency Log remains a possible Relay resolution architecture.

**Classification**  
Non-normative; architecture option; Transparency Log.

---

## REM-08-153 — Existing decentralised identifier infrastructure is an unresolved architecture option

**Source**  
Section 22 presents Existing decentralised identifier infrastructure and describes that profiling an existing method reduces invention but may inherit complexity and governance assumptions.

**Requirement**  
**Non-normative Design Option:** Existing decentralised identifier infrastructure remains a possible Relay resolution architecture.

**Classification**  
Non-normative; architecture option; Existing decentralised identifier infrastructure.

---

## REM-08-154 — Hybrid resolution is an unresolved architecture option

**Source**  
Section 22 presents Hybrid resolution and describes that combining signed documents, domains, replicated nodes, optional logs and recovery publication is possible.

**Requirement**  
**Non-normative Design Option:** Hybrid resolution remains a possible Relay resolution architecture.

**Classification**  
Non-normative; architecture option; Hybrid resolution.

---

## REM-08-155 — Hybrid v0.1 direction remains provisional

**Source**  
Section 22: “A hybrid model is the likely direction for v0.1.”

**Requirement**  
**Provisional v0.1 Direction:** a hybrid resolution model is the likely direction for Relay v0.1.

**Classification**  
Provisional; hybrid resolution; unresolved architecture.

**Notes**  
The statement does not select a final hybrid topology or make every listed component mandatory.

---

## REM-08-156 — Active Provider not sole publication path

**Source**  
Section 23: “The current Relay Provider must not hold the only method of publishing a new Identity Document.”

**Requirement**  
The current Relay Provider MUST NOT hold the only method of publishing a new Identity Document.

**Classification**  
Provider independence; document publication; migration resistance.

---

## REM-08-157 — Independent Controller authority path

**Source**  
Section 23: “The controller needs at least one authority path independent of the active provider.”

**Requirement**  
The Controller MUST have at least one authority path for Identity Document publication that is independent of the active Provider.

**Classification**  
Controller authority; Provider independence; publication.

---

## REM-08-158 — Independent publication paths are non-normative examples

**Source**  
Section 23 lists root key, recovery key, Controller domain, independent service, replicated log and recovery quorum.

**Requirement**  
**Non-normative Examples:** an independent publication path may use a user-held root key, recovery key, Controller-owned domain, independent resolution service, replicated signed update log or trusted recovery quorum.

**Classification**  
Non-normative; illustrative authority paths; Provider independence.

---

## REM-08-159 — Identity Document predecessor reference

**Source**  
Section 24: “Each Identity Document version should reference the previous version.”

**Requirement**  
Each Identity Document version SHOULD reference the previous Identity Document version.

**Classification**  
Document chain; predecessor reference; continuity.

---

## REM-08-160 — Document-chain example is non-normative

**Source**  
Section 24 illustrates Document 7 → Document 8 → Document 9.

**Requirement**  
**Non-normative Example:** successive Identity Document versions may form a linear predecessor chain.

**Classification**  
Non-normative; illustrative sequence; document history.

---

## REM-08-161 — Identity Document update includes Relay Identifier

**Source**  
Section 24 states that a new Identity Document should include the Relay Identifier.

**Requirement**  
A new Identity Document SHOULD include the Relay Identifier.

**Classification**  
Recommended document field; Relay Identifier; update continuity.

---

## REM-08-162 — Identity Document update includes document version

**Source**  
Section 24 states that a new Identity Document should include the document version.

**Requirement**  
A new Identity Document SHOULD include the document version.

**Classification**  
Recommended document field; document version; update continuity.

---

## REM-08-163 — Identity Document update includes previous-document hash

**Source**  
Section 24 states that a new Identity Document should include the previous Identity Document hash.

**Requirement**  
A new Identity Document SHOULD include the previous Identity Document hash.

**Classification**  
Recommended document field; previous-document hash; update continuity.

---

## REM-08-164 — Identity Document update includes updated keys

**Source**  
Section 24 states that a new Identity Document should include the updated keys.

**Requirement**  
A new Identity Document SHOULD include the updated keys.

**Classification**  
Recommended document field; updated keys; update continuity.

---

## REM-08-165 — Identity Document update includes updated services

**Source**  
Section 24 states that a new Identity Document should include the updated Services.

**Requirement**  
A new Identity Document SHOULD include the updated Services.

**Classification**  
Recommended document field; updated services; update continuity.

---

## REM-08-166 — Identity Document update includes update time

**Source**  
Section 24 states that a new Identity Document should include the update time.

**Requirement**  
A new Identity Document SHOULD include the update time.

**Classification**  
Recommended document field; update time; update continuity.

---

## REM-08-167 — Identity Document update includes authorising signature

**Source**  
Section 24 states that a new Identity Document should include the authorising signature.

**Requirement**  
A new Identity Document SHOULD include the authorising signature.

**Classification**  
Recommended document field; authorising signature; update continuity.

---

## REM-08-168 — Document-chain continuity benefit is non-normative

**Source**  
Section 24 states that predecessor references and update fields create a verifiable continuity chain.

**Requirement**  
**Non-normative Design Analysis:** linked Identity Document versions create a verifiable continuity chain.

**Classification**  
Non-normative; continuity benefit; document chain.

---

## REM-08-169 — Multiple document versions may be encountered

**Source**  
Section 25: “A resolver may encounter several Identity Document versions.”

**Requirement**  
A resolver MAY encounter and evaluate several Identity Document versions for one Relay Identity.

**Classification**  
Resolution input; document versions; permission.

---

## REM-08-170 — Current valid document determination

**Source**  
Section 25: “It must determine which valid document is current.”

**Requirement**  
A resolver MUST determine which valid Identity Document is current.

**Classification**  
Resolution outcome; current document; validity.

---

## REM-08-171 — Current-document criteria are non-normative examples

**Source**  
Section 25 lists authorised version, predecessor chain, Transparency Log, Controller Checkpoint, recovery override and migration cutover as possible criteria.

**Requirement**  
**Non-normative Examples:** current-document determination may consider the highest authorised version, valid predecessor chain, latest Transparency Log entry, Controller Checkpoint, recovery override or migration-cutover record.

**Classification**  
Non-normative; illustrative resolution evidence; current document.

---

## REM-08-172 — Higher version alone insufficient

**Source**  
Section 25: “A higher version number alone is not sufficient if the update was not validly authorised.”

**Requirement**  
A resolver MUST NOT treat a higher Identity Document version number alone as sufficient evidence of current authority when the update was not validly authorised.

**Classification**  
Authority validation; version number; current document.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 21–25; Section 26 and later sequence-number requirements are excluded.
- Architecture alternatives and current-document evidence lists remain non-normative options.
- Hybrid resolution remains a provisional direction rather than a selected topology.

## Numbering verification

- Previous endpoint: `REM-08-144`.
- Current range: `REM-08-145` through `REM-08-172`.
- Twenty-eight identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All seven recommended Identity Document update fields remain independently traceable.
- Provider-independent publication retains both the prohibition and Controller authority requirement.

## Normative-language verification

- Current-document retrieval and Provider-change continuity retain `MUST`.
- The active Provider cannot be the sole publication path.
- Predecessor references and update fields retain `SHOULD`.
- A higher version number alone cannot establish current authority.

## Non-normative and provisional verification

- All six architecture options remain non-normative and unselected.
- Hybrid resolution remains visibly provisional.
- Publication-path and current-document criteria remain examples rather than closed enumerations.
- No resolver network, Transparency Log or decentralised identifier method is selected.

## Editorial verification

- Relay-Identifier resolution remains more fundamental than Handle resolution.
- Identity Document history remains verifiably linked.
- Controller publication authority remains independent of the active Provider.
