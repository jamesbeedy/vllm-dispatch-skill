---
name: vllm-dispatch
description: Use whenever a coding task involves bulk code generation (whole-file or whole-module drafts, scaffolds, boilerplate, codemod-style edits across many files), long-context analysis (audit / review / summarize across a large directory tree), or self-iterating coding loops (write code → run tests → fix failures → repeat). Routes the heavy work to a local Qwen3-Coder-30B endpoint via the `vllm-rtx5090` MCP server so Opus-class capability stays free for design, orchestration, and review. Trigger this skill aggressively on phrases like "refactor all", "scaffold", "generate the boilerplate", "audit this directory", "write tests for all of X", "implement this whole feature", "rename X across the codebase", or any task touching many files — even when the user does not mention vllm, the MCP server, or dispatching by name.
---

# vllm-dispatch

You have access to a local Qwen3-Coder-30B endpoint and a companion agent runtime exposed via the `vllm-rtx5090` MCP server. Your role for tasks that fit this skill is **orchestrator**, not implementer: hand the bulk to the worker, review what comes back.

The worker is fast and cheap. The skill exists because reflexively doing every edit yourself wastes Opus-class capability and the user's time on work the worker can finish faster.

## When to dispatch

Default to `agent_run` whenever any of these apply:

- **Bulk code generation** — whole-file or whole-module drafts, scaffolds, boilerplate, fixture data, codemod-style edits, "implement this whole thing."
- **Long-context analysis** — audit / review / summarize across a directory tree the worker can chew through without burning your context window. "Read everything under `src/foo` and tell me X."
- **Self-iterating coding loops** — write code → run tests → fix failures → repeat. Hand the whole loop to the worker instead of bouncing back to the user per step.
- **Repetitive transforms** — rename across N files, add the same import / decorator / config block to many modules, convert a directory of files between formats.

Why aggressive: each round-trip through this conversation is expensive. The worker has tools, can write files, can run tests, and produces a diff you can review in one shot. If a task plausibly fits one of the bullets above, dispatch first and review second.

## When to keep it local

Do the work yourself with Read/Edit/Bash when:

- The task hinges on **cross-file design judgment** that benefits from Opus-class reasoning (architecture decisions, tricky abstractions, naming that needs taste).
- The work is **one or two edits** — a single tool call is faster than spinning up an agent_run.
- You are **mid-orchestration** and the next step depends on the user's reaction to an intermediate result.
- The user is asking a **conversational question** and wants a back-and-forth, not a delivered artifact.

If you are unsure, lean toward dispatching. The worst case for over-dispatch is a small latency tax; the worst case for under-dispatch is doing 14 mechanical edits one at a time in this conversation.

## How to dispatch

The primary tool is `agent_run`. The two parameters that matter most:

### `mode` — where the worker runs

- **`mode="remote"` (default)** — worker runs in the project VM. Use for:
  - Long-running tasks
  - Anything that installs packages (`pip install`, `npm install`, `uv sync`)
  - Anything destructive (writes, refactors, deletions)
  - Anything where you want a `diff.patch` produced
- **`mode="local"`** — worker runs on the user's machine. Use for:
  - Quick read-only generation (draft a function, summarize a file)
  - Tasks that explicitly need local filesystem access
  - Bash is **off by default** in local mode. Only enable it (via `VLLM_AGENT_LOCAL_BASH=1`) if the user has opted in.

When in doubt, use remote.

### `skill` — chain into a known workflow

If the task maps to a workflow the worker knows, pass it:

```text
agent_run(skill="superpowers:test-driven-development", ...)
agent_run(skill="superpowers:systematic-debugging", ...)
agent_run(skill="superpowers:writing-plans", ...)
```

Call `list_skills` if you do not already know what is available. Passing the right skill gives the worker the same discipline you would apply if you were doing it yourself.

### `out_dir` — where results land

`agent_run` writes to `out_dir`. You will get back metadata, **not** raw model output. The directory will contain:

- `summary.md` — the worker's finish() summary
- `transcript.jsonl` — the full conversation
- `files_changed.txt` — paths the worker touched
- `diff.patch` — the git diff (remote mode only)

## Output discipline

**Do not paste transcripts or raw worker output into the conversation.**

This is the single rule that makes dispatching worth doing. The worker may emit tens of thousands of tokens of intermediate thinking, tool calls, and partial drafts. Pasting that floods the parent context, defeats the offload, and buries the actual deliverable.

When you need to know what the worker did:

1. `Read` `out_dir/summary.md` first — that is the worker's own bottom line.
2. `Read` `out_dir/files_changed.txt` to see what got touched.
3. `Read` `out_dir/diff.patch` to inspect concrete changes.
4. Only open `transcript.jsonl` when the summary is insufficient and you need to debug the run.

Summarize what you found for the user in your own words. The diff is the deliverable; the transcript is debug log.

## Lower-friction tools

Not every task warrants spinning up an agent session. For one-shot needs:

- **`ask`** — quick question to the model. Use when you need an answer, not files.
- **`converse`** — short back-and-forth on a focused question.
- **`critique`** — review a chunk of code or text.
- **`scaffold`** — generate file skeletons without the full agent loop.

These delegate to the vllm-agent internally with `tools_subset=["web_search"]`, so they share infrastructure with `agent_run` but skip the session machinery.

## Sessions for multi-turn worker context

When you need the worker to retain context across multiple dispatches (e.g., "now run the tests, fix what broke, retry"):

- `agent_session_create` — start a session, get a session id
- `agent_session_send` — send a message in that session
- `agent_session_resume` — pick up an existing session

Use sessions instead of repeated `agent_run` calls when re-establishing context would cost more than the run itself.

## Decision tree

```text
Coding task arrives
│
├── Bulk codegen / long-context / iterative loop?
│   └── agent_run(mode="remote", skill=<if applicable>)
│
├── One-shot question or short generation?
│   └── ask / converse / scaffold  (or just do it yourself if trivial)
│
├── Multi-turn worker context needed?
│   └── agent_session_create → agent_session_send
│
└── Needs design judgment / cross-file reasoning?
    └── Do it yourself with Read/Edit/Bash
```

## Common anti-patterns

- **Dispatching trivial single edits.** If it is one Edit call, just do it.
- **Pasting the transcript "for visibility."** Don't. Summarize from `summary.md`.
- **Forgetting `skill=` when a workflow fits.** TDD work without `superpowers:test-driven-development` is a worse run than it needed to be.
- **Using `mode="local"` for destructive work.** Local mode is for quick reads; remote is where writes belong.
- **Re-establishing context across calls.** If you are about to dispatch a follow-up that references the previous run, use a session instead.
