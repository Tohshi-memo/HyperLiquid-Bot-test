# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T01:22:23.996407+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0018` n `13`; crypto_alt avg `-0.1134` n `240`; crypto_major avg `-0.0494` n `8`; equity avg `0.0157` n `169`; fx avg `0.0019` n `6`; index avg `0.0122` n `27`; metal avg `0.0113` n `21`; unknown avg `0.2357` n `1274`
- 1h: commodity avg `-0.0014` n `13`; crypto_alt avg `0.2691` n `240`; crypto_major avg `-0.0354` n `8`; equity avg `-0.0117` n `169`; fx avg `-0.0031` n `6`; index avg `0.0097` n `27`; metal avg `0.0225` n `21`; unknown avg `0.9919` n `1258`
- 4h: commodity avg `-0.0046` n `13`; crypto_alt avg `0.4052` n `240`; crypto_major avg `0.0046` n `8`; equity avg `-0.0402` n `169`; fx avg `0.0027` n `6`; index avg `0.0012` n `27`; metal avg `-0.0073` n `21`; unknown avg `0.2323` n `1234`
- 24h: commodity avg `-0.0362` n `13`; crypto_alt avg `0.1668` n `240`; crypto_major avg `0.3236` n `8`; equity avg `0.2243` n `169`; fx avg `0.0162` n `6`; index avg `-0.0052` n `27`; metal avg `0.0094` n `21`; unknown avg `109.8601` n `1099`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1591`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1272`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1184`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1098`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1063`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.106`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0976`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0902`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0855`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0829`, n `668`, weak_sample_signal
