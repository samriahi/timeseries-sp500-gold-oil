# Time Series Analysis: S&P 500 vs Gold & Crude Oil

**Course Project** — Time Series Analysis, Allameh Tabataba'i University (Summer 2026)  
**Student:** Sam Riahi | **Supervisor:** Dr. Salehi-Rad

---

## 📊 Overview
Investigates the impact of daily **Gold** and **Brent Crude Oil** prices on the **S&P 500** index using multivariate **SARIMAX** models with exogenous regressors.

- **Data:** 4,172 daily observations (Jan 2010 – Dec 2025) from [Kaggle: Global & Indian Financial Markets Dataset 2025](https://www.kaggle.com/datasets/muzaddidafaque/global-and-indian-financial-markets-dataset-2025)
- **Methods:** ADF stationarity testing, Engle-Granger cointegration, ACF/PACF analysis, SARIMAX model selection via AIC
- **Best Model:** `SARIMAX(1,1,1)(1,0,1,5)` — AIC: 31,659.02

---

## 🔑 Key Findings

| Variable | Coefficient (on Δ) | p-value | Significance |
|----------|-------------------|---------|--------------|
| **Crude Oil (Δ)** | **+4.191** | **<0.001** | ✅ **Significant** |
| **Gold (Δ)** | -0.015 | 0.443 | ❌ Not Significant |

### Interpretation
- **Daily oil price changes** have a **significant positive effect** on daily S&P 500 changes (coef=4.19, p<0.001)
- **Gold** shows strong raw correlation with S&P 500 (r=0.82) but **no independent effect** after controlling for oil & time dynamics
- **Engle-Granger test**: No cointegration found → relationship is **short-run co-movement**, not long-run equilibrium
- **Forecasting**: SARIMAX ≈ Naive (Random Walk) on 835-day test horizon — consistent with **Efficient Market Hypothesis**

---

## 📁 Repository Structure
```
├── TimeSeries_Analysis_SUBMIT.ipynb   # Full analysis notebook (Persian, 1600+ lines)
├── TimeSeries_Analysis_Report.html    # Rendered HTML report (1.3 MB)
├── daily_market_data.csv              # Raw data (4,173 rows × 26 cols)
├── requirements.txt                   # Python dependencies
├── .gitignore
└── README.md                          # This file
```

---

## 🚀 Run Locally

```bash
# 1. Clone & enter
git clone https://github.com/<your-username>/timeseries-sp500-gold-oil.git
cd timeseries-sp500-gold-oil

# 2. Install dependencies
pip install -r requirements.txt

# 3. Launch notebook
jupyter notebook TimeSeries_Analysis_SUBMIT.ipynb
```

> **Note:** The CSV data is included. If you need to re-download, use the Kaggle link above and place `daily_market_data.csv` in the project root.

---

## 🛠️ Tech Stack
- **Python 3.11+**
- `pandas`, `numpy` — data manipulation
- `statsmodels` — SARIMAX, ADF, cointegration, Ljung-Box
- `scikit-learn` — evaluation metrics (MAE, RMSE, MAPE, R²)
- `matplotlib`, `seaborn` — visualization
- `jupyter` — interactive analysis

---

## 📈 Model Summary

| Metric | Value |
|--------|-------|
| **Model** | SARIMAX(1,1,1)(1,0,1,5) |
| **AIC** | 31,659.02 |
| **BIC** | 31,701.79 |
| **Log-Likelihood** | -15,822.51 |
| **Durbin-Watson** | 1.99 (no lag-1 autocorr) |
| **Shapiro-Wilk** | p=0.000 (non-normal residuals) |
| **Ljung-Box (lag 30)** | p<0.001 (residual autocorr remains) |

---

## 📚 References
1. **Dataset:** Dafaque, M. (2025). *Global & Indian Financial Markets Dataset 2025*. Kaggle.
2. Box, G. E. P., & Jenkins, G. M. (1970). *Time Series Analysis: Forecasting and Control*.
3. Hamilton, J. D. (1994). *Time Series Analysis*. Princeton University Press.
4. Hyndman, R. J., & Athanasopoulos, G. (2021). *Forecasting: Principles and Practice* (3rd ed.).
5. Engle, R. F., & Granger, C. W. J. (1987). Co-integration and error correction. *Econometrica*, 55(2), 251–276.
6. Statsmodels Documentation: [SARIMAX](https://www.statsmodels.org/stable/generated/statsmodels.tsa.statespace.sarimax.SARIMAX.html)

---

## 📜 License
Academic project — for portfolio demonstration only. Not financial advice.

---

**Prepared by Sam Riahi** — Statistician / Data Scientist  
[GitHub](https://github.com/sam-riahi) • [LinkedIn](https://linkedin.com/in/sam-riahi)