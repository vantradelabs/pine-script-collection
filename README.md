# Pine Script v6 — Flagship Collection

Thirteen reference-quality TradingView indicators and strategies, written in **Pine Script v6**.

Each was built to be *demonstrably* better than the typical marketplace clone on the four
axes traders actually care about: honesty (no repaint), adaptivity, statistical rigour, and
readable visualisation. Each script deliberately uses a **different analytical core and a
different visualisation language** — this is a collection of thirteen ideas, not one idea
with thirteen skins.

Full source is included for every script. Nothing here is a compiled or protected build.

| # | Script | Category | Core Idea | Visualisation |
|---|--------|----------|-----------|---------------|
| 01 | [Adaptive RSI Divergence Engine](01_adaptive_rsi_divergence.pine) | Indicator | RSI with **volatility-ranked** OB/OS thresholds + confirmed-pivot divergences | Gradient OB/OS heat-band + auto divergence lines |
| 02 | [Multi-Anchor VWAP + Value Area](02_anchored_vwap_value_area.pine) | Indicator | VWAP that re-anchors on the **highest-volume bar**, true volume-weighted variance bands | Nested 1σ/2σ/3σ value-area cloud |
| 03 | [Smart Money Structure Toolkit](03_smc_structure_toolkit.pine) | Indicator | BOS / CHoCH state machine + auto-mitigated FVG & Order Blocks | Structure lines + fading demand/supply zone boxes |
| 04 | [Market Regime Dashboard](04_market_regime_dashboard.pine) | Screener | Trend / Momentum (RSI z-score) / Volatility / Location across 3 TFs → one verdict | Heat-graded MTF table panel |
| 05 | [Liquidity Sweep Reversal Strategy](05_liquidity_sweep_strategy.pine) | Strategy | Fades stop-hunts; **risk-%-based** position sizing, R-multiple targets | SL/TP zone boxes + live win-rate / PF / expectancy panel |
| 06 | [Anchored Volume Profile](06_anchored_volume_profile.pine) | Indicator | Volume **range-distributed** across bars; POC + 70% value area grown bin-by-bin | Horizontal volume histogram + POC/VAH/VAL rails |
| 07 | [Relative Strength Heatmap](07_relative_strength_heatmap.pine) | Screener | Weighted 3-horizon composite RS for 8 symbols, optional benchmark-relative | Sorted green→red heat leaderboard table |
| 08 | [Session Liquidity Map](08_session_liquidity_map.pine) | Indicator | Asia/London/NY ranges + resting liquidity, deleted on sweep | Session boxes + dashed liquidity rails + sweep marker |
| 09 | [Statistical Regression Channel](09_regression_channel_zscore.pine) | Indicator | True least-squares channel, residual-σ rails, live z-score + R², regime-gated signals | Straight LR channel + z/R² readout |
| 10 | [MTF Supertrend Confluence](10_mtf_supertrend_confluence.pine) | Indicator | Supertrend across 4 TFs fused into a 0–4 confluence score | Gradient candle colouring + per-TF table |
| 11 | [WaveTrend Oscillator Pro](11_wavetrend_pro.pine) | Indicator | WaveTrend with **zone-filtered** cross signals + confirmed-pivot divergences | Momentum-intensity area fill + graded cross dots |
| 12 | [Squeeze Momentum Pro](12_squeeze_momentum_pro.pine) | Indicator | TTM-Squeeze with 3 tiers + linreg momentum + "fired" release marker | 4-colour histogram + tiered squeeze dot |
| 13 | [Ichimoku Confluence Suite](13_ichimoku_confluence.pine) | Indicator | Full Ichimoku **graded** into a 0–3 conviction score | Thickness-coloured cloud + conviction tag |

## Design principles

1. **No repaint, ever.** Every signal is gated on `barstate.isconfirmed`; all higher-timeframe
   reads use `barmerge.lookahead_off`. What you backtest is what you trade.
2. **Adaptive, not static.** Thresholds and bands scale to the current volatility regime
   (ATR percentile-rank) instead of hard-coded 70/30 levels.
3. **Real statistics.** RSI z-scores, volume-weighted variance, percentile ranks — not
   eyeballed constants.
4. **Honest risk.** The strategy sizes from risk-per-trade and reports expectancy in R,
   not in currency, so results are comparable across markets and account sizes.
5. **One-second readability.** Each script uses a distinct visual language: heat bands,
   value-area clouds, zone boxes, graded tables.
6. **Automation-ready.** Every script emits webhook-friendly JSON via `alert()` for
   Telegram, Discord or broker bridges.

## Verifying the no-repaint claim

Don't take it on faith — the checks are cheap:

- Search any file for `barstate.isconfirmed`. Signals are gated on it.
- Search for `request.security`. Every call passes `barmerge.lookahead_off`.
- Replay a chart bar-by-bar (TradingView Bar Replay). Historical markers should not move.

## How to use

1. Open TradingView → **Pine Editor**.
2. Paste the contents of any `.pine` file → **Add to chart**.
3. Tune inputs in the settings gear. Hover any input for a tooltip explaining it.
4. For alerts, create an alert on the condition and paste your webhook URL — the message
   body is already valid JSON.

## Notes

These are reference builds, published as a demonstration of engineering standards:
adaptive logic, confirmed signals, risk-based sizing and readable output. They are a
starting point for adaptation to a specific market, session or rule set — not
financial advice, and not a promise of profitability.

Past performance never predicts future returns.

---
Pine Script v6 · 2026
