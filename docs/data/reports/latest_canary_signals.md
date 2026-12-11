# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T21:37:38.160032+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0176` n `13`; crypto_alt avg `-0.0318` n `240`; crypto_major avg `0.0636` n `8`; equity avg `0.0574` n `169`; fx avg `-0.0003` n `6`; index avg `0.0039` n `27`; metal avg `0.0586` n `21`; unknown avg `-0.0907` n `1251`
- 1h: commodity avg `-0.0504` n `13`; crypto_alt avg `0.2462` n `240`; crypto_major avg `0.3492` n `8`; equity avg `0.2201` n `169`; fx avg `-0.0088` n `6`; index avg `0.0131` n `27`; metal avg `0.1036` n `21`; unknown avg `0.9379` n `1193`
- 4h: commodity avg `-0.2125` n `13`; crypto_alt avg `-0.0603` n `240`; crypto_major avg `0.3514` n `8`; equity avg `-0.0143` n `169`; fx avg `0.0238` n `6`; index avg `-0.0168` n `27`; metal avg `0.2011` n `21`; unknown avg `0.4797` n `1181`
- 24h: commodity avg `-1.4213` n `13`; crypto_alt avg `-0.0448` n `240`; crypto_major avg `-1.4126` n `8`; equity avg `0.9244` n `169`; fx avg `-0.0617` n `6`; index avg `0.1117` n `27`; metal avg `0.3083` n `21`; unknown avg `5.5224` n `962`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1796`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1231`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1169`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1086`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1083`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.108`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1052`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0908`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0899`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0857`, n `668`, weak_sample_signal
