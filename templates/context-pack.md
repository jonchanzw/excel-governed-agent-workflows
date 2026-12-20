# Context Pack Template

Materialised on the `ContextPack` worksheet per batch. It is the bounded batch input: the agent never reads full `State`, `Memory`, `Governance`, `Playbook` or workbook ranges. Procedures and formulas address workbook-level named tables/ranges, not worksheet positions. See `RUN-1`, `RUN-5 P1` and `RUN-8`.

## Assembly (per batch)

```text
1. Rule/playbook section {ID} text, verbatim
2. Tracker rows: Status=Ready AND BatchNo={N}
3. Output schema for this step (column names + allowed values; EvidenceRef required)
4. Latest Digest entry
5. RunID + PlaybookVersion (so a stale session's output can be recognised and rejected)
6. Optional recall slice (memory-enabled runs only)
```

## Layout sketch

| Block | Named source | Notes |
|---|---|---|
| Section text | Protocol/Runtime blocks on `Governance`, or `Playbook`, by rule ID | Quoted verbatim — one section only |
| Batch rows | `Tracker` on `State`: `Status=Ready AND BatchNo=N` | Typed columns only; no prose |
| Output schema | Current PLAY section | Strict columns, allowed values, required fields |
| Latest digest | `Digest` on `State`, last row | Bounded entry only |
| Run identity | `RunControl` on `State` | `RunID`, `PlaybookVersion` |
| Recall slice | `Memory` on `Memory` and `ColdMemory` on `Cold` | Optional; decision types only; never materialises `LESSON` records |

## Optional recall slice

- Include up to K records where `Type = THRESHOLD | FIX | INTERPRETATION`, matching exact keywords from the current PLAY section or batch `KeyFields`; sort `CreatedAt` descending and size K under `RUN-5 P8`.
- Exclude `LESSON` records and entries whose `PlaybookVersion` is superseded. Recalled entries never override current PLAY authority; on a method-authority mismatch, PLAY wins and the mismatch escalates under `RUN-7`.
- No BM25, embeddings, semantic ranking or full-store materialisation.

## Rules

- All rule content reaches the agent through ContextPack, using structured table/range references.
- In M365, build the pack as live formulas (FILTER/rule lookup; SEARCH/FILTER + SORTBY for recall). After two failed construction attempts, leave a manual-filter note and assemble manually per batch (`RUN-5 P1` escape hatch). The neutral setup uses manual assembly from the outset.
- Batch size is computed at run time from live headroom (`RUN-5 P8`), not hard-coded here.
