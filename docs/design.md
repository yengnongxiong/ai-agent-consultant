# Why it's built this way

This page explains the thinking behind the agent: why it is folders and Markdown, and why each
rule in [`AGENTS.md`](../AGENTS.md) exists.

## 1. The host already is the agent runtime

An agent is a model, a loop that lets it act, tools, and context. Claude Code and Codex already
ship the first three: a strong model, a well-tested agent loop, file and shell tools, web access,
subagents that run in parallel, and a permission system. Writing that again in Python means
maintaining a weaker copy of what the host does better.

What the host *doesn't* know is how to work a particular kind of problem well, and what it learned
last time. Both of those are text. So this agent is text: a folder of Markdown files the host reads.

That buys several things:

| Property | Why it matters |
|---|---|
| **No runtime to maintain** | Nothing to install, no API keys, no dependency upgrades. The host's improvements arrive for free. |
| **Portable** | The same files run on Claude Code and Codex, and on any host that reads skills and can spawn subagents. |
| **Readable by anyone** | A strategist can read and edit the strategy playbook. No code review needed to change how the agent thinks. |
| **Diffable** | Every behavior change is a visible line in git, so it can be reviewed and reverted. |
| **Measurable** | Because behavior lives in files, you can change one file, rerun the evals, and see the effect. |

The idea comes from a view shared by engineers who build coding agents: the strongest agents are a
capable model given a well-organized folder of instructions, skills and context, not a framework.

## 2. Folders are the interfaces

Each file in [`templates/`](../templates/) is a contract between two agents. The main agent writes
`TASK.md`; a worker reads it and writes `FINDINGS.md`; the reviewers read the draft and write
`RED-TEAM.md` and `VERIFY.md`.

Every worker owns exactly one folder and writes nowhere else. That one rule gives:

- **Safe parallelism without locks.** Two workers can never overwrite each other.
- **An audit trail.** Every claim in the answer traces to a worker's file and from there to a quote,
  a line of code or a command's output.
- **Resumability.** A crashed or compacted session restarts from the case folder alone.
- **Debuggability.** When an answer is wrong, the folder shows where: a branch nobody planned, a
  finding lost in synthesis, a receipt the verifier missed.

## 3. Context is the scarce resource

A long agent run fails when the main context fills with detail. So:

- **Progressive disclosure.** Only `AGENTS.md` (about 100 lines) is always loaded. A skill loads
  when it's invoked, a playbook only for its problem type, a role only inside its subagent.
- **Three-line returns.** Workers reply with verdict, confidence and one sentence. Their detail
  stays on disk, where the main agent reads only what it needs.
- **Excerpts, not libraries.** The main agent pastes the relevant part of a playbook into each
  `TASK.md`, so workers don't load knowledge they won't use.

## 4. Hypothesis first, then try to kill it

The loop borrows from how strong consultants work: answer first, then structure the work to test
the answer. The main agent writes its best guess before gathering evidence, splits the question
into branches that cover it without overlapping, and gives each branch **kill evidence**: what the
worker would find if the guess were wrong. Workers look for that first.

This counters the most common failure of language models on open problems: finding the first
plausible answer and decorating it with support.

## 5. Receipts, and a separate checker

Models fabricate quotes and miscopy numbers, and they're bad at catching their own mistakes in
the same context that made them. So every claim carries a receipt (an exact quote, a `file:line`,
a command and its output, or a dated URL), and a **verifier** with a fresh context opens each
source and checks it.

The first version of this project did that check in Python, which is stricter. Moving to Markdown
traded that strictness for generality: the verifier can check code, numbers and web sources, not
only quotes. The trade is measured, not assumed: the rubric penalizes every fabricated quote or
misstated number in the final answer.

## 6. A red team with no stake in the answer

Asking the context that wrote a draft to critique it produces mild edits. A separate red-team
agent, told to argue the strongest case against the draft and run a pre-mortem, finds different
problems: the skipped option, the constraint in the appendix, the claim carrying the most weight
on the least support.

## 7. Right-size everything

Subagents cost tokens and time. The first rule is to answer quick questions directly, and the loop
lets the main agent work a small problem's branches itself. In a pilot run on a 20-line billing
module, the agent did exactly that: it worked the branches inline and spent its subagents on review.

## 8. Memory that stays useful

Memory is one Markdown file per project, read at the start of every run, capped at about 150 lines.
It holds three kinds of entry: the user's preferences, stable context, and general lessons. The
rules keep it from rotting. Lessons must transfer to other problems, a new entry replaces any old
one it contradicts, the user's corrections outrank everything, and nothing secret or
answer-key-derived is saved. Lessons that keep proving useful get promoted into a playbook by a
maintainer, where they become part of the reviewed, versioned agent.

## 9. Evals make it engineering, not vibes

A prompt change that "feels better" often isn't. The [evaluation environment](../evals/README.md)
turns the agent into something you can measure: cases with planted answers and traps, a grader that
must quote the answer for every point, and a train/test split so the learning loop can't simply
memorize. The [benchmark](../evals/results.md) compares the agent with plain Claude Code on the same
model, isolated and graded blind.

## Trade-offs

- **Cost and time.** The full loop uses several times the tokens of a single pass. The benchmark
  reports both, so you can judge whether the gain is worth it for your problem.
- **Model-checked receipts.** A verifier agent is less strict than code. The rubric's fabrication
  check measures how often that matters.
- **Instructions, not enforcement.** "Write only in your folder" and "never open `KEY.md`" are
  rules the model follows, not sandboxes. The benchmark removes the keys from the agent's copy
  entirely, so its scores don't depend on the agent obeying.
