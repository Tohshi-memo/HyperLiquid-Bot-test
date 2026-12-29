# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T12:22:30.148112+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0119` n `13`; crypto_alt avg `0.0052` n `240`; crypto_major avg `0.0716` n `8`; equity avg `-0.0026` n `206`; fx avg `-0.0068` n `6`; index avg `-0.0012` n `27`; metal avg `-0.015` n `21`; unknown avg `0.626` n `1406`
- 1h: commodity avg `-0.0711` n `13`; crypto_alt avg `0.0901` n `240`; crypto_major avg `0.0377` n `8`; equity avg `-0.1182` n `206`; fx avg `-0.0036` n `6`; index avg `-0.0093` n `27`; metal avg `0.0589` n `21`; unknown avg `1.7524` n `1367`
- 4h: commodity avg `-0.1582` n `13`; crypto_alt avg `-0.1138` n `240`; crypto_major avg `-0.7184` n `8`; equity avg `-0.6547` n `206`; fx avg `0.0395` n `6`; index avg `-0.072` n `27`; metal avg `-0.1323` n `21`; unknown avg `6.8893` n `1354`
- 24h: commodity avg `-0.5511` n `13`; crypto_alt avg `1.1133` n `240`; crypto_major avg `0.0161` n `8`; equity avg `1.354` n `206`; fx avg `-0.0783` n `6`; index avg `0.1281` n `27`; metal avg `0.4064` n `21`; unknown avg `227.6377` n `1104`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.131`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1269`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1123`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1017`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0911`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0841`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0834`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0802`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0743`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0728`, n `668`, weak_sample_signal
