# STEADY analysis project

You are helping a research team analyze the **STEADY** study: an 8-week randomized trial of a
smartphone sleep & stress program (`arm = app`) vs. an attention-control app (`arm = control`).
**All data in this folder is synthetic.** It was generated for training; there is no PHI.

## Data (in `data/`)
- `participants.csv` — one row per participant (should be). Baseline / week-4 / week-8 PHQ-9,
  GAD-7, PSS, app sessions completed (adherence, 0–56), dropout flag.
- `daily_wearable.csv` — one row per participant-night: sleep minutes, sleep efficiency (%), steps, resting HR.
- `ema_prompts.csv` — 3 phone prompts per day: responded (0/1), mood and stress (1–7).
- See `DATA_DICTIONARY.md` for every column.

## How we work
- **Check data quality first and report what you find before analyzing.** Never silently drop or
  fix rows — list each problem, propose a fix, and wait for approval.
- Missing outcomes are missing, not zero. Report completer counts per arm.
- Python with pandas / matplotlib / scipy. Use the project venv: `../.venv/bin/python`.
- Put reusable code in `scripts/`, figures and tables in `output/`. Scripts must run top to bottom.
- Figures: label axes with units, show n per group, use colorblind-safe colors, save PNG at 200 dpi.
- When you report a statistic, give the test, n, effect size, and a 95% CI. Say what it does *not* show.
- Plain language summaries should be readable by a clinician who is not a statistician.

## Guardrails
- Never read outside this folder. Never use real participant data in this project.
- Ask before installing packages.
