# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T21:52:30.077901+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0091` n `13`; crypto_alt avg `0.0677` n `240`; crypto_major avg `0.0512` n `8`; equity avg `0.0159` n `169`; fx avg `-0.0008` n `6`; index avg `0.0055` n `27`; metal avg `-0.0041` n `21`; unknown avg `110.7854` n `1274`
- 1h: commodity avg `0.0321` n `13`; crypto_alt avg `0.1582` n `240`; crypto_major avg `0.2509` n `8`; equity avg `0.0144` n `169`; fx avg `0.0026` n `6`; index avg `0.0082` n `27`; metal avg `0.0038` n `21`; unknown avg `3.7901` n `1248`
- 4h: commodity avg `0.0183` n `13`; crypto_alt avg `-0.053` n `240`; crypto_major avg `0.0262` n `8`; equity avg `0.016` n `169`; fx avg `0.0182` n `6`; index avg `0.0011` n `27`; metal avg `0.0123` n `21`; unknown avg `4.1959` n `1186`
- 24h: commodity avg `-0.0403` n `13`; crypto_alt avg `0.0417` n `240`; crypto_major avg `1.2808` n `8`; equity avg `0.4363` n `169`; fx avg `-0.0111` n `6`; index avg `-0.0031` n `27`; metal avg `-0.0013` n `21`; unknown avg `1.4578` n `1105`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1596`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1155`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1115`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1083`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1013`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.097`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0949`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0848`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0824`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0779`, n `668`, weak_sample_signal
