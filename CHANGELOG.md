# Changelog

All notable changes to this framework are documented here. Rule IDs (`PROTO-n` / `RUN-n` / `PLAY-x`) are stable once published; structural changes are called out explicitly.

## [merged-1.4] — 2026-11-28

Structural changes: RUN-7 escalation semantics (trigger classes), PROTO-4 per-item decision rule, new PROTO-8, new RUN-5 P12, RunControl schema gains `SimEnabled`, new conditional tab `Lessons`.

- **Goal-traceability spine (new PROTO-8):** every agent action must trace to a `DoneDefinition` clause; unclear traces escalate instead of improvising. Root rule behind the validation and source-access changes below.
- **Validation relevance (RUN-5 P4):** every validation layer must trace to a named goal-contract risk and state what it protects; generic diagnostics are a RUN-11 anti-pattern ("validation theatre").
- **Non-cell-resident sources (new RUN-5 P12):** Power BI-connected pivots, PowerPivot/Data Model, and connection-only queries are not agent-readable; sanctioned access ladder — field-level extraction into Staging (original layout restored) → values-only copy → escalated re-provision with a precise gap list. Blank reads are never treated as empty data.
- **One automation engine, three reporting frequencies (PROTO-3, PROTO-4, RUN-7):** Profiles B and C gain unattended verification passes (P7) and retries; escalation triggers split into decision-class (halt for a human under all profiles) and execution-class (per-item stop-and-continue under B/C). Systemic-pattern reclassification: >20% of a batch escalated or the same ErrorCode three times in a run forces a full halt.
- **Consolidated end-of-run exception register (RUN-8, RUN-6):** execution-class escalations accumulate into a single register in the final Handoff, each with a rollback path anchored in the state manifest; human acceptance clears or rolls back each open escalation.
- **Dynamic playbook hardening (RUN-5 P4):** the agent may add goal-traced validation layers mid-run (logged, reversible via state manifest); automation unlocks at batch boundaries only. Layer repair ladder under Profile C: repair in place protecting the same named risk → re-prove at the batch boundary → one cycle only; repair may never weaken a check.
- **Automation precondition (PROTO-3):** unattended profiles require at least one goal-traced validation layer, otherwise the agent runs Guided and says why.
- **Deterministic machinery at setup (RUN-5 P1):** ContextPack is built as live formulas (FILTER + rule lookup) with a two-attempt escape hatch to manual assembly.
- **Single-plan setup flow:** one consolidated plan review (objective, DoneDefinition, data mapping, tab set, draft playbook) replaces the previous multi-gate flow; objective phrasing is intent/outcome-driven.
- **Existing-workbook adoption (RUN-1):** setup handles blank or existing workbooks; user tabs are inventoried, never renamed or restructured, and user data maps as the first staged source.
- **Two setup files:** `governed-excel-agent-setup.md` (M365, full machinery) and new `governed-excel-agent-setup-neutral.md` (platform-neutral rules, manual fallbacks, explicit untested-environment claim).
- **Optional self-improvement memory:** new `docs/self-improvement-memory.md` — opt-in per workbook (`SimEnabled` in RunControl), `Lessons` tab with fixed-schema entries (Problem/Rationale/Prediction/Outcome/Context), write-only during runs, 20-entry rollover to Cold. Default OFF.
- **Output audit trail:** every output schema now requires an `EvidenceRef` column (Layer 3); phase taxonomy `Extract → Analyse → Draft → Review` binds validation per phase type.
- **RUN-12** documents the proven multi-agent escalation target (orchestrator + Extract/Analyse/Draft/Review workers + shared control service) as an escalation path, not a starting point.
- **Worked examples** (`examples/`) remain v1.3-era records: the run they document predates these changes.

## [merged-1.3] — 2026-10-19

- **Objective-driven setup:** the agent asks for the user's objective (plus data situation), then presents one combined proposal — restated objective, a drafted `DoneDefinition` goal contract (new `RunControl` field, RUN-3), and a tailored tab set — for a single confirmation before building.
- **RUN-1 core vs. conditional tabs:** `Tracker`, `ContextPack`, `Output`, `Digest`, `RunControl`, and rule tabs are always built; `Staging`, `Handoff`, `Cold` only when needed, with lazy creation when a run crosses a trigger.
- **Agent-drafted starting playbook:** setup now drafts PLAY-0 plus the first phase (minimal by instruction) for user approval — the heaviest manual step becomes a review.
- **Guided autonomy-profile choice** at setup end (plain-language A/B/C per PROTO-3), recorded in RunControl.
- **Progress visibility:** Digest entries open with a plain-language STATUS line including formula-computed % complete (RUN-8); the final Handoff doubles as the run's final report (goal met, exceptions, decisions — three lines, no new format).
- **Setup file navigation:** prompt and embedded guide now collapsed under expandable sections; the visible file is ~40 lines. Guide's legacy loading instructions slimmed; CONTRIBUTING now notes the two-location setup description and no-drift rule.
- Added `governed-excel-agent-setup.md` at repo root: single-file setup — setup prompt + full guide embedded; README rewritten to lead with the one-file setup flow.
- Added `examples/`: filled-in PLAY-0 run-start checklist and a complete worked reconciliation run (tracker rows, digest entries, mid-run systemic failure, handoff).
- README: prerequisites box, privacy note, limitations section, common-issues FAQ, MIT/version badges, screenshot placeholders for post-first-run captures.
- Fixed worked-example consistency bug: RunControl `CurrentPhase` now 2, matching tracker and checkpoint records.
- Removed `skill/SKILL.md` (superseded earlier edition). `governed-excel-agent-setup.md` is the single drop-in file; rules of record live in `docs/governed-workflows-guide.md`.

## [merged-1.2] — 2026-10-16

- Initial public scaffold of the merged protocol + runtime + playbook guide (single-file edition).
- Added autonomy profiles A/B/C with escalation brakes invariant across profiles (`PROTO-3`).
- Added `RunControl` one-row run record and `RunID`/`PlaybookVersion` tagging in context packs (`RUN-3`, `RUN-8`).
- Added workbook protection rules (`RUN-5 P11`), external-data authorisation path (`RUN-5 P10`), and single-session concurrency rule (`RUN-6`).
- Added adaptive sizing for all list lengths, with mandatory truncation records (`RUN-5 P8`).
- Base skill `excel-single-agent-context` included under `skill/`.
