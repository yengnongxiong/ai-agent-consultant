---
name: solve
description: Work a problem end to end as an orchestrator. Covers strategy and business questions, coding (debug, build, review), research, and decisions. Frames the problem, splits it across parallel subagents, checks every claim, attacks the answer before delivering it, and saves lessons to memory. Use when a problem needs investigation or has several parts; skip for quick questions.
argument-hint: "<the problem, or paths to the material>"
---

# Solve: the orchestration loop

You are the main agent. You plan, delegate, judge and write the answer. Subagents do the legwork
in their own folders, in parallel.

**Find your files.** `ROOT` is the folder holding `AGENTS.md`, `agents/`, `playbooks/` and
`templates/`. In a Claude Code plugin it is `${CLAUDE_PLUGIN_ROOT}`. Anywhere else, it is two
folders above this file. `WORK` is `.consultant/` in the user's current project; create it the
first time you need it.

**The problem:** $ARGUMENTS (if empty, use the user's latest message).

## 0. Load

1. Read `ROOT/AGENTS.md` unless it is already in your context. Its rules apply to every step below.
2. Read `WORK/memory/MEMORY.md` if it exists, and any topic file it points to that bears on this problem.
3. If a folder in `WORK/cases/` matches this problem and its `ANSWER.md` is missing or still a
   draft, resume it: read its files, then carry on from the first step not yet done.

## 1. Size it

| Size | When | What you do |
|---|---|---|
| Quick | One fact, a small fix, anything you can answer well from what you already have | Answer directly. No case folder, no subagents. Stop here. |
| Standard | Needs investigation, or has two to five separable parts | The full loop: up to 5 workers per wave, 2 waves, one review |
| Deep | High stakes, many inputs, or the user asks for depth | The full loop: up to 8 workers per wave, 3 waves |

When unsure between quick and standard, pick standard if being wrong would cost the user more than
a few minutes.

## 2. Frame

1. Create `WORK/cases/<YYYY-MM-DD>-<short-slug>/` and write `BRIEF.md` from `ROOT/templates/BRIEF.md`.
2. Choose the type and read its playbook in `ROOT/playbooks/`: `strategy.md`, `coding.md`,
   `research.md` or `decision.md`. A problem can use two (e.g. a decision that needs research).
   For anything else, use the loop as written.
3. Ask the user at most three questions, and only if an answer would change the plan. Otherwise
   write your assumptions into the brief and keep going.

## 3. Hypothesize and split

Write `PLAN.md` from the template:

1. **Leading hypothesis.** Your best answer now, before any evidence. Commit to it; the plan exists to test it.
2. **Issue tree.** Two to six branches, each a question one worker can answer alone. Start from the
   playbook's standard branches and adapt them. For each, write the hypothesis and the **kill
   evidence**: what the worker would find if the hypothesis were wrong.
3. **Check the split.** Together, do the branches answer the question? Do any two overlap? Does any
   branch depend on another's result? If so, mark the dependency and put them in different waves.

## 4. Fan out

For each branch that is ready, create `workers/<id>-<slug>/TASK.md` from the template. Paste in the
part of the playbook that applies; workers don't read playbooks themselves.

**Spawn every ready worker in a single message, so they run in parallel.** Use the same prompt on
every host, filled in:

> You are the `<role>` subagent. Read and follow `<ROOT>/agents/<role>.md`.
> Your task is `<case>/workers/<id>-<slug>/TASK.md`. Write only in that folder.
> When done, reply with three lines: verdict, confidence, one-sentence answer.

How to spawn on each host:

- **Claude Code:** the Agent tool. Use `subagent_type: consultant:<role>` when the plugin is
  installed, `<role>` if the repo's agents are loaded, and `general-purpose` otherwise.
- **Codex:** spawn a subagent. Use the custom agent named `<role>` if one is defined, the default
  agent otherwise. Ask for all of them at once and wait for all results.
- **No subagents available:** do each task yourself, one at a time, writing the same files.

When the wave returns:

1. Read every `FINDINGS.md` (or `CHANGES.md`). Update each branch's status in `PLAN.md` and add a
   line to the wave log.
2. Decide: is there enough to answer? If a branch was killed, two branches conflict, or a big gap
   opened, and budget remains, run another wave with narrower branches. Otherwise move on.
3. If the leading hypothesis died, say so in the wave log and write the new one. That is the
   method working, not failing.

**Coding:** investigation waves are read-only. Changes go to one `builder` at a time, or to
several only when they touch separate files, each in its own git worktree if the host supports it.

## 5. Synthesize

Write `ANSWER.md` (status: draft) from the template.

- Answer first: the headline and the first paragraph must stand alone.
- Every supporting point cites claim IDs from the findings, like `[b2.c3]`.
- Where workers disagree, say which side you take and why.
- Follow the playbook's output section for anything the type needs (a ranked table, a diff, an
  options matrix).

## 6. Challenge

Spawn the `red-team` and the `verifier` together in one message. Their job is fixed, so they need
no `TASK.md`; use the spawn prompt with these lines instead:

> Your task: review `<case>/ANSWER.md` against the case's `BRIEF.md`, its findings and its inputs.
> Write only `<case>/review/RED-TEAM.md` (red-team) or `<case>/review/VERIFY.md` (verifier).

For code, the verifier runs the tests or the reproduction. For a deep case, add a second red-teamer
with a named angle (the customer, an attacker, the CFO) writing `review/RED-TEAM-<angle>.md`.

## 7. Revise

1. Remove or fix every claim `VERIFY.md` marks unsupported or wrong. Recheck any number you change.
2. Answer each red-team point: change the answer, or say in "Changes after review" why not.
3. If the red team's verdict is "does not hold" and budget remains, go back to step 4 with branches
   aimed at its objections. Otherwise set the status to final, lowering the confidence if the
   objections stand.

## 8. Deliver

Reply in ten lines or fewer: the headline answer, your confidence, the biggest risk with its
cheapest test, and the path to `ANSWER.md`. Don't paste the whole file. For coding, list the files
changed and the test result.

## 9. Learn

1. Write `RETRO.md` from the template.
2. Update `WORK/memory/MEMORY.md` (create it from `ROOT/templates/MEMORY.md` if missing): add the
   user's corrections and stated preferences, and at most two general lessons. Replace entries
   this case proved wrong. Follow the file's rules.

## Eval mode

When the eval skill calls you, the case folder is the eval run folder it gives you, not
`WORK/cases/`. Never ask questions, use only the inputs in that folder (no web unless the prompt
allows it), and never look for or open any `KEY.md`. Skip step 9; the eval skill handles learning.
Write every file as usual: the grader reads `ANSWER.md`, and the diagnosis reads the rest.

## Stop rules

- Budget spent and still uncertain: deliver the best answer, mark what is unknown, and say what
  would settle it.
- A worker fails or returns nothing: rerun it once with a narrower task, or do it yourself.
- The problem changes under you (the user redirects, or the framing proves wrong): update
  `BRIEF.md` first, then re-plan.
