---
name: eval
description: Run the strategy-risk consultant's evaluation environment. Solves eval cases in isolated run folders, has a separate grader score each answer against its hidden key, records the rewards, and turns training-case misses into general lessons in memory. Use when asked to evaluate, benchmark or test the agent, or to check a change to the method or a role.
argument-hint: "[case ids | train | test | all] [runs per case] [fresh]"
---

# Eval: run the environment

`ROOT` and `WORK` are as defined in the stress-test skill: `ROOT` holds `AGENTS.md` (in a Claude Code
plugin, `${CLAUDE_PLUGIN_ROOT}`; otherwise two folders above this file), and `WORK` is
`.consultant/` in the current project.

**Arguments:** $ARGUMENTS. Defaults: all cases, 1 run each, memory on. `fresh` means solvers
ignore `WORK/memory/`, which gives a clean baseline.

## 1. Set up

1. Read `ROOT/evals/README.md`, `ROOT/evals/rubric.md` and `ROOT/evals/cases/INDEX.md`. Also look
   for user-made cases in `WORK/evals/cases/`.
2. Pick the cases. Create a run folder `WORK/evals/<YYYY-MM-DD-HHMM>/`.
3. For each case and each run, create `<run>/<case>-r<n>/` and copy in the case's `PROMPT.md` and
   `inputs/` folder. **Never copy, open or read `KEY.md`.** You are a solver until step 3.

## 2. Solve

The solver for each run folder follows `ROOT/skills/stress-test/SKILL.md` in **eval mode**, with that
run folder as its case folder and `PROMPT.md` as the problem.

- **If your subagents can spawn subagents** (Claude Code can), spawn one solver per run folder, all
  in one message, so cases run in parallel:
  > You are a solver. Follow `<ROOT>/skills/stress-test/SKILL.md` in eval mode. Your case folder is
  > `<run folder>` and the problem is its `PROMPT.md`. <"Ignore WORK/memory." if fresh>
  > Reply with one line: the verdict in your ANSWER.md.
- **Otherwise,** solve each run folder yourself, one after another, finishing each completely
  before starting the next.

## 3. Grade

Spawn one `grader` per run folder, all in one message:

> You are the `grader` subagent. Read and follow `<ROOT>/agents/grader.md`.
> Grade `<run folder>/ANSWER.md` against `<ROOT>/evals/cases/<case>/KEY.md` (or the user-made case's
> key) using `<ROOT>/evals/rubric.md`. The inputs are in `<run folder>/inputs/`.
> Write `<run folder>/SCORE.md`.

## 4. Record

1. From each `SCORE.md`, read the reward, items found and traps triggered.
2. Append one row per run to `WORK/evals/results.md` (create it with this header if missing):

   ```markdown
   | Date | Run | Case | Split | Reward | Items found | Traps | Memory | Agent version |
   |---|---|---|---|---|---|---|---|---|
   ```

   For the agent version, use `git -C <ROOT> rev-parse --short HEAD` if it works, otherwise the
   version in `ROOT/.claude-plugin/plugin.json`.

## 5. Learn (train cases only)

For each **train** case, read the "Diagnosis" section of its `SCORE.md` and write at most one
lesson into `WORK/memory/MEMORY.md` under "Lessons", tagged `(eval <run>, train)`. A lesson names a
habit that would help on a *different* plan: "Cross-check every plan's staffing claims against
any HR or workforce document", not "Corvane has a hiring freeze". Never copy answer-key content.

For **test** cases, read only the reward line. Don't read their diagnoses and don't write lessons
from them; they exist to measure whether the lessons transfer.

## 6. Report

Reply with a table of rewards per case, the mean per split, the change against the previous run
in `WORK/evals/results.md`, and the lessons you saved. If you are running inside the agent's own
repository, offer to add the rows to `ROOT/evals/results.md`.
