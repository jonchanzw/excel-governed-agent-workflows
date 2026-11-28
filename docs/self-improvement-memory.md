# Self-Improvement Memory (SIM) — optional module

**Default: OFF.** This module adds a structured record of *why* the playbook changed during a run — problem, rationale, prediction, outcome — so the reasoning behind harness edits survives the chat that made them. Inspired by *Self-Improvement Memory Enables Continual Recursive Self-Improvement* (Yu et al., arXiv:2611.18856), adapted for a single-agent, single-context-window environment.

Nothing in this module changes the default setup or run behaviour. Enable it per workbook; leave it off and the framework runs exactly as documented in the guide.

## Enable / disable

- **At setup:** say "enable SIM" when running the setup prompt. The agent sets `RunControl!SimEnabled = TRUE` and creates the `Lessons` tab (RUN-1).
- **Mid-run:** say "enable SIM". The agent sets `SimEnabled = TRUE` and lazy-creates `Lessons` at that point.
- **Disable:** set `SimEnabled = FALSE`. The log is preserved; appending stops.

## The `Lessons` tab

One row per entry, fixed columns — no free-text essays:

```
EntryID | CreatedAt | RunID | SectionID | Problem | Rationale | Prediction | Outcome | Context
```

- **SectionID:** the PLAY/RUN section the entry concerns.
- **Problem:** the failure or gap that prompted the edit (one sentence).
- **Rationale:** why this edit, including alternatives considered and rejected.
- **Prediction:** what the edit was expected to change.
- **Outcome:** what actually happened, once observed — including regressions and misses. Failed attempts stay in the log; they are part of the record.
- **Context:** conditions the edit was validated under (phase, batch range, data shape).

## Operating rules

1. **Append triggers.** Append an entry whenever the agent edits Layer 3 mid-run (RUN-5 P4: hardening additions, repairs, removals). Routine batch execution never logs.
2. **Write-only during runs.** The agent appends but never re-reads the full log mid-run — a growing full-read log is a context-budget leak. Reads happen only at phase transitions (RUN-5 P3, where a fresh session already resets context) or when the user explicitly asks.
3. **Bounded size.** After 20 entries, older entries move to `Cold` (RUN-5 P5). The live log stays small; history is preserved for later review.
4. **Every entry carries `EvidenceRef`-compatible pointers** (SectionID + batch/batch range) so entries join up with the output audit trail (Layer 3 authoring rules).
5. **The log never overrides the goal contract.** Entries record reasoning about playbook edits; `DoneDefinition` remains agent-read-only (RUN-3).

## What this module is not

- Not a second memory channel for task state — Tracker/Digest/RunControl remain the only run state (PROTO-1).
- Not a guarantee of improvement. The source study shows benefit in optimizer loops with a dedicated optimizer; a single task-solving agent gets the *record-keeping discipline*, and the value is realised later — when a human or a future harness optimizer distils the log into playbook or guide revisions.
