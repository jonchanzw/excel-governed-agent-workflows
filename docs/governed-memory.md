# Governed Memory — optional module

**Default: OFF.** This module provides one structured reasoning store for playbook lessons, authorised decisions and non-obvious fixes. It preserves why rules changed and why domain judgements were made so the reasoning survives the chat that produced it. Tracker, Digest and RunControl remain the only run state (PROTO-1); Memory records rationale, not task status.

Nothing in this module changes default setup or run behaviour. Enable it per workbook; leave it off and the framework runs exactly as documented in the guide.

## Use with a new workbook

The complete module is embedded in both setup files. Say **"enable memory"** when running the setup prompt, or answer **Yes** to the setup's optional-memory question. On confirmation, the agent appends this module to the Runtime block on `Governance`, sets `RunControl!MemoryEnabled = TRUE`, and creates the `Memory` table on the conditional `Memory` worksheet. Once staged, the workbook is the durable source.

## Apply to an existing governed workbook

1. Open the existing workbook in its agent environment.
2. Attach this MD file.
3. Send: **"Apply the attached governed-memory module to this workbook and enable memory."**

The agent must:

- Append this module verbatim to the Runtime block on `Governance` if absent; never duplicate it.
- Create the `Memory` worksheet if needed and create the `Memory` table there if missing, using the schema below; never overwrite an existing store.
- Add or rename the RunControl toggle to `MemoryEnabled` while preserving the other RunControl fields and values.
- For a v1.4 SIM workbook with a standalone `Lessons` worksheet, migrate every row non-destructively: `EntryID → MemoryID`, `SectionID → SubjectRef`, `Problem → Content`, set `Type = LESSON`, and preserve `CreatedAt`, `RunID`, `Rationale`, `Prediction`, `Outcome` and `Context`. Legacy rows may have blank `PlaybookVersion` and `EvidenceRef`. Preserve every original EntryID value as its MemoryID, verify row counts and sampled values, and never retire the old worksheet before verification.
- Set `RunControl!MemoryEnabled = TRUE` on the current run row.
- Leave the goal contract, tracker history, playbook and existing outputs unchanged.
- Report the RunID, tables and worksheets added or migrated, and the resulting MemoryEnabled value.

Future sessions read the staged Governance rules; this attachment is not needed again unless the module itself is being updated.

## Enable / disable

- **At setup:** say **"enable memory"** or answer **Yes** when asked. The agent stages this module, sets `RunControl!MemoryEnabled = TRUE`, and creates the Memory table.
- **Mid-run:** apply the existing-workbook procedure above.
- **Disable:** set `MemoryEnabled = FALSE`. The table, archive and staged module are preserved; appending and recall stop.

## The `Memory` table

One row per reasoning entry, fixed columns — no free-text essays:

```text
MemoryID | CreatedAt | RunID | PlaybookVersion | Type | SubjectRef | Content | Rationale | EvidenceRef | Prediction | Outcome | Context
```

- **MemoryID:** workbook-unique stable identifier.
- **CreatedAt / RunID / PlaybookVersion:** when and under which run and playbook version the entry was created. New entries carry the current PlaybookVersion; migrated legacy Lessons may leave it blank.
- **Type:** fixed enumeration — `LESSON | THRESHOLD | FIX | INTERPRETATION`.
- **SubjectRef:** for `LESSON`, the PLAY/RUN SectionID concerned; for decision types, the applicable ItemID or documented decision scope.
- **Content:** for `LESSON`, the failure or gap that prompted the edit; for decision types, the compact decision, threshold or fix.
- **Rationale:** why the edit or decision applies, including alternatives where relevant and the goal-contract clause or named DoneDefinition risk served (PROTO-9).
- **EvidenceRef:** required for `THRESHOLD`, `FIX` and `INTERPRETATION`; source and authority pointers sufficient to verify the entry and join it to output audit records. Lessons retain EvidenceRef-compatible SectionID and batch/range pointers in Context; migrated legacy rows may leave EvidenceRef blank.
- **Prediction / Outcome / Context:** used by `LESSON` to record the expected effect, observed effect including regressions and misses, and validation conditions. Failed attempts remain in the log. These fields are normally blank for decision types.

## Operating rules

1. **Append triggers.** Append a `LESSON` whenever the agent edits Layer 3 mid-run under RUN-5 P4 (hardening additions, repairs or removals). Append decision types only for authorised decision-class judgements and non-obvious fixes. Routine execution, bounded Agent choice and predefined procedure/fallback selections never create decision records.
2. **Authority gate.** Record a fix only after its authority path completes — predefined in current PLAY or human-approved through RUN-7 resolution. A novel method that has not cleared RUN-7 is never recorded.
3. **Checkpoint appends.** Append at batch checkpoints only. At most three decision-type records per batch; `LESSON` records remain limited to actual Layer 3 edits.
4. **Bounded reads.** `LESSON` entries are write-only during runs except at phase transitions or on explicit user request. The ContextPack recall slice includes only `THRESHOLD`, `FIX` and `INTERPRETATION`, never `LESSON`; it never materialises the full table. No full-store mid-run browsing.
5. **Bounded size without starvation.** Keep 20 live `LESSON` records and 20 live decision-type records in total. Roll the oldest records of the category exceeding its cap to the `ColdMemory` table on `Cold`, retaining the full unified schema. One category cannot consume the other's allowance.
6. **Evidence and relevance.** Every entry must trace to a goal-contract clause or named DoneDefinition risk. Decision records carry explicit EvidenceRef pointers; Lessons carry SectionID and validation-context pointers.
7. **Authority precedence.** Memory never overrides the goal contract or current playbook. DoneDefinition remains agent-read-only; recalled entries that conflict with current PLAY lose to PLAY and trigger RUN-7 escalation.

## What this module is not

- Not a second run-state channel — Tracker/Digest/RunControl remain the only run state.
- Not a guarantee of improvement. The SIM source study shows benefit in optimizer loops with a dedicated optimizer; a single task-solving agent gets the record-keeping discipline, with value realised when a human or future harness distils the log into revisions.
- Not semantic retrieval — recall uses exact keywords and CreatedAt sorting only, with no BM25, embeddings or semantic ranking.

## Attribution

The `LESSON` record type is an independent adaptation of *Self-Improvement Memory Enables Continual Recursive Self-Improvement* by Xin Yu, Fei Xia, Jiaqi Pan, Youbao Tang, Chengzhi Liu, Adams Yu, Sicong Jiang, Yanfei Chen, Lingzhou Xue and Ting Yu (2026), arXiv:2611.18856.

Paper: https://arxiv.org/abs/2611.18856  
Project: https://lucasxinyu.github.io/sim/

It adapts the SIM record-keeping concept within this unified single-agent Excel memory module. It is not the authors' implementation, is not affiliated with or endorsed by the authors, and does not reproduce their optimizer loop or evaluation results.
