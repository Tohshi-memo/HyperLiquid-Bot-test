# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T22:52:30.866584+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0191` n `13`; crypto_alt avg `-0.1396` n `240`; crypto_major avg `-0.1188` n `8`; equity avg `-0.0332` n `198`; fx avg `-0.0027` n `6`; index avg `0.0028` n `27`; metal avg `-0.0103` n `21`; unknown avg `0.8847` n `1364`
- 1h: commodity avg `-0.0061` n `13`; crypto_alt avg `0.5857` n `240`; crypto_major avg `0.8498` n `8`; equity avg `0.1802` n `198`; fx avg `-0.0036` n `6`; index avg `0.0044` n `27`; metal avg `0.0097` n `21`; unknown avg `6.2645` n `1342`
- 4h: commodity avg `-0.0643` n `13`; crypto_alt avg `0.744` n `240`; crypto_major avg `1.1495` n `8`; equity avg `0.2703` n `198`; fx avg `-0.0069` n `6`; index avg `0.0093` n `27`; metal avg `0.0163` n `21`; unknown avg `1.0104` n `1188`
- 24h: commodity avg `-0.5885` n `13`; crypto_alt avg `2.2381` n `240`; crypto_major avg `2.8626` n `8`; equity avg `0.5208` n `197`; fx avg `0.0706` n `6`; index avg `-0.05` n `27`; metal avg `0.2834` n `21`; unknown avg `0.4056` n `1087`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1304`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1274`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1113`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1044`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0807`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0745`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0737`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0708`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0581`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0574`, n `668`, weak_sample_signal
