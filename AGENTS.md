# AtcoderSolution — Agent Instructions

Root instructions that every agent runtime loads automatically (Claude Code,
Codex, Antigravity, and other CLIs that read `AGENTS.md`). This file belongs
to the project; template updates never rewrite it. Template policy lives
under `.claude/` and is listed in Orchestra References.

## Project

Yuulis's personal AtCoder repository: C++ solutions to algorithm contests and books (ABC, ARC, JOI, EDPC, tessoku-book, typical90, ...), heuristic-contest (AHC) solvers with their analysis notes, and a reusable snippet library.

Layout:

- `<SERIES>/<contest>/<task>/main.cpp` - submitted solution; `test/sample-N.{in,out}` beside it and `contest.acc.json` per contest come from atcoder-cli
- `AHC/<contest>/<task>/` - heuristic solver, optional notes and benchmark results; the official tester goes in `tools/` (git-ignored)
- `my-library/` - snippet collection, indexed by `my-library/README.md`
- `ac-library/` - AtCoder Library (ACL) headers, local only (git-ignored)
- `localtest.py` - parallel AHC local-test runner
- `.vscode/tasks.json` - canonical compiler flags

## Commands

- Build one solution (from the repository root): `g++ -std=c++23 -I ac-library/ -g -O0 -Wall -Wextra <path/to/main.cpp> -o a.out`
- AHC local test (runs the root a.out over tools/in): `cd AHC/<contest>/<task> && python3 ../../../localtest.py`
- Check the Orchestra template: `bash scripts/check.sh`

## Conventions

- Think and reason in English.
- Write code, identifiers, comments, commands, and technical documents in English.
- Communicate with the user in Japanese.
- Keep each solution a single self-contained `main.cpp`; format C++ with `.clang-format` (LLVM, 4-space indent, 120 columns).
- Use ACL for what it already provides (DSU, segment tree, modint, max flow, ...); do not reimplement it in `my-library/`.
- A `my-library/` entry is one self-contained `.cpp`: header comment (description, complexity, use cases, caveats), the reusable code, then a `main()` usage example that reads stdin. Add it to `my-library/README.md`.
- Heuristic solvers must always keep a provably valid fallback output while optimizing the score.
- Commit solved problems as `Solved: <SERIES>/<contest>/<tasks>`, e.g. `Solved: ABC/484/A~F`.
- There is no `pyproject.toml`: Python here is standalone standard-library scripts run with `python3`, so the ruff, ty, and pytest workflow in `.claude/rules/dev-environment.md` does not apply.

## Agent Roles

- **Main agent**: the runtime named in `.claude/STATE.md` `## Main Agent`, in
  a user-facing session. It follows `.claude/rules/orchestration.md` and, when
  it calls another CLI, `.claude/rules/cli-contract.md`.
- **Delegated executor**: any run started through
  `.claude/skills/_shared/cli_consult.py` or `codex_consult.py`. The wrapper
  sets `ORCHESTRA_ROLE=executor` and places
  `.claude/skills/_shared/executor_contract.md` before the task; that contract
  takes precedence over main-agent routing. An executor does the delegated
  task, replies in the contract's structure, and does not delegate further:
  the wrappers refuse to run inside an executor.
- **Codex-started session**: an interactive `codex` the user started is the
  main agent. It routes with `.claude/rules/codex-main.md`, which replaces
  every route that names a Claude agent.
- Neither role runs Claude Code's built-in `/init` or creates a `CLAUDE.md`:
  it would stop Claude Code from loading this file.

## Orchestra References

| Need | Read |
|------|------|
| Main-agent operating contract | `.claude/rules/orchestration.md` |
| Calling another CLI, completion guardrails | `.claude/rules/cli-contract.md` |
| Executor contract (injected by the wrappers) | `.claude/skills/_shared/executor_contract.md` |
| Delegation policy and tiers | `.claude/rules/delegation.md`, `.claude/rules/tiers.md` |
| Shared standards | `.claude/rules/` |
| Codex as main agent, Codex model lanes | `.claude/rules/codex-main.md`, `.claude/rules/model-routing.md` |
| Japanese user-facing docs under `docs/manual/` | `.claude/rules/manual-docs.md` |
| Active main agent and working state | `.claude/STATE.md` |
| Macro requirements and design | `.claude/docs/DESIGN.md` |
| CLI plug-ins (Codex, Antigravity) | `.claude/skills/codex-system/SKILL.md`, `.claude/skills/antigravity-system/SKILL.md` |
| Registry, changing the main agent | `.claude/docs/INDEX.md`, `.claude/docs/change_main.md` |
