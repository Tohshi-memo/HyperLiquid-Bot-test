# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T21:52:28.530776+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0542` n `13`; crypto_alt avg `0.2142` n `240`; crypto_major avg `-0.1625` n `8`; equity avg `0.1868` n `169`; fx avg `-0.0061` n `6`; index avg `0.0102` n `27`; metal avg `0.025` n `21`; unknown avg `16.4469` n `1272`
- 1h: commodity avg `0.0` n `13`; crypto_alt avg `0.6148` n `240`; crypto_major avg `0.2696` n `8`; equity avg `1.0417` n `169`; fx avg `-0.0083` n `6`; index avg `0.07` n `27`; metal avg `0.0244` n `21`; unknown avg `33.6179` n `1214`
- 4h: commodity avg `0.0284` n `13`; crypto_alt avg `0.425` n `240`; crypto_major avg `-0.2341` n `8`; equity avg `1.2556` n `169`; fx avg `0.0048` n `6`; index avg `0.0957` n `27`; metal avg `0.4123` n `21`; unknown avg `2.9687` n `1190`
- 24h: commodity avg `-0.2061` n `13`; crypto_alt avg `0.3655` n `240`; crypto_major avg `3.0864` n `8`; equity avg `2.6752` n `169`; fx avg `0.1195` n `6`; index avg `0.1858` n `27`; metal avg `0.7059` n `21`; unknown avg `4.8999` n `1050`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1346`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1168`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1051`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1004`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0891`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0877`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0857`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.082`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0818`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0809`, n `668`, weak_sample_signal
