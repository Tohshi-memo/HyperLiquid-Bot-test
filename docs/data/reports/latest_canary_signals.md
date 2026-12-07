# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T00:07:32.398543+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0007` n `13`; crypto_alt avg `0.1361` n `240`; crypto_major avg `0.1115` n `8`; equity avg `-0.2716` n `169`; fx avg `0.002` n `6`; index avg `-0.0208` n `27`; metal avg `0.0947` n `21`; unknown avg `149.7067` n `1237`
- 1h: commodity avg `0.0378` n `13`; crypto_alt avg `0.2359` n `240`; crypto_major avg `0.2559` n `8`; equity avg `0.0193` n `169`; fx avg `0.0061` n `6`; index avg `0.0428` n `27`; metal avg `0.2927` n `21`; unknown avg `172.8855` n `1231`
- 4h: commodity avg `-0.1152` n `13`; crypto_alt avg `-0.238` n `240`; crypto_major avg `-0.6556` n `8`; equity avg `-0.7438` n `169`; fx avg `-0.0749` n `6`; index avg `-0.0369` n `27`; metal avg `0.2658` n `21`; unknown avg `1.7802` n `1201`
- 24h: commodity avg `-0.048` n `13`; crypto_alt avg `4.0564` n `240`; crypto_major avg `6.4597` n `8`; equity avg `1.5101` n `169`; fx avg `-0.0276` n `6`; index avg `0.2751` n `27`; metal avg `0.455` n `21`; unknown avg `82.5586` n `1037`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1773`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1545`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1468`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.114`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.105`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0988`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0982`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0944`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0933`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0823`, n `668`, weak_sample_signal
