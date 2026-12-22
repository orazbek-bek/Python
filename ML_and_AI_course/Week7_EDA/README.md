# Week 7 – EDA 4: used cars (Craigslist)

Methodological EDA on the shared *Used Cars* dataset (426 880 Craigslist listings, April–May 2021):
cleaning, descriptive statistics, correlation analysis, anomaly detection, hypothesis checks and a
sensitivity analysis. All 15 tasks are solved in one notebook.

| File | What it is |
|---|---|
| [`Bek_Orazbek_34_EDA4.ipynb`](Bek_Orazbek_34_EDA4.ipynb) | The solved notebook (executed, with outputs and written conclusions in Kazakh) |
| `output/passport.csv` | Data passport: type, missing values, unique values per column |
| `output/rules_table.csv` | How many rows break each logical rule |
| `output/key_findings_by_version.csv` | Key findings for `df_clean`, `df_rules`, `df_dedup`, `df_final` |
| `output/sensitivity.csv` | How much each finding depends on the cleaning decisions |
| `output/df_final.csv.zip` | Final cleaned table (not tracked in git, recreated by the notebook) |

## Pipeline

`df_raw` (426 880) → `df_clean` (426 880, types fixed) → `df_rules` (381 312, 8 logical rules)
→ `df_dedup` (248 948, latest listing per VIN) → `df_final` (248 946, MAD outliers removed)

## Main findings

- Median price is 11 800 $ (mean 15 921 $, skewness 2.7); a single fake 3.7 billion $ price pushes the
  raw mean to 75 199 $ and flattens the Pearson correlations to about 0, while Spearman stays stable.
- Price depends on age (Spearman -0.63) and mileage (-0.55).
- Body type explains about 63% of the "diesel is more expensive" gap (150% overall, 55% within a body type).
- IQR, z-score and MAD flag 2 959, 1 894 and 2 listings; the daily-count anomalies are four Sundays.

## How to run

Open the notebook in Google Colab (it downloads the data with `kagglehub`, with a Zenodo fallback) or run
it locally with `pandas numpy matplotlib seaborn kagglehub`. The first load takes 2–4 minutes.
