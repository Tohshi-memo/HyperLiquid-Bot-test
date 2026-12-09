# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T10:07:24.159078+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.69` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0487` n `13`; crypto_alt avg `0.0809` n `240`; crypto_major avg `0.316` n `8`; equity avg `0.0616` n `169`; fx avg `0.0029` n `6`; index avg `0.0027` n `27`; metal avg `0.0379` n `21`; unknown avg `0.7768` n `1258`
- 1h: commodity avg `-0.0308` n `13`; crypto_alt avg `-0.3511` n `240`; crypto_major avg `-0.1287` n `8`; equity avg `-0.3134` n `169`; fx avg `0.0118` n `6`; index avg `-0.0232` n `27`; metal avg `0.0358` n `21`; unknown avg `0.3056` n `1256`
- 4h: commodity avg `-0.1721` n `13`; crypto_alt avg `0.1806` n `240`; crypto_major avg `1.2151` n `8`; equity avg `0.0065` n `169`; fx avg `0.0624` n `6`; index avg `0.0032` n `27`; metal avg `0.2025` n `21`; unknown avg `89.4778` n `1152`
- 24h: commodity avg `-0.2844` n `13`; crypto_alt avg `-1.8474` n `240`; crypto_major avg `0.5832` n `8`; equity avg `-1.8173` n `169`; fx avg `0.1352` n `6`; index avg `-0.1196` n `27`; metal avg `-0.0983` n `21`; unknown avg `0.28` n `1078`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1746`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1065`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1039`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1033`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0916`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0859`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.085`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0807`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0788`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.067`, n `668`, weak_sample_signal
