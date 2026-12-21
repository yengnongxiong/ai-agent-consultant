# Benchmark results

December 20–21, 2026. Model: Claude Sonnet 5.5 for both sides. Grader: Claude Opus 5.5, blind.
[Protocol](README.md#benchmark-protocol) · [Rubric](rubric.md)

## The short version

- The agent found **20 of 20** planted problems over two runs of the expert case, with no traps
  triggered and no receipt penalties.
- **Plain Claude Code found all 10 on that case too.** It scored 97, 97 and 100; the agent scored 100 and 100.
  Two points on one case is not evidence that the agent finds more.
- The agent cost 3.2 times as much and took 2.3 times as long.

## Same case, same model

`acquisition-kestrel`: 7 documents and a 151-row data file, 10 planted problems, 3 traps. The case and
its key were [committed](https://github.com/yengnongxiong/ai-agent-consultant/commit/7850fa5) before any run.

| | Agent | Plain Claude Code |
|---|---|---|
| Runs | 2 | 3 |
| Reward (0–100) | 100, 100 | 97, 97, 100 |
| Planted problems found | 20 of 20 | 30 of 30 |
| Traps triggered | 0 of 6 | 0 of 9 |
| Receipt penalties | 0 | 3 points in each of two runs |
| Usage per run | $1.06 | $0.33 |
| Time per run | 4.0 min | 1.8 min |

Usage is the API-equivalent figure Claude Code reports. The runs used a normal subscription, not an API key.

The agent's own verifier checked 76 claims in run 1 before delivery. It passed 66 and flagged 10: 8
unsupported and 2 wrong ([`VERIFY.md`](../examples/acquisition-kestrel/review/VERIFY.md)).

## Plain Claude Code on every case

| Case | Difficulty | Runs | Mean reward |
|---|---|---|---|
| `strategy-corvane` | medium | 3 | 100 |
| `strategy-price-increase` | medium | 3 | 100 |
| `research-heat-pumps` | hard | 3 | 100 |
| `decision-wms` | hard | 3 | 97.7 |
| `acquisition-kestrel` | expert | 3 | 98.0 |
| **All** | | **15** | **99.1** |

It found 99.6% of planted items and triggered none of 33 traps. These cases are too easy to separate the
two sides: with a score this close to 100, there's almost nothing left to win.

## What wasn't measured

- **The agent on the other four cases.** All 12 runs were cut off by a subscription usage limit. Three
  had written a draft but not finished; none were graded.
- **The parallel readers.** In both expert runs the main agent judged the pack small enough to read
  whole, and used subagents only for the red team and the verifier. Large packs, where separate
  readers should matter most, are untested.
- **What the rubric ignores.** The ranked bets, go/kill tests, review files and bet register aren't
  scored, so this says nothing about whether they help.
- **Codex.** Every run used Claude Code.
- **Grader consistency.** No answer was graded twice.

Other limits: the cases are fictional, and the agent's author wrote them with Claude's help. The
grader is also a Claude model. An earlier general-purpose version is not reported: it tied with plain
Claude Code on a coding case since removed, and its strategy runs were never graded.

## Next

1. A pack too long to read in one pass (100+ pages), to test the parallel readers.
2. The agent on the four remaining cases, three runs each.
3. A second grade on a sample, to measure agreement.
