[← All demos](../README.md)

# 02 · Claude Code: the STEADY trial analysis

**Tool:** Claude Code (included with Claude Edu). Do the [setup in the main README](../README.md#getting-started) first.
**Data:** STEADY, a made-up 8-week trial of a sleep and stress app vs. an attention-control app (n = 120). All synthetic.

| file / folder | what it is |
|---|---|
| `CLAUDE.md` | Claude's standing instructions for this project: check data first, ask before fixing, report stats properly |
| `DATA_DICTIONARY.md` | every column in every file |
| `.claude/settings.json` | what Claude may run without asking (the project's Python, `ls`, `head`, `wc`) and what it may never read |
| `data/participants.csv` | one row per participant (supposedly): baseline, week-4, week-8 PHQ-9, GAD-7, PSS, adherence, dropout |
| `data/daily_wearable.csv` | one row per participant-night: sleep, sleep efficiency, steps, resting heart rate |
| `data/ema_prompts.csv` | 3 phone prompts a day: responded or not, mood, stress |
| `scripts/`, `output/` | empty. Claude's code and results go here |

**Start:** in this folder, run `claude`, or `claude --remote-control "STEADY"` to drive it from the Claude desktop app's **Code** view.

## 1. Orient
```
What's in this project, and what rules are you following? Keep it short.
```
It read `CLAUDE.md`. That file is the same idea as a Project in chat, but it lives with your code.

## 2. Data quality first
```
Before any analysis, check all three data files for quality problems. Report what you
find in a table (problem, rows affected, proposed fix). Don't change anything yet.
```
There are at least five problems hidden in this data. How many does it find? If it misses something, ask, for example `Did you check for duplicate participant IDs?`
Then approve:
```
Apply those fixes in a script at scripts/01_clean.py that writes cleaned files to output/. Run it.
```

## 3. The analysis and a figure
```
Using the cleaned data: did the app arm improve PHQ-9 more than control from baseline to
week 8? Give the test, n per arm, effect size with 95% CI, and a plain-language summary.
Then make one publication-quality figure: weekly mean sleep efficiency by arm with 95% CIs.
Save the code as scripts/02_primary.py.
```
Open the figure in `output/`. Ask yourself: is that effect size believable for a pilot?

## 4. Pick a follow-up
```
Does a bad night of sleep predict higher stress the next day? Use within-person centering.
Explain the method in two sentences for a non-statistician.
```
```
Plot EMA response rate by week and arm. What does this mean for the next study's design?
```

## 5. Make it reproducible
```
Write a README in output/ that explains how to rerun everything from raw data, in order.
```

**Never put PHI in Claude Code.** It isn't covered by WashU's HIPAA agreement. Start it in a project folder, never your home directory: whatever it reads is sent to generate a response.
