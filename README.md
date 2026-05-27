# Is the Phillips Curve Still Alive?
### A Comparative Econometric Analysis of the United States and the Euro Area, 1960–2025

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter&logoColor=white" />
  <img src="https://img.shields.io/badge/statsmodels-0.14-green" />
  <img src="https://img.shields.io/badge/linearmodels-IV%2F2SLS-purple" />
  <img src="https://img.shields.io/badge/Data-FRED%20%7C%20Eurostat-red" />
  <img src="https://img.shields.io/badge/License-MIT-lightgrey" />
</p>

<p align="center">
  <b>Fabrizio Federico</b> · Applied Financial Econometrics 2025–2026 · Università Cattolica del Sacro Cuore
</p>

---

## Overview

This repository contains the full replication code and write-up for my econometrics paper examining whether the **Phillips Curve** — the empirical relationship between inflation and labor-market slack — remains statistically meaningful in the United States and the Euro Area.

Rather than relying on a single estimator, the project deploys the **full modern econometric toolkit** required when classical OLS assumptions fail in macroeconomic time series:

| Technique | Purpose |
|---|---|
| OLS with three nested specifications (M1, M2, M3) | Baseline estimation |
| Eicker–White HC3 & Newey–West HAC | Robust inference under heterosk. & autocorrelation |
| Feasible GLS / Cochrane–Orcutt | Efficiency under AR(1) disturbances |
| Likelihood-Ratio tests | Nested model comparison |
| 2SLS Instrumental Variables | Addressing endogeneity of the unemployment gap |
| Chow tests at four candidate break dates | Structural stability analysis |
| Rolling 15-year windows | Time-varying slope estimation |

---

## Key Findings

> **TL;DR for recruiters:** The Phillips Curve is alive — but only if you use the right inference procedure.

**1. The slope is negative and robust — but only once expectations are controlled for.**  
In the expectations-augmented specification M3, the US unemployment-gap coefficient is **β̂ = −0.23** (p < 0.01 under HAC). The HAC standard error is *smaller* than its classical counterpart — a non-standard result reflecting **negative** residual autocorrelation (ρ̂ ≈ −0.35), which the Durbin–Watson statistic of 2.32 would entirely miss.

**2. "Flattening" is a misdiagnosis.**  
The conventional narrative blames a weakening Phillips slope for the post-1980s decline in inflation variability. A Chow test at four candidate break dates identifies the decisive structural break at **1984Q1** (the Great Moderation onset, F = 13.7, p < 0.001) — not Covid-19. Sub-sample estimates reveal the slope is actually *steeper* post-1984 (β̂ = −0.23 vs. −0.08 pre-1984). What collapsed is **mechanical inflation persistence** (AR coefficient: 0.75 → 0.16), not the underlying relationship.

**3. Instrumental variables yield a near-zero structural slope.**  
2SLS using lagged unemployment as instruments gives **β̂ᵢᵥ = −0.03** (Sargan p = 0.47), consistent with Hazell et al. (2022). Adding oil price growth as an instrument *fails* the Sargan test (p < 0.001), providing a live illustration of exclusion-restriction violation.

**4. Euro Area: flat curve, or insufficient power?**  
The EA slope is numerically larger (−0.60 unconditionally) but never statistically significant, reflecting a sample 1/3 the size and an unemployment-gap standard deviation of 0.49 pp (vs. 1.62 for the US).

---

## Repository Structure

```
phillips-curve-analysis/
│
├── 📓 notebooks/
│   └── phillips_curve_analysis.ipynb   # Full replication notebook (12 sections)
│
├── 📄 paper/
│   └── phillips_curve_analysis.pdf     # Written paper (16 pp.)
│
├── requirements.txt                    # Python dependencies
├── .gitignore
└── README.md
```

---

## Econometric Specifications

Three nested models are estimated for the US (1960–2025) and Euro Area (2000–2025):

$$M_1: \pi_t = \alpha + \beta\, u_{\text{gap},t} + \varepsilon_t$$

$$M_2: \pi_t = \alpha + \beta\, u_{\text{gap},t} + \delta\, \pi_{t-1} + \varepsilon_t$$

$$M_3: \pi_t = \alpha + \beta\, u_{\text{gap},t} + \delta\, \pi_{t-1} + \gamma\, \pi^e_t + \varepsilon_t$$

where $\pi_t = 400 \cdot \Delta\ln(P_t)$ is annualized quarterly inflation, $u_{\text{gap},t} = u_t - u^*_t$ is the unemployment gap, and $\pi^e_t$ is the University of Michigan one-year-ahead survey expectation.

---

## Data Sources

| Series | Source | Frequency | Coverage |
|---|---|---|---|
| CPI-U (CPIAUCSL) | FRED | Monthly → Quarterly | 1949– |
| Unemployment rate (UNRATE) | FRED | Monthly → Quarterly | 1948– |
| CBO NAIRU (NROU) | FRED | Quarterly | 1949– |
| Michigan inflation expectations (MICH) | FRED | Monthly → Quarterly | 1978– |
| Crude oil PPI (WPU0561) | FRED | Monthly → Quarterly | 1947– |
| HICP Euro Area (CP0000EZ19M086NEST) | FRED | Monthly → Quarterly | 1996– |
| EA Unemployment | Eurostat (une_rt_m, EA21) | Monthly → Quarterly | 2000– |
| EA NAIRU | HP filter on EA unemployment (λ=1600) | Quarterly | 2000– |

---

## Reproducing the Results

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/phillips-curve-analysis.git
cd phillips-curve-analysis
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Get a free FRED API key

Register at [fred.stlouisfed.org/docs/api/api_key.html](https://fred.stlouisfed.org/docs/api/api_key.html) (takes 30 seconds).

### 4. Add your API key

Open `notebooks/phillips_curve_analysis.ipynb` and paste your key in **Section 1**:

```python
FRED_API_KEY = 'your_32_character_key_here'
```

### 5. Run the notebook

Open Jupyter and run all cells from top to bottom. Each section is self-contained.

---

## Results Summary

### US Phillips Curve — OLS Estimates

| | M1 | M2 | M3 |
|---|---|---|---|
| **Constant** | 3.453*** | 1.448*** | −1.978*** |
| **β (u_gap)** | −0.226** | −0.098 | −0.235** |
| **δ (π_lag)** | — | 0.585*** | −0.121 |
| **γ (πᵉ)** | — | — | 1.673*** |
| R² | 0.013 | 0.359 | 0.557 |
| n | 310 | 309 | 193 |

### Inference Sensitivity — M3 US

| | Classical SE | HC3 | HAC(4) |
|---|---|---|---|
| **β (u_gap)** | −0.235** | −0.235** | −0.235*** |
| SE | (0.101) | (0.102) | **(0.082)** ← tighter |

*HAC tightens the interval because residual autocorrelation is negative.*

### Chow Tests — Structural Breaks in M2 (US)

| Break date | Event | F-stat | p-value |
|---|---|---|---|
| 1979Q3 | Volcker (Fed Chair) | 3.61 | 0.014 |
| **1984Q1** | **Great Moderation onset** | **13.70** | **< 0.001** |
| 2008Q3 | Lehman bankruptcy | 5.30 | 0.001 |
| 2020Q1 | Covid-19 | 0.39 | 0.761 |

### 2SLS Identification

| Instrument set | β̂ᵢᵥ | SE | Sargan p |
|---|---|---|---|
| Lags u_gap + oil growth | −0.086 | 0.117 | **< 0.001** ❌ |
| Lags u_gap only | −0.033 | 0.119 | 0.469 ✅ |

---

## Technical Skills Demonstrated

- **Time-series econometrics**: HAC covariance estimation, serial correlation diagnostics (Breusch–Godfrey vs. Durbin–Watson), FGLS via Cochrane–Orcutt
- **Causal inference**: IV/2SLS, first-stage F-statistics, Wu–Hausman endogeneity test, Sargan overidentification test
- **Structural change**: Chow tests, rolling-window estimation
- **Python stack**: `statsmodels`, `linearmodels`, `fredapi`, `eurostat`, `pandas`, `numpy`, `matplotlib`, `seaborn`
- **Real data pipelines**: Automated data acquisition from FRED REST API and Eurostat, frequency conversion, HP filtering

---

## Paper Abstract

> *We re-examine the empirical relevance of the Phillips Curve for the United States (1960–2025) and the Euro Area (2000–2025), bringing together the full set of inference techniques required when the classical OLS assumptions fail in macroeconomic time series. Estimating three nested specifications, we find that the slope coefficient on the US unemployment gap is statistically negative and robust to Newey–West HAC correction (β̂ = −0.23, p < 0.01), but only once survey-based inflation expectations are explicitly controlled for. Chow tests identify a decisive structural break in 1984Q1 (Great Moderation) rather than at the Covid-19 episode, and a sample split confirms that the conventional "flattening" narrative reflects a collapse in inflation persistence rather than a weakening of the underlying Phillips relationship. Our findings emphasize that the choice of inference procedure — not the choice of specification — is the decisive factor in answering whether the Phillips Curve "still works."*

**Keywords:** Phillips Curve · inflation dynamics · HAC standard errors · instrumental variables · structural breaks  
**JEL:** C22, E31, E37

---

## References

- Phillips, A.W.H. (1958). *The Relation between Unemployment and the Rate of Change of Money Wage Rates in the United Kingdom, 1861–1957.* Economica.
- Friedman, M. (1968). *The Role of Monetary Policy.* American Economic Review.
- Galí, J. & Gertler, M. (1999). *Inflation Dynamics: A Structural Econometric Analysis.* Journal of Monetary Economics.
- Stock, J.H. & Watson, M.W. (2007). *Why Has U.S. Inflation Become Harder to Forecast?* Journal of Money, Credit and Banking.
- Hazell, J., Herreño, J., Nakamura, E. & Steinsson, J. (2022). *The Slope of the Phillips Curve: Evidence from U.S. States.* Quarterly Journal of Economics.
- Bernanke, B. & Blanchard, O. (2024). *What Caused the U.S. Pandemic-Era Inflation?* American Economic Journal: Macroeconomics.

---

## License

MIT © 2026 Fabrizio Federico
