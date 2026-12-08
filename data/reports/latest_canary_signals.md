# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T11:07:28.707009+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0152` n `13`; crypto_alt avg `0.1518` n `240`; crypto_major avg `0.3915` n `8`; equity avg `0.1685` n `169`; fx avg `0.0087` n `6`; index avg `0.013` n `27`; metal avg `0.0099` n `21`; unknown avg `2.8459` n `1252`
- 1h: commodity avg `0.1419` n `13`; crypto_alt avg `0.1061` n `240`; crypto_major avg `0.4108` n `8`; equity avg `0.0723` n `169`; fx avg `0.0241` n `6`; index avg `-0.0067` n `27`; metal avg `-0.0812` n `21`; unknown avg `2.8677` n `1254`
- 4h: commodity avg `0.4212` n `13`; crypto_alt avg `0.5371` n `240`; crypto_major avg `0.3466` n `8`; equity avg `-0.4943` n `169`; fx avg `0.0001` n `6`; index avg `-0.0429` n `27`; metal avg `-0.1861` n `21`; unknown avg `6.8903` n `1198`
- 24h: commodity avg `-0.4405` n `13`; crypto_alt avg `1.3938` n `240`; crypto_major avg `-1.6143` n `8`; equity avg `3.046` n `169`; fx avg `0.1141` n `6`; index avg `0.009` n `27`; metal avg `-0.1685` n `21`; unknown avg `153.9531` n `1132`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1203`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1123`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1074`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1028`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1024`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1022`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.102`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1008`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0946`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0799`, n `668`, weak_sample_signal
