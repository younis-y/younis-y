# Younis Younis

**MSc Energy Systems & Data Analytics** — UCL Bartlett School of Environment, Energy and Resources
**BEng Electrical & Electronic Engineering** — University of Nottingham

I build numerical and statistical models of markets and physical systems: Monte Carlo and
quadrature methods, time-series econometrics, and machine learning applied to energy and
financial data. Previously at Ocado Technology building production data pipelines.
National winner of the Capital One Product Challenge (2024).

---

### Computational finance & numerical methods

| Repository | What it does | Methods |
|---|---|---|
| [fourier-option-pricing](https://github.com/younis-y/fourier-option-pricing) | Optimal damping for Fourier pricing of multi-asset European options, reimplementing [arXiv:2203.08196](https://arxiv.org/abs/2203.08196) and testing whether the peak-minimising damping vector is also error-minimising | Fourier inversion, Gauss–Laguerre and Gauss–Legendre quadrature, Lévy models (GBM, Variance Gamma), interior-point optimisation, exact-simulation Monte Carlo |
| [Crack-Spread-Econometrics](https://github.com/younis-y/Crack-Spread-Econometrics) | VECM analysis of the 3-2-1 crack spread: price transmission between crude oil, gasoline and heating oil | Johansen cointegration, VECM, Granger causality, IRF, FEVD, CUSUM |

### Modelling & machine learning

| Repository | What it does | Methods |
|---|---|---|
| [Heat-Pump-Peak-Demand-Modelling](https://github.com/younis-y/Heat-Pump-Peak-Demand-Modelling) | Quantifies how grid planning tools underestimate heat pump peak demand by ignoring occupant behaviour | 2R1C thermal ODE with adaptive sub-stepping, 240-run factorial Monte Carlo, ANOVA, interaction regression, RESET test |
| [UK-Electricity-Price-Forecasting-Project](https://github.com/younis-y/UK-Electricity-Price-Forecasting-Project) | Day-ahead GB electricity price forecasting through a weather → renewables → price pipeline | XGBoost, TCN, PatchTST, LSTM, BiLSTM, battery arbitrage simulation |
| [RealTech-Hackathon](https://github.com/younis-y/RealTech-Hackathon) | Property recommendation engine with persona-based scoring and generated video reports | Multi-source API orchestration, TypeScript, Python |

---

### Technical stack

**Languages** Python, C++, SQL (PostgreSQL, BigQuery), R, TypeScript
**Numerical** NumPy, SciPy, quadrature, Monte Carlo, ODE solvers, constrained optimisation
**ML / statistics** PyTorch, XGBoost, scikit-learn, statsmodels, SHAP, VECM, ANOVA
**Geospatial** GeoPandas, QGIS, Moran's I / LISA, GeoShapley
**Engineering** ETL pipelines, automated validation, Docker, Git, AWS SageMaker

---

**Currently:** MSc dissertation on *Digital Infrastructure & Urban Economic Resilience* —
a UK-wide Digital Infrastructure Index and its relationship with local economic resilience,
via XGBoost-SHAP and Geographical Gaussian Process Regression. Supervised by Dr Mengqiu Cao.

**Interested in** computational finance, stochastic numerics, and high-dimensional
quadrature. Reach me at younis.y@outlook.com.
