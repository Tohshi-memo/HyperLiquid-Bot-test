# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T11:07:52.021769+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0149` n `13`; crypto_alt avg `0.0052` n `240`; crypto_major avg `-0.0781` n `8`; equity avg `-0.003` n `206`; fx avg `0.0031` n `6`; index avg `-0.0023` n `27`; metal avg `-0.0646` n `21`; unknown avg `-0.1174` n `1480`
- 1h: commodity avg `0.0122` n `13`; crypto_alt avg `0.0721` n `240`; crypto_major avg `0.0585` n `8`; equity avg `0.022` n `206`; fx avg `0.0123` n `6`; index avg `0.0025` n `27`; metal avg `-0.115` n `21`; unknown avg `0.1076` n `1486`
- 4h: commodity avg `-0.1282` n `13`; crypto_alt avg `1.0115` n `240`; crypto_major avg `0.2124` n `8`; equity avg `0.1038` n `206`; fx avg `-0.0223` n `6`; index avg `-0.0097` n `27`; metal avg `-0.3172` n `21`; unknown avg `141.784` n `1434`
- 24h: commodity avg `-0.9508` n `13`; crypto_alt avg `2.0552` n `240`; crypto_major avg `0.1882` n `8`; equity avg `-0.8162` n `206`; fx avg `-0.218` n `6`; index avg `-0.0529` n `27`; metal avg `-0.706` n `21`; unknown avg `1.2141` n `1069`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.17`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1592`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1254`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.119`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1189`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0918`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0904`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0886`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0827`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0823`, n `668`, weak_sample_signal
