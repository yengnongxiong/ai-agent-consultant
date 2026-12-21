# Designing tests

For each of the riskiest bets: the cheapest, fastest test that could prove it **false**.

## Fields

| Field | What to write |
|---|---|
| Bet | The bet it tests, by ID |
| Method | What you actually do |
| Metric | The one number you watch |
| Go | The result that says proceed |
| Kill | The result that says stop or redesign, set before the test runs |
| Duration | About two weeks; longer only if the risk can only show up later (say why) |
| Cost | Rough money and people time |

## Principles

- **Behavior beats opinion.** People paying, signing, switching or using, over people saying.
- **Test where the risk lives.** In the season, segment and conditions where the bet would fail.
- **Cheapest first.** A document check or a phone call to legal can kill a bet for free. Do those
  before pilots.
- **Set the lines before looking.** Thresholds you suggest are starting points; say so, and let
  the team set its own before results arrive.

## Catalog

| Test | Good for |
|---|---|
| Document or contract check | Capacity, legal and contractual bets; often settles them in a day |
| Data audit on a sample | "Our data is clean" |
| Pre-sale or paid commitment | Willingness to pay |
| Fake-door or waitlist page | Demand for a feature or product |
| Concierge or manual pilot | Whether the value is real before building |
| Holdout or staged rollout | Effect of a change on churn or behavior |
| Vendor proof in your conditions | Rated performance claims |
| Expert or reference call | Feasibility and timelines |
| Back-test on history | Forecasts and models |
