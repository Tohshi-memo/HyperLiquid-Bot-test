# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T09:07:28.374373+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.94` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0188` n `13`; crypto_alt avg `0.1642` n `240`; crypto_major avg `0.3302` n `8`; equity avg `0.1073` n `212`; fx avg `0.0049` n `6`; index avg `0.0186` n `27`; metal avg `0.0186` n `21`; unknown avg `0.7659` n `1525`
- 1h: commodity avg `0.2509` n `13`; crypto_alt avg `0.0831` n `240`; crypto_major avg `0.2211` n `8`; equity avg `-0.0446` n `212`; fx avg `-0.0076` n `6`; index avg `-0.01` n `27`; metal avg `-0.0157` n `21`; unknown avg `0.1218` n `1513`
- 4h: commodity avg `0.6228` n `13`; crypto_alt avg `-0.2673` n `240`; crypto_major avg `-0.199` n `8`; equity avg `-0.7074` n `212`; fx avg `-0.0025` n `6`; index avg `-0.1233` n `27`; metal avg `-0.0196` n `21`; unknown avg `3.467` n `1337`
- 24h: commodity avg `1.9831` n `13`; crypto_alt avg `-4.149` n `240`; crypto_major avg `-3.8114` n `8`; equity avg `-2.2906` n `212`; fx avg `-0.0262` n `6`; index avg `-0.3209` n `27`; metal avg `-0.223` n `21`; unknown avg `1.6004` n `1057`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.2551`, n `668`, moderate_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1516`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1508`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1503`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1387`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1347`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1345`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1246`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1168`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1141`, n `668`, weak_sample_signal
