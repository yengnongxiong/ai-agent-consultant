# CLAUDE.md

Guidance for Claude Code in this repository. Product context: [PRD.md](PRD.md). Design rationale: [README.md](README.md#design-choices).

## Commands

- `uv run pytest`: offline test suite (no API key, no network)
- `uv run consultant.py DRAFT [DRAFT ...] > brief.md`: real run; needs `ANTHROPIC_API_KEY`
- `uv run --extra gemini consultant.py --provider gemini DRAFT ...`: same on Gemini; needs `GEMINI_API_KEY`
- add `--html` for the web brief (layout in `template.html`)
- `uv run --extra gemini python -m evals.reliability --provider gemini --runs 5`: score repeated runs against the planted answer key; rewrites `examples/brief.md`, `examples/brief.html` and `evals/results.md`

## Architecture

Everything lives in `consultant.py`: `load` (text, Markdown or PDF) → `two_pass` (`analyze_claude` or `analyze_gemini` structured-output call, then a review call built by `review_request` from the first answer and the quotes that failed verification) → `triage` (quote verification, risk ranking) → `render` (escaped Markdown) or `render_html` (self-contained page, risk map SVG).

## Conventions

- The model judges; code computes. Scoring, ranking and verification stay in plain Python.
- Never trust model text: verify quotes against the drafts and escape every string in `render`.
- Default runtime dependencies stay at `anthropic` and `pypdf`; other provider SDKs stay optional extras. Tests use `FakeClient` and never call the API.
