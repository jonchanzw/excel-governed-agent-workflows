# Handoff Record Template

Append to the conditional named `Handoff` table on `State` at **phase end**. The next phase starts as a new session whose only context is the latest Handoff plus a fresh ContextPack. See `RUN-1`, `RUN-5 P3` and `RUN-8`.

```text
RunID | CheckpointID | CheckpointType=HANDOFF | FromPhase | ToPhase | CreatedAt
CompletedCount | BatchRange {a–b}
PendingCount + ItemIDs sized to headroom; if truncated "+N more, see Tracker Status=Ready, BatchNo>{b}"
Anomalies: {anything the next phase must know, including Layer 3 additions/repairs under Profile C; if none, "none"}
DecisionRequired: {none | description + required input}
```

**Final Handoff = final report — append (`RUN-8`):**

```text
GoalMet: {yes/no against DoneDefinition} | ExceptionTotal | DecisionsMade
ExceptionRegister (one line per open escalated item):
ItemID | Trigger | Gap | CurrentState | RollbackPath (per RUN-6 state manifest)
AcceptanceRequested: clear or roll back each open escalation, then accept
```

**Decision register — memory-enabled final Handoffs only:**

```text
DecisionID | ItemID(s) | Decided | Clause | AlternativesRejected | MemoryID (if any)
```

Include one line per decision-class judgement resolved during the run, including human escalation resolutions. Exclude predefined procedure/fallback selections and bounded Agent choice; their EvidenceRef method/rule ID is the complete record. Size under `RUN-5 P8` and record any truncation.

The final Handoff is a projection/report over workbook state, not a second authoritative state store. On request, `StateExport` emits values-only Markdown tables (CSV on request) containing the state manifest (`RunControl` + `Tracker` + `Digest`), this final Handoff and the unified `Memory` table when memory is enabled. Existing stable IDs provide the logical links; no typed schema or format-stability guarantee is implied (`RUN-6`).

## Filled example

```text
RUN-2026-0412-01 | CKPT-022 | HANDOFF | 2 | 3 | 2026-10-16T11:05Z
96 | 1–7
14 + ITM-1201, ITM-1202, ITM-1205 (+11 more, see Tracker Status=Ready, BatchNo>7)
Anomalies: source file rates_q3.csv staged partially — 3 rows missing region code; carried as-is
DecisionRequired: confirm materiality threshold for phase 3 (needs user input: 5% or 10%)
```

## Rules

- A stale `RunControl.LastCheckpointAt` with no Handoff signals an interrupted run, not a completed phase.
- `Anomalies` is never blank — write `none` explicitly.
- Address `Handoff`, `Tracker` and `RunControl` by workbook-level table name, never by worksheet position.
