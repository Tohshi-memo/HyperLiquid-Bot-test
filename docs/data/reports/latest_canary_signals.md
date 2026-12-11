# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T18:22:37.408244+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0509` n `13`; crypto_alt avg `-0.3532` n `240`; crypto_major avg `-0.2981` n `8`; equity avg `-0.1095` n `169`; fx avg `-0.0011` n `6`; index avg `-0.0069` n `27`; metal avg `-0.0144` n `21`; unknown avg `-0.2183` n `1271`
- 1h: commodity avg `0.1308` n `13`; crypto_alt avg `0.2674` n `240`; crypto_major avg `0.2353` n `8`; equity avg `0.1585` n `169`; fx avg `-0.0027` n `6`; index avg `0.0178` n `27`; metal avg `0.0826` n `21`; unknown avg `3.9056` n `1263`
- 4h: commodity avg `-0.0519` n `13`; crypto_alt avg `0.4087` n `240`; crypto_major avg `0.0286` n `8`; equity avg `0.2708` n `169`; fx avg `-0.0598` n `6`; index avg `0.1676` n `27`; metal avg `-0.0267` n `21`; unknown avg `0.0344` n `1247`
- 24h: commodity avg `-1.1302` n `13`; crypto_alt avg `-0.6032` n `240`; crypto_major avg `-2.5486` n `8`; equity avg `0.0057` n `169`; fx avg `-0.1236` n `6`; index avg `0.0344` n `27`; metal avg `-0.1455` n `21`; unknown avg `6.2065` n `1000`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1824`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1198`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1163`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1127`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1104`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1089`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0987`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0955`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0839`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0815`, n `668`, weak_sample_signal
