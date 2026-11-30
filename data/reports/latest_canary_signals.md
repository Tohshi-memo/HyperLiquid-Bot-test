# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T13:52:34.329484+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0815` n `13`; crypto_alt avg `-0.1252` n `239`; crypto_major avg `-0.1938` n `8`; equity avg `-0.0154` n `168`; fx avg `0.0019` n `6`; index avg `0.0115` n `27`; metal avg `0.0734` n `21`; unknown avg `3.0379` n `1267`
- 1h: commodity avg `0.0471` n `13`; crypto_alt avg `-0.7512` n `239`; crypto_major avg `-0.925` n `8`; equity avg `-0.7` n `168`; fx avg `-0.0539` n `6`; index avg `-0.0602` n `27`; metal avg `-0.1498` n `21`; unknown avg `5.0706` n `1257`
- 4h: commodity avg `-0.1285` n `13`; crypto_alt avg `-0.0761` n `239`; crypto_major avg `-0.4441` n `8`; equity avg `-0.4963` n `168`; fx avg `-0.0819` n `6`; index avg `-0.0213` n `27`; metal avg `-0.1464` n `21`; unknown avg `157.049` n `1205`
- 24h: commodity avg `0.1039` n `13`; crypto_alt avg `-0.0395` n `239`; crypto_major avg `-0.0003` n `8`; equity avg `0.6411` n `168`; fx avg `-0.1994` n `6`; index avg `0.1651` n `27`; metal avg `-0.2477` n `20`; unknown avg `12.8311` n `1025`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1393`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.125`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1041`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0991`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0845`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0793`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0761`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0685`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0674`, n `668`, weak_sample_signal
