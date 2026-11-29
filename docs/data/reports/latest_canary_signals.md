# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T18:22:30.961350+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0047` n `13`; crypto_alt avg `0.3452` n `239`; crypto_major avg `0.4449` n `8`; equity avg `0.1463` n `168`; fx avg `-0.0019` n `6`; index avg `0.0177` n `27`; metal avg `0.0287` n `20`; unknown avg `0.4858` n `1257`
- 1h: commodity avg `0.0451` n `13`; crypto_alt avg `0.5171` n `239`; crypto_major avg `0.6985` n `8`; equity avg `0.1223` n `168`; fx avg `0.0004` n `6`; index avg `0.0121` n `27`; metal avg `0.0401` n `20`; unknown avg `117.0502` n `1253`
- 4h: commodity avg `0.066` n `13`; crypto_alt avg `1.065` n `239`; crypto_major avg `1.2909` n `8`; equity avg `0.5915` n `168`; fx avg `0.006` n `6`; index avg `0.0436` n `27`; metal avg `0.0593` n `20`; unknown avg `20.9903` n `1201`
- 24h: commodity avg `0.1435` n `13`; crypto_alt avg `1.2482` n `239`; crypto_major avg `2.212` n `8`; equity avg `2.0298` n `168`; fx avg `0.0251` n `6`; index avg `0.2309` n `27`; metal avg `0.1077` n `20`; unknown avg `1.2278` n `1036`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.163`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1509`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1325`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.128`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0945`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0904`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0772`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0678`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0638`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0612`, n `668`, weak_sample_signal
