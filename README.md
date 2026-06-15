# Systematic Strategy Research & Quant-Style Backtesting

A rule-based, risk-controlled systematic trading framework built from scratch in Python. This project focuses on absolute process robustness, strict risk management, and capital preservation over a 10-year backtest period, explicitly avoiding curve-fitting and over-optimization.

## 📈 Strategy Overview

The core framework is designed for portfolio deployment rather than single-asset optimization, leveraging trend-following and momentum principles on a systematic schedule.

* **Universe:** Indian Equities (Daily Timeframe)
* **Trend Filter:** 200-day Exponential Moving Average (EMA)
* **Entry Logic:** * Bullish Engulfing price action confirmation.
  * Relative Strength Index (RSI) strictly used as a momentum confirmation (RSI > 45), deliberately keeping clear of traditional overbought/oversold extremes.
* **Exit Logic:** * Purely price-based (Strict Stop Loss + Target).
  * No indicator-based exits to prevent cutting winning trends prematurely.

---

## 🛡️ Risk Management

Risk architecture is integrated directly into the execution engine to ensure long-term capital preservation:
* **Fixed Risk:** 1% risk per trade based on position sizing.
* **Risk-to-Reward Ratio (R:R):** 1:2
* **Execution Style:** Fully systematic with zero discretionary overrides.

---

## 📊 Backtest Performance (2015–2025)

The metrics below highlight a highly stable, low-frequency risk profile across a decade of market cycles:

| Metric | Value |
| :--- | :--- |
| **Initial Capital** | ₹100,000 |
| **Final Capital** | ₹108,227 |
| **Total Return** | +8.23% |
| **Max Drawdown** | ~4.4% |
| **Win Rate** | ~56% |
| **Sharpe Ratio** | > 4 (driven by low trade frequency & stable risk structure) |

---

## 🧠 Key Learnings & Architecture Insights

* **Exit Optimization:** Removing indicator-based exits significantly improved the mathematical expectancy of the system, validating a core trend-following tenet.
* **Synergy:** Combining a macro trend filter, micro price action, and disciplined risk sizing structurally outperformed complex, indicator-heavy logic.
* **Convexity:** The resulting equity curve demonstrates reliable capital preservation alongside episodic convexity—characteristic of robust trend-following systems.

---

## 🛠️ Tech Stack & Environment

* **Language:** Python
* **Data Source:** `yFinance` (Yahoo Finance API)
* **Analysis Libraries:** `Pandas`, `NumPy`, `Matplotlib`
* **Architecture:** Modular backtesting logic separating entry, exit, risk calculation, and performance metrics.

## 🚀 Getting Started

### Prerequisites
```bash
pip install pandas numpy matplotlib yfinance
