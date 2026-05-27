# Codebase Context-Engineering Bootstrap

A single, copy-paste prompt that turns any coding agent into a one-shot context-system scaffolder for *your* repository.

The whole project is one file: [codebase-context-bootstrap-prompt.md](codebase-context-bootstrap-prompt.md).

## What it does

Paste the prompt into your coding agent (Claude Code, Codex, Cursor, Gemini CLI, Aider, …) at the root of the repo you want to set up. The agent audits your stack and generates a **token-budgeted context system** adapted to your code:

- a small, always-read **routing `CLAUDE.md`** that points each task type at only the docs it needs (and names what to skip);
- a **`.claude/rules/`** behavior layer (Full mode);
- a gated, multi-document **`docs/`** split (architecture, per-boundary references, decision log);
- a **`docs/backlogs/`** planning system (plans, ADRs, research, debug logs).

It's idempotent (re-running merges instead of clobbering), fully reversible (only docs + config, no feature code), and asks you to pick a depth before writing anything.

### Lite vs. Full

- **Lite** (default, recommended for small/early repos) — `CLAUDE.md` + `docs/architecture.md` + `docs/decision-log.md` + a single plan template. The minimum that still routes context.
- **Full** — adds per-boundary docs, the `.claude/rules/` behavior layer, and the complete `docs/backlogs/` system (ADRs, priority buckets, research/debug dirs).

## Usage

1. Open your agent at the root of the target repo.
2. Copy everything between `=== BEGIN PROMPT ===` and `=== END PROMPT ===` in [codebase-context-bootstrap-prompt.md](codebase-context-bootstrap-prompt.md).
3. Send it as your first message.
4. The agent prints an audit summary, asks you to confirm the stack and choose Lite or Full, then generates the structure.

Run it on a clean branch and review the scaffold as a diff before committing.

## Why it works

LLM coding agents degrade as irrelevant context fills the window. This system front-loads a tiny always-read router that routes each task to only the documents it needs, gates heavy reference docs behind explicit triggers, and keeps planning and decisions as durable on-disk memory instead of re-derived chat.

## Optional enforcement (Claude Code only)

The generated structure relies on the model following its own doc-sync and safety rules. The companion `lean-context-kit` adds two hooks that enforce them deterministically — a `PreToolUse(Bash)` guard against destructive ops and a `Stop` hook that nudges when code changed but docs didn't. It's opt-in; the structure works without it. See the closing section of the prompt file for install details.
