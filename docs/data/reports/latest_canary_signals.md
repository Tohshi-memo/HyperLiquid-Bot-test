# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T02:19:36.800997+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0298` n `13`; crypto_alt avg `0.1512` n `240`; crypto_major avg `0.1726` n `8`; equity avg `0.0102` n `169`; fx avg `0.0012` n `6`; index avg `-0.0001` n `27`; metal avg `0.0026` n `21`; unknown avg `0.2646` n `1276`
- 1h: commodity avg `0.02` n `13`; crypto_alt avg `0.0253` n `240`; crypto_major avg `0.2956` n `8`; equity avg `0.0842` n `169`; fx avg `0.0058` n `6`; index avg `0.0083` n `27`; metal avg `-0.0002` n `21`; unknown avg `-0.0888` n `1262`
- 4h: commodity avg `0.0114` n `13`; crypto_alt avg `0.384` n `240`; crypto_major avg `0.0057` n `8`; equity avg `-0.0162` n `169`; fx avg `0.0093` n `6`; index avg `0.0017` n `27`; metal avg `-0.0179` n `21`; unknown avg `1.6289` n `1238`
- 24h: commodity avg `0.0045` n `13`; crypto_alt avg `0.3616` n `240`; crypto_major avg `0.7618` n `8`; equity avg `0.2492` n `169`; fx avg `0.0336` n `6`; index avg `-0.0049` n `27`; metal avg `0.0165` n `21`; unknown avg `109.9318` n `1099`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1582`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1182`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1162`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1095`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1081`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1022`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1016`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0975`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0882`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0843`, n `668`, weak_sample_signal
