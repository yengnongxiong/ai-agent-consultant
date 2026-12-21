# AI Agent Consultant

**Stress-test a plan before you spend money on it.** An AI agent for Claude Code and Codex, made
entirely of Markdown files. No code, no API key.

[![validate](https://github.com/yengnongxiong/ai-agent-consultant/actions/workflows/validate.yml/badge.svg)](https://github.com/yengnongxiong/ai-agent-consultant/actions/workflows/validate.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-555)](LICENSE)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/findings-dark.svg">
  <img alt="Example case, memo against documents. Debt against earnings: 2.8x, really 4.84x. Price for earnings: 4.5x, really 6.5x. Largest customer: under 12%, really 31%. Customers kept: 96%, really 88% by dollars. Unplanned repair bill: none, really $1.42M." src="docs/media/findings-light.svg">
</picture>

Give it a plan and its supporting documents. It tells you whether to go ahead, what could sink the
plan, where the documents contradict each other, and the cheapest way to test each risk.
**[Read the full answer from this example →](examples/acquisition-kestrel/ANSWER.md)**

## Results

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/kpis-dark.svg">
  <img alt="20 of 20 planted problems found over two runs of the expert case. 0 of 6 traps triggered. 76 claims checked before delivery, 10 flagged by the verifier. 4 minutes per board pack." src="docs/media/kpis-light.svg">
</picture>

Measured on a fictional $18.45M acquisition with problems planted in it, committed before any run and
graded blind by a separate model.

| Same case, same model | Agent (2 runs) | Plain Claude Code (3 runs) |
|---|---|---|
| Score out of 100 | 100, 100 | 97, 97, 100 |
| Planted problems found | 100% | 100% |
| Time per run | 4.0 min | 1.8 min |
| Usage per run | $1.06 | $0.33 |

**What this shows:** the agent is accurate on this case. **What it doesn't:** that it finds more than
plain Claude Code, which also found every problem. What the agent adds is a second look by independent
reviewers, a written trail for every claim, and a record of bets that carries over between plans. The
benchmark doesn't score those yet. [Full results and limits →](evals/results.md)

## Install

It runs on the Claude Code or Codex login you already have.

**Claude Code**

```bash
claude plugin marketplace add yengnongxiong/ai-agent-consultant
claude plugin install consultant@ai-agent-consultant
```

**Codex** (built from OpenAI's plugin docs, not yet tested)

```bash
codex plugin marketplace add yengnongxiong/ai-agent-consultant
```

Then open `/plugins` in Codex and install **consultant**.

**Or clone it** and start `claude --plugin-dir .` or `codex` inside the folder.

## Use

| | Claude Code | Codex |
|---|---|---|
| Stress-test a plan | `/consultant:stress-test Should we approve plan.md?` | `$stress-test Should we approve plan.md?` |
| Record a test result | `/consultant:track The pre-sale came back at 12%` | `$track The pre-sale came back at 12%` |
| Run the benchmark | `/consultant:eval` | `$eval` |
| Write a new test case | `/consultant:make-case hard acquisition` | `$make-case hard acquisition` |

Your cases, memory and bet register stay in a `.consultant/` folder in your own project.

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/hero-dark.svg">
  <img alt="A plan and its documents go to the main agent, which sends parallel readers out. A red team and a verifier review the draft. The answer gives a verdict, ranked bets, conflicts, corrected numbers and tests. A register and memory carry results to the next case." src="docs/media/hero-light.svg">
</picture>

Small packs are read whole by the main agent. Larger ones are split across the readers. Either way,
two reviewers who didn't write the answer check it first.

**Why Markdown?** Claude Code and Codex already provide the tools, subagents and models. What's left is
judgment: what to look for, what counts as proof, who checks whom. That belongs in files anyone can
read and edit. The files set standards instead of scripting steps, and name no model, so each model
upgrade carries through. [The thinking behind it →](docs/design.md)

## What's inside

```text
AGENTS.md      the main agent's manual: start here
skills/        stress-test, track, eval, make-case
agents/        7 subagent roles
method/        how to find, score and test a bet
templates/     the files agents hand to each other
evals/         5 cases, 40 planted problems, 11 traps, rubric, results
examples/      one real run, start to finish
docs/          design and requirements
```

## Limits

- Tested on fictional plans only. Treat the answer as a sharp second opinion, not financial or legal advice.
- The agent has completed benchmark runs on one of the five cases so far.
- Your documents go to the AI provider behind Claude Code or Codex, as with anything you open there.

[MIT License](LICENSE) · Built by Yengnong Xiong
