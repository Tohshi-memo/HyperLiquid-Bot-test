# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T15:07:34.139207+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0562` n `13`; crypto_alt avg `0.2042` n `240`; crypto_major avg `0.4014` n `8`; equity avg `0.1126` n `198`; fx avg `0.032` n `6`; index avg `0.0167` n `27`; metal avg `0.162` n `21`; unknown avg `-0.0024` n `1344`
- 1h: commodity avg `0.0069` n `13`; crypto_alt avg `0.8605` n `240`; crypto_major avg `1.3003` n `8`; equity avg `0.68` n `198`; fx avg `0.0488` n `6`; index avg `0.0563` n `27`; metal avg `0.1575` n `21`; unknown avg `8.2763` n `1342`
- 4h: commodity avg `-0.1967` n `13`; crypto_alt avg `1.0951` n `240`; crypto_major avg `1.5343` n `8`; equity avg `0.6543` n `198`; fx avg `0.0706` n `6`; index avg `0.0738` n `27`; metal avg `0.1057` n `21`; unknown avg `9.2504` n `1330`
- 24h: commodity avg `-0.34` n `13`; crypto_alt avg `3.9169` n `240`; crypto_major avg `4.9352` n `8`; equity avg `2.5168` n `197`; fx avg `0.0902` n `6`; index avg `0.172` n `27`; metal avg `0.8616` n `21`; unknown avg `26.9501` n `1073`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1282`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1268`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1024`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0919`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.088`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0741`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0738`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0709`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0708`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0691`, n `668`, weak_sample_signal
