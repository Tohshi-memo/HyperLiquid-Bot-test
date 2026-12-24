# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T05:07:39.452839+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0243` n `13`; crypto_alt avg `-0.1107` n `240`; crypto_major avg `0.0107` n `8`; equity avg `-0.0813` n `196`; fx avg `-0.008` n `6`; index avg `-0.0131` n `27`; metal avg `0.019` n `21`; unknown avg `0.2523` n `1346`
- 1h: commodity avg `0.0077` n `13`; crypto_alt avg `-0.0998` n `240`; crypto_major avg `0.201` n `8`; equity avg `-0.0599` n `196`; fx avg `-0.0207` n `6`; index avg `-0.0171` n `27`; metal avg `0.0741` n `21`; unknown avg `0.3171` n `1342`
- 4h: commodity avg `-0.1007` n `13`; crypto_alt avg `-0.1975` n `240`; crypto_major avg `0.308` n `8`; equity avg `0.1306` n `196`; fx avg `0.007` n `6`; index avg `0.0047` n `27`; metal avg `0.3237` n `21`; unknown avg `-0.4714` n `1324`
- 24h: commodity avg `-0.7325` n `13`; crypto_alt avg `0.7933` n `240`; crypto_major avg `1.1386` n `8`; equity avg `1.7212` n `196`; fx avg `-0.0056` n `6`; index avg `0.1363` n `27`; metal avg `0.8378` n `21`; unknown avg `4.1653` n `1088`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1268`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1153`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1068`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0978`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0969`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0963`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0893`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0864`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0807`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0738`, n `668`, weak_sample_signal
