# Playbook: strategy

For strategy drafts, business plans, go-to-market plans, pricing, reorganizations and investment
cases. The job is not to rewrite the plan. It is to find the beliefs the plan depends on, rank them
by risk, and design the cheapest test that could prove each one wrong before money is committed.

## Standard branches

| Branch | Question | Notes |
|---|---|---|
| One per document | What does this document bet on, and how well does it support each bet? | Parallel. With one long document, split by section instead. |
| Contradictions | Where do the documents (or sections) disagree? | Needs every document; it can run in the first wave. |
| Numbers | Do the figures add up, and which ones are assumed rather than measured? | Recompute every derived number. |
| Outside view | What usually happens to plans like this? | Only when the web is allowed; label it as outside evidence. |

## Finding the bets

A bet is a belief that, if false, makes the plan fail or badly underperform. Look hardest at:

- **Because-clauses.** "Contractors will sign up *because* they trust their reps."
- **Future tense stated as fact.** "Customers will…", "competitors won't…", "margin rises to…"
- **Numbers without a source,** and survey intent presented as behavior ("38% said they would pay").
- **Capacity claims.** "The existing team can build it", "we'll hire 20 in Q1."
- **Timing claims about others.** "Rivals won't respond for 12 months."
- **Data-readiness claims.** "Our data is clean enough to…"
- **Incentives.** Whoever has to make the plan work: are they paid to?

State each bet so it could be proven false ("At least 30% of the top 500 accounts will pay
$49/month within six months"), not as a theme ("customer demand").

## Rating and ranking

For each bet:

- **Impact, 1 to 5:** how badly the plan fails if the bet is wrong.
- **Evidence, 1 to 5:** how well the documents support it. 1 means asserted with nothing behind
  it; 5 means measured on real behavior.
- **Lens:** desirability (do they want it?), viability (does the money work?), feasibility (can we
  build or deliver it?), or readiness (can the organization absorb it now?).
- **Risk = impact × (6 − evidence).** Show the two ratings beside every score so a reader can
  disagree with an input instead of distrusting the output. Break ties by impact.

## Designing tests

For each of the top three to five bets: the cheapest, fastest experiment that could prove it wrong.

| Field | What to write |
|---|---|
| Method | What you actually do (a pre-sale, a fake-door page, a data audit, a pilot) |
| Metric | The one number you watch |
| Go | The result that says proceed |
| Kill | The result that says stop or redesign, decided before the test runs |
| Duration | About two weeks; longer only if unavoidable |

Prefer tests of behavior (people paying, signing, using) over tests of opinion (surveys, interviews).
Thresholds are starting points: say so, so the team sets its own before seeing results.

## Contradictions

Quote both sides, each from its source. Explain why both can't hold, and which bet the
contradiction threatens. The most valuable ones hide in different documents written by different
teams: a hiring plan against a hiring freeze, "data is clean" against an audit that found errors.

## Output additions to ANSWER.md

1. A ranked table: risk, bet, lens, impact, evidence, the quote it rests on.
2. Tests for the top bets, using the fields above.
3. Contradictions, with both quotes.
4. The headline is the bet most likely to sink the plan, plus what to prove first.
