# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T06:07:30.131246+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0364` n `13`; crypto_alt avg `0.141` n `240`; crypto_major avg `0.2674` n `8`; equity avg `0.0011` n `169`; fx avg `0.0014` n `6`; index avg `-0.0006` n `27`; metal avg `-0.0163` n `21`; unknown avg `0.4033` n `1238`
- 1h: commodity avg `0.016` n `13`; crypto_alt avg `0.051` n `240`; crypto_major avg `-0.071` n `8`; equity avg `-0.146` n `169`; fx avg `0.0083` n `6`; index avg `-0.0008` n `27`; metal avg `-0.1624` n `21`; unknown avg `1.293` n `1238`
- 4h: commodity avg `-0.021` n `13`; crypto_alt avg `1.3503` n `240`; crypto_major avg `0.344` n `8`; equity avg `0.356` n `169`; fx avg `-0.0038` n `6`; index avg `0.06` n `27`; metal avg `0.2369` n `21`; unknown avg `0.9173` n `1226`
- 24h: commodity avg `-0.2839` n `13`; crypto_alt avg `2.0309` n `240`; crypto_major avg `2.6575` n `8`; equity avg `2.2956` n `169`; fx avg `0.0775` n `6`; index avg `0.1288` n `27`; metal avg `0.1724` n `21`; unknown avg `404.0604` n `1014`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1352`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1216`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1071`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0945`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0924`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0809`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0795`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0718`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0592`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0587`, n `668`, weak_sample_signal
