# Governed Long-Running Workflows in Excel Agent Mode

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-v1.5-blue.svg)](CHANGELOG.md)

**Attach one file. Copilot agent mode builds the whole governed-workflow workbook for you.**

![Framework architecture — human supervisor, one-file setup, three layers, named-table state, batch loop, brakes, consolidated close](docs/images/architecture.png)

This repo turns a blank Excel workbook into a governed, resumable, long-running agentic workflow — batch loop, autonomy profiles, escalation brakes, checkpoint logs and optional governed memory — without you assembling the workbook by hand.

## Before you start (prerequisites)

- A **Microsoft 365 Copilot licence** with agent mode ("Edit with Copilot") enabled
- The workbook stored on **OneDrive or SharePoint** (agent mode doesn't work on local files)
- Your tenant admin **hasn't disabled** agent mode (if "Edit with Copilot" isn't visible, check with IT first)

**Privacy:** everything runs inside your own Microsoft 365 tenant — no data leaves your environment beyond normal Copilot processing.

## Get set up in one prompt

1. Create a blank workbook on **OneDrive/SharePoint** — or open an **existing workbook** you want to adopt the framework into — and open **Copilot agent mode** ("Edit with Copilot").
2. **Attach one file:** [`governed-excel-agent-setup.md`](governed-excel-agent-setup.md) — it contains the setup prompt, full governance guide and optional governed-memory module. (Not on M365? Use [`governed-excel-agent-setup-neutral.md`](governed-excel-agent-setup-neutral.md) — manual fallbacks, untested-environment claims.)
3. Send with: **"Run the setup in the attached file. My objective: [the outcome you need, one sentence]."** Add **"existing workbook"** to keep your tabs untouched or **"enable memory"** for optional governed memory. If you do not specify upfront, the agent asks **"Enable governed memory? Yes or No (default No)."**

The agent presents one consolidated plan — restated outcome, goal contract (`DoneDefinition`), data mapping, tailored worksheet/table layout, and a draft starting playbook with goal-traced validation — for a single review, then builds: governance blocks, named state tables, status validation, formula-driven context packs, and a seeded run record. (Prefer manual setup? The map is in **RUN-1/RUN-2/RUN-3** of the guide.)

<!-- Screenshots: add docs/screenshots/after-setup.png (the built five-core-worksheet workbook) and docs/screenshots/mid-run-digest.png (a Digest entry mid-run) after your first real run, then uncomment:
![The built workbook](docs/screenshots/after-setup.png)
![A batch digest mid-run](docs/screenshots/mid-run-digest.png)
-->

## See a real run

New here? Start with the worked example — a complete three-way reconciliation run, from PLAY-0 checklist to Digest entries, a mid-run systemic failure, and the phase-end Handoff. These examples are retained as v1.3-era run records; their physical tab names predate the v1.5 named-table layout.

- [`examples/play-0-run-start.md`](examples/play-0-run-start.md) — a filled-in run-start checklist
- [`examples/worked-example-reconciliation.md`](examples/worked-example-reconciliation.md) — the full run, end to end

## What you get

- **State-as-memory architecture** — the workbook holds all state; each agent session holds only the current batch. Restarting from workbook state always beats hoping a long conversation remembers.
- **Five core worksheets, named-table navigation** — `Governance`, `Playbook`, `State`, `ContextPack` and `Output` simplify human navigation without merging logical layers or state schemas. Conditional `Staging`, `Memory` and `Cold` worksheets appear only when needed (`RUN-1`).
- **Resume safety** — outputs are written before statuses flip; any interruption is a checkpoint, not a failure. A bounded ResumeNote helps orientation but is never required for recovery (`RUN-6`, `RUN-8`).
- **Bounded context** — per-batch context packs and fixed-format digests; batch sizes computed from live headroom, never hard-coded (`RUN-5 P1/P8`).
- **Human control** — fixed status state machine, retry budgets, and decision-class escalation triggers that no autonomy profile can loosen (`PROTO-3`, `RUN-7`).
- **Goal-traced work only** — every agent action, validation layer, repair and captured entry must trace to the goal contract; generic diagnostics and capture slop are anti-patterns (`PROTO-8`, `PROTO-9`, `RUN-5 P4`).
- **Hands-free with brakes** — one automation engine across all profiles: unattended verification, retries, per-item escalation with the run continuing, and mid-run validation repair — consolidated into a single end-of-run exception register with per-item rollback (`PROTO-4`, `RUN-6`, `RUN-7`).
- **Explicit Method authority** — PLAY sections can distinguish Required controls, bounded Agent choice and evidence-gated Default-method fallbacks. Novel methods and semantic changes still escalate; unlabelled instructions gain no extra discretion (Layer 3).
- **Optional governed memory** — embedded in both setup files and enabled with **"enable memory"**. One unified `Memory` table stores `LESSON | THRESHOLD | FIX | INTERPRETATION` records. Bounded exact-keyword recall uses decision types only, Lessons retain their write-only mid-run boundary, and the final Handoff gains a decision register. Existing workbooks can adopt [`docs/governed-memory.md`](docs/governed-memory.md). Off by default.
- **Portable final state on request** — `StateExport` emits values-only Markdown tables (CSV on request) containing the state manifest, final Handoff and Memory when memory is enabled (`RUN-6`).
- **No phantom data** — expired attachments and unreachable sources escalate (`FILE_EXPIRED` / `SOURCE_UNREACHABLE`); blank reads of pivots, Data Model content, or connection-only queries trigger a source-access ladder, never an "empty data" assumption (`RUN-5 P9/P10/P12`).

## What this won't do (limitations)

- Agent runs have **action/time caps** — long batches checkpoint mid-way and resume; no batch is guaranteed to complete in one run.
- **Licence, metering, and context limits vary by tenant** and change over time — re-verify before sizing batches (`RUN-9`).
- **Judgement-heavy steps still need verification** — format checks can't catch wrong-but-well-formed output; use the independent verification pass (`RUN-5 P7`).
- The agent **cannot fetch external data itself** — sources must arrive via Power Query, a scheduled flow, or a staged extract (`RUN-5 P10`).
- **Pivots, PowerPivot/Data Model, and connection-only queries are not agent-readable** — extraction is possible via the source-access ladder, but it's staged work, not a live read (`RUN-5 P12`).
- **Unattended profiles require goal-traced validation** — without at least one validation layer tied to your `DoneDefinition`, the agent runs in Guided mode regardless of the declared profile (`PROTO-3`).
- **Memory recall is deliberately simple** — exact keywords plus recency, bounded slices and current-PLAY precedence; no semantic ranking or autonomous authority transfer.
- **Non-M365 platforms are untested** — the neutral setup file uses manual fallbacks throughout; treat it as a starting point, not a verified path.

## The three layers

| Layer | Lives in | Contains |
|---|---|---|
| **Protocol** (`PROTO-n`) | Protocol block on `Governance` | Objective, autonomy profile, batch loop, brakes, approval gates, stop conditions |
| **Runtime** (`RUN-n`) | Runtime block on `Governance` | Workbook state, context packs, status state machine, validation, retries, resume safety; optional governed-memory module |
| **Playbook** (`PLAY-x`) | `Playbook` worksheet | Domain calculations, classifications, business rules and Method authority — added per model |

Worksheets are human-navigation containers; workbook-level table/range names are agent addresses. Rule IDs are stable: playbooks and prompts reference rules by ID, never by paraphrase. The three-layer separation, machine-readable checkpoint formats and stable IDs are load-bearing seams — treat changes to them as structural decisions.

## After setup runs

1. You review **one consolidated plan** — goal contract (a one-sentence `DoneDefinition`), worksheet/table layout, and draft starting playbook (PLAY-0 + first phase, with goal-traced validation).
2. At the end of setup the agent asks you to choose an autonomy profile in plain language (per `PROTO-3`) and records it. All three share the same automation engine — self-verification, retries, per-item escalation — and differ only in reporting cadence:
   - **A – Guided:** approves each batch with you first; every escalation halts
   - **B – Rolling** (default): loops autonomously, posts digest entries; problem items are parked without stopping the run
   - **C – Hands-off:** runs to phase end, repairs and strengthens validation unattended, reports once at the end
3. Say **"start the run"** — the batch loop turns itself until a brake fires or the goal is met. Progress is always visible as the `% complete` STATUS line in the latest `Digest` table entry on `State`. Supervise from anywhere — digest entries and decision requests are short enough for a phone (`PROTO-7`).
4. **At the finish**, the final Handoff on `State` presents the goal-met assessment plus one consolidated exception register — every parked item with its rollback path. Memory-enabled runs also include the decision register. You clear or roll back each exception before accepting; request `StateExport` if you want a portable values-only copy.

## Common issues

| Symptom | Fix |
|---|---|
| Agent treats the setup file as reference, not instructions | Paste the prompt block as your message text, file still attached |
| Worksheets created but rule text missing | Ask for one block at a time: "populate the Protocol block on Governance only" |
| ContextPack or recall formulas fail during setup | Use the RUN-5 P1 manual-assembly escape hatch after two attempts; do not block the build |
| "Edit with Copilot" not visible | Check prerequisites above — licence, OneDrive/SharePoint storage, tenant setting |

Full troubleshooting table: [`governed-excel-agent-setup.md`](governed-excel-agent-setup.md).

## Repository contents

```text
governed-excel-agent-setup.md         The headline: one attachment builds the whole workbook (M365)
governed-excel-agent-setup-neutral.md Platform-neutral variant: manual fallbacks, untested environments
docs/governed-workflows-guide.md      Canonical guide text (embedded verbatim in both setup files)
docs/governed-memory.md               Standalone unified governed-memory add-on for existing workbooks
docs/images/architecture.png          Framework architecture diagram (v1.5)
examples/                             Filled-in playbook + a complete v1.3-era worked run
templates/                            Machine-readable templates (digest, handoff, context pack, tracker schema)
.github/                              Issue and pull request templates
```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). In short: playbooks and prompt patterns are welcome additions; changes to rule IDs, the state machine, named-table schemas or checkpoint formats are structural and need an issue first.

## License

[MIT](LICENSE)
