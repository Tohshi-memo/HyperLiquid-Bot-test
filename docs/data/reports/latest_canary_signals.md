# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T10:22:34.898150+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0291` n `13`; crypto_alt avg `0.4689` n `239`; crypto_major avg `0.3222` n `8`; equity avg `0.3069` n `168`; fx avg `-0.0127` n `6`; index avg `0.0337` n `27`; metal avg `0.0653` n `21`; unknown avg `-0.1316` n `1263`
- 1h: commodity avg `0.0407` n `13`; crypto_alt avg `0.3702` n `239`; crypto_major avg `0.366` n `8`; equity avg `-0.0787` n `168`; fx avg `-0.0216` n `6`; index avg `0.0026` n `27`; metal avg `-0.0074` n `21`; unknown avg `5.8362` n `1261`
- 4h: commodity avg `-0.0305` n `13`; crypto_alt avg `0.2561` n `239`; crypto_major avg `-0.1525` n `8`; equity avg `-0.1811` n `168`; fx avg `0.0013` n `6`; index avg `0.0052` n `27`; metal avg `-0.1854` n `21`; unknown avg `42.6964` n `1199`
- 24h: commodity avg `0.1958` n `13`; crypto_alt avg `2.8188` n `239`; crypto_major avg `3.4384` n `8`; equity avg `2.6322` n `168`; fx avg `-0.1287` n `6`; index avg `0.3703` n `27`; metal avg `0.0546` n `20`; unknown avg `203.5437` n `1024`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1432`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1361`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.116`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1147`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0774`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0696`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0676`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0661`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0659`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0624`, n `668`, weak_sample_signal
