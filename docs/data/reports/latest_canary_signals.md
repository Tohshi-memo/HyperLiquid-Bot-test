# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T22:37:26.694049+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0026` n `13`; crypto_alt avg `-0.215` n `240`; crypto_major avg `-0.3806` n `8`; equity avg `-0.1244` n `169`; fx avg `0.0069` n `6`; index avg `-0.0094` n `27`; metal avg `-0.0064` n `21`; unknown avg `0.6778` n `1280`
- 1h: commodity avg `-0.0019` n `13`; crypto_alt avg `-0.074` n `240`; crypto_major avg `-0.4657` n `8`; equity avg `-0.0664` n `169`; fx avg `-0.0003` n `6`; index avg `-0.004` n `27`; metal avg `-0.018` n `21`; unknown avg `0.6314` n `1260`
- 4h: commodity avg `0.2257` n `13`; crypto_alt avg `0.0041` n `240`; crypto_major avg `-0.5704` n `8`; equity avg `-0.8711` n `169`; fx avg `-0.0319` n `6`; index avg `-0.1095` n `27`; metal avg `-0.1464` n `21`; unknown avg `0.9758` n `1218`
- 24h: commodity avg `-0.2076` n `13`; crypto_alt avg `-0.1903` n `240`; crypto_major avg `-0.1602` n `8`; equity avg `-0.8322` n `169`; fx avg `0.2363` n `6`; index avg `-0.2442` n `27`; metal avg `0.3937` n `21`; unknown avg `68.735` n `1131`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1579`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1478`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1263`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1218`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1196`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1191`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1168`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1101`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0978`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0963`, n `668`, weak_sample_signal
