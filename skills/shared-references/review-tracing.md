# Review Tracing Protocol

## Purpose

Save full prompt/response pairs for every reviewer call (subagent or MCP), enabling:
- **Reviewer-independence audit**: verify the executor only passed file paths, not summaries.
- **Reproducibility**: threadId (codex) or prior-review file paths (claude-subagent) preserve conversation continuation.
- **Meta-optimize input**: richer data for harness improvement analysis.

## When to Trace

After **every** reviewer call that serves a review/critique function, regardless of backend:

- `Task(subagent_type=aris-reviewer, ...)` — the default `claude-subagent` backend.
- `mcp__codex__codex` / `mcp__codex__codex-reply` — the `codex` backend.
- `mcp__oracle__consult` — the `oracle-pro` backend.
- `codex exec` invocations when used in nightmare-difficulty review loops.

This includes review scoring, experiment auditing, claim verification, idea critique, and patch gating.

Do NOT trace: purely informational LLM calls (e.g., `codex exec` for code generation that is not a review).

## Trace Directory

```
.aris/traces/<skill-name>/<YYYY-MM-DD>_run<NN>/
  ├── run.meta.json                      # Run-level metadata
  ├── 001-<purpose>.request.json         # Request snapshot
  ├── 001-<purpose>.response.md          # Full response text
  ├── 001-<purpose>.meta.json            # Response metadata
  ├── 002-<purpose>.request.json         # Second call (e.g., reply)
  └── ...
```

- `<skill-name>`: the ARIS skill that triggered this call (e.g., `auto-review-loop`)
- `<YYYY-MM-DD>_run<NN>`: date + sequential run number (start from `01`)
- `<purpose>`: short kebab-case label (e.g., `round-1-review`, `critique`, `ideation`, `audit`, `patch-gate`)

## How to Trace

After each reviewer MCP call, save the trace using the helper script:

```bash
bash tools/save_trace.sh \
  --skill "<skill-name>" \
  --purpose "<purpose>" \
  --model "<model>" \
  --thread-id "<threadId from response>" \
  --prompt "<full prompt as sent>" \
  --response "<full response content>"
```

The script handles directory creation, run numbering, and file writing.

If the `tools/save_trace.sh` script is not available (e.g., on Codex CLI), write the files directly following the schema below.

## File Schemas

### `run.meta.json`
```json
{
  "skill": "auto-review-loop",
  "run_id": "2026-04-15_run01",
  "started_at": "2026-04-15T14:30:00+08:00",
  "executor": "claude-code",
  "project_dir": "/path/to/project"
}
```

### `NNN-<purpose>.request.json`

For the default `claude-subagent` backend:

```json
{
  "call_number": 1,
  "purpose": "round-1-review",
  "timestamp": "2026-04-15T14:31:00+08:00",
  "tool": "Task",
  "backend": "claude-subagent",
  "subagent_type": "aris-reviewer",
  "model": "opus",
  "files_referenced": ["paper/sections/3_method.tex", "results/table1.csv"],
  "prior_round_files": ["review-stage/round_00_review.json"],
  "prompt": "<full prompt text>"
}
```

For the `codex` backend:

```json
{
  "call_number": 1,
  "purpose": "round-1-review",
  "timestamp": "2026-04-15T14:31:00+08:00",
  "tool": "mcp__codex__codex",
  "backend": "codex",
  "model": "gpt-5.4",
  "config": {"model_reasoning_effort": "xhigh"},
  "files_referenced": ["paper/sections/3_method.tex", "results/table1.csv"],
  "prompt": "<full prompt text>"
}
```

### `NNN-<purpose>.response.md`

The reviewer's full response, verbatim. No truncation, no summarization.

### `NNN-<purpose>.meta.json`

```json
{
  "call_number": 1,
  "purpose": "round-1-review",
  "timestamp": "2026-04-15T14:33:00+08:00",
  "backend": "claude-subagent | codex | oracle-pro",
  "subagent_type": "aris-reviewer",
  "model": "opus | gpt-5.4 | gpt-5.4-pro",
  "thread_id": "019d8fe0-b25d-...",
  "duration_ms": 142000,
  "status": "ok"
}
```

Note: `thread_id` is populated only for the `codex` backend. For `claude-subagent`, round-to-round continuity is via `prior_round_files` in the next round's request.json.

## Configuration

Tracing respects three modes, set via inline parameter `--- trace: off | meta | full`:
- **`full`** (default): save full prompt + full response
- **`meta`**: save metadata only (no prompt/response text), useful for sensitive projects
- **`off`**: disable tracing entirely

## Integration with events.jsonl

After writing a trace, append a compact summary event to `.aris/meta/events.jsonl`:

```json
{"event":"review_trace","skill":"auto-review-loop","purpose":"round-1-review","thread_id":"...","trace_path":".aris/traces/auto-review-loop/2026-04-15_run01/","status":"ok"}
```

This allows `/meta-optimize` to discover traces without reading the full trace files.

## Privacy

- `.aris/traces/` should be in `.gitignore` — traces are project-local, never committed
- Traces may contain sensitive research content; treat them as confidential
- Use `--- trace: off` for projects with strict confidentiality requirements
