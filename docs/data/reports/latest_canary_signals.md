# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T12:37:26.279366+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0545` n `13`; crypto_alt avg `0.0377` n `239`; crypto_major avg `0.4308` n `8`; equity avg `0.1668` n `168`; fx avg `-0.015` n `6`; index avg `0.0179` n `27`; metal avg `0.0038` n `21`; unknown avg `0.2742` n `1263`
- 1h: commodity avg `-0.0614` n `13`; crypto_alt avg `-0.2074` n `239`; crypto_major avg `-0.1526` n `8`; equity avg `-0.2371` n `168`; fx avg `-0.0162` n `6`; index avg `-0.0023` n `27`; metal avg `-0.0788` n `21`; unknown avg `41.2459` n `1251`
- 4h: commodity avg `-0.1323` n `13`; crypto_alt avg `-0.0955` n `239`; crypto_major avg `-0.2885` n `8`; equity avg `-0.2181` n `168`; fx avg `-0.031` n `6`; index avg `-0.0169` n `27`; metal avg `-0.0953` n `21`; unknown avg `103.7233` n `1205`
- 24h: commodity avg `0.0512` n `13`; crypto_alt avg `1.6061` n `239`; crypto_major avg `1.9506` n `8`; equity avg `1.9196` n `168`; fx avg `-0.1458` n `6`; index avg `0.291` n `27`; metal avg `-0.0759` n `20`; unknown avg `8.1347` n `1022`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1447`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1391`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1173`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1126`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.078`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0692`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0676`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0664`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.064`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0614`, n `668`, weak_sample_signal
