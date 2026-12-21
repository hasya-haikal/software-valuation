# Does the market really value software growth over profitability?

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hasya-haikal/software-valuation/blob/main/notebooks/software_valuation.ipynb)

**A cross-sectional study of US-listed software companies, with a Datadog valuation.** Snapshot: 21 December 2026.

## Question

Across US-listed software companies worth at least $2bn, how many times more does the stock market reward one extra point of revenue growth than one extra point of free-cash-flow (FCF) margin? And what share price does that imply for Datadog (DDOG)?

The question matters because the industry disagrees on the answer:

| View | Weight on growth vs margin |
| --- | --- |
| **Rule of 40** (the standard SaaS heuristic) | 1x: growth % + margin % |
| **Bessemer Venture Partners**, "Rule of X" (2024) | 2–3x for public cloud companies |
| **Meritech Capital** regression (6 Nov 2026) | 5.3x, its highest since late 2021 |

## Key findings

> ⟨Replace the bracketed values with the output of section 7 of the notebook.⟩

1. **Growth and margin explain about a quarter of software valuations.** The Rule of 40 alone explains R² = ⟨0.24⟩ of the variation in EV / implied ARR across ⟨n⟩ companies. The rest reflects factors such as market size, AI exposure and expected growth.
2. **On trailing data, the market weights growth and margin roughly equally.** Growth is worth ⟨1.2⟩x as much as FCF margin (95% CI ⟨x–y⟩). Without influential outliers, the ratio is ⟨1.4⟩x (95% CI ⟨0.9–2.5⟩). Equal weighting cannot be rejected (p = ⟨…⟩).
3. **That is well below Meritech's 5.3x, and the gap is not explained by sample mix.** Restricting the sample to high-growth companies (≥15%) does not raise the ratio. The most likely explanation is that Meritech uses *forward* consensus estimates, while this study uses *trailing* figures. Markets price expected growth, and past growth is a noisy stand-in for it.
4. **Datadog trades at a premium to what its growth and margin justify.**
   - At **$203.43**, it trades at **14.5x** EV/ARR, against a model-fitted **8.0x**.
   - That implies **$125** a share, **38% below** the current price.
   - Today's price sits above the model's 50% range ($85–$187), but inside its 90% range ($51–$342) and its trading comps range ($101–$263).
   - **Reading:** a premium, not an extreme one, consistent with the market pricing growth that trailing figures don't capture.

![Rule of 40 scatter](figures/fig1_rule_of_40_scatter.png)
![Growth vs margin weight against benchmarks](figures/fig2_ratio_vs_benchmarks.png)
![Datadog football field](figures/fig3_football_field.png)

## Method in brief

- **Sample:** every US-listed company in Yahoo Finance's "Software—Application" and "Software—Infrastructure" industries with a market cap of at least $2bn (194 companies). Exclusion rules are applied in order and logged with reasons: non-USD reporting, OTC duplicates, revenue over $50bn, missing data, gross margin under 50%, implausible growth or FCF, and a documented manual list of non-software businesses.
- **Valuation multiple:** EV / implied ARR, where EV = market cap + debt − cash, and implied ARR = latest quarter's revenue × 4 (the same base Meritech uses).
- **Growth:** latest quarter's revenue vs the same quarter a year earlier.
- **FCF margin:** last four quarters' free cash flow ÷ revenue. As a robustness check, the same measure after deducting stock-based compensation.
- **Model:** OLS of log(EV/ARR) on growth and FCF margin, with HC3 robust standard errors. The growth ÷ margin ratio gets a 2,000-draw bootstrap 95% confidence interval. Robustness checks: levels instead of logs, without influential points (Cook's distance > 4/n), high-growth companies only, and SBC-adjusted FCF.
- **Valuation:** Datadog is excluded from estimation, then valued out of sample. EV → equity (minus net debt) → per share. The football field compares the 52-week range, screened and curated trading comps, and 50% and 90% regression prediction intervals.

Full definitions, every exclusion rule and the limitations are in **[docs/methodology.md](docs/methodology.md)**.

## Limitations

- **Trailing, not forward, figures.** Banks use consensus forecasts from FactSet or Capital IQ, which aren't free. This is the main caveat, and the most likely reason the results differ from Meritech's.
- **One snapshot in time.** The growth-vs-margin weight moves a lot over time; Meritech's has ranged from 1.9x to 9.4x since 2020.
- **Yahoo Finance data can contain errors.** Five companies' latest quarterly revenue was cross-checked against their results press releases: ⟨result⟩.
- **Industry labels are loose.** Yahoo files some payments and consumer-finance companies under software. The rules and the manual list handle this, but judgement is involved.

## Run it yourself

Click **Open in Colab** above, then **Runtime → Run all**. The download takes about 5–8 minutes and is cached. Every research choice (sample, thresholds, comps, target company) is in the settings cell at the top. Change `TARGET` to value a different company.

The repository contains no downloaded market data. Yahoo Finance's terms restrict redistribution, so the notebook fetches it fresh.

## Sources

- Meritech Capital growth/FCF regression, via [Dealroom, Nov 2026](https://dealroom.co/news/172799-meritech-public-software-now-values-growth-5-3-times-more-than-cash-flow/)
- Bessemer Venture Partners, [The Rule of X](https://www.bvp.com/atlas/the-rule-of-x) (2024)
- McKinsey, [SaaS and the Rule of 40](https://www.mckinsey.com/industries/technology-media-and-telecommunications/our-insights/saas-and-the-rule-of-40-keys-to-the-critical-value-creation-metric)

## How this was made

The analysis was developed step by step with an AI assistant (Claude). I ran every step, checked the data and wrote the interpretation.
