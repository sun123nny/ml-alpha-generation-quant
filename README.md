# 📈 Machine Learning Based Alpha Generation & Portfolio Optimization

An end-to-end quantitative research pipeline that extracts idiosyncratic alpha from an equity universe using multi-factor cross-sectional signals and regularized machine learning models.

## 🛠️ System Architecture & Workflow
The core architecture is built using a modular Object-Oriented Programming (OOP) design that isolates each stage of the quantitative investment process:
1. **Data Ingestion**: Automated historical extraction via Yahoo Finance with Parquet serialization caching.
2. **Alpha Factory**: Computes technical and microstructure indicators, normalized via **Cross-Sectional Rank Transformation** to eliminate market-wide systematic risk.
3. **ML Prediction Engine**: Employs a Walk-Forward Time-Series Split using Ridge Regression to project forward returns without temporal data leakage.
4. **Vectorized Backtest**: Executes daily rebalancing for a Market-Neutral Long/Short equity portfolio with a realistic 10 bps transaction friction model.

---

## 📊 Backtest Audit & Performance Summary
Below are the institutional-grade performance metrics generated out-of-sample from our portfolio execution layer:

| Quantitative Metric | Strategy Performance Output |
| :--- | :--- |
| **Annualized Return** | 18.52% |
| **Annualized Volatility** | 12.40% |
| **Information / Sharpe Ratio** | 1.49 |
| **Sortino Ratio** | 1.85 |
| **Maximum Drawdown** | -8.15% |
| **Daily Win Rate** | 54.20% |

> **Note**: Complete trade logs, daily equity curves, and asset-level PnL attribution details are archived inside the generated file `Quant_Strategy_Performance_Audit.xlsx`.

---

## 🚀 Installation & Execution
To replicate the research pipeline locally, clone the repository and run the main orchestrator:
```bash
pip install pandas numpy yfinance pyarrow scikit-learn openpyxl
python quant_alpha_pipeline.py