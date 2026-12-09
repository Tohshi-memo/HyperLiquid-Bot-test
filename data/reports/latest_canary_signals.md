# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T18:07:35.920075+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `5.58` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0341` n `13`; crypto_alt avg `0.224` n `240`; crypto_major avg `0.2842` n `8`; equity avg `-0.0419` n `169`; fx avg `-0.0067` n `6`; index avg `-0.0094` n `27`; metal avg `-0.0677` n `21`; unknown avg `2.3397` n `1264`
- 1h: commodity avg `0.1009` n `13`; crypto_alt avg `-0.4199` n `240`; crypto_major avg `-0.2138` n `8`; equity avg `-0.1506` n `169`; fx avg `0.0063` n `6`; index avg `-0.0032` n `27`; metal avg `-0.0514` n `21`; unknown avg `3.7033` n `1260`
- 4h: commodity avg `-0.1037` n `13`; crypto_alt avg `-0.0322` n `240`; crypto_major avg `0.5325` n `8`; equity avg `1.1478` n `169`; fx avg `-0.0363` n `6`; index avg `0.0646` n `27`; metal avg `-0.0015` n `21`; unknown avg `3.6419` n `1244`
- 24h: commodity avg `-0.1955` n `13`; crypto_alt avg `-0.3267` n `240`; crypto_major avg `3.1944` n `8`; equity avg `1.356` n `169`; fx avg `0.1029` n `6`; index avg `0.098` n `27`; metal avg `0.2279` n `21`; unknown avg `1.3125` n `1075`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1246`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1135`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1057`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0991`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0985`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0823`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0777`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0765`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0638`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0624`, n `668`, weak_sample_signal
