![EGAW v1.5 — Excel agents that stop where they should](docs/images/readme-hero.png)

# EGAW — Excel Governed Agent Workflows

**Governed, resumable long-running workflows in Excel agent mode. Attach one Markdown file — Copilot builds the workbook.**

[![Version](https://img.shields.io/badge/version-v1.5-blue.svg)](CHANGELOG.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Pages](https://img.shields.io/badge/pages-live-1d4ed8.svg)](https://jonchanzw.github.io/excel-governed-agent-workflows/)

The question is not whether Copilot can work in Excel. It is how much of a long run you can hand over without losing **state, context or control**. EGAW turns a blank workbook into a governed, resumable agent workflow — batch loop, bounded context packs, checkpoint digests, escalation brakes, explicit Method authority and optional governed memory — with human-only decision brakes and a final Handoff that requests human acceptance.

**[Open the M365 setup file](governed-excel-agent-setup.md)** · **[Download v1.5 ZIP](https://github.com/jonchanzw/excel-governed-agent-workflows/archive/refs/tags/v1.5.zip)** · **[Landing page](https://jonchanzw.github.io/excel-governed-agent-workflows/)**

> **Plain Markdown, no add-in, no installer.** EGAW adds no external server or service of its own. For Microsoft 365 runs, workbook processing uses Microsoft 365 Copilot, subject to normal Copilot processing and your tenant’s settings and policies. Read every rule before you attach it.

## Quick answer: which file do you need?

Most people need **one file**. Setup builds the worksheets and named tables for you and presents **one consolidated plan** for your review before writing anything.

| Your situation | File to attach | Notes |
|---|---|---|
| **Microsoft 365 Copilot agent mode** (recommended) | [`governed-excel-agent-setup.md`](governed-excel-agent-setup.md) | Builds the five core worksheets, named state tables, governance blocks and your starting playbook. |
| **Adopting into an existing workbook** | [`governed-excel-agent-setup.md`](governed-excel-agent-setup.md) + say **`existing workbook`** | Inventories your tabs first; never renames or restructures user tabs; asks on name conflicts. |
| **Only adding memory to an existing EGAW workbook** | [`docs/governed-memory.md`](docs/governed-memory.md) | Standalone unified `Memory` module; includes v1.4 SIM Lessons migration rules. |
| **Non-M365 platform** | [`governed-excel-agent-setup-neutral.md`](governed-excel-agent-setup-neutral.md) | Same rules with manual fallbacks. **Untested on non-M365 platforms** — treat as a starting point, not a verified path. |

**Prerequisites (M365):** a Microsoft 365 Copilot licence with agent mode (“Edit with Copilot”) enabled, the workbook stored on **OneDrive or SharePoint** (required by this framework’s M365 setup), and a tenant admin who permits the relevant Copilot access. Prefer manual setup? The worksheet/table map is in **RUN-1/RUN-2/RUN-3** of the [guide](docs/governed-workflows-guide.md).

## Set up in one prompt

1. Open a blank (or existing) workbook on OneDrive/SharePoint in **Copilot agent mode**.
2. **Attach** `governed-excel-agent-setup.md` (download from the [v1.5 package](https://github.com/jonchanzw/excel-governed-agent-workflows/archive/refs/tags/v1.5.zip) or via the file’s **Download raw file** button on GitHub).
3. Send:
   > **Run the setup in the attached file. My objective: [the outcome you need, one sentence].**

   Add **`existing workbook`** to keep your tabs untouched, or **`enable memory`** for optional governed memory. If you do not specify memory upfront, the agent asks **“Enable governed memory? Yes or No (default No).”** once.

## The workflow at a glance

**How the loop runs:** each batch reads a bounded ContextPack, executes the quoted PLAY section, writes all Output rows before Tracker statuses flip, appends a Digest, then decides per item (`PROTO-2`, `RUN-6`). B/C loop autonomously only with goal-traced Layer 3 validation and identical brakes; decision triggers halt every profile for a person, while execution triggers under B/C mark the item `Escalated` and continue. Only a human resolves items out of `Escalated` (`RUN-4`); recovery reads workbook state, not chat history (`RUN-6`).

**[Open the full-size architecture chart](docs/images/architecture.png)** for the PROTO map, recovery paths and memory prompt-refinement boundaries. Lower panels on the chart are separate reference flows, not extra steps after handoff.

[![Architecture chart: PROTO-1–9 closed batch loop, handoff decisions, recovery paths and memory boundaries](docs/images/architecture.png)](docs/images/architecture.png)

## What EGAW governs

Judge an agent framework by what it refuses to do. (Bracketed IDs are the guide’s stable rule references.)

| Job in a long run | What the workbook holds | What comes back | Where it has to stop |
|---|---|---|---|
| **Starting** | Confirmed one-sentence `DoneDefinition` | One plan: objective, data map, layout, draft PLAY-0 + first phase | Before build — and the agent never edits its own `DoneDefinition` (`RUN-3`) |
| **Context per batch** | `ContextPack`: one verbatim rule section + Ready rows + output schema + latest Digest | Only this batch’s bounded slice | Rule content comes only through ContextPack; never whole worksheets or direct `Governance`/`Playbook` reads (`RUN-1`, `RUN-5 P1`) |
| **Saving work** | `Output` rows and fixed-vocabulary `Tracker` statuses | Outputs written **first**, then statuses flip | Interruption is a checkpoint; recovery uses workbook state, not chat history (`RUN-4`, `RUN-6`) |
| **Context limits** | Runtime-computed batch sizes sized to live headroom | Small batches that finish; digest of duration, failure mode and next batch size | Hard-coded sizes are barred; truncation always records what was cut (`RUN-5 P8`) |
| **Brakes** | `Attempts` count and execution- vs decision-class triggers | Mechanical failures return as mini-batches; B/C marks execution-class items `Escalated` and continues | A halts and waits. Full halt on decision triggers, >20% of a batch escalated or the same `ErrorCode` three times in a run (`PROTO-4`, `RUN-7`) |
| **Closing** | `Handoff` with exception counts and rollback paths | Final Handoff + consolidated exception register (+ decision register if memory is on) | Human clears or rolls back open items before acceptance (`RUN-8`) |

![Illustrative v1.5 workbook layout showing RunControl, Tracker, a SOURCE_UNREACHABLE stop and a Digest checkpoint](docs/images/state-preview.png)

*Illustrative v1.5 layout rendered from the shipped table schemas using the reconciliation scenario below — it shows structure, not a live Copilot screen capture.*

## How a run works

You supervise from short summaries — digest entries and decision requests are short enough to read on a phone (`PROTO-7`).

1. **One consolidated plan review:** goal contract (`DoneDefinition`), data mapping, tailored worksheet/table layout, and a draft starting playbook with goal-traced validation.
2. **Pick an autonomy profile in plain language:** all three share one automation engine (self-verification, retries, per-item escalation) — they differ only in reporting cadence and gate frequency:

   | Profile | Behaviour | Best for |
   |---|---|---|
   | **A – Guided** | Approves each batch with you first; every escalation halts | New playbooks, sensitive runs |
   | **B – Rolling** *(default)* | Loops autonomously, posts digest entries; problem items are parked without stopping the run | Well-checked recurring work |
   | **C – Hands-off** | Runs to phase end, applies and strengthens goal-traced validation unattended, reports once at the end | Mature workflows with proven checks |

   *Brakes never loosen:* decision-class escalation triggers fire identically under every profile. Unattended profiles require at least one goal-traced Layer 3 validation layer — without one, the run behaves as Guided regardless of the declared profile (`PROTO-3`).

3. **Say “start the run”:** `READ ContextPack + latest Digest → EXECUTE per PLAY → WRITE Output rows → flip Tracker statuses → append Digest → DECIDE continue/stop/escalate` (`PROTO-2`). Track `% complete` in the latest `Digest` `STATUS` line.
4. **Resume — or start a new session cleanly:** recovery runs from workbook state alone. The optional three-line halt `ResumeNote` (`IN FLIGHT | PAUSED | NEXT`) helps orientation but is never required (`RUN-6`). At phase end, a **new chat session** starts with only the latest `Handoff` and a fresh `ContextPack` (`RUN-5 P3`).
   In the subledger example, a person restores the source and resolves the item out of `Escalated` (to `In Progress` or `Done`, `RUN-4`), and the run resumes at batch 4. The 75 rows from batches 1–3 remain in `Output`; recovery uses `RunControl`, `Tracker` and the latest `Digest`, not chat history or `ResumeNote`.

5. **Finish with an exception register:** the final Handoff lists open exceptions with rollback paths. You clear or roll back each one before accepting; request `StateExport` for a values-only Markdown or CSV snapshot (`RUN-6`, `RUN-8`).

## Capability reference

| Capability | What it enforces |
|---|---|
| **Method authority** (v1.5) | PLAY sections label Required controls, bounded Agent choice and evidence-gated Default-method fallbacks. Unlabelled text grants no discretion; novel methods escalate. |
| **Governed memory** (v1.5, off by default) | One unified `Memory` table (`LESSON` + three decision types). Exact-keyword recall uses decision types only — lessons and superseded playbook versions are excluded. 20 live LESSON + 20 live decision-type caps archive overflow to `ColdMemory`. |
| **No phantom data** | Attached files are staged on first access before links expire; `FILE_EXPIRED` / `SOURCE_UNREACHABLE` escalate; blank pivot/Data Model reads trigger a source-access ladder, never “zero”. |
| **Five core tabs, separate tables** | `Governance`, `Playbook`, `State`, `ContextPack`, `Output` are human navigation; named tables are agent addresses. Conditional `Staging`, `Memory`, `Cold` appear only when needed. |

## Lessons and decisions: what happens when errors appear

Optional governed memory is **off by default**. Its job is to preserve why a playbook rule changed and why an authorised decision or fix was made, so the reasoning survives the chat. It is **not a guarantee of self-improvement**, and EGAW does **not** monitor model versions or detect a model upgrade by itself. Without memory enabled, the validation, retry, repair and escalation rules below still apply.

| Failure signal | First response under the framework | What Memory records, when enabled |
|---|---|---|
| **Malformed output** fails strict schema or allowed-value checks | Failed rows and error codes return as a mini-batch for self-correction. `Attempts` tracks the retry budget; `Attempts ≥ 2` follows RUN-7. | Nothing by itself — routine execution errors are not Memory entries. |
| **Plausible but wrong content** passes format checks | A separate verification pass compares flagged outputs against source and re-does only the flagged rows (`RUN-5 P7`). Format checks alone cannot prove correctness. | Nothing by itself unless a Layer 3 edit or authorised non-obvious fix actually results. |
| **The validation layer itself breaks** — for example, a source column moves, a formula breaks or the range stops covering the batch | The repair ladder gets **one cycle**: diagnose, reconfigure while protecting the same named risk and `DoneDefinition`, then re-prove on the current batch before advancing. A second structural failure escalates (`RUN-5 P4`). | A `LESSON` entry for the actual Layer 3 repair or hardening edit, with rationale, expected effect, observed effect (including misses/regressions) and validation conditions. |
| **A fix or method is novel, changes interpretation or would weaken a check** | It escalates as a decision-class issue (`RUN-7`). Fixes are never authorised by loosening criteria until they pass. | A `FIX`, `THRESHOLD` or `INTERPRETATION` record **only after** current PLAY or human `RUN-7` authority completes, with `EvidenceRef`. Unapproved fixes are never recorded. |

**How later batches use it:** `LESSON` records are for phase transitions or explicit review and are excluded from batch recall. Decision records are recalled only by exact keywords from `Memory` and `ColdMemory`, at `P8`-bounded size and excluding superseded `PlaybookVersion` entries. Current `PLAY` always wins over recalled Memory; conflicting entries lose and escalate. Memory is a record of validated authority and outcomes, not a licence to self-modify rules.

[Read the full governed-memory module and its explicit limits](docs/governed-memory.md)

## Trade-offs and hard limits

- **The trade-off:** setup adds one upfront plan review, and ambiguous instructions stop for a human instead of being guessed. That costs a round trip and prevents unchecked assumptions entering the model.
- **The trade-off:** format and schema checks catch malformed rows, not wrong-but-well-formed judgement. Judgement-heavy steps need the separate verification pass (`RUN-5 P7`).
- **Hard limit:** agent runs have **action/time caps**, and licence, metering and context limits vary by tenant and change over time (`RUN-9`).
- **Source policy:** external data must arrive through an explicitly authorised and tested path — Power Query, a scheduled flow, a database connector or a staged extract. The agent must not assume direct external-source access (`RUN-5 P10`). **PivotTables connected to external models, PowerPivot/Data Model and connection-only Power Queries are not agent-readable**; extracting them is staged work, not a live read (`RUN-5 P12`).
- **The trade-off:** governed-memory recall is deliberately simple — exact keywords plus recency, no semantic ranking or autonomous authority transfer.

> **Validation status (as published for v1.5):** passed static documentation-integrity checks, setup embed checks, file checksum comparisons and visual diagram inspection. **These checks do not constitute live Excel runtime testing.** Non-M365 platforms are untested. Verify in your own environment before live close or reporting use.

## If you need X, go to Y

| If you need | Go to | Why |
|---|---|---|
| The complete guide text | [`docs/governed-workflows-guide.md`](docs/governed-workflows-guide.md) | Canonical guide embedded verbatim in both setup files |
| The three-layer contract | Protocol block on `Governance` (`PROTO-n`) · Runtime block on `Governance` (`RUN-n`) · `Playbook` (`PLAY-x`) | Objective/brakes vs workbook state machinery vs domain rules; rule IDs are the load-bearing seam |
| Checkpoint and schema formats | [`templates/`](templates/) | ContextPack, Digest entry, Handoff record and Tracker/RunControl schemas |
| An end-to-end run to picture the loop | [`examples/play-0-run-start.md`](examples/play-0-run-start.md) · [`examples/worked-example-reconciliation.md`](examples/worked-example-reconciliation.md) | Filled run-start checklist and three-way reconciliation. **Retained v1.3-era run records** — physical tab names predate v1.5 |
| The architecture diagram (full size) | [`docs/images/architecture.png`](docs/images/architecture.png) | PROTO-1–9 closed loop, handoffs, recovery and memory boundaries |
| Common setup failures | [Full troubleshooting table](governed-excel-agent-setup.md) | Agent treats file as reference only → paste the prompt block as your message with the file attached; `ContextPack` formula failures after two attempts → use the `RUN-5 P1` manual-assembly escape hatch |

## Frequently asked questions

**Is EGAW an add-in?** No — plain Markdown setup instructions you attach to Excel’s Copilot agent mode. Nothing installs into your workbook or tenant.

**What is the difference between a prompt and this framework?** A prompt is retyped and drifts. EGAW writes the method, sources, conventions, state schema, validation layers and stopping rules down once — so run two has the same shape and control gates as run one.

**Does memory run automatically?** No. `MemoryEnabled` defaults to `FALSE` and setup asks once unless you specify upfront. Lessons are written for audit and hardening — they are never recalled into a running batch.

## Repository contents

```text
governed-excel-agent-setup.md         The headline: one attachment builds the whole workbook (M365)
governed-excel-agent-setup-neutral.md Platform-neutral variant: manual fallbacks, untested environments
docs/index.html                       GitHub Pages landing page source
docs/governed-workflows-guide.md      Canonical guide text (embedded verbatim in both setup files)
docs/governed-memory.md               Standalone unified governed-memory add-on for existing workbooks
docs/images/                          Hero banner, illustrative state mockup, OG cover and architecture diagram
examples/                             Filled-in playbook + a complete v1.3-era worked run
templates/                            Machine-readable templates (digest, handoff, context pack, tracker schema)
.github/                              Issue and pull request templates
```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). In short: playbooks and prompt patterns are welcome additions; changes to rule IDs, the state machine, named-table schemas or checkpoint formats are structural and need an issue first.

## License

[MIT](LICENSE)
