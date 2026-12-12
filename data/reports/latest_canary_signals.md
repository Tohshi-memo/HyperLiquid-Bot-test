# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T01:22:33.308008+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0051` n `13`; crypto_alt avg `-0.1513` n `240`; crypto_major avg `-0.0994` n `8`; equity avg `-0.1262` n `169`; fx avg `-0.0008` n `6`; index avg `-0.0176` n `27`; metal avg `-0.0327` n `21`; unknown avg `0.2835` n `1277`
- 1h: commodity avg `-0.0031` n `13`; crypto_alt avg `-0.2581` n `240`; crypto_major avg `-0.0388` n `8`; equity avg `0.1294` n `169`; fx avg `-0.0021` n `6`; index avg `0.0093` n `27`; metal avg `0.0086` n `21`; unknown avg `-0.1916` n `1261`
- 4h: commodity avg `-0.0456` n `13`; crypto_alt avg `0.0907` n `240`; crypto_major avg `0.866` n `8`; equity avg `0.1522` n `169`; fx avg `-0.0246` n `6`; index avg `-0.0011` n `27`; metal avg `0.042` n `21`; unknown avg `0.733` n `1213`
- 24h: commodity avg `-1.1896` n `13`; crypto_alt avg `0.2784` n `240`; crypto_major avg `-0.3388` n `8`; equity avg `1.7691` n `169`; fx avg `-0.099` n `6`; index avg `0.1882` n `27`; metal avg `0.5347` n `21`; unknown avg `6.4016` n `954`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1733`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1161`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1141`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1126`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1101`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1083`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0982`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0928`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0896`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0876`, n `668`, weak_sample_signal
