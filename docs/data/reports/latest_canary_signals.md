# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T04:22:26.529375+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0198` n `13`; crypto_alt avg `0.0782` n `240`; crypto_major avg `0.1292` n `8`; equity avg `0.002` n `169`; fx avg `-0.0154` n `6`; index avg `0.0013` n `27`; metal avg `-0.0637` n `21`; unknown avg `0.0271` n `1256`
- 1h: commodity avg `-0.006` n `13`; crypto_alt avg `0.3695` n `240`; crypto_major avg `0.4575` n `8`; equity avg `0.2607` n `169`; fx avg `0.002` n `6`; index avg `0.0277` n `27`; metal avg `-0.055` n `21`; unknown avg `0.3418` n `1240`
- 4h: commodity avg `0.0119` n `13`; crypto_alt avg `0.5482` n `240`; crypto_major avg `0.1353` n `8`; equity avg `1.2784` n `169`; fx avg `0.0701` n `6`; index avg `0.1431` n `27`; metal avg `0.0322` n `21`; unknown avg `-0.0124` n `1240`
- 24h: commodity avg `-1.148` n `13`; crypto_alt avg `0.781` n `240`; crypto_major avg `-1.6348` n `8`; equity avg `2.4454` n `169`; fx avg `0.0782` n `6`; index avg `-0.0187` n `27`; metal avg `-0.1288` n `21`; unknown avg `177.0367` n `1002`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1416`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.126`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1228`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1132`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.1078`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0944`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0943`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0891`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0871`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0867`, n `668`, weak_sample_signal
