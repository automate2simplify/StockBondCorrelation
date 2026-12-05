# Is the 60/40 Portfolio Still Diversified?

A short study of whether US bonds still diversify US equities, using 20 years of daily total returns.

## Finding

Since 2020, US stocks and bonds have moved together, so bonds have diversified a 60/40 portfolio far less than they used to.

| | 2004–2019 | 2020–2024 |
|---|---|---|
| Daily correlation | -0.12 (p = 0.11) | **+0.19** (p = 0.001) |
| Monthly correlation | 0.00 (p = 0.97) | **+0.57** (p < 0.001) |
| Monthly R-squared | 0.00 | **0.32** |

A single regression over 2004–2024 shows no daily relationship (correlation -0.01), because the two regimes cancel out.
Splitting the sample at 2020 reveals the shift.

## Key takeaways

- **Strongest at the monthly horizon,** where investors rebalance: since 2020, bond returns explain about a third of monthly stock returns.
- **A 20-year regression hides the shift.** The two regimes cancel out, so the full-period daily relationship looks like zero.
- **Robust to the window choice.** 3-, 6-, and 12-month rolling correlations all turn positive in early 2020 and stay mostly positive.
- **Inflation is the likely driver.** Stocks and bonds tend to move together when inflation is the main risk, as in 2021–2024.

![Stock-bond correlation turned positive in 2020](figures/Rolling%20Correlation.png)

## Update through November 2026

A second notebook, `Stock Bond Correlation - data to 11.20.2026.ipynb`, extends the data to the latest trading day and tests 2025 onward.

| | 2020–Nov 2026 | 2025–Nov 2026 (out of sample) |
|---|---|---|
| Daily correlation | **+0.18** (p < 0.001) | **+0.18** (p = 0.005) |
| Monthly correlation | **+0.50** (p < 0.001) | +0.13 (p = 0.21, 23 months) |

The regime has persisted out of sample on daily data. The monthly link has weakened in 2025–2026 but is not yet conclusive.

## Does inflation explain the shift?

A third notebook, [`Stock Bond Correlation and Inflation.ipynb`](Stock%20Bond%20Correlation%20and%20Inflation.ipynb), tests the most common explanation for the 2020 regime change and checks the break date formally. It adds US CPI (headline and core) and the 10-year Treasury yield from FRED, and labels each month with the CPI investors knew at the time.

- **Stocks and bonds move together when inflation is high.** The monthly correlation is **+0.40** when CPI is above 3%, versus **+0.05** otherwise. The difference is statistically significant (p = 0.004).
- **The effect grows with inflation:** +0.35 above 2.5%, +0.40 above 3%, +0.57 above 4%.
- **Core inflation matters more than headline.** With core CPI above 3%, the correlation is **+0.67**. That points to broad, persistent inflation as the driver, not energy spikes.
- **The limit:** before 2020, high headline inflation (mostly oil, with core low) changed nothing (p = 0.52). The finding rests on one episode, so it's consistent with the inflation explanation but doesn't prove it.
- **The data picks March 2020 as the break, and it's statistically significant.** Scanning every possible date puts the largest break there (bootstrap p = 0.011), which validates the date the first notebook chose by eye.
- **The regime still holds today:** CPI is 3.9% and the 1-year correlation is +0.24.

*Data note:* no CPI was published for October 2025 (government shutdown). The month is filled by interpolation. Leaving it blank gives the same result. See [METHODOLOGY.md](METHODOLOGY.md).

![Stock-bond correlation and inflation](figures/Correlation%20and%20Inflation.png)

## Data and method

For what each statistical test does, why it was chosen, and how to read the results, see [METHODOLOGY.md](METHODOLOGY.md).

- **Equities:** SPY (S&P 500 ETF). **Bonds:** AGG (US Aggregate Bond ETF). Adjusted closes, so returns include distributions.
- **Period:** AGG inception (late 2003) to December 31, 2024. Source: Yahoo Finance via `yfinance`.
- **Analysis:** full-period OLS regression (Newey-West standard errors), 63-, 126-, and 252-trading-day rolling correlations
  (about 3, 6, and 12 months), and
  separate regressions for 2004–2019 and 2020–2024 on daily and monthly returns.

## Methodology and tools

I framed the research question, designed the analysis, and validated every result. I used LLM assistants (ChatGPT for the first analysis, then Claude for subsequent analyses) to pressure-test and strengthen the statistical methods, and to automate repetitive workflow steps such as repository setup and commits.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook "Stock Bond Correlation.ipynb"
jupyter notebook "Stock Bond Correlation - data to 11.20.2026.ipynb"
jupyter notebook "Stock Bond Correlation and Inflation.ipynb"
```

Or open the notebook in [Google Colab](https://colab.research.google.com/) and choose **Runtime → Run all**.

## Limitations

- Two ETFs stand in for each asset class.
- The inflation test rests mainly on one episode (2021 onward). Inflation surprises or market-implied inflation (breakevens) would sharpen it.

---
Phillip Kim · [LinkedIn](https://www.linkedin.com/in/phillip-kim)
