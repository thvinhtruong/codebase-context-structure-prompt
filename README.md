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

## Generated structure

**Lite** — the minimum that still routes context:

```
your-repo/
├── CLAUDE.md                      # always-read router: rules + context-routing table
└── docs/
    ├── architecture.md            # cross-cutting backbone read for every task
    ├── decision-log.md            # append-only, scannable history of major decisions
    └── backlogs/
        └── plans/
            └── _TEMPLATE.md       # canonical plan template; instantiated plans live here
```

**Full** — adds the behavior layer and the complete planning system:

```
your-repo/
├── CLAUDE.md                      # always-read router (+ AGENTS.md / .cursorrules / etc. pointers)
├── .claude/
│   ├── rules/
│   │   ├── ai-protocol.md         # request classification, when to ask, thin index to the rest
│   │   ├── primary-workflow.md    # Plan → Implement → Test → Review → Integrate → Debug loop
│   │   ├── development-rules.md   # naming, file-size, no-mocks, pre-commit/push checks
│   │   └── doc-sync.md            # "changed X dir → update Y doc" table + decision-log policy
│   └── settings.json              # (only if you opt into the lean-context-kit hooks)
└── docs/
    ├── architecture.md            # always-read backbone
    ├── frontend.md                # one deeper reference per major boundary
    ├── backend.md                 #   (names adapt to your repo's real boundaries)
    ├── <area>-guidelines.md       # gated heavy doc, loaded only when editing that area
    ├── decision-log.md            # append-only history; full rationale lives in ADRs
    └── backlogs/
        ├── INDEX.md               # the agent's map: rules, ADR list, plan tables
        ├── ACTIVE-TASK.md         # single current-focus pointer
        ├── plans/
        │   ├── _TEMPLATE.md
        │   ├── active/            # (optionally split into p0/p1/p2 priority buckets)
        │   ├── done/
        │   └── archived/
        ├── decisions/             # ADRs — immutable; supersede, never rewrite
        │   └── README.md
        ├── research/              # specs, historical reference
        └── debug/                 # investigation logs
```

Plans are named `docs/backlogs/plans/{YYMMDD-slug}/plan.md` (add `-HHMM` when several land the same day).

### Why this layout is optimized

The constraint is the **token budget**: agents degrade as the context window fills with irrelevant material, so the layout is organized around *what loads when*, not around tidy categorization.

- **Tiny always-read core.** Only `CLAUDE.md` (kept under ~130 lines) and `docs/architecture.md` are read every turn. Everything else is pulled in on demand. The expensive always-loaded path stays small no matter how large the repo's documentation grows.
- **Routing over recall.** `CLAUDE.md`'s `<context-routing>` table tells the agent, per task type, which docs to read *and which to skip*. The agent never guesses which files matter — the `<skip>` entries are what actually reclaim budget.
- **Gated heavy docs.** Big references (design systems, API surfaces) sit behind a ~25-line stub rule plus a trigger; the full `docs/<area>-guidelines.md` loads only when you're editing that area, so a frontend spec never costs budget during a backend task.
- **Durable memory on disk.** Plans, ADRs, the decision log, research, and debug notes are the project's long-term memory. Decisions get written down once instead of re-derived in chat every session; ADRs are immutable so they're never re-litigated.
- **Lifecycle separation.** Splitting plans into `active/ → done/ → archived/` (and ADRs into their own immutable dir) keeps the agent's working set — what `INDEX.md` and `ACTIVE-TASK.md` point at — small and current, while finished work stays on disk for reference without crowding the live path.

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
