# REM-02 — Repository Requirement Extraction Matrix
## Part 8 — Forks, Caching, Indexes & Availability (Sections 25–28)

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Repository  
**Source Document:** *Relay Protocol v0.1 — Repository Model*  
**Status:** Founder Review Draft  
**Archive note:** Reconstructed from the original message archive; this historical draft has not yet passed the current source-alignment review.

---

# Purpose

This extraction matrix captures every editorial requirement contained within **Sections 25–28** of the Repository Model.

These sections define how Relay supports forks, caching, indexes and repository availability while preserving the constitutional distinction between the **canonical Repository** and auxiliary operational structures. Forks, caches and indexes exist to improve collaboration, performance and discovery, but they must never replace or redefine the canonical Repository.

---

# Repository Requirement Extraction Matrix

| RREM ID | Repository Section | Requirement Summary | Requirement Type | Normative Intent | Related Identity Requirements | Related Invariants | Editorial Notes |
|----------|--------------------|---------------------|------------------|------------------|-------------------------------|-------------------|-----------------|
| **RREM-0171** | 25. Forks | A Repository **MAY** be forked in accordance with protocol rules. | Architectural | MAY | — | CI-03 | Forks are recognised protocol constructs. |
| **RREM-0172** | 25. Forks | A Fork remains distinct from the originating Repository. | Constitutional | MUST | — | CI-01 | Fork identity remains independent. |
| **RREM-0173** | 25. Forks | Fork creation preserves the originating Repository unchanged. | Behavioural | MUST | — | CI-08 | Source repository integrity. |
| **RREM-0174** | 25. Forks | Fork provenance records the originating Repository. | Behavioural | MUST | — | CI-08 | Traceable lineage. |
| **RREM-0175** | 25. Forks | A Fork possesses its own Repository identity. | Constitutional | MUST | REL-ID-008 | CI-01 | Independent repository identity. |
| **RREM-0176** | 25. Forks | Fork history remains independently verifiable. | Behavioural | MUST | REL-ID-065 | CI-08 | Independent auditability. |
| **RREM-0177** | 26. Caching | Implementations **MAY** maintain repository caches. | Architectural | MAY | — | CI-03 | Performance optimisation. |
| **RREM-0178** | 26. Caching | Cached data remains distinguishable from the canonical Repository. | Constitutional | MUST | — | CI-08 | Canonical separation. |
| **RREM-0179** | 26. Caching | Cache invalidation preserves Repository integrity. | Behavioural | MUST | — | CI-08 | Prevents stale state becoming authoritative. |
| **RREM-0180** | 26. Caching | Cache loss does not invalidate the Repository. | Behavioural | MUST NOT | — | CI-03 | Cache is operational only. |
| **RREM-0181** | 27. Indexes | Implementations **MAY** maintain Repository indexes. | Architectural | MAY | — | CI-03 | Discovery optimisation. |
| **RREM-0182** | 27. Indexes | Indexes remain derived from canonical Repository content. | Behavioural | MUST | — | CI-08 | Derived-state principle. |
| **RREM-0183** | 27. Indexes | Indexes do not replace canonical Repository state. | Constitutional | MUST NOT | — | CI-08 | Canonical authority preserved. |
| **RREM-0184** | 27. Indexes | Index regeneration is supported from canonical Repository content. | Behavioural | MUST | — | CI-08 | Rebuild capability. |
| **RREM-0185** | 27. Indexes | Index corruption does not invalidate the Repository. | Behavioural | MUST NOT | — | CI-08 | Repository integrity independent of indexes. |
| **RREM-0186** | 28. Availability | Repository availability is independent of any single provider instance. | Constitutional | MUST | REL-ID-066 | CI-03 | Availability independence. |
| **RREM-0187** | 28. Availability | Temporary unavailability does not alter Repository identity. | Behavioural | MUST NOT | REL-ID-070 | CI-03 | Identity continuity. |
| **RREM-0188** | 28. Availability | Repository availability mechanisms preserve repository integrity. | Behavioural | MUST | — | CI-08 | Availability without compromising trust. |
| **RREM-0189** | 28. Availability | Availability mechanisms preserve repository history. | Behavioural | MUST | — | CI-08 | Historical continuity. |
| **RREM-0190** | 28. Availability | Availability mechanisms remain implementation-independent. | Architectural | SHOULD | — | CI-03 | Encourages interoperable availability models. |
| **RREM-0191** | 28. Availability | Loss of an individual service endpoint does not constitute Repository loss. | Behavioural | MUST NOT | REL-ID-066 | CI-03 | Endpoint independence. |
| **RREM-0192** | 28. Availability | Availability strategies remain transparent to Repository semantics. | Architectural | MUST | — | CI-03 | Operational abstraction. |

---

# Editorial Summary

**Sections reviewed:** 25–28

**Repository requirements extracted:** **22**

### Requirement Classification

| Type | Count |
|------|------:|
| Constitutional | 5 |
| Architectural | 5 |
| Behavioural | 12 |
| Compliance | 0 |
| **Total** | **22** |

---

# Editorial Notes

Sections **25–28** reinforce one of the Repository Model's central architectural principles: **operational structures must never become constitutional structures**. Forks, caches, indexes and availability mechanisms all exist to improve collaboration, performance or resilience, but none of them redefine the canonical Repository or its authority. The Repository remains the single source of protocol truth, while these mechanisms provide implementation flexibility without compromising identity, integrity or portability.
