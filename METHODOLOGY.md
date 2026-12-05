# Methodology

This explains each statistical technique used across the three notebooks: what it does, why it was chosen, and how to read the results. The [project summary](README.md) has the findings. This page is for anyone who wants to check how they were reached.

## Reading the numbers

- **Correlation** runs from −1 to +1. Positive means stocks and bonds tend to move in the same direction, so bonds give less protection when stocks fall. Negative means they offset each other, which is what a 60/40 portfolio relies on. Near zero means they're unrelated.
- **Beta** is the slope of the regression: how much stock returns move, on average, for each 1% move in bond returns.
- **p-value** is the probability of seeing a result at least this strong if there were truly no relationship (or no difference). Below 0.05 is the usual bar for "statistically significant." It measures how surprising the result would be under the null, not how large or important the effect is.
- **R-squared** is the share of the variation in stock returns explained by bond returns.

## 1. Data choices

| Choice | Why |
|---|---|
| **SPY and AGG, adjusted closes** | Liquid, widely held proxies for US equities and US investment-grade bonds. Adjusted prices include dividends and coupons, so returns are total returns. |
| **Start in late 2003** | AGG's inception. Using one data source for the whole period avoids splicing different series. |
| **Daily and monthly returns** | Daily data gives many observations, but it's noisy and picks up short-term trading effects. Monthly data matches how a 60/40 investor rebalances and measures risk. Showing both tests whether a result depends on the horizon. |

## 2. Regression with Newey-West standard errors (all notebooks)

**What:** an ordinary least squares (OLS) regression of stock returns on bond returns. Its slope (beta) and correlation summarize the relationship.

**Why Newey-West (HAC) standard errors:** standard OLS p-values assume each day's or month's error is independent and equally variable. Market returns violate both assumptions: volatility clusters (calm and turbulent periods), and errors can be correlated over time. Newey-West standard errors (heteroskedasticity- and autocorrelation-consistent, HAC) adjust for both. They usually make p-values more conservative, so a result that's significant with them is more trustworthy.

## 3. Rolling correlations (notebooks 1 and 2)

**What:** the correlation computed over a moving window: 63, 126, and 252 trading days (about 3, 6, and 12 months).

**Why three windows:** a short window reacts quickly and shows *when* the sign changed, but it's noisy. A long window is smoother and shows whether the change *lasted*. All three turning positive in early 2020 means the shift isn't an artifact of one window length.

## 4. Regime regressions and the out-of-sample check (notebooks 1 and 2)

**What:** the same regression run separately before 2020 and after, and on 2025 onward.

**Why:** a single 20-year regression averaged two opposite regimes into roughly zero. Splitting the sample shows each regime directly. The 2025-onward test uses data the original study never saw, so it checks whether the finding holds outside the period that suggested it. That's the standard defense against fitting a story to noise.

## 5. Inflation regimes (notebook 3)

**What:** each month is labeled "high inflation" when year-over-year CPI is above a threshold (3% in the main test).

**Avoiding look-ahead bias:** CPI for a month is published in the middle of the following month. Each return month is labeled with the **previous** month's CPI, which an investor would actually have known. Using same-month CPI would quietly use information that wasn't yet available.

**Missing data:** no CPI was published for October 2025 (government shutdown). There were three ways to handle it:

| Option | Effect | Decision |
|---|---|---|
| Leave it blank | October 2025 and October 2026 inflation can't be computed (both need October 2025), so two months drop out, including the latest reading | Used as a robustness check |
| Carry September forward | The next "12-month" change would really span 13 months | Rejected: it's wrong |
| Interpolate between September and November | Keeps every month | **Chosen** |

The cost of interpolating is a small look-ahead: the filled value uses November 2025 CPI, which wasn't published until December, so one return month (November 2025) is labeled with information investors didn't yet have. To show this doesn't drive the result, notebook 3 reruns the main test with the gap left blank (the "gap left blank" row in its robustness table). The result is unchanged: +0.41 vs. +0.05, p = 0.004.

**Why a 3% threshold, and why test others:** 3% is a round level clearly above the Fed's 2% target. Any single cutoff is a choice, so the test is repeated at 2.5% and 4%. A result that only appears at one threshold would be fragile.

**Why core CPI too:** headline CPI includes food and energy, which swing with oil prices. Core CPI excludes them and tracks broad, persistent inflation. Comparing the two tells you *which kind* of inflation matters.

## 6. Testing the difference between regimes (notebook 3)

Two complementary tests ask the same question, "is the relationship different in high-inflation months?":

- **Fisher z-test:** compares two correlations directly. Correlations aren't normally distributed (they're bounded at ±1), so each is transformed (Fisher's z, the inverse hyperbolic tangent) before comparing. Simple and easy to explain.
- **Interaction regression:** one regression of stock returns on bond returns, a high-inflation indicator, and their product (`Bonds × High`). The coefficient on the product is the *change* in beta during high inflation, and its p-value tests whether that change is real. It uses Newey-West standard errors, so it's robust to volatility clustering, which the Fisher test is not.

**Result:** both agree. At the 3% threshold the correlation is +0.40 vs. +0.05 (Fisher p = 0.004) and beta rises by 1.01 (p = 0.011). The effect grows with the threshold and is strongest for core CPI.

**The key robustness check:** the same test on 2004–2019 alone shows no difference (p = 0.52). High-inflation months in that period were mostly energy spikes with low core inflation. So the evidence comes from one episode (2021 onward). It's consistent with the inflation explanation but can't separate inflation from other things that changed at the same time, such as the pandemic, Fed tightening, and fiscal policy. Correlation is not causation.

## 7. Finding the break date (notebook 3)

**The problem:** the first notebook split the sample at 2020 by looking at the chart. A date chosen by eye after seeing the data will almost always "look" significant, so a standard test at that date overstates the evidence.

**Chow scan (sup-F, or Quandt-Andrews):** for every candidate month (excluding the first and last 15% so each side has enough data), fit separate regressions before and after and compute the Chow F-statistic, which measures how much the split improves the fit. The month with the largest F is the data's own best estimate of the break.

**Bootstrap p-value:** because the date was found by searching, the largest F has to be judged against the largest F you'd get by searching *pure noise*, not against an ordinary F-table. The notebook simulates that directly:

1. Fit a single regression with no break.
2. Create 999 artificial histories: keep the no-break fit and re-sign each residual at random (+1 or −1). This "wild bootstrap" preserves each month's volatility.
3. Run the full scan on each artificial history and record its largest F.
4. The p-value is the share of artificial histories whose largest F is at least as big as the real one.

**Result:** the largest break falls in **March 2020**, matching the date chosen by eye, and only 1.1% of the no-break simulations produce a break that large (**bootstrap p = 0.011**). The break is statistically significant.

**CUSUM test:** a second, independent stability check that tracks the running sum of regression errors. It doesn't reject stability here (p = 0.12). That's expected: CUSUM mainly detects shifts in the *average level* of returns and has little power against a change in the *slope* between two assets, which is what happened here. It's reported for completeness, not as evidence against the break.

## Limitations

- Two ETFs stand in for each asset class. Long-duration Treasuries, credit, or international markets could behave differently.
- Inflation regimes use a simple threshold. Inflation *surprises* (CPI versus forecasts), market-implied inflation (10-year breakevens), or a regime-switching model would be sharper tools.
- One post-2020 episode drives the inflation result, so it can't be generalized with confidence until another high-inflation period is observed.
