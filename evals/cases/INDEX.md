# Eval cases

Each case is a folder: `PROMPT.md` (the request), `inputs/` (the material) and `KEY.md` (the
hidden answer key, for the grader only). **Train** cases may teach the agent lessons; **test**
cases are held out, so their scores show whether those lessons generalize.

| Case | Type | Difficulty | Split | Planted items | Traps | Source |
|---|---|---|---|---|---|---|
| `strategy-corvane` | strategy | medium | train | 15 | 3 | hand-written |
| `coding-invoice` | coding | medium | train | 5 | 2 | hand-written |
| `research-heat-pumps` | research | hard | train | 5 | 2 | hand-written |
| `decision-wms` | decision | hard | test | 5 | 2 | hand-written |
| `strategy-price-increase` | strategy | medium | train | 5 | 1 | synthetic |
| `coding-appointments` | coding | medium | train | 5 | 1 | synthetic |
