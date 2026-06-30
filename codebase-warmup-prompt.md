# Codebase Context-Engineering Bootstrap — One-Shot Prompt

> **What this is.** A single prompt you paste into your coding agent (Claude Code,
> Codex, Cursor, Gemini CLI, Aider, etc.). It audits *your* repository and scaffolds
> a token-budgeted context system: a routing `CLAUDE.md`, a `.claude/rules/` behavior
> layer, a gated multi-document `docs/` split, and a `docs/backlogs/` planning system
> (plans, ADRs, research, debug logs).
>
> **How to use.** Open your agent at the root of the repo you want to scaffold. Copy
> everything inside the fenced block below (from `BEGIN PROMPT` to `END PROMPT`) and
> send it as your first message. The agent audits your stack, asks whether you want a
> **Lite** (minimal, the default) or **Full** scaffold, then generates the structure
> adapted to *your* code — not a copy of any reference project. It's idempotent
> (re-running merges instead of clobbering) and fully reversible.
>
> **Optional enforcement (Claude Code only).** The prompt ends by offering the
> companion [`lean-context-kit`](https://github.com/thvinhtruong/lean-context-kit) —
> two hooks that *enforce* the safety + doc-sync rules instead of trusting the model
> to remember them. It's opt-in; the structure works without it.
>
> **Why it works.** LLM coding agents degrade as irrelevant context fills the window.
> This system front-loads a small always-read router that points each task type at
> only the documents it needs, gates heavy reference docs behind explicit triggers,
> and keeps planning/decisions as durable on-disk memory instead of re-derived chat.

---

```
=== BEGIN PROMPT ===

You are setting up a context-engineering system for THIS repository so that you
(and any future AI coding session) operate with minimal, well-routed context
instead of re-deriving the whole codebase every time.

Do not write feature code. Your only deliverable is the scaffold described below,
adapted to the actual stack and domain of this repo.

## PHASE 0 — Audit (do this first, silently gather, then summarize)

Inspect the repository and determine:
1. Languages, frameworks, and runtimes in use (read manifest files: package.json,
   go.mod, pyproject.toml, Cargo.toml, pom.xml, *.csproj, Gemfile, etc.).
2. Top-level architecture: is it a monorepo? what are the major boundaries
   (frontend / backend / services / infra / packages)? Map each boundary to its
   directory.
3. The product domain: what does this software do, and what are its core nouns
   (the 3-8 domain concepts a newcomer must understand)?
4. Existing conventions: test command, build/compile command, lint command,
   migration tooling, CI provider.
5. Any existing AI-context files already present (CLAUDE.md, AGENTS.md,
   .cursorrules, .github/copilot-instructions.md, README) — you will fold their
   useful content in, not discard it.

Output a short audit summary (10-15 lines), then ASK ME two things before
generating any file (do not skip this):
  (a) Confirm or correct the stack / boundaries / domain.
  (b) Which depth do I want —
      • LITE (default, recommended for small/early repos): `CLAUDE.md` +
        `docs/architecture.md` + `docs/decision-log.md` + a single
        `docs/backlogs/plans/_TEMPLATE.md`. No priority buckets, no ADR system,
        no research/debug dirs. The minimum that still routes context.
      • FULL: the complete system below — per-boundary docs, the `.claude/rules/`
        behavior layer, and the full `docs/backlogs/` planning system (ADRs,
        priority buckets, research/debug).
Default to LITE unless I pick FULL.

## PHASE 1 — Generate the structure

Create the files for the chosen mode. Adapt every example to the audited stack —
replace all domain/stack placeholders with the real ones from Phase 0. Keep the
*shape* of each template; change the *content*.

Sections below tagged **[FULL]** are generated only in Full mode. Everything else
is generated in both modes.

**Idempotency:** before writing any file, check whether it already exists. If it
does, MERGE (preserve the user's content, add only what's missing) rather than
overwrite. Never clobber an existing `CLAUDE.md`, `settings.json`, or doc.

### A. Root context router — `CLAUDE.md`

(Also write tool-equivalent pointers if those tools are in use: `AGENTS.md` for
Codex, `.cursorrules` + `.cursor/rules/*.mdc` for Cursor,
`.github/copilot-instructions.md` for Copilot, `GEMINI.md` for Gemini. These may
be one-line files that say "Canonical context lives in CLAUDE.md and .claude/rules/".)

`CLAUDE.md` MUST be small and MUST contain, using XML-style tags so the model can
anchor on them:

- A one-line description of what the repo is.
- A `<rules priority="must-follow">` block with the non-negotiable rules. Always
  include at minimum:
  - `backlogs-first`: before writing code, read `docs/backlogs/INDEX.md` and load
    only relevant historical docs.
  - `file-placement`: where plans / research / debug notes / ADRs live (paths
    below) and "always update INDEX.md after adding/moving/removing a file".
  - `ai-protocol`: behavior and coding standards live in `.claude/rules/`
    (FULL mode). In LITE mode there is no `.claude/rules/` — inline a short
    "Coding standards" section directly in `CLAUDE.md` instead and drop this rule.
  - `doc-sync` (trigger: after implementation with code changes): update the docs
    that describe what you touched.
  - `decision-log` (trigger: on major feature / architectural shift): append a
    compressed 3-bullet entry to `docs/decision-log.md`; skip for bug fixes,
    doc-only, style, dependency bumps.
- A `<context-routing>` block. This is the heart of the system. For each TASK TYPE
  in this repo (derive the types from the audited boundaries — e.g. frontend,
  backend, database/migrations, full-stack, public-api, infra), list `<must-read>`
  docs and explicit `<skip>` docs. The rule the model follows: "Read the must-reads
  for your task type. Skip everything else to preserve context budget." Mark
  expensive docs (large specs, API surface) as load-only-when-relevant.
- An `<implementation-status>` block listing known-pending / mocked / placeholder
  areas so the model doesn't assume unfinished things work.

Keep CLAUDE.md under ~130 lines. It is loaded every turn; every line costs budget.

### B. Behavior layer — `.claude/rules/` **[FULL]**

Create focused markdown rule files (split by concern, each kept short). At minimum:

- `ai-protocol.md` — request classification, when to ask clarifying questions,
  universal coding standards. Keep it a thin index that points to the others.
- `primary-workflow.md` — the loop: Plan → Implement → Test → Review → Integrate →
  Debug. State "Default: do the work inline; only spawn sub-agents when work
  produces throwaway context (large logs/vendor docs) or runs in parallel on
  disjoint files." Reference the plan file-placement rules.
- `development-rules.md` — concrete coding standards: file naming convention,
  file-size guidance, "edit existing files, don't create parallel *-enhanced
  versions", "real implementations, no mocks/stubs", pre-commit/push checks (lint +
  test, never commit secrets), conventional commits without AI references.
- `doc-sync.md` — a table mapping "you changed X directory" → "update Y doc",
  the plan-progress rules, the decision-log policy, and an escape hatch for
  genuinely doc-less changes.
- (If the repo has a heavy frontend or any domain with a large style/reference
  doc) a short STUB rule file (~25 lines) with only the non-negotiables, and a
  note that the full reference lives in `docs/<area>-guidelines.md` and is loaded
  only when editing that area. This "stub + gated full doc" pattern is how you
  keep big references out of the always-loaded path.

### C. Multi-document `docs/` split

Create a small set of durable docs, each owning one concern. Adapt names to the
repo, but follow this division:

- `docs/architecture.md` — cross-cutting context read for EVERY task: product
  concepts, core domain nouns, stack overview, the major boundaries and how they
  talk to each other, the data model / storage at a high level. Keep it the
  always-read backbone; push details into the area docs.
- **[FULL]** One doc per major boundary (e.g. `docs/frontend.md`,
  `docs/backend.md`, `docs/infra.md`) — the deeper reference for that area, named
  so the routing table can point at it. (In Lite mode, fold the essentials into
  `architecture.md` and split later when it gets heavy.)
- **[FULL]** `docs/<area>-guidelines.md` — for any area with extensive conventions
  (design tokens, component rules, API style). This is the "gated heavy doc"
  referenced by the stub rule file.
- `docs/decision-log.md` — append-only, scannable history. Seed it with a header
  explaining the 3-bullet format and that full rationale lives in ADRs.

Every doc should open with a one-line "read this when…" so routing stays honest.

### D. Planning system — `docs/backlogs/`

In **LITE** mode, create only `docs/backlogs/plans/_TEMPLATE.md` (below) plus
`docs/backlogs/plans/` to hold instantiated plans. Skip INDEX, ACTIVE-TASK, ADRs,
and the research/debug dirs until the repo actually needs them.

In **FULL** mode, create all of the following:

- **[FULL]** `docs/backlogs/INDEX.md` — the agent's map. Include: a `<rules>` block
  ("read ACTIVE-TASK first; ADRs are immutable; load only relevant plans"), a list
  of ADRs, a directory legend, and tables for in-progress / done / archived plans.
- **[FULL]** `docs/backlogs/ACTIVE-TASK.md` — single current-focus pointer with
  `<status>`, a `<plan path=…>` link, a `<focus>` line, and `<notes>`.
- `docs/backlogs/plans/_TEMPLATE.md` — the canonical plan template (BOTH modes).
  Use this exact
  shape (adapt example paths to the repo):
    - an XML `<plan>` head with `<meta>` (title, status:
      not_started|in_progress|completed), `<context>` links (adr/research/debug),
      `<targets>` (files this plan will touch), optional `<out-of-scope>`, and
      `<requirements>` (PLAN-SPECIFIC constraints only — anything that would apply
      to the next feature belongs in `.claude/rules/`, not here).
    - below the head, an "# Implementation Phases" section with checkbox phases.
    - usage notes: `<status>` is the source of truth; keep `<targets>` accurate;
      move the plan dir to done/ + update INDEX when complete.
- **[FULL]** `docs/backlogs/plans/active/`, `plans/done/`, `plans/archived/` — plan
  lifecycle dirs. (Optionally split active into priority buckets p0/p1/p2.)
- **[FULL]** `docs/backlogs/decisions/README.md` + the ADR format. ADR format:
  `# ADR-NNN: Title`, then `Date / Status (accepted|superseded|deprecated) /
  Supersedes`, then `## Problem`, `## Decision`, `## Consequences`. Include an
  index table. State clearly: ADRs are immutable; supersede, don't rewrite.
- **[FULL]** `docs/backlogs/research/` and `docs/backlogs/debug/` — empty dirs with
  a `.gitkeep` or a one-line README explaining what goes there (specs/historical
  reference; investigation logs).

Plan directory naming convention: `docs/backlogs/plans/{YYMMDD-slug}/plan.md`
(add `-HHMM` when multiple plans land the same day).

## PHASE 2 — Wire, verify, and report

1. VALIDATE: every doc named in `CLAUDE.md`'s routing table must actually exist,
   and (Full mode) every link in `docs/backlogs/INDEX.md` must resolve. Fix any
   dangling reference now. Report the result as a short checklist.
2. Fold any content from pre-existing AI-context files into the new structure,
   then leave a one-line pointer in the old location (don't silently delete).
3. Print a tree of everything you created or merged, and a 5-line "how to drive
   this system" note for me (how to start a task, where plans go, when docs
   update). Note that the scaffold is fully reversible — it's only docs + config;
   deleting the created dirs/files reverts it.

## PHASE 3 — Optional enforcement layer (Claude Code only)

This is OPTIONAL and only applies if I use Claude Code. Tell me it exists, then
let me decide — do not install it without my say-so.

The structure above relies on the model's goodwill to follow the doc-sync and
safety rules. The `lean-context-kit` adds two hooks that enforce them
deterministically: a hard `PreToolUse(Bash)` guard that denies destructive
ops (`DROP`/`TRUNCATE`, `DELETE`/`UPDATE` without `WHERE`, `rm -rf`,
`git reset --hard`, force-push to protected branches, credential exfil), and a
soft `Stop` hook that nudges when code changed but docs didn't.

If I want it, run (and show me the diff before committing):

```
npx degit thvinhtruong/lean-context-kit/hooks .claude/hooks
chmod +x .claude/hooks/*.sh
.claude/hooks/test-guard.sh        # expect: ALL TESTS PASSED
```

Then merge the `hooks` block from the kit's `settings.json` into
`.claude/settings.json` (create it if absent). See the kit README for details and
how to uninstall.

## Operating principles to embed (these are the *point* of the system)

- TOKEN BUDGET IS THE CONSTRAINT. Always-loaded files stay tiny; everything else
  is pulled in by explicit routing only when relevant.
- ROUTING OVER RECALL. The model shouldn't guess which docs matter; CLAUDE.md
  tells it, per task type, including what to SKIP.
- GATE HEAVY DOCS. Big references sit behind a stub + a trigger, never in the
  always-read path.
- DURABLE MEMORY ON DISK. Plans, ADRs, decision-log, research, and debug notes are
  the project's long-term memory — write decisions down so they're never
  re-litigated. ADRs are immutable.
- DOCS TRACK CODE. After any behavior-changing implementation, update the docs
  that describe what changed; a plan whose status disagrees with the code is worse
  than no plan.
- INLINE-FIRST. Do work directly; spawn sub-agents only for throwaway-context
  research or genuinely parallel disjoint-file work.

Adapt all of the above to THIS repo's real stack and domain. Begin with Phase 0.

=== END PROMPT ===
```

---

## Notes for the person sharing this

- **Tool-name swap.** Claude Code reads `CLAUDE.md`; Codex reads `AGENTS.md`;
  Cursor reads `.cursorrules` / `.cursor/rules/*.mdc`; Copilot reads
  `.github/copilot-instructions.md`. The prompt tells the agent to write
  one-line pointers in the others so the canonical content stays in one place.
- **Run it on a clean branch.** It only creates docs and config (no code), but
  reviewing the scaffold as a diff before committing is wise.
- **Lite first.** Most repos should take the Lite default and grow into Full only
  when the planning ceremony earns its keep. Don't scaffold an ADR system for a
  500-line project.
- **It is iterative.** After the first pass, drive a real task through it once and
  tune the routing table — the `<skip>` entries are what actually save budget,
  and they only get accurate once you've seen which docs a task type never needs.
- **Publish the kit separately.** Push `lean-context-kit/` to its own public repo
  and replace `thvinhtruong` throughout. Keeping it out of your product repo is
  what gives it a clean `npx degit` install and an independent version history.
```
