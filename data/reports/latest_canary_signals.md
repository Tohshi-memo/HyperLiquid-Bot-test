# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T05:22:32.047396+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.14` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0396` n `13`; crypto_alt avg `-0.0079` n `240`; crypto_major avg `-0.0564` n `8`; equity avg `0.0336` n `212`; fx avg `0.0002` n `6`; index avg `0.0006` n `27`; metal avg `-0.001` n `21`; unknown avg `4.3971` n `1501`
- 1h: commodity avg `0.1167` n `13`; crypto_alt avg `-0.1379` n `240`; crypto_major avg `-0.3598` n `8`; equity avg `-0.3443` n `212`; fx avg `0.0064` n `6`; index avg `-0.0006` n `27`; metal avg `-0.0135` n `21`; unknown avg `11.9796` n `1475`
- 4h: commodity avg `0.3854` n `13`; crypto_alt avg `-0.2323` n `240`; crypto_major avg `-0.0813` n `8`; equity avg `-0.2517` n `212`; fx avg `0.0074` n `6`; index avg `0.0039` n `27`; metal avg `-0.0153` n `21`; unknown avg `39.4701` n `1451`
- 24h: commodity avg `1.4006` n `13`; crypto_alt avg `-3.5359` n `240`; crypto_major avg `-3.2281` n `8`; equity avg `-1.5687` n `212`; fx avg `-0.0287` n `6`; index avg `-0.1994` n `27`; metal avg `-0.2004` n `21`; unknown avg `1.828` n `1115`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.1966`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1532`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1462`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1457`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1358`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1316`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1254`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1226`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1212`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1162`, n `668`, weak_sample_signal
