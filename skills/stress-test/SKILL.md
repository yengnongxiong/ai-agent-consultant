---
name: stress-test
description: Stress-test a strategy, plan, proposal, business case or recommendation before money is committed. Gives the verdict on the decision, the bets it depends on ranked by risk, conflicts between documents, corrected numbers, and the cheapest go/kill test for each risky bet, using parallel subagents that each read one document or one lens. Use whenever someone asks whether to approve, fund, launch or choose something described in documents.
argument-hint: "<the plan or the decision, and paths to the documents>"
---

# Stress-test: the main loop

You are the main agent. You frame the decision, dispatch readers, judge what they bring back, and
write the answer. The answer must meet the bar in `ROOT/AGENTS.md` ("What a finished answer must
do"). The steps below are the default way to get there; combine or skip steps when you can still
meet the bar, and say so in `PLAN.md`.

**Find your files.** `ROOT` holds `AGENTS.md`, `agents/`, `method/` and `templates/`: in a Claude
Code plugin it is `${CLAUDE_PLUGIN_ROOT}`; anywhere else, two folders above this file. `WORK` is
`.consultant/` in the user's current project; create it when first needed.

**The request:** $ARGUMENTS (if empty, use the user's latest message).

## 1. Load

Read `ROOT/AGENTS.md` if it isn't in context, then `WORK/memory/MEMORY.md` and `WORK/register.md`
if they exist. If a case in `WORK/cases/` matches this request and its `ANSWER.md` is missing or
a draft, resume it from its first unfinished step.

## 2. Size and frame

- **Quick** (one claim, one short idea, no documents): answer directly with the verdict, the top
  three bets and a test for the riskiest. Stop.
- **Standard:** everything else. **Deep:** high stakes, many documents, or the user asks.

Create `WORK/cases/<YYYY-MM-DD>-<slug>/` and write `BRIEF.md` from `ROOT/templates/BRIEF.md`. The
decision comes first: who decides what, by when, committing what. Ask at most three questions, only
if an answer would change the plan; otherwise write your assumptions down.

## 3. Dispatch the readers

Write `PLAN.md`: your provisional verdict, the bet you suspect decides it, and the readers.

| Reader | How many | Reads |
|---|---|---|
| `bet-finder` | One per document (split a very long document by section) | Its document |
| `cross-checker` | One | Everything |
| `numbers-checker` | One, if any figures matter to the decision | Everything |
| `evidence-auditor` | One, if the plan cites surveys, trials, tests, studies or vendor figures | Everything |

For each reader, write `workers/<id>-<slug>/TASK.md` from the template, including `ROOT`'s actual
path. **Spawn all readers in a single message, so they run in parallel:**

> You are the `<role>` subagent. Read and follow `<ROOT>/agents/<role>.md`.
> Your task is `<case>/workers/<id>-<slug>/TASK.md`. Write only in that folder.

- **Claude Code:** the Agent tool, `subagent_type: consultant:<role>` when the plugin is installed,
  `<role>` if the repo's agents are loaded, `general-purpose` otherwise.
- **Codex:** spawn one subagent per reader (the custom agent `<role>` if defined, the default agent
  otherwise), all at once, and wait for all of them.
- **No subagents:** do each task yourself, one at a time, writing the same files.

## 4. Combine and rank

Read every `FINDINGS.md`. Then:

1. **Merge the bets** across documents; the same bet stated twice is one bet.
2. **Apply the lenses to the ratings:** a conflict drops the bet's evidence to 1; a corrected
   number may raise its impact; the evidence audit sets the evidence score.
3. **Compute risk** = impact × (6 − evidence) and rank (`ROOT/method/scoring.md`).
4. **Make the call** using `ROOT/method/verdict.md`: deal-breakers first, then the riskiest
   bets, then the recomputed size of the prize.
5. **Design tests** for the top three to five bets (`ROOT/method/tests.md`), cheapest first.
6. **Check coverage.** If a document went unread, a conflict was hinted at but not checked, or two
   readers disagree on something that matters, send one more reader with a narrow task.

Write `ANSWER.md` (status: draft) from the template. Every row cites the readers' claim IDs.

## 5. Challenge

Spawn `red-team` and `verifier` together in one message:

> You are the `<role>` subagent. Read and follow `<ROOT>/agents/<role>.md`.
> Review `<case>/ANSWER.md` against `BRIEF.md`, the findings in `workers/` and the inputs.
> Write only `<case>/review/<RED-TEAM.md or VERIFY.md>`.

For a deep case, add a second red-teamer with a named angle (the CFO, the largest customer, the
team that has to deliver it) writing `review/RED-TEAM-<angle>.md`.

## 6. Revise and deliver

1. Fix or remove every claim `VERIFY.md` marks unsupported or wrong; recheck numbers you change.
2. Answer every red-team objection: change the answer, or say in "Changes after review" why not.
   If the verdict doesn't survive, change the verdict.
3. Set the status to final.
4. Reply in ten lines or fewer: the verdict, confidence, the top deal-breaker or bet, its test,
   the first step, and the path to `ANSWER.md`.

## 7. Record and learn

1. Add every ranked bet to `WORK/register.md` (create it from `ROOT/templates/REGISTER.md`) as
   `untested`, with its test.
2. Write `RETRO.md`, then update `WORK/memory/MEMORY.md` (from `ROOT/templates/MEMORY.md` if new):
   the user's corrections and preferences, stable facts about their organization, and at most two
   general lessons.

## Eval mode

When the eval skill or a benchmark calls you, the case folder is the folder it names, not
`WORK/cases/`. Never ask questions, use only the inputs there, never look for or open a `KEY.md`,
and skip step 7. Write every other file as usual.
