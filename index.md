# Ziyang Zhang - Data Science Portfolio

## About Me
I am Ziyang Zhang, a data science student at the University of Macau taking CISC7204 Data Science and Data Visualization. I develop skills in Python, data analysis and visualization, and I turn research questions into analyses that other people can rerun and check. My current focus is finance: market data cleaning, econometric modelling and communicating results through readable charts and interactive dashboards.

## Technical Skills
- Python, pandas, NumPy, data cleaning and exploratory data analysis
- statsmodels, arch, CAPM, GARCH, ADF and KPSS tests
- Matplotlib, Plotly and interactive dashboards
- Git, GitHub and reproducible project documentation

## Featured Project: Industry ETF Rotation and Risk Dashboard

### Research Question
How do A-share industry ETFs differ in market exposure (beta), idiosyncratic performance (alpha), volatility and money-flow behaviour relative to the CSI 300, and does sector rotation appear across volatility regimes?

### Approach
I used 20 industry ETFs and five indices from Tushare Pro (2020-01-02 to 2026-11-06). The data were cleaned for split jumps, then studied with descriptive statistics, ADF and KPSS tests, CAPM regressions with Newey-West standard errors, Engle-Granger cointegration and GARCH(1,1). Results are assembled in an interactive dashboard.

### Visualization
![Cumulative performance of industry ETFs versus the CSI 300](images/fig1_cumulative_performance.png)

Cumulative net value is normalised to 1 on each series' first observed price. The CSI 300 is the dashed black benchmark line.

![Risk-return map of 20 industry ETFs](images/fig2_risk_return_map.png)

The risk-return map uses annualised return and volatility over the full 2020-2026 sample. Defensive sectors sit on the left; chips, communication and coal sit in the upper right.

### Findings
- CAPM betas against the CSI 300 range from 0.50 (banks) and 0.54 (utilities) to 1.28 (technology and communication) and 1.31 (chips).
- After HAC correction, 0 of 20 ETFs show a statistically significant alpha (all p > 0.05).
- Split adjustment changes the banking ETF from -4.1% to +6.5% a year, with the lowest volatility of the sample (18.2%).
- Over the full 2020-2026 sample, coal (+14.1% a year), communication (+13.2%) and chips (+12.6%) lead, while real estate (-11.3%) and new energy (-6.9%) lag.

### Limitation
Split detection uses a +/-25% heuristic, some ETFs listed after 2020, transaction costs are not modelled, and the conclusions describe only this sample of A-share industry ETFs.

### Project Repository
[View the code and README](https://github.com/ZhangZiYang2026/data-science-project-practice)

### Live Dashboard
[Open the dashboard source](https://github.com/ZhangZiYang2026/data-science-project-practice/tree/main/dashboard)

### Status
Completed (v1.0)
