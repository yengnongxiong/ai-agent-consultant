# Why it's built this way

## 1. The host already is the agent runtime

An agent is a model, a loop that lets it act, tools and context. Claude Code and Codex ship the
first three: a strong model, a tested loop, file and shell tools, parallel subagents and
permissions. Rebuilding that in Python means maintaining a weaker copy of it.

What the host doesn't have is a **method** for a particular job and a **memory** of what happened
last time. Both are text, so this agent is text: a folder of Markdown the host reads. Nothing to
install, no API keys, nothing to upgrade. It's portable across hosts, readable by the strategists
who use it, and every change to its behavior is a reviewable line in git.

## 2. A specialist, not a generalist

An early version of this repo was a general problem solver: strategy, coding, research, decisions.
In a pilot, both it and plain Claude Code scored 100 out of 100 on a coding case. A general method
adds little where the model is already good on its own.

Strategy risk is different. The failure isn't a lack of intelligence but a lack of *coverage*: the
clause in a customer contract, the hiring freeze in another team's review, the trial that ran in
the wrong season. Catching those takes a method built for that job:

| Method file | What it encodes |
|---|---|
| [`bets.md`](../method/bets.md) | The twelve places plans hide their bets, and how to state each one so it could be proven false |
| [`scoring.md`](../method/scoring.md) | Anchored 1–5 scales for impact and evidence, four lenses, and `risk = impact × (6 − evidence)` |
| [`cross-checking.md`](../method/cross-checking.md) | Check every commitment in the plan against every constraint elsewhere |
| [`numbers.md`](../method/numbers.md) | Rebuild the bridge; work out who can actually change on the plan's date; break-even, rated-vs-actual, full cost |
| [`evidence.md`](../method/evidence.md) | An evidence ladder, and the questions that expose a weak trial or a vendor claim |
| [`tests.md`](../method/tests.md) | Cheapest test that could prove a bet false, with go/kill lines set in advance |
| [`verdict.md`](../method/verdict.md) | Deal-breakers first, then risk, then the recomputed prize, then reversibility |

## 3. One reader per document, one per lens

Long, multi-document inputs dilute attention: the single pass reads the main plan closely and
skims the rest. So the main agent sends a **bet-finder** to every document and three readers
across all of them: a **cross-checker** for conflicts and deal-breakers, a **numbers-checker** that
recomputes every figure, and an **evidence-auditor** that judges what each survey, trial and
vendor figure can carry. They run in parallel, each in its own folder.

That folder rule does four jobs: parallel work never collides, every claim traces back to a
reader's file and from there to a quote, a crashed session resumes from disk, and a wrong answer
shows where it went wrong.

## 4. Checks with no stake in the answer

A context that wrote a draft is poor at catching its own mistakes. So the draft goes to two fresh
contexts at once: a **verifier** that opens every cited source and recomputes every number, and a
**red team** that plays the skeptical board member and runs a pre-mortem. The main agent must fix
what they find or say why not.

## 5. Context is the scarce resource

Only `AGENTS.md` (about 130 lines) is always loaded. A skill loads when invoked, a role only
inside its subagent, a method file only where it's needed. Readers reply in three lines; their
detail stays on disk for the main agent to read selectively.

## 6. The work continues after the answer

A stress-test ends with tests, so the agent keeps a **bet register**: every ranked bet, its test
and its result, across cases and months. The `track` skill records a result, moves the bets it
affects, and revisits the verdict. Over time the register becomes the organization's own evidence:
how often its survey intent turned into purchases, which teams' timelines held.

## 7. Built to stay strong as models get stronger

A framework that compensates for a weak model becomes a ceiling on a strong one. This agent is
designed so its value doesn't shrink as the model improves:

| Principle | How it shows up |
|---|---|
| **Standards, not scripts** | `AGENTS.md` opens with the bar a finished answer must meet. The skills' steps are defaults; a better model may compress them as long as it meets the bar. |
| **Value that isn't intelligence** | Independent checks in fresh contexts, a dedicated reader for every document, the user's organizational memory, a register that tracks results over months, receipts an executive can audit. A smarter model needs all of these just as much. |
| **No pinned model** | Every role inherits the host's model, so each upgrade arrives automatically. |
| **A benchmark that moves** | When plain Claude Code starts acing a case, the case is too easy to measure anything: `make-case` writes harder ones. |
| **Cut what stops paying** | The benchmark measures the agent against the plain model on the same cases. A step that stops improving the score gets removed. |

## 8. Measure, don't guess

The [evaluation environment](../evals/README.md) turns prompt changes into numbers: fictional cases
with planted bets, conflicts and traps, a grader that must quote the answer for every point, and a
train/test split so lessons in memory can't simply memorize answers. The
[benchmark](../evals/results.md) runs the agent and plain Claude Code on the same model, isolated
and graded blind.

## Trade-offs

- **Cost and time.** The full loop costs several times a single pass. The results report both.
- **Model-checked receipts.** A verifier agent is less strict than code; the rubric's fabrication
  check measures how often that matters.
- **Instructions, not sandboxes.** Folder rules are followed by the model, not enforced. The
  benchmark removes answer keys from the agent's copy entirely, so its scores don't depend on it.
