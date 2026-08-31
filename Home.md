# 🏛️ Institutional Gold Trading System Manual

Welcome to the central technical documentation and operational playbook for the **XAU/USD Institutional Macro & Order Flow Engine**.

---

## 🧭 System Philosophy
This system combines three layers of edge before committing risk to gold:
1. **Macro Fundamentals (FRED):** 10Y Real Yield trends and Federal Reserve Net Liquidity.
2. **Microstructure Flow:** Smart money positioning (CFTC COT) and real-time Level 2 Order Book (DOM) imbalance.
3. **Execution Guardrails:** 1H 50 EMA trend filter with dynamic 25/75 volatility spread buffering.

---

## 📊 The Macro Scoring Model Breakdown

The engine dynamically scores market conditions from **-9 to +9**:

| Layer | Factor | Weight | Trigger Condition |
| :--- | :--- | :--- | :--- |
| **Real Yields** | 10Y TIPS (`DFII10`) | $\pm 3$ | 5-Day Delta $< -0.05\%$ (Bullish) / $> +0.05\%$ (Bearish) |
| **Fed Liquidity** | Net Liquidity (`WALCL-TGA-RRP`)| $\pm 2$ | Weekly expansion (Bullish) / Contraction (Bearish) |
| **Dollar Index**| DXY 5-Day Delta | $\pm 2$ | Delta $< -0.50$ (Bullish) / $> +0.50$ (Bearish) |
| **Positioning** | CFTC Managed Money Flow | $\pm 1$ | Net Long expansion (Bullish) / Net Short (Bearish) |
| **Order Book**  | Public DOM Bid/Ask Depth | $\pm 1$ | Ratio $\ge 1.25$ (Bullish) / $\le 0.75$ (Bearish) |

---

## 🎯 Trade Execution Rules

* **BUY CRITERIA:** Score $\ge +4$ **AND** 1-Hour Spot Price $> 50\text{ EMA}$.
* **SELL CRITERIA:** Score $\le -4$ **AND** 1-Hour Spot Price $< 50\text{ EMA}$.
* **RISK SIZING:** Fixed 1% account risk dynamically converted into lots using exact point distance.
* **SPREAD BUFFER (25/75):** A 25% cushion of the base risk is added to Stop Loss and Take Profit levels to neutralize broker spread sweeps.

---

## 🔗 Quick Resource Links
* 🌐 **Live Web Dashboard:** [Gold Macro Streamlit App](https://gold-macro-dashboard-5vuz6kxl25bappkbsjnisr7.streamlit.app/)
* 📈 **Interactive Chart:** [TradingView XAU/USD](https://in.tradingview.com/chart/?symbol=OANDA:XAUUSD)
