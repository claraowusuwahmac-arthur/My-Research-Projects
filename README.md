# REGIONAL YOUTH UNEMPLOYMENT IN GHANA, Q2–Q3 2025

A descriptive analysis in Python of unemployment among young people aged 15–24 across Ghana’s 16 regions, with a Q3 comparison against NEET rates (not in employment, education or training).

**Author:** Clara Owusuwah Mac-Arthur

## Research question

How did youth unemployment vary across Ghana’s 16 regions between Q2 and Q3 2025, and how closely were regional youth unemployment and NEET rates related in Q3?

## Key findings

- In Q3 2025, youth unemployment was highest in Greater Accra (49.3%) and lowest in Oti (12.0%).
- Rates rose in 15 of the 16 regions between Q2 and Q3. Central had the largest increase (7.9 percentage points), and Oti was the only region with a fall (0.5 points)
- Regional unemployment and NEET rates were strongly correlated (Pearson r = 0.929, n = 16).
- Western had the highest NEET rate (29.3%), so the two indicators do not rank regions identically.

## Contents

| File | Description |
|---|---|
| [`Ghana_Youth_Unemployment_Analysis.ipynb`](Ghana_Youth_Unemployment_Analysis.ipynb) | Data checks, descriptive statistics, rankings, charts and correlation |
| [`Regional Ghana Youth Unemployment Project.pdf`](Regional%20Ghana%20Youth%20Unemployment%20Project.pdf) | Full written report |

## Data

The inputs contain published regional estimates for ages 15–24. Each CSV contains one row per region.

| File | GSS source and selection |
|---|---|
| [Unemployment CSV](Ghana%20Youth%20Unemployment%202025%20%20GSS-1.csv) | [2025 Quarterly Labour Force Survey report](https://statsghana.gov.gh/gssmain/fileUpload/pressrelease/2025%20Q1-3%20QLFS%20Report.pdf), Table 6.7. Use the Q2 and Q3 unemployment rates for ages 15–24 for all 16 regions. |
| [NEET CSV](Ghana%20Youth%20NEET%20Q3%202025%20GSS%2015%20%204-1.csv) | [GSS Ghana in Numbers](https://ghin.statsghana.gov.gh/youth-bulge), “NEET rate by region, all young people, Q3 2025.” Use the ages 15–24 column for all 16 regions. |

The national row is excluded from both inputs. For North East's Q3 unemployment rate, this project uses the 24.8% reported in Table 6.7. The Ghana in Numbers page lists 24.6%.

## How to run

1. Download the repository and extract the ZIP, or clone it. Open a terminal in the repository folder.
2. Install the packages.

   ```bash
   python -m pip install pandas==2.2.3 matplotlib==3.10.8 seaborn==0.13.2 notebook
   ```

3. Open the notebook, restart the kernel, and run all cells.

   ```bash
   jupyter notebook Ghana_Youth_Unemployment_Analysis.ipynb
   ```

The analysis code was verified with Python 3.12.16 and the package versions above. Both CSVs are already beside the notebook.

| Result | Where to verify it |
|---|---|
| Descriptive statistics and Q3 unemployment rankings | `ghana_youth_unemployment_descriptive_statistics.csv` and `ghana_youth_unemployment_q3_2025.png` |
| Q2–Q3 changes by region | `ghana_youth_unemployment_results.csv` and `ghana_youth_unemployment_change_2025.png` |
| Q3 unemployment and NEET comparison | `ghana_youth_neet_ranking_q3_2025.csv`, `ghana_youth_unemployment_neet_scatter_q3_2025.png`, and the notebook cell that prints Pearson's r (0.929) |

## Limitations

The analysis is descriptive and does not identify causes. It covers only two quarters (one for NEET), uses aggregated regional figures and does not test sampling uncertainty. Regional averages are unweighted and differ from the official national rate.

## Coding assistance

OpenAI Codex helped update the CSV paths in `Ghana_Youth_Unemployment_Analysis.ipynb` and test the analysis with the two published data files. The check ran all code cells in order and verified the three charts, three tables, and Pearson correlation.
