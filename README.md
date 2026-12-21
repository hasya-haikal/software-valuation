# Does the market really value software growth over profitability?

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hasya-haikal/software-valuation/blob/main/software_valuation.ipynb)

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

1. **Growth and margin explain about a quarter of software valuations.** The Rule of 40 alone explains R² = 0.26 of the variation in EV / implied ARR across 104 companies. The rest reflects factors such as market size, AI exposure and expected growth.
2. **On trailing data, growth and margin are weighted roughly equally.** Growth is worth 1.17x as much as FCF margin (95% CI 0.57–3.78); without influential outliers, 1.35x (95% CI 0.88–2.44). Equal weighting cannot be rejected (p = 0.785). The intervals still overlap the low end of Bessemer's 2–3x, so the data favour weights between about 1x and 2.5x rather than proving them exactly equal.
3. **That is well below Meritech's 5.3x, which lies outside both main intervals.** Sample mix does not appear to explain the gap: among high-growth companies only (≥15%), the ratio does not rise, although that subsample is too small for a precise estimate. The most likely explanation is that Meritech uses *forward* consensus estimates, while this study uses *trailing* figures. Markets price expected growth, and past growth is a noisy stand-in for it.
4. **Datadog trades at a premium to what its growth and margin justify.**
   - At **$203.43**, it trades at **14.5x** EV/ARR, against a model-fitted **8.0x**.
   - That implies **$125** a share, **38% below** the current price.
   - Today's price sits above the model's 50% range ($85–$187), but inside its 90% range ($51–$342) and its trading comps range ($101–$263).
   - **Reading:** a premium, not an extreme one, consistent with the market pricing growth that trailing figures don't capture.

![Rule of 40 scatter](fig1_rule_of_40_scatter.png)
![Growth vs margin weight against benchmarks](fig2_ratio_vs_benchmarks.png)
![Datadog football field](fig3_football_field.png)
## Method in brief

- **Sample:** every US-listed company in Yahoo Finance's "Software—Application" and "Software—Infrastructure" industries with a market cap of at least $2bn (194 companies). Exclusion rules are applied in order and logged with reasons: non-USD reporting, OTC duplicates, revenue over $50bn, missing data, gross margin under 50%, implausible growth or FCF, and a documented manual list of non-software businesses.
- **Valuation multiple:** EV / implied ARR, where EV = market cap + debt − cash, and implied ARR = latest quarter's revenue × 4 (the same base Meritech uses).
- **Growth:** latest quarter's revenue vs the same quarter a year earlier.
- **FCF margin:** last four quarters' free cash flow ÷ revenue. As a robustness check, the same measure after deducting stock-based compensation.
- **Model:** OLS of log(EV/ARR) on growth and FCF margin, with HC3 robust standard errors. The growth ÷ margin ratio gets a 2,000-draw bootstrap 95% confidence interval. Robustness checks: levels instead of logs, without influential points (Cook's distance > 4/n), high-growth companies only, and SBC-adjusted FCF.
- **Valuation:** Datadog is excluded from estimation, then valued out of sample. EV → equity (minus net debt) → per share. The football field compares the 52-week range, screened and curated trading comps, and 50% and 90% regression prediction intervals.

Full definitions, every exclusion rule and the limitations are in **[methodology.md](methodology.md)**.

## Limitations

- **Trailing, not forward, figures.** Banks use consensus forecasts from FactSet or Capital IQ, which aren't free. This is the main caveat, and the most likely reason the results differ from Meritech's.
- **One snapshot in time.** The growth-vs-margin weight moves a lot over time; Meritech's has ranged from 1.9x to 9.4x since 2020.
- **Yahoo Finance data can contain errors.** Five companies' latest quarterly revenue was cross-checked against their results press releases: ⟨result⟩.
- **Industry labels are loose.** Yahoo files some payments and consumer-finance companies under software. The rules and the manual list handle this, but judgement is involved.

## Sources

- Meritech Capital growth/FCF regression, via [Dealroom, Nov 2026](https://dealroom.co/news/172799-meritech-public-software-now-values-growth-5-3-times-more-than-cash-flow/)
- Bessemer Venture Partners, [The Rule of X](https://www.bvp.com/atlas/the-rule-of-x) (2024)
- McKinsey, [SaaS and the Rule of 40](https://www.mckinsey.com/industries/technology-media-and-telecommunications/our-insights/saas-and-the-rule-of-40-keys-to-the-critical-value-creation-metric)

## How this was made

The development of the analysis, particularly the code, was created using an AI tool for augmentation purposes (Claude). Data checking, interpretations, and the code were run by a human (me).
