# Model Routing Addendum (Tier 2 Sub-Lanes)

Fork-local addendum to `.claude/rules/tiers.md`. *Which tier* handles a task is
decided by `.claude/rules/orchestration.md`, `.claude/rules/delegation.md`, and
`tiers.md`; this file only picks the Codex model family and reasoning effort
*inside* Tier 2 `sol`.

No model version is pinned anywhere. `.claude/skills/_shared/model_resolver.py`
resolves a family to the newest model in the Codex CLI's own catalog on every
call (`.claude/skills/codex-system/SKILL.md` "Model Policy"), so a lane names a
family, never an ID. Retired models and aliases are deleted, not kept as
fallbacks.

## Codex Sub-Lanes

| Lane | Selection | Effort | Use for |
|------|-----------|--------|---------|
| Sol (default) | profile family `sol` (no flag) | `high` | Every Tier 2 call unless a row below applies: design, planning, review, complex implementation, debugging. |
| Luna (bulk) | `--family luna` | `high` | High-volume mechanical work whose answers are mechanically checkable: classification, fixed-field extraction, short transforms and summaries. Anything that needs judgment goes back to Sol. |
| Astra (explicit only) | `--top` (the profile's top family `astra`) | `high` | Only when the user explicitly names it. Never selected automatically. |

```bash
# Sol (default): family and effort come from .claude/skills/codex-system/cli.json
python3 .claude/skills/_shared/codex_consult.py --prompt-file <path> --sandbox read-only

# Luna: bulk mechanical work
python3 .claude/skills/_shared/codex_consult.py --prompt-file <path> \
  --family luna --label bulk

# See what each lane resolves to on this machine, without running Codex
python3 .claude/skills/_shared/model_resolver.py --cli codex
python3 .claude/skills/_shared/model_resolver.py --cli codex --family luna
```

When the catalog has no model of the requested family, the resolver reports it
instead of substituting another family: fix the lane, do not pin an ID.

## Codex-Started Mode

When the user starts `codex` interactively, Codex is the main agent
(`.claude/rules/codex-main.md`). The lanes keep their meaning, but who calls
them changes:

- **Sol** is the main agent itself and keeps every judgment task; it no longer
  needs a wrapper call to reach Sol.
- **Luna** is the only delegate, called with the Luna command above (add
  `--caller codex-main`). Luna's result is verified by Sol like any Tier 2 result.
- **Astra** and efforts above `high` stay explicit-only. With no
  `fable-advisor` in this mode, a stuck task goes back to the user.

Whoever calls the wrapper, the callee is an executor: `codex_consult.py` puts
`.claude/skills/_shared/executor_contract.md` before the prompt and sets
`ORCHESTRA_ROLE=executor`. Luna therefore cannot delegate further: a PreToolUse
hook denies sub-agent tools and agent-CLI commands, both wrappers refuse to run,
and a nested `codex` / `claude` cannot start (`.claude/rules/codex-main.md`
"Executor Enforcement").

## Effort Policy

- Default reasoning effort is `high`: `.claude/skills/codex-system/cli.json`
  `model_policy.effort` (upstream ships `xhigh`; this fork lowers it — see
  `.claude/docs/DESIGN.md`). Callers do not override it.
- `xhigh`, `max`, and `ultra` are used only when the user explicitly asks for
  them: `--effort <level>`. The same applies to `--top` (Astra).
- Lowering effort (`low`, `medium`) for a cheap, narrow question is allowed.
- `/codex:rescue` uses the local Codex config; pass `--model` / `--effort` only
  under the same rules.

## Fast Mode

Fast mode is Codex's Fast service tier: the same model, faster output, more
usage per token. The wrapper never selects it on its own; the delegating agent
(a Claude main agent or subagent, or a Codex-started main) adds `--fast` to a
call, and `codex_consult.py` then sends `--config service_tier=fast`.

Add `--fast` to a **Luna** call only when one of these holds:

- The caller is blocked on the result: a foreground call whose output the next
  step depends on.
- A large parallel Luna batch sits on the critical path the user is waiting
  for.

Never add it for background work, for calls whose latency does not matter, or
for Sol or Astra calls, unless the user explicitly asks for it.

- **Cost.** On a ChatGPT sign-in, Fast on Luna-class models counts 2.5x
  against the plan's included usage; on credits it is 2x. It applies to the
  whole call, including the roughly 14k-token wrapper and contract overhead
  every call sends.
- **Benefit is not guaranteed.** The wrapper sends Fast only when the resolved
  model's catalog entry advertises a Fast tier; otherwise it warns
  (`fast mode skipped: …`) and the call runs at the standard tier. Even when
  sent, the server may silently serve `codex exec` at the standard tier
  ([openai/codex#32191](https://github.com/openai/codex/issues/32191), open;
  not verified either way for the installed CLI). The payload's
  `service_tier` records what was requested, not what the server granted.
- **Inherited tier.** Toggling `/fast` in an interactive `codex` session
  persists `service_tier` in the user's Codex config
  (`$CODEX_HOME/config.toml`, default `~/.codex/config.toml`), and every
  wrapper call then inherits it, Sol and Astra included. No documented value
  forces the standard tier, so the wrapper cannot undo it; it reads that file
  (read-only) and warns, with `service_tier_source: "inherited"`. When the
  warning appears, tell the user; only they remove the key.

## Settings

No model variable lives in `.claude/settings.json` `env`: `CODEX_MODEL`,
`CODEX_MODEL_LUNA`, `CODEX_MODEL_ASTRA`, and `ANTIGRAVITY_MODEL` were removed.
An exported `CODEX_MODEL` is still honoured by `codex_consult.py` as an explicit
pin, with a warning; leave it unset. `CLAUDE_CODE_SUBAGENT_MODEL` (`sonnet`) is
the fallback for subagents that name no model; per-invocation `model` and agent
frontmatter `model` take precedence over it.
