# Cross-Model Second Opinion (Fork Addendum)

**When** to ask for one is policy: `.claude/rules/antigravity-delegation.md`
(the fork's fourth Antigravity use, a deliberate exception to the plug-in's
"no design review" line). This reference covers **how**.

## Preflight

```bash
command -v agy && python3 .claude/skills/_shared/model_resolver.py --cli antigravity
```

If either fails, skip the second opinion and say so explicitly ("Antigravity
skipped: <reason>"). Do not log in or update `agy` on the user's behalf.

## Call

Write the prompt to a file, then call the shared wrapper read-only. No model is
pinned: the plug-in profile resolves the newest model of its default family.

```bash
python3 .claude/skills/_shared/cli_consult.py --cli antigravity --read-only \
  --prompt-file <path> --label second-opinion --caller <your agent name>
```

- The wrapper closes stdin, applies a timeout, captures stdout **and stderr**
  under `.claude/logs/antigravity/`, and prints one JSON object (`ok`,
  `exit_code`, `response_file`, `error`, `edits`, …). Exit codes: `0` ok,
  `1` bad args, `2` `agy` not on PATH, `3` failed or timed out.
- An empty or failed response is a **failure**, never agreement. Read `error`
  and the stderr log, then retry once or report the opinion as skipped.
- Confirm `edits.files_total` is 0: a second opinion edits nothing, and a
  read-only run that edits is already reported as a failure.
- Put the material under review in the prompt (or in a file the prompt names);
  the callee should not need to explore the repository.
- For a large proposal, run the call inside a `general-purpose-opus` subagent
  and have it return only verdict + top risks + recommendation.

## Prompt Templates

### Cross-Examine a Design or Plan

```markdown
Decision under review: {single sentence}
Proposal (produced by another model): {condensed design/plan}
Constraints:
- {constraint}

Identify flaws, risks, and superior alternatives — do not restate the proposal.
1. Which failure modes does it miss?
2. Where is it over- or under-engineered?

Output format:
## Verdict (agree / disagree / agree-with-changes)
## Flaws & Risks
## Alternatives
## Recommendation
```

### Tiebreak Two Approaches

```markdown
Decision under review: {problem}
Option A: {summary}
Option B: {summary}
Constraints: {constraints}

Pick one, justify it with concrete trade-offs, and state what evidence would
change your answer. Do not restate the options.

Output format:
## Choice
## Trade-offs
## What Would Change the Answer
```

## Integrating the Result

- Treat it as one reviewer's opinion; the main agent synthesizes (see
  "Conflict Resolution" in `.claude/rules/antigravity-delegation.md`).
- One second opinion per decision — do not ping-pong models.
- Every call is logged to `.claude/logs/cli-tools.jsonl` with `caller`,
  `label`, and `edits`.
