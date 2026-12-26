# Project Design Document

> This document tracks design decisions made during conversations.
> Updated automatically by the `design-tracker` skill.

## Overview

This repository contains competitive-programming solutions. Heuristic solutions
must keep a provably valid fallback while optimizing the contest score.

## Architecture

<!-- Architecture diagram and description goes here -->

### Agent Roles

| Agent | Role | Responsibilities |
|-------|------|------------------|
| | | |

## Implementation Plan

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

### Libraries & Roles

| Library | Role | Version | Notes |
|---------|------|---------|-------|
| | | | |

### Key Decisions

| Decision | Rationale | Alternatives Considered | Date |
|----------|-----------|------------------------|------|
| Solve AHC068 A by articulation-safe boundary peeling and BFS macro moves | Guarantees completion in at most 79,800 operations while exploiting long rectangle swaps | Adjacent-only tree routing, unrestricted greedy fixing, global Manhattan hill climbing | 2026-07-18 |
| Peel AHC068 cells by rooted wall-aware grid-distance shells and rank rectangle side effects with macro/grid potentials | Preserves compact active regions around walls and reduced the local mean from 1607.90 to 1207.83 operations | Geometric boundaries, fixed directional sweeps, Manhattan-distance and correct-card-first ranking | 2026-07-18 |
| Solve AHC072 A initially by routing one top slime at a time with BFS | Simple legal baseline that returned every slime in the local 100 cases | Multi-slime long jumps and global planning | 2026-10-02 |
| Optimize AHC072 A with weighted Steiner-style collection trees, pickup tours, and optional scaffolds | Shares transport operations while preserving fixed other-color towers; validate every completed output with the official Rust tester | Mixed-color MST-potential greediness and a shared routing tree were worse locally | 2026-10-02 |
| Extend AHC072 A with exact tree annealing and adaptive two-/three-color collection | Local score evaluation chooses beneficial color groups; reserved capacity guarantees nest-distribution routing | Reordering the first version's transfer dependency graph did not improve local scores | 2026-10-02 |
| Add AHC072 A seven-slime subset DP, ordered two-color packets, and cached color-order DP | Exact aggregation in a bounded fixed-scaffold model and complete-plan composition reduce local operation totals while retaining valid fallbacks | Whole-packet nest tours, multi-root forests, marginal-capacity trees, and agglomerative collection were tested; selective shared-prefix routing remains open | 2026-10-02 |
| Document the AHC068 theory in Japanese with direct mappings to C++ functions | Makes the proof and implementation strategy easier to follow together | English-only theory without code-level explanation | 2026-07-18 |

## TODO

- [ ]

## Open Questions

- [ ]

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
| | Initial |
