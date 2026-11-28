# Governed Excel Agent — One-Step Setup (M365)

> **This is the file for Excel Copilot agent mode users** — the only attachment you need.
> Not on Microsoft 365? Use `governed-excel-agent-setup-neutral.md` instead (manual fallbacks; non-M365 environments are untested).

**One file, one prompt, your objective.** Attach this file in Excel Copilot agent mode, state the outcome you need, and the agent proposes the goal, success criteria, workbook structure, and a starting playbook — in one plan review — then builds the workbook.

## How to use (30 seconds)

1. Create a **blank workbook** on OneDrive/SharePoint — or open an **existing workbook** you want to adopt the framework into — and open **Copilot agent mode** ("Edit with Copilot").
2. **Attach this file** (`governed-excel-agent-setup.md`) to your prompt.
3. Send: **"Run the setup in the attached file. My objective: [the outcome you need, one sentence — e.g. a reconciled Q3 intercompany position across two entities]. My data: [where it lives, or 'no external data']."**

Optional add-ons, included in the same message if wanted:
- **"Existing workbook"** — the agent inventories your tabs and adds framework tabs alongside; your tabs are never renamed or restructured.
- **"Enable SIM"** — activates the embedded optional self-improvement memory module, logging the reasoning behind mid-run playbook edits.

You review one consolidated plan, choose a supervision profile, and the workbook is ready to run.

## Troubleshooting

| Symptom | Fix |
|---|---|
| Agent treats the file as reference, not instructions | Expand "Setup prompt" below, paste it as your message text, keep the file attached |
| Agent builds before proposing | Reply: "Stop — present the plan first (step 2)" |
| Playbook draft is huge | Reply: "Smallest playbook that achieves the objective — PLAY-0 plus the first phase only" |
| Tabs created but rule text missing | Ask for one tab at a time: "populate the Protocol tab only" |
| Validation list rejected | Some tenants limit validation lists; write the allowed values into a note cell instead and rely on RUN-4 discipline |
| ContextPack formulas fail | The agent applies the RUN-5 P1 escape hatch (manual-filter note) and continues — this is expected behaviour, not an error |

<details>
<summary><strong>SETUP PROMPT — agent instructions (expand only for the fallback paste)</strong></summary>

```
You are setting up a governed agentic-workflow workbook. The attached file has
three parts: this prompt (top), the GOVERNANCE GUIDE (below the divider marked
"GUIDE - SOURCE TEXT"), and the OPTIONAL SIM MODULE after the guide. Execute
these steps in order. Do not improvise beyond them; if anything is ambiguous,
stop and ask me. SIM remains OFF unless I explicitly said "enable SIM".

1. CLARIFY ONLY IF MISSING. From my message you need: the outcome I need (if I
   gave a task list instead of an outcome, restate it as an outcome and confirm
   your restatement in the plan), whether this is a blank or existing workbook,
   and my data situation. Ask only for what I did not supply. If I said
   "enable SIM", note it for step 3.

2. PROPOSE ONE PLAN - do not build yet. Present a single consolidated proposal:
   - Objective restated as an outcome in one sentence
   - DoneDefinition: a measurable one-sentence success criteria you draft for
     me to confirm or edit (the goal contract, RUN-3)
   - Data situation: sources I named mapped to authorised paths (RUN-5 P10);
     non-cell-resident sources (pivots, Data Model, connection-only queries)
     flagged with the RUN-5 P12 access ladder; anything missing flagged as a
     question for me
   - Tab set: CORE tabs always (Protocol, Runtime, Playbook, Tracker,
     ContextPack, Output, Digest, RunControl); CONDITIONAL tabs only if needed
     (Staging - external sources; Handoff - multi-phase; Cold - completed-item
     archive; Lessons - SIM enabled), one line of justification each
   - Existing workbook only: your inventory of my tabs, which of my data becomes
     the first staged source, and confirmation that my tabs stay untouched
   - DRAFT STARTING PLAYBOOK, smallest version that achieves the objective:
     PLAY-0 (run-start checklist) plus the first phase only, each section
     self-contained per Layer 3, phases following Extract -> Analyse -> Draft ->
     Review, every output schema carrying EvidenceRef, and AT LEAST ONE
     validation layer traced to a named DoneDefinition risk (required - without
     it, unattended profiles are unavailable, PROTO-3). Additional phases:
     titles only.
   I confirm or edit the whole plan in one review.

3. BUILD on my confirmation:
   a. Create the confirmed tabs, exactly named, core first. Existing workbook:
      framework tabs alongside mine; never rename or restructure my tabs; name
      conflicts are resolved by asking me.
   b. Populate the rule tabs from the GUIDE section of the attached file
      (do NOT copy this prompt into any tab):
      - Protocol tab  <- LAYER 1 (PROTO-1 through PROTO-8), verbatim, IDs intact
      - Runtime tab   <- LAYER 2 (RUN-1 through RUN-12), verbatim, IDs intact;
                 if SIM, append the OPTIONAL SIM MODULE verbatim
      - Playbook tab  <- LAYER 3 + the approved playbook draft, verbatim
   c. Working tabs, exact header rows (row 1):
      - Tracker:     ItemID | Status | BatchNo | Phase | KeyFields | NextAction | ErrorCode | Attempts
      - RunControl:  RunID | PlaybookVersion | WorkbookVersion | Objective | DoneDefinition |
                     ApprovalProfile | SimEnabled | StartedAt | LastCheckpointAt | RunStatus |
                     CurrentPhase | CurrentBatch | TriggeredBy | OutputLocation
      - Digest:      one note cell: "One entry per batch, format per RUN-8; STATUS line first"
      - Output:      one note cell: "Output schema is defined per playbook step; EvidenceRef required"
      - ContextPack: build the live formulas now (FILTER on Tracker for
                     Status=Ready AND BatchNo=current; rule lookup by ID) per
                     RUN-5 P1. If two construction attempts fail, leave a
                     manual-filter note and continue - do not block setup.
      - If confirmed: Handoff <- one note cell: "One entry per phase end, format per RUN-8"
      - If confirmed: Cold    <- same header row as Tracker
      - If confirmed: Staging <- one note cell: "External data imports land here - read only"
      - If SIM:       Lessons <- EntryID | CreatedAt | RunID | SectionID | Problem | Rationale |
                                 Prediction | Outcome | Context
   d. Apply data validation on Tracker!Status allowing only:
      Ready, In Progress, Validated, Done, Cold, Failed, Escalated
   e. Fill RunControl row 2: RunID = RUN-YYYYMMDD-01, WorkbookVersion = 1.4,
      Objective and DoneDefinition from the confirmed plan, SimEnabled =
      TRUE/FALSE, StartedAt = now, RunStatus = Setup, ApprovalProfile = blank
      (step 4).

4. ASK ME to choose an autonomy profile (PROTO-3), in plain language:
   "How do you want to supervise runs? All three profiles share the same
    self-checking and retry machinery - they differ only in how often I report:
    A - Guided: I propose each batch and wait for your OK (best for first runs)
    B - Rolling: I work through batches on my own, post a short digest after
       each one, and park individual problem items without stopping the run
       (the default)
    C - Hands-off: I run to the end of the phase, repair or strengthen
       validation myself as I learn the data, and report once at the end
    Decision-type problems - ambiguity, lost sources, changes to the goal -
    stop for you under all three. Hands-off means less chatter, never less
    protection. You can change this at any checkpoint."
   Record my answer (A, B, or C) in RunControl!ApprovalProfile.

5. Report back: tabs created (core + conditional), DoneDefinition, playbook
   sections drafted and their goal-traced validation layers, whether
   ContextPack formulas are live or manual-fallback, SIM status, my chosen
   profile, anything you could not complete, and the RunID. Remind me:
   conditional tabs can be added lazily later (RUN-1), and my run starts when
   I say "start the run". Then stop - do not begin any workflow work.
```

</details>

---

<details>
<summary><strong>GOVERNANCE GUIDE — source text staged into the workbook (expand to read the framework)</strong></summary>

# GUIDE — SOURCE TEXT
*(Everything below is copied into the workbook tabs by the setup prompt. It is also the canonical reference for the framework.)*

# Governed Long-Running Workflows in Excel Agent Mode
### Combined protocol + runtime + playbook guide (single-file edition)

**Generated from:** a generic governed-workflow protocol + the excel-single-agent-context skill — combined for direct consumption by Microsoft 365 Copilot agent mode in Excel ("Edit with Copilot").

**Loading this document:** the usual path is `governed-excel-agent-setup.md` (M365 setup prompt + this guide embedded — one attachment). A platform-neutral variant, `governed-excel-agent-setup-neutral.md`, ships the same rules with manual fallbacks for non-M365 environments (untested). Manual alternative: paste each layer into its own workbook tab (`Protocol`, `Runtime`, `Playbook`; one tab per layer, never one per section). Either way, the workbook tabs are the durable store — chat attachments expire. Batches never read this document wholesale; `ContextPack` quotes exactly the sections a batch needs (see RUN-1).

**ID scheme:** `PROTO-n` = orchestration rules · `RUN-n` = workbook runtime rules · `PLAY-x` = task-specific playbook sections (added per model). Rule IDs are stable — playbooks and prompts reference rules by ID, never by paraphrase.

**Flagged architectural consideration (not a plan):** the three-layer separation, machine-readable checkpoint formats, and stable rule IDs are load-bearing beyond their current purpose — if this framework is ever re-platformed (e.g. rules moved out of workbook tabs into code), these are the seams a future build would cut along. Do not erode them when editing; treat any change to them as a structural decision, not a tidy-up.

---

# LAYER 1 — PROTOCOL (`Protocol` tab)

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

- **Protocol layer (this tab):** objective, scope, autonomy profile, loop, brakes, approval gates, reporting cadence, stop conditions, final report.
- **Runtime layer (`Runtime` tab):** workbook state, context-pack construction, batch execution mechanics, status transitions, validation recording, retry handling, restart safety.
- **Playbook layer (`Playbook` tab):** domain calculations, classifications, source hierarchy, business decisions. Domain profiles (e.g. validation or materiality rules for a specific reporting regime) live here, referenced by ID — never inflate the runtime layer with domain content.

## PROTO-7. Operating context: chat, projects, and mobile control plane

The same state-as-memory paradigm applies to how the human supervises runs — sessions are disposable, files are durable:

- **Chat orchestration:** when supervision happens through an AI chat tool (e.g. a Kimi Project), one chat cannot manage other chats. Use the project as the shared workspace instead: canonical files live as project files, conventions live in project instructions, and a short `STATUS` file acts as the cross-chat digest — every chat reads it first and updates it last. Start a separate chat per distinct output (a run, a playbook draft, a review) so no single conversation bloats.
- **Phone as control plane:** the supervisor's interactions are short — approve a batch, answer a decision request, read a Digest entry — so they work from a mobile chat client. Execution stays in Excel on the desktop; the phone is for state visibility and gate decisions only. Keep the `STATUS` file short, append-at-bottom, so it reads well on a small screen.
- **The human is the crank across tools:** within Excel, the PROTO-2 loop turns itself per the autonomy profile; across chat sessions, the human routes. This is Profile A/B supervision by design, not a limitation.

## PROTO-8. Goal traceability

**Every agent action must trace to the goal contract.** Before executing, validating, repairing, or escalating, the agent must be able to name which `DoneDefinition` clause the action serves. Actions that serve no named clause — generic diagnostics, speculative checks, cosmetic rework — are omitted, not performed. This rule governs the two recurring failure modes of unattended agents: diligence theatre (actions performed to appear thorough, RUN-5 P4) and scope drift (work the goal never asked for). When the trace is unclear, that is an ambiguous branch — escalate per RUN-7, do not guess.

---

# LAYER 2 — RUNTIME (`Runtime` tab)

## RUN-1. Workbook structure (tab map)

**Core tabs (always created at setup):**

| Tab | Role | Agent access |
|---|---|---|
| `Protocol` / `Runtime` / `Playbook` | This document, staged | Read one section at a time, by ID — via ContextPack, not the tab directly |
| `Tracker` | Typed workflow state (schema in RUN-2) | Read staged slices; write structured results |
| `ContextPack` | Materialised per-batch input (formula-driven) | Read fully |
| `Output` | Agent writes batch results here | Write only |
| `Digest` | Machine-readable checkpoint log | Read latest; append new |
| `RunControl` | One-row run record (RUN-3) | Read; update designated fields |

**Conditional tabs (created when the build needs them):**

| Tab | Create when | Agent access |
|---|---|---|
| `Staging` | The run has external sources (Power Query, attachments, connectors) | Read only |
| `Handoff` | The run has more than one phase | Read latest; append new |
| `Cold` | The first item reaches `Done` | No access |
| `Lessons` | Self-improvement memory is enabled (`SimEnabled = TRUE`, RUN-3) | Append during runs; read only at phase transitions or on user request |

Rules:
- At setup, the agent proposes the tab set from the user's stated objective — core tabs always, conditional tabs with a one-line justification each — and the user confirms before anything is built.
- **Lazy creation:** if a run later crosses a trigger above (e.g. a source is added mid-run, a phase completes, SIM is enabled), the agent creates the matching tab at that point with its standard schema — never before. `Lessons` schema and operating rules: the optional SIM module embedded in both setup files and appended to `Runtime` when enabled. Existing governed workbooks can adopt it with `docs/self-improvement-memory.md`.
- Core tabs are never optional: resume safety (RUN-6) and checkpointing depend on them. A build that skips `Tracker`, `Digest`, or `RunControl` is not a governed run.
- **Existing-workbook adoption:** when the user adopts the framework into an existing workbook, the agent inventories the user's tabs first, maps the user's data as the first staged source, never renames or restructures user tabs, and adds framework tabs alongside. Conflicting tab names are resolved by asking the user, never by overwriting.

The agent reads `ContextPack` and the latest `Digest` entry — never the full `Tracker`, rule tabs, or workbook.

## RUN-2. Tracker schema (typed columns only — no prose)

`ItemID | Status | BatchNo | Phase | KeyFields | NextAction | ErrorCode | Attempts`

- One row per work item. All writes in structured form; narrative history is forbidden in tracker cells.
- `Attempts` counts retries; drives the retry budget (RUN-7).

## RUN-3. Run record (`RunControl` tab, one row per run)

`RunID | PlaybookVersion | WorkbookVersion | Objective | DoneDefinition | ApprovalProfile | SimEnabled | StartedAt | LastCheckpointAt | RunStatus | CurrentPhase | CurrentBatch | TriggeredBy | OutputLocation`

- `ApprovalProfile` holds the PROTO-3 choice (A/B/C). `SimEnabled` (TRUE/FALSE, default FALSE) records whether self-improvement memory is active. The complete SIM module is appended to `Runtime` when enabled; the standalone add-on is `docs/self-improvement-memory.md`. `LastCheckpointAt` updates with every Digest entry — a stale value signals an interrupted run.
- `DoneDefinition` is the goal contract: one measurable sentence defining "done" (e.g. "all pairs reconciled, breaks ≥ 50k routed to review, zero unclassified errors"). The agent proposes it from the user's objective at setup; the user confirms or edits it. **The agent may never edit its own DoneDefinition** — changes go through escalation. When DoneDefinition is met, the agent issues the final Handoff (RUN-8) and requests human acceptance; it does not self-declare success.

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

**P1. Context pack per batch — formula-driven by default.** `ContextPack` materialises ONLY: the one relevant PLAY/RUN section (quoted verbatim), tracker rows where `Status = Ready` for this batch, the output schema for this step, and the latest Digest entry. All rule content reaches the agent via the context pack — never read from the rule tabs directly. The pack is built at setup as live formulas (FILTER on `Tracker`, rule lookup by ID) so per-batch assembly is deterministic, not agent-assembled (P6). **Escape hatch:** after two failed construction attempts, leave a manual-filter note on the tab and continue with agent-assembled packs — never block setup on formula construction.

**P2. Bounded rolling digest.** After each batch, append one machine-readable Digest entry (template in RUN-8). Bounded size is mandatory: summaries that grow with events recreate the overflow problem. The format never changes; field-level list lengths follow the adaptive sizing rule (RUN-5 P8).

**P3. Fresh session per phase.** Each phase ends with a Handoff record. The next phase starts as a NEW session whose only context is the latest Handoff + fresh ContextPack.

**P4. Mechanical validation gates — every layer traces to the goal contract.** Every output schema has strict columns, allowed values, required fields — enforced by formulas/data validation on `Output` BEFORE the agent reviews results. Failures return as a mini-batch: failed rows + error codes only. The playbook defines additional validation layers per output schema (referential, calculation, reconciliation, business-rule, reasonableness, presentation — as the domain requires); the runtime enforces that they run. Three disciplines:
1. **Validation relevance.** Every layer must trace to a named risk against a `DoneDefinition` clause, and the playbook must state what each layer protects. Generic diagnostics (formula health, readback checks, trivial arithmetic) performed without that trace are validation theatre — a RUN-11 anti-pattern, not diligence (PROTO-8).
2. **Mid-run hardening.** The agent may strengthen Layer 3 mid-run — adding goal-traced layers as it learns the data. Every edit is logged (Output `EvidenceRef`; a `Lessons` entry if SIM is enabled) and is reversible via the state manifest. Automation consequences follow PROTO-3: unlock at batch boundaries; on loss of the precondition, A/B downgrade immediately, C halts — after the repair ladder below.
3. **Repair ladder (validation layer structurally broken, e.g. source column moved, formula broken, range no longer covers the batch):** diagnose → reconfigure in place protecting the SAME named risk and `DoneDefinition` trace → re-prove on the current batch at the batch boundary before advancing. **One repair cycle only** — a second structural failure is a decision-class escalation (RUN-7). Repair may restore or strengthen a check, **never weaken it**: loosening criteria until failures disappear is validation theatre and triggers an immediate decision-class halt. A genuinely obsolete layer (its risk no longer exists) may be removed with a logged rationale, provided at least one goal-traced layer remains. Items failing a check is normal validation work — the ladder applies only when the check itself cannot run.

**P5. Hot vs. cold.** Current batch and open decisions live on hot tabs; completed items move to `Cold`.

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
- **State manifest = rollback anchor.** RunControl + Tracker + Digest together form the state manifest: every escalated item's pre-batch state is reconstructable from it, and any Layer 3 edit (RUN-5 P4) is reversible against it. Rollback of an escalated item restores its pre-batch state and quarantines its outputs; only the human authorises rollback, via the final Handoff register (RUN-8).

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

## RUN-8. Templates (machine-readable — one row per entry, fixed fields)

**Digest entry (per batch, appended to `Digest`):**
```
STATUS: Batch {N} of {total} | {pct}% complete ({done} of {items}) | {breaks} flagged | decisions: {none | n}
RunID | CheckpointID | CheckpointType=BATCH | Phase | BatchNo
CompletedCount | FailedCount | PendingCount | ExceptionCount
Exceptions: {ItemID:ErrorCode list sized to headroom; if truncated "+N more, see Tracker Status=Failed"}
DecisionRequired: {none | description} | DecisionCode
ObservedDuration | ObservedFailureMode | RecommendedNextBatchSize
NextSectionID | NextBatchNo | CreatedAt
```
- The `STATUS` line is plain language, first, so a supervisor can read the bottom row of `Digest` on a phone. The percentage is **formula-computed** from Tracker statuses (`Done + Validated + Cold` over total rows) — never agent-estimated (RUN-5 P6).

**Handoff record (per phase end, appended to `Handoff`):**
```
RunID | CheckpointID | CheckpointType=HANDOFF | FromPhase | ToPhase | CreatedAt
CompletedCount | BatchRange {a–b}
PendingCount + ItemIDs sized to headroom; if truncated "+N more, see Tracker Status=Ready, BatchNo>{b}"
Anomalies: {anything the next phase must know, including Layer 3 additions/repairs under Profile C; if none, "none"}
DecisionRequired: {none | description + required input}
```
- **Final Handoff = final report.** When `DoneDefinition` (RUN-3) is met, the last Handoff entry doubles as the run's final report: append three lines — goal met (yes/no against DoneDefinition), exception total, decisions made — then the **consolidated exception register** (one line per open escalated item: ItemID, trigger, gap, current state, rollback path per RUN-6), and request human acceptance. Acceptance includes explicitly clearing or rolling back each open escalation. No separate report format.

**Context pack assembly (per batch):**
```
1. Rule/playbook section {ID} text, verbatim
2. Tracker rows: Status=Ready AND BatchNo={N} (formula-driven)
3. Output schema for this step (column names + allowed values, EvidenceRef required)
4. Latest Digest entry
5. RunID + PlaybookVersion (so a stale session's output can be recognised and rejected)
```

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
- Agent reading full workbook / full tracker / rule tabs directly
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
- **Re-reading the full `Lessons` log mid-run** — write-only during runs; reads happen at phase transitions or on request
- **Agent-estimated progress percentages** — STATUS is formula-computed (RUN-8)

## RUN-12. When to escalate to multi-agent

Only when the single-agent version demonstrably fails: context overflow despite the patterns above, a genuine specialised-skill gap, or one unreliable phase poisoning the rest. Multi-agent buys context isolation at the price of coordination complexity — pay it only when single-agent is proven inadequate. A proven escalation target is an orchestration-agent architecture with reusable workers (Extract / Analyse / Draft / Review), a shared control service, and durable state plus evidence — the same state-as-memory principles, with the batch crank moved into an orchestrator (e.g. a Copilot Studio build). That is an escalation path, not a starting point.

---

# LAYER 3 — PLAYBOOK (`Playbook` tab)

Task-specific sections, added per model. Authoring rules:

- Playbook = numbered, self-contained sections (`PLAY-1`, `PLAY-2`, …). Each contains: purpose, inputs (which tracker fields), procedure, output schema reference, validation layers required (per RUN-5 P4), failure handling, and the section ID(s) it hands off to.
- **Phase taxonomy:** phases follow `Extract → Analyse → Draft → Review`. Validation binds to phase type: Extract phases validate completeness and schema fidelity against the source; Analyse phases validate calculation and reconciliation against goal-traced risks; Draft phases validate required content and format; Review phases run the independent verification pass (RUN-5 P7). Every binding names its `DoneDefinition` clause (RUN-5 P4).
- **EvidenceRef:** every output schema includes an `EvidenceRef` column recording the source pointer for each row (staged range, source file + record ID, or rule ID applied) — the audit trail that lets a reviewer verify any output without re-running the batch.
- Sections must make sense read in isolation — no "as mentioned above". Context packs quote exactly one section.
- If a section needs another section's content, restate it or reference by ID — never assume.
- Domain profiles (validation rules, materiality thresholds, classification policies, authorised-source lists) are defined here and referenced by ID from the procedure — they are playbook content, not runtime content.
- `PLAY-0` (recommended): run-start checklist — objective, scope, authorised sources, output location, and the autonomy-profile question (PROTO-3).

---

*End of document. Version: v1.4*

</details>

---

<details>
<summary><strong>OPTIONAL SIM MODULE — append to Runtime only when SIM is enabled</strong></summary>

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

</details>
