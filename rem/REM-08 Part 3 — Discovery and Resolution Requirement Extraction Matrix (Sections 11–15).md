# REM-08 Part 3 — Discovery and Resolution Requirement Extraction Matrix (Sections 11–15)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 11–15 of `design-notes/08-discovery-and-resolution-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-08 sequence from `REM-08-075`.

---

## Extraction scope

This part covers Sections 11–15: HTTPS verification, Provider-issued Handles, multiple Handles, Handle status and Handle Binding.

Requirement identifiers continue at `REM-08-076`.

---

## REM-08-076 — HTTPS identity-document publication

**Source**  
Section 11: “A domain may publish a document at a standard location...”

**Requirement**  
A domain MAY publish Relay Identity resolution information at a standard HTTPS location.

**Classification**  
HTTPS verification; domain Handle; publication permission.

---

## REM-08-077 — HTTPS location and document examples are non-normative

**Source**  
Section 11 illustrates a `/.well-known/relay-identity` URL and JSON containing a Relay Identifier, Identity Document location and proof.

**Requirement**  
**Non-normative Example:** an HTTPS Handle-verification resource may use a well-known URL and a structured document containing a Relay Identifier, Identity Document reference and proof.

**Classification**  
Non-normative; illustrative URL and document; HTTPS verification.

---

## REM-08-078 — HTTPS resource format remains provisional

**Source**  
Section 11: “The exact location and structure remain provisional.”

**Requirement**  
**Provisional Design Boundary:** the exact HTTPS verification location and document structure remain unresolved.

**Classification**  
Provisional; HTTPS resource; unresolved design.

**Notes**  
No URL path, document schema or encoding is selected.

---

## REM-08-079 — HTTPS transport security

**Source**  
Section 11: “HTTPS verification should require valid transport security...”

**Requirement**  
HTTPS-based Handle verification SHOULD require valid transport security.

**Classification**  
Recommended security control; HTTPS; transport security.

---

## REM-08-080 — Additional signed HTTPS evidence

**Source**  
Section 11 states that HTTPS verification “should ideally be supported by additional signed identity evidence.”

**Requirement**  
HTTPS-based Handle verification SHOULD be supported by additional signed Identity evidence where available.

**Classification**  
Recommended security control; signed evidence; defence in depth.

---

## REM-08-081 — Provider-issued Handle permission

**Source**  
Section 12: “A Relay Provider may issue a handle...”

**Requirement**  
A Relay Provider MAY issue a Provider-based Handle.

**Classification**  
Provider Handle; onboarding; permission.

---

## REM-08-082 — Provider-Handle example is non-normative

**Source**  
Section 12 illustrates `miles.provider-a.example`.

**Requirement**  
**Non-normative Example:** a Provider-issued Handle may be a subdomain controlled by the issuing Provider.

**Classification**  
Non-normative; illustrative Provider Handle; domain.

---

## REM-08-083 — Provider-Handle onboarding benefit is non-normative

**Source**  
Section 12 states that a Provider-issued Handle provides convenient onboarding.

**Requirement**  
**Non-normative Design Analysis:** a Provider-issued Handle can provide convenient onboarding.

**Classification**  
Non-normative; onboarding benefit; Provider Handle.

---

## REM-08-084 — Provider-Handle independence limitation is non-normative

**Source**  
Section 12 states that a Provider-issued Handle is less independent than a user-controlled domain.

**Requirement**  
**Non-normative Design Analysis:** a Provider-issued Handle is less Provider-independent than a separately user-controlled domain.

**Classification**  
Non-normative; Provider dependence; Handle control.

---

## REM-08-085 — Provider departure: retired

**Source**  
Section 12 lists be retired as a possible result when the user leaves the issuing Provider.

**Requirement**  
When a user leaves the issuing Provider, the Provider-based Handle MAY be retired.

**Classification**  
Provider departure; Handle lifecycle; permission.

---

## REM-08-086 — Provider departure: temporary redirect

**Source**  
Section 12 lists redirect temporarily as a possible result when the user leaves the issuing Provider.

**Requirement**  
When a user leaves the issuing Provider, the Provider-based Handle MAY redirect temporarily.

**Classification**  
Provider departure; Handle lifecycle; permission.

---

## REM-08-087 — Provider departure: replacement Handle

**Source**  
Section 12 lists be replaced when the user adopts another Handle as a possible result when the user leaves the issuing Provider.

**Requirement**  
When a user leaves the issuing Provider, the Provider-based Handle MAY be replaced when the user adopts another Handle.

**Classification**  
Provider departure; Handle lifecycle; permission.

---

## REM-08-088 — Relay Identifier unchanged after Provider departure

**Source**  
Section 12: when the user leaves the Provider, “the Relay Identifier remains unchanged.”

**Requirement**  
The Relay Identifier MUST remain unchanged when a user leaves the Provider that issued a Handle.

**Classification**  
Identifier continuity; Provider migration; Identity permanence.

---

## REM-08-089 — Loss of Provider Handle is not loss of Identity

**Source**  
Section 12: “Applications must not treat the loss of a provider-issued handle as the loss of the identity.”

**Requirement**  
Applications MUST NOT treat loss of a Provider-issued Handle as loss of the Relay Identity.

**Classification**  
Application behaviour; Handle loss; Identity continuity.

---

## REM-08-090 — Multiple Handles permitted

**Source**  
Section 13: “A Relay Identity may have multiple handles.”

**Requirement**  
A Relay Identity MAY have multiple Handles.

**Classification**  
Multiple Handles; Identity naming; permission.

---

## REM-08-091 — Multiple-Handle examples are non-normative

**Source**  
Section 13 illustrates domain, Provider and short Handle forms.

**Requirement**  
**Non-normative Examples:** one Relay Identity may use domain-based, Provider-issued and short-form Handles.

**Classification**  
Non-normative; illustrative Handle forms; multiple Handles.

---

## REM-08-092 — Handle-specific verification method

**Source**  
Section 13 states that each Handle may have its own verification method.

**Requirement**  
Each Handle MAY have its own a verification method.

**Classification**  
Handle metadata; verification method; multiple Handles.

---

## REM-08-093 — Handle-specific status

**Source**  
Section 13 states that each Handle may have its own status.

**Requirement**  
Each Handle MAY have its own a status.

**Classification**  
Handle metadata; status; multiple Handles.

---

## REM-08-094 — Handle-specific issue time

**Source**  
Section 13 states that each Handle may have its own issue time.

**Requirement**  
Each Handle MAY have its own an issue time.

**Classification**  
Handle metadata; issue time; multiple Handles.

---

## REM-08-095 — Handle-specific expiration

**Source**  
Section 13 states that each Handle may have its own expiration.

**Requirement**  
Each Handle MAY have its own an expiration.

**Classification**  
Handle metadata; expiration; multiple Handles.

---

## REM-08-096 — Handle-specific intended context

**Source**  
Section 13 states that each Handle may have its own intended context.

**Requirement**  
Each Handle MAY have its own an intended context.

**Classification**  
Handle metadata; intended context; multiple Handles.

---

## REM-08-097 — Handle-specific priority

**Source**  
Section 13 states that each Handle may have its own priority.

**Requirement**  
Each Handle MAY have its own a priority.

**Classification**  
Handle metadata; priority; multiple Handles.

---

## REM-08-098 — Preferred display Handle

**Source**  
Section 13: “One handle may be designated as preferred for display.”

**Requirement**  
One Handle MAY be designated as preferred for display.

**Classification**  
Display preference; multiple Handles; permission.

---

## REM-08-099 — Relay Identifier as durable Application reference

**Source**  
Section 13: “Applications should still store the Relay Identifier as the durable reference.”

**Requirement**  
Applications SHOULD store the Relay Identifier as the durable reference when displaying or using Handles.

**Classification**  
Application storage; durable reference; Handle change.

---

## REM-08-100 — Handle-status values are non-normative

**Source**  
Section 14 lists asserted, pending-verification, verified, expired, revoked, released, disputed and historical statuses.

**Requirement**  
**Non-normative Examples:** Handle status may be asserted, pending verification, verified, expired, revoked, released, disputed or historical.

**Classification**  
Non-normative; illustrative status vocabulary; Handle lifecycle.

**Notes**  
The list does not establish a closed canonical enumeration.

---

## REM-08-101 — Verification badge identifies verified property

**Source**  
Section 14: “A displayed verification badge should identify what was verified.”

**Requirement**  
A displayed Handle-verification badge SHOULD identify the property or control that was verified.

**Classification**  
User-facing claim; verification badge; precision.

---

## REM-08-102 — Verification-badge wording is non-normative

**Source**  
Section 14 contrasts “Verified control of miles.example.com” with “Verified person”.

**Requirement**  
**Non-normative Example:** a badge stating verified control of a domain is more precise than an unqualified verified-person claim.

**Classification**  
Non-normative; user-facing wording; claim precision.

---

## REM-08-103 — Domain control not legal-Identity verification

**Source**  
Section 14: “Domain control does not automatically verify legal identity.”

**Requirement**  
An implementation MUST NOT treat verified domain control alone as automatic verification of legal Identity.

**Classification**  
Verification boundary; domain control; legal Identity.

---

## REM-08-104 — Handle Binding definition

**Source**  
Section 15: “A Handle Binding links a handle to a Relay Identifier.”

**Requirement**  
A Handle Binding MUST link a Handle to a Relay Identifier.

**Classification**  
Core definition; Handle Binding; Relay Identifier.

---

## REM-08-105 — Handle Binding Handle

**Source**  
Section 15 states that a valid Handle Binding should contain or prove the Handle.

**Requirement**  
A valid Handle Binding SHOULD contain or prove the Handle.

**Classification**  
Recommended binding evidence; Handle; Handle verification.

---

## REM-08-106 — Handle Binding Relay Identifier

**Source**  
Section 15 states that a valid Handle Binding should contain or prove the Relay Identifier.

**Requirement**  
A valid Handle Binding SHOULD contain or prove the Relay Identifier.

**Classification**  
Recommended binding evidence; Relay Identifier; Handle verification.

---

## REM-08-107 — Handle Binding issue time

**Source**  
Section 15 states that a valid Handle Binding should contain or prove the issue time.

**Requirement**  
A valid Handle Binding SHOULD contain or prove the issue time.

**Classification**  
Recommended binding evidence; issue time; Handle verification.

---

## REM-08-108 — Handle Binding verification method

**Source**  
Section 15 states that a valid Handle Binding should contain or prove the verification method.

**Requirement**  
A valid Handle Binding SHOULD contain or prove the verification method.

**Classification**  
Recommended binding evidence; verification method; Handle verification.

---

## REM-08-109 — Handle Binding current status

**Source**  
Section 15 states that a valid Handle Binding should contain or prove the current status.

**Requirement**  
A valid Handle Binding SHOULD contain or prove the current status.

**Classification**  
Recommended binding evidence; current status; Handle verification.

---

## REM-08-110 — Optional Handle Binding expiration

**Source**  
Section 15 lists optional expiration as Handle Binding data.

**Requirement**  
A Handle Binding MAY contain or prove an expiration.

**Classification**  
Optional binding metadata; expiration; Handle lifecycle.

---

## REM-08-111 — Handle Binding proof from Handle authority

**Source**  
Section 15 states that a valid Handle Binding should contain or prove proof from the Handle authority.

**Requirement**  
A valid Handle Binding SHOULD contain or prove proof from the Handle authority.

**Classification**  
Recommended binding evidence; proof from Handle authority; Handle verification.

---

## REM-08-112 — Handle Binding Identity Document acknowledgement

**Source**  
Section 15 states that a valid Handle Binding should contain or prove acknowledgement in the Identity Document.

**Requirement**  
A valid Handle Binding SHOULD contain or prove acknowledgement in the Identity Document.

**Classification**  
Recommended binding evidence; Identity Document acknowledgement; Handle verification.

---

## REM-08-113 — Handle-Binding example is non-normative

**Source**  
Section 15 provides example JSON with Handle, Relay Identifier, verification time, method and status.

**Requirement**  
**Non-normative Example:** a Handle Binding may use a structured document containing Handle, Relay Identifier, verification time, method and status.

**Classification**  
Non-normative; illustrative binding document; JSON.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 11–15; Section 16 and later bidirectional-verification requirements are excluded.
- HTTPS, Handle, status, badge and JSON examples remain non-normative.
- Exact HTTPS location and structure remain provisional.

## Numbering verification

- Previous endpoint: `REM-08-075`.
- Current range: `REM-08-076` through `REM-08-113`.
- Thirty-eight identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- Handle-specific metadata and Handle Binding evidence fields remain independently traceable.
- Optional expiration remains `MAY`, not a mandatory field.

## Normative-language verification

- HTTPS transport and signed evidence retain `SHOULD`.
- Provider-issued and multiple Handles remain permissions.
- Provider departure does not change the Relay Identifier or erase the Identity.
- Domain control alone does not establish legal Identity.

## Non-normative and provisional verification

- Example URLs, documents, Handle forms, status values and badge text remain non-normative.
- No closed Handle-status enumeration is created.
- HTTPS resource location and structure remain provisional.

## Editorial verification

- Applications retain the Relay Identifier as the durable reference.
- Handle loss remains distinct from Identity loss.
- A Handle Binding links a Handle to a Relay Identifier and preserves authority evidence.
