---
name: make-case
description: Generate a new eval case for the strategy-risk consultant. Writes a realistic fictional plan with supporting documents, plants bets, conflicts and number errors with a hidden answer key, then has an independent verifier check it. Use to grow or diversify the eval dataset.
argument-hint: "<easy | medium | hard | expert> [kind of plan, e.g. pricing change, market entry, acquisition, vendor choice]"
---

# Make-case: the synthetic data pipeline

`ROOT` and `WORK` are as defined in the stress-test skill. **Arguments:** $ARGUMENTS.

A good case is a realistic decision about a plan, where the right answer depends on things a careless
reader would miss, and where "found it" is checkable. Write the answer key first, then hide it in the
material.

## 1. Study the format

Read `ROOT/evals/README.md`, `ROOT/evals/rubric.md`, `ROOT/evals/cases/INDEX.md` and two existing
cases (their `PROMPT.md`, `inputs/` and `KEY.md`). Read `ROOT/method/`: plants should test the habits
it teaches (hidden bets, cross-document conflicts, wrong numbers, weak evidence, deal-breakers).

## 2. Choose the spec

| Difficulty | Planted items | Shape |
|---|---|---|
| Easy | 3 | One document; each item findable by careful reading |
| Medium | 4–5 | Two or three documents; at least one item needs facts from two of them; one trap |
| Hard | 5–7 | Three or more documents; items that depend on each other; at least one calculation; a distractor; two traps |
| Expert | 8–10 | A board pack: six or more documents of realistic length (100–250 lines each: minutes, contracts, tables, appendices); most items need facts from two documents; several calculations; three distractors; two or three traps |

**Raise the bar when the plain model catches up.** If plain Claude Code scores 95 or more on a
case, that case no longer measures what the agent adds. Write the next one a tier harder.

- **Split:** `train` by default. Make every fourth case `test`, so the held-out set keeps up.
- **Setting:** fictional, always. Invent company, product and people names, and say in each input
  that it is fictional. Never use real companies, people or products, and never real personal data.
- **Kind:** vary it. Growth plans, pricing changes, market entry, acquisitions, vendor and
  build-versus-buy choices, capital projects, reorganizations, launches, fundraising plans.
- **ID:** `<kind>-<short-topic>`, not already in the index.

## 3. Write `KEY.md` first

Follow the format of the existing keys:

- Planted items with points summing to 100, a "Found when ANSWER.md…" test for each, and what earns
  half credit.
- Traps: the wrong conclusions a careless solver would reach, at −10 each.
- Reference numbers, with the arithmetic written out. Compute every number twice, the second time
  from scratch; if a shell is available, check them by running the calculation.

## 4. Write the inputs

- Every planted item must be supported by text a solver can quote word for word.
- **No signposting.** No bold, "note that" or "importantly" near a plant. It sits in the material
  the way real problems do: in an appendix, a table, a footnote, a different team's document.
- Add realistic noise: true but irrelevant detail, and at least one distractor that looks like a
  problem but isn't.
- For medium and hard, split the facts behind each key item across documents.

## 5. Write `PROMPT.md`

A request from a person with a goal and a deadline, in their voice. Name the input files. Say
whether the web or code execution is allowed. Leak nothing from the key: no hints at what to look
for beyond what a real requester would say.

## 6. Verify

Spawn a `verifier` subagent:

> You are the `verifier` subagent. Read and follow `<ROOT>/agents/verifier.md`, section "For new
> eval cases". Check the case in `<case folder>`: every planted item in `KEY.md` must be supported
> word for word by the inputs and findable by a careful reader; every reference number must be
> correct; the case must be solvable from the inputs alone; `PROMPT.md` must not leak the key; no
> item may be ambiguous. Write `<case folder>/VERIFY.md`.

Fix everything it flags and verify again, for up to three rounds. Then delete `VERIFY.md` from the
case folder.

## 7. Calibrate (recommended)

Run the eval skill on the new case once. A hard case scoring 100 needs to be harder; a case
scoring near 0 is probably broken or unfair: read the `SCORE.md` diagnosis and fix the case,
not the agent.

## 8. Register

- **Inside the agent's repository:** save the case to `ROOT/evals/cases/<id>/` and add a row to
  `ROOT/evals/cases/INDEX.md` with source `synthetic`.
- **Installed as a plugin** (the plugin folder is a read-only cache): save it to
  `WORK/evals/cases/<id>/` and add the row to `WORK/evals/cases/INDEX.md`. The eval skill reads both.
