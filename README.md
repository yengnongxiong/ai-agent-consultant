# AI Agent Consultant for Strategy Risk

**An AI agent that reads a strategy, finds the bets it depends on, and designs a cheap test for each one before you commit budget.**

[![tests](https://github.com/yengnongxiong/ai-agent-consultant/actions/workflows/tests.yml/badge.svg)](https://github.com/yengnongxiong/ai-agent-consultant/actions/workflows/tests.yml)
![license: MIT](https://img.shields.io/badge/license-MIT-blue)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/hero-dark.png">
  <img alt="A strategy risk brief: 7 of 7 load-bearing assumptions are high-risk, shown on a risk map that plots each assumption by impact and evidence" src="docs/media/hero-light.png" width="600">
</picture>

## The problem, in plain words

AI can now write a business strategy in minutes. That first draft reads confidently, but it is really
a stack of untested bets: "customers will pay for this," "the team can build that by Q3." Teams often
commit budget on the draft's confidence and discover the shaky bet last, when it is most expensive.

This agent works like a skeptical consultant doing a second cut. Give it one or more drafts and it:

1. **Finds the bets.** It lists the beliefs the plan can't survive without, each backed by an exact quote from the draft.
2. **Ranks them by risk.** A bet that could sink the plan and has little support goes to the top.
3. **Designs a test for each.** The cheapest, fastest experiment that could prove the bet wrong, with a clear "go" result and a clear "kill" result.
4. **Flags contradictions** between drafts, quoting both sides.

> The first draft tells you what to do. The second cut tells you what to prove first.

**Contents:** [Example](#see-it-in-action) · [How it works](#how-it-works) ·
[Why it's built this way](#what-makes-it-a-good-agent) · [How reliable is it?](#how-reliable-is-it) ·
[Run it yourself](#run-it-yourself) · [Under the hood](#under-the-hood) ·
[Security and privacy](#security-privacy-and-legal) · [Limitations and roadmap](#limitations-and-roadmap) ·
[Product requirements (PRD)](PRD.md)

---

## See it in action

![A short tour of the example brief: the risk map, the ranked assumptions, a test plan with go and kill results, and the contradictions between drafts](docs/media/tour.gif)

The [`examples/`](examples/) folder holds two first drafts about **Corvane Industrial Supply**, an
invented regional distributor:

- [`growth-draft.md`](examples/growth-draft.md): an ambitious plan to launch a paid membership, AI reorder suggestions and 20 new sales hires.
- [`workforce-draft.md`](examples/workforce-draft.md): a review of the same company's people, data and constraints.

Each draft sounds reasonable on its own. Read together, they make 10 bets and contradict each other in
5 places. The agent turned them into [this brief](examples/brief.md). The same brief also comes as a
[web page](examples/brief.html) with the risk map shown above: download it and open it in any browser.
It works offline. The top three bets:

| # | Risk | Assumption | Lens | Impact | Evidence |
|---|---|---|---|---|---|
| 1 | **20** | At least 30% of top accounts will pay $49 per month for a membership providing free next-day delivery and bulk pricing. | desirability | 5/5 | 2/5 |
| 2 | **20** | Contractor accounts prefer ordering via digital self-service over calling or visiting physical branch counters. | desirability | 5/5 | 2/5 |
| 3 | **20** | The existing four-person IT team can build an AI demand forecasting reorder model while executing their current commitments. | readiness | 4/5 | 1/5 |

**Test for #1 (14 days):** Have branch managers present a paid pre-order agreement for Corvane Pro to
50 top accounts with first-month billing starting at launch. **Go** if 25% or more sign; **kill** if fewer than 10% do.

**The subtlest contradiction it caught:** the growth draft says *"Reps are the fastest path to adoption
because contractors trust their branch contacts,"* while the workforce draft notes *"Orders that customers
place online earn reps nothing."*

## How it works

```mermaid
flowchart LR
    A["Strategy drafts<br/>(Markdown, text or PDF)"] --> B["First pass<br/>AI finds bets,<br/>rates them, designs tests"]
    B --> C{"Code checks<br/>every quote"}
    C -- "answer +<br/>failed quotes" --> D["Review pass<br/>AI fixes errors,<br/>adds missed bets"]
    D --> E{"Code checks<br/>every quote again"}
    E -- "not found" --> F["Discarded<br/>(listed in the brief)"]
    E -- found --> G["Code scores and ranks<br/>risk = impact × (6 − evidence)"]
    G --> H["Brief<br/>(Markdown or web page)"]
```

1. **Read.** You give it one or more drafts as Markdown, plain text or PDF. Drafts can be plans or supporting material such as reviews, research or data.
2. **First pass.** The AI (Claude by default, or Gemini) names the 5 to 12 bets that matter most. It rates each one for **impact** (1 to 5: how badly the plan fails if the bet is wrong) and **evidence** (1 to 5: how much the drafts actually support it), and designs a test for each.
3. **Check the receipts.** Code confirms that every quote appears word for word in the draft it cites.
4. **Review pass.** The AI gets its own first answer back, along with any quotes the code couldn't find. It rereads the drafts for missed bets, fixes or drops bad quotes, and rechecks its ratings and tests.
5. **Check again, then rank.** Code verifies every quote again and throws out anything it can't trace, listing it in the brief so nothing disappears silently. Then it computes **risk = impact × (6 − evidence)**, from 1 to 25, and sorts. High impact plus thin evidence floats to the top.
6. **Brief.** One page in Markdown, which pastes cleanly into a doc, an email or a ticket, or a self-contained web page with a risk map.

Each bet is tagged with one of four lenses, so a reader can see *what kind* of risk dominates:

| Lens | The question it asks |
|---|---|
| **Desirability** | Do customers actually want this? |
| **Viability** | Do the economics work? |
| **Feasibility** | Can we build or deliver it? |
| **Readiness** | Can our people, processes and data absorb the change? |

## What makes it a good agent

A strong AI agent gets three things right: the **context** it reads, the **tools** that do what a
model shouldn't, and a **verification loop** that catches its mistakes. Here is how this agent handles each.

| Principle | What this agent does | Why it matters |
|---|---|---|
| **Context:** give the model exactly what the job needs | The drafts, each labeled with its file name, plus instructions on where strategy bets usually hide: numbers the plan must hit, deadlines, cause-and-effect claims, the people and systems it needs, and what customers and competitors will do. No web search and no memory. | Every judgment traces back to the page, so anyone can audit it. |
| **Tools:** let code do what code does best | The model only judges. Plain Python checks quotes, computes risk scores and ranks. The model itself has no tools to call. | Scores are reproducible and the rule fits on one line. A malicious draft has nothing to hijack. |
| **Verification and looping:** check the work, then fix it | Code checks every quote, a review pass fixes what failed and fills gaps, and code checks again. A scored answer key measures every change. | A wrong finding can't reach the brief, and improvements are measured, not assumed. |

## How reliable is it?

A demo can get lucky, so the example drafts double as a test: they were written around 10 known bets
and 5 known contradictions. [`evals/reliability.py`](evals/reliability.py) runs the agent repeatedly,
keeps every raw AI reply in [`examples/runs/`](examples/runs/), and scores each run against that
answer key. The published example is run 1, not the best run.

Five runs of the **earlier one-pass version** with `gemini-3.8-flash`:

| What it measures | Result |
|---|---|
| Contradictions caught | **21 of 25** (84%); the hiring and data-quality conflicts in all 5 runs |
| Bets found | **36 of 50** (72%), below the 80% target in the [PRD](PRD.md#6-success-metrics) |
| Quotes thrown out as untraceable | **0** in every run |
| Most common #1 risk | "Accounts will pay $49 a month," in 3 of 5 runs |

The misses were specific: no run flagged the forecast that reorder suggestions lift order frequency by
15%, and the Q1 hiring bet was usually filed only as a contradiction. The current version targets
exactly that gap. The instructions now name numeric forecasts and beliefs inside contradictions, and
the review pass rereads the drafts for missed bets. Whether that closed the gap is a measurement, not
a claim: the harness now scores the first pass and the reviewed answer separately, so the next run of
the command below shows what the review adds. Full results so far: [`evals/results.md`](evals/results.md).

## Run it yourself

You need [Python 3.11+](https://www.python.org/downloads/), [uv](https://docs.astral.sh/uv/getting-started/installation/)
and an [Anthropic API key](https://console.anthropic.com/), or a Gemini key (see below).

```bash
git clone https://github.com/yengnongxiong/ai-agent-consultant.git
cd ai-agent-consultant

# Paste your key at the prompt. It is read without echoing and stays out of your shell history.
read -rs ANTHROPIC_API_KEY && export ANTHROPIC_API_KEY

uv run consultant.py examples/growth-draft.md examples/workforce-draft.md > brief.md
```

To analyze your own drafts, pass their file paths instead. Markdown, text and PDF files all work.
`uv` installs the exact dependency versions from `uv.lock` on first run. Progress, token usage and what
the review pass changed print to the terminal, and the brief goes to `brief.md`.

**Want the visual web page?** Add `--html`:

```bash
uv run consultant.py --html examples/growth-draft.md examples/workforce-draft.md > brief.html
```

**Using Gemini instead?** Get a key from [Google AI Studio](https://aistudio.google.com/apikey), then:

```bash
read -rs GEMINI_API_KEY && export GEMINI_API_KEY
uv run --extra gemini consultant.py --provider gemini examples/growth-draft.md examples/workforce-draft.md > brief.md
```

**Measure reliability** (five runs on your Gemini key; rewrites the example brief and `evals/results.md`):

```bash
uv run --extra gemini python -m evals.reliability --provider gemini --runs 5
```

**Run the tests** (no API key, no network, under a second):

```bash
uv run pytest
```

## Under the hood

*This section is for engineers and technical reviewers.* Every choice below gave something up, and the
trade-off column says what.

### Product decisions

| Decision | Why | Trade-off |
|---|---|---|
| **Receipts required.** Every finding quotes its draft word for word, and code checks the quote. | An invented assumption can't reach the brief, and anyone can audit a claim in seconds. | A real assumption the model paraphrases is discarded. The brief lists every discard. |
| **Tests must be able to fail.** Every test states a go result *and* a kill result. | A test that can't fail can't change a decision. | Thresholds are model-suggested starting points; teams should set their own before running a test. |
| **A fourth lens: readiness.** Desirability, viability and feasibility, plus "can the organization absorb this?" | Many strategies that pass the first three still fail on execution. | Four buckets simplify a messy reality. |
| **Judge only what's written.** No web search; evidence is rated from the drafts alone. | It shows how well a draft supports itself, and keeps runs fast, cheap and repeatable. | It can't say whether outside evidence exists, only that the draft didn't show it. |
| **Explicit provider choice.** `--provider claude` or `--provider gemini`, never guessed from which key is set. | Companies often approve one AI vendor, and you should always know who receives your drafts. | Two integrations to maintain, and results vary by model. |
| **Measure before tuning.** A scored answer key, with the first run published rather than the best. | Prompt changes get judged by numbers, not by one good-looking demo. | One invented company is a small test set, and the prompt has now been tuned against it. |

### Engineering decisions

| Decision | Why | Trade-off |
|---|---|---|
| **The model judges; code computes.** The model rates impact and evidence; Python scores, ranks and verifies. | The same ratings always give the same ranking, and the scoring rule is one line anyone can read. | Ratings of 1 to 5 are coarse and shift between runs. |
| **Draft, then review: two calls, not a swarm of agents.** The second call sees the first answer and the code's quote check. | It targets the measured weakness (missed bets) with the smallest loop that can fix it, and code still gets the last word. | Twice the time and tokens per brief. The harness scores both passes so the cost has to earn its keep. |
| **Schema-validated output.** Pydantic models define the reply, enforced by each provider's structured-output mode and validated again locally. | No fragile text parsing, and an instruction hidden in a draft can only produce data in the expected shape. | Changing the output means changing the schema in code. |
| **Quote matching ignores layout, not content.** Case, spacing, line breaks, hyphens, curly quotes and ligatures are normalized before comparing. | Honest quotes survive PDF line wraps and bold text, while an altered number still fails. | A paraphrase never matches, by design. |
| **PDFs parsed locally.** Text is extracted with `pypdf` before anything is sent. | The quote check sees exactly what the model saw, and images and file metadata never leave your machine. | Scanned pages and charts are invisible. |
| **A web brief with zero JavaScript.** The SVG chart is generated in Python, and a Content-Security-Policy forbids scripts and remote files. | It opens anywhere, including as an email attachment, with nothing to exploit or track. | No sorting or filtering, only a basic hover tooltip. |
| **No server, no database.** A command-line tool writes a file. | Nothing to host, maintain or breach. | Someone has to run one command. |
| **A small, pinned supply chain.** Two runtime dependencies, hash-locked versions, SHA-pinned CI actions with a read-only token. | Fewer ways for a compromised package or workflow to get in. | Upgrades are deliberate, manual steps. |

### Tech stack

| Layer | Choice |
|---|---|
| Language | Python 3.11+, the whole agent in [one module](consultant.py) |
| AI models | Claude Opus 5.5 by default (adaptive thinking, high effort, streaming, server-side refusal fallback), or Gemini 3.8 Flash |
| Output contract | Pydantic models used as the JSON schema |
| Inputs | Markdown, plain text and PDF (`pypdf`, parsed locally) |
| Outputs | Markdown brief, or a self-contained HTML page with an inline SVG risk map |
| Quality | Offline `pytest` suite with fake AI clients (runs in under a second), plus the [reliability harness](evals/reliability.py) |
| Packaging | `uv` with a hash-locked `uv.lock`; Google's SDK is an optional extra |
| CI | GitHub Actions runs the offline tests on every push |

### Project layout

```text
consultant.py  The agent: prompts, output schema, review loop, quote checks, scoring, Markdown and HTML briefs
template.html  Layout and styles for the web brief
tests/         Offline tests with fake clients: no API key, no network, no cost
evals/         Reliability harness scored against the example drafts' answer key, plus results
examples/      Fictional input drafts, the example brief (Markdown and web page), and every raw AI reply
docs/media/    README images
PRD.md         Product requirements: problem, users, goals, success metrics, risks
```

The agent's instructions to the model are plain English: `SYSTEM` and `REVIEW` near the top of
[`consultant.py`](consultant.py). Changing how the agent thinks means editing a paragraph, not code.

## Security, privacy and legal

- **Your drafts go to exactly one place:** the AI provider you choose (Anthropic by default, or Google), over HTTPS. The agent has no server, database, logging, telemetry or analytics, and it saves nothing except the brief you redirect to a file. Each provider's terms govern how it handles inputs: see Anthropic's [commercial terms](https://www.anthropic.com/legal/commercial-terms) and Google's [Gemini API pricing page](https://ai.google.dev/gemini-api/docs/pricing). **Google's free tier may use inputs to improve its products, so never send confidential drafts on a free key.** Check your organization's policy first.
- **Your API key** is read from the environment by the provider's official SDK. It is never written to disk, logged or printed.
- **Drafts are treated as untrusted input.** They are clearly labeled as data, and the model is told never to follow instructions inside them. The model has no tools: it cannot browse, run code or touch files. Its only output is JSON checked against a schema, and its text is escaped before going into the brief, so a malicious draft can't plant links or HTML. Even bare web addresses are defused so GitHub won't turn them into links. The web brief carries a Content-Security-Policy that blocks all scripts and remote files. PDFs are parsed locally by `pypdf`, a pure-Python library with no native code; files over 20 MB and password-protected files are refused.
- **Cost is bounded.** Input is capped at 200,000 characters per run. Each run makes two AI calls (first pass and review) and prints the token usage of each.
- **Small supply chain.** By default there are two runtime dependencies: the official `anthropic` SDK and `pypdf`, which has no dependencies of its own. Google's official SDK installs only if you opt into Gemini. Every version is locked by hash in `uv.lock`. CI runs with read-only permissions, uses actions pinned to exact commits, and fails if the lockfile drifts.
- **Legal.** MIT licensed. This is an independent project, not affiliated with or endorsed by any company. The example company and its figures are fictional. Output is AI-generated analysis, not professional, financial or legal advice.

## Limitations and roadmap

**Known limitations**

- It knows only what is in the drafts: no market data and no outside research.
- The ranking rule is fixed, but the ratings that feed it come from a model and shift between runs. Across five runs of the earlier version, the same #1 risk came up 3 times.
- A paraphrased quote is discarded, even when the idea behind it is real.
- The prompt was tuned against the one example company it is measured on, so a second, unseen example is needed to show the gains generalize.
- Scanned PDFs (pictures of text) and slide decks aren't supported, and charts or images inside PDFs are ignored.

**Next, in priority order (not built yet)**

1. **Re-measure and widen the test set:** rerun the harness on the current version, add a second fictional company the prompt was never tuned on, and compare Claude Opus 5.5 with Gemini Flash on both.
2. **Agent-to-agent use:** expose the agent as an [MCP](https://modelcontextprotocol.io/) tool so other AI agents can stress-test a strategy right after drafting it.
3. **Assumption tracking:** save results as data, so a team can record test outcomes and re-rank as evidence arrives.

## About

Built by [Yengnong Xiong](https://github.com/yengnongxiong) as a product management portfolio project.
The [PRD](PRD.md), the trade-offs and the measured results are as much the point as the code.
Questions and feedback are welcome through [GitHub issues](https://github.com/yengnongxiong/ai-agent-consultant/issues).

## License

[MIT](LICENSE) © 2026 Yengnong Xiong
