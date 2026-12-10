# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T07:52:24.936087+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0404` n `13`; crypto_alt avg `0.0524` n `240`; crypto_major avg `0.0012` n `8`; equity avg `-0.1061` n `169`; fx avg `0.0116` n `6`; index avg `-0.0149` n `27`; metal avg `-0.0326` n `21`; unknown avg `-0.1336` n `1274`
- 1h: commodity avg `-0.1034` n `13`; crypto_alt avg `0.2055` n `240`; crypto_major avg `-0.1213` n `8`; equity avg `0.0368` n `169`; fx avg `-0.0098` n `6`; index avg `-0.0193` n `27`; metal avg `-0.0517` n `21`; unknown avg `0.1338` n `1182`
- 4h: commodity avg `-0.1323` n `13`; crypto_alt avg `0.9119` n `240`; crypto_major avg `0.0312` n `8`; equity avg `-0.1473` n `169`; fx avg `-0.0037` n `6`; index avg `-0.0343` n `27`; metal avg `-0.0809` n `21`; unknown avg `-0.1342` n `1154`
- 24h: commodity avg `-0.4596` n `13`; crypto_alt avg `1.7301` n `240`; crypto_major avg `1.2741` n `8`; equity avg `2.0412` n `169`; fx avg `0.0163` n `6`; index avg `0.1043` n `27`; metal avg `-0.1332` n `21`; unknown avg `251.676` n `996`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1367`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.116`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1052`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0963`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0916`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0897`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0885`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0667`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0596`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0586`, n `668`, weak_sample_signal
