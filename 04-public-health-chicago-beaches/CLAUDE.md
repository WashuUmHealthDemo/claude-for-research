# Chicago beach water-quality project

You are helping a public-health researcher analyze **real, public** water-quality data from Chicago's
Lake Michigan beaches (City of Chicago Data Portal, Chicago Park District). There is no personal
information in this folder. The question: **what drives unsafe bacteria levels at beaches, and how
well do the city's tests and prediction model capture it?**

## Data (in `data/`) — see `DATA_DICTIONARY.md`
- `beach_lab_data.csv` — one row per beach sample. Culture test (E. coli, CFU/100 mL) 2006–2016;
  DNA qPCR test (enterococci, CCE/100 mL) 2015 onward. Both exist for 2015–2016.
- `weather_daily.csv` — daily rain, temperature, wind from 3 lakefront weather stations (2015+).
- `beach_ecoli_predictions.csv` — the city's experimental model predictions by beach and day (2017+).

## How we work
- **Check data quality first and report what you find before analyzing.** Never silently drop or
  fix rows — list each problem, propose a fix, and wait for approval.
- Never compare culture and DNA readings as if they were the same measurement. Different bacteria,
  different units, different advisory thresholds (culture 235 CFU; DNA 1000 CCE).
- Bacteria counts are heavily right-skewed: summarize with geometric means or medians, model on log10.
- Python with pandas / matplotlib / scipy / statsmodels (installed). Use the project venv: `../.venv/bin/python`.
- Put reusable code in `scripts/`, figures and tables in `output/`. Scripts must run top to bottom.
- Figures: label axes with units, show n, colorblind-safe colors, PNG at 200 dpi.
- Report the test, n, effect size, and 95% CI. Say what the result does *not* show (this is
  observational data: association, not causation).

## Guardrails
- Never read outside this folder. Ask before installing packages or downloading anything.
