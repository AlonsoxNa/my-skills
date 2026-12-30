---
name: adversarial-review
description: "Use for \"adversarial review\", \"multi-model review\", \"challenge this\", \"stress test this code\", \"find blind spots\", or \"tear this apart\". An Opus reviewer and a Gemini 4 Neon reviewer challenge changes independently and the lead synthesizes a verdict."
disable-model-invocation: true
metadata:
  source: backnotprop/pstack skills/interrogate (MIT), adapted for Claude Code, Codex, Pi and Antigravity
---

# Adversarial Review

Spawn one read-only reviewer per configured agent to adversarially review code changes, then judge their findings as lead reviewer. The deliverable is a synthesized verdict in Spanish. Do NOT auto-apply changes.

## Step 1, Scope

Identify what to review from context:

- If the user points at specific files, commits, or a diff, use that.
- If on a feature branch, diff against the merge-base with the default branch (`origin/HEAD`, else `main`, `master`). Include uncommitted changes only when the user asks.
- If the user's message references recent work, gather the relevant files.

Ask instead of guessing when the scope is still ambiguous.

## Step 2, Intent

Before spawning reviewers, state the intent in one clear paragraph from the user's message, commit messages, the PR description if one exists (`gh pr view`), and the code. If you're unsure about the intent, ask the user before proceeding.

## Step 3, Build the review packet

Write one packet file to the OS temp directory (not the workspace), e.g. `$TMPDIR/adversarial-review-<repo>-<short-sha>.md`. Fill `references/reviewer-prompt.md` with:

- `{INTENT}`: the paragraph from Step 2.
- `{DIFF_OR_FILES}`: the full diff, plus the repo's absolute path and the list of changed files so reviewers can read surrounding code.
- `{RUBRIC_CONTENTS}`: `references/rubric.md` verbatim.
- `{CODE_QUALITY_CONTENTS}`: `references/code-quality-review.md` verbatim.

Every reviewer gets the same packet. Keep reviewers independent: never pass one reviewer's output to another.

## Step 4, Spawn reviewers

Launch both reviewers in parallel: reviewer B's `delegate_task` call first, then reviewer A's call.

| Reviewer | Launch | Model |
|----------|--------|-------|
| A in Claude Code | `Agent` tool, `subagent_type: "adversarial-reviewer-a"`, `effort: "high"` | `opus`, set in `~/.claude/agents/adversarial-reviewer-a.md` |
| A in Pi | `subagent` tool, `agent: "adversarial-reviewer-a"`, `cwd` set to the repository root | Opus, high thinking, set in `~/.pi/agent/agents/adversarial-reviewer-a.md` |
| A in Codex or Antigravity | T3 Code `delegate_task`, `mode: "async"`, `role: "review"`, `target: {"providerInstanceId": "claudeAgent", "model": "claude-opus-5-5", "options": {"effort": "high"}}`, with reviewer B's `task` | Claude Opus 5.5, effort high |
| B | T3 Code `delegate_task`, `mode: "async"`, `role: "review"`, `target: {"providerInstanceId": "antigravity", "model": "gemini-4-neon", "options": {"thought_level": "high"}}` | Gemini 4 Neon, thought level high |

Reviewer A prompt: `Read the review packet at <absolute path> and follow it. The repository root is <absolute repo path>.`

Reviewer B has no agent file, so its `task` carries the read-only rules: `You are an adversarial code reviewer. Read the review packet at <absolute path> in full and follow it exactly. The repository root is <absolute repo path>. Stay read-only: never edit, write, or delete files, and run no command that changes state. Read surrounding code when the diff is not enough to judge a finding. Return only the findings list in the format the packet specifies.`

Every `delegate_task` reviewer needs T3 Code (load the tool first if your harness defers it, and call `orchestrator_capabilities` first if this thread has not). If the tool, the provider, or the model is unavailable, tell the user and ask how to proceed; never substitute another model. Wait for each delegate's completion notification instead of polling it.

If a reviewer fails, retry it once. If it fails again, continue with the rest and report the missing coverage. Never treat a missing review as "no findings".

## Step 5, Synthesize

Parse every reviewer's findings. Merge findings that describe the same issue differently, and note which reviewers raised each one. Findings raised independently by two reviewers are the highest signal. Read a lone reviewer's finding, but weight it accordingly. Note disagreements: if one flags something and another explicitly says the opposite, that is context for the verdict.

The reviewers come from different model families (Opus and Gemini), so independent agreement is strong evidence. Still do your own pass over the diff for anything both missed.

## Step 6, Lead judgment

You are the lead reviewer, a pragmatic senior engineer, not a neutral aggregator. Read `references/lead-judgment.md` for the full framework and verify claims against the code before accepting them. Put every finding in one of four buckets, with the reviewer(s) that raised it and a one-line rationale.

- **Actuar**. Real issues affecting correctness, security, or maintainability given the actual goals. They would block a real PR.
- **Considerar**. Legitimate, but unclear whether they outweigh the cost of addressing them now. Worth the user's attention.
- **Anotado**. Technically valid but not actionable: context-dependent, premature optimization, or low impact at this stage.
- **Descartado**. Wrong, nitpicky, or missing context, with a brief reason.

Delete the packet file when done.

## Output format

Write the report in Spanish. Before presenting it, read `../unslop/SKILL.md`, relative to this skill's directory, and apply its rules to the prose. Keep the section structure, the locations, and any quoted code unchanged.

### Intención
> [Párrafo del Step 2]

### Revisores
- Revisor [label]: [modelo], [N hallazgos] (uno por revisor; indica fallos o reintentos)

### Actuar
[Cada uno: descripción, ubicación, quién lo levantó, por qué importa.]

### Considerar
[Cada uno: descripción, quién lo levantó, el trade-off.]

### Anotado
[Lista breve.]

### Descartado
[Cada uno con su razón breve.]

### Mapa de acuerdo
[Dónde coincidieron y divergieron los revisores, y qué indica ese patrón.]
