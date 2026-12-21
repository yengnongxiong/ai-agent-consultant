# Eval cases

Every case is a fictional plan with its supporting documents and a decision to make. Each case
is a folder: `PROMPT.md` (the request), `inputs/` (the material) and `KEY.md` (the hidden answer
key, for the grader only). **Train** cases may teach the agent lessons; **test**
cases are held out, so their scores show whether those lessons generalize.

| Case | Kind of plan | Difficulty | Split | Planted items | Traps | Source |
|---|---|---|---|---|---|---|
| `strategy-corvane` | growth plan | medium | train | 15 | 3 | hand-written |
| `research-heat-pumps` | capital project | hard | train | 5 | 2 | hand-written |
| `decision-wms` | vendor choice | hard | test | 5 | 2 | hand-written |
| `strategy-price-increase` | pricing change | medium | train | 5 | 1 | synthetic |
| `acquisition-kestrel` | acquisition | expert | test | 10 | 3 | synthetic |
