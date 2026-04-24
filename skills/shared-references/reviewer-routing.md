# Reviewer Routing

## Default: Claude subagent (no external API required)

All review calls default to **the `aris-reviewer` Claude Code subagent**, invoked via the `Task` (or `Agent`) tool with `subagent_type: aris-reviewer`. The subagent runs as **Opus 4.7** in a fresh context window, isolated from the executor's conversation history.

This default was chosen so that ARIS works out of the box with Claude Code alone — no OpenAI, no Anthropic API key beyond the one Claude Code already uses, no external MCP server. If you want true cross-family review (stronger against self-play blind spots), see **Optional: Codex MCP** and **Optional: Oracle Pro** below.

### Why a subagent, not in-context self-review

The subagent runs in a **fresh context window** every invocation. It does not see the executor's deliberation, the executor's scratch notes, or the prior review rounds unless they are explicitly passed in the prompt. This gives you the "independent reviewer" guarantee that in-context self-review fundamentally cannot.

It does NOT give you the cross-family guarantee of Codex MCP — the reviewer is still a Claude model. Shared architectural blind spots are possible. The `aris-reviewer.md` persona is tuned to counteract this (actively adversarial, skeptical-by-default, avoids grade inflation), but users running for top-venue submission should still consider a final pass with `— reviewer: codex` or `— reviewer: oracle-pro`.

### Routing logic (add to any reviewer-invoking skill)

```
Parse $ARGUMENTS for `— reviewer:` directive.

If not specified OR `— reviewer: claude-subagent`:
    → Invoke the Task tool with:
          subagent_type: aris-reviewer
          description: "<5-word review task description>"
          prompt: |
            <role + task + output schema>
            <explicit list of absolute file paths to read>
            <any prior-round review content if continuing a multi-round loop>
    → This is the DEFAULT.

If `— reviewer: codex`:
    → Check if mcp__codex__codex tool is available.
    → If available:
        Use mcp__codex__codex with reasoning_effort: xhigh.
        (This is the legacy default. See "Optional: Codex MCP" below.)
    → If NOT available:
        Print: "⚠️ Codex MCP not installed. Falling back to aris-reviewer subagent."
        Use Task tool with subagent_type: aris-reviewer.

If `— reviewer: oracle-pro`:
    → See "Optional: Oracle Pro" below.
```

### Subagent call format

```
Task:
  subagent_type: aris-reviewer
  description: "Audit experiment integrity"   # 3-5 words
  prompt: |
    You are reviewing <artifact> for <skill>.

    Output schema (strict JSON, no markdown fences):
    {
      "score": <int 1-10>,
      "weaknesses": [ ... ],
      "minimum_fixes": [ ... ],
      ...
    }

    Files to read (absolute paths, read with Read tool):
      - /abs/path/file1
      - /abs/path/file2

    [optional] Prior round review (read this first, then produce the next round):
      - /abs/path/to/prior_review.json

    <task-specific instructions>
```

### Simulating `codex-reply` (multi-round debate) with subagents

The legacy Codex MCP flow uses `mcp__codex__codex` for the first round and `mcp__codex__codex-reply` (with a `threadId`) for subsequent rounds to keep the reviewer's conversational memory. Subagents have NO persistent state between calls — every `Task` invocation is a cold start.

To replicate multi-round continuity:

1. After each round, **persist the reviewer's output** to `review-stage/round_NN_review.json` (or equivalent).
2. On the next round, include in the subagent's prompt a section titled `## Prior review rounds` listing the file paths, and instruct the subagent to read and build on them.
3. Optionally pass a **delta-only** summary of what the executor changed since the prior round, so the reviewer can focus on whether their previous concerns were addressed.

This is **lossier** than codex-reply's native thread state (the reviewer re-derives context each time) but avoids any external dependency. The `aris-reviewer` persona is instructed to handle this explicitly.

### Simulating `codex exec` (nightmare mode, GPT reads repo directly)

The legacy `nightmare` difficulty uses `codex exec` CLI to let GPT wander the repo autonomously without Claude filtering what it sees. The `aris-reviewer` subagent achieves the same property by different means:

- The subagent has its own `Read`, `Grep`, `Glob`, and `Bash` tools.
- When the skill passes a repo root rather than curated file paths, the subagent reads the repo itself.
- The executor (the parent Claude session) cannot edit the subagent's tool outputs — the subagent sees what the filesystem says, not what the executor summarized.

To trigger this mode explicitly: pass `difficulty: nightmare` as usual, and in the prompt give the subagent the repo root plus a directive like "Read the repo yourself. Do not trust the executor's summary of the code."

## Optional: Codex MCP (cross-family review — recommended for submission)

For users who have OpenAI access and want true cross-family review, Codex MCP routes the review through GPT-5.4 xhigh. This is the original ARIS default, now opt-in.

Pass `— reviewer: codex` to any skill. Requires:

```bash
# Install Codex CLI
npm install -g @openai/codex

# Set OpenAI key
export OPENAI_API_KEY="sk-..."

# Register as Claude Code MCP
claude mcp add codex -- codex mcp-server

# Restart Claude Code to load the MCP
```

With Codex MCP:

```
mcp__codex__codex:
  reasoning_effort: xhigh
  prompt: ...
```

Multi-round: use `mcp__codex__codex-reply` with the `threadId` returned by the first call.

## Optional: GPT-5.4 Pro via Oracle

For the strongest available reviewer (deeper reasoning for proof verification, final submission stress tests), pass `— reviewer: oracle-pro`:

```
mcp__oracle__consult:
  prompt: |
    <role + task + output schema>
    Read all listed files directly.
  model: "gpt-5.4-pro"
  files:
    - /absolute/path/to/file1
    - /absolute/path/to/file2
```

### Installation

```bash
npm install -g @steipete/oracle
claude mcp add oracle -s user -- oracle-mcp
# Restart Claude Code

# API mode (fast, recommended):
export OPENAI_API_KEY="your-key"

# Browser mode (no API key, slower, needs ChatGPT login in Chrome):
# No further setup required.
```

## Invariants

- The default (`claude-subagent`) works with zero external API configuration.
- `— reviewer: codex` and `— reviewer: oracle-pro` ONLY take effect when explicitly passed.
- Reviewer independence protocol still applies: pass file paths, not summaries. The reviewer reads the artifact itself.
- `effort` and `difficulty` are orthogonal axes — they do not change which reviewer backend is used.
- `beast` / `— assurance: submission` modes may RECOMMEND `codex` or `oracle-pro` but never require them.
- Browser-mode Oracle: acceptable for one-shot reviews; NOT recommended inside multi-round auto loops (too slow/brittle).
- Missing backend = graceful degradation, never a hard error. If `codex` is requested but not installed, fall back to `claude-subagent` with a warning.

## Skills that route through this document

| Skill | Default reviewer | Notes |
|-------|------------------|-------|
| `/auto-review-loop` | `claude-subagent` | `difficulty: nightmare` gives subagent direct repo access |
| `/research-review` | `claude-subagent` | Multi-round uses persisted prior-round files |
| `/novelty-check` | `claude-subagent` | Reviewer also uses WebFetch/WebSearch to check prior art |
| `/experiment-audit` | `claude-subagent` | Reviewer reads eval code with its own Read tool |
| `/paper-claim-audit` | `claude-subagent` | Fresh subagent call per invocation, never a continuation |
| `/citation-audit` | `claude-subagent` | Subagent uses WebFetch/WebSearch to verify citations |
| `/proof-checker` | `claude-subagent` | Subagent builds proof-obligation ledger in its own context |

All seven can be overridden with `— reviewer: codex` or `— reviewer: oracle-pro` for cross-family review.

## Migration notes for existing users

If you previously relied on `mcp__codex__codex`:

- **No action required** — pass `— reviewer: codex` to any skill and behavior is unchanged.
- To opt into the new default across all skills, just don't pass `— reviewer:` at all.
- `review-tracing` (see `review-tracing.md`) still applies: save subagent prompts and responses to `.aris/traces/<skill>/<date>_run<NN>/` just as you did for Codex MCP calls.

The trace format gains two new fields when `backend: claude-subagent`:
- `"subagent_type": "aris-reviewer"`
- `"model": "opus"` (as resolved at invocation time)
