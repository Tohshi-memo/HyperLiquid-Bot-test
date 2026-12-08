# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T12:52:42.790170+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0052` n `13`; crypto_alt avg `-0.1239` n `240`; crypto_major avg `-0.2141` n `8`; equity avg `0.0613` n `169`; fx avg `0.0063` n `6`; index avg `0.0029` n `27`; metal avg `0.0027` n `21`; unknown avg `0.4554` n `1270`
- 1h: commodity avg `-0.0502` n `13`; crypto_alt avg `-0.0859` n `240`; crypto_major avg `-0.1906` n `8`; equity avg `-0.0614` n `169`; fx avg `-0.0058` n `6`; index avg `0.0088` n `27`; metal avg `-0.1571` n `21`; unknown avg `1.8253` n `1240`
- 4h: commodity avg `-0.0426` n `13`; crypto_alt avg `-0.0496` n `240`; crypto_major avg `-0.0035` n `8`; equity avg `-0.1873` n `169`; fx avg `-0.0274` n `6`; index avg `0.0124` n `27`; metal avg `-0.1965` n `21`; unknown avg `0.5567` n `1244`
- 24h: commodity avg `-0.4183` n `13`; crypto_alt avg `2.2203` n `240`; crypto_major avg `-0.0922` n `8`; equity avg `4.443` n `169`; fx avg `0.0759` n `6`; index avg `0.138` n `27`; metal avg `-0.0816` n `21`; unknown avg `11.559` n `1134`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1156`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1118`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.102`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1014`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1008`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0987`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0924`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0908`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0904`, n `668`, weak_sample_signal
- news_risk_score -> unknown_forward_1h_return_pct: corr `0.0707`, n `668`, weak_sample_signal
