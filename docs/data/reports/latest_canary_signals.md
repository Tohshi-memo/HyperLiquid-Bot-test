# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T21:37:30.836186+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.012` n `13`; crypto_alt avg `0.137` n `240`; crypto_major avg `0.121` n `8`; equity avg `-0.0511` n `169`; fx avg `0.0061` n `6`; index avg `-0.0017` n `27`; metal avg `0.0055` n `21`; unknown avg `0.1216` n `1266`
- 1h: commodity avg `0.1868` n `13`; crypto_alt avg `1.3286` n `240`; crypto_major avg `1.377` n `8`; equity avg `1.938` n `169`; fx avg `0.0093` n `6`; index avg `0.2059` n `27`; metal avg `0.5244` n `21`; unknown avg `0.9051` n `1208`
- 4h: commodity avg `0.1094` n `13`; crypto_alt avg `0.1995` n `240`; crypto_major avg `0.1018` n `8`; equity avg `1.2357` n `169`; fx avg `0.0129` n `6`; index avg `0.1008` n `27`; metal avg `0.4169` n `21`; unknown avg `0.3568` n `1188`
- 24h: commodity avg `-0.1447` n `13`; crypto_alt avg `0.1793` n `240`; crypto_major avg `3.3699` n `8`; equity avg `2.507` n `169`; fx avg `0.1209` n `6`; index avg `0.1784` n `27`; metal avg `0.7025` n `21`; unknown avg `4.3666` n `1050`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1358`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.116`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1057`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0917`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.085`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0821`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0811`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0803`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0799`, n `668`, weak_sample_signal
