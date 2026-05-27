# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A single-artifact repository. Its only content is [codebase-context-bootstrap-prompt.md](codebase-context-bootstrap-prompt.md) — a copy-paste prompt that, when handed to a coding agent, audits *that* agent's target repo and scaffolds a token-budgeted context system (a routing `CLAUDE.md`, a `.claude/rules/` behavior layer, a gated `docs/` split, and a `docs/backlogs/` planning system).

There is no code, no build, no test, and no lint step. There is nothing to run. Work here is editing prose.

## Structure of the artifact

The file has three layers, and edits must respect which layer they belong to:

1. **Framing prose** (top) — explains what the prompt is and how to use it. Edits to "how to use" go here.
2. **The prompt itself** — everything inside the fenced ` ``` ` block from `=== BEGIN PROMPT ===` to `=== END PROMPT ===`. This is the deliverable that gets pasted into another agent. It is organized as PHASE 0 (audit) → PHASE 1 (generate) → PHASE 2 (wire/verify) → PHASE 3 (optional enforcement). Sections tagged **[FULL]** are emitted only in the prompt's "Full" mode; untagged sections appear in both "Lite" and "Full".
3. **Notes for the person sharing this** (bottom) — distribution guidance (tool-name swaps, the companion `lean-context-kit`).

## Editing conventions

- The prompt is the product. When changing behavior, edit *inside* the BEGIN/END fence; the framing prose and notes only describe it. Keep all three layers consistent — a claim in the framing must match what the prompt actually instructs.
- The prompt itself describes the system it generates. Its core invariants (which you are also bound by if you ever run it): **Lite is the default** depth; `CLAUDE.md` stays under ~130 lines because it is loaded every turn; heavy reference docs sit behind a stub + trigger, never in the always-read path; ADRs are immutable (supersede, never rewrite); generation is idempotent (merge, never clobber an existing `CLAUDE.md`/`settings.json`/doc).
- `<your-gh-user>` is an intentional placeholder for the `lean-context-kit` repo owner. Leave it unless explicitly asked to fill it in.
- Preserve the `=== BEGIN PROMPT ===` / `=== END PROMPT ===` sentinels and the surrounding fence — downstream users copy by those markers.
