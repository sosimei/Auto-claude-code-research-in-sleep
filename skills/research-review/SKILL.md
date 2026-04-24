---
name: research-review
description: Get a deep critical review of research from a fresh-context Claude subagent (or optionally GPT via Codex MCP). Use when user says "review my research", "help me review", "get external review", or wants critical feedback on research ideas, papers, or experimental results.
argument-hint: [topic-or-scope]
allowed-tools: Bash(*), Read, Grep, Glob, Write, Edit, Agent, Task, mcp__codex__codex, mcp__codex__codex-reply
---

# Research Review (default: Claude subagent; optional Codex MCP)

Get a multi-round critical review of research work from an adversarial reviewer with maximum reasoning depth.

## Constants

- **REVIEWER_BACKEND = `claude-subagent`** (default) — Fresh Claude Code subagent (Opus 4.7, `aris-reviewer` persona) invoked via the Task tool. No external API required.
- Override with `— reviewer: codex` for GPT-5.4 via Codex MCP, or `— reviewer: oracle-pro` for GPT-5.4 Pro via Oracle MCP.
- See `shared-references/reviewer-routing.md` for the full routing contract.

## Context: $ARGUMENTS

## Prerequisites

- **Default (`claude-subagent`)**: zero setup. The `aris-reviewer` subagent must be present at `~/.claude/agents/aris-reviewer.md` (the repo's `install_aris.sh` installs it automatically, or symlink it manually: `ln -sfn <repo>/agents/aris-reviewer.md ~/.claude/agents/aris-reviewer.md`).
- **`— reviewer: codex`**: Codex MCP configured (`claude mcp add codex -s user -- codex mcp-server`). If absent, this skill falls back to `claude-subagent` with a warning.
- **`— reviewer: oracle-pro`**: Oracle MCP configured. If absent, falls back to the current default.

## Workflow

### Step 1: Gather Research Context

Before calling the reviewer, compile a comprehensive briefing. Unlike the legacy Codex flow, the subagent has its own `Read`/`Grep`/`Glob` tools, so **prefer passing file paths over inlining file contents** — the reviewer reads them itself and avoids the executor's framing.

1. Identify the canonical artifacts: `STORY.md`, `README.md`, `NARRATIVE_REPORT.md`, paper draft, key experiment result JSONs.
2. Resolve every path to an **absolute path** (the subagent runs without the executor's working directory).
3. Note core claims, methodology, key results, known weaknesses — but keep this list short. The subagent forms its own judgment by reading the files.

### Step 2: Initial Review (Round 1)

Invoke the reviewer with the task and output schema.

**Default backend (`claude-subagent`):**

```
Task:
  subagent_type: aris-reviewer
  description: "Senior ML review round 1"
  prompt: |
    You are a senior ML reviewer at NeurIPS/ICML level. Review the research artifact
    at the paths below and produce a structured review.

    Files to read (absolute paths, read with your Read tool — do NOT rely on any
    summary from the caller):
      - /abs/path/STORY.md
      - /abs/path/paper/main.tex    (if it exists)
      - /abs/path/results/main_results.json
      - [other key files]

    Your task:
    1. Identify logical gaps or unjustified claims.
    2. Identify missing experiments that would strengthen the story.
    3. Identify narrative weaknesses.
    4. Judge whether the contribution is sufficient for a top venue.
    Be brutally honest. Do NOT grade-inflate.

    Output (strict JSON, no markdown fences):
    {
      "score": <int 1-10>,
      "venue_fit": "<below | borderline | solid | strong>",
      "top_strength": "<one sentence>",
      "top_weakness": "<one sentence>",
      "gaps":        [ "<specific, actionable>" , ... ],
      "missing_experiments": [ "<specific, with compute estimate if possible>" , ... ],
      "narrative_issues":    [ "<specific>" , ... ],
      "minimum_fixes_for_accept": [ "<specific>" , ... ]
    }
```

**`— reviewer: codex` backend (legacy):**

```
mcp__codex__codex:
  config: {"model_reasoning_effort": "xhigh"}
  prompt: |
    [Full research context inlined, since Codex cannot read your files]
    Please act as a senior ML reviewer (NeurIPS/ICML level). Identify:
    1. Logical gaps or unjustified claims
    2. Missing experiments that would strengthen the story
    3. Narrative weaknesses
    4. Whether the contribution is sufficient for a top venue
    Please be brutally honest.
```

### Step 3: Iterative Dialogue (Rounds 2-N)

**With `claude-subagent` (default):** the subagent has NO conversation memory across Task calls. To continue a multi-round dialogue, persist each round's review output to a file and pass the file path(s) into the next round's prompt.

1. After Round 1 completes, write the reviewer's JSON output to `review-stage/round_01_review.json`.
2. Collect the executor's responses to the Round 1 criticisms into `review-stage/round_01_executor_response.md`.
3. Launch Round 2:

```
Task:
  subagent_type: aris-reviewer
  description: "ML review round 2"
  prompt: |
    Continuing a multi-round review. Read these files in order:
      1. /abs/path/review-stage/round_01_review.json      (your prior review)
      2. /abs/path/review-stage/round_01_executor_response.md  (executor's responses)
      3. <updated artifact paths if they changed>

    Your task: judge whether each concern from round 1 was (a) resolved,
    (b) partially addressed, or (c) unchanged. Raise any new concerns that
    surface now that round-1 issues are addressed. Do NOT repeat concerns
    that were already resolved.

    Output schema (same JSON schema as round 1, plus):
      "round_01_resolution": [
        {"concern": "<paraphrased>", "status": "resolved|partial|unchanged", "evidence": "<what file/change supports this>"},
        ...
      ]
```

**With `— reviewer: codex`:** use `mcp__codex__codex-reply` with the returned `threadId` as before.

For each round — regardless of backend:

1. **Respond** to criticisms with evidence/counterarguments.
2. **Ask targeted follow-ups** on the most actionable points.
3. **Request specific deliverables**: experiment designs, paper outlines, claims matrices.

Key follow-up patterns:

- "If we reframe X as Y, does that change your assessment?"
- "What's the minimum experiment to satisfy concern Z?"
- "Please design the minimal additional experiment package (highest acceptance lift per GPU week)."
- "Please write a mock NeurIPS/ICML review with scores."
- "Give me a results-to-claims matrix for possible experimental outcomes."

### Step 4: Convergence

Stop iterating when:

- Both sides agree on the core claims and their evidence requirements.
- A concrete experiment plan is established.
- The narrative structure is settled.

### Step 5: Document Everything

Save the full interaction and conclusions to a review document in the project root:

- Round-by-round summary of criticisms and responses.
- Final consensus on claims, narrative, and experiments.
- Claims matrix (what claims are allowed under each possible outcome).
- Prioritized TODO list with estimated compute costs.
- Paper outline if discussed.

Update project memory/notes with key review conclusions.

## Key Rules

- **Default to `claude-subagent`.** Do not require Codex MCP for this skill to function.
- **Pass file paths, not summaries.** The whole point of routing through a fresh reviewer is to avoid the executor's framing. Inline only small artifacts (claims, numerical deltas).
- Be honest about weaknesses — hiding them leads to worse feedback.
- Push back on criticisms you disagree with, but accept valid ones.
- Focus on ACTIONABLE feedback — "what experiment would fix this?"
- The review document should be self-contained (readable without the subagent conversation).
- For multi-round: persist every round's review to disk BEFORE launching the next round, so the reviewer can read its own prior output.

## Prompt Templates

### For initial review

"I'm going to present a complete ML research project for your critical review. Please act as a senior ML reviewer (NeurIPS/ICML level). Read every file path I provide and form an independent judgment. Do not trust any summary in this prompt."

### For experiment design

"Please design the minimal additional experiment package that gives the highest acceptance lift per GPU week. Our compute: [describe]. Be very specific about configurations."

### For paper structure

"Please turn this into a concrete paper outline with section-by-section claims and figure plan."

### For claims matrix

"Please give me a results-to-claims matrix: what claim is allowed under each possible outcome of experiments X and Y?"

### For mock review

"Please write a mock NeurIPS review with: Summary, Strengths, Weaknesses, Questions for Authors, Score, Confidence, and What Would Move Toward Accept."

## Review Tracing

After each reviewer call (subagent or MCP), save the trace following `shared-references/review-tracing.md`. Use `tools/save_trace.sh` or write files directly to `.aris/traces/<skill>/<date>_run<NN>/`. Respect the `--- trace:` parameter (default: `full`).

When `backend: claude-subagent`, add these trace fields:
- `"subagent_type": "aris-reviewer"`
- `"model": "opus"`
- Prior-round files passed in prompt (list absolute paths) — this is the subagent-equivalent of a Codex `threadId`.
