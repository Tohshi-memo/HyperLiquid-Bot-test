# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T18:07:30.934432+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0612` n `13`; crypto_alt avg `-0.0879` n `240`; crypto_major avg `-0.0615` n `8`; equity avg `-0.2515` n `169`; fx avg `0.0079` n `6`; index avg `-0.0234` n `27`; metal avg `-0.0544` n `21`; unknown avg `0.8687` n `1256`
- 1h: commodity avg `0.1341` n `13`; crypto_alt avg `-0.0627` n `240`; crypto_major avg `-0.1652` n `8`; equity avg `-0.6858` n `169`; fx avg `-0.0146` n `6`; index avg `-0.0638` n `27`; metal avg `-0.1263` n `21`; unknown avg `0.2902` n `1260`
- 4h: commodity avg `0.0136` n `13`; crypto_alt avg `-0.8686` n `240`; crypto_major avg `-1.1508` n `8`; equity avg `-1.9436` n `169`; fx avg `0.0088` n `6`; index avg `-0.2502` n `27`; metal avg `-0.5159` n `21`; unknown avg `0.613` n `1248`
- 24h: commodity avg `0.1453` n `13`; crypto_alt avg `-0.6172` n `240`; crypto_major avg `-3.0146` n `8`; equity avg `-2.1351` n `169`; fx avg `-0.0718` n `6`; index avg `-0.3106` n `27`; metal avg `-0.644` n `21`; unknown avg `76.2788` n `1072`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1644`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1369`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1234`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0939`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0823`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0714`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0639`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0633`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0631`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0544`, n `668`, weak_sample_signal
