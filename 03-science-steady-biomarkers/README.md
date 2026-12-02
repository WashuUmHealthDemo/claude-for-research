[← All demos](../README.md)

# 03 · Claude Science: STEADY blood and gene-expression data

**Tool:** Claude Science, in the WashU Claude Edu workspace. No setup, no code.
**Data:** blood draws at baseline and week 8 from the STEADY trial, plus a 45-gene panel (inflammation, stress hormones,
circadian clock). All synthetic, no human-subject data.

| file | what it is |
|---|---|
| `data/participant_summary.csv` | one row per participant: arm, adherence, PHQ-9, mean sleep efficiency, sleep regularity |
| `data/blood_panel.csv` | baseline + week-8 draws: CRP, IL-6, TNF-α, morning cortisol, HbA1c, blood counts with NLR |
| `data/gene_expression_log2.csv` | 231 samples × 45 genes, log2 normalized |
| `data/sample_sheet.csv` | sample → participant, timepoint, arm, RNA batch |
| `data/gene_sets.csv` | gene → set (CTRA pro-inflammatory, glucocorticoid, circadian, housekeeping, other immune) |

**Start:** open Claude Science and upload the five CSVs in `data/` (or connect them from Box).

## Prompts (in order)
**1. Orient**
```
These files are from a synthetic 8-week trial of a sleep and stress app. Look at them and tell me,
in 5 bullets, what questions this data can answer about biology and the intervention.
```
**2. Inflammation**
```
Did inflammatory markers change from baseline to week 8 differently by arm, and does adherence
matter? Handle skewed markers appropriately. Make one multi-panel figure.
```
Watch whether it log-transforms CRP. A reviewer would ask for that.

**3. Gene-expression heatmap**
```
Using the gene sets file, make a heatmap of week-8 minus baseline change for each gene, with samples
grouped by arm. Then compute a CTRA pro-inflammatory composite score and compare arms.
```
CTRA, the "conserved transcriptional response to adversity", is a real stress-genomics signature from the literature. The data here is invented.

**4. Stress-hormone link**
```
Is FKBP5 expression related to morning cortisol? Is that biologically plausible? One scatter plot.
```
**5. The skeptic move**
```
Which of these findings would you NOT trust yet, and why? Consider batch effects, multiple
comparisons, and what a reviewer would ask for.
```
Hint: look at the RNA batch column, and at whether any housekeeping gene "correlates" with anything.
