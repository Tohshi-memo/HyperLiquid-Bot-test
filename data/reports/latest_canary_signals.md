# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T10:22:40.612757+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.039` n `13`; crypto_alt avg `0.0435` n `240`; crypto_major avg `-0.1495` n `8`; equity avg `0.6261` n `169`; fx avg `-0.0152` n `6`; index avg `0.089` n `27`; metal avg `-0.0611` n `21`; unknown avg `0.5305` n `1275`
- 1h: commodity avg `0.0007` n `13`; crypto_alt avg `0.7799` n `240`; crypto_major avg `0.4984` n `8`; equity avg `1.3743` n `169`; fx avg `-0.0074` n `6`; index avg `0.1456` n `27`; metal avg `-0.0005` n `21`; unknown avg `2.4775` n `1261`
- 4h: commodity avg `-0.1404` n `13`; crypto_alt avg `0.6498` n `240`; crypto_major avg `0.4245` n `8`; equity avg `1.738` n `169`; fx avg `0.0827` n `6`; index avg `0.1744` n `27`; metal avg `0.5546` n `21`; unknown avg `11.2085` n `1062`
- 24h: commodity avg `-0.4844` n `13`; crypto_alt avg `-1.469` n `240`; crypto_major avg `-2.0124` n `8`; equity avg `-2.4459` n `169`; fx avg `-0.1048` n `6`; index avg `-0.4033` n `27`; metal avg `-0.6144` n `21`; unknown avg `-0.1448` n `998`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1561`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1515`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1285`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1155`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1109`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1049`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0918`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0857`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0855`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0846`, n `668`, weak_sample_signal
