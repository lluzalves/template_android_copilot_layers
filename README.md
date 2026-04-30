# Copilot Android Project Template — README

A drop-in starter template for configuring GitHub Copilot correctly in any Android project.

## Files in this template

| File | Where to place it | Auto-loaded by Copilot? | What to do |
|---|---|---|---|
| `.copilotignore` | Project root | N/A | Uncomment the locale dirs, asset paths, and extra module build dirs that match your project. The KSP and build output lines work for every Android project as-is. |
| `copilot-instructions.md` | `.github/copilot-instructions.md` | **Yes — every session** | Fill in the placeholders (`<Your App Name>`, stack versions, DI annotation, key files). Keep it under 100 lines. |
| `AGENTS.md` | Project root | **No** — on-demand only | Fill in the package map, architecture rules, destinations, and design tokens. Keep it under 250 lines. |

> **Important:** `AGENTS.md` is **not** natively auto-loaded by the GitHub Copilot IDE plugin. It is a community convention used by other agentic AI frameworks (OpenAI Codex agents, Claude Projects, etc.). For Copilot to read it, you must either attach it explicitly in chat (`#file:AGENTS.md`), or let a fetch rule trigger it — the template `copilot-instructions.md` already includes `AGENTS.md` under *"Full reference docs (open on-demand)"* for exactly this reason.

## Setup steps

1. Copy the three files to their target locations.
2. Fill in all `<!-- placeholder -->` comments.
3. Move any heavy docs (integration guides, changelogs) to `docs/guides/` and `docs/history/` — both are already excluded in the template `.copilotignore`.
4. **Write your non-negotiable rules.** Each rule should map to a real architectural violation you want to prevent. Aim for 8–10 max. More than that and the model treats the list as background noise rather than hard constraints.
5. **Add canonical patterns beyond the UiState example.** Navigation callbacks, DAO query shapes, error handling chains — show the model exactly how you write those, not just what to avoid.
6. **Fill in the `IF/THEN` mandatory fetch directives** in both `copilot-instructions.md` and `AGENTS.md` — these are the routing rules that tell Copilot exactly when to open each reference doc. Don't skip this; it replaces model guesswork with deterministic behaviour.
7. If you have a large bundled data set (JSON files, etc.), create a `scripts/query_<data>.py` search script and add the "do not read directly" rule to the fetch directives.
8. If you have a translation pipeline, add a `scripts/translate_<data>.py` script and a fetch rule pointing to it.
9. Keep your changelog as a lean index (`docs/history/CHANGELOG.md` → `phases/*.md`). Add a fetch rule: `IF asked about previous decisions → read CHANGELOG.md first, then fetch the relevant phase file.`
10. Fill in the KSP generated code conventions table in `AGENTS.md`.
11. Restart Android Studio.
12. Check `idea.log` for remaining EDT freeze entries (search for `ms to grab EDT`).

## Sizing guidelines

| File | Max size | Why |
|---|---|---|
| `copilot-instructions.md` | 100 lines | Loaded on every session — keep it tight |
| `AGENTS.md` | 250 lines | Same — index only, link to heavy docs |
| Individual screen `.kt` files | ~400 lines | Large files increase per-file token cost |
| Individual ViewModel `.kt` files | ~300 lines | Same |

## What this template solves

This template addresses two problems that look different but share the same root cause — **Copilot doesn't know your project:**

**Performance** — `.copilotignore` + lean instruction files + fetch rules stop Copilot from loading what it doesn't need, and retrieve only what it does at the moment it's needed.

**Code quality** — non-negotiable rules + canonical patterns + the tiered interaction protocol stop Copilot from guessing your architecture and prevent code from being written before the approach is confirmed.

## How the five layers work at runtime

```
Runtime role 1 — Always-active context  (Layers 1 + 2)
  .copilotignore + .github/copilot-instructions.md
  → Ignore policy : what never enters the context window
  → Rules         : non-negotiable constraints
  → Patterns      : canonical examples (UiState, ViewModel, navigation callbacks)
  → Routing       : fetch triggers (IF/THEN → on-demand)

Runtime role 2 — On-demand retrieval  (Layer 3)
  Fetch rules + manual #file: references
  → Pulls specific docs or files into context only when a task needs them

Runtime role 3 — Scripts & repeatable tasks  (Layer 4)
  scripts/*.py + fetch rules pointing to them
  → Batch operations: translate, query datasets, check gaps
  → Copilot calls these via terminal and acts on the output

Runtime role 4 — Autonomous pipelines  (Layer 5)
  Agent mode
  → Multi-step tasks: translate → verify → report
  → Copilot proposes each command, you approve, it reads the output and continues

Governing all roles — The interaction protocol
  → New feature / migration → full confirm before any code
  → Bug fix ≤ 3 files → restate + confirm
  → Single-line fix → just do it
```

Roles 1–2 address performance. Roles 3–4 address scalability. The interaction protocol and the rules/patterns in role 1 address code quality.

## Habits that matter as much as the files

**Start a new chat between tasks.** Every session accumulates context — messages, file reads, tool results. By task three in the same session, the model is carrying irrelevant history. Close the chat when a task is done and open a fresh one. One task per session.

**Chat modes don't work in Android Studio.** Chat mode `.chatmode.md` files are a VS Code Copilot feature. In JetBrains, the equivalent is a script in `scripts/` plus a fetch rule that tells Copilot when to call it. Same outcome, different mechanism.

## What `.copilotignore` does and doesn't do

**Does:** Excludes files from passive startup indexing — Copilot won't carry them into the context window on every session.

**Doesn't:** Block Copilot from reading any file on-demand when a task requires it. Copilot can still open, read, and edit any ignored file via tool calls.

## For more detail

See the full guide: `docs/articles/how-to-set-up-copilot-for-android-projects.md`




