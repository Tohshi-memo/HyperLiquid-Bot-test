# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T16:37:28.321787+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0037` n `13`; crypto_alt avg `-0.0245` n `240`; crypto_major avg `-0.1323` n `8`; equity avg `-0.0331` n `169`; fx avg `0.0025` n `6`; index avg `-0.0028` n `27`; metal avg `-0.0082` n `21`; unknown avg `-0.2565` n `1278`
- 1h: commodity avg `-0.0504` n `13`; crypto_alt avg `0.1804` n `240`; crypto_major avg `-0.0041` n `8`; equity avg `0.0052` n `169`; fx avg `0.0026` n `6`; index avg `-0.0` n `27`; metal avg `0.0117` n `21`; unknown avg `249.4002` n `1250`
- 4h: commodity avg `0.0042` n `13`; crypto_alt avg `0.5384` n `240`; crypto_major avg `0.4605` n `8`; equity avg `0.1803` n `169`; fx avg `0.0102` n `6`; index avg `0.0086` n `27`; metal avg `0.0433` n `21`; unknown avg `161.1117` n `1247`
- 24h: commodity avg `-0.3303` n `13`; crypto_alt avg `0.5066` n `240`; crypto_major avg `2.2322` n `8`; equity avg `-0.1697` n `169`; fx avg `-0.0248` n `6`; index avg `-0.0426` n `27`; metal avg `0.1687` n `21`; unknown avg `1.2146` n `1109`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1642`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1402`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1134`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1134`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1097`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0974`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0939`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0925`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0906`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0857`, n `668`, weak_sample_signal
