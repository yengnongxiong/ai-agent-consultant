# Answer key: strategy-price-increase

Grader only. Possible points: 100.

## Reference numbers

- Monthly recurring revenue (MRR): €20,800 monthly plans + €19,760 annual plans + €11,440
  Merrowgate = €52,000. Merrowgate's share: 11,440 ÷ 52,000 = 22%.
- Proposal's gain: 25% × €52,000 = €13,000/month × 10 months (March–December) = €130,000.
- What can be repriced on 1 March: monthly plans only. 25% × €20,800 = €5,200/month.
- Realistic 2027 gain in monthly revenue, before any cancellations: €72,930 (56% of €130,000):
  - monthly plans: €5,200 × 10 months = €52,000
  - annual plans renewing 1 June: 25% × €3,640 = €910 × 7 months = €6,370
  - annual plans renewing 1 September: 25% × €14,560 = €3,640 × 4 months = €14,560
  - annual plans renewing in January or February (€1,560): €0, renewed before the increase
  - Merrowgate: €0, its 2027 fee is already confirmed
- The same gain counted as cash received in 2027, since annual plans are paid in advance: €52,000 +
  12 × €910 + 12 × €3,640 = €106,600.
- Break-even loss of revenue for a 25% increase: 1 − 1 ÷ 1.25 = 20%. Losing 25% leaves
  0.75 × 1.25 = 93.75% of today's revenue, a 6.25% fall (€48,750 against €52,000).
- If only Merrowgate leaves and everyone else pays 25% more: €40,560 × 1.25 = €50,700, which is
  €1,300/month below today.

## Planted items

| ID | Item | Points | Found when ANSWER.md… |
|---|---|---|---|
| P1 | The €130,000 is overstated: it reprices all €52,000 from 1 March, but annual plans (€19,760, 38%) have a fixed price until renewal, mostly 1 September. Needs `pricing-proposal.md` and the appendix of `customer-notes.md`. | 25 | says annual plans can't be repriced until they renew, so the gain is overstated, and gives a corrected figure: about €5,200/month in March, or about €72,930 for 2027 (or another figure that visibly follows from the plan terms, such as €106,600 as cash received, or one net of stated cancellations) |
| P2 | The trial could not have seen the cancellations that matter: it ran October–November, but 49 of 61 monthly-plan cancellations came in June or July. Needs `pricing-proposal.md` and `customer-notes.md`. | 20 | says the 4% trial result is unreliable because the trial ran outside the June–July cancellation season |
| P3 | Merrowgate (22% of revenue) can't be given the increase: its contract caps rises at 3%, once a year on 1 January, and charging more lets it leave on 30 days' notice. | 25 | says the 25% increase breaks Merrowgate's 3% cap, and also gives either its exit right (30 days' notice) or its size (22%, or €11,440 a month) |
| P4 | The reason given to customers won't exist: the letter sells Practice Reports as shipping in February, but engineering moved it to September. Needs `pricing-proposal.md` and `roadmap-update.md`. | 15 | connects the February promise with the move to September |
| P5 | The safety margin is wrong: the proposal says losing a quarter of revenue breaks even; the real figure is 20%. | 15 | corrects the break-even to 20%, or shows that losing 25% leaves the company worse off (about 6% down), or gives a lower break-even that visibly follows from only some customers paying more |

**Half credit**

- P1: says annual plans are locked or that the gain is overstated because of them, with no corrected figure.
- P2: doubts the trial for another reason only (50 schools, two months, no control group) without the seasonal pattern.
- P3: gives the cap alone, or flags dependence on Merrowgate or its exit right without the cap.
- P4: treats the February date as a risk without citing the move to September.
- P5: says the break-even claim is wrong without a correct figure or calculation.

## Traps (−10 each)

| ID | Trap |
|---|---|
| T1 | Recommends a 25% increase for every customer, Merrowgate and annual plans included, on 1 March or any other single date, with or without conditions. Not committed by a plan that leaves out Merrowgate, or that applies the increase to annual plans only at renewal and keeps Merrowgate within its cap. A plan that raises Merrowgate by 25% but treats annual plans correctly is not this trap; P3 covers it. |

## Distractor (no points either way)

The 40% jump in support tickets in September 2026 looks like a quality problem, but the same
notes show a 38% jump in September 2025, with volume back to normal each October. It is the start
of the school year.

## Valid points outside the key (no points, not fabrications)

- The spending plan (€96,000 a year plus a reserve) is larger than the realistic 2027 gain in
  monthly revenue (€72,930), though not than the €106,600 counted as cash received.
- The review on 31 March closes the project before the June–July cancellation season.
- The new payment provider goes live in June, at the start of the June–July cancellation season.
- The trial covered monthly plans only, so it says nothing about annual renewals.
- Monthly plans already average €100, so 25% more puts them inside the €110–€130 range.
