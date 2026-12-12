# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T15:22:24.740788+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0456` n `13`; crypto_alt avg `0.0016` n `240`; crypto_major avg `0.0162` n `8`; equity avg `-0.0036` n `169`; fx avg `0.0019` n `6`; index avg `-0.0008` n `27`; metal avg `-0.0032` n `21`; unknown avg `-0.3757` n `1274`
- 1h: commodity avg `0.0049` n `13`; crypto_alt avg `0.1456` n `240`; crypto_major avg `0.077` n `8`; equity avg `-0.0435` n `169`; fx avg `0.0009` n `6`; index avg `-0.0056` n `27`; metal avg `0.0062` n `21`; unknown avg `0.7815` n `1261`
- 4h: commodity avg `0.0685` n `13`; crypto_alt avg `0.1507` n `240`; crypto_major avg `0.4662` n `8`; equity avg `0.1691` n `169`; fx avg `0.0123` n `6`; index avg `0.005` n `27`; metal avg `0.023` n `21`; unknown avg `10.2999` n `1229`
- 24h: commodity avg `-0.1474` n `13`; crypto_alt avg `0.6506` n `240`; crypto_major avg `2.9687` n `8`; equity avg `0.9857` n `169`; fx avg `-0.0405` n `6`; index avg `0.0957` n `27`; metal avg `0.3724` n `21`; unknown avg `2.2023` n `1109`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1653`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1353`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1166`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1126`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1087`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.101`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.098`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0927`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0924`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0902`, n `668`, weak_sample_signal
