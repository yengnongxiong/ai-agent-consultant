# The evaluation environment

This folder is how the agent gets measured, and how it improves. Each case is a realistic problem
with answers planted in its material and a hidden key. The agent solves the case without seeing the
key, a separate grader scores the answer, and misses on training cases become lessons the agent
reads next time.

```mermaid
flowchart LR
    subgraph Episode
        C["Case<br/>PROMPT.md + inputs/"] --> A["Agent<br/>(stress-test)"]
        A --> ANS["ANSWER.md<br/>+ every work file"]
        ANS --> G["Grader<br/>KEY.md + rubric"]
        G --> R["SCORE.md<br/>reward 0–100"]
    end
    R -- "train cases only" --> L["Lessons<br/>.consultant/memory/"]
    L -- "read at the start<br/>of the next run" --> A
    MC["make-case skill<br/>synthetic cases"] --> C
```

## Words used here

| Term | Here it means |
|---|---|
| **Case** | `evals/cases/<id>/`: `PROMPT.md` (the request), `inputs/` (the material), `KEY.md` (the hidden answer key) |
| **Policy** | Everything that decides the agent's behavior: `AGENTS.md`, the skills, roles, method and memory |
| **Episode** | One stress-test of one case in its own run folder |
| **Reward** | The grader's score from 0 to 100, from `rubric.md`: planted items found, minus traps and fabrications |
| **Train / test** | Train cases may produce lessons. Test cases are held out, to show whether lessons transfer |

## Is this reinforcement learning?

It is reinforcement in context, not in the model's weights. The reward changes the agent through
its editable parts: lessons go into memory automatically, and a maintainer moves lessons that keep
helping into `method/`. The model itself doesn't change.

The cases come in the shape a weight-training setup uses: a task, the files it acts on, a hidden
reference answer and a scoring rule. So the same dataset could feed one.

## Run it

| Host | Command |
|---|---|
| Claude Code (plugin) | `/consultant:eval` or `/consultant:eval train 3` |
| Codex | `$eval` or `$eval decision-wms` |
| Inside this repo | "Run the evals" |

Arguments: which cases (`all`, `train`, `test` or case ids), runs per case, and `fresh` to ignore
memory for a clean baseline. Results go to `.consultant/evals/` in your project.

## Grow the dataset

`/consultant:make-case hard acquisition` (Claude Code) or `$make-case hard acquisition` (Codex). The skill
writes the answer key first, hides it in fictional material, and has an independent verifier check
that every planted item is real, findable and not leaked by the prompt. Every fourth new case goes
to the test split.

## Benchmark protocol

The published comparison in [`results.md`](results.md) is run outside the agent, so neither side
gets an advantage:

1. **Two conditions, same model.** *Agent*: Claude Code with this plugin, asked via
   `/consultant:stress-test`. *Plain*: Claude Code with no plugin, given the identical request.
2. **Isolation.** Every run starts in a fresh scratch folder holding only `PROMPT.md` and `inputs/`,
   with user settings, plugins and hooks switched off (`--setting-sources project`). The agent loads
   from a copy of this repo with `evals/cases/` removed, so no answer key is reachable.
3. **Same request.** Both get the case's `PROMPT.md` word for word, plus one line saying where to
   write `ANSWER.md`.
4. **Blind grading.** Each `ANSWER.md` is copied to a folder with a random name, alone, and graded
   by the `grader` role with the case's key and `rubric.md`. The grader isn't told which condition
   wrote it. (It can still see formatting differences; the rubric scores substance only.)
5. **Repeats.** Several runs per case per condition, because runs vary.

The commands:

```bash
# Agent condition (from a scratch folder holding PROMPT.md and inputs/)
claude -p "/consultant:stress-test $(cat PROMPT.md)
Eval mode: your case folder is the current directory. Write all case files, including ANSWER.md, here. Do not ask questions." \
  --plugin-dir <copy of this repo without evals/cases> \
  --setting-sources project --model sonnet --permission-mode acceptEdits \
  --allowedTools "Agent Read Write Edit Glob Grep Bash" --output-format json --no-session-persistence

# Plain condition (same folder contents, no plugin)
claude -p "$(cat PROMPT.md)
The input files are in the current directory. Write your final answer to ANSWER.md in this directory." \
  --setting-sources project --model sonnet --permission-mode acceptEdits \
  --allowedTools "Agent Read Write Edit Glob Grep Bash" --output-format json --no-session-persistence
```
