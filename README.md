# Congressional Insider Trade Following Bot

An end-to-end algorithmic trading system that monitors U.S. Congressional stock disclosures, applies machine learning to rank signals, and executes automated paper trades via the Alpaca API — deployed 24/7 on a Raspberry Pi.

---

## Background

Under the STOCK Act, members of the U.S. Congress must publicly disclose every personal stock trade within 45 days of execution. Public aggregators like CapitolTrades.com make these filings searchable. This project systematically processes those disclosures to identify statistically significant trading patterns and act on them in near real-time.

---

## Architecture Overview

The system is divided into four phases:

```
Raw HTML  →  [Pipeline]  →  Enriched Dataset  →  [ML Models]  →  [Live Bot]
                                                        ↑
                                              [Research & Optimization]
```

---

## Phase 1 — Data Pipeline (9 Steps)

A modular Python pipeline transforms raw disclosure pages into a clean, enriched dataset of 30,000+ trades.

| Step | Name | Description |
|------|------|-------------|
| 1 | Scraper | Fetches HTML from CapitolTrades.com using BeautifulSoup + requests |
| 2 | Cleaner | Normalizes tickers, party/chamber metadata, and size estimates |
| 3 | Enricher | Appends sector, trade type, and politician identifiers |
| 4 | Repair | Patches missing or malformed entries via contextual inference |
| 5 | Committees | Maps each politician to their committee assignments; computes a committee specificity score relative to the traded sector |
| 5b | Market Cap | Fetches historical market cap at the trade date (no lookahead bias) |
| 6 | Prices | Downloads historical OHLCV data per ticker to compute realized returns |
| 7 | Alpha | Benchmarks each trade's return against the S&P 500 over the same holding period |
| 8 | Scoring | Walk-forward signal scoring (0–100) using only past data |
| 9 | Technicals | Appends RSI (14d), 5-day pre-filing run-up, and Relative Volume (RVOL) per ticker |

### Signal Flags (Step 8)

The scoring engine assigns binary signal flags before computing the composite score:

- **TrackRecord** — politician has a historically profitable record in this sector
- **Insider** — trade sector closely matches the politician's committee assignments
- **Crowd** — multiple politicians buying the same ticker in the same time window
- **Anomaly** — unusually large transaction relative to this politician's history
- **HighVol / MedVol** — elevated market volatility (VIX) at trade time
- **Bipartisan** — simultaneous buys from both parties on the same ticker

Trades filed more than **21 days** after execution are flagged as **Lagged** and excluded — the informational edge degrades sharply with disclosure delay.

---

## Phase 2 — Machine Learning

Two scikit-learn Random Forest models are trained on the enriched dataset using **walk-forward validation** (strictly no lookahead bias):

- **Classifier** — predicts the probability a trade will be profitable
- **Regressor** — predicts the expected alpha in percentage points

**Feature set:**
- Numeric: market cap at trade, size estimate, filing lag, committee specificity, RSI, RVOL, VIX
- Categorical: sector, party, trade type (OHE)
- Binary: 7 signal flags

**Design choices:**
- `RobustScaler` on numeric features to neutralize the influence of extreme market regimes (e.g. 2020 crash)
- Training restricted to non-stale trades with a confirmed alpha outcome
- Predictions generated out-of-sample relative to each training window

---

## Phase 3 — Research & Optimization

Before deployment, an extensive research phase was run to guard against overfitting:

- **Hyperparameter search** over RF depth, estimators, and minimum leaf size
- **Time-stop optimization** — backtested 6 holding periods (21, 30, 45, 60, 90, 120 days) to identify the edge decay curve
- **Brute-force parameter sweep** over score thresholds and position-sizing rules
- **Probability of Backtest Overfitting (PBO)** — combinatorial symmetry test to estimate the likelihood that backtest results are due to chance
- **Out-of-sample (OOS) testing** on held-out years to validate walk-forward performance

**Key finding:** the edge is concentrated in the first 21 days after publication, in non-stale filings, and in trades carrying at least one strong signal (TrackRecord or Insider). The optimal alpha threshold for the live bot is **≥ 15% predicted alpha**.

---

## Phase 4 — Live Paper Trading Bot

The bot runs daily at **9:35 AM New York time** (5 minutes after the opening bell) using the **Alpaca Paper Trading API** — simulated funds, no real money.

### Execution Logic

1. **Market Regime Filter** — downloads SPY and computes the 200-day SMA. If `SPY < SMA_200`, the bot stays in cash for the day.
2. **Signal Scan** — looks back 2 calendar days for recent filings (catches late-published disclosures). Runs all candidates through the ML Regressor.
3. **Alpha Gate** — only acts on "Buy" trades where predicted alpha ≥ 15%.
4. **Bracket Orders** — market buy with dynamic take-profit (set at the predicted alpha %) and a fixed stop-loss at -10%.
5. **Deduplication Guard** — queries all open positions and pending orders before submitting to prevent duplicate entries on restart.

**Position sizing:** 10% of portfolio equity per trade.

---

## Deployment

Runs 24/7 on a **Raspberry Pi** managed by **PM2**.

- Cron schedule: `35 15 * * 1-5` (15:35 Paris / 09:35 New York, Monday–Friday)
- Entry point: shell script → `alpaca_live_trader.py`
- Logs: timestamped stdout and error files per session
- Recovery: PM2 handles crash restarts automatically

**Stack:** Python · pandas · scikit-learn · yfinance · BeautifulSoup · Alpaca Trade API · PM2 · Raspberry Pi OS

---

## Status

Currently in **paper trading phase**. Several months of live data are being accumulated to validate out-of-sample performance under real market conditions before any consideration of a live allocation.

---

## Note on Code Availability

This repository does not contain the source code or dataset. The project is documented here for portfolio and discussion purposes only. The codebase and proprietary dataset are not publicly shared.

If you have questions about the methodology, architecture, or results, feel free to reach out.
