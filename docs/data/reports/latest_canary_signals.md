# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T17:07:31.775120+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0749` n `13`; crypto_alt avg `0.6922` n `240`; crypto_major avg `0.8371` n `8`; equity avg `0.1662` n `169`; fx avg `0.004` n `6`; index avg `0.0186` n `27`; metal avg `0.0665` n `21`; unknown avg `1.7524` n `1259`
- 1h: commodity avg `-0.0265` n `13`; crypto_alt avg `0.2414` n `240`; crypto_major avg `0.5012` n `8`; equity avg `0.4433` n `169`; fx avg `-0.0071` n `6`; index avg `0.074` n `27`; metal avg `0.209` n `21`; unknown avg `1.6324` n `1253`
- 4h: commodity avg `-0.4289` n `13`; crypto_alt avg `-0.0621` n `240`; crypto_major avg `-0.1353` n `8`; equity avg `0.5359` n `169`; fx avg `-0.0946` n `6`; index avg `0.179` n `27`; metal avg `-0.1029` n `21`; unknown avg `5.9859` n `1243`
- 24h: commodity avg `-1.2074` n `13`; crypto_alt avg `-0.7912` n `240`; crypto_major avg `-2.3491` n `8`; equity avg `-0.7078` n `169`; fx avg `-0.1489` n `6`; index avg `-0.043` n `27`; metal avg `-0.3012` n `21`; unknown avg `8.4369` n `1000`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1859`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1218`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.116`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1122`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1095`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1066`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1031`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0924`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0851`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.084`, n `668`, weak_sample_signal
