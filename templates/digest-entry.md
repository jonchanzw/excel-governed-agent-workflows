# Digest Entry Template

Append to the named `Digest` table on `State` after **every** batch. One row per entry, fixed base fields, bounded size. See `RUN-1` and `RUN-8`.

```text
STATUS: Batch {N} of {total} | {pct}% complete ({done} of {items}) | {breaks} flagged | decisions: {none | n}
RunID | CheckpointID | CheckpointType=BATCH | Phase | BatchNo
CompletedCount | FailedCount | PendingCount | ExceptionCount
Exceptions: {ItemID:ErrorCode list sized to headroom; if truncated "+N more, see Tracker Status=Failed"}
DecisionRequired: {none | description} | DecisionCode
ObservedDuration | ObservedFailureMode | RecommendedNextBatchSize
NextSectionID | NextBatchNo | CreatedAt
```

**At any halt, append one bounded ResumeNote (maximum three rendered lines):**

```text
IN FLIGHT: {what was in flight} | PAUSED: {why} | NEXT: {first action on resume}
```

ResumeNote is auxiliary only. Resume from `RunControl` + `Tracker` + `Digest` must succeed with the note absent (`RUN-6`); it never becomes load-bearing state.

## Filled example

```text
STATUS: Batch 7 of 12 | 58% complete (96 of 165) | 1 flagged | decisions: none
RUN-2026-0412-01 | CKPT-014 | BATCH | 2 | 7
18 | 1 | 42 | 1
Exceptions: {ITM-1187:SCHEMA_VIOLATION}
DecisionRequired: none | DEC-000
4m10s | none | 16
PLAY-4 | 8 | 2026-10-16T09:41Z
```

## Rules

- The base format never changes; list lengths follow adaptive sizing (`RUN-5 P8`).
- STATUS percentage is formula-computed from Tracker statuses in M365, never agent-estimated; the neutral setup computes it manually.
- Truncation always records what was cut — never silently drop items.
- `RecommendedNextBatchSize` calibrates future sizing from observed behaviour.
- Address `Digest` and `Tracker` by workbook-level table name, not worksheet position.
