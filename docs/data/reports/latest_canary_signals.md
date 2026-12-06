# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T23:07:24.716581+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0634` n `13`; crypto_alt avg `0.4582` n `240`; crypto_major avg `0.6625` n `8`; equity avg `0.0663` n `169`; fx avg `0.0022` n `6`; index avg `0.0146` n `27`; metal avg `0.0301` n `21`; unknown avg `40.5791` n `1243`
- 1h: commodity avg `-0.1735` n `13`; crypto_alt avg `-0.1354` n `240`; crypto_major avg `-0.2782` n `8`; equity avg `-0.167` n `169`; fx avg `-0.0235` n `6`; index avg `-0.0251` n `27`; metal avg `0.0126` n `21`; unknown avg `2.0016` n `1229`
- 4h: commodity avg `-0.1578` n `13`; crypto_alt avg `-0.0428` n `240`; crypto_major avg `-0.2817` n `8`; equity avg `-0.5645` n `169`; fx avg `-0.0702` n `6`; index avg `-0.0656` n `27`; metal avg `-0.0069` n `21`; unknown avg `0.0879` n `1177`
- 24h: commodity avg `-0.0761` n `13`; crypto_alt avg `4.6797` n `240`; crypto_major avg `6.7916` n `8`; equity avg `1.6313` n `169`; fx avg `-0.0549` n `6`; index avg `0.1068` n `27`; metal avg `0.1762` n `21`; unknown avg `82.1689` n `1035`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1708`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1454`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1335`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1281`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.112`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0963`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0903`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0862`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0855`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0772`, n `668`, weak_sample_signal
