[riskfirst_readme.md](https://github.com/user-attachments/files/35972027/riskfirst_readme.md)
# RiskFirst v2 — Visual Crypto Position Size Calculator & Trade Journal

**RiskFirst v2** is a single-file, zero-dependency crypto trading planner and trade journal built around **capital preservation first**. Instead of guessing position sizes or manually calculating split orders, you define your account equity, maximum dollar/percentage risk, and leverage—then drag your **Entries (`E1–E4`)**, **Stop Loss (`SL`)**, and **Take Profits (`TP1–TP4`)** directly over a real-time TradingView chart.

---

## Key Features

### 1. Risk-First Position Sizing (Spot & Perpetuals)
- **Spot & Perpetual Modes**: Supports **Spot** (locked to `1x` Long-only with automatic guardrails) and **Perpetuals** (`Long` or `Short` with `1x–100x` leverage).
- **Fixed-Risk Sizing**: Calculates exact coin quantity and USD notional position size strictly from your **Total Capital**, **Risk per Trade (`%` or `$`)**, and **Stop Loss distance**—accounting for round-trip maker/taker fees.
- **1-Click Copy**: Copy exact position quantity (`Copy Qty`) or notional USD (`Copy USD`) straight to your clipboard for fast exchange order entry.

### 2. Real-Time TradingView Chart + Interactive Drag Overlay
- **Live Market Data (No Login Required)**: Embeds TradingView's Advanced Real-Time Chart with quick ticker presets (`BTC`, `ETH`, `SOL`, `SUI`, `HYPE`), custom pair search, and live price syncing.
- **Three Workspace Modes**:
  - **`TV + Overlay`**: Full-size TradingView chart with a transparent interactive HUD overlay. Drag your Entry, Stop Loss, and Take Profit lines right over live candles with shaded Risk/Reward zones, anti-collision badge staggering, and a **Match TV Y-Axis** calibration tool.
  - **`Split`**: Side-by-side live TradingView chart paired with a dedicated HTML5 Canvas Drag Ladder.
  - **`Ladder Only`**: Standalone interactive HTML5 Canvas price ladder with Y-axis scroll zoom and pan.

### 3. Laddered Split Entries & Take Profits
- **Multi-Tier Order Splitting**: Configure up to **4 Entry levels (`E1–E4`)** and **4 Take Profit targets (`TP1–TP4`)** with 1-click split presets (`Single`, `50/50`, `3-Tier`) and automatic `Fix 100%` allocation normalization.
- **Harmonic Average Entry & Net R-Multiples**: Automatically computes your USD-weighted harmonic average entry price, per-order coin/USD allocations, and net-of-fee profit and R-multiples at each target.

### 4. Automated Risk Management Guardrails
Real-time warnings evaluate every setup before you enter a trade:
- **Liquidation Guardrail**: Alerts you if high leverage places your estimated isolated liquidation price ahead of your Stop Loss.
- **Margin & Capital Guardrail**: Flags when required margin exceeds available account equity and provides a 1-click **Cap Risk** button to scale risk down to fit your capital.
- **Over-Risk & Low R:R Alerts**: Highlights setups risking more than `3%` of account equity or offering less than `1.5R` blended reward-to-risk.

### 5. Persistent Trade Journal & Record Review
- **1-Click Setup Logging**: Save planned or active setups along with your trade thesis notes directly to browser `localStorage`.
- **Performance Analytics**: Tracks Total Logged Setups, Active Trades, Win Rate (Closed), Net Realized PnL, and Average Planned R:R.
- **Review, Reload & Export**: Filter records by status (`Planned`, `Active`, `Won`, `Lost`, `Breakeven`), market (`Spot` vs. `Perpetual`), or keyword; update realized PnL; reload any historical trade back into the visual calculator (`Load to Chart`); or export your journal to **JSON** or **CSV**.

---

## Quick Start

RiskFirst v2 is a self-contained single-page web application with no build step or backend required:

1. Download or clone `index.html` to your computer.
2. Open `index.html` directly in any modern web browser (Chrome, Brave, Edge, Firefox, Safari).
3. *(Optional)* Serve it locally using any static server:
   ```bash
   npx serve .
   ```

---

## How to Use

1. **Set Account & Risk Parameters**: Enter your **Capital**, choose **Risk (`%` or `$`)**, select **SPOT** or **PERP** (`LONG` / `SHORT`), and set your **Leverage** and **Fee/Side**.
2. **Choose Pair & Sync Price**: Click a quick ticker pill (`BTC`, `ETH`, `SOL`, `SUI`, `HYPE`) or type any pair into the search box, then click **Sync** to pull the live price.
3. **Drag Levels on the Chart**: Drag the horizontal **`E1–E4`**, **`SL`**, and **`TP1–TP4`** handles directly on the chart (or fine-tune exact prices and percentage weights in the panel below).
4. **Verify Guardrails & Execute**: Confirm that the Risk Guardrails banner is green, check your required margin and estimated liquidation price, and use **Copy Qty** / **Copy USD** to place your orders.
5. **Journal & Review**: Add your setup notes and click **Log Setup to Trade Journal** to track execution and review performance over time.

---

## Tech Stack

- **HTML5 & Vanilla JavaScript (ES6+)** — Core position sizing math, harmonic entry weighting, guardrail checks, and state management.
- **Tailwind CSS (CDN)** — Responsive dark-mode trading terminal UI.
- **TradingView Widget (`tv.js`)** — Real-time interactive charting.
- **HTML5 Canvas** — High-DPI draggable price ladder and shaded risk/reward visualization.
- **Browser `localStorage`** — Local client-side persistence for trade journal records with JSON/CSV export.

---

## Disclaimer

This application is a position sizing and risk management utility for educational and planning purposes only. Always verify contract specifications, maintenance margin tiers, and exchange fee schedules on your trading venue before executing live orders.
