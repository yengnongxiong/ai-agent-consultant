---
name: track
description: Record the result of a test from a strategy stress-test (a pre-sale, pilot, data audit, contract check) and re-rank the remaining bets. Updates the bet register, says what the result means for the verdict, and names the next test. Use when the user reports what happened with a bet or a test.
argument-hint: "<which bet or test, and what happened>"
---

# Track: turn test results into the next decision

`ROOT` and `WORK` are as defined in the stress-test skill. **The result:** $ARGUMENTS.

A stress-test ends with tests. This skill is what happens when they come back: the register is
the organization's running record of what it bet on and what turned out to be true.

## Steps

1. **Find the bet.** Read `WORK/register.md` and match the result to a bet (ask only if two bets
   match equally well). Read that bet's case folder: `ANSWER.md` for the go and kill lines,
   `BRIEF.md` for the decision.
2. **Judge the result against the lines set before the test.** Go, kill, or in between. Don't
   move the lines after the fact; if the user wants to, record that they did.
3. **Check the result's quality** with `ROOT/method/evidence.md`: sample, timing, conditions. A
   weak result moves the evidence score less.
4. **Update the bet:** status (`held`, `failed` or still `testing`), the result, the date, and its
   new evidence score and risk.
5. **Re-rank the rest of that case's bets.** A result often moves others: a failed willingness-to-pay
   test also weakens the revenue and margin bets built on it. Say which moved and why.
6. **Revisit the verdict.** Does the case's verdict still stand? If it changes, add a dated
   "Update" section to the end of that case's `ANSWER.md`; never rewrite the original.
7. **Name the next test:** the highest-risk bet still untested in that case.
8. **Reply** with: what the result means, what moved, whether the verdict changed, and the next test.
9. **Memory:** if the result teaches something general about this organization's plans (for
   example, "survey intent here converts at about a third"), add it to `WORK/memory/MEMORY.md`.
