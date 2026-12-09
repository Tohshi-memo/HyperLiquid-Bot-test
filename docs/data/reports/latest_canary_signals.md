# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T18:52:38.326701+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `5.62` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.003` n `13`; crypto_alt avg `0.0151` n `240`; crypto_major avg `0.1913` n `8`; equity avg `-0.001` n `169`; fx avg `0.0074` n `6`; index avg `-0.0116` n `27`; metal avg `0.0064` n `21`; unknown avg `0.8579` n `1272`
- 1h: commodity avg `0.0137` n `13`; crypto_alt avg `0.3478` n `240`; crypto_major avg `0.4537` n `8`; equity avg `0.2893` n `169`; fx avg `0.0105` n `6`; index avg `0.0047` n `27`; metal avg `-0.0558` n `21`; unknown avg `1.2468` n `1260`
- 4h: commodity avg `-0.2674` n `13`; crypto_alt avg `-1.1905` n `240`; crypto_major avg `-0.9355` n `8`; equity avg `0.1511` n `169`; fx avg `-0.0105` n `6`; index avg `-0.0324` n `27`; metal avg `-0.1256` n `21`; unknown avg `1.8765` n `1250`
- 24h: commodity avg `-0.1975` n `13`; crypto_alt avg `-0.0998` n `240`; crypto_major avg `3.2205` n `8`; equity avg `1.7004` n `169`; fx avg `0.1266` n `6`; index avg `0.1002` n `27`; metal avg `0.2139` n `21`; unknown avg `1.6221` n `1077`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1285`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1176`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1075`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0988`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0979`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0821`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0806`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.078`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0747`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0743`, n `668`, weak_sample_signal
