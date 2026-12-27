# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T05:37:33.460226+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0058` n `13`; crypto_alt avg `0.0387` n `240`; crypto_major avg `0.0091` n `8`; equity avg `-0.0036` n `206`; fx avg `0.0077` n `6`; index avg `-0.0007` n `27`; metal avg `0.0025` n `21`; unknown avg `2.1306` n `1371`
- 1h: commodity avg `0.0031` n `13`; crypto_alt avg `0.0918` n `240`; crypto_major avg `0.0921` n `8`; equity avg `-0.0187` n `206`; fx avg `0.0191` n `6`; index avg `-0.003` n `27`; metal avg `0.0088` n `21`; unknown avg `1.4907` n `1347`
- 4h: commodity avg `-0.0177` n `13`; crypto_alt avg `0.1248` n `240`; crypto_major avg `0.0131` n `8`; equity avg `0.085` n `206`; fx avg `-0.0068` n `6`; index avg `-0.0042` n `27`; metal avg `0.0253` n `21`; unknown avg `135.6736` n `1215`
- 24h: commodity avg `-0.0923` n `13`; crypto_alt avg `-0.7101` n `240`; crypto_major avg `0.2694` n `8`; equity avg `0.5319` n `203`; fx avg `-0.0327` n `6`; index avg `0.0003` n `27`; metal avg `0.051` n `21`; unknown avg `159.6022` n `1019`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1164`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.096`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0954`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0943`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0893`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.089`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0864`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.083`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0799`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0799`, n `668`, weak_sample_signal
