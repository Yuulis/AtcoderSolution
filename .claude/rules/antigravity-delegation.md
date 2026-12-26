# Antigravity Delegation Addendum (Cross-Model Second Opinion)

Fork-local addendum to `.claude/rules/delegation.md` "Antigravity boundaries"
and `.claude/rules/tiers.md`. Upstream routes Antigravity (`agy`, Gemini)
through `antigravity-delegate` for exactly three read-only uses (report drafts,
video reading, Japanese polishing) and states that it does not design software
or review code. This fork adds **one** more use and nothing else.

## The Fourth Use: Cross-Model Second Opinion

**Deliberate exception to upstream's "no design review" line.** Antigravity may
cross-examine a *judgment* — a high-stakes design, plan, or risk assessment that
Codex or a Claude agent already produced — because it comes from a different
model family and has different blind spots. It still never authors the design,
plans the work, implements, debugs, or reviews raw diffs: those stay with the
routes in `delegation.md`. It verifies; it does not decide.

Consult it when **any** of these apply:

- A Codex design or plan is high-stakes (architecture, data model,
  security-sensitive) and should be cross-examined before user approval.
- Codex and a Claude agent disagree and the evidence does not settle it — ask
  for a tiebreak with explicit trade-off framing, before or alongside an
  escalation to `fable-advisor`.
- The user explicitly asks for a "second opinion", "another model's view", or
  names Antigravity/Gemini (セカンドオピニオン, 別のモデル). "Cross-check" alone
  usually means a mechanical check and is not a trigger. The hint is emitted by
  `.claude/hooks/antigravity-router.py`, which stays silent when the prompt
  names another executor (Codex, Fable, Opus, Sonnet, Claude) instead.
- A final gate before shipping a large change, complementing
  `/codex:adversarial-review` with another model family's blind spots.

Do not use it for routine decisions. **One second opinion per decision** —
never loop models against each other.

## How to Call

Always through the shared wrapper, always read-only, with no model pinned (the
plug-in profile resolves the newest model of its default family on every call;
`--top` selects the top family only when the user asks for it):

```bash
python3 .claude/skills/_shared/cli_consult.py --cli antigravity --read-only \
  --prompt-file <path> --label second-opinion --caller <your agent name>
```

`--read-only` runs `agy` in plan mode with session deny rules; a read-only run
that edits a file is reported as a failure. Prompt templates and result
handling: `.claude/skills/antigravity-system/references/second-opinion.md`.

## Prompt Contract (Always Include)

1. The decision under review (single sentence)
2. The proposal being examined (the design/plan, or the two competing options)
3. Constraints the proposal must satisfy
4. Explicit ask: "identify flaws, risks, and superior alternatives — do not
   restate the proposal"
5. Output format (structured markdown sections)

## Conflict Resolution

Antigravity's output is one reviewer's opinion. The main agent synthesizes:
where Codex and Antigravity agree, proceed; where they disagree on a
high-impact decision that evidence cannot settle, surface both positions to the
user with a recommendation (or escalate to `fable-advisor`) — never resolve it
with another model round-trip.

Ask Antigravity in English; the user-facing report follows root `AGENTS.md`
`## Conventions` and `.claude/rules/language.md`.
