# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T22:07:35.224780+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.2605` n `13`; crypto_alt avg `0.4196` n `240`; crypto_major avg `0.517` n `8`; equity avg `0.1158` n `196`; fx avg `-0.0155` n `6`; index avg `0.0126` n `27`; metal avg `0.0036` n `21`; unknown avg `3.3527` n `1346`
- 1h: commodity avg `-0.2873` n `13`; crypto_alt avg `0.163` n `240`; crypto_major avg `0.259` n `8`; equity avg `0.1769` n `196`; fx avg `-0.0183` n `6`; index avg `0.0294` n `27`; metal avg `0.0325` n `21`; unknown avg `1.7945` n `1332`
- 4h: commodity avg `-0.3189` n `13`; crypto_alt avg `0.5522` n `240`; crypto_major avg `0.5768` n `8`; equity avg `1.1093` n `196`; fx avg `-0.0071` n `6`; index avg `0.1343` n `27`; metal avg `0.2053` n `21`; unknown avg `1.1968` n `1166`
- 24h: commodity avg `-1.0574` n `13`; crypto_alt avg `-1.116` n `240`; crypto_major avg `-2.2338` n `8`; equity avg `1.4712` n `196`; fx avg `-0.0782` n `6`; index avg `0.1944` n `27`; metal avg `0.3342` n `21`; unknown avg `2.3605` n `1106`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1508`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1097`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1062`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1025`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0936`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0909`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0859`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0842`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0776`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0732`, n `668`, weak_sample_signal
