# Governed Excel Agent — One-Step Setup (platform-neutral)

> **This is the untested-environment variant.** On Microsoft 365 Copilot agent mode, use `governed-excel-agent-setup.md` instead — it adds the tested automation machinery (formula-driven context packs, formula-computed STATUS).
> **Honesty note:** non-M365 environments (e.g. Google Sheets + Gemini) have NOT been tested. The rules are platform-agnostic; the setup below uses manual fallbacks throughout. Expect to adapt.

**One file, one prompt, your objective.** Attach this file to your spreadsheet platform's agent, state the outcome you need, and review one consolidated plan before anything is built.

## How to use

1. Create a **blank workbook** — or open an **existing workbook** — in your platform's cloud storage, with its agent/AI assistant open.
2. **Attach this file** to your prompt.
3. Send: **"Run the setup in the attached file. My objective: [the outcome you need, one sentence]. My data: [where it lives, or 'no external data']."**

Optional: **"existing workbook"** and **"enable memory"**. Governed memory is one unified module, default OFF.

You review one consolidated plan, choose a supervision profile, and the workbook is ready to run. Unless you specify memory upfront, the agent asks **"Enable governed memory? Yes or No (default No)."**

## Troubleshooting

| Symptom | Fix |
|---|---|
| Agent treats the file as reference, not instructions | Expand Setup prompt, paste it as your message text, keep the file attached |
| Agent builds before proposing | Reply: "Stop — present the plan first (step 2)" |
| Consolidated tables collide | Keep independent column regions; never insert whole worksheet rows/columns (RUN-5 P11) |
| ContextPack or recall formulas fail | Apply the RUN-5 P1 escape hatch; this is expected behaviour, not an error |
| Existing v1.4 migration loses a reference | Stop; restore from the pre-migration checkpoint and re-run with table-name validation |

<details>
<summary><strong>SETUP PROMPT — agent instructions (expand only for the fallback paste)</strong></summary>

```
You are setting up a governed agentic-workflow workbook on a platform other than
Microsoft 365. The attached file has three parts: this prompt, GOVERNANCE GUIDE
and OPTIONAL GOVERNED-MEMORY MODULE. Use MANUAL FALLBACKS throughout. Execute
these steps in order. If anything is ambiguous, stop and ask me. Memory remains
OFF unless explicitly enabled.

1. CLARIFY ONLY IF MISSING. You need the outcome (restate task lists as outcomes
   and confirm), blank or existing workbook, and data situation. If I have not
   already specified memory, ask this ONE question:
   "Enable governed memory? Yes or No (default No).
    Memory stores playbook lessons and authorised decisions/fixes in one table,
    with bounded recall of decision types only."
   Record MemoryEnabled from my answer. Do not ask again later, enable it by
   default, or add another approval gate.

2. PROPOSE ONE PLAN - do not build yet. Present one consolidated proposal:
   - Objective restated as an outcome and measurable DoneDefinition (RUN-3).
   - Sources mapped to authorised paths (RUN-5 P10/P12); gaps are questions.
   - Worksheet/table layout: CORE Governance, Playbook, State, ContextPack, Output;
     CONDITIONAL Staging, Memory and Cold only when needed. State hosts RunControl,
     Tracker, Digest and conditional Handoff tables. Memory hosts one unified
     Memory table when enabled. Cold hosts ColdItems and conditional ColdMemory.
   - Existing workbook: inventory user tabs and preserve them. For an existing
     v1.4 framework, describe non-destructive migration to named consolidated
     tables and formula verification before any old framework tab is retired.
     Legacy SIM Lessons map into the unified Memory schema without losing IDs/values.
   - DRAFT STARTING PLAYBOOK: PLAY-0 plus the first phase only; phases follow
     Extract -> Analyse -> Draft -> Review; every output schema has EvidenceRef;
     at least one validation layer traces to a named DoneDefinition risk.
   - For relevant PLAY sections include a short Method authority block: Required
     controls with goal/risk trace and, where useful, bounded Agent choice.
     Unlabelled instructions receive no expanded authority. Add no Default-method
     fallback without documented recurring operational failure and validation evidence.
   I confirm or edit the whole plan in one review.

3. BUILD on my confirmation:
   a. Create confirmed worksheets and workbook-unique named tables. Preserve user
      tabs. Side-by-side appendable tables use separate column regions. Existing
      framework migration preserves all IDs/state, updates structured references,
      verifies row counts and never retires an old tab without verification.
   b. Populate rule content (do NOT copy this prompt):
      Governance Protocol block <- LAYER 1 (PROTO-1 through PROTO-9), verbatim.
      Governance Runtime block  <- LAYER 2 (RUN-1 through RUN-12), verbatim.
      If memory, append OPTIONAL GOVERNED-MEMORY MODULE verbatim to Runtime.
      Playbook <- LAYER 3 + approved playbook draft, verbatim.
   c. Working tables/ranges:
      State.Tracker: ItemID | Status | BatchNo | Phase | KeyFields | NextAction | ErrorCode | Attempts
      State.RunControl: RunID | PlaybookVersion | WorkbookVersion | Objective | DoneDefinition |
                 ApprovalProfile | MemoryEnabled | StartedAt | LastCheckpointAt |
                 RunStatus | CurrentPhase | CurrentBatch | TriggeredBy | OutputLocation
      State.Digest and conditional State.Handoff: fixed RUN-8 formats.
      Memory.Memory if enabled: MemoryID | CreatedAt | RunID | PlaybookVersion | Type |
                 SubjectRef | Content | Rationale | EvidenceRef | Prediction | Outcome | Context
                 Type = LESSON | THRESHOLD | FIX | INTERPRETATION
      Cold: ColdItems and conditional ColdMemory retaining the full Memory schema.
      Output: schema per PLAY step; EvidenceRef required.
      - ContextPack: manual assembly per batch (RUN-5 P1 escape-hatch mode),
                 including the optional exact-keyword/date-sorted recall slice
                 when memory is enabled. Filter Type to THRESHOLD, FIX and
                 INTERPRETATION; never materialise LESSON records or full stores.
   d. Apply Tracker Status validation if supported: Ready, In Progress, Validated,
      Done, Cold, Failed, Escalated; otherwise use a note cell.
   e. Fill RunControl row 2: RunID = RUN-YYYYMMDD-01, WorkbookVersion = 1.5,
      confirmed Objective/DoneDefinition, MemoryEnabled TRUE/FALSE,
      StartedAt = now, RunStatus = Setup, ApprovalProfile blank.

4. ASK ME to choose an autonomy profile (PROTO-3), in plain language:
   "How do you want to supervise runs? All three profiles share the same
    self-checking and retry machinery - they differ only in how often I report:
    On this platform, context packs, recall and progress counts are assembled manually:
    A - Guided: I propose each batch and wait for your OK
    B - Rolling: I work autonomously, post each digest and park problem items (default)
    C - Hands-off: I run to phase end, repair validation and report once at the end
    Decision-type problems stop for you under all three."
   Record my answer in RunControl.ApprovalProfile.

5. Report worksheets and tables created/migrated, DoneDefinition, playbook and
   validation layers, memory status, profile, anything incomplete and RunID.
   Remind me conditional tables can be added lazily and the run starts when I say
   "start the run". Then stop.
```

</details>

---

<details>
<summary><strong>GOVERNANCE GUIDE — source text staged into the workbook</strong></summary>

# GUIDE — SOURCE TEXT

# Governed Long-Running Workflows in Excel Agent Mode
### Combined protocol + runtime + playbook guide (single-file edition)

**Generated from:** a generic governed-workflow protocol + the excel-single-agent-context skill — combined for direct consumption by Microsoft 365 Copilot agent mode in Excel ("Edit with Copilot").

**Loading this document:** the usual path is `governed-excel-agent-setup.md` (M365 setup prompt + this guide + optional governed-memory module — one attachment). A platform-neutral variant, `governed-excel-agent-setup-neutral.md`, ships the same rules with manual fallbacks for non-M365 environments (untested). Manual alternative: stage Protocol and Runtime as separate blocks on `Governance` and task-specific PLAY sections on `Playbook` (never one worksheet per section). Either way, the workbook is the durable store — chat attachments expire. Batches never read this document wholesale; `ContextPack` quotes exactly the sections a batch needs (see RUN-1).

**ID scheme:** `PROTO-n` = orchestration rules · `RUN-n` = workbook runtime rules · `PLAY-x` = task-specific playbook sections (added per model). Rule IDs are stable — playbooks and prompts reference rules by ID, never by paraphrase.

**Flagged architectural consideration (not a plan):** the three-layer separation, machine-readable checkpoint formats, and stable rule IDs are load-bearing beyond their current purpose — if this framework is ever re-platformed (e.g. rules moved out of workbook tabs into code), these are the seams a future build would cut along. Do not erode them when editing; treat any change to them as a structural decision, not a tidy-up.

---

# LAYER 1 — PROTOCOL (Protocol block on `Governance`)

## PROTO-1. Core paradigm

**State-as-memory, conversation-as-disposable-execution-slot.** The workbook holds all state; each agent session holds only the current batch. Restarting from workbook state always beats hoping a long conversation remembers.

## PROTO-2. The batch loop

The agent turns the crank itself — no external scheduler required:

```
LOOP until phase complete or stopped:
  1. READ    ContextPack (bounded slice for this batch) + latest Digest entry
  2. EXECUTE the batch per the quoted PLAY section
  3. WRITE   all Output rows FIRST, then flip Tracker statuses
  4. CHECKPOINT: append a Digest entry
  5. DECIDE  per PROTO-4: continue / stop at gate / escalate
```

Interruption at any point is a checkpoint, not a failure — the resume protocol (RUN-6) recovers from workbook state alone.

## PROTO-3. Autonomy profiles (user's choice at run start)

At the start of every governed run, ask the user to pick one. **One automation engine, three reporting frequencies:** self-verification (RUN-5 P7), mechanical self-correction retries (RUN-7), and per-item escalation handling (RUN-7) are shared machinery, identical under every profile — only reporting cadence and gate frequency differ.

| Profile | Behaviour | Best for |
|---|---|---|
| **A — Guided** | Propose each batch and wait for approval before executing; every escalation halts for the human | First runs of a new playbook; high-stakes data; calibrating trust |
| **B — Rolling** (default) | Loop batches autonomously with self-verification and retries; post each Digest entry as a running report; execution failures escalate per item and the run continues (RUN-7) | Proven playbooks with active supervision available |
| **C — Hands-off** | Same automation as B; run to phase end without per-batch chatter; Layer 3 additions (RUN-5 P4) are applied unattended and reported in the phase-end Digest; present Handoff note + exception summary | Well-validated workflows, long runs |

Rules:
- **The profile modulates reporting and prompting — never the brakes.** Decision-class escalation triggers (RUN-7) fire identically under all profiles. Choosing hands-off means less chatter, not less protection.
- **Automation precondition:** unattended operation under B and C requires at least one playbook Layer 3 validation layer that traces to a named risk against the `DoneDefinition` (RUN-5 P4). If none exists, the agent runs in Profile A behaviour regardless of the declared profile and says why.
- **Automation unlocks at batch boundaries, never mid-batch.** When a goal-traced layer is added mid-run, B/C behaviour engages from the next batch. **Downgrade is asymmetric:** if the precondition is lost, A/B drop to guided behaviour immediately; under C the run halts at the next safe point as a decision-class escalation (RUN-7) rather than continuing degraded — but repair comes first (RUN-5 P4 repair ladder).
- The chosen profile is recorded in the run record (`ApprovalProfile` field, RUN-3) and can be changed at any checkpoint ("switch to Guided for the next phase").
- If a run escalates under Profile C, it resumes under Profile B until the user re-authorises C.

## PROTO-4. Continue / stop / escalate decision (evaluated per item, after every batch)

```
Decision-class trigger (RUN-7) fires            → STOP the run; present to the user
Execution-class trigger (RUN-7) fires, B/C      → mark the item Escalated, log it, CONTINUE the batch
Execution-class trigger fires, A                → STOP; present to the user
Digest.decisions_needed ≠ none                  → STOP; present the decision
Otherwise                                       → continue to next batch
```

Escalations are **consolidated, not scattered**: execution-class escalated items accumulate into a single end-of-run exception register in the final Handoff (RUN-8), each with a rollback path. The agent must never answer its own escalation questions, and never guess at an ambiguous playbook branch — that is a stop condition, not a judgement call.

## PROTO-5. Precedence order (when instructions conflict)

```
safety & approval rules
  > task-specific playbook (PLAY-x)
  > this protocol (PROTO-n)
  > workbook runtime profile (RUN-n)
  > operational defaults
```

Record any unresolved conflict as an exception and stop at the affected decision point.

## PROTO-6. Layer responsibilities

- **Protocol layer (Protocol block on `Governance`):** objective, scope, autonomy profile, loop, brakes, approval gates, reporting cadence, stop conditions, final report.
- **Runtime layer (Runtime block on `Governance`):** workbook state, context-pack construction, batch execution mechanics, status transitions, validation recording, retry handling, restart safety.
- **Playbook layer (`Playbook` worksheet):** domain calculations, classifications, source hierarchy, business decisions. Domain profiles (e.g. validation or materiality rules for a specific reporting regime) live here, referenced by ID — never inflate the runtime layer with domain content.

## PROTO-7. Operating context: chat, projects, and mobile control plane

The same state-as-memory paradigm applies to how the human supervises runs — sessions are disposable, files are durable:

- **Chat orchestration:** when supervision happens through an AI chat tool (e.g. a Kimi Project), one chat cannot manage other chats. Use the project as the shared workspace instead: canonical files live as project files, conventions live in project instructions, and a short `STATUS` file acts as the cross-chat digest — every chat reads it first and updates it last. Start a separate chat per distinct output (a run, a playbook draft, a review) so no single conversation bloats.
- **Phone as control plane:** the supervisor's interactions are short — approve a batch, answer a decision request, read a Digest entry — so they work from a mobile chat client. Execution stays in Excel on the desktop; the phone is for state visibility and gate decisions only. Keep the `STATUS` file short, append-at-bottom, so it reads well on a small screen.
- **The human is the crank across tools:** within Excel, the PROTO-2 loop turns itself per the autonomy profile; across chat sessions, the human routes. This is Profile A/B supervision by design, not a limitation.

## PROTO-8. Goal traceability

**Every agent action must trace to the goal contract.** Before executing, validating, repairing, or escalating, the agent must be able to name which `DoneDefinition` clause the action serves. Actions that serve no named clause — generic diagnostics, speculative checks, cosmetic rework — are omitted, not performed. This rule governs the two recurring failure modes of unattended agents: diligence theatre (actions performed to appear thorough, RUN-5 P4) and scope drift (work the goal never asked for). When the trace is unclear, that is an ambiguous branch — escalate per RUN-7, do not guess.

## PROTO-9. Memory relevance

**Every Memory entry must trace to the goal contract or a named risk against `DoneDefinition`.** Entries serving no named clause — status restatements, speculative notes or cosmetic observations — are not recorded. If the trace is unclear, do not record; if the underlying decision is ambiguous, escalate per RUN-7.

---

# LAYER 2 — RUNTIME (Runtime block on `Governance`)

## RUN-1. Workbook structure — worksheets for humans, named tables for agents

Worksheets are human-navigation containers. Agent procedures and formulas address workbook-unique named tables/ranges, never whole worksheets or worksheet coordinates. Consolidation does not merge logical layers, state stores or access policies.

**Core worksheets (always created at setup):**

| Worksheet | Contents | Agent access |
|---|---|---|
| `Governance` | Separate Protocol and Runtime blocks; optional governed-memory module appended to Runtime | Read one rule section by ID via ContextPack, never the whole worksheet |
| `Playbook` | Task-specific PLAY sections and Method authority blocks | Read one section by ID via ContextPack |
| `State` | Named `RunControl`, `Tracker` and `Digest` tables; conditional `Handoff` table | Read staged/latest slices only; write designated table ranges |
| `ContextPack` | Materialised per-batch input and optional recall slice | Read fully |
| `Output` | Agent batch outputs | Write only |

**Conditional worksheets:**

| Worksheet | Create when | Named tables and access |
|---|---|---|
| `Staging` | The run has external sources | Source-specific tables; read only |
| `Memory` | Governed memory is enabled | One unified `Memory` table with `LESSON | THRESHOLD | FIX | INTERPRETATION` record types |
| `Cold` | The first item reaches Done or Memory rolls over | `ColdItems` and conditional `ColdMemory`, retaining their source schemas; no direct agent browsing |

Rules:
- `Handoff` is a named table on `State`, created lazily for multi-phase runs; it is not a separate worksheet.
- The unified `Memory` table stores all reasoning types. Type-specific validation, recall and per-category caps remain distinct even though storage is unified. Recall never materialises `LESSON` records.
- `ColdItems` and `ColdMemory` retain their source schemas. `ColdMemory` retains the full unified Memory schema and per-category rollover history.
- Tables that append independently use separate column regions and may not insert whole worksheet rows or columns (RUN-5 P11).
- Core worksheets are never optional. A build that skips RunControl, Tracker or Digest is not a governed run.
- Existing-workbook adoption inventories user tabs first, never renames or restructures user tabs, and resolves conflicts by asking. Framework table names must be unique.
- The agent reads ContextPack and the latest Digest entry — never full State, Memory, Governance or workbook ranges.

## RUN-2. Tracker schema (`Tracker` table on `State`)

`ItemID | Status | BatchNo | Phase | KeyFields | NextAction | ErrorCode | Attempts`

- One row per work item. All writes in structured form; narrative history is forbidden.
- `Attempts` counts retries and drives the retry budget (RUN-7).

## RUN-3. Run record (`RunControl` table on `State`, one row per run)

`RunID | PlaybookVersion | WorkbookVersion | Objective | DoneDefinition | ApprovalProfile | MemoryEnabled | StartedAt | LastCheckpointAt | RunStatus | CurrentPhase | CurrentBatch | TriggeredBy | OutputLocation`

- `ApprovalProfile` holds the PROTO-3 choice (A/B/C).
- `MemoryEnabled` is TRUE/FALSE, default FALSE. The complete governed-memory module is appended to the Runtime block on Governance when enabled; the unified table lives on Memory. The standalone add-on is `docs/governed-memory.md`.
- `LastCheckpointAt` updates with every Digest entry; a stale value signals an interrupted run.
- `DoneDefinition` is the goal contract: one measurable sentence defining done. The agent proposes it from the objective and the user confirms or edits it. **The agent may never edit its own DoneDefinition** — changes escalate. When it is met, the agent issues the final Handoff (RUN-8) and requests human acceptance; it does not self-declare success.

## RUN-4. Status state machine (fixed vocabulary — never invent new values)

```
Ready → In Progress → Validated → Done → Cold
              ↘ Failed → In Progress        (agent retry, Attempts + 1)
                     ↘ Escalated            (human only)
Escalated ⇄ human → In Progress | Done      (human resolves, then re-enters flow)
Failed → Done                               (human accepts failure)
```

Rules:
- Transitions only between the states above. If the workflow seems to need another state, it is a `KeyFields`/`ErrorCode` distinction, not a new status. If a specific build genuinely needs more (e.g. `Superseded`), that is a documented extension in that build's playbook — the base vocabulary does not change.
- Only the agent moves `Ready → In Progress → Validated`. Exits from `Failed`: agent retry, human escalate, or human accept-as-Done. Only validation (mechanical or human) moves `Validated → Done`. Only the human moves anything to or from `Escalated`. **Exception under B/C (RUN-7):** the agent may move an item to `Escalated` for an execution-class trigger; resolution still requires the human.

## RUN-5. Core execution patterns

**P1. Context pack per batch — formula-driven by default.** ContextPack materialises ONLY: the one relevant PLAY/RUN section (quoted verbatim), Tracker rows where Status=Ready for this batch, output schema, latest Digest entry, run identity and, when memory is enabled, the optional recall slice below. All rule content reaches the agent via ContextPack — never read from Governance/Playbook directly. The pack is built as live formulas using workbook-level table names so per-batch assembly is deterministic (P6). **Escape hatch:** after two failed construction attempts, leave a manual-filter note and continue with agent-assembled packs — never block setup on formula construction.

**Optional recall slice — memory-enabled runs only.** Up to K entries from the Memory and ColdMemory tables where Type is THRESHOLD, FIX or INTERPRETATION, matching exact keywords from the current PLAY section or batch KeyFields, sorted CreatedAt descending; formula-built (SEARCH/FILTER + SORTBY), K sized per P8. LESSON records are excluded. Entries whose PlaybookVersion is superseded are excluded. Recalled entries never override current PLAY; on a method-authority mismatch, PLAY wins and the mismatch escalates per RUN-7. No BM25, embeddings, semantic ranking, LESSON recall or full-store materialisation. On construction failure the P1 escape hatch applies.

**P2. Bounded rolling digest.** After each batch, append one machine-readable Digest entry (template in RUN-8). Bounded size is mandatory: summaries that grow with events recreate the overflow problem. The format never changes; field-level list lengths follow the adaptive sizing rule (RUN-5 P8).

**P3. Fresh session per phase.** Each phase ends with a Handoff record. The next phase starts as a NEW session whose only context is the latest Handoff + fresh ContextPack.

**P4. Mechanical validation gates — every layer traces to the goal contract.** Every output schema has strict columns, allowed values, required fields — enforced by formulas/data validation on `Output` BEFORE the agent reviews results. Failures return as a mini-batch: failed rows + error codes only. The playbook defines additional validation layers per output schema (referential, calculation, reconciliation, business-rule, reasonableness, presentation — as the domain requires); the runtime enforces that they run. Three disciplines:
1. **Validation relevance.** Every layer must trace to a named risk against a `DoneDefinition` clause, and the playbook must state what each layer protects. Generic diagnostics (formula health, readback checks, trivial arithmetic) performed without that trace are validation theatre — a RUN-11 anti-pattern, not diligence (PROTO-8).
2. **Mid-run hardening.** The agent may strengthen Layer 3 mid-run — adding goal-traced layers as it learns the data. Every edit is logged (Output `EvidenceRef`; a `LESSON` Memory entry if memory is enabled) and is reversible via the state manifest. Automation consequences follow PROTO-3: unlock at batch boundaries; on loss of the precondition, A/B downgrade immediately, C halts — after the repair ladder below.
3. **Repair ladder (validation layer structurally broken, e.g. source column moved, formula broken, range no longer covers the batch):** diagnose → reconfigure in place protecting the SAME named risk and `DoneDefinition` trace → re-prove on the current batch at the batch boundary before advancing. **One repair cycle only** — a second structural failure is a decision-class escalation (RUN-7). Repair may restore or strengthen a check, **never weaken it**: loosening criteria until failures disappear is validation theatre and triggers an immediate decision-class halt. A genuinely obsolete layer (its risk no longer exists) may be removed with a logged rationale, provided at least one goal-traced layer remains. Items failing a check is normal validation work — the ladder applies only when the check itself cannot run.

**P5. Hot vs. cold.** Current work lives in the hot tables on State and Memory. Completed items move to ColdItems. Memory rollover moves the oldest LESSON or decision-type records to ColdMemory only when their respective live-category cap is exceeded. ColdItems and ColdMemory retain separate schemas.

**P6. Deterministic steps live outside the prompt.** "If column = X, set status = Y" belongs in formulas or Office Scripts — never in agent prompts. The automation engine (formula-driven context packs, formula-computed STATUS and gates) is the standing application of this rule: wherever a judgment can be mechanised, mechanise it.

**P7. Independent verification pass (judgement-heavy steps only).** For steps involving interpretation, a separate prompt reviews N outputs against source and flags only discrepancies. Never combine generation and verification in one prompt — self-review is biased and doubles context. Under Profiles B and C this pass runs unattended between batches; discrepancies are handled per RUN-7 (semantic class).

**P8. Adaptive batch sizing (no fixed numbers).** Batch size is decided at run time against actual limits, which are driven by more than text: workbook actions, write volume, formula/recalc load, response length, and run-time caps all bind.
1. Estimate `tokens_per_row ≈ (chars in a typical row incl. KeyFields) ÷ 4`, plus fixed overhead (rule section + schema + digest + verification reserve + output space).
2. `max_batch_rows ≈ (usable_capacity × target_utilisation − overhead) ÷ tokens_per_row`, target utilisation 20–30% by default — lower when outputs are long or verification is in play.
3. The run adjusts from observed behaviour: truncation, degraded output, slowing recalc, or nearing action/time caps → reduce.
4. The Digest entry records `ObservedDuration`, `ObservedFailureMode`, and `RecommendedNextBatchSize` so sizing calibrates from real runs instead of estimates alone.
5. When uncertain, round down. Small batches that finish beat large batches that stall.
6. The same principle governs any list length (digest exceptions, handoff pending IDs, verification sample N): size to headroom, and when truncating always record what was cut ("+N more, see Tracker Status=Failed") — truncation must never silently drop information.

**P9. Attached files expire — stage everything.** Files attached to a prompt are accessible for only a limited number of prompts. On FIRST access to any attached file, extract everything the workflow needs into `Staging`; afterwards the agent works only from the tab. If access expired before extraction, the agent flags affected rows `ErrorCode = FILE_EXPIRED`, records what it needs in `NextAction`, and escalates — it must never reconstruct file contents from memory. Preferred default for anything reused across phases: a stable OneDrive/SharePoint path that Power Query can refresh; chat attachments are for one-off inputs only.

**P10. External data access.** The agent must not assume direct external-source access. External data must arrive through an explicitly authorised and tested path — Power Query, a scheduled flow, a database connector, or a staged extract. If no such path exists, treat the source as unreachable (`ErrorCode = SOURCE_UNREACHABLE`) and escalate. Keep `Staging` separate from `Tracker` so batching treats import as an upstream source.

**P11. Workbook protection.** Sheet-level access rules (RUN-1) are not sufficient — within allowed tabs the agent must also respect: allowed write ranges only; protected formula columns and data-validation cells are never overwritten; no insert/delete row operations or table resizing unless the playbook explicitly permits; no editing queries, connections, or reporting layouts; pre-write and post-write row counts are recorded per batch; structural changes (any of the above exceptions) require a workbook version checkpoint first.

**P12. Non-cell-resident sources.** PivotTables connected to external models (e.g. Power BI), PowerPivot/Data Model content, and connection-only Power Queries are **not agent-readable** — the agent sees blank cells, and a blank read must never be treated as empty data. When the goal needs such a source, use this source-access ladder, in order:
1. **Field-level extraction:** expand the pivot's field list and extract the required fields into `Staging` (one record per row). Any pivot manipulation must restore the original layout afterwards (P11).
2. **Values-only copy:** materialise a static values copy of the needed range onto a separate tab, labelled with source and timestamp.
3. **Escalated re-provision:** if neither yields the goal-critical fields, escalate with a precise gap list — which fields, why the ladder failed, and what re-provisioning is needed (authorised path per P10). The run stays paused on goal-critical fields until they arrive; unaffected work continues.
Large extractions go through FILTER or batched ranges — never a single unbounded pull (P8).

## RUN-6. Resume safety (idempotency)

- Write all `Output` rows for the batch FIRST, then flip tracker statuses. Never the reverse.
- Every written row carries `BatchNo`. A batch is **complete** only when every row has its tracker status flipped; output rows alone do not count.
- Resume after any interruption: read rows where `Status = In Progress`, then re-run (a) those rows, and (b) any rows with `Output` entries for a `BatchNo` whose tracker rows were never flipped.
- A re-run must be safe to execute twice: outputs keyed by `ItemID` — duplicates overwrite, never append.
- Resume never depends on chat attachments: expired sources follow the P9 re-provision protocol before those rows retry.
- Only one session operates the workbook at a time; a second session finding an active run (fresh `LastCheckpointAt`) must not process rows.
- **State manifest = rollback anchor.** RunControl + Tracker + Digest together form the state manifest: every escalated item's pre-batch state is reconstructable from it, and any Layer 3 edit (RUN-5 P4) is reversible against it. Rollback restores pre-batch state and quarantines outputs; only the human authorises rollback via the final Handoff register (RUN-8).
- **Portable export on request.** On user request at final Handoff, emit a values-only export of the state manifest + final Handoff + Memory when memory is enabled. Default: markdown tables written to OutputLocation; CSV on request. Key by existing stable IDs (RunID / ItemID / CheckpointID / MemoryID / DecisionID). No typed schema or format-stability guarantee is made until a consumer exists.
- **ResumeNote is auxiliary.** At any halt, the Digest entry gains the bounded line defined in RUN-8. Resume from state alone must succeed with that line absent (RUN-8).

## RUN-7. Error taxonomy and escalation

**Failure classes (how the agent responds in the moment):**

| Class | Signal | Handling |
|---|---|---|
| **Mechanical** | Schema/format violation caught by validation | Return as mini-batch; self-correct; counts as one `Attempt` |
| **Semantic** | Format OK but content wrong | Verification pass flags it; agent re-does flagged rows only |
| **Systemic** | Same failure across many rows in one batch | Do not retry the affected rows. Escalate per the trigger classes below |
| **Source access** | Attached-file access expired / source unreachable (`FILE_EXPIRED` / `SOURCE_UNREACHABLE`) | Stop affected rows only; record need in `NextAction`; escalate; unaffected rows continue |

**Escalation triggers split into two classes:**

- **Decision triggers — halt the run for a human under ALL profiles:** ambiguous playbook branch (agent must not guess); lost source of goal-critical data; `ErrorCode` the playbook doesn't classify; any proposed change to `DoneDefinition`; loss of the automation precondition under Profile C after repair fails (RUN-5 P4); any repair that would weaken a validation layer.
- **Execution triggers — per-item stop-and-continue under B/C, halt-and-wait under A:** `Attempts ≥ 2` (retry budget exhausted); systemic failure confined to a minority of the batch. The agent marks the item `Escalated`, logs the trigger and gap in the Digest, and continues the batch. The item stops; the run doesn't.
- **Systemic-pattern reclassification:** execution triggers become a decision trigger — full halt — when **more than 20% of a batch escalates** or the **same ErrorCode fires three times in a run**. A pattern at that scale means the run itself is compromised; continuing would mass-produce escalations.
- **Consolidated resolution:** execution-class escalations accumulate into the end-of-run exception register in the final Handoff (RUN-8), each with its rollback path (RUN-6). Human acceptance of the final Handoff includes clearing or rolling back each open escalation — no run closes with unreviewed escalations.

Anything not triggered above rolls forward automatically, per the autonomy profile.

## RUN-8. Templates (machine-readable named tables — fixed fields)

**Digest entry (Digest table on State, appended after every batch):**
```text
STATUS: Batch {N} of {total} | {pct}% complete ({done} of {items}) | {breaks} flagged | decisions: {none | n}
RunID | CheckpointID | CheckpointType=BATCH | Phase | BatchNo
CompletedCount | FailedCount | PendingCount | ExceptionCount
Exceptions: {ItemID:ErrorCode list sized to headroom; if truncated "+N more, see Tracker Status=Failed"}
DecisionRequired: {none | description} | DecisionCode
ObservedDuration | ObservedFailureMode | RecommendedNextBatchSize
NextSectionID | NextBatchNo | CreatedAt
```
- STATUS is plain language, first. Percentage is formula-computed from Tracker statuses — never agent-estimated (RUN-5 P6).
- At any halt append one bounded ResumeNote (maximum three rendered lines):
  `IN FLIGHT: {what was in flight} | PAUSED: {why} | NEXT: {first action on resume}`
  It is auxiliary only; resume must succeed without it (RUN-6).

**Handoff record (conditional Handoff table on State):**
```text
RunID | CheckpointID | CheckpointType=HANDOFF | FromPhase | ToPhase | CreatedAt
CompletedCount | BatchRange {a–b}
PendingCount + ItemIDs sized to headroom; if truncated "+N more, see Tracker Status=Ready, BatchNo>{b}"
Anomalies: {anything the next phase must know; if none, "none"}
DecisionRequired: {none | description + required input}
```
- **Final Handoff = final report.** Append GoalMet against DoneDefinition, ExceptionTotal, DecisionsMade, then the consolidated exception register (`ItemID | Trigger | Gap | CurrentState | RollbackPath`) and request human acceptance. Acceptance clears or rolls back every open escalation.
- **Decision register — memory-enabled runs only.** After the exception register:
  `DecisionID | ItemID(s) | Decided | Clause | AlternativesRejected | MemoryID (if any)`
  One line per decision-class judgement resolved during the run, including human escalation resolutions. Predefined procedure/fallback selections and bounded Agent choice are excluded; EvidenceRef method/rule ID is their complete record. Size per P8 and record truncation.

**ContextPack assembly (per batch):**
```text
1. Rule/playbook section {ID} text, verbatim
2. Tracker rows: Status=Ready AND BatchNo={N} (formula-driven)
3. Output schema for this step (EvidenceRef required)
4. Latest Digest entry
5. RunID + PlaybookVersion
6. Optional recall slice per RUN-5 P1 (memory-enabled runs only)
```

StateExport follows RUN-6: state manifest + final Handoff + Memory when memory is enabled.

## RUN-9. Environment notes (verify in your tenant — limits vary by licence)

- Workbook must be stored on OneDrive or SharePoint for agent mode (branded "Agent Mode" / "Edit with Copilot" depending on surface).
- Runs have action/time limits; long batches checkpoint mid-way (partial outputs + Attempts) rather than assume one run completes a batch.
- Context window size, action caps, attachment longevity, and supported actions differ across licences/tenants and change over time — confirm before sizing batches, and recalibrate when observed behaviour changes.
- **Platform scope:** the rules in this guide are platform-agnostic. The automation machinery (formula-driven ContextPack, formula-computed STATUS and gates) is built and tested for M365 only; on other platforms use the manual equivalents — `governed-excel-agent-setup-neutral.md` sets up this way and declares the environment untested.

## RUN-10. Skill persistence

This document may live on an ephemeral filesystem or an expiring chat attachment. Keep the canonical copy in the workbook tabs themselves (they are the durable store) and a backup alongside the models that use it; restore from backup before advising on workflow design if any copy is missing.

## RUN-11. Anti-patterns (review checklist)

- Narrative history in tracker cells
- Status values outside the fixed state machine (undocumented extensions included)
- Growing summaries instead of bounded digests
- Hard-coded batch sizes or list caps instead of headroom-based sizing
- Truncating a list without recording how many items were cut
- Agent reading full worksheets/workbook instead of named bounded tables and ContextPack slices
- Flipping status before outputs are written (breaks resume)
- Retrying a batch with a systemic failure
- Agent guessing at an ambiguous playbook branch instead of escalating
- Agent answering its own escalation questions
- Deterministic state-machine logic inside agent prompts
- Relying on a chat-attached file staying accessible across a long workflow
- Agent reconstructing an expired file's contents from memory instead of escalating
- Two sessions operating the same workbook concurrently
- Generation and verification in the same prompt
- Assuming direct external-source access without an authorised, tested path
- Loosening escalation brakes because the autonomy profile is hands-off
- **Validation theatre:** diagnostics or checks with no trace to a `DoneDefinition` risk (PROTO-8, RUN-5 P4)
- **Weakening a validation layer during repair** — loosening criteria until failures disappear (RUN-5 P4)
- **Treating a blank read of a non-cell-resident source as empty data** instead of following the source-access ladder (RUN-5 P12)
- **Re-reading the full `Memory` table mid-run** — bounded recall slices only; LESSON reads happen at phase transitions or on request
- **Agent-estimated progress percentages** — STATUS is formula-computed (RUN-8)
- **Memory slop:** entries with no goal-contract trace (PROTO-9)
- **Recalling LESSON records into ContextPack** — recall includes decision types only
- **Memory appends inline mid-batch** instead of at checkpoints
- **Recalling an Atom that conflicts with current PLAY authority without escalating**
- **Using worksheet position instead of workbook-level table names** — consolidation must not break agent navigation

## RUN-12. When to escalate to multi-agent

Only when the single-agent version demonstrably fails: context overflow despite the patterns above, a genuine specialised-skill gap, or one unreliable phase poisoning the rest. Multi-agent buys context isolation at the price of coordination complexity — pay it only when single-agent is proven inadequate. A proven escalation target is an orchestration-agent architecture with reusable workers (Extract / Analyse / Draft / Review), a shared control service, and durable state plus evidence — the same state-as-memory principles, with the batch crank moved into an orchestrator (e.g. a Copilot Studio build). That is an escalation path, not a starting point.

---

# LAYER 3 — PLAYBOOK (`Playbook` worksheet)

Task-specific sections, added per model. Authoring rules:

- Playbook = numbered, self-contained sections (`PLAY-1`, `PLAY-2`, …). Each contains: purpose, inputs (which tracker fields), procedure, output schema reference, validation layers required (per RUN-5 P4), failure handling, and the section ID(s) it hands off to.
- **Phase taxonomy:** phases follow `Extract → Analyse → Draft → Review`. Validation binds to phase type: Extract phases validate completeness and schema fidelity against the source; Analyse phases validate calculation and reconciliation against goal-traced risks; Draft phases validate required content and format; Review phases run the independent verification pass (RUN-5 P7). Every binding names its `DoneDefinition` clause (RUN-5 P4).
- **EvidenceRef:** every output schema includes an `EvidenceRef` column recording the source pointer for each row (staged range, source file + record ID, or rule ID applied) — the audit trail that lets a reviewer verify any output without re-running the batch.
- **Method authority.** Where procedural authority benefits from explicit auditability, include a short `Method authority` block in the PLAY section:
  - **Required control:** a constraint that must remain satisfied, with its DoneDefinition clause or named risk. Existing change authority is unchanged: validation repair/strengthening follows RUN-5 P4; the agent never weakens criteria or edits DoneDefinition.
  - **Agent choice:** bounded execution detail that does not change authorised sources, data interpretation, required controls, evidence, write scope or release gates. Ordinary records apply; no additional deviation log, decision-type Memory entry or decision-register entry is created.
  - **Optional Default method:** retain the existing procedure as default. Define a fallback only for a documented recurring operational failure that caused unnecessary escalation or prevented the default from running. Give it a stable local method ID, explicit trigger, goal-traced validation/equivalence checks and observable acceptance result; EvidenceRef records the applied method ID. Select only a fallback explicitly defined in PLAY. Novel methods and semantic changes remain Decision-class escalations. If fallback or validation fails, escalate — no automatic chain or rollback.
- Unlabelled instructions receive no expanded authority. Do not duplicate PROTO/RUN text or label every procedural line. Initial setups normally omit fallbacks unless recurring-failure evidence is supplied.
- Sections must make sense read in isolation — no "as mentioned above". Context packs quote exactly one section.
- If a section needs another section's content, restate it or reference by ID — never assume.
- Domain profiles (validation rules, materiality thresholds, classification policies, authorised-source lists) are defined here and referenced by ID from the procedure — they are playbook content, not runtime content.
- `PLAY-0` (recommended): run-start checklist — objective, scope, authorised sources, output location, and the autonomy-profile question (PROTO-3).

---

*End of document. Version: v1.5*

</details>

---

<details>
<summary><strong>OPTIONAL GOVERNED-MEMORY MODULE — append to Runtime only when memory is enabled</strong></summary>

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

</details>
