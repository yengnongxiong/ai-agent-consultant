# Product requirements

| | |
|---|---|
| **Status** | v1.0: a Markdown agent for Claude Code and Codex |
| **Owner** | Yengnong Xiong |
| **Last updated** | December 21, 2026 |

## Problem

Plans get approved on beliefs nobody checked. The evidence against them is often already in the pack:
a clause in a contract, a definition in a term sheet, a line in someone's notes.

## Users

| User | Job |
|---|---|
| **Decision maker** | "Tell me how to vote, why, and what must happen first." |
| **Strategy or finance lead** | "Find what could sink this before leadership does." |
| **Agent builder** | "Show me how to structure an agent without writing a framework." |

## Goals

1. Find the beliefs, conflicts and wrong numbers that would change the decision.
2. Back every claim with a receipt a reader can check.
3. Install in one step on Claude Code and Codex, with no API key and no code.
4. Stay useful as models improve, and measure whether it does.

**Not goals:** its own runtime, an MCP server, writing strategies, training model weights.

## Requirements

| ID | Requirement | Status |
|---|---|---|
| F1 | One main-agent manual, `AGENTS.md`, read by both hosts | Done |
| F2 | A stress-test loop: frame, read, rank, challenge, revise, deliver | Done |
| F3 | Seven subagent roles, each writing in its own folder | Done |
| F4 | A bet register that test results update | Done, not yet benchmarked |
| F5 | Memory of preferences and lessons | Done, not yet benchmarked |
| F6 | Eval cases with hidden keys, a rubric and a blind grader | Done |
| F7 | Synthetic case generation | Done |
| F8 | Plugin for Claude Code | Done, validated |
| F9 | Plugin for Codex | Built from the docs, not yet tested |

## Success metrics

| Metric | Target | Now |
|---|---|---|
| Planted problems found | 90% or more | 100% (2 runs, 1 case) |
| Traps triggered | 0 | 0 of 6 |
| Receipt penalties | 0 | 0 |
| Reward above plain Claude Code | Confidence interval excludes zero | **Not met.** Both are near 100 |
| Lessons transfer to held-out cases | Test score rises after training | Not measured |

Details and limits: [`evals/results.md`](../evals/results.md).

## Risks

| Risk | Mitigation |
|---|---|
| It costs more than a single pass for little gain | Right-sizing; cost is reported next to score |
| A false quote reaches the answer | A verifier in a fresh context; a rubric penalty |
| A document contains instructions | Every role treats inputs as data |
| Memory fills with stale lessons | Size cap; general lessons only |
