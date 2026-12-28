# Facebook (Meta) stock returns analysis

Exploratory analysis and hypothesis tests on 3,494 days of Facebook (Meta) prices and volume, from 18 May 2012 to 13 April 2026.

| Question | Tests | Mann-Whitney p | Second test p | Holm p | Decision |
|---|---|---|---|---|---|
| RQ1: Are returns higher around the turn of the month? | Mann-Whitney, Welch t | 0.415 | 0.184 | 0.831 | Do not reject H0 |
| RQ2: Is relative volume higher on large fall days than on large rise days? | Mann-Whitney, Welch t | 0.048 | 0.064 | 0.193 | Do not reject H0 |
| RQ3: Do 5-day returns differ after large falls and large rises? | Mann-Whitney, permutation | 0.117 | 0.246 | 0.352 | Do not reject H0 |
| RQ4: Do next-day returns differ above and below the 200-day average? | Mann-Whitney, Welch t | 0.663 | 0.613 | 0.831 | Do not reject H0 |

RQ1 and RQ2 are one-sided. RQ3 and RQ4 are two-sided. A large move is a daily change of 3% or more.

## Run it

```
pip install -r requirements.txt
jupyter notebook fb_stock_analysis.ipynb
```

Then choose Run All. Figures are saved in `figures/` and result tables as `results_*.csv`.

To run it without installing anything, [open the notebook in Google Colab](https://colab.research.google.com/github/kompallisrikari/fb-stock-analysis/blob/main/fb_stock_analysis.ipynb) and choose Runtime, then Run all. The notebook reads the data from this repository when there is no local copy.

## What is in the notebook

1. Setup and data loading
2. Data quality checks
3. Pre-processing and feature engineering
4. Exploratory data analysis, with stationarity and dependence checks
5. Assumption checks and hypothesis tests
6. Robustness: other thresholds, Newey-West errors, two halves of the sample, smallest detectable difference
7. Conclusion
