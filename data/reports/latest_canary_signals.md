# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T17:22:42.746379+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.002` n `13`; crypto_alt avg `-0.0404` n `240`; crypto_major avg `-0.0692` n `8`; equity avg `-0.0175` n `198`; fx avg `0.0041` n `6`; index avg `0.0007` n `27`; metal avg `-0.0011` n `21`; unknown avg `0.725` n `1374`
- 1h: commodity avg `0.0096` n `13`; crypto_alt avg `0.05` n `240`; crypto_major avg `0.0344` n `8`; equity avg `0.0029` n `198`; fx avg `-0.0003` n `6`; index avg `0.002` n `27`; metal avg `0.0037` n `21`; unknown avg `0.4674` n `1356`
- 4h: commodity avg `0.0134` n `13`; crypto_alt avg `-0.5206` n `240`; crypto_major avg `-0.3373` n `8`; equity avg `-0.1279` n `198`; fx avg `0.0052` n `6`; index avg `-0.0201` n `27`; metal avg `0.0451` n `21`; unknown avg `2.7308` n `1342`
- 24h: commodity avg `-0.062` n `13`; crypto_alt avg `-0.8362` n `240`; crypto_major avg `-0.6042` n `8`; equity avg `-0.7106` n `198`; fx avg `-0.033` n `6`; index avg `-0.112` n `27`; metal avg `0.1028` n `21`; unknown avg `5.7137` n `1114`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.11`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0886`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0871`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0856`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0826`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0785`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0774`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0755`, n `668`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `0.0684`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `0.0654`, n `668`, weak_sample_signal
