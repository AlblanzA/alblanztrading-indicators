# AlblanzTrading indicators for MetaTrader 5 and TradingView

Trading indicators by AlblanzTrading: volume profile, footprint and delta, anchored VWAP, market structure, supply and demand, harmonic patterns, sessions and risk tools.

- Website with guides, comparisons and FAQ: https://alblanztrading.com/
- Indicators by use case: https://alblanztrading.com/use-cases/
- MQL5 Market seller page: https://www.mql5.com/en/users/alb900/seller
- TradingView profile: https://www.tradingview.com/u/alblanz/
- YouTube demos: https://www.youtube.com/channel/UCW9KrH23PpcOJinwEGdbIWg

## Free open-source TradingView scripts (Pine Script v6)

The source of these scripts is in the [`tradingview`](tradingview/) folder. They are the same code published as open source on TradingView. To use one: open the Pine Editor on TradingView, paste the file, save, and add it to the chart, or add the published version from the TradingView link.

| Script | What it shows | Source | Published |
|---|---|---|---|
| ADR Range Levels [alblanz] | Average daily range projections with today's high and low targets | [adr_range_levels.pine](tradingview/adr_range_levels.pine) | [TradingView](https://www.tradingview.com/script/m3m53LND-ADR-Range-Levels-alblanz/) |
| Sessions Killzones and Key Levels [alblanz] | Asia, London and New York sessions, killzones, previous day and week levels | [sessions_killzones.pine](tradingview/sessions_killzones.pine) | [TradingView](https://www.tradingview.com/script/foChTGdH-Sessions-Killzones-and-Key-Levels-alblanz/) |
| Fair Value Gaps MTF [alblanz] | Fair value gaps on the chart timeframe and one higher timeframe | [fvg_mtf.pine](tradingview/fvg_mtf.pine) | [TradingView](https://www.tradingview.com/script/6LTzdfnv-Fair-Value-Gaps-MTF-alblanz/) |
| Market Structure BOS and CHoCH [alblanz] | Swing highs and lows, break of structure and change of character | [market_structure.pine](tradingview/market_structure.pine) | [TradingView](https://www.tradingview.com/script/jVlgBCwN-Market-Structure-BOS-and-CHoCH-alblanz/) |
| Position Size Risk Calculator [alblanz] | Lot size from account risk, entry and stop, with currency conversion | [position_size.pine](tradingview/position_size.pine) | [TradingView](https://www.tradingview.com/script/8QCTC4t5-Position-Size-Risk-Calculator-alblanz/) |
| Harmonic Patterns PRZ [alblanz] | XABCD harmonic patterns (Gartley, Bat, Butterfly, Crab) and the Potential Reversal Zone of the forming pattern | [harmonic_prz.pine](tradingview/harmonic_prz.pine) | [TradingView](https://www.tradingview.com/script/Cd62SrsP-Harmonic-Patterns-PRZ-alblanz/) |
| Correlation Matrix Dashboard [alblanz] | Correlation of returns between up to eight symbols in one table | [correlation.pine](tradingview/correlation.pine) | [TradingView](https://www.tradingview.com/script/HYEqDRAB-Correlation-Matrix-Dashboard-alblanz/) |
| Seasonality Monthly and Weekday [alblanz] | Average return and share of up periods by month and weekday | [seasonality.pine](tradingview/seasonality.pine) | [TradingView](https://www.tradingview.com/script/089DGube-Seasonality-Monthly-and-Weekday-alblanz/) |
| Supply and Demand Zones MTF [alblanz] | Supply and demand zones on the chart timeframe and one higher timeframe | [supply_demand.pine](tradingview/supply_demand.pine) | [TradingView](https://www.tradingview.com/script/3ySHaDMN-Supply-and-Demand-Zones-MTF-alblanz/) |
| Currency Strength Meter 28 Pairs [alblanz] | Strength of the eight major currencies from all 28 pairs, with a ranking table | [currency_strength.pine](tradingview/currency_strength.pine) | [TradingView](https://www.tradingview.com/script/e4LBr1AX-Currency-Strength-Meter-28-Pairs-alblanz/) |
| Candle Range Theory HTF [alblanz] | Higher timeframe candles that trade beyond the previous candle and close back inside its range, followed until the opposite side is reached or the setup is invalidated. | [candle_range_theory.pine](tradingview/candle_range_theory.pine) | [TradingView](https://www.tradingview.com/script/edG0VwkL-Candle-Range-Theory-HTF-alblanz/) |
| SMT Divergence Two Markets [alblanz] | Swings of the chart symbol compared with a related market: marks where only one of the two makes a new extreme, with the rolling correlation in a table. | [smt_divergence.pine](tradingview/smt_divergence.pine) | [TradingView](https://www.tradingview.com/script/E8PzvOpo-SMT-Divergence-Two-Markets-alblanz/) |
| Liquidity Sweeps and Equal Highs Lows [alblanz] | Untouched swing highs and lows, equal highs and lows merged into one line, and the bars that sweep a level and close back inside. | [liquidity_sweeps.pine](tradingview/liquidity_sweeps.pine) | [TradingView](https://www.tradingview.com/script/v883Jr6w-Liquidity-Sweeps-and-Equal-Highs-Lows-alblanz/) |
| Order Blocks with Retest Statistics [alblanz] | Order blocks after a break of structure, with every retest counted and the share of first retests that held on the chart history. | [order_blocks_retest.pine](tradingview/order_blocks_retest.pine) | [TradingView](https://www.tradingview.com/script/DZ75nnHR-Order-Blocks-with-Retest-Statistics-alblanz/) |
| Squeeze Momentum with Alerts [alblanz] | Bollinger Bands inside the Keltner Channel on three levels of compression, momentum histogram, and alerts when the squeeze starts and ends. | [squeeze_momentum.pine](tradingview/squeeze_momentum.pine) | [TradingView](https://www.tradingview.com/script/kQkfr2ty-Squeeze-Momentum-with-Alerts-alblanz/) |

All scripts use confirmed bars only (no repainting of finished signals) and have an adjustable text size.

## MetaTrader 5 indicators (MQL5 Market)

The MT5 indicators are compiled products sold or offered free on the MQL5 Market; their source code is not in this repository. Each one has a free demo you can run in the MT5 Strategy Tester before buying.

| Indicator | Description | Price | Download |
|---|---|---|---|
| [Volume Profile Sessions Auction Map](https://alblanztrading.com/indicators/volume-profile-sessions/) | Volume profile indicator for MT5 | 49 USD | [MQL5 Market](https://www.mql5.com/en/market/product/217880) |
| [Footprint Delta Volume Map](https://alblanztrading.com/indicators/footprint-delta-volume/) | Footprint and delta indicator for MT5 | 99 USD | [MQL5 Market](https://www.mql5.com/en/market/product/218250) |
| [Anchored VWAP Bands Pro](https://alblanztrading.com/indicators/anchored-vwap-bands/) | Anchored VWAP indicator for MT5 | 39 USD | [MQL5 Market](https://www.mql5.com/en/market/product/218005) |
| [Market Structure and Order Blocks Map](https://alblanztrading.com/indicators/market-structure-order-blocks/) | Market structure, BOS/CHoCH and order block indicator for MT5 | 39 USD | [MQL5 Market](https://www.mql5.com/en/market/product/217994) |
| [Supply and Demand Zones MTF](https://alblanztrading.com/indicators/supply-demand-zones-mtf/) | Multi-timeframe supply and demand zone indicator for MT5 | 39 USD | [MQL5 Market](https://www.mql5.com/en/market/product/220895) |
| [Market Structure Scanner Dashboard](https://alblanztrading.com/indicators/market-structure-scanner-dashboard/) | Multi-symbol market structure scanner for MT5 | 59 USD | [MQL5 Market](https://www.mql5.com/en/market/product/220903) |
| [Harmonic Patterns PRZ Scanner](https://alblanztrading.com/indicators/harmonic-patterns-prz-scanner/) | Harmonic pattern scanner for MT5 | 49 USD | [MQL5 Market](https://www.mql5.com/en/market/product/218246) |
| [Currency Strength Meter 28 Pairs](https://alblanztrading.com/indicators/currency-strength-meter-28-pairs/) | Currency strength meter for MT5 | 49 USD | [MQL5 Market](https://www.mql5.com/en/market/product/220892) |
| [Sessions Killzones and Key Levels](https://alblanztrading.com/indicators/sessions-killzones-key-levels/) | Free trading sessions and ICT killzones indicator for MT5 | Free | [MQL5 Market](https://www.mql5.com/en/market/product/220884) |
| [Position Size Risk Calculator Lines](https://alblanztrading.com/indicators/position-size-risk-calculator/) | Position size and risk calculator for MT5 | 39 USD | [MQL5 Market](https://www.mql5.com/en/market/product/220904) |
| [Market Profile TPO Sessions](https://alblanztrading.com/indicators/market-profile-tpo-sessions/) | Market Profile TPO indicator for MT5 | 49 USD | [MQL5 Market](https://www.mql5.com/en/market/product/221098) |
| [Cumulative Delta Divergence](https://alblanztrading.com/indicators/cumulative-delta-divergence/) | Cumulative volume delta and divergence indicator for MT5 | 39 USD | [MQL5 Market](https://www.mql5.com/en/market/product/221100) |
| [Fair Value Gaps Multi Timeframe Map](https://alblanztrading.com/indicators/fair-value-gaps-multi-timeframe/) | Multi-timeframe fair value gap indicator for MT5 | 39 USD | [MQL5 Market](https://www.mql5.com/en/market/product/221101) |
| [Pivot Points Multi Method MTF Levels](https://alblanztrading.com/indicators/pivot-points-multi-method-mtf/) | Classic, Fibonacci, Camarilla, Woodie and DeMark pivot points for MT5 | 30 USD | [MQL5 Market](https://www.mql5.com/en/market/product/221105) |
| [ADR Range Projections Daily and Weekly](https://alblanztrading.com/indicators/adr-range-projections/) | Free average daily range indicator for MT5 | Free | [MQL5 Market](https://www.mql5.com/en/market/product/221103) |
| [Initial Balance and Opening Range Sessions](https://alblanztrading.com/indicators/initial-balance-opening-range/) | Initial balance and opening range indicator for MT5 | 30 USD | [MQL5 Market](https://www.mql5.com/en/market/product/221106) |
| [News Calendar Lines and Countdown Panel](https://alblanztrading.com/indicators/news-calendar-lines-countdown/) | Economic calendar news lines and countdown for MT5 | 30 USD | [MQL5 Market](https://www.mql5.com/en/market/product/221110) |
| [Correlation Matrix Dashboard Multi Symbol](https://alblanztrading.com/indicators/correlation-matrix-dashboard/) | Multi-symbol correlation matrix for MT5 | 39 USD | [MQL5 Market](https://www.mql5.com/en/market/product/221104) |
| [Seasonality Stats Monthly Weekday Hourly](https://alblanztrading.com/indicators/seasonality-stats-monthly-weekday-hourly/) | Seasonality statistics by month, weekday and hour for MT5 | 39 USD | [MQL5 Market](https://www.mql5.com/en/market/product/221109) |
| [Trade Statistics Journal Panel](https://alblanztrading.com/indicators/trade-statistics-journal-panel/) | Trading journal and statistics panel for MT5 | 49 USD | [MQL5 Market](https://www.mql5.com/en/market/product/221107) |

## Follow

[Website](https://alblanztrading.com/) | [YouTube](https://www.youtube.com/@AlblanzTradingMT5) | [X](https://x.com/alblanztrading) | [Instagram](https://www.instagram.com/alblanztrading/) | [TikTok](https://www.tiktok.com/@alblanztrading) | [TradingView](https://www.tradingview.com/u/alblanz/)

## Notes

Indicators are analysis tools. They do not promise profits, and past behaviour on a chart does not guarantee future results. Trading involves risk of loss.
