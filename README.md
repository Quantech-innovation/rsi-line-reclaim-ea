# 📉 RSI Line Reclaim Strategy — Pine Script + MT5

<div align="center">

[![Pine Script](https://img.shields.io/badge/Pine%20Script-v6-5C2D91?style=flat-square&logo=tradingview&logoColor=white)](https://www.tradingview.com/pine-script-docs)
[![MQL5](https://img.shields.io/badge/MQL5-MT5-1A1A2E?style=flat-square)](https://www.mql5.com)
[![RSI](https://img.shields.io/badge/Indicator-RSI%20Zones-orange?style=flat-square)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](LICENSE)

**A complete dual-platform RSI zone reclaim breakout strategy — Pine Script v6 indicator + strategy on TradingView, and a fully ported MQL5 Expert Advisor for MetaTrader 5 — with swing-based stop loss, breakeven trigger, and configurable trading hours.**

</div>

---

> 🔒 **Source code is proprietary.** Contact us for licensing or custom development.
> [github.com/Quantech-innovation](https://github.com/Quantech-innovation)

---

## 🧭 Overview

The RSI Line Reclaim Strategy trades breakouts from prolonged RSI oversold/overbought zones. The core premise: when RSI remains in an extreme zone for a minimum number of bars, then **reclaims the zone boundary** with momentum, a directional trade is entered. The strategy is fully ported from TradingView Pine Script v6 to MQL5 with signal parity — identical logic, identical results.

---

## ✨ Features

- 📊 **Zone Duration Filter** — Only triggers after RSI holds in overbought/oversold for a minimum configurable bar count
- 🎯 **Breakout Gap Confirmation** — Requires price to clear the RSI level boundary by a configurable pip gap before entry
- 📐 **Swing-Based Stop Loss** — SL placed at recent swing high/low with a configurable lookback and buffer
- ✅ **Breakeven Trigger** — Automatically moves SL to entry when trade reaches a configurable % of take profit
- ⏰ **Trading Hours Filter** — Restrict trading to specific broker-time session windows
- 🛡️ **Market Close Protection** — Auto-closes positions before session end if enabled
- 🔢 **3 Risk Modes** — % of initial balance, % of current balance, or fixed dollar amount
- 🖥️ **Visual Debug Labels** — On-chart labels for all detected signals and zones (configurable)

---

## 🏗️ Architecture

```mermaid
graph TD
    RSI[RSI Indicator\nPeriod: configurable] --> ZONE[Zone Detection\nOverbought / Oversold]
    ZONE --> DUR[Duration Filter\nMin bars in zone]
    DUR --> BRK[Breakout Detection\nReclaim + pip gap]
    BRK --> SIG[Trade Signal\nLong / Short]
    SIG --> SL[Swing Stop Loss\nLookback window + buffer]
    SIG --> TP[Take Profit\nRisk/Reward ratio]
    SL & TP --> OM[Order Manager]
    OM --> BE[Breakeven Module\n% of TP trigger]
    OM --> THR[Trading Hours Filter\nStart/End hour control]
    OM --> MCP[Market Close Protection\nAuto-close near session end]

    subgraph Platforms["Dual Platform"]
        PL[Pine Script v6\nTradingView Indicator + Strategy]
        MQ[MQL5 EA\nMetaTrader 5]
    end

    SIG --> PL
    SIG --> MQ
```

---

## 🗂️ Files

```
rsi-line-reclaim-strategy/
├── RSI_Line_Reclaim_Indicator.pine              # Pine Script v6 — indicator only
├── RSI_Line_Reclaim_Strategy.pine               # Pine Script v6 — full strategy with backtesting
├── RSI_Reclaim_Indicator_Matching_Strategy_Script.pine   # Combined matching script
├── RSI_Reclaim_EA.mq5                           # MQL5 Expert Advisor — MT5 live trading
├── screenshots/
└── README.md
```

---

## ⚙️ Key Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `RSI Period` | `14` | RSI calculation period |
| `Overbought` | `70` | Upper zone boundary |
| `Oversold` | `30` | Lower zone boundary |
| `Min Duration` | `4` | Minimum bars in zone before signal is valid |
| `Lookback Duration` | `100` | Bar window to search for zone |
| `Breakout Gap` | `5 pips` | Pip gap above/below zone for entry confirmation |
| `Swing Lookback` | `60 bars` | Bars to find swing high/low for SL |
| `Breakeven Trigger` | `75%` | % of TP distance to move SL to breakeven |
| `Risk Mode` | `% Current Balance` | Risk calculation method |
| `Risk Percent` | `1.0%` | Risk per trade |
| `Risk/Reward` | `2.0` | TP as multiple of risk |

---

## 📸 Screenshots

<div align="center">

| TradingView Indicator | MT5 EA Live | Backtest Results |
|:-:|:-:|:-:|
| ![Indicator](screenshots/pine_indicator.png) | ![EA](screenshots/mt5_ea.png) | ![Backtest](screenshots/backtest.png) |

*Screenshots coming soon.*

</div>

---

## 📄 License

MIT © 2024 [Quantech Innovation](https://github.com/Quantech-innovation)

---

<div align="center">
  <sub>Built with precision by <strong>Quantech Innovation</strong> — Trading Technology & AI Automation</sub>
</div>
