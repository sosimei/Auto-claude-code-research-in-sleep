---
name: novelty-check
description: Verify research idea novelty against recent literature. Use when user says "查新", "novelty check", "有没有人做过", "check novelty", or wants to verify a research idea is novel before implementing.
argument-hint: [method-or-idea-description]
allowed-tools: WebSearch, WebFetch, Grep, Read, Glob, Task, mcp__codex__codex
---

# Novelty Check Skill

Check whether a proposed method/idea has already been done in the literature: **$ARGUMENTS**

## Constants

- **REVIEWER_BACKEND = `claude-subagent`** (default) — Fresh Claude Code subagent (Opus 4.7, `aris-reviewer` persona) invoked via the Task tool. No external API required.
- Override with `— reviewer: codex` for GPT-5.4 via Codex MCP, or `— reviewer: oracle-pro`. See `shared-references/reviewer-routing.md`.

## Instructions

Given a method description, systematically verify its novelty:

### Phase A: Extract Key Claims

1. Read the user's method description.
2. Identify 3-5 core technical claims that would need to be novel:
   - What is the method?
   - What problem does it solve?
   - What is the mechanism?
   - What makes it different from obvious baselines?
3. Persist the extracted claims to `novelty-stage/claims.md` so the reviewer can read them directly.

### Phase B: Multi-Source Literature Search

For EACH core claim, search using ALL available sources:

1. **Web Search** (via `WebSearch`):
   - Search arXiv, Google Scholar, Semantic Scholar.
   - Use specific technical terms from the claim.
   - Try at least 3 different query formulations per claim.
   - Include year filters for 2024-2026.

2. **Known paper databases**: Check against:
   - ICLR 2025/2026, NeurIPS 2025, ICML 2025/2026.
   - Recent arXiv preprints (2025-2026).

3. **Read abstracts**: For each potentially overlapping paper, WebFetch its abstract and related work section.

4. Persist the candidate prior-work list to `novelty-stage/candidates.json` with fields `{title, authors, year, venue, arxiv_id, abstract_excerpt, overlap_reason}` per entry. The reviewer will read this file.

### Phase C: Independent Verification (default: Claude subagent)

Invoke the `aris-reviewer` subagent with a fresh context. **Do NOT summarize the candidate list in the prompt** — pass the file paths and let the reviewer read them directly. That is how the reviewer avoids the executor's framing.

```
Task:
  subagent_type: aris-reviewer
  description: "Novelty verification"
  prompt: |
    You are performing a novelty check for a proposed research method. Read the
    proposed method and the candidate prior-work list directly from these files
    using your Read tool:
      - /abs/path/novelty-stage/claims.md
      - /abs/path/novelty-stage/candidates.json

    You may also use WebSearch / WebFetch to pull up-to-date arXiv/Semantic Scholar
    results if you find the candidate list is obviously incomplete.

    Your task:
    1. For each claim in claims.md, identify the closest prior work from candidates.json
       (or discovered via your own search) and compute an overlap rating.
    2. Ask bluntly: "Is this method novel? What is the closest prior work? What is the delta?"
    3. Flag any claim where the delta from the closest prior work is < 20% — this is
       likely a "reframing" that a reviewer will reject.
    4. Separately flag the "applying X to Y" pattern — that is NOT novel unless the
       application reveals a surprising insight.

    Output (strict JSON, no markdown fences):
    {
      "per_claim": [
        {
          "claim": "<verbatim from claims.md>",
          "novelty": "HIGH | MEDIUM | LOW",
          "closest_prior_work": {"title": "...", "arxiv_id": "...", "year": ..., "venue": "..."},
          "overlap_reason": "<specific>",
          "delta_from_prior": "<specific, what is actually new>"
        },
        ...
      ],
      "overall_score": <int 1-10>,
      "recommendation": "PROCEED | PROCEED_WITH_CAUTION | ABANDON",
      "key_differentiator": "<one sentence>",
      "reviewer_attack_vector": "<what a venue reviewer would cite as prior work to reject this>",
      "suggested_positioning": "<how to frame the contribution to maximize novelty perception, without overclaiming>"
    }

    Be BRUTALLY honest. False novelty claims waste months of research time. Do not
    grade-inflate because the executor has invested in this idea. Check both the
    method AND the experimental setting for novelty. Always weight the most recent
    6 months of arXiv heavily — the field moves fast.
```

**With `— reviewer: codex`**: use `mcp__codex__codex` with `config: {"model_reasoning_effort": "xhigh"}` and inline the claim + candidate content (Codex cannot read your files).

### Phase D: Novelty Report

Convert the reviewer's JSON output into a human-readable report:

```markdown
## Novelty Check Report

### Proposed Method
[1-2 sentence description]

### Core Claims
1. [Claim 1] — Novelty: HIGH/MEDIUM/LOW — Closest: [paper]
2. [Claim 2] — Novelty: HIGH/MEDIUM/LOW — Closest: [paper]
...

### Closest Prior Work
| Paper | Year | Venue | Overlap | Key Difference |
|-------|------|-------|---------|----------------|

### Overall Novelty Assessment
- Score: X/10
- Recommendation: PROCEED / PROCEED WITH CAUTION / ABANDON
- Key differentiator: [what makes this unique, if anything]
- Risk: [what a reviewer would cite as prior work]

### Suggested Positioning
[How to frame the contribution to maximize novelty perception]
```

### Important Rules

- Be BRUTALLY honest — false novelty claims waste months of research time.
- "Applying X to Y" is NOT novel unless the application reveals surprising insights.
- Check both the method AND the experimental setting for novelty.
- If the method is not novel but the FINDING would be, say so explicitly.
- Always check the most recent 6 months of arXiv — the field moves fast.
- Prefer passing file paths over inlining content. The reviewer's independent read of the artifacts is the entire point.

## Review Tracing

After each reviewer call, save the trace following `shared-references/review-tracing.md`. Use `tools/save_trace.sh` or write files directly to `.aris/traces/<skill>/<date>_run<NN>/`. Respect the `--- trace:` parameter (default: `full`).

When `backend: claude-subagent`, record `subagent_type`, model, and the list of file paths passed in the prompt.
