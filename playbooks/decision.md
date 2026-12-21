# Playbook: decision

For choosing between options: vendors, architectures, hires, locations, whether to launch. A good
decision memo makes the choice, shows what would flip it, and proposes the most reversible first step.

## Frame

In `BRIEF.md`, write:

- **The options,** always including "do nothing or delay" and, where one exists, a hybrid or
  phased option.
- **Must-haves:** criteria that disqualify an option outright (legal, contractual, safety, hard
  deadlines). Check these first; they decide more than scoring does.
- **Nice-to-haves,** with rough weights.
- **Reversibility:** is this a one-way door (expensive to undo) or a two-way door? One-way doors
  deserve the deep size.

## Standard branches

| Branch | Question |
|---|---|
| One per option | What is the best honest case for this option, and what disqualifies or weakens it? |
| Constraints sweep | Which must-haves, deadlines, contracts or policies in the inputs bear on any option? |
| Cost of each option | What is the full cost: setup, recurring, switching, people's time, and the cost of being late? |

The constraints sweep matters most. Deal-breakers usually hide in a document nobody connected to
the decision: a customer contract, a calendar, an appendix of terms.

## Deciding

1. Drop options that fail a must-have, and quote the constraint that kills each one.
2. Compare the rest on the weighted criteria, with ranges rather than false precision.
3. Run a pre-mortem on the leading option.
4. Recommend one option, name what would flip the recommendation, and propose the most
   reversible first step (a pilot, a shorter contract, a phased start).

## Output additions to ANSWER.md

1. The recommendation and the one reason that decides it.
2. An options table: each option, must-haves passed or failed (with quotes), full cost, key risk.
3. What would change the decision.
4. The first step and its pass/fail line.
