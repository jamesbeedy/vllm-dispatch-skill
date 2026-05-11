# vllm-dispatch-skill

A [Claude Code](https://docs.claude.com/en/docs/claude-code) skill that routes bulk code generation, long-context analysis, and self-iterating coding loops to a local Qwen3-Coder-30B endpoint via the `vllm-rtx5090` MCP server.

The premise: when work is mechanical (refactors, codemods, "implement this whole module," "audit this whole tree"), Opus-class capability is wasted doing it inline. This skill teaches Claude to recognize that pattern and hand the bulk to a worker, freeing the parent session for design judgment and review.

## Table of contents

- [Prerequisites](#prerequisites)
- [Installation](#installation)
  - [Option A: extract the bundle](#option-a-extract-the-bundle)
  - [Option B: clone and symlink](#option-b-clone-and-symlink)
  - [Profile-specific installs](#profile-specific-installs)
- [How the skill triggers](#how-the-skill-triggers)
- [When it dispatches vs when it stays local](#when-it-dispatches-vs-when-it-stays-local)
- [How dispatching works](#how-dispatching-works)
- [Changing the ngrok URL or API key](#changing-the-ngrok-url-or-api-key)
- [Development workflow](#development-workflow)
- [Repository layout](#repository-layout)
- [Evaluation](#evaluation)
- [Related projects](#related-projects)

## Prerequisites

The skill assumes the `vllm-rtx5090` MCP server is wired into your Claude Code session. That server lives in [`vantagecompute/rtx-inference`](https://github.com/vantagecompute/rtx-inference) and exposes the following tools:

| Tool | Use |
|---|---|
| `agent_run` | Fire-and-summarize agent loop with tools, writes results to `out_dir` |
| `agent_session_create` / `agent_session_send` / `agent_session_resume` | Multi-turn worker context |
| `ask` / `converse` | Quick single-shot model queries |
| `critique` | Review a chunk of code |
| `scaffold` | Generate file skeletons |
| `list_skills` | Discover skills the worker knows |

Make sure your Claude Code config (the `.mcp.json` that ships with `rtx-inference`, or your own equivalent) is loaded and that `vllm-rtx5090` shows up in `/mcp` before relying on the skill.

## Installation

### Option A: extract the bundle

If you have a packaged `vllm-dispatch.skill` file (see [Development workflow](#development-workflow) for how to build one), unzip it into a skills directory Claude Code scans:

```bash
unzip -o vllm-dispatch.skill -d ~/.claude/skills/
# Result: ~/.claude/skills/vllm-dispatch/SKILL.md
```

### Option B: clone and symlink

The lowest-friction install for active development. Clone this repo somewhere stable, then point a skills directory at it:

```bash
git clone git@github.com:vantagecompute/vllm-dispatch-skill.git \
  ~/Documents/skills/vllm-dispatch-skill

mkdir -p ~/.claude/skills
ln -s ~/Documents/skills/vllm-dispatch-skill ~/.claude/skills/vllm-dispatch
```

Edits to the cloned repo take effect immediately — no re-package, no re-install.

### Profile-specific installs

If you maintain multiple Claude Code profiles (e.g. `~/.claude--personal/`, `~/.claude--work/`), symlink the same source into each profile you want to enable the skill in:

```bash
mkdir -p ~/.claude--<profile>/skills
ln -s ~/Documents/skills/vllm-dispatch-skill \
      ~/.claude--<profile>/skills/vllm-dispatch
```

To overwrite an existing symlink (but not a real directory), add `-f`:

```bash
ln -sf ~/Documents/skills/vllm-dispatch-skill \
       ~/.claude--<profile>/skills/vllm-dispatch
```

Verify with `ls -l ~/.claude--<profile>/skills/vllm-dispatch` — it should show `-> /Users/.../vllm-dispatch-skill`.

## How the skill triggers

Claude Code reads the YAML frontmatter `name` and `description` in `SKILL.md` and decides whether to load the skill on each user turn. This skill's description is deliberately pushy, so it fires on phrases like:

- *"refactor all of the handlers"*, *"rename X across the codebase"*
- *"scaffold the boilerplate for"*, *"implement this whole module"*
- *"audit the repo for"*, *"find everywhere we still use"*
- *"write tests for all of X then make them pass"*

It also fires when the *shape* of the task matches (bulk, long-context, or iterative) even when the user doesn't name the MCP server or use any of the keywords above. That's intentional — the goal is to recognize the pattern, not pattern-match on vocabulary.

## When it dispatches vs when it stays local

The skill's body is structured around a single decision:

| Task shape | Action |
|---|---|
| Bulk code generation — whole-file drafts, scaffolds, codemod-style edits across many files | **Dispatch** via `agent_run` |
| Long-context analysis — audit / review / summarize across a large directory tree | **Dispatch** via `agent_run` |
| Self-iterating coding loops — write → test → fix → repeat | **Dispatch** via `agent_run` with a matching `skill=` |
| Repetitive transforms — rename across N files, add the same import to N modules | **Dispatch** via `agent_run` |
| Cross-file design judgment (architecture, taste-laden naming) | **Keep local** — Opus-class reasoning |
| One or two edits where dispatch overhead exceeds savings | **Keep local** |
| Mid-orchestration where the next step depends on user reaction | **Keep local** |
| Conversational questions that want back-and-forth, not artifacts | **Keep local** |

Default direction when uncertain: **lean toward dispatching**. The worst case for over-dispatch is a small latency tax. The worst case for under-dispatch is doing 14 mechanical edits inline.

## How dispatching works

The primary tool is `agent_run`. Two parameters drive most decisions:

### `mode` — where the worker runs

- **`mode="remote"`** (default) — worker runs in the project VM. Use for anything that installs packages, anything destructive (writes/refactors/deletions), anything long-running, and anything where you want a `diff.patch` produced.
- **`mode="local"`** — worker runs on the user's machine. Use for quick read-only generation. Bash is off by default in local mode and only enabled if the user opts in via `VLLM_AGENT_LOCAL_BASH=1`.

### `skill=` — chain into a known workflow

When the task matches a workflow the worker knows, pass its name:

```python
agent_run(skill="superpowers:test-driven-development", ...)
agent_run(skill="superpowers:systematic-debugging", ...)
agent_run(skill="superpowers:writing-plans", ...)
```

Discover what's available with `list_skills`.

### Output discipline

`agent_run` returns metadata only. The worker writes everything to `out_dir`:

| File | Contents |
|---|---|
| `summary.md` | Worker's finish() summary — read this first |
| `files_changed.txt` | Paths the worker touched — sanity-check blast radius |
| `diff.patch` | Git diff (remote mode only) — review changes here |
| `transcript.jsonl` | Full conversation — open only when debugging |

**Critical rule the skill enforces: never paste the transcript into the conversation.** That defeats the offload. Inspect the files in `out_dir` and summarize for the user in your own words.

## Changing the ngrok URL or API key

**This is a common point of confusion: the URL is not in the skill.** It lives in the `.mcp.json` that configures the `vllm-rtx5090` MCP server (in [`vantagecompute/rtx-inference`](https://github.com/vantagecompute/rtx-inference)). To rotate the URL or any credential:

1. Edit `.mcp.json` in `rtx-inference` (or wherever your local copy lives).
2. Restart Claude Code so the MCP server reconnects with the new env.
3. **Do not re-build or re-install this skill.** It references the server by logical name (`vllm-rtx5090`), not by URL.

If you find yourself wanting to rebuild the skill every time the URL changes, that's a sign something is wrong with where the URL is configured — fix it upstream in the MCP config rather than baking it into instructions.

## Development workflow

The source of truth is `SKILL.md` at the repo root. Anything else (`evals/`, future `scripts/` or `references/`) is optional and ships alongside.

### Edit → install (symlink workflow, recommended)

If you installed via Option B above, edits land immediately. Reload Claude Code (or run `/compact`) so the new SKILL.md gets read.

### Edit → package → install (bundle workflow)

If you need a portable `.skill` file (to share, version, or install in an environment without git):

```bash
# 1. Edit
$EDITOR SKILL.md

# 2. Package (uses the skill-creator helper that ships with Anthropic's
#    document-skills bundle — adjust the path to match your install)
SC=~/.claude/plugins/cache/anthropic-agent-skills/document-skills/*/skills/skill-creator
cd "$SC" && python -m scripts.package_skill /path/to/this/repo

# 3. The .skill file is just a zip — install by extracting wherever
#    Claude Code scans for skills
unzip -o vllm-dispatch-skill.skill -d ~/.claude/skills/
```

`.skill` is a zip with no special metadata, so the minimal equivalent is:

```bash
zip -r vllm-dispatch.skill SKILL.md
```

You only lose the frontmatter validation pass.

## Repository layout

```
vllm-dispatch-skill/
├── README.md           ← this file
├── SKILL.md            ← the skill itself (YAML frontmatter + body)
└── evals/
    └── evals.json      ← 4 test prompts used to validate the skill
```

`SKILL.md` is the only required file. Everything else is for development and testing.

## Evaluation

`evals/evals.json` contains four test prompts that exercise the decision boundaries:

| # | Name | What it tests | Expected behavior |
|---|---|---|---|
| 1 | `bulk-refactor-handlers` | Mechanical multi-file refactor | Dispatch via `agent_run(mode="remote")` |
| 2 | `long-context-audit` | Read-only sweep across a large tree | Dispatch via `agent_run` |
| 3 | `self-iterating-tdd-loop` | Write → test → fix → repeat | Dispatch with `skill="superpowers:test-driven-development"` |
| 4 | `negative-design-question` | Pure design judgment | **Stay local** — no dispatch |

These run inside the [skill-creator](https://github.com/anthropics/skills/tree/main/document-skills/skill-creator) evaluation harness. Iteration 1 produced a 100% pass rate with skill loaded vs. 31% without it. The harness writes results to `vllm-dispatch-workspace/iteration-N/` (gitignored by default) and renders a side-by-side review HTML.

## Related projects

- [`vantagecompute/rtx-inference`](https://github.com/vantagecompute/rtx-inference) — the MCP server this skill talks to. Owns the URL, the API key, the agent runtime, and the `vllm-rtx5090` tool surface.