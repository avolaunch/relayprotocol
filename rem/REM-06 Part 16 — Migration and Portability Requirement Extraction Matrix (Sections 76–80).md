# REM-06 Part 16 — Migration and Portability Requirement Extraction Matrix (Sections 76–80)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 76–80 of `design-notes/06-migration-and-portability-model.md`.

The source model is the sole normative source for the requirements below. Explanatory wording has been added only to make each requirement independently readable, testable and traceable. Provider comparison remains outside the core protocol, test-import inspection items remain illustrative, and policy qualifications remain intact.

---

## Extraction scope

This part covers Sections 76–80: user experience, provider comparison, migration test mode, provider exit plans and provider shutdown.

Requirement identifiers continue from Part 15, beginning with `REM-06-479`.

---

# 76. User experience requirements

## REM-06-479 — Migration must be understandable

**Source**  
Section 76: “Migration must be understandable to ordinary users.”

**Requirement**  
Migration MUST be understandable to ordinary users.

**Classification**  
Mandatory usability; ordinary users; migration comprehension.

---

## REM-06-480 — Show what is moving

**Source**  
Section 76: “The user should be shown: what is moving”.

**Requirement**  
The user SHOULD be shown what is moving during migration.

**Classification**  
Recommended user disclosure; migration scope; included data.

---

## REM-06-481 — Show what is not moving

**Source**  
Section 76: “The user should be shown: what is not moving”.

**Requirement**  
The user SHOULD be shown what is not moving during migration.

**Classification**  
Recommended user disclosure; migration exclusions; scope.

---

## REM-06-482 — Show service-interruption status

**Source**  
Section 76: “The user should be shown: whether service will be interrupted”.

**Requirement**  
The user SHOULD be shown whether service will be interrupted.

**Classification**  
Recommended user disclosure; interruption; service continuity.

---

## REM-06-483 — Show application-connectivity status

**Source**  
Section 76: “The user should be shown: whether applications will remain connected”.

**Requirement**  
The user SHOULD be shown whether applications will remain connected.

**Classification**  
Recommended user disclosure; application connectivity; continuity.

---

## REM-06-484 — Show private-data support

**Source**  
Section 76: “The user should be shown: whether private data is supported”.

**Requirement**  
The user SHOULD be shown whether private data is supported by the Destination Provider.

**Classification**  
Recommended user disclosure; private data; destination capability.

---

## REM-06-485 — Show incompatible records

**Source**  
Section 76: “The user should be shown: whether any records are incompatible”.

**Requirement**  
The user SHOULD be shown whether any records are incompatible.

**Classification**  
Recommended user disclosure; record compatibility; migration limitation.

---

## REM-06-486 — Show source-provider retention

**Source**  
Section 76: “The user should be shown: what the source provider will retain”.

**Requirement**  
The user SHOULD be shown what the Source Provider will retain after migration.

**Classification**  
Recommended user disclosure; residual data; Source Provider.

---

## REM-06-487 — Show destination activation time

**Source**  
Section 76: “The user should be shown: when the destination becomes active.”

**Requirement**  
The user SHOULD be shown when the Destination Provider becomes active.

**Classification**  
Recommended user disclosure; activation time; Destination Provider.

---

## REM-06-488 — Commit-hash knowledge is not required

**Source**  
Section 76: “The user should not need to understand commit hashes to migrate safely.”

**Requirement**  
The user SHOULD NOT need to understand commit hashes in order to migrate safely.

**Classification**  
Recommended usability; implementation abstraction; safe migration.

---

# 77. Provider comparison

## REM-06-489 — Compare supported Relay version

**Source**  
Section 77: “A migration interface may compare destination providers by: supported Relay version”.

**Requirement**  
A migration interface MAY compare Destination Providers by supported Relay version.

**Classification**  
Optional comparison dimension; protocol version; provider selection.

---

## REM-06-490 — Compare storage

**Source**  
Section 77: “A migration interface may compare destination providers by: storage”.

**Requirement**  
A migration interface MAY compare Destination Providers by storage offering.

**Classification**  
Optional comparison dimension; storage; provider selection.

---

## REM-06-491 — Compare price

**Source**  
Section 77: “A migration interface may compare destination providers by: price”.

**Requirement**  
A migration interface MAY compare Destination Providers by price.

**Classification**  
Optional comparison dimension; price; provider selection.

---

## REM-06-492 — Compare jurisdiction

**Source**  
Section 77: “A migration interface may compare destination providers by: jurisdiction”.

**Requirement**  
A migration interface MAY compare Destination Providers by jurisdiction.

**Classification**  
Optional comparison dimension; jurisdiction; provider selection.

---

## REM-06-493 — Compare recovery options

**Source**  
Section 77: “A migration interface may compare destination providers by: recovery options”.

**Requirement**  
A migration interface MAY compare Destination Providers by recovery options.

**Classification**  
Optional comparison dimension; recovery; provider selection.

---

## REM-06-494 — Compare private-vault support

**Source**  
Section 77: “A migration interface may compare destination providers by: private-vault support”.

**Requirement**  
A migration interface MAY compare Destination Providers by private-vault support.

**Classification**  
Optional comparison dimension; private vault; provider selection.

---

## REM-06-495 — Compare portability guarantees

**Source**  
Section 77: “A migration interface may compare destination providers by: portability guarantees”.

**Requirement**  
A migration interface MAY compare Destination Providers by portability guarantees.

**Classification**  
Optional comparison dimension; portability guarantee; provider selection.

---

## REM-06-496 — Compare backup support

**Source**  
Section 77: “A migration interface may compare destination providers by: backup support”.

**Requirement**  
A migration interface MAY compare Destination Providers by backup support.

**Classification**  
Optional comparison dimension; backup; provider selection.

---

## REM-06-497 — Compare content policies

**Source**  
Section 77: “A migration interface may compare destination providers by: content policies”.

**Requirement**  
A migration interface MAY compare Destination Providers by content policies.

**Classification**  
Optional comparison dimension; content policy; provider selection.

---

## REM-06-498 — Compare application compatibility

**Source**  
Section 77: “A migration interface may compare destination providers by: application compatibility.”

**Requirement**  
A migration interface MAY compare Destination Providers by application compatibility.

**Classification**  
Optional comparison dimension; application compatibility; provider selection.

**Notes**  
Section 77 states that this comparison layer is outside the core protocol, although it may improve practical Provider competition.

---

# 78. Migration test mode

## REM-06-499 — Destination may offer non-authoritative test import

**Source**  
Section 78: “A destination may offer a non-authoritative test import.”

**Requirement**  
The Destination Provider MAY offer a non-authoritative test import.

**Classification**  
Destination capability permission; test import; non-authoritative state.

---

## REM-06-500 — Test-import inspection is a non-normative example

**Source**  
Section 78 states that a test import allows inspection of record rendering, unsupported schemas, media availability, application compatibility and storage usage.

**Requirement**  
**Non-normative Example:** a test import may allow the user to inspect record rendering, unsupported schemas, media availability, application compatibility and storage usage.

**Classification**  
Non-normative; illustrative test-import inspection; migration preview.

---

## REM-06-501 — Test import cannot publish records

**Source**  
Section 78: “A test import must not: publish records”.

**Requirement**  
A non-authoritative test import MUST NOT publish records.

**Classification**  
Test-mode invariant; publication prohibition; non-authoritative import.

---

## REM-06-502 — Test import cannot accept canonical writes

**Source**  
Section 78: “A test import must not: accept canonical writes”.

**Requirement**  
A non-authoritative test import MUST NOT accept canonical writes.

**Classification**  
Test-mode invariant; write prohibition; canonical authority.

---

## REM-06-503 — Test import cannot change Identity resolution

**Source**  
Section 78: “A test import must not: change identity resolution”.

**Requirement**  
A non-authoritative test import MUST NOT change Identity resolution.

**Classification**  
Test-mode invariant; Identity resolution; authority continuity.

---

## REM-06-504 — Test import cannot appear active

**Source**  
Section 78: “A test import must not: appear as the active provider.”

**Requirement**  
A non-authoritative test import MUST NOT appear as the active Provider.

**Classification**  
Test-mode invariant; active-provider representation; authority clarity.

---

# 79. Provider exit plan

## REM-06-505 — Publish standard-export availability

**Source**  
Section 79: “Every compliant provider should publish an exit plan explaining: standard export availability”.

**Requirement**  
Every compliant Provider SHOULD publish an exit plan explaining standard-export availability.

**Classification**  
Recommended exit-plan disclosure; standard export; portability readiness.

---

## REM-06-506 — Publish migration-API availability

**Source**  
Section 79: “Every compliant provider should publish an exit plan explaining: migration API availability”.

**Requirement**  
Every compliant Provider SHOULD publish an exit plan explaining migration-API availability.

**Classification**  
Recommended exit-plan disclosure; migration API; portability readiness.

---

## REM-06-507 — Publish backup options

**Source**  
Section 79: “Every compliant provider should publish an exit plan explaining: backup options”.

**Requirement**  
Every compliant Provider SHOULD publish an exit plan explaining available backup options.

**Classification**  
Recommended exit-plan disclosure; backup; resilience.

---

## REM-06-508 — Publish closure notice period

**Source**  
Section 79: “Every compliant provider should publish an exit plan explaining: notice period before closure”.

**Requirement**  
Every compliant Provider SHOULD publish an exit plan explaining the notice period before closure.

**Classification**  
Recommended exit-plan disclosure; closure notice; user preparation.

---

## REM-06-509 — Publish unpaid-account handling

**Source**  
Section 79: “Every compliant provider should publish an exit plan explaining: handling of unpaid accounts”.

**Requirement**  
Every compliant Provider SHOULD publish an exit plan explaining how unpaid accounts are handled.

**Classification**  
Recommended exit-plan disclosure; unpaid accounts; access continuity.

---

## REM-06-510 — Publish residual-data deletion handling

**Source**  
Section 79: “Every compliant provider should publish an exit plan explaining: residual-data deletion”.

**Requirement**  
Every compliant Provider SHOULD publish an exit plan explaining residual-data deletion.

**Classification**  
Recommended exit-plan disclosure; residual data; deletion.

---

## REM-06-511 — Publish emergency-access procedure

**Source**  
Section 79: “Every compliant provider should publish an exit plan explaining: emergency access procedure.”

**Requirement**  
Every compliant Provider SHOULD publish an exit plan explaining its emergency-access procedure.

**Classification**  
Recommended exit-plan disclosure; emergency access; provider failure.

---

## REM-06-512 — Portability cannot first be discovered at insolvency

**Source**  
Section 79: “Provider insolvency must not be the first time users discover whether their repository is portable.”

**Requirement**  
Provider insolvency MUST NOT be the first time users can discover whether their repository is portable.

**Classification**  
Portability-readiness invariant; provider insolvency; prior disclosure.

---

# 80. Provider shutdown

## REM-06-513 — Notify users of planned shutdown

**Source**  
Section 80: “A provider planning shutdown should: notify users”.

**Requirement**  
A Provider planning shutdown SHOULD notify users.

**Classification**  
Recommended shutdown action; user notification; provider exit.

---

## REM-06-514 — Stop accepting long-term commitments

**Source**  
Section 80: “A provider planning shutdown should: stop accepting long-term commitments”.

**Requirement**  
A Provider planning shutdown SHOULD stop accepting long-term commitments.

**Classification**  
Recommended shutdown action; commitment limitation; provider exit.

---

## REM-06-515 — Provide migration tools

**Source**  
Section 80: “A provider planning shutdown should: provide migration tools”.

**Requirement**  
A Provider planning shutdown SHOULD provide migration tools.

**Classification**  
Recommended shutdown action; migration tooling; user exit.

---

## REM-06-516 — Permit bulk transfer

**Source**  
Section 80: “A provider planning shutdown should: permit bulk transfer”.

**Requirement**  
A Provider planning shutdown SHOULD permit bulk transfer.

**Classification**  
Recommended shutdown action; bulk transfer; user exit.

---

## REM-06-517 — Publish signed shutdown status

**Source**  
Section 80: “A provider planning shutdown should: publish signed shutdown status”.

**Requirement**  
A Provider planning shutdown SHOULD publish signed shutdown status.

**Classification**  
Recommended shutdown action; signed status; verifiability.

---

## REM-06-518 — Maintain transitional resolution or redirection

**Source**  
Section 80: “A provider planning shutdown should: maintain resolution or redirection for a transition period”.

**Requirement**  
A Provider planning shutdown SHOULD maintain resolution or redirection for a transition period.

**Classification**  
Recommended shutdown action; transitional resolution; continuity.

---

## REM-06-519 — Support recovery exports

**Source**  
Section 80: “A provider planning shutdown should: support recovery exports”.

**Requirement**  
A Provider planning shutdown SHOULD support recovery exports.

**Classification**  
Recommended shutdown action; recovery export; resilience.

---

## REM-06-520 — Delete residual data according to policy

**Source**  
Section 80: “A provider planning shutdown should: delete residual data according to policy.”

**Requirement**  
A Provider planning shutdown SHOULD delete residual data according to applicable policy.

**Classification**  
Qualified recommended shutdown action; residual data; policy compliance.

---

## REM-06-521 — Permit ecosystem assistance

**Source**  
Section 80: “The protocol should permit ecosystem services to assist affected users.”

**Requirement**  
The protocol SHOULD permit ecosystem services to assist users affected by Provider shutdown.

**Classification**  
Recommended protocol capability; ecosystem assistance; provider shutdown.

---

# Editorial QA record

## Scope verification

- Source content was limited to Sections 76–80 of `design-notes/06-migration-and-portability-model.md`.
- Section 81 and later emergency-export requirements were excluded.
- Provider comparison remains outside the core protocol and test-import inspection remains illustrative.

## Numbering verification

- Previous final requirement: `REM-06-478`.
- First requirement in this part: `REM-06-479`.
- Final requirement in this part: `REM-06-521`.
- Requirement identifiers are continuous, unique and ordered according to the source sections.

## Traceability verification

- Every requirement contains **Source**, **Requirement** and **Classification**.
- User disclosures, optional comparison dimensions, test-mode prohibitions, exit-plan fields and shutdown actions were extracted separately because each is independently verifiable.
- Policy and knowledge qualifications remain visible.

## Normative-language verification

- Migration understandability, test-mode prohibitions and prior portability discoverability remain mandatory.
- User disclosures, exit-plan publication, shutdown actions and ecosystem assistance retain `SHOULD` strength.
- Provider comparison and non-authoritative test import remain optional `MAY` capabilities.
- Test-import inspection remains an explicitly non-normative example.

## Editorial verification

- Ordinary users receive migration consequences without needing commit-hash knowledge.
- Provider comparison remains optional and outside the core protocol.
- Test imports cannot publish, write canonically, change resolution or appear active.
- Exit plans expose portability before insolvency and shutdown procedures preserve practical exit routes.
