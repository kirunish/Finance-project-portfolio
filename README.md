# Finance Portfolio

My projects in financial analysis, forecasting, valuation and risk.

| Project | Focus |
|---|---|
| [Maruti Suzuki Financial Model](https://github.com/kirunish/maruti-suzuki-financial-model) | Company analysis, forecasting, valuation and risk |
| [FP&A Budgeting and Forecasting](https://github.com/kirunish/fpa-budgeting-forecasting-py-sql) | Sales forecasting, budgeting, variance and risk (synthetic data) |

---

## 1. Maruti Suzuki Financial Model

A 16-tab Excel valuation model of Maruti Suzuki India (NSE: MARUTI), built on public disclosures as of September 2026. Educational project, not investment advice.

**What it covers**
- Historical analysis (FY2021 to FY2026), ratios, DuPont and Altman Z-Score
- Integrated three-statement forecast (FY2027E to FY2031E)
- DCF and comparable peer valuation
- One-day parametric Value at Risk (VaR)

**Key findings**
- Revenue grew at a 21.1% CAGR from FY2021 to FY2026, reaching INR 1,83,316 crore, and is forecast to reach INR 3,36,173 crore by FY2031E (12.9% CAGR).
- ROE was 13.7% in FY2026, supported by margin and asset turnover with little leverage. The Altman Z-Score of 8.86 is in the safe zone.
- DCF value is INR 8,303 per share, about 31% below the market price of INR 12,103 (18 September 2026). The blended peer P/E and EV/EBITDA value is INR 14,202, about 17% above it.
- One-day VaR is 2.37% at 95% confidence and 3.38% at 99%.

**What I learned**
- Valuation methods can disagree widely, so the assumptions behind each matter as much as the result.
- Heavy near-term capital spending and a 12.63% discount rate weigh on the DCF value.

**Tools:** Excel (linked three-statement model, DCF, sensitivity tables, dashboard), Word (findings report)

---

## 2. FP&A Budgeting and Forecasting

An end-to-end planning cycle for a fictional coffee-equipment company. All data is synthetic.

**What it covers**
- Backtesting of three forecasting methods
- 2026 budget against actual, split into price, volume and mix
- Driver-based 2027 budget, scenarios and Monte Carlo simulation

**Key findings**
- Weighted forecast error on 2026 ranged from 5.6% to 6.3% across the three methods.
- Revenue matched budget at INR 47.0 crore, but lower volume (-0.68 crore) was offset by better mix (+0.67 crore).
- The 2027 base case shows INR 2.0 crore operating profit on INR 54.3 crore revenue, with a 16% simulated chance of loss.

**What I learned**
- A simple forecasting method can compete with machine learning.
- A budget that matches in total can hide offsetting problems.
- Assumptions matter: the budget's price and cost increases match those used to generate the data, so the near-zero price variance is not evidence of accuracy.

**Tools:** Python (pandas, NumPy, scikit-learn, statsmodels, Matplotlib), SQL (SQLite), Excel

---

## Skills demonstrated

Financial modelling, valuation, budgeting, forecasting, variance analysis and risk analysis.
