# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T04:07:28.839441+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.09` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0113` n `13`; crypto_alt avg `-0.1927` n `240`; crypto_major avg `-0.196` n `8`; equity avg `0.1634` n `212`; fx avg `0.0` n `6`; index avg `-0.0001` n `27`; metal avg `0.0082` n `21`; unknown avg `0.0538` n `1463`
- 1h: commodity avg `-0.041` n `13`; crypto_alt avg `-0.3916` n `240`; crypto_major avg `-0.1593` n `8`; equity avg `-0.0879` n `212`; fx avg `-0.0007` n `6`; index avg `-0.0223` n `27`; metal avg `0.0042` n `21`; unknown avg `0.7853` n `1465`
- 4h: commodity avg `0.2699` n `13`; crypto_alt avg `-1.4022` n `240`; crypto_major avg `-0.4407` n `8`; equity avg `-0.0281` n `212`; fx avg `-0.0199` n `6`; index avg `-0.0181` n `27`; metal avg `-0.1157` n `21`; unknown avg `39.0831` n `1451`
- 24h: commodity avg `1.0958` n `13`; crypto_alt avg `-3.6832` n `240`; crypto_major avg `-3.0634` n `8`; equity avg `-1.1786` n `212`; fx avg `-0.0462` n `6`; index avg `-0.1917` n `27`; metal avg `-0.193` n `21`; unknown avg `1.9712` n `1121`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.1621`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1387`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1371`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1353`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1353`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1285`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1227`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1162`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1147`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1143`, n `668`, weak_sample_signal
