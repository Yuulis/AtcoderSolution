# Design Document — 要件定義書 (Requirements & Macro Design)

> **Role:** Macro-level requirements and design — *what* this project builds and *why*.
> Written at `/start-project`, kept current by `/design-tracker` (also invoked from `/checkpointing`).
>
> **Document map:** Shared rules → [rules/](../rules/) ·
> Project bootstrap → [AGENTS.md](../../AGENTS.md) · State → [STATE.md](../STATE.md) ·
> Main-agent contract → [rules/orchestration.md](../rules/orchestration.md) ·
> CLI contract → [rules/cli-contract.md](../rules/cli-contract.md) ·
> Micro work progress (latest 5 checkpoints) → [PROGRESS.md](../../PROGRESS.md)

## 背景・目的 (Background & Purpose)

<!-- Why does this project exist? What problem does it solve, for whom?
     State the business/technical context and the goal in a few sentences. -->

This repository contains competitive-programming solutions for AtCoder: algorithm contests and practice books, heuristic contests (AHC), and a reusable snippet library.

## スコープ (Scope)

### In Scope

<!-- What this project explicitly delivers. -->

- Contest and practice solutions, one directory per task
- AHC solvers with analysis notes and local benchmark results
- `my-library/`: self-contained snippets for algorithms ACL does not provide


### Out of Scope

<!-- What is explicitly NOT covered, to prevent scope creep. -->

- Reimplementing features ACL already provides


## 機能要件 (Functional Requirements)

<!-- What the system must do. Each requirement gets a stable ID (FR-1, FR-2, ...). -->

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|

## 非機能要件 (Non-Functional Requirements)

<!-- Quality attributes: performance, availability, security, maintainability, etc.
     Prefer measurable targets in the Metric column. -->

| Category | Requirement | Metric / Target |
|----------|-------------|-----------------|
| Correctness | Heuristic solutions keep a provably valid fallback while optimizing the contest score | Every local test case yields a valid output |

## アーキテクチャ (Architecture)

<!-- High-level architecture: components, data flow, boundaries.
     Add a diagram or description here. -->

### Agent Roles

| Agent | Role | Responsibilities |
|-------|------|------------------|
| | | |

### Patterns & Approaches

| Pattern | Purpose | Notes |
|---------|---------|-------|
| Connected peeling | Construct a complete permutation solution while protecting fixed cells | Used by AHC068 A |
| One-slime BFS routing | Route a tower's top slime to its nest through cells below height 8 | Baseline for AHC072 A; use only distance-one jumps |
| Homogeneous packet routing | Aggregate same-color slimes on directed jump trees and compare pickup tours | AHC072 A; select complete per-color plans and search color orders within 1.4 seconds |
| Exact flow-count annealing | Rewire collection trees and swap child order using an exact operation-count simulation | AHC072 A; emit and validate the best tree after optimization |
| Masked multi-color collection | Collect nearby-nest colors together, uncover home colors, then distribute top runs | AHC072 A; reserve one slot and compare completed group plans against separate plans |
| Ordered packet subset DP | Optimize at most seven selected slimes on a directed fixed-scaffold graph and retain two-color block order | AHC072 A; use homogeneous fallback when nest barriers prevent ordered collection |
| Cached color-subset DAG | Reuse complete plans keyed by processed colors and newly returned colors, then compose the shortest complete path | AHC072 A; unprocessed towers remain in their initial state |
| Multi-strategy selection | Compare several deterministic valid constructions on the actual input | Output only the shortest construction |

## 技術選定 (Tech Stack & Rationale)

<!-- Chosen technologies and why. Record alternatives considered. -->

| Area | Technology | Rationale | Alternatives Considered |
|------|------------|-----------|-------------------------|
| Solutions | C++23 with g++ | Flags used by the build task in `.vscode/tasks.json` |  |
| Data structures and algorithms | AtCoder Library (ACL) plus `my-library/` | ACL is used as is; `my-library/` covers only what ACL lacks | Reimplementing ACL features |
| AHC evaluation | `localtest.py` with the official Rust tester | Runs many seeds in parallel and records scores as CSV |  |

## 制約 (Constraints)

<!-- Technical, organizational, regulatory, or resource constraints. -->

- Each submission is a single C++ source file.
- Official AHC tools and ACL are local only and git-ignored.


## Key Decisions

<!-- Durable architectural/design decisions. Append-only log. -->

| Decision | Rationale | Alternatives Considered | Date |
|----------|-----------|------------------------|------|
| Solve AHC068 A by articulation-safe boundary peeling and BFS macro moves | Guarantees completion in at most 79,800 operations while exploiting long rectangle swaps | Adjacent-only tree routing, unrestricted greedy fixing, global Manhattan hill climbing | 2026-07-18 |
| Peel AHC068 cells by rooted wall-aware grid-distance shells and rank rectangle side effects with macro/grid potentials | Preserves compact active regions around walls and reduced the local mean from 1607.90 to 1207.83 operations | Geometric boundaries, fixed directional sweeps, Manhattan-distance and correct-card-first ranking | 2026-07-18 |
| Solve AHC072 A initially by routing one top slime at a time with BFS | Simple legal baseline that returned every slime in the local 100 cases | Multi-slime long jumps and global planning | 2026-10-02 |
| Optimize AHC072 A with weighted Steiner-style collection trees, pickup tours, and optional scaffolds | Shares transport operations while preserving fixed other-color towers; validate every completed output with the official Rust tester | Mixed-color MST-potential greediness and a shared routing tree were worse locally | 2026-10-02 |
| Extend AHC072 A with exact tree annealing and adaptive two-/three-color collection | Local score evaluation chooses beneficial color groups; reserved capacity guarantees nest-distribution routing | Reordering the first version's transfer dependency graph did not improve local scores | 2026-10-02 |
| Add AHC072 A seven-slime subset DP, ordered two-color packets, and cached color-order DP | Exact aggregation in a bounded fixed-scaffold model and complete-plan composition reduce local operation totals while retaining valid fallbacks | Whole-packet nest tours, multi-root forests, marginal-capacity trees, and agglomerative collection were tested; selective shared-prefix routing remains open | 2026-10-02 |
| Document the AHC068 theory in Japanese with direct mappings to C++ functions | Makes the proof and implementation strategy easier to follow together | English-only theory without code-level explanation | 2026-07-18 |

## TODO / Open Questions

<!-- Open design questions and deferred decisions for this project. -->

## Changelog

| Date | Changes |
|------|---------|
| 2026-10-02 | Implemented AHC072 v3 packet and color-subset DPs; reduced operation totals by 5.39% on 100 supplied cases, 4.56% on 200 held-out cases, and 4.04% on 40 stress cases; 301 improvements, 6 ties, 33 regressions, all outputs valid; seed 0 is 51 operations versus the reported 43-operation target |
| 2026-10-02 | Recorded the AHC072 v2 official score of 30,676,483,114 and 50-case absolute-score sum of 15,124; preserved the submitted source and noted the reported seed-0 target of 43 operations versus v2's 54 |
| 2026-10-02 | Recorded the AHC072 v1 official score of 28,473,861,517 and 50-case absolute-score sum of 16,160; v2 adaptive color groups and exact tree annealing reduced the local mean from 313.46 to 289.56, with 338 improvements and 2 ties across 340 validated cases |
| 2026-10-02 | Added AHC072 A packet transport and per-color plan selection under a 1.4-second search cutoff; reduced the local 100-case mean from 902.36 to 313.46 operations, validated 340 cases with the Rust tester, and documented theory and CSV benchmarks |
| 2026-07-18 | Upgraded AHC068 A to rooted grid-distance peeling and dual wall-aware operation metrics; local 150-case projection reached about 965.6M |
| 2026-10-02 | Added AHC072 A single-slime BFS baseline and local Python absolute-score validation |
| 2026-07-18 | Localized the AHC068 theory and added implementation-level explanations |
| 2026-07-18 | Recorded the AHC068 A connected-peeling and multi-strategy design |
