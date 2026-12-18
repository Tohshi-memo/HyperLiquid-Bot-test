# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T13:37:33.870028+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.1155` n `13`; crypto_alt avg `-0.1308` n `240`; crypto_major avg `-0.3001` n `8`; equity avg `-0.1009` n `170`; fx avg `-0.0019` n `6`; index avg `-0.0075` n `27`; metal avg `-0.0754` n `21`; unknown avg `-0.0897` n `1279`
- 1h: commodity avg `0.1284` n `13`; crypto_alt avg `-0.5515` n `240`; crypto_major avg `-0.9639` n `8`; equity avg `-0.4741` n `170`; fx avg `-0.0218` n `6`; index avg `-0.0285` n `27`; metal avg `-0.0866` n `21`; unknown avg `0.1041` n `1261`
- 4h: commodity avg `0.1948` n `13`; crypto_alt avg `-0.5058` n `240`; crypto_major avg `-0.8168` n `8`; equity avg `-0.3494` n `170`; fx avg `-0.0053` n `6`; index avg `-0.0316` n `27`; metal avg `-0.0079` n `21`; unknown avg `-0.0291` n `1247`
- 24h: commodity avg `-0.0842` n `13`; crypto_alt avg `-0.2494` n `240`; crypto_major avg `-1.8603` n `8`; equity avg `1.1346` n `170`; fx avg `0.0434` n `6`; index avg `0.2231` n `27`; metal avg `-0.4173` n `21`; unknown avg `280.3051` n `1112`

## Correlations

- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1499`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1271`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1144`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1131`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0936`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0931`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0813`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0805`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.0792`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0754`, n `668`, weak_sample_signal
