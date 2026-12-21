# Methodology

## 1. Research question and hypotheses

**Question:** Across US-listed software companies worth at least $2bn, how many times more does the market reward one point of revenue growth than one point of FCF margin, and what does that imply for Datadog's share price?

| # | Hypothesis | Test | Rejected if… |
| --- | --- | --- | --- |
| H1 | Growth and margin explain a meaningful share of software valuations | R² of log(EV/ARR) on growth and FCF margin | R² close to 0 |
| H2 | The market weights growth more than margin | Wald test of β_growth = β_margin; bootstrap CI of the ratio | The CI includes 1 / p > 0.05 |
| H3 | The trailing-data ratio differs from Meritech's forward-data 5.3x | Does the 95% CI include 5.3? | The CI includes 5.3 |
| H4 | Datadog's price differs from what its growth and margin justify | Out-of-sample prediction interval vs current price | The price sits inside the 50% interval |

## 2. Sample construction

1. **Screen:** Yahoo Finance equity screener, region = US, industry ∈ {Software—Application, Software—Infrastructure}, intraday market cap ≥ $2bn.
2. **Exclusion rules,** applied in this order and logged in `tables/drop_log.csv`:

| Rule | Why |
| --- | --- |
| Not reporting in USD | Like-for-like comparison |
| OTC listing | Over-the-counter duplicates of foreign companies |
| Revenue over $50bn | Valuation reflects much more than software (Microsoft, Oracle, Uber) |
| Missing EV, revenue, growth or FCF | Cannot be measured |
| EV not positive | A multiple is meaningless |
| Gross margin below 50% | Not software economics (ride-hailing, payments, bitcoin mining) |
| Growth outside −50% to +150% | Likely M&A or a data error |
| FCF margin outside ±100% | Almost always a data error at this size |
| Manual list (`NOT_SOFTWARE`) | Labelled "software" by Yahoo but not a software business; each entry has a reason |

## 3. Variable definitions

| Variable | Definition | Source field |
| --- | --- | --- |
| EV | Market cap + total debt − total cash | `marketCap`, `totalDebt`, `totalCash` |
| Implied ARR | Latest quarter's revenue × 4 | `quarterly_income_stmt` "Total Revenue" |
| EV/ARR | EV ÷ implied ARR | — |
| Growth | Latest quarter's revenue ÷ the same quarter a year earlier − 1 (the quarters must be 350–380 days apart) | "Total Revenue" |
| FCF margin | Sum of the last 4 quarters' FCF ÷ the last 4 quarters' revenue (the quarters must be consecutive) | `quarterly_cashflow` "Free Cash Flow" |
| FCF after SBC | (FCF − stock-based compensation) ÷ revenue | "Stock Based Compensation" |
| Rule of 40 | Growth % + FCF margin % | — |

Why EV / *implied ARR*: it is the base Meritech uses, so the results are directly comparable, and it reflects the current revenue run-rate rather than revenue from up to a year ago.

## 4. Estimation

- **Main model:** log(EV/ARR) = α + β_g · growth + β_f · FCF margin + ε, estimated by OLS with HC3 heteroskedasticity-robust standard errors. Logs are used because multiples are right-skewed; Palantir alone trades above 50x.
- **Interpretation:** 100 × (e^β − 1) is the % change in the multiple per percentage point.
- **Headline statistic:** β_g ÷ β_f. A ratio of two estimates has no simple standard error, so its 95% CI comes from a pairs bootstrap (2,000 resamples of companies).
- **H2 test:** Wald test of β_g − β_f = 0. This is more reliable than the ratio CI when β_f is imprecise.
- **Robustness checks:** (B) FCF after SBC; (C) levels instead of logs (Meritech-style); (D) without influential points (Cook's distance > 4/n); (E) companies with growth ≥ 15% only.
- **The target is held out** of estimation, so its valuation is out of sample.

## 5. Valuation (H4)

- **Equity value per share** = (multiple × implied ARR − net debt) ÷ shares outstanding.
- **Regression:** 50% and 90% *prediction* intervals for a single company. These are much wider than confidence intervals for the coefficients, which is expected.
- **Comps (screen):** peers within ±10 points of the target's growth, with gross margin ≥ 70%; interquartile range of EV/ARR.
- **Comps (curated):** a banker-style peer set chosen by business model (infrastructure, security and observability software): DT, ESTC, SNOW, MDB, NET, CRWD, ZS, GTLB, S, FROG, PANW.
- **52-week trading range** as the market reference.

## 6. Limitations

1. **Trailing, not forward, figures.** Consensus forecasts are not freely available. Markets price expected growth, so trailing growth is a noisy stand-in. This likely biases β_g towards zero (attenuation bias) and the ratio downwards relative to Meritech.
2. **One snapshot.** The weighting changes with market regimes.
3. **Data quality.** Yahoo Finance data can contain errors. Spot-checked against company filings; see the README.
4. **Omitted variables.** Net revenue retention, market size and AI exposure all matter and are not in the model. McKinsey finds companies with net revenue retention of at least 120% trade at a median of 21x EV/revenue, against 9x for the rest.
5. **Judgement in the sample.** The manual non-software list and the curated comps involve choices; both are documented so others can challenge them.

## 7. References

- Bessemer Venture Partners (2024). *The Rule of X.* https://www.bvp.com/atlas/the-rule-of-x
- Dealroom (Nov 2026). *Meritech: public software now values growth 5.3 times more than cash flow.* https://dealroom.co/news/172799-meritech-public-software-now-values-growth-5-3-times-more-than-cash-flow/
- McKinsey & Company. *SaaS and the Rule of 40: Keys to the critical value creation metric.* https://www.mckinsey.com/industries/technology-media-and-telecommunications/our-insights/saas-and-the-rule-of-40-keys-to-the-critical-value-creation-metric
- Software Equity Group. *The Rule of 40* (weighted Rule of 40: 1.33 × growth + 0.67 × margin). https://softwareequity.com/blog/rule-of-40/
