# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T18:22:30.139343+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `5.56` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0267` n `13`; crypto_alt avg `0.0073` n `240`; crypto_major avg `-0.0663` n `8`; equity avg `0.1567` n `169`; fx avg `0.0065` n `6`; index avg `0.0063` n `27`; metal avg `-0.0155` n `21`; unknown avg `-0.032` n `1274`
- 1h: commodity avg `0.0074` n `13`; crypto_alt avg `-0.1184` n `240`; crypto_major avg `0.1386` n `8`; equity avg `-0.0002` n `169`; fx avg `0.0082` n `6`; index avg `-0.0027` n `27`; metal avg `-0.0702` n `21`; unknown avg `1.0712` n `1258`
- 4h: commodity avg `-0.1237` n `13`; crypto_alt avg `0.1066` n `240`; crypto_major avg `0.7537` n `8`; equity avg `1.3949` n `169`; fx avg `-0.0309` n `6`; index avg `0.0687` n `27`; metal avg `-0.0461` n `21`; unknown avg `2.2698` n `1242`
- 24h: commodity avg `-0.2218` n `13`; crypto_alt avg `-0.4214` n `240`; crypto_major avg `3.2645` n `8`; equity avg `1.6417` n `169`; fx avg `0.1114` n `6`; index avg `0.1128` n `27`; metal avg `0.1721` n `21`; unknown avg `1.0189` n `1077`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1256`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1129`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1059`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0991`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0987`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0821`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0783`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0758`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0683`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0619`, n `668`, weak_sample_signal
