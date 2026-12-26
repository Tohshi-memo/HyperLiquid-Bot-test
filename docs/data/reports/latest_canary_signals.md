# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T20:22:31.925579+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0031` n `13`; crypto_alt avg `-0.0923` n `240`; crypto_major avg `-0.1697` n `8`; equity avg `0.1375` n `206`; fx avg `-0.0052` n `6`; index avg `-0.0007` n `27`; metal avg `-0.0001` n `21`; unknown avg `-0.1336` n `1369`
- 1h: commodity avg `0.0324` n `13`; crypto_alt avg `-0.0375` n `240`; crypto_major avg `-0.2083` n `8`; equity avg `0.2305` n `206`; fx avg `-0.0094` n `6`; index avg `0.0041` n `27`; metal avg `-0.0026` n `21`; unknown avg `3.6845` n `1339`
- 4h: commodity avg `0.0527` n `13`; crypto_alt avg `0.0356` n `240`; crypto_major avg `-0.1449` n `8`; equity avg `0.0942` n `203`; fx avg `-0.0101` n `6`; index avg `0.0064` n `27`; metal avg `-0.014` n `21`; unknown avg `1.3923` n `1293`
- 24h: commodity avg `-0.047` n `13`; crypto_alt avg `-0.1601` n `240`; crypto_major avg `-0.2988` n `8`; equity avg `0.0731` n `203`; fx avg `0.048` n `6`; index avg `-0.0004` n `27`; metal avg `-0.0227` n `21`; unknown avg `117.1225` n `991`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1165`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0962`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0914`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0902`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0869`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0836`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0811`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0774`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0749`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0735`, n `668`, weak_sample_signal
