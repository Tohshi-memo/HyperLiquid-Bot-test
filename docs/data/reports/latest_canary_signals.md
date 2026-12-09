# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T08:37:27.225019+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.87` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0325` n `13`; crypto_alt avg `0.2372` n `240`; crypto_major avg `0.3794` n `8`; equity avg `0.0666` n `169`; fx avg `0.0036` n `6`; index avg `0.0077` n `27`; metal avg `0.0241` n `21`; unknown avg `199.9858` n `1250`
- 1h: commodity avg `-0.0488` n `13`; crypto_alt avg `0.1207` n `240`; crypto_major avg `0.0935` n `8`; equity avg `-0.1835` n `169`; fx avg `0.0289` n `6`; index avg `-0.0322` n `27`; metal avg `-0.0249` n `21`; unknown avg `212.5927` n `1178`
- 4h: commodity avg `0.0469` n `13`; crypto_alt avg `0.5913` n `240`; crypto_major avg `1.3453` n `8`; equity avg `0.1834` n `169`; fx avg `0.0486` n `6`; index avg `-0.0039` n `27`; metal avg `-0.0443` n `21`; unknown avg `216.3691` n `1160`
- 24h: commodity avg `-0.0832` n `13`; crypto_alt avg `-0.8748` n `240`; crypto_major avg `0.9898` n `8`; equity avg `-1.9776` n `169`; fx avg `0.1034` n `6`; index avg `-0.1463` n `27`; metal avg `-0.1515` n `21`; unknown avg `0.6409` n `1082`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1689`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1129`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.103`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0986`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0949`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0903`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0864`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0819`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0807`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0803`, n `668`, weak_sample_signal
