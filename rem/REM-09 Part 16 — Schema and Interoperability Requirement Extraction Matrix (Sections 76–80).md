# REM-09 Part 16 — Schema and Interoperability Requirement Extraction Matrix (Sections 76–80)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 76–80 of `design-notes/09-schema-and-interoperability-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-09 sequence from `REM-09-276`.

---

## Extraction scope

This part covers Sections 76–80: read fallback, open-with discovery, proprietary encryption, proprietary Blobs and executable Records.

Requirement identifiers continue at `REM-09-277`.

---

## REM-09-277 — Safe read fallback permitted

**Source**  
Section 76 states that an Application unable to understand a Record fully may provide a safe fallback.

**Requirement**  
An Application that cannot understand a Record fully MAY provide a safe read fallback.

**Classification**  
Read fallback; unsupported Record; Application permission.

---

## REM-09-278 — Fallback message is non-normative

**Source**  
Section 76 gives an illustrative message explaining that the Application cannot display the Record's format.

**Requirement**  
**Non-normative Example:** a read fallback may explain that the Record uses a format the Application cannot display.

**Classification**  
Non-normative; illustrative fallback text; unsupported format.

---

## REM-09-279 — Safe fallback metadata permitted

**Source**  
Section 76 states that the Application may still show Schema name, Publisher, creation time, safe metadata and an open-with option.

**Requirement**  
A safe read fallback MAY show the Schema name, Schema Publisher, creation time, safe metadata and an option to open a supporting Application.

**Classification**  
Read fallback; safe metadata; Application permission.

---

## REM-09-280 — No corrupted or misleading fallback content

**Source**  
Section 76: “It must not display corrupted or misleading content.”

**Requirement**  
A read fallback MUST NOT display corrupted or misleading content.

**Classification**  
Read fallback; content integrity; prohibition.

---

## REM-09-281 — Open-with discovery permitted

**Source**  
Section 77: “A provider may help the user discover applications supporting a schema.”

**Requirement**  
A Provider MAY help a user discover Applications that support a Schema.

**Classification**  
Open-with discovery; Provider; permission.

---

## REM-09-282 — Open-with listing is non-normative

**Source**  
Section 77 illustrates listing Applications that can open a design-canvas Schema.

**Requirement**  
**Non-normative Example:** open-with discovery may list multiple Applications supporting a specialised Schema.

**Classification**  
Non-normative; illustrative Application directory; open-with discovery.

---

## REM-09-283 — Application directory optional

**Source**  
Section 77: “This application directory is optional.”

**Requirement**  
An Application-support directory MAY be omitted.

**Classification**  
Application directory; optional feature; permission.

---

## REM-09-284 — No exclusive Publisher control over supporting Applications

**Source**  
Section 77: “The schema publisher must not have exclusive control over which applications may support the format.”

**Requirement**  
A Schema Publisher MUST NOT have exclusive control over which Applications may support the Schema format.

**Classification**  
Schema Publisher; Application competition; exclusivity prohibition.

---

## REM-09-285 — No proprietary encryption for client lock-in

**Source**  
Section 78: “An application must not deliberately encrypt ordinary user records solely to prevent other compatible clients from reading them.”

**Requirement**  
An Application MUST NOT deliberately encrypt ordinary user Records solely to prevent other compatible clients from reading them.

**Classification**  
Proprietary encryption; client lock-in; prohibition.

---

## REM-09-286 — Qualified encryption purposes

**Source**  
Section 78 states that encryption is appropriate where required for privacy, user security, protected intellectual property or legal restrictions.

**Requirement**  
Encryption MAY be used where required for privacy, user security, protected intellectual property or legal restrictions.

**Classification**  
Encryption; qualified purpose; permission.

---

## REM-09-287 — Portable decryption or transfer

**Source**  
Section 78 states that where Application-specific encryption is used, the user must retain a portable way to decrypt or transfer the Record.

**Requirement**  
Where Application-specific encryption is used, the user MUST retain a portable way to decrypt or transfer the Record.

**Classification**  
Application-specific encryption; user portability; mandatory capability.

---

## REM-09-288 — Specialised binary format reference permitted

**Source**  
Section 79: “A schema may reference specialised binary formats.”

**Requirement**  
A Relay Schema MAY reference specialised binary formats.

**Classification**  
Proprietary Blob; specialised format; permission.

---

## REM-09-289 — Binary-format documentation disclosure

**Source**  
Section 79 states that Schema documentation should disclose seven named properties.

**Requirement**  
Schema documentation SHOULD disclose the file format, version, media type, whether the format is documented, required software, conversion options and licensing restrictions.

**Classification**  
Binary format; documentation disclosure; recommendation.

---

## REM-09-290 — Preserve unsupported Blob

**Source**  
Section 79: “Providers must preserve the blob even if they cannot open it.”

**Requirement**  
Providers MUST preserve a referenced Blob even when they cannot open it.

**Classification**  
Blob preservation; Provider obligation; unsupported format.

---

## REM-09-291 — Heightened safeguards for executable Records

**Source**  
Section 80: “Schemas containing executable code or automation require heightened safeguards.”

**Requirement**  
Schemas containing executable code or automation MUST receive heightened safeguards.

**Classification**  
Executable Record; automation; security safeguard.

---

## REM-09-292 — Executable-Schema declarations

**Source**  
Section 80 states that executable Schemas should declare seven named security properties.

**Requirement**  
A Schema containing executable code or automation SHOULD declare the execution environment, permissions, network access, filesystem access, side effects, signature requirements and sandbox expectations.

**Classification**  
Executable Schema; security declaration; recommendation.

---

## REM-09-293 — No execution based only on Schema validity

**Source**  
Section 80: “A provider must not execute unknown records merely because they are schema-valid.”

**Requirement**  
A Provider MUST NOT execute an unknown Record merely because it is Schema-valid.

**Classification**  
Executable Record; Schema-validity boundary; Provider prohibition.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 76–80; Section 81 and later permission-Schema requirements are excluded.
- Fallback messages and Application listings remain non-normative examples.
- Encryption retains its source-qualified legitimate purposes.

## Numbering verification

- Previous endpoint: `REM-09-276`.
- Current range: `REM-09-277` through `REM-09-293`.
- Seventeen identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All safe fallback, binary-format and executable-Schema disclosures remain represented.
- “Solely,” “where required” and “merely because” remain explicit qualifications.

## Normative-language verification

- Safe fallbacks, discovery, encryption and specialised formats remain permissions.
- Read fallbacks cannot display corrupted or misleading content.
- Proprietary encryption cannot be used solely for client lock-in.
- Users retain portable decryption or transfer.
- Unsupported Blobs remain preserved.
- Unknown Schema-valid Records are not executed automatically.

## Non-normative verification

- No fallback wording, Application directory, encryption method, binary format or executable environment is standardised.

## Editorial verification

- Schema validity does not establish executable safety.
- Schema Publishers cannot control compatible Application support exclusively.
- Binary-format preservation remains independent of Provider interpretation.
