# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T23:37:43.386232+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0022` n `13`; crypto_alt avg `0.0265` n `240`; crypto_major avg `-0.0978` n `8`; equity avg `-0.1261` n `169`; fx avg `-0.0016` n `6`; index avg `-0.0109` n `27`; metal avg `-0.0146` n `21`; unknown avg `0.1746` n `1277`
- 1h: commodity avg `0.041` n `13`; crypto_alt avg `0.1485` n `240`; crypto_major avg `0.1119` n `8`; equity avg `0.1101` n `169`; fx avg `-0.0336` n `6`; index avg `0.0051` n `27`; metal avg `-0.01` n `21`; unknown avg `-0.1336` n `1251`
- 4h: commodity avg `-0.0942` n `13`; crypto_alt avg `0.4629` n `240`; crypto_major avg `0.7552` n `8`; equity avg `0.1962` n `169`; fx avg `-0.0383` n `6`; index avg `-0.0039` n `27`; metal avg `0.08` n `21`; unknown avg `0.1308` n `1165`
- 24h: commodity avg `-1.3631` n `13`; crypto_alt avg `0.8211` n `240`; crypto_major avg `-0.3902` n `8`; equity avg `1.4486` n `169`; fx avg `-0.0747` n `6`; index avg `0.1257` n `27`; metal avg `0.3342` n `21`; unknown avg `4.5823` n `954`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1748`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1187`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1163`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1136`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1105`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1089`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1035`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0961`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0908`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0793`, n `668`, weak_sample_signal
