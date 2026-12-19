# REM-01 Part 5 — Identity Requirement Extraction Matrix (Sections 21–22)

## Document status

**Status:** Reconstructed legacy extraction draft  
**Source model:** `design-notes/01-identity-model.md`  
**Source coverage:** Sections 21–22  
**Historical extraction identifier:** `IREM-0070`  
**Review status:** Extraction review required before EA-05-01 traceability is treated as verified

---

## REM-01 / IREM-0070 — Provisional Identity decisions

**Source**  
Section 21: “To keep implementation achievable, Relay v0.1 will provisionally assume” one primary Relay Provider; one permanent non-semantic Relay Identifier; a versioned signed Identity Document; optional and replaceable handles; passkeys as the preferred authentication method; distinct signing and recovery authority; provider migration that preserves the Relay Identifier; verifiability without blockchain consensus; possible limited implementation support for multi-controller identities; and separate design for private-vault identity authority.

**Requirement**  
**PROVISIONAL v0.1 assumptions.** Relay v0.1 provisionally assumes the ten listed design choices and qualifications for implementation planning.

**Classification**  
Provisional decision; v0.1 scope; unresolved implementation boundary.

**Notes**  
Every item retains the source’s provisional status. In particular, “preferred” passkeys do not become mandatory; one primary provider is a v0.1 assumption, not a permanent architectural requirement; multi-controller identities remain allowed by the model despite possible limited implementation support; and private-vault identity authority is deferred to separate design. These decisions must not be flattened into unqualified final protocol commitments.

---

## Section 22 — Core identity principle (source accounting)

**Source**  
Section 22 states: “A Relay Identity belongs to its controller, not to the application that displays it, the provider that hosts it, the handle that names it or the device that accesses it.”

**Treatment**  
This is a summary principle that consolidates identity-continuity and independence requirements already captured in earlier entries. It does not add a separate operational requirement.

**Classification**  
Explanatory principle; cross-cutting source accounting.

**Notes**  
The following sentence introduces the Relay Repository as the next core object and is a model-boundary hand-off, not an Identity requirement. It must remain outside the normative Identity extraction.

---

## Coverage note

This part accounts for source Sections 21–22. Provisional decisions remain visibly provisional, the core identity principle remains explanatory, and the transition to the Repository model remains a boundary hand-off.
