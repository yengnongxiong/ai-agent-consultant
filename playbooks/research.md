# Playbook: research

For questions that need evidence gathered and weighed: market questions, technical comparisons,
literature, "what is true about X". The goal is the best-supported answer with honest uncertainty,
not the longest list of sources.

## Standard branches

Split the question into two to six sub-questions whose answers together settle it. A useful
default:

| Branch | Question |
|---|---|
| Core facts | What do the strongest sources say about the central question? |
| Disconfirming | What is the best evidence against the leading hypothesis? Search for the opposite. |
| Numbers | Which figures matter, where do they come from, and do they agree? |
| Context | What changed recently, and what is specific to the user's situation? |

## Weighing sources

Rank evidence: measured data and primary sources, then independent analysis, then expert opinion,
then vendor or advocacy claims, then anecdotes. For every source note:

- **Date.** Old results about fast-moving things (prices, product capability, regulation) may be
  wrong now. Say how old each key source is.
- **Interest.** Does the source gain if you believe it? A manufacturer's spec sheet is a claim, not
  a measurement.
- **Independence.** Two articles quoting the same study are one source.
- **Conditions.** A result measured under different conditions than the user's may not transfer.

A key claim needs at least two independent sources, or an explicit note that it rests on one.
When sources conflict, explain the conflict (different dates, conditions, methods or interests)
instead of averaging it away.

## Working without the web

If the host has no web tools, or the prompt rules them out, work from the provided material only,
and say so in the answer. Don't fill gaps from memory as if it were evidence; label it as
background knowledge.

## Output additions to ANSWER.md

1. The answer, with a confidence level and what drives it.
2. An evidence table: claim, source, date, type (measured, independent, vendor, anecdote), agrees or conflicts.
3. What is unknown, and what would settle it.
