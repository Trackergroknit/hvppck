> 📡 **free trading signals — daily picks** · [open →](https://194-242-56-10.sslip.io/m/gh)

# ⚡ Options Strategy Radar

**A free, local options advisor that reads the live NSE market and tells you which strategy fits right now.**

![Dashboard](docs/screenshot.png)

## What is this?

Most traders know the strategies — Bull Call Spread, Iron Condor, Long Straddle — but freeze when it comes to *which one to use today*. This tool watches the live option chain, works out the market view for you, and suggests the right strategy with **exact strikes, premiums, breakevens and risk/reward**.

## Why you need it

- **No guessing** — the market view (Bullish / Bearish / Neutral / Volatile) is calculated from live data, not feelings
- **Actionable setups** — every suggestion uses real strikes from the current chain, not textbook definitions
- **Risk first** — max profit, max loss, breakeven, POP and Greeks are shown before you enter
- **100% local & free** — runs on your machine with your data, no subscriptions

## How it decides

| Signal | Source |
|---|---|
| Trend | 20/50 EMA, RSI-14 (daily) |
| Positioning | PCR, call/put OI walls, OI buildup labels |
| Volatility | ATM IV vs monthly IV (term structure), expected move |
| Event risk | days-to-expiry, IV spike detection |

## Features

- 🎯 12 strategies ranked: RECOMMENDED / VIABLE / CAUTION / AVOID with reasons
- 📈 Live payoff diagrams (P&L at expiry, breakevens, spot marker)
- 🔢 Greeks per strategy: Delta, Gamma, Theta (₹/day), Vega
- 📊 Option-chain OI chart with Long/Short Buildup & Covering tags
- 📊 F&O Screener — scan 20 symbols, rank best setups by confidence
- 📅 Any expiry selector (weekly → yearly)
- 🔔 Desktop alerts when the market view flips or event risk appears
- 📒 Paper-position tracker with live P&L
- 📄 One-click PDF export of the strategy plan

## Quick start

```bash
pip install flask requests
python app.py
# open http://127.0.0.1:8642
```

Works with NIFTY, BANKNIFTY, FINNIFTY, SENSEX and any F&O stock — pick from the dropdown or type any symbol.

[![Star History Chart](https://api.star-history.com/svg?repos=85599/options-strategy-radar&type=Date)](https://star-history.com/#85599/options-strategy-radar&Date)

> ⚠️ Educational tool only — not investment advice. Options involve substantial risk.

---

### 📡 Daily signals

- free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
- [Get the picks →](https://194-242-56-10.sslip.io/m/gh)
