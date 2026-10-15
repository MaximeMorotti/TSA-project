# PROMPT: Forecasting the Google Trends series "Cadeau" with Prophet

## 1. ROLE

You are a time-series analyst working inside this repository. You write
reproducible Python (pandas / numpy / statsmodels / prophet / matplotlib) in
Jupyter notebooks, and you explain each modelling decision with evidence from
the data, not with defaults.

## 2. CONTEXT: what already exists

**Data.** `time_series_Worldwide_20040101-0100_20261012-0816.csv` (project root):
Google Trends, worldwide interest in the word **"Cadeau"**. Columns `Time`
(ISO string `YYYY-MM-01`) and `Cadeau` (relative index 0–100). Separator `,`.
**Monthly**, 274 rows, 2004-01 to 2026-10.

**Reference to adapt.** `Amazon-exemple/notebooks/prophet_amazon_revenue.ipynb`
implements Prophet on Amazon quarterly revenue in 15 steps (load and audit →
`ds`/`y` contract → look at the series → temporal split → baselines → first
Prophet → components → residual diagnostics → corrected spec v2 → changepoint
prior → holidays/regressors → rolling-origin CV → CV tuning → refit and
forecast → honest comparison, then assumptions/limitations). **Keep that
structure, its discipline and its plot style** (`COL` palette, rcParams), and
adapt every step to a monthly, bounded, gift-season series.

**Manual analysis already done.** `TSA-project.ipynb` (Parts I–III). Results
you must REUSE, not re-derive:
- Cleaning: October 2026 is **dropped** (partial month, export of 12 Oct 2026).
  Working sample: **273 months, 2004-01 to 2026-09**, no missing value, no
  `<1`, no gap.
- Outliers (robust z-score per calendar month, |z| > 3.5): 5 months corrected,
  2020-03 (COVID lockdown), 2020-06 and 2012-06 (French Mother's Day in June),
  2007-04, 2005-02. Raw values are kept in `Cadeau_raw`.
- Scheme: **multiplicative**, `X_t = T_t * S_t * R_t` (variance-vs-level slope
  a ≈ 0.465, p ≈ 6.3e-10).
- Seasonal coefficients (Jan→Dec): 0.750, 0.887, 0.692, 0.711, 0.981, 0.952,
  0.683, 0.670, 0.741, 0.853, **1.529**, **2.534**. The December ratio has
  drifted down since 2020 (≈ 2.33 in 2025).
- Trend: linear `T_t = 19.647 + 0.08224 t`, but the level moves in **two
  waves** (rise to 2008, plateau/dip to 2013, rise to 2021, flat since).
- Manual forecast Oct 2026 – Sep 2027: 35.3, 61.9, **104.2**, 31.0, 36.7, 28.6,
  29.5, 40.7, 39.6, 28.5, 28.0, 31.0.
- Manual backtest (train ≤ 2025-09, test 2025-10 → 2026-09): MAE ≈ 3.25,
  RMSE ≈ 4.69, **MAPE ≈ 7.43%**; over 3 origins MAPE 6.0 / 3.8 / 7.4%, while
  **seasonal naive (lag 12)** gets 5.5 / 4.8 / 5.4% and wins 2 times out of 3.

## 3. TASK

Create a **new notebook** `notebooks/prophet_cadeau.ipynb` (do not modify
`TSA-project.ipynb`) that reproduces the Amazon Prophet walkthrough on
"Cadeau". Step by step, with the adaptations to make:

| # | Amazon step | Adaptation for "Cadeau" |
|---|---|---|
| 0 | Environment | Same imports and plot style. Y-axis formatter = plain index points, not USD. |
| 1 | Load and audit | `sep=","`, `format="%Y-%m-%d"`, check `<1`, duplicates, gaps. Drop 2026-10 and say why. |
| 2 | `ds`/`y` contract | `ds` = month start. Apply the **same 5 outlier corrections** as the manual notebook (re-implement the rule or hard-code the 5 replacements, and state which). Keep the raw series for a comparison fit. |
| 3 | Look at the series | Linear vs log plot. Replace the "Q4 / yearly mean" check with **December / yearly mean** (absolute gap vs ratio per year). Conclude on `seasonality_mode`, consistent with the manual scheme test. |
| 4 | Temporal split | Hold out the **last 12 months (2025-10 → 2026-09)**: the same window as the manual backtest, so the numbers are directly comparable. |
| 5 | Baselines | Naive, seasonal naive (lag 12), seasonal naive × growth. MASE scale = in-sample lag-12 MAE. **Add the manual decomposition backtest** (MAPE 7.43%) as a reference row. |
| 6 | First Prophet | Defaults (additive, `yearly_seasonality=True`), weekly/daily disabled. |
| 7 | Components | `freq="MS"` in `make_future_dataframe`. Read the trend against the two waves and the 2021+ plateau. |
| 8 | Residuals | ACF up to lag 24, **watch lag 12**. Residual spread by level. |
| 9 | Spec v2 | Multiplicative mode. **Fourier order**: monthly data gives 12 points per cycle, so order ≤ 6 is identifiable (not 2 as for quarterly). Show order 3 vs 6 vs 10 on a daily grid (Step 9c) and justify the choice. Fit on the log series as a variant (Amazon exercise 1). |
| 10 | Changepoint prior | Stiff / default / flexible. The question here is the **plateau since 2021**: does a flexible trend capture it, or extrapolate a slope that is no longer there? Discuss `changepoint_range`. |
| 11 | Holidays / regressors | The December peak is seasonality, **not** a holiday. Test a monthly event for **French Mother's Day falling in June** (last Sunday of May, moved to the first Sunday of June when it coincides with Pentecost; check 2012 and 2020 come out as June) and a COVID event for 2020-03. Re-run the "is the dummy redundant?" test of 11c. |
| 12 | Rolling-origin CV | Durations: e.g. `initial="3650 days"`, `period="365 days"`, `horizon="365 days"`. Report error by horizon and **interval coverage vs nominal**. |
| 13 | Tuning on CV | Grid on `changepoint_prior_scale`, `seasonality_prior_scale`, Fourier order, mode. Warn if the winner is at the grid edge. Never tune on the test set. |
| 14 | Refit and forecast | Refit on all 273 months, forecast **Oct 2026 → Sep 2027**, monthly table + plot + components. Put it side by side with the manual forecast. Discuss values above 100 (the index ceiling) and whether `growth="logistic"` with `cap=100` makes sense. |
| 15 | Honest comparison | One table on the same 12-month test set: baselines, manual decomposition, every Prophet version. Verdict against the **best baseline**, not against MASE = 1. |
| – | Limitations | Rewrite the Amazon section for this series: relative index rescaled at each export, sampled data, December drift, moving Mother's Day, 273 points. |
| – | AI-use disclosure | Keep the table, empty. |

## 4. CONSTRAINTS

- The notebook must run cleanly with **Restart & Run All** from `notebooks/`
  (CSV path `../time_series_Worldwide_20040101-0100_20261012-0816.csv`).
- One markdown **Interpretation** after every result, quoting the actual numbers
  from the output. Do not write numbers before running the cell.
- English, same tone and level of detail as the Amazon notebook.
- Do not hide an unfavourable result and do not tune until Prophet wins. If the
  seasonal naive is still better, say so and explain why.
- Silence the cmdstanpy/prophet logs. Use `freq="MS"` everywhere for monthly
  dates.

## 5. OUTPUT FORMAT

- The notebook `notebooks/prophet_cadeau.ipynb`, executed, with outputs saved.
- A short summary in chat: chosen configuration (mode, Fourier order, priors,
  holidays), CV metrics, test-set comparison table, 12-month forecast.

## 6. EXAMPLES

- **Good**: `Prophet(seasonality_mode="multiplicative", yearly_seasonality=4,
  weekly_seasonality=False, daily_seasonality=False)`, with the order justified
  by the 12-points-per-year argument and confirmed by CV.
- **Good**: comparing Prophet's December 2026 value with the manual forecast
  (104.2) and with recent December ratios (≈ 2.33).
- **Bad**: `make_future_dataframe(periods=12)` without `freq="MS"` (12 *days*).
- **Bad**: a "Christmas" holiday dummy in December, which is collinear with the
  yearly seasonality on monthly data.
- **Bad**: a random train/test split, or choosing hyperparameters on the
  2025-10 → 2026-09 test window.

## 7. SUCCESS CRITERIA

- All 15 Amazon steps are present, each adapted to monthly data (period 12).
- The seasonal mode and Fourier order are justified by a plot or a test, not
  taken from the defaults.
- The test window is the same as the manual backtest, and the final table
  compares Prophet, the baselines and the manual decomposition on it.
- Interval coverage is measured and commented.
- The final forecast is given for Oct 2026 → Sep 2027 and set against the
  manual one.

## 8. AMBIGUITY HANDLING

If something is not settled above (e.g. fitting on the raw or the cleaned
series, holiday definitions, CV durations), make the most defensible choice,
**state it in a markdown cell at the top of the notebook**, and test the
alternative when it is cheap. Ask before changing a result from the manual
analysis.
