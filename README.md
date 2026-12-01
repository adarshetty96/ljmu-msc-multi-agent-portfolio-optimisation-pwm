# Multi-Agent Framework for Portfolio Optimisation in Private Wealth Management

MSc Data Science dissertation implementation and backtesting artefacts for **Liverpool John Moores University (LJMU)**.

- **Author:** Adarsh M Shetty B
- **Supervisor:** Dr. Nitin A Shelke
- **Backtest Window:** January 2022 – December 2024 (with 2021 pre-backtest history)
- **Universe & Cohort:** 20 instruments (equities, equity ETF, bond ETFs, gold ETF) and 400 synthetic client profiles (`seed = 42`)
- **Explanation Model:** `gemini-3.5-flash-lite` (`temperature = 0.0`) with deterministic 4-dimension rubric evaluation

## Repository Contents
- `Multi_Agent_Portfolio_Management_Framework_Implementation_and_Backtesting_3.ipynb` — Main research notebook (data prep, XGBoost risk profiler, sequential agents, backtest, evaluation, and plotting).
- `Multi_Agent_Portfolio_Management_Framework_Implementation_and_Backtesting_3.html` — Executed HTML export for browser viewing.
- `data/` — Cached price matrix, FRED macro data, and synthetic client dataset.
- `models/` — Serialised XGBoost risk-profiler bundle (`risk_profiler_xgb.joblib`).
- `logs/` — Exported thesis tables, cross-validation/SHAP logs, full rebalancing/rubric logs, manual audit sample, and cached LLM responses.
- `figures/` — Generated figures for Chapters 1–5.
- `requirements.txt` — Core Python dependencies.

## Quick Start
1. Create and activate a Python 3.12 environment and install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Copy `.env.example` to `.env` and add your `GEMINI_API_KEY` if you intend to generate uncached LLM calls (cached responses in `logs/llm_cache_corrected.json` are already included).
3. Open `Multi_Agent_Portfolio_Management_Framework_Implementation_and_Backtesting_3.ipynb` in Jupyter and run cells sequentially, or view the pre-executed `.html` file directly.
