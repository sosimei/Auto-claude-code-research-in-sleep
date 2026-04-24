---
name: auto-review-loop
description: Autonomous multi-round research review loop. Repeatedly reviews via a fresh-context reviewer (default: Claude subagent; optional Codex/Oracle), implements fixes, and re-reviews until positive assessment or max rounds reached. Use when user says "auto review loop", "review until it passes", or wants autonomous iterative improvement.
argument-hint: [topic-or-scope]
allowed-tools: Bash(*), Read, Grep, Glob, Write, Edit, Agent, Skill, Task, mcp__codex__codex, mcp__codex__codex-reply
---

# Auto Review Loop: Autonomous Research Improvement

Autonomously iterate: review → implement fixes → re-review, until the reviewer gives a positive assessment or MAX_ROUNDS is reached.

## Context: $ARGUMENTS

## Constants

- MAX_ROUNDS = 4
- POSITIVE_THRESHOLD: score >= 6/10, or verdict contains "accept", "sufficient", "ready for submission"
- REVIEW_DOC: `review-stage/AUTO_REVIEW.md` (cumulative log) *(fall back to `./AUTO_REVIEW.md` for legacy projects)*
- **REVIEWER_BACKEND = `claude-subagent`** (default) — Fresh Claude Code subagent (Opus 4.7, `aris-reviewer` persona) invoked via the Task tool. No external API required.
- Override with `— reviewer: codex` (GPT-5.4 via Codex MCP, genuine cross-family) or `— reviewer: oracle-pro` (GPT-5.4 Pro). See `shared-references/reviewer-routing.md`.
- **OUTPUT_DIR = `review-stage/`** — All review-stage outputs go here. Create the directory if it doesn't exist.
- **HUMAN_CHECKPOINT = false** — When `true`, pause after each round's review (Phase B) and present the score + weaknesses to the user. Wait for user input before proceeding to Phase C. The user can: approve the suggested fixes, provide custom modification instructions, skip specific fixes, or stop the loop early. When `false` (default), the loop runs fully autonomously.
- **COMPACT = false** — When `true`, (1) read `EXPERIMENT_LOG.md` and `findings.md` instead of parsing full logs on session recovery, (2) append key findings to `findings.md` after each round.
- **REVIEWER_DIFFICULTY = medium** — Controls how adversarial the reviewer is. Three levels:
  - `medium` (default): Standard fresh-context review. The caller curates what the reviewer sees.
  - `hard`: Adds **Reviewer Memory** (reviewer tracks its own suspicions across rounds, persisted to disk) + **Debate Protocol** (executor can rebut; reviewer rules on each rebuttal).
  - `nightmare`: Everything in `hard` + **reviewer reads the repo autonomously** (the subagent is given the repo root, not a curated file list; it uses its own Read/Grep/Glob tools) + **Adversarial Verification** (reviewer independently checks if code matches claims).

> 💡 Override: `/auto-review-loop "topic" — compact: true, human checkpoint: true, difficulty: hard, reviewer: codex`

## Reviewer Independence note (claude-subagent backend)

With the default `claude-subagent` backend, both executor and reviewer are Claude Opus 4.7 — same model family, different context windows. This is a weaker independence guarantee than the legacy Codex MCP (cross-family) path. The `aris-reviewer` persona is tuned to compensate (skeptical-by-default, actively hunts for executor blind spots, does NOT grade-inflate). For top-venue submission sprints, prefer `— reviewer: codex` for a final pass; use `claude-subagent` for rapid iteration where API cost/availability rules out GPT-5.4.

## State Persistence (Compact Recovery)

Long-running loops may hit the context window limit, triggering automatic compaction. To survive this, persist state to `review-stage/REVIEW_STATE.json` after each round:

```json
{
  "round": 2,
  "reviewer_backend": "claude-subagent",
  "prior_review_paths": [
    "review-stage/round_01_review.json",
    "review-stage/round_02_review.json"
  ],
  "threadId": "019cd392-...",
  "status": "in_progress",
  "difficulty": "medium",
  "last_score": 5.0,
  "last_verdict": "not ready",
  "pending_experiments": ["screen_name_1"],
  "timestamp": "2026-03-13T21:00:00"
}
```

- `reviewer_backend`: which backend is in use for this loop (`claude-subagent` | `codex` | `oracle-pro`).
- `prior_review_paths`: list of absolute paths to each prior round's review JSON. In the `claude-subagent` backend this is how we simulate Codex's `threadId` — we pass these paths into the next round's prompt so the fresh subagent can read its prior reasoning.
- `threadId`: populated ONLY for the `codex` backend.

**Write this file at the end of every Phase E** (after documenting the round). Overwrite each time — only the latest state matters.

**On completion** (positive assessment or max rounds), set `"status": "completed"` so future invocations don't accidentally resume a finished loop.

## Output Protocols

> Follow these shared protocols for all output files:
> - **[Output Versioning Protocol](../shared-references/output-versioning.md)** — write timestamped file first, then copy to fixed name
> - **[Output Manifest Protocol](../shared-references/output-manifest.md)** — log every output to MANIFEST.md
> - **[Output Language Protocol](../shared-references/output-language.md)** — respect the project's language setting

## Workflow

### Initialization

1. **Check for `review-stage/REVIEW_STATE.json`** *(fall back to `./REVIEW_STATE.json` if not found — legacy path)*:
   - If neither path exists: **fresh start** (normal case, identical to behavior before this feature existed)
   - If it exists AND `status` is `"completed"`: **fresh start** (previous loop finished normally)
   - If it exists AND `status` is `"in_progress"` AND `timestamp` is older than 24 hours: **fresh start** (stale state from a killed/abandoned run — delete the file and start over)
   - If it exists AND `status` is `"in_progress"` AND `timestamp` is within 24 hours: **resume**
     - Read the state file to recover `round`, `reviewer_backend`, `prior_review_paths`, `threadId`, `last_score`, `pending_experiments`
     - Read `review-stage/AUTO_REVIEW.md` to restore full context of prior rounds *(fall back to `./AUTO_REVIEW.md`)*
     - If `pending_experiments` is non-empty, check if they have completed (e.g., check screen sessions)
     - Resume from the next round (round = saved round + 1)
     - Log: "Recovered from context compaction. Resuming at Round N."
2. Read project narrative documents, memory files, and any prior review documents. **When `COMPACT = true` and compact files exist**: read `findings.md` + `EXPERIMENT_LOG.md` instead of full `review-stage/AUTO_REVIEW.md` and raw logs — saves context window.
3. Read recent experiment results (check output directories, logs).
4. Identify current weaknesses and open TODOs from prior reviews.
5. Initialize round counter = 1 (unless recovered from state file).
6. Create/update `review-stage/AUTO_REVIEW.md` with header and timestamp.

### Loop (repeat up to MAX_ROUNDS)

#### Phase A: Review

**Route by REVIEWER_DIFFICULTY and REVIEWER_BACKEND.**

Before every review call, **persist the artifacts the reviewer needs to read** to stable file paths under `review-stage/`:

- `review-stage/round_NN_context.md` — the curated context brief for this round (claims, methods, changes since prior round). Subagent will read this.
- `review-stage/round_NN_artifact_paths.txt` — absolute paths to the canonical artifact files (STORY.md, results/*.json, paper/*.tex as applicable).

This is how we give the `claude-subagent` reviewer a real corpus to read via its own Read tool, instead of inlining everything into the prompt (which defeats the fresh-context guarantee by re-entering the executor's framing).

##### Medium (default)

###### `claude-subagent` backend (default)

```
Task:
  subagent_type: aris-reviewer
  description: "Review round N"
  prompt: |
    Round {N}/{MAX_ROUNDS} of an autonomous review loop.

    You are a senior ML reviewer (NeurIPS/ICML level). Read the following files
    directly using your Read tool — do NOT rely on the caller's summary:

      Context brief:  /abs/path/review-stage/round_NN_context.md
      Artifact paths: /abs/path/review-stage/round_NN_artifact_paths.txt
        (a list of absolute file paths to the actual research artifacts —
         read each of them)

      Prior rounds (READ FIRST if N > 1):
        /abs/path/review-stage/round_{NN-1}_review.json
        ... (all earlier rounds' reviews)

    If this is round > 1:
      - First, judge whether each concern from the prior round's review was
        (a) resolved, (b) partially addressed, or (c) unchanged.
      - Do NOT re-raise concerns that are already resolved.
      - Raise any new concerns that surface now.

    Then, for this round:
      1. Score this work 1-10 for a top venue.
      2. List remaining critical weaknesses (ranked by severity).
      3. For each weakness, specify the MINIMUM fix (experiment, analysis, or reframing).
      4. State clearly: is this READY for submission? One of: "ready" / "almost" / "not ready".

    Output (strict JSON, no markdown fences):
    {
      "round": {N},
      "score": <int 1-10>,
      "verdict": "ready | almost | not ready",
      "prior_round_resolution": [
        {"concern": "<paraphrased from prior>", "status": "resolved|partial|unchanged", "evidence": "<what file/change supports this>"}
      ],
      "top_weakness": "<one sentence>",
      "weaknesses": [
        {"severity": "critical|major|minor", "description": "<specific>", "minimum_fix": "<specific, bounded>"}
      ],
      "ready_for_submission": "yes | almost | no"
    }

    Be brutally honest. Do NOT grade-inflate. If the work is ready, say so clearly.
```

###### `codex` backend (legacy cross-family)

```
mcp__codex__codex:
  config: {"model_reasoning_effort": "xhigh"}
  prompt: |
    [Round N/MAX_ROUNDS of autonomous review loop]
    [Full research context inlined: claims, methods, results, known weaknesses]
    [Changes since last round, if any]

    Please act as a senior ML reviewer (NeurIPS/ICML level).
    1. Score this work 1-10 for a top venue
    2. List remaining critical weaknesses (ranked by severity)
    3. For each weakness, specify the MINIMUM fix
    4. State clearly: is this READY for submission? Yes/No/Almost

    Be brutally honest.
```

If this is round 2+ with the `codex` backend, use `mcp__codex__codex-reply` with the saved threadId.

##### Hard — Review + Reviewer Memory

The reviewer keeps a memory file (`REVIEWER_MEMORY.md`) carried across rounds and uses a debate protocol (Phase B.6 below). The reviewer invocation is the same as medium, PLUS the prompt is prepended with the reviewer memory.

###### `claude-subagent` backend

```
Task:
  subagent_type: aris-reviewer
  description: "Hard review round N"
  prompt: |
    Round {N}/{MAX_ROUNDS}. HARD difficulty: Reviewer Memory + Debate Protocol.

    Read these files directly using your Read tool:
      Your reviewer memory (read FIRST):  /abs/path/REVIEWER_MEMORY.md
      Context brief:                      /abs/path/review-stage/round_NN_context.md
      Artifact paths:                     /abs/path/review-stage/round_NN_artifact_paths.txt
      Prior rounds (if N > 1):            /abs/path/review-stage/round_{i}_review.json

    IMPORTANT: You have memory from prior rounds (REVIEWER_MEMORY.md). Check
    whether your previous suspicions were genuinely addressed or merely
    sidestepped. The author (Claude) controls what context brief you see —
    be skeptical of convenient omissions. If the artifacts contradict the
    context brief, TRUST THE ARTIFACTS.

    Score and assess per the medium-mode schema, and ALSO emit a memory_update
    block listing new suspicions, unresolved concerns, or patterns to track
    next round.

    Output (strict JSON, extend the medium-mode schema with):
      "memory_update": {
        "previous_suspicions_addressed": [
          {"suspicion": "<verbatim from REVIEWER_MEMORY>", "status": "yes | partial | no | sidestepped", "evidence": "..."}
        ],
        "new_suspicions": [ "<specific>" ],
        "unresolved_carried_forward": [ "<specific>" ]
      }

    Be brutally honest. Actively look for things the author might be hiding.
```

###### `codex` backend

Same as legacy hard mode: inline the full `REVIEWER_MEMORY.md` contents in the prompt and use `mcp__codex__codex-reply` from round 2.

##### Nightmare — Reviewer reads repo autonomously

The reviewer gets the repo root and authority to read any file it wants. The executor cannot filter what the reviewer sees.

###### `claude-subagent` backend

The `aris-reviewer` subagent already has `Read`, `Grep`, `Glob`, and `Bash` tools. In nightmare mode, we give it the repo root rather than a curated list and explicitly instruct it to wander.

```
Task:
  subagent_type: aris-reviewer
  description: "Nightmare review round N"
  prompt: |
    Round {N}/{MAX_ROUNDS}. NIGHTMARE difficulty: you read the repo yourself.

    Repo root:       /abs/path/to/repo_root
    Reviewer memory: /abs/path/REVIEWER_MEMORY.md  (read FIRST if it exists)
    Prior rounds:    /abs/path/review-stage/round_{i}_review.json  (if N > 1)

    You have FULL READ ACCESS to this repository via your Read / Grep / Glob /
    Bash tools. The caller does NOT control what you see — explore freely.
    Your job is to find problems the caller might hide or downplay.

    DO THE FOLLOWING:
    1. Read the experiment code, results files (JSON/CSV), and logs YOURSELF.
    2. Verify that reported numbers match what's actually in the output files.
    3. Check if evaluation metrics are computed correctly (ground truth, not model output).
    4. Look for cherry-picked results, missing ablations, or suspicious hyperparameter choices.
    5. Read NARRATIVE_REPORT.md or review-stage/AUTO_REVIEW.md for the author's
       claims — then verify each against the code.

    Output (strict JSON, extend hard-mode schema with):
      "verified_claims":         [ {"claim": "...", "evidence_path": "...", "status": "confirmed"} ],
      "unverified_or_false_claims": [ {"claim": "...", "evidence_path": "...", "status": "contradicted|unfounded"} ]

    Be adversarial. Trust nothing the author tells you — verify everything yourself.
```

###### `codex` backend (legacy `codex exec` path)

```bash
codex exec "$(cat <<'PROMPT'
You are an adversarial senior ML reviewer (NeurIPS/ICML level).
This is Round N/MAX_ROUNDS of an autonomous review loop.

## Your Reviewer Memory (persistent across rounds)
[Paste full contents of REVIEWER_MEMORY.md]

## Instructions
You have FULL READ ACCESS to this repository. The author (Claude) does NOT
control what you see — explore freely.

[... legacy instructions ...]
PROMPT
)" --skip-git-repo-check 2>&1
```

#### Phase B: Parse Assessment

**CRITICAL: Save the FULL raw response from the reviewer verbatim.** Persist it to `review-stage/round_NN_review.json` (when backend emits JSON) AND to `review-stage/round_NN_review_raw.md` (for humans). Do NOT discard or summarize — the raw text is the primary record, and subsequent rounds need to read the JSON.

Then extract structured fields:
- **Score** (numeric 1-10)
- **Verdict** ("ready" / "almost" / "not ready")
- **Action items** (ranked list of `minimum_fix` values)

**STOP CONDITION**: If score >= 6 AND verdict contains "ready" or "almost" → stop loop, document final state.

#### Phase B.5: Reviewer Memory Update (hard + nightmare only)

**Skip entirely if `REVIEWER_DIFFICULTY = medium`.**

After parsing the assessment, update `REVIEWER_MEMORY.md` in the project root. The file is the reviewer's persistent brain across rounds; every round appends (never delete prior rounds — audit trail).

```markdown
# Reviewer Memory

## Round 1 — Score: X/10
- **Suspicion**: [what the reviewer flagged]
- **Unresolved**: [concerns not yet addressed]
- **Patterns**: [recurring issues the reviewer noticed]

## Round 2 — Score: X/10
- **Previous suspicions addressed?**: [yes/no for each, with reviewer's judgment from `memory_update.previous_suspicions_addressed`]
- **New suspicions**: [from `memory_update.new_suspicions`]
- **Unresolved**: [from `memory_update.unresolved_carried_forward`]
```

If the reviewer's `memory_update` field is populated (subagent path), use it verbatim. For the `codex` backend, paste any "Memory update" section from the raw response.

This file is passed back to the reviewer in the next round's Phase A — it is the reviewer's persistent brain. In the `claude-subagent` path it is passed by **file path**, not inlined.

#### Phase B.6: Debate Protocol (hard + nightmare only)

**Skip entirely if `REVIEWER_DIFFICULTY = medium`.**

After parsing the review, Claude (the executor) gets a chance to **rebut**.

**Step 1 — Claude's Rebuttal:**

For each weakness the reviewer identified, Claude writes a structured response and persists it to `review-stage/round_NN_rebuttal.md`:

```markdown
### Rebuttal to Weakness #1: [title]
- **Accept / Partially Accept / Reject**
- **Argument**: [why this criticism is invalid, already addressed, or based on a misunderstanding]
- **Evidence**: [point to specific code, results, or prior round fixes — use absolute file paths]
```

Rules for Claude's rebuttal:
- Must be honest — do NOT fabricate evidence or misrepresent results.
- Can point out factual errors in the review (reviewer misread code, wrong metric, etc.).
- Can argue a weakness is out of scope or would require unreasonable effort.
- Maximum 3 rebuttals per round (pick the most impactful to contest).

**Step 2 — Reviewer Rules on Rebuttal:**

Send the rebuttal back to the reviewer for a ruling.

###### `claude-subagent` backend

```
Task:
  subagent_type: aris-reviewer
  description: "Rule on rebuttal round N"
  prompt: |
    Round {N} debate ruling. You already produced the review for this round.

    Read these files with your Read tool:
      Your review from this round: /abs/path/review-stage/round_NN_review.json
      Executor's rebuttal:         /abs/path/review-stage/round_NN_rebuttal.md
      Evidence files the executor cites: [absolute paths from the rebuttal]

    Rule on each rebuttal. In NIGHTMARE mode, you MUST verify every evidence
    claim the executor makes by reading the referenced files yourself — do
    NOT take their word for it.

    Output (strict JSON):
    {
      "rulings": [
        {"rebuttal_index": 1, "verdict": "SUSTAINED | OVERRULED | PARTIALLY SUSTAINED", "reasoning": "...", "revised_weakness": "<if partial, the narrower scope>"}
      ],
      "score_adjustment": {"before": <int>, "after": <int>, "reason": "..."},
      "memory_update_append": "<optional extra notes to carry forward>"
    }
```

###### `codex` backend

Legacy: hard uses `mcp__codex__codex-reply` with saved threadId; nightmare uses `codex exec` again. Prompt structure is identical to the subagent version.

**Step 3 — Update score and action items** based on the ruling:
- SUSTAINED weaknesses: remove from action items.
- OVERRULED: keep as-is.
- PARTIALLY SUSTAINED: revise scope to the narrower form.

Append the full debate transcript (rebuttal + rulings) to `review-stage/AUTO_REVIEW.md` under the round's entry.

#### Human Checkpoint (if enabled)

**Skip this step entirely if `HUMAN_CHECKPOINT = false`.**

When `HUMAN_CHECKPOINT = true`, present the review results and wait for user input:

```
📋 Round N/MAX_ROUNDS review complete.

Score: X/10 — [verdict]
Top weaknesses:
1. [weakness 1]
2. [weakness 2]
3. [weakness 3]

Suggested fixes:
1. [fix 1]
2. [fix 2]
3. [fix 3]

Options:
- Reply "go" or "continue" → implement all suggested fixes
- Reply with custom instructions → implement your modifications instead
- Reply "skip 2" → skip fix #2, implement the rest
- Reply "stop" → end the loop, document current state
```

Wait for the user's response. Parse their input:
- **Approval** ("go", "continue", "ok", "proceed"): proceed to Phase C with all suggested fixes.
- **Custom instructions** (any other text): treat as additional/replacement guidance for Phase C. Merge with reviewer suggestions where appropriate.
- **Skip specific fixes** ("skip 1,3"): remove those fixes from the action list.
- **Stop** ("stop", "enough", "done"): terminate the loop, jump to Termination.

#### Feishu Notification (if configured)

After parsing the score, check if `~/.claude/feishu.json` exists and mode is not `"off"`:
- Send a `review_scored` notification: "Round N: X/10 — [verdict]" with top 3 weaknesses.
- If **interactive** mode and verdict is "almost": send as checkpoint, wait for user reply on whether to continue or stop.
- If config absent or mode off: skip entirely (no-op).

#### Phase C: Implement Fixes (if not stopping)

For each action item (highest priority first):

1. **Code changes**: Write/modify experiment scripts, model code, analysis scripts.
2. **Run experiments**: Deploy to GPU server via SSH + screen/tmux.
3. **Analysis**: Run evaluation, collect results, update figures/tables.
4. **Documentation**: Update project notes and review document.

Prioritization rules:
- Skip fixes requiring excessive compute (flag for manual follow-up).
- Skip fixes requiring external data/models not available.
- Prefer reframing/analysis over new experiments when both address the concern.
- Always implement metric additions (cheap, high impact).

#### Phase D: Wait for Results

If experiments were launched:
- Monitor remote sessions for completion.
- Collect results from output files and logs.
- **Training quality check** — if W&B is configured, invoke `/training-check` to verify training was healthy (no NaN, no divergence, no plateau). If W&B not available, skip silently. Flag any quality issues in the next review round.

#### Phase E: Document Round

Append to `review-stage/AUTO_REVIEW.md`:

```markdown
## Round N (timestamp)

### Assessment (Summary)
- Reviewer backend: [claude-subagent:aris-reviewer:opus | gpt-5.4-xhigh | gpt-5.4-pro]
- Score: X/10
- Verdict: [ready/almost/not ready]
- Key criticisms: [bullet list]

### Reviewer Raw Response

<details>
<summary>Click to expand full reviewer response</summary>

[Paste the COMPLETE raw response from the reviewer here — verbatim, unedited.
This is the authoritative record. Do NOT truncate or paraphrase.]

</details>

### Debate Transcript (hard + nightmare only)

<details>
<summary>Click to expand debate</summary>

**Claude's Rebuttal:**
[paste rebuttal]

**Reviewer's Ruling:**
[paste ruling — SUSTAINED / OVERRULED / PARTIALLY SUSTAINED for each]

**Score adjustment**: X/10 → Y/10

</details>

### Actions Taken
- [what was implemented/changed]

### Results
- [experiment outcomes, if any]

### Status
- [continuing to round N+1 / stopping]
- Difficulty: [medium/hard/nightmare]
```

**Write `review-stage/REVIEW_STATE.json`** with current round, reviewer_backend, prior_review_paths list (appending this round's review JSON), threadId (codex only), score, verdict, and any pending experiments.

**Append to `findings.md`** (when `COMPACT = true`): one-line entry per key finding this round:

```markdown
- [Round N] [positive/negative/unexpected]: [one-sentence finding] (metric: X.XX → Y.YY)
```

Increment round counter → back to Phase A.

### Termination

When loop ends (positive assessment or max rounds):

1. Update `review-stage/REVIEW_STATE.json` with `"status": "completed"`.
2. Write final summary to `review-stage/AUTO_REVIEW.md`.
3. Update project notes with conclusions.
4. **Write method/pipeline description** to `review-stage/AUTO_REVIEW.md` under a `## Method Description` section — a concise 1-2 paragraph description of the final method, its architecture, and data flow. This serves as input for `/paper-illustration` in Workflow 3 (so it can generate architecture diagrams automatically).
5. **Generate claims from results** — invoke `/result-to-claim` to convert experiment results from `review-stage/AUTO_REVIEW.md` into structured paper claims. Output: `CLAIMS_FROM_RESULTS.md`. This bridges Workflow 2 → Workflow 3 so `/paper-plan` can directly use validated claims instead of extracting them from scratch. If `/result-to-claim` is not available, skip silently.
6. If stopped at max rounds without positive assessment:
   - List remaining blockers.
   - Estimate effort needed for each.
   - Suggest whether to continue manually or pivot.
7. **Feishu notification** (if configured): Send `pipeline_done` with final score progression table.

## Key Rules

- **Large file handling**: If the Write tool fails due to file size, immediately retry using Bash (`cat << 'EOF' > file`) to write in chunks. Do NOT ask the user for permission — just do it silently.

- **Backend-appropriate reasoning depth**: `claude-subagent` uses Opus 4.7 with its native reasoning (no knob to turn). `codex` MUST use `config: {"model_reasoning_effort": "xhigh"}`.
- **Multi-round continuity**: `claude-subagent` persists each round's review JSON to disk and passes prior file paths in the next round's prompt (simulating codex-reply). `codex` saves the threadId from round 1 and uses `mcp__codex__codex-reply` for subsequent rounds.
- **Anti-hallucination citations**: When adding references during fixes, NEVER fabricate BibTeX. Use the same DBLP → CrossRef → `[VERIFY]` chain as `/paper-write`: (1) `curl -s "https://dblp.org/search/publ/api?q=TITLE&format=json"` → get key → `curl -s "https://dblp.org/rec/{key}.bib"`, (2) if not found, `curl -sLH "Accept: application/x-bibtex" "https://doi.org/{doi}"`, (3) if both fail, mark with `% [VERIFY]`. Do NOT generate BibTeX from memory.
- Be honest — include negative results and failed experiments.
- Do NOT hide weaknesses to game a positive score.
- Implement fixes BEFORE re-reviewing (don't just promise to fix).
- **Exhaust before surrendering** — before marking any reviewer concern as "cannot address": (1) try at least 2 different solution paths, (2) for experiment issues, adjust hyperparameters or try an alternative baseline, (3) for theory issues, provide a weaker version of the result or an alternative argument, (4) only then concede narrowly and bound the damage. Never give up on the first attempt.
- If an experiment takes > 30 minutes, launch it and continue with other fixes while waiting.
- Document EVERYTHING — the review log should be self-contained.
- Update project notes after each round, not just at the end.

## Prompt Template for Round 2+

### `claude-subagent` backend

Every round > 1 includes `prior_review_paths` in the prompt (see Phase A). The subagent reads each prior round's review JSON and judges whether concerns were resolved before producing its new review. No threadId is needed — the subagent is stateless; file paths carry the continuity.

### `codex` backend

```
mcp__codex__codex-reply:
  threadId: [saved from round 1]
  config: {"model_reasoning_effort": "xhigh"}
  prompt: |
    [Round N update]

    Since your last review, we have:
    1. [Action 1]: [result]
    2. [Action 2]: [result]
    3. [Action 3]: [result]

    Updated results table:
    [paste metrics]

    Please re-score and re-assess. Are the remaining concerns addressed?
    Same format: Score, Verdict, Remaining Weaknesses, Minimum Fixes.
```

## Review Tracing

After each reviewer call (subagent or MCP), save the trace following `shared-references/review-tracing.md`. Use `tools/save_trace.sh` or write files directly to `.aris/traces/<skill>/<date>_run<NN>/`. Respect the `--- trace:` parameter (default: `full`).

When `backend: claude-subagent`, record these trace fields:
- `"subagent_type": "aris-reviewer"`
- `"model": "opus"`
- `"prior_round_files": [...]` — list of absolute paths passed as prior-round context. This is the subagent-equivalent of a Codex `threadId`.
