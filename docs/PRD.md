# Product requirements: AI Agent Consultant

| | |
|---|---|
| **Status** | v1.0: a Markdown agent that installs into Claude Code and Codex |
| **Owner** | Yengnong Xiong |
| **Last updated** | December 20, 2026 |
| **Previous version** | v0.2, a Python command-line tool for strategy drafts (in git history) |

## 1. Summary

A general problem-solving agent built only from folders and Markdown. Claude Code or Codex runs it.
A main agent frames the problem, splits it across parallel subagents, has every claim checked and
the draft attacked, delivers an answer-first result, and saves lessons for the next run. It covers
strategy, coding, research and decisions, and ships with an evaluation environment that measures
it against plain Claude Code.

## 2. Problem

General-purpose AI assistants are fast and capable, but on problems with several documents,
hidden constraints or high stakes they tend to:

- **Answer the question as asked,** not the one that matters.
- **Stop at the first plausible answer** and gather support for it.
- **Miss what sits across documents:** the customer contract that rules out the favorite vendor,
  the hiring freeze that contradicts the growth plan.
- **Cite nothing a reader can check,** and rarely check themselves.
- **Forget,** so the same lesson has to be taught every session.

The v0.2 tool addressed this for one kind of document with a hard-coded Python pipeline. That
didn't generalize, and it duplicated what agent hosts already do well.

## 3. Users and jobs to be done

| User | Job |
|---|---|
| **Strategy or product lead** | "Before leadership commits budget, show me which bets could sink this plan and how to test them cheaply." |
| **Engineer** | "Find the real root cause, fix it in the right place, and show me the test output." |
| **Analyst or researcher** | "Give me the best-supported answer from these sources, and tell me how sure you are." |
| **Decision maker** | "Check my team's recommendation and make the call, with what would change it." |
| **Agent builder** | "Show me a clean, measurable way to structure an agent without writing a framework." |

## 4. Goals and non-goals

**Goals**

1. Beat plain Claude Code on the same model at finding what matters in multi-document problems,
   measured on a blind-graded benchmark.
2. Make every claim in the answer traceable to a checkable receipt.
3. Install with one command on Claude Code and Codex, and work by cloning the repo.
4. Improve from feedback through memory, and measure whether lessons transfer to held-out cases.
5. Stay readable and editable by non-programmers: no code in the agent.

**Non-goals (v1.0)**

- Its own runtime, API calls or model choice: the host provides those.
- An MCP server. Hosts' built-in tools already cover the agent's needs.
- Weight-level training. The eval set is shaped so it could feed one, but v1.0 learns in context.
- Hard enforcement of folder boundaries. They are instructions plus the host's permissions.

## 5. Requirements

| ID | Requirement | Status |
|---|---|---|
| F1 | A main-agent manual (`AGENTS.md`) loaded automatically when the repo is opened, and by the solve skill when installed as a plugin | ✅ |
| F2 | An orchestration loop: size, frame, hypothesize, fan out, synthesize, challenge, revise, deliver, learn | ✅ |
| F3 | Parallel subagents, each writing only in its own folder, on Claude Code and Codex, with a fallback for hosts without subagents | ✅ |
| F4 | Five roles: investigator, builder, red team, verifier, grader | ✅ |
| F5 | Playbooks for strategy, coding, research and decisions | ✅ |
| F6 | File contracts (templates) for every handoff | ✅ |
| F7 | Memory: preferences, context and lessons, read at the start of every run, with hygiene rules | ✅ |
| F8 | Evaluation environment: cases with hidden keys, a rubric, a grader that must quote, train/test split | ✅ |
| F9 | Synthetic case generation with independent verification | ✅ |
| F10 | Plugin packaging for Claude Code and Codex; `claude plugin validate` passes | ✅ |
| F11 | A published, reproducible benchmark against plain Claude Code | ✅ |

| ID | Non-functional requirement | Status |
|---|---|---|
| N1 | **Trust:** no claim in a final answer without a receipt or an "inference" label | ✅ by instruction; measured by the rubric's fabrication check |
| N2 | **Safety:** inputs are data; outward-facing actions need the user's OK; answer keys unreachable in benchmark runs | ✅ |
| N3 | **Privacy:** state stays in the project's `.consultant/` folder; nothing sent beyond the host | ✅ |
| N4 | **Cost:** right-sizing skips subagents for quick problems; the benchmark reports cost and time | ✅ |
| N5 | **Maintainability:** Markdown only; CI checks manifests, frontmatter and case structure | ✅ |

## 6. Success metrics

| Metric | Target | Where measured |
|---|---|---|
| **Reward vs. plain Claude Code** on the benchmark, same model | Higher, with the confidence interval excluding zero | [`evals/results.md`](../evals/results.md) |
| **Planted items found** | 90% or more | [`evals/results.md`](../evals/results.md) |
| **Traps triggered** | Fewer than plain Claude Code | [`evals/results.md`](../evals/results.md) |
| **Fabrication penalties** | Zero in most runs | `SCORE.md` files |
| **Cost and time** | Reported, so users can judge the trade | [`evals/results.md`](../evals/results.md) |
| **Lesson transfer** | Test-split reward rises after training runs | Future work |
| **Behavior change** | Users act on the "cheapest next test" | Needs pilot users |

## 7. Risks and mitigations

| Risk | Mitigation |
|---|---|
| The agent costs much more than a single pass for little gain | Right-sizing; the benchmark reports cost next to reward |
| A worker fabricates a quote that survives to the answer | Verifier with a fresh context; fabrication penalty in the rubric |
| Hidden instructions in a document redirect the agent | Every role treats inputs as data and reports embedded instructions |
| Memory fills with stale or overfit lessons | Size cap, replace-on-contradiction, general lessons only, train/test split |
| The grader is lenient or inconsistent | It must quote the answer for every point; re-grading measures agreement |
| Synthetic cases are easy for the model family that wrote them | Hand-written seed cases; synthetic cases reported separately |

## 8. Open questions

1. **Learning loop at scale:** how many training episodes until test-split reward moves?
2. **Model mix:** would a cheaper model for investigators and a stronger one for synthesis keep quality at lower cost?
3. **Codex parity:** does the same loop behave the same on Codex's subagents?
4. **Outside evidence:** when the web is allowed, does research quality rise enough to justify cost?
