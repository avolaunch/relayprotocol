# REM-12 Part 23 — Provider Compliance Requirement Extraction Matrix (Sections 111–115)

## Document status

**Canonical editorial extraction**

This document accounts for Sections 111–115 of `design-notes/12-provider-compliance-model.md`.

The authoritative design source remains the sole normative source. This part follows the REM-12 sequence endpoint at `REM-12-229`.

---

## Extraction scope

Sections 111–115 are unresolved design questions concerning recovery independence, export timing, migration pricing, Event retention and Commit/Tombstone history retention.

No normative requirement identifiers are allocated in this part.

---

## Open-question register

### Section 111 — Mandatory recovery independence

**Unresolved question:** Whether every Full Relay Provider should be required to support a Provider-independent recovery authority from account creation.

**Editorial treatment:** No mandatory recovery-authority rule selected.

### Section 112 — Export timing

**Unresolved question:** Whether Relay v0.1 should specify maximum generation times for ordinary and very large exports.

**Editorial treatment:** No export deadline, size threshold or timing profile selected.

### Section 113 — Migration pricing

**Unresolved question:** Which rules should distinguish reasonable transfer costs from anti-competitive migration penalties.

**Editorial treatment:** No pricing formula, threshold or permitted-charge test selected.

### Section 114 — Event retention

**Unresolved question:** Which minimum retention periods should apply to public, Application, security and migration Events.

**Editorial treatment:** No Event-retention period or category-specific duration selected.

### Section 115 — History retention

**Unresolved question:** Which minimum Commit and Tombstone history a Provider must retain to claim full Repository compliance.

**Editorial treatment:** No history duration, completeness threshold or compliance profile selected.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 111–115; Section 116 and later open questions are excluded.
- All five open questions are explicitly registered.
- No question has been converted into a normative requirement.
- Existing qualifications concerning Provider role, Relay v0.1 and full Repository compliance remain intact.

## Numbering verification

- Previous endpoint: `REM-12-229`.
- Current part allocates no requirement identifiers.
- Next available identifier remains `REM-12-230`.

## Traceability verification

- Each source section has an explicit unresolved question and editorial treatment.
- Recovery, export, pricing, Event-retention and history-retention issues remain traceable to their source sections.

## Normative-language verification

- No mandatory recovery, timing, pricing or retention rule is introduced.
- Existing requirements remain unaffected pending resolution of these questions.

## Open-question verification

- Provider-independent recovery from account creation remains undecided.
- Export-generation limits remain undecided.
- The reasonable-cost versus anti-competitive-penalty boundary remains undecided.
- Event, Commit and Tombstone retention minima remain undecided.

## Editorial verification

- Full Relay Provider, Provider, Relay v0.1, Event, Application, Commit, Tombstone and Repository terminology follows established capitalisation.
- No founder decision, numerical threshold or profile definition has been inferred.
