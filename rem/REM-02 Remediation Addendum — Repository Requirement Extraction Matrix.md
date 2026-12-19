# REM-02 Remediation Addendum — Repository Requirement Extraction Matrix

## Document status

**Status:** Remediation draft  
**Authoritative source:** `design-notes/02-repository-model.md`  
**Historical extraction:** REM-02 Parts 1–10, `RREM-0001`–`RREM-0232`  
**Addendum identifiers:** `RREM-0233`–`RREM-0282`

This addendum preserves the original RREM identifiers and adds source content omitted from the historical extraction. It does not renumber earlier entries. The Section 33–37 crosswalks below record repeated or editorial content without promoting it into new protocol requirements.

---

# 1. Additional source-aligned entries

| RREM ID | Repository Section | Requirement Summary | Requirement Type | Normative Intent | Related Identity Requirements | Related Invariants | Editorial Notes |
|---|---|---|---|---|---|---|---|
| **RREM-0233** | 19. Encryption | Public Records MAY be stored unencrypted at rest, subject to provider security practices. | Behavioural | MAY | — | CI-03 | Preserve the source permission and provider-security qualification. |
| **RREM-0234** | 19. Encryption | Restricted and Private Records SHOULD support encryption. | Behavioural | SHOULD | — | CI-02 | Do not strengthen SHOULD to MUST. |
| **RREM-0235** | 19. Encryption | The protocol MUST distinguish provider-controlled encryption, encryption controlled through identity-associated keys, and end-to-end encryption where the provider cannot read content. | Architectural | MUST | — | CI-02 | The three source models are distinct. |
| **RREM-0236** | 19. Encryption | Relay v0.1 does not need to standardise every encryption mode. | Editorial | PROVISIONAL SCOPE | — | — | Preserve the source’s v0.1 limitation; do not treat this as a requirement to implement every mode. |
| **RREM-0237** | 19. Encryption | Exports and migrations MUST preserve the ability to decrypt authorised Records. | Behavioural | MUST | — | CI-03 | Applies to authorised data and both export and migration. |
| **RREM-0238** | 19. Encryption | A provider migration MUST NOT leave the user with encrypted data whose only decryption key belongs to the former provider. | Behavioural | MUST NOT | — | CI-02, CI-03 | Direct migration safeguard. |
| **RREM-0239** | 29. Repository Deletion | Relay v0.1 SHOULD require a verified export or explicit waiver before a managed provider completes destructive Repository erasure. | Behavioural | SHOULD | — | CI-08 | Preserve the source’s SHOULD and both alternatives. |
| **RREM-0240** | 34. Compliance scenario | A basic Repository implementation SHOULD pass the source scenario covering creation through Application X, reading and updating through Application Y, revocation, migration, and continued access without losing identity, history or application continuity. | Compliance | SHOULD | — | CI-03, CI-05, CI-08 | Scenario values, identifiers, provider names and sample post are illustrative. |
| **RREM-0241** | 35.1 Repository data structure | Which authenticated data structure best balances verification, synchronisation, mutation, implementation complexity and partial retrieval? | Editorial | OPEN QUESTION | — | — | Unresolved; do not answer through extraction. |
| **RREM-0242** | 35.2 Commit granularity | Should applications create one Commit per action, or may providers batch authorised actions into one Commit? | Editorial | OPEN QUESTION | — | — | Unresolved. |
| **RREM-0243** | 35.3 Record signatures | Should every Record be individually signed, or is signing the containing Commit sufficient? | Editorial | OPEN QUESTION | — | — | Unresolved. |
| **RREM-0244** | 35.4 Historical retention | How much previous Record content must a compliant provider retain? | Editorial | OPEN QUESTION | — | — | Unresolved. |
| **RREM-0245** | 35.5 Tombstones | What minimum deletion metadata must remain after Record content is removed? | Editorial | OPEN QUESTION | — | — | Unresolved. |
| **RREM-0246** | 35.6 Private records | Should restricted and private Records share the public Repository structure or use a separate encrypted Repository? | Editorial | OPEN QUESTION | — | — | Unresolved. |
| **RREM-0247** | 35.7 Fork resolution | What exact rules determine the canonical branch after conflicting histories arise? | Editorial | OPEN QUESTION | — | — | Unresolved. |
| **RREM-0248** | 35.8 Blob portability | Must migration physically copy every Blob, or may a verified external storage reference remain valid? | Editorial | OPEN QUESTION | — | — | Unresolved. |
| **RREM-0249** | 35.9 Large repositories | How should partial synchronisation and collection-based migration work for very large media histories? | Editorial | OPEN QUESTION | — | — | Unresolved. |
| **RREM-0250** | 35.10 Schema registry | Should Relay operate one canonical schema registry, use distributed schema publication, or support both? | Editorial | OPEN QUESTION | — | — | Unresolved. |
| **RREM-0251** | 36.1 Provisional decision | Relay v0.1 provisionally assumes one canonical Repository per Relay Identity. | Editorial | PROVISIONAL | — | CI-01 | Not a permanent architectural commitment. |
| **RREM-0252** | 36.2 Provisional decision | Relay v0.1 provisionally assumes one primary Relay Provider at a time. | Editorial | PROVISIONAL | — | CI-03 | Not a permanent architectural commitment. |
| **RREM-0253** | 36.3 Provisional decision | Relay v0.1 provisionally assumes stable Record URIs. | Editorial | PROVISIONAL | — | CI-05 | Keep the provisional marker. |
| **RREM-0254** | 36.4 Provisional decision | Relay v0.1 provisionally assumes schema-based JSON Records. | Editorial | PROVISIONAL | — | CI-08 | Keep the provisional marker. |
| **RREM-0255** | 36.5 Provisional decision | Relay v0.1 provisionally assumes content-addressed Blobs. | Editorial | PROVISIONAL | — | CI-08 | Keep the provisional marker and the source’s practical qualifications. |
| **RREM-0256** | 36.6 Provisional decision | Relay v0.1 provisionally assumes signed, hash-linked Commits. | Editorial | PROVISIONAL | — | CI-08 | Keep the provisional marker. |
| **RREM-0257** | 36.7 Provisional decision | Relay v0.1 provisionally assumes one current canonical Repository Head. | Editorial | PROVISIONAL | — | CI-08 | Keep the provisional marker. |
| **RREM-0258** | 36.8 Provisional decision | Relay v0.1 provisionally assumes a provider-independent export format. | Editorial | PROVISIONAL | — | CI-03 | Keep the provisional marker. |
| **RREM-0259** | 36.9 Provisional decision | Relay v0.1 provisionally assumes migration through copy, verification, synchronisation and Identity update. | Editorial | PROVISIONAL | — | CI-03 | Keep the provisional marker. |
| **RREM-0260** | 36.10 Provisional decision | Relay v0.1 provisionally assumes preservation of unknown collections. | Editorial | PROVISIONAL | — | CI-03 | Keep the provisional marker. |
| **RREM-0261** | 36.11 Provisional decision | Relay v0.1 provisionally assumes logical deletion with retained tombstone metadata. | Editorial | PROVISIONAL | — | CI-08 | This is provisional scope, not a final erasure rule. |
| **RREM-0262** | 36.12 Provisional decision | Relay v0.1 provisionally assumes no public blockchain. | Editorial | PROVISIONAL | — | — | Keep the provisional marker. |
| **RREM-0263** | 36.13 Provisional decision | Relay v0.1 provisionally focuses initially on public and moderately restricted Records. | Editorial | PROVISIONAL | — | CI-02 | Keep the provisional scope and do not imply private records are prohibited. |
| **RREM-0264** | 36.14 Provisional decision | Relay v0.1 provisionally assumes explicit detection of Repository forks. | Editorial | PROVISIONAL | — | CI-08 | Keep the provisional marker. |
| **RREM-0265** | 36.15 Provisional decision | Relay v0.1 provisionally assumes manual, Controller-authorised resolution of conflicting histories. | Editorial | PROVISIONAL | — | CI-02, CI-08 | Keep the provisional marker. |
| **RREM-0266** | 31. Application obligations | Applications MUST request only the permissions they require. | Behavioural | MUST | — | CI-02 | Cross-reference the Application and Permission model during catalogue reconciliation. |
| **RREM-0267** | 31. Application obligations | Applications MUST identify themselves when creating Records. | Behavioural | MUST | — | CI-02 | Preserve application provenance. |
| **RREM-0268** | 31. Application obligations | Applications MUST handle permission revocation. | Behavioural | MUST | — | CI-02 | Detailed revocation behaviour is specified in the Application and Permission model. |
| **RREM-0269** | 31. Application obligations | Applications MUST NOT change unknown Records. | Behavioural | MUST NOT | — | CI-08 | Do not confuse unknown Records with unknown Collections or Schemas. |
| **RREM-0270** | 31. Application obligations | Applications MUST submit operations through valid Repository interfaces. | Behavioural | MUST | — | CI-08 | Preserve the protocol-interface condition. |
| **RREM-0271** | 30. Provider obligations | Providers MUST report Repository status accurately. | Behavioural | MUST | — | CI-03 | Complements the status categories described in Section 28. |
| **RREM-0272** | 33. Repository invariants | A deleted Blob MUST NOT be considered available merely because its hash remains in Repository History. | Constitutional | MUST NOT | — | CI-08 | Captures Invariant 8. |
| **RREM-0273** | 24.3 Migration activation | The new provider becomes authoritative only after Repository verification, final synchronisation, Identity Document update and confirmation of readiness. | Behavioural | MUST | REL-ID-070 | CI-03, CI-08 | Preserve all four activation conditions. |
| **RREM-0274** | 23.1 Export completeness | An export MUST declare whether it is complete, partial, public-only, metadata-only, date-limited or collection-limited. | Behavioural | MUST | — | CI-03 | Preserve all source categories. |
| **RREM-0275** | 23.1 Export completeness | A provider MUST NOT label an incomplete archive as a complete Relay export. | Behavioural | MUST NOT | — | CI-03 | Direct source prohibition. |
| **RREM-0276** | 24.2 Final synchronisation | If a Repository remains active during transfer, providers MUST synchronise Commits created after the initial export. | Behavioural | MUST | — | CI-08 | Preserve the condition that the Repository remains active. |
| **RREM-0277** | 24.4 Old provider behaviour | After migration, the old provider MUST NOT accept new authoritative Commits unless migration is reversed or a defined multi-provider model is used. | Behavioural | MUST NOT | — | CI-03, CI-08 | Preserve both stated exceptions. |
| **RREM-0278** | 25. Fork detection | Relay MUST detect conflicting Commit histories rather than silently merge them. | Behavioural | MUST | — | CI-08 | Direct source requirement. |
| **RREM-0279** | 25.1 Fork definition | A fork exists when two valid-looking Commits reference the same previous Commit but produce different successors. | Editorial | SOURCE DEFINITION | — | CI-08 | Definition; not a separate operation. |
| **RREM-0280** | 25.2 Fork resolution | Relay v0.1 SHOULD use an explicit resolution operation authorised by the identity Controller. | Behavioural | SHOULD | — | CI-02, CI-08 | Preserve the SHOULD and Controller-authorisation condition. |
| **RREM-0281** | 28. Repository availability | A Relay Provider SHOULD expose service availability and Repository status. | Behavioural | SHOULD | — | CI-03 | The named statuses are examples, not a closed vocabulary. |
| **RREM-0282** | 28. Repository availability | Applications SHOULD distinguish unresolved Identity, unavailable Repository, deleted Record, suspended Provider and blocked Identity. | Behavioural | SHOULD | REL-ID-100 | CI-03 | Preserve SHOULD and the source’s separate conditions. |

---

# 2. Coverage crosswalks for repeated source material

## 2.1 Section 30 — Provider obligations

| Source obligation | Existing extraction coverage |
|---|---|
| Preserve Record identifiers | `RREM-0041`–`RREM-0047`, `RREM-0152` |
| Preserve unknown Collections | `RREM-0055`, `RREM-0056`, `RREM-0162` |
| Verify authorised Commits and prevent unauthorised changes | `RREM-0081`–`RREM-0098` |
| Provide standard export | `RREM-0148`–`RREM-0156` |
| Support migration | `RREM-0157`–`RREM-0170` |
| Expose current Repository Head | `RREM-0089`–`RREM-0093` |
| Maintain sufficient history for verification | `RREM-0071`–`RREM-0080` |
| Distinguish access classifications | `RREM-0120`–`RREM-0125` |
| Report status accurately | `RREM-0271` |
| Avoid claiming ownership merely through hosting | `RREM-0203` |

## 2.2 Section 31 — Application obligations

| Source obligation | Extraction coverage |
|---|---|
| Request only required permissions | `RREM-0266` |
| Use stable Record URIs | `RREM-0041`–`RREM-0047` |
| Identify the application when creating Records | `RREM-0267` |
| Respect Record classifications | `RREM-0120`–`RREM-0125` |
| Handle revocation | `RREM-0268` |
| Do not present cached data as canonical | `RREM-0019`, `RREM-0177`–`RREM-0185` |
| Preserve provenance when transforming Records | `RREM-0103`–`RREM-0108` |
| Do not change unknown Records | `RREM-0269` |
| Submit operations through valid Repository interfaces | `RREM-0270` |
| Do not require surrender of Repository Identifier | `RREM-0207` |

## 2.3 Section 32 — Required v0.1 operation crosswalk

The source’s operation list is retained as a single minimum capability set in `RREM-0208`–`RREM-0214`. The following mappings make the coverage testable without duplicating every operation as a new requirement.

| Source operation(s) | Existing extraction coverage |
|---|---|
| Create Repository; read metadata | `RREM-0001`–`RREM-0030` |
| Read Repository Head | `RREM-0089`–`RREM-0093` |
| List Collections | `RREM-0048`–`RREM-0056` |
| Read, create, update, delete Record; list versions | `RREM-0031`–`RREM-0040`, `RREM-0061`–`RREM-0080` |
| Verify Record; submit, verify and list Commits | `RREM-0081`–`RREM-0102` |
| Upload Blob; read Blob metadata | `RREM-0109`–`RREM-0119` |
| Export/import Repository; verify export | `RREM-0148`–`RREM-0156`, `RREM-0169` |
| Initiate, synchronise and complete migration | `RREM-0157`–`RREM-0170`, `RREM-0273`, `RREM-0276`, `RREM-0277` |
| Detect conflicting history | `RREM-0171`–`RREM-0176`, `RREM-0278`–`RREM-0280` |

## 2.4 Section 33 — Repository invariant crosswalk

| Invariant | Existing or added extraction |
|---|---|
| Provider change does not change Repository Identifier | `RREM-0003`, `RREM-0028`, `RREM-0029`, `RREM-0157`, `RREM-0216` |
| Provider change does not change existing Record URIs | `RREM-0042`–`RREM-0047` |
| Every accepted change belongs to a valid authorised Commit | `RREM-0081`–`RREM-0088`, `RREM-0090`, `RREM-0094`–`RREM-0098` |
| Valid Commit points to previous canonical Commit, except initial Commit | `RREM-0083`, `RREM-0086`, `RREM-0090` |
| Application creation/display does not make the application canonical owner | `RREM-0002`, `RREM-0004`, `RREM-0018`, `RREM-0203`, `RREM-0207` |
| Unknown valid Collections survive export and migration | `RREM-0055`, `RREM-0056`, `RREM-0162` |
| Update does not erase prior-version evidence | `RREM-0063)–`RREM-0068`, `RREM-0071)–`RREM-0080` |
| Deleted Blob is not available merely because its hash remains in history | `RREM-0272` |
| Cache or index does not become canonical Repository | `RREM-0019`, `RREM-0178)–`RREM-0185` |
| Migration is not complete until receiving Repository is verified and discoverable | `RREM-0154`, `RREM-0167`, `RREM-0273`, `RREM-0276` |
| Conflicting Repository Heads are not both presented as canonical | `RREM-0171)–`RREM-0176`, `RREM-0278)–`RREM-0280` |
| Provider-specific internal identifiers do not replace protocol identifiers | `RREM-0030`, `RREM-0041)–`RREM-0047`, `RREM-0057)–`RREM-0060` |

## 2.5 Section 37 — Core principle and hand-off

The closing principle is explanatory source accounting, not an additional operational requirement. The hand-off to the Relay Record Model is outside the Repository extraction. `RREM-0230)–`RREM-0232` remain editorial and do not enter EA-05-02's normative requirement count.

---

# 3. Addendum numbering and status

The historical sequence remains intact through `RREM-0232`; new rows continue at `RREM-0233) and end at `RREM-0282). Entries classified Editorial, Source Accounting, Source Definition, Open Question or Provisional remain outside the normative Repository catalogue unless a later editorial decision explicitly changes their status.
