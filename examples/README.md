# Example: one real run

[`acquisition-kestrel/`](acquisition-kestrel/) is the agent's first run on the
[acquisition case](../evals/cases/acquisition-kestrel/), unedited. It was chosen because it was run 1,
not because it was the best. The company is fictional.

| Read | To see |
|---|---|
| [`ANSWER.md`](acquisition-kestrel/ANSWER.md) | The deliverable: vote no, why, what to pay, what must happen first |
| [`BRIEF.md`](acquisition-kestrel/BRIEF.md), [`PLAN.md`](acquisition-kestrel/PLAN.md) | How it framed the decision and split the work |
| [`review/RED-TEAM.md`](acquisition-kestrel/review/RED-TEAM.md) | The attack on the draft |
| [`review/VERIFY.md`](acquisition-kestrel/review/VERIFY.md) | Every claim checked against its source |

**What to notice**

- **It right-sized.** The pack is short, so the main agent read it whole and skipped the parallel
  readers. It kept the two independent reviewers.
- **Review changed the answer.** It added the 2027 renewal risk, the $3M holdback and the bank's second
  covenant, and fixed two misquotes. See "Changes after review" in the answer.
- **It isn't perfect.** The answer says it dropped a claim about the 3.00x step-down, but a sentence
  making that claim is still in section 1.

The case's prompt and inputs are in the case folder. A small calculation script the agent wrote for
itself (`calc.py`) is left out.
