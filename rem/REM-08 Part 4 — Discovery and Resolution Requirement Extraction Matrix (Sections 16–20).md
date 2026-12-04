# REM-08 Part 4 — Discovery and Resolution Requirement Extraction Matrix (Sections 16–20)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 16–20 of `design-notes/08-discovery-and-resolution-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-08 sequence from `REM-08-113`.

---

## Extraction scope

This part covers Sections 16–20: bidirectional verification, Handle reassignment, Handle history, Handle collision and Handle dispute.

Requirement identifiers continue at `REM-08-114`.

---

## REM-08-114 — Bidirectional Handle verification preferred

**Source**  
Section 16: “Relay should prefer bidirectional verification.”

**Requirement**  
Relay SHOULD prefer bidirectional Handle verification.

**Classification**  
Recommended verification; bidirectional binding; Handle authority.

---

## REM-08-115 — Handle authority claims Relay Identity

**Source**  
Section 16 Direction 1: the Handle authority states that the Handle refers to Relay Identity X.

**Requirement**  
Bidirectional Handle verification SHOULD include evidence from the Handle authority that the Handle refers to the Relay Identity.

**Classification**  
Recommended verification direction; Handle authority; Identity binding.

---

## REM-08-116 — Relay Identity claims Handle

**Source**  
Section 16 Direction 2: Relay Identity X states that the Handle belongs to it.

**Requirement**  
Bidirectional Handle verification SHOULD include evidence from the Relay Identity claiming the Handle.

**Classification**  
Recommended verification direction; Identity Document; Handle binding.

---

## REM-08-117 — Bidirectional-verification benefits are non-normative

**Source**  
Section 16 lists mistaken records, malicious claims, stale bindings and impersonation as risks reduced by both directions.

**Requirement**  
**Non-normative Security Analysis:** bidirectional verification can reduce mistaken records, malicious claims, stale Handle Bindings and Identity impersonation.

**Classification**  
Non-normative; security benefits; bidirectional verification.

---

## REM-08-118 — Handle reassignment permitted

**Source**  
Section 17: “A handle may later be assigned to another identity.”

**Requirement**  
A Handle MAY later be assigned to a different Relay Identity.

**Classification**  
Handle lifecycle; reassignment; permission.

---

## REM-08-119 — Handle-reassignment example is non-normative

**Source**  
Section 17 illustrates one visible Handle moving from Identity A to Identity B.

**Requirement**  
**Non-normative Example:** a visible Handle may previously refer to one Relay Identity and later be assigned to another.

**Classification**  
Non-normative; illustrative reassignment; Handle history.

---

## REM-08-120 — No transfer of old relationships after Handle reassignment

**Source**  
Section 17 states that Applications must not transfer old relationships from Identity A to Identity B after Handle reassignment.

**Requirement**  
Applications MUST NOT transfer old Relationships from the former Relay Identity to the new Relay Identity merely because a Handle was reassigned.

**Classification**  
Reassignment boundary; old relationships; Identity continuity.

---

## REM-08-121 — No transfer of old Records after Handle reassignment

**Source**  
Section 17 states that Applications must not transfer old Records from Identity A to Identity B after Handle reassignment.

**Requirement**  
Applications MUST NOT transfer old Relay Records from the former Relay Identity to the new Relay Identity merely because a Handle was reassigned.

**Classification**  
Reassignment boundary; old Records; Identity continuity.

---

## REM-08-122 — No transfer of old credentials after Handle reassignment

**Source**  
Section 17 states that Applications must not transfer old credentials from Identity A to Identity B after Handle reassignment.

**Requirement**  
Applications MUST NOT transfer old credentials from the former Relay Identity to the new Relay Identity merely because a Handle was reassigned.

**Classification**  
Reassignment boundary; old credentials; Identity continuity.

---

## REM-08-123 — No transfer of historical reputation after Handle reassignment

**Source**  
Section 17 states that Applications must not transfer historical reputation from Identity A to Identity B after Handle reassignment.

**Requirement**  
Applications MUST NOT transfer historical reputation from the former Relay Identity to the new Relay Identity merely because a Handle was reassigned.

**Classification**  
Reassignment boundary; historical reputation; Identity continuity.

---

## REM-08-124 — No transfer of messages after Handle reassignment

**Source**  
Section 17 states that Applications must not transfer messages from Identity A to Identity B after Handle reassignment.

**Requirement**  
Applications MUST NOT transfer messages from the former Relay Identity to the new Relay Identity merely because a Handle was reassigned.

**Classification**  
Reassignment boundary; messages; Identity continuity.

---

## REM-08-125 — No transfer of permissions after Handle reassignment

**Source**  
Section 17 states that Applications must not transfer permissions from Identity A to Identity B after Handle reassignment.

**Requirement**  
Applications MUST NOT transfer Permissions from the former Relay Identity to the new Relay Identity merely because a Handle was reassigned.

**Classification**  
Reassignment boundary; permissions; Identity continuity.

---

## REM-08-126 — Historical objects remain linked to former Relay Identifier

**Source**  
Section 17: “Historical objects remain linked to Relay Identifier A.”

**Requirement**  
Historical objects MUST remain linked to the Relay Identifier of the Identity to which they originally belonged after Handle reassignment.

**Classification**  
Historical integrity; Relay Identifier; Handle reassignment.

---

## REM-08-127 — Current display Handle may change

**Source**  
Section 17: “The visible handle may change in current displays.”

**Requirement**  
The visible Handle MAY change in current displays after reassignment or Handle lifecycle changes.

**Classification**  
Display behaviour; Handle lifecycle; permission.

---

## REM-08-128 — Former-Handle history permitted

**Source**  
Section 18: “An identity may retain a history of former handles.”

**Requirement**  
A Relay Identity MAY retain a history of former Handles.

**Classification**  
Handle history; auditability; permission.

---

## REM-08-129 — Historical-Handle document example is non-normative

**Source**  
Section 18 provides JSON with Handle, historical status and validity interval.

**Requirement**  
**Non-normative Example:** former-Handle history may record the Handle, historical status and validity interval.

**Classification**  
Non-normative; illustrative history document; Handle lifecycle.

---

## REM-08-130 — Historical-Handle explanatory value is non-normative

**Source**  
Section 18 states that historical Handle information can explain old screenshots, mentions and cached displays.

**Requirement**  
**Non-normative Design Analysis:** historical Handle information can help explain old screenshots, mentions and cached displays.

**Classification**  
Non-normative; display explanation; Handle history.

---

## REM-08-131 — Historical Handle not current authority without redirect

**Source**  
Section 18: “A historical handle must not continue to function as current identity authority unless explicitly redirected.”

**Requirement**  
A historical Handle MUST NOT continue to function as current Identity authority unless it is explicitly redirected.

**Classification**  
Authority boundary; historical Handle; explicit redirect.

---

## REM-08-132 — Handle collision definition

**Source**  
Section 19: “A collision occurs when multiple identities claim the same handle.”

**Requirement**  
A Handle collision MUST be treated as the condition in which multiple Relay Identities claim the same Handle.

**Classification**  
Core definition; Handle collision; conflicting claims.

---

## REM-08-133 — No collision resolution by search rank

**Source**  
Section 19 states that Resolution must not choose an Identity based only on search rank.

**Requirement**  
A resolver MUST NOT choose a Relay Identity in a Handle collision based only on search rank.

**Classification**  
Collision safety; search rank; authority boundary.

---

## REM-08-134 — No collision resolution by Provider preference

**Source**  
Section 19 states that Resolution must not choose an Identity based only on Provider preference.

**Requirement**  
A resolver MUST NOT choose a Relay Identity in a Handle collision based only on Provider preference.

**Classification**  
Collision safety; Provider preference; authority boundary.

---

## REM-08-135 — No collision resolution by earliest cached result

**Source**  
Section 19 states that Resolution must not choose an Identity based only on the earliest cached result.

**Requirement**  
A resolver MUST NOT choose a Relay Identity in a Handle collision based only on the earliest cached result.

**Classification**  
Collision safety; earliest cached result; authority boundary.

---

## REM-08-136 — No collision resolution by visible profile similarity

**Source**  
Section 19 states that Resolution must not choose an Identity based only on visible profile similarity.

**Requirement**  
A resolver MUST NOT choose a Relay Identity in a Handle collision based only on visible profile similarity.

**Classification**  
Collision safety; visible profile similarity; authority boundary.

---

## REM-08-137 — Current Handle-Binding evidence required

**Source**  
Section 19: “The resolver should require valid current handle-binding evidence.”

**Requirement**  
A resolver SHOULD require valid current Handle-Binding evidence when resolving a Handle collision.

**Classification**  
Recommended collision control; Handle Binding; current evidence.

---

## REM-08-138 — Disputed status for conflicting valid-looking claims

**Source**  
Section 19: “If conflicting valid-looking claims exist, the handle should be marked disputed until resolved.”

**Requirement**  
A Handle SHOULD be marked disputed until resolution when conflicting valid-looking claims exist.

**Classification**  
Conflict status; disputed Handle; resolution.

---

## REM-08-139 — Handle-dispute causes are non-normative

**Source**  
Section 20 lists expired domain ownership, naming conflict, compromised DNS, stale cache, fraud and trademark dispute.

**Requirement**  
**Non-normative Examples:** a Handle dispute may involve expired domain ownership, Provider naming conflict, compromised DNS, stale cached binding, fraudulent claim or legal trademark dispute.

**Classification**  
Non-normative; illustrative disputes; Handle conflict.

---

## REM-08-140 — Cryptographic-control determination capability

**Source**  
Section 20: “The protocol can determine cryptographic control.”

**Requirement**  
The Discovery and Resolution Model MUST support determination of cryptographic control relevant to a Handle claim.

**Classification**  
Verification capability; cryptographic control; Handle dispute.

---

## REM-08-141 — No necessary legal-rights determination

**Source**  
Section 20: “It cannot necessarily settle all legal rights to a name.”

**Requirement**  
An implementation MUST NOT represent cryptographic Handle verification as necessarily settling all legal rights to a name.

**Classification**  
Legal boundary; cryptographic verification; Handle dispute.

---

## REM-08-142 — Application distinguishes technically verified control

**Source**  
Section 20 states that Applications should distinguish technically verified control.

**Requirement**  
Applications SHOULD distinguish technically verified control from the other Handle-dispute dimensions.

**Classification**  
Application presentation; technically verified control; dispute semantics.

---

## REM-08-143 — Application distinguishes Provider naming policy

**Source**  
Section 20 states that Applications should distinguish Provider naming policy.

**Requirement**  
Applications SHOULD distinguish Provider naming policy from the other Handle-dispute dimensions.

**Classification**  
Application presentation; Provider naming policy; dispute semantics.

---

## REM-08-144 — Application distinguishes legal ownership claims

**Source**  
Section 20 states that Applications should distinguish legal ownership claims.

**Requirement**  
Applications SHOULD distinguish legal ownership claims from the other Handle-dispute dimensions.

**Classification**  
Application presentation; legal ownership claims; dispute semantics.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 16–20; Section 21 and later permanent-Identifier resolution requirements are excluded.
- Security benefits, reassignment examples, history documents and dispute causes remain non-normative.

## Numbering verification

- Previous endpoint: `REM-08-113`.
- Current range: `REM-08-114` through `REM-08-144`.
- Thirty-one identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All six no-transfer protections and all four prohibited collision-selection bases remain independently traceable.
- Bidirectional verification retains both authority directions.

## Normative-language verification

- Handle reassignment and history retention remain permissions.
- Historical objects remain bound to their original Relay Identifier.
- Historical Handles do not retain current authority without explicit redirect.
- Collision resolution requires authority evidence rather than ranking, preference, cache order or visual similarity.
- Cryptographic control remains distinct from legal ownership.

## Non-normative verification

- Risk reductions, reassignment fixtures, historical documents and dispute causes remain non-normative.
- No legal dispute process, trademark rule or Handle arbitration mechanism is invented.

## Editorial verification

- Handle reassignment does not transfer relationships, Records, credentials, reputation, messages or Permissions.
- Conflicting valid-looking claims remain disputed until resolved.
- Applications distinguish technical control, Provider policy and legal ownership.
