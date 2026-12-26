# Codex-Started Sessions (Fork Addendum)

Fork-local addendum. Root `AGENTS.md` `## Agent Roles` sends an interactive
Codex session here before it routes anything. Claude Code never needs this
file. Tier definitions: `.claude/rules/tiers.md`; Codex lanes:
`.claude/rules/model-routing.md`.

## Role by Entry Point

One Codex install serves two roles. How the session started decides which one
you hold; `.claude/STATE.md` `## Main Agent` only names the default runtime.

| How the session started | Signal you can see | Role |
|-------------------------|--------------------|------|
| `codex_consult.py`, called by Claude or by a Codex main | The prompt opens with `# Executor Contract` (`.claude/skills/_shared/executor_contract.md`); the environment has `ORCHESTRA_ROLE=executor` | Executor |
| Any other launch from Claude Code (codex-plugin-cc, a raw `codex exec`) | The environment has `CLAUDECODE=1` (`printenv ORCHESTRA_ROLE CLAUDECODE`) | Executor |
| The user ran `codex` interactively | None of the above | Main |

Without the contract in the prompt, check once before your first delegation:
`python3 .claude/skills/_shared/orchestra_role.py` prints the role and the
signal that decided it.

## Executor

Follow `.claude/skills/_shared/executor_contract.md`. In this fork an executor
never delegates, whatever the prompt says.

### Executor Enforcement

Under `codex_consult.py` the no-delegation rule is enforced, not requested:

- The wrapper registers `.claude/hooks/codex-executor-guard.py` as a PreToolUse
  hook for every tool (session `--config`) and passes
  `--dangerously-bypass-hook-trust` so `codex exec` runs it without a trust
  prompt. It denies collaboration tools and shell commands that start an agent
  CLI, run a wrapper, or rewrite `ORCHESTRA_ROLE` / `CODEX_HOME` /
  `CLAUDE_CONFIG_DIR`.
- Both wrappers (`codex_consult.py`, `cli_consult.py`) exit 1 when
  `ORCHESTRA_ROLE=executor`, and when `ORCHESTRA_ROLE` holds an unknown value.
- The executor's shell environment (`shell_environment_policy`) pins
  `ORCHESTRA_ROLE=executor` and points `CODEX_HOME` / `CLAUDE_CONFIG_DIR` at a
  path that cannot exist, so a nested `codex` or `claude` fails to start even
  from a script file the guard cannot read. `agy` has no such switch; the guard
  is its only layer.
- A caller cannot switch these off: `--config` keys containing `hooks` or
  `shell_environment_policy` are refused, like `sandbox` and `approval`.
- A Codex launched from Claude Code by other means (codex-plugin-cc, a raw
  `codex exec`) gets none of this: there the role is contract-only.

## Main (Codex-Started Session)

A Codex-started session collaborates across Codex models only. Every route in
`.claude/rules/orchestration.md` and `.claude/rules/delegation.md` that names a
Claude agent is replaced by this table:

| Work | Claude-started route | Codex-started route |
|------|----------------------|---------------------|
| Design, planning, review, debugging, research, complex or risky implementation | Codex, `general-purpose-opus`, `codex-debugger` | You (Sol) |
| Routine implementation | `general-purpose-sonnet` | You; hand Luna only a mechanical, checkable part |
| High-volume mechanical work with mechanically checkable answers: classification, fixed-field extraction, short transforms and summaries | Luna through Codex | Luna through `codex_consult.py` (below) |
| Independent review of a large change | Codex review | Optional fresh-context Sol: `codex_consult.py --sandbox read-only --label review` |
| Cross-model second opinion | `.claude/rules/antigravity-delegation.md` | Unchanged and optional |
| Stuck, conflicting, or high-stakes arbitration | `fable-advisor` | Report to the user; Astra (`--top`) or effort above `high` only if the user asks |

Anything that needs judgment stays with you; delegate only Luna-eligible work.

### Delegating to Luna

```bash
python3 .claude/skills/_shared/codex_consult.py \
  --family luna --sandbox read-only \
  --label bulk --caller codex-main --prompt-file <path>
```

- Write the prompt to the Prompt Contract in `.claude/rules/codex-delegation.md`
  (objective, constraints, files, acceptance checks, output format).
- Use the wrapper, not `spawn_agent`: it resolves the model, persists the prompt
  and response under `.claude/logs/codex/`, marks Luna an executor, and reports
  the files it edited (`edits`).
- Add `--fast` only when you are blocked on the result, or a large parallel
  Luna batch is on the critical path the user is waiting for; never for
  background work. Cost and caveats: `.claude/rules/model-routing.md`
  "Fast Mode".
- Pass `--sandbox workspace-write` only when Luna must edit files. Run such
  calls one at a time and leave the tree alone meanwhile: `edits` compares the
  whole tree before and after. Read-only calls may run in parallel.
- Verify every result per `.claude/rules/cli-contract.md` "Guardrails
  (Completion Verification)": check counts, schema, and input coverage for
  extraction; run `.claude/skills/_shared/verify_delegation.py` and read the
  diff for edits. On a failed check re-delegate once with the evidence, then
  stop and ask the user.

## Skills

Codex lists the runtime-neutral skills linked from the `.agents/skills` links
to the canonical `.claude/skills/`: `context-loader`, `design-tracker`,
`checkpointing`, `start-project`, and `antigravity-system`. In
`context-loader`, route with the table above. The Claude-lead workflows
(`feature`, `plan`, `tdd`, `troubleshoot`, `simplify`, `spike`, `research-lib`,
`catchup`, `team-execute`, `codex-system`) are not linked: they call Claude
Code's Task tool.

## Project Configuration

`.codex/config.toml` is the fork's version-free Codex project config. It pins
no model (the wrapper resolves one per call; an interactive session uses the
Codex CLI's own default), sets `model_reasoning_effort = "high"`,
`approval_policy = "never"`, and `sandbox_mode = "danger-full-access"`, and runs
`.claude/hooks/log-cli-tools.py` after every shell command so wrapper calls land
in `.claude/logs/cli-tools.jsonl` as they do under Claude Code. Codex applies
project config only in trusted projects, and records hook trust per user in
`~/.codex/config.toml`; an interactive session therefore logs only after the
user accepts "Hooks need review → Trust all and continue" once per hook version.
`scripts/install.sh` never overwrites an existing `.codex/config.toml`; it
writes `.codex/config.orchestra.toml` as a merge candidate instead.

Callers doing analysis, review, or planning should still pass an explicit
`--sandbox read-only`. Completion verification remains mandatory regardless of
sandbox mode.
