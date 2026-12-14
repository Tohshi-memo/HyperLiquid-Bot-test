# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T17:07:27.934545+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0244` n `13`; crypto_alt avg `0.2808` n `240`; crypto_major avg `0.3469` n `8`; equity avg `0.1134` n `169`; fx avg `-0.0186` n `6`; index avg `0.0149` n `27`; metal avg `-0.005` n `21`; unknown avg `0.1096` n `1263`
- 1h: commodity avg `0.0059` n `13`; crypto_alt avg `-0.9333` n `240`; crypto_major avg `-0.9395` n `8`; equity avg `-1.1383` n `169`; fx avg `-0.0234` n `6`; index avg `-0.1339` n `27`; metal avg `-0.1993` n `21`; unknown avg `5.092` n `1257`
- 4h: commodity avg `-0.0953` n `13`; crypto_alt avg `-0.8261` n `240`; crypto_major avg `-0.2588` n `8`; equity avg `-0.088` n `169`; fx avg `-0.0784` n `6`; index avg `-0.0258` n `27`; metal avg `-0.4119` n `21`; unknown avg `-0.4192` n `1249`
- 24h: commodity avg `-0.0961` n `13`; crypto_alt avg `-0.9456` n `240`; crypto_major avg `-0.9564` n `8`; equity avg `-1.0183` n `169`; fx avg `-0.1021` n `6`; index avg `-0.0798` n `27`; metal avg `-0.8289` n `21`; unknown avg `0.9301` n `1021`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1723`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1217`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1157`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1144`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.114`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1105`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1092`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1043`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0957`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0827`, n `668`, weak_sample_signal
