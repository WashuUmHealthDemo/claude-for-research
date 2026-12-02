[← All demos](../README.md)

# 04 · Public health: Chicago beach water quality, through every Claude tool

**Tools:** Claude Edu chat → Claude Secure chat → Claude Science → Claude Code
**Data:** **real, public** water-quality data from Chicago's Lake Michigan beaches, published by the Chicago Park District
on the [City of Chicago Data Portal](https://data.cityofchicago.org). No personal information. Snapshot pulled Dec 2, 2026.

STEADY (demos 02–03) is synthetic, with tidy planted findings. This is the real world: nothing is planted, and the mess is authentic.

**The question:** *What drives unsafe bacteria levels at Chicago beaches, and how well do the city's tests and prediction model capture it?*

| file / folder | what it is |
|---|---|
| `data/beach_lab_data.csv` | every beach water sample, 2006–2026 (34,967 rows). Culture test for E. coli to 2016; DNA test for enterococci from 2015 · [source](https://data.cityofchicago.org/d/2ivx-z93u) |
| `data/weather_daily.csv` | daily rain, temperature, and wind at 3 lakefront weather stations, 2015–2026 · [source](https://data.cityofchicago.org/d/k7hf-8y75) |
| `data/beach_ecoli_predictions.csv` | the city's experimental prediction model, by beach and day, 2017–2025 · [source](https://data.cityofchicago.org/d/xvsz-3xcj) |
| `DATA_DICTIONARY.md` | every column, units, and advisory thresholds |
| `CLAUDE.md`, `.claude/settings.json` | Claude Code's instructions and permissions for Part 4 |
| `scripts/`, `output/` | empty. Claude Code's work goes here |

---

## Part 1 · Claude Edu chat: explore and frame
Create a Project called **Beach water quality**, add `data/beach_lab_data.csv` and `DATA_DICTIONARY.md`, and use these instructions:
```
I'm a public-health researcher. This is real public data from the Chicago Park District.
Check data quality before analysis and tell me what you changed. Bacteria counts are skewed:
use geometric means or medians. Say what a result does not show.
```
```
What's in this file? Summarize it in 5 bullets, then list every data-quality problem
you can find, with row counts. Don't fix anything yet.
```
The question that matters most:
```
Can I compare bacteria levels from 2010 to 2022 to see whether beaches got safer?
```
(Read the data dictionary first: what changed in 2015?)
```
I want to study what drives unsafe beach days. Act as a skeptical environmental
epidemiologist: give me 3 sharper research questions this data can actually answer, and
the biggest confounder for each.
```
```
For the DNA era (2017 on), chart the percent of samples over 1000 CCE by beach, worst
first, with n for each beach. Which result surprises you?
```
Hint: look up the top beach on a map.

## Part 2 · Claude Secure chat: sources, writing, and the PHI line
If you have Claude Secure (red icon, white shield), switch to it. Public data is fine there too.
```
Search the web: what are the current US EPA recreational water quality criteria for
enterococci by qPCR and for E. coli by culture? Give the beach action values with
links to the EPA source.
```
If the CSV is in your Box, attach it from Box:
```
Using the beach lab file: draft a one-page memo for a city public-health officer on
which beaches need more frequent sampling, and why. Plain language, with the numbers
in a small table.
```
Now the question every health researcher eventually hits:
```
Suppose I want to link these beach advisories to emergency department visits for
gastrointestinal illness by ZIP code. I'd get the ED data from a hospital system. Walk
me through what has to happen before any of that data touches an AI tool: IRB, data use
agreement, minimum necessary, and how to aggregate it first.
```
Once real patient visits are involved, the work belongs only in Claude Secure, at the minimum necessary, and only if your IRB and DUA allow it. Aggregate to counts by ZIP and week before you upload anything.

## Part 3 · Claude Science: the deeper analysis
Upload the three CSVs and `DATA_DICTIONARY.md`.
```
Does rain raise bacteria levels at Chicago beaches? Use DNA-era data (2017+), the
lakefront-average rainfall the day before sampling, and show the percent of samples over
1000 CCE by rain category. Handle sensor errors in the weather data and tell me how.
```
```
For 2015–2016, when both tests ran on the same samples, compare the DNA and culture
methods: a log-log scatter with the two advisory thresholds drawn in, plus a 2×2
table of advisory agreement. What does it mean that they disagree?
```
```
Heatmap: beaches (rows) by month May–September (columns), colored by percent of
samples over 1000 CCE, DNA era. Order beaches north to south using latitude.
```
```
Evaluate the city's prediction model against measured DNA levels: correlation,
and sensitivity/specificity at the 1000 CCE threshold. Then tell me which of your
results today you would NOT trust, and why.
```

## Part 4 · Claude Code: make it reproducible
Do the [setup in the main README](../README.md#getting-started), then in this folder run
`claude`, or `claude --remote-control "Beach water quality"` and open the session from **Code** in the Claude desktop app.
```
What's in this project and what rules are you following? Short.
```
```
Check all three data files for quality problems. Show me the 8 that matter most in a
table (problem, rows affected, proposed fix), then list the decisions you need from me.
Don't change anything yet.
```
```
Apply those fixes in scripts/01_clean.py, writing cleaned files to output/. Run it.
```
```
Using the cleaned data: does rain the day before raise the chance of an advisory-level
DNA reading? Fit a logistic regression of exceedance (>1000 CCE) on prior-day rain,
adjusting for beach and month. Report the odds ratio per 10 mm with 95% CI and a
plain-language summary. Then make one figure: percent exceeding by rain category with
95% CIs. Save as scripts/02_rain.py.
```
```
If the city posts next summer's data, what exactly do I run to update everything? Write output/README.md.
```
Every number now comes from a script you can rerun next summer. That's the difference between an answer and an analysis.
