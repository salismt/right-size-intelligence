# Right-Size Intelligence

An agent skill for deciding how much model a task is worth: which model, which effort level, whether to build a router, fine-tune a small model, or use no model at all. It judges every option by one number, the measured cost of one good result on your own cases.

It is based on Satya Nadella's essay [The Two Frontiers of Intelligence](https://snscratchpad.com/posts/two-frontiers-of-intelligence/) (December 2026). The skill summarises the essay's usable ideas in its own words, then corrects them where benchmarks and research disagree.

## The idea

The essay argues that the question for any task is not how much intelligence you can bring to it, but how much intelligence the task is worth. Most teams do the opposite: they pick the most capable model for everything, or they chase a cheaper bill without counting what the errors cost. The fix is to manage the cost of one good result, all in: model spend, the time people spend checking and fixing, and the cost of results that come out wrong.

## Where the skill disagrees with the essay

I checked each claim against papers and independent benchmarks before writing the skill. The core idea holds. Four claims don't hold as written, and the skill follows the evidence instead:

| The essay says | What measurements show | What the skill does |
|---|---|---|
| A "decision engine" should guess how much model each request needs | Routers that guess difficulty give up quality, and in independent 2026 benchmarks several did no better than one well-chosen model | Start cheap, check the result, move up only when the check fails |
| Systems of several models beat any single model | Running the best model several times beat mixing different models; the cited leaderboard win was 1 point with no error bars | A second model has to beat "the best one, run twice" on your own test |
| Models are already capable enough for office work | True for short, well-specified tasks; the best agents still fail most long end-to-end jobs | Results from short tasks don't carry over to long ones; the answer is sometimes a bigger model |
| Tune a small model to match the big one on your benchmark | Works on narrow tasks tested on similar data; evidence on drift is thin, and the essay's own example publishes no numbers | Keep fresh production cases the tuning never saw, and judge the project by payback |

The essay also leaves out the cost of the optimising itself. A day of engineering costs more than a year of saving on a small bill, so the skill sizes the saving before proposing any work.

Every verdict, number and link is in [`references/evidence.md`](skills/right-size-intelligence/references/evidence.md), with a note on how each source was read.

## What it does

Give it a model choice, a bill to cut, a plan to build a router or fine-tune, a new model release, or an agent setup that runs everything on the top model. It will:

- **Work out what one good result costs today**, including people's correction time and the cost of wrong results, with the arithmetic shown.
- **Size the saving first**: the most you can save is today's spend, and a change should pay back within about six months because prices keep falling.
- **Set a floor from the stakes**: how costly a wrong result is, and whether a cheap check would catch it.
- **Walk a fixed order of changes** and stop at the first that works: take the model out of the fixed part, change settings, try a smaller model, start cheap and move up on a failed check, and only then routers, fine-tuning or several models.
- **Design the test**: 30 to 50 real cases, the pass bar written down first, each case run at least three times, results split by type.
- **Score the results** with a small script that prints cost per good result, repeat-run pass rate, sampling noise and months to pay back.
- **Set model and effort defaults for subagents** by job type, with a log to correct them.
- **Say what to do when a new model ships**: re-run the test, compare cost per good result, try deleting a workaround.

It states its assumptions, writes in plain words, and leaves production switches and spending to you.

## Install

Claude Code:

```
/plugin marketplace add salismt/skills
/plugin install right-size-intelligence@salismt-skills
```

Other agents (Codex, Cursor, OpenCode and others):

```bash
npx skills add salismt/right-size-intelligence
```

Or copy `skills/right-size-intelligence/` into `~/.claude/skills/`.

Then ask, for example: "Our invoice extraction bill is $9k a month. Small model or fine-tune?" or "A new model is out. Should we switch our triage agent?"

## The script

`scripts/frontier.py` needs only Python 3.9 or later. Write one row per test run to a CSV, then:

```bash
python3 skills/right-size-intelligence/scripts/frontier.py results.csv --error-cost 4 --review-rate 30 --baseline top-high --monthly-volume 40000
```

`assets/results-example.csv` shows the format. Run it with `--help` for the options.

## Tests

`skills/right-size-intelligence/evals/` holds four test cases in the layout `claude plugin eval` reads: an invoice extraction bill to halve, a router for a $60 a month support bot, a move to an even smaller model that coders are complaining about, and a coding agent setup that runs every subagent on the top model. Each has 10 graded checks. Run them from the skill folder:

```bash
claude plugin eval . --no-publish
```

In development I ran the suite on a small model (Claude Haiku), three runs per case, with and without the skill, scored by the default LLM judge:

| Case | Without the skill | With the skill |
|---|---|---|
| Invoice bill to halve | 0.50 | 0.87 |
| Router for a small bill | 0.83 | 0.90 |
| Smaller model, hidden cost | 0.77 | 0.77 |
| Subagents all on the top model | 0.53 | 0.87 |
| Mean | 0.66 | 0.85 |

Read these numbers with care:

- **They are from an earlier draft.** That run found one real regression (answers stopped offering a bigger model as an option) and several misses that turned out to be judge errors when I read the answers. I changed the skill afterwards and checked the final text by hand on one run per case. I did not re-score it.
- **The sample is small**: 12 runs per side, graded by a model.
- **The checks come from the skill's own rules**, so they measure fit to its method, not overall quality.
- **On the top model the gap is smaller.** Without the skill, its answers to all four cases were already good (one run each, read by hand). What the skill adds there is the worked arithmetic, the work budget and the fixed order of changes.

A note on cost, in the spirit of the skill. Each judge vote re-reads the whole run, so judging costs more than the runs themselves. The full suite cost about $7 with the default judge. With `--judge-model sonnet` it cost about $7 per run, and `--max-cost-usd` is only checked between runs, so use `-j 1` if you set a cap.

## Structure

```text
skills/right-size-intelligence/
├── SKILL.md                    rules, moves, what measurements show, output format
├── references/evidence.md      verdict on each essay claim, with sources
├── scripts/frontier.py         cost per good result from a CSV of test runs
├── assets/results-example.csv  sample input for the script
└── evals/                      four test cases with graders
```

## Credits

The starting ideas are Satya Nadella's, from the essay linked above. The corrections come from the papers and benchmarks listed in the evidence file. This repository is an independent adaptation and is not affiliated with or endorsed by the author or Microsoft.

## License

MIT
