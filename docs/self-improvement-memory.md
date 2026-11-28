# Self-Improvement Memory (SIM) — optional module

**Default: OFF.** This module adds a structured record of *why* the playbook changed during a run — problem, rationale, prediction, outcome — so the reasoning behind harness edits survives the chat that made them. Inspired by *Self-Improvement Memory Enables Continual Recursive Self-Improvement* (Yu et al., arXiv:2611.18856), adapted for a single-agent, single-context-window environment.

Nothing in this module changes the default setup or run behaviour. Enable it per workbook; leave it off and the framework runs exactly as documented in the guide.

## Use with a new workbook

The complete module is embedded in both setup files. Say **"enable SIM"** when running the setup prompt. On confirmation, the agent appends this module to the `Runtime` tab, sets `RunControl!SimEnabled = TRUE`, and creates the `Lessons` tab. Once staged, the workbook is the durable source — the setup attachment is no longer required for SIM operation.

## Apply to an existing governed workbook

1. Open the existing workbook in its agent environment.
2. Attach this MD file.
3. Send: **"Apply the attached SIM module to this workbook and enable SIM."**

The agent must:

- Append this module verbatim to the `Runtime` tab if it is not already present; never duplicate it.
- Create `Lessons` if missing, using the schema below; never overwrite an existing log.
- Set `RunControl!SimEnabled = TRUE` on the current run row.
- Leave the goal contract, tracker history, playbook and existing outputs unchanged.
- Report the `RunID`, whether `Runtime` and `Lessons` were added or already present, and the resulting `SimEnabled` value.

Future sessions read the staged `Runtime` rules; this attachment is not needed again unless the module itself is being updated.

## Enable / disable

- **At setup:** say **"enable SIM"**. The agent stages this module, sets `RunControl!SimEnabled = TRUE`, and creates `Lessons`.
- **Mid-run:** apply the existing-workbook procedure above. The agent stages the module if needed, sets `SimEnabled = TRUE`, and lazy-creates `Lessons` at that point.
- **Disable:** set `SimEnabled = FALSE`. The log and staged module are preserved; appending stops.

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

## Attribution

This module is an independent adaptation of *Self-Improvement Memory Enables Continual Recursive Self-Improvement* by Xin Yu, Fei Xia, Jiaqi Pan, Youbao Tang, Chengzhi Liu, Adams Yu, Sicong Jiang, Yanfei Chen, Lingzhou Xue and Ting Yu (2026), arXiv:2611.18856.

Paper: https://arxiv.org/abs/2611.18856
Project: https://lucasxinyu.github.io/sim/

It adapts the SIM record-keeping concept for a single-agent Excel workflow. It is not the authors' implementation, is not affiliated with or endorsed by the authors, and does not reproduce their optimizer loop or evaluation results.
