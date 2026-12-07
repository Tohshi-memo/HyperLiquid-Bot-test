# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T16:22:30.296649+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0505` n `13`; crypto_alt avg `-0.1608` n `240`; crypto_major avg `-0.4731` n `8`; equity avg `-0.1564` n `169`; fx avg `0.0031` n `6`; index avg `-0.0117` n `27`; metal avg `-0.0119` n `21`; unknown avg `0.9452` n `1262`
- 1h: commodity avg `-0.1263` n `13`; crypto_alt avg `0.1455` n `240`; crypto_major avg `-0.0475` n `8`; equity avg `-0.7359` n `169`; fx avg `0.0017` n `6`; index avg `-0.0744` n `27`; metal avg `-0.1224` n `21`; unknown avg `0.3604` n `1248`
- 4h: commodity avg `-0.2224` n `13`; crypto_alt avg `0.0269` n `240`; crypto_major avg `-0.7216` n `8`; equity avg `-1.4836` n `169`; fx avg `0.0053` n `6`; index avg `-0.1188` n `27`; metal avg `-0.1107` n `21`; unknown avg `0.6277` n `1246`
- 24h: commodity avg `-0.4737` n `13`; crypto_alt avg `-0.312` n `240`; crypto_major avg `-1.0118` n `8`; equity avg `-3.7193` n `169`; fx avg `-0.0605` n `6`; index avg `-0.3348` n `27`; metal avg `-0.4493` n `21`; unknown avg `250.4285` n `1031`

## Correlations

- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1336`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1189`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1182`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1073`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1051`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.097`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0923`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0801`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0798`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0774`, n `668`, weak_sample_signal
