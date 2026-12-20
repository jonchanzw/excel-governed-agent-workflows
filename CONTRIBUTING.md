# Contributing

Thanks for helping improve this framework. A few ground rules before you start.

## What belongs where

- **Protocol (`PROTO-n`)** — orchestration rules: loop, autonomy profiles, brakes, precedence, gates.
- **Runtime (`RUN-n`)** — workbook mechanics: state, context packs, validation, retries, resume and optional governed memory.
- **Playbook (`PLAY-x`)** — domain content: calculations, classifications, business rules and Method authority.

Protocol and Runtime are separate blocks on `Governance`; PLAY sections sit on `Playbook`. Domain content must never inflate the runtime layer, and runtime mechanics must never leak into the protocol layer. If your contribution doesn't fit cleanly, open an issue before writing it.

## Structural vs. non-structural changes

The following are **load-bearing seams** and any change to them is structural:

- The three-layer separation
- Stable rule IDs (`PROTO-n` / `RUN-n` / `PLAY-x`)
- Machine-readable checkpoint formats (Digest, Handoff, ContextPack)
- The status state machine vocabulary
- Workbook-level table/range names and their fixed schemas

Structural changes require an issue first, with a rationale and a migration note. Non-structural changes (new playbook examples, clarifications, template additions, typo fixes) can go straight to a pull request.

## Rules for edits

- The setup flow is described in two places — README "Get set up" and `governed-excel-agent-setup.md` "How to use". Change both together, or make one link to the other.
- **Both setup files embed the guide and complete governed-memory module verbatim below their dividers.** When either `docs/governed-workflows-guide.md` or `docs/governed-memory.md` changes, regenerate BOTH setup files in the same commit — they must never drift. Rule changes apply to both; M365-only machinery (formula context packs, formula recall, formula-computed gates) belongs only in the M365 file's prompt, never in the neutral one.
- Memory integration points are `RunControl!MemoryEnabled`, the unified `Memory` table on conditional `Memory` (RUN-1), the setup opt-in and the module appended to the Runtime block on `Governance` when enabled. `Type = LESSON | THRESHOLD | FIX | INTERPRETATION`. Decision recall excludes LESSON records; the live LESSON and decision-category caps remain separate despite unified storage. The standalone MD is the adoption path for existing governed workbooks.
- Worksheets are human-navigation containers; workbook-level named tables/ranges are agent addresses. Never introduce worksheet-position dependencies or whole-worksheet reads of `Governance`, `State` or `Memory`. Independently appended tables occupy separate column regions; do not insert/delete whole worksheet rows or columns to make them expand.
- Reference rules by ID, never by paraphrase.
- Keep playbook sections self-contained — no "as mentioned above".
- Keep templates machine-readable: fixed fields, one row per entry.
- Never introduce hard-coded batch sizes or list caps; sizing is headroom-based (`RUN-5 P8`). The explicitly bounded memory-store category caps and per-batch decision-record cap are separate module invariants.
- When truncating any list in a template or example, always record what was cut.
- Keep documentation current-state only; no roadmap or future-plan sections.
- Check your change against the anti-pattern checklist (`RUN-11`) before submitting.

## Pull requests

- One concern per PR.
- Describe which layer(s) you touched and whether the change is structural.
- If you add a template, include a filled-in example.
