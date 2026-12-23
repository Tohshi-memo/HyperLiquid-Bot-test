# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T07:52:36.544981+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0779` n `13`; crypto_alt avg `0.2415` n `240`; crypto_major avg `0.33` n `8`; equity avg `0.1123` n `188`; fx avg `-0.0145` n `6`; index avg `0.0158` n `27`; metal avg `0.06` n `21`; unknown avg `1.7738` n `1374`
- 1h: commodity avg `-0.2153` n `13`; crypto_alt avg `0.457` n `240`; crypto_major avg `0.4538` n `8`; equity avg `0.7804` n `188`; fx avg `0.0183` n `6`; index avg `0.0865` n `27`; metal avg `0.1829` n `21`; unknown avg `1.6613` n `1346`
- 4h: commodity avg `-0.3225` n `13`; crypto_alt avg `0.5411` n `240`; crypto_major avg `0.663` n `8`; equity avg `0.7389` n `188`; fx avg `0.0002` n `6`; index avg `0.071` n `27`; metal avg `0.1068` n `21`; unknown avg `1.5079` n `1312`
- 24h: commodity avg `-0.0391` n `13`; crypto_alt avg `2.454` n `240`; crypto_major avg `3.9747` n `8`; equity avg `-0.1072` n `188`; fx avg `0.0225` n `6`; index avg `0.0457` n `27`; metal avg `0.1275` n `21`; unknown avg `4.5685` n `1016`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1486`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1039`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0826`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0813`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0765`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0715`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0663`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0634`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0616`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0559`, n `668`, weak_sample_signal
