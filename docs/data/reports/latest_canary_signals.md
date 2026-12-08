# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T14:22:26.895851+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.1374` n `13`; crypto_alt avg `-0.0068` n `240`; crypto_major avg `0.0804` n `8`; equity avg `0.1765` n `169`; fx avg `0.0232` n `6`; index avg `0.0188` n `27`; metal avg `0.0047` n `21`; unknown avg `0.1298` n `1270`
- 1h: commodity avg `-0.1402` n `13`; crypto_alt avg `0.2147` n `240`; crypto_major avg `0.1409` n `8`; equity avg `-0.2372` n `169`; fx avg `0.0542` n `6`; index avg `-0.0331` n `27`; metal avg `0.0504` n `21`; unknown avg `175.5165` n `1258`
- 4h: commodity avg `-0.1087` n `13`; crypto_alt avg `-0.0452` n `240`; crypto_major avg `-0.0578` n `8`; equity avg `-0.4589` n `169`; fx avg `0.0086` n `6`; index avg `-0.0324` n `27`; metal avg `-0.1767` n `21`; unknown avg `3.9007` n `1244`
- 24h: commodity avg `-0.4395` n `13`; crypto_alt avg `2.2205` n `240`; crypto_major avg `0.1746` n `8`; equity avg `3.8287` n `169`; fx avg `0.1171` n `6`; index avg `0.0643` n `27`; metal avg `-0.1098` n `21`; unknown avg `72.6179` n `1136`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1234`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1088`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1007`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0979`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0967`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0874`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0868`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0841`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0706`, n `668`, weak_sample_signal
