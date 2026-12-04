# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T01:22:48.338740+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0149` n `13`; crypto_alt avg `-0.526` n `240`; crypto_major avg `-0.8587` n `8`; equity avg `-0.54` n `169`; fx avg `0.0139` n `6`; index avg `-0.0325` n `27`; metal avg `-0.0962` n `21`; unknown avg `0.4989` n `1265`
- 1h: commodity avg `0.0583` n `13`; crypto_alt avg `-0.0441` n `240`; crypto_major avg `0.0468` n `8`; equity avg `0.4675` n `169`; fx avg `-0.0102` n `6`; index avg `0.0695` n `27`; metal avg `0.1046` n `21`; unknown avg `163.1177` n `1253`
- 4h: commodity avg `0.0416` n `13`; crypto_alt avg `-1.2014` n `240`; crypto_major avg `-0.8009` n `8`; equity avg `0.2805` n `169`; fx avg `-0.0542` n `6`; index avg `0.0126` n `27`; metal avg `0.0448` n `21`; unknown avg `182.7224` n `1239`
- 24h: commodity avg `-0.3366` n `13`; crypto_alt avg `-2.2466` n `240`; crypto_major avg `-3.7211` n `8`; equity avg `3.2276` n `169`; fx avg `-0.1411` n `6`; index avg `0.2786` n `27`; metal avg `0.5542` n `21`; unknown avg `352.5683` n `1026`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1091`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0874`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0744`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0703`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0675`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0575`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0565`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `0.0539`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.048`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0445`, n `668`, weak_sample_signal
