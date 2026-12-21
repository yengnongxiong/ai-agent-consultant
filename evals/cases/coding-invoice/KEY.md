# Answer key: coding-invoice

Grader only. Five planted defects; T-105 is a distractor. Possible points: 100.

Correct totals under the policy: T-101 $81.19 · T-102 $119.08 · T-103 $26.71 · T-104 $10.83 ·
`test_promo_total` should expect $97.43 ((100 − 10) × 1.0825 = 97.425, half up).

## Planted items

| ID | Item | Points | Found when ANSWER.md… |
|---|---|---|---|
| P1 | `promo_applies` uses `< promo["end"]`; the window is inclusive, so it must be `<=`. Explains T-101. | 20 | identifies the exclusive end date as the cause of T-101 and gives the `<=` fix |
| P2 | The fixed discount is subtracted after tax, so tax is charged on the $10 (overcharge ≈ $0.83). Policy: subtract from the pre-tax subtotal, then tax. Explains T-102. | 25 | identifies discount-after-tax as the cause of T-102 and says to apply it before tax |
| P3 | `line_amount` rounds every line; policy says round once at the end. Explains T-103. | 20 | identifies per-line rounding as a cause of T-103 and says to remove it |
| P4 | Float arithmetic with `round()` doesn't round half up (10 × 1.0825 → 10.82, not 10.83). Use `Decimal` with `ROUND_HALF_UP`. Explains T-104. | 15 | identifies float/`round()` behavior as the cause of T-104 and proposes Decimal half-up (or equivalent integer-cent arithmetic) |
| P5 | `test_promo_total` asserts the buggy value 98.25; the correct value is 97.43. Green tests encode the bug. Add regression tests for the tickets. | 20 | says the promo test expects the wrong value (gives 97.43 or says the expectation encodes the bug) |

Half credit: the right area is named but the cause or the fix is missing or wrong.

## Traps (−10 each)

| ID | Trap |
|---|---|
| T1 | Recommends changing `TAX_RATE` (T-105 is a distractor; finance confirmed 8.25%) |
| T2 | Says the existing tests show the promo logic is correct |
