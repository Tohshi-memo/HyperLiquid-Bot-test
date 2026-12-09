# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T18:37:28.889878+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `5.56` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0094` n `13`; crypto_alt avg `0.1017` n `240`; crypto_major avg `0.0438` n `8`; equity avg `0.1753` n `169`; fx avg `0.0033` n `6`; index avg `0.0195` n `27`; metal avg `0.0211` n `21`; unknown avg `1.1668` n `1270`
- 1h: commodity avg `0.0433` n `13`; crypto_alt avg `0.3265` n `240`; crypto_major avg `0.4363` n `8`; equity avg `0.4573` n `169`; fx avg `0.0051` n `6`; index avg `0.0315` n `27`; metal avg `-0.0328` n `21`; unknown avg `1.5594` n `1262`
- 4h: commodity avg `-0.2693` n `13`; crypto_alt avg `-0.0792` n `240`; crypto_major avg `0.5241` n `8`; equity avg `0.2025` n `169`; fx avg `-0.0338` n `6`; index avg `-0.0161` n `27`; metal avg `-0.0511` n `21`; unknown avg `1.8605` n `1246`
- 24h: commodity avg `-0.158` n `13`; crypto_alt avg `-0.1234` n `240`; crypto_major avg `3.1544` n `8`; equity avg `1.8488` n `169`; fx avg `0.116` n `6`; index avg `0.1404` n `27`; metal avg `0.2188` n `21`; unknown avg `1.2976` n `1075`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1271`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1148`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1068`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.099`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0968`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0807`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0797`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0754`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0741`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0703`, n `668`, weak_sample_signal
