# Regional Youth Unemployment in Ghana, Q2–Q3 2025

A descriptive analysis in Python of unemployment among young people aged 15–24 across Ghana’s 16 regions, with a Q3 comparison against NEET rates (not in employment, education or training).

**Author:** Clara Owusuwah Mac-Arthur

## Research question

How did youth unemployment vary across Ghana’s 16 regions between Q2 and Q3 2025, and how closely were regional youth unemployment and NEET rates related in Q3?

## Key findings

- In Q3 2025, youth unemployment was highest in Greater Accra (49.3%) and lowest in Oti (12.0%).
- Rates rose in 15 of the 16 regions between Q2 and Q3. Central had the largest increase (7.9 percentage points), and Oti was the only region with a fall (0.5 points).
- Regional unemployment and NEET rates were strongly correlated (Pearson r = 0.929, n = 16).
- Western had the highest NEET rate (29.3%), so the two indicators do not rank regions identically.

## Contents

| File | Description |
|---|---|
| [`Ghana_Youth_Unemployment_Analysis.ipynb`](Ghana_Youth_Unemployment_Analysis.ipynb) | Data checks, descriptive statistics, rankings, charts and correlation |
| [`Regional Ghana Youth Unemployment Project.pdf`](Regional%20Ghana%20Youth%20Unemployment%20Project.pdf) | Full written report |

## Data

The figures are published regional estimates from the Ghana Statistical Service (GSS) 2025 Quarterly Labour Force Survey. The notebook reads two CSV files:

| File | Columns |
|---|---|
| `Ghana_Youth_Unemployment_2025_Q2_Q3_Official_GSS.csv` | `region`, `q2_2025_pct`, `q3_2025_pct` |
| `Ghana_Youth_Neet_Q3_2025_GSS_15_24.CSV` | `region`, `neet_q3_2025_pct` |

## How to run

1. Install the requirements: `pip install pandas matplotlib seaborn jupyter`
2. Place the two CSV files in the same folder as the notebook.
3. Run `jupyter notebook Ghana_Youth_Unemployment_Analysis.ipynb` and run all cells.

The notebook saves three charts (PNG) and three summary tables (CSV) to the same folder.

## Limitations

The analysis is descriptive and does not identify causes. It covers only two quarters (one for NEET), uses aggregated regional figures and does not test sampling uncertainty. Regional averages are unweighted and differ from the official national rate.
