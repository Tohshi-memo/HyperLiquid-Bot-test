# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T22:22:37.878750+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0146` n `13`; crypto_alt avg `-0.0183` n `240`; crypto_major avg `0.0184` n `8`; equity avg `-0.07` n `169`; fx avg `-0.0072` n `6`; index avg `-0.0186` n `27`; metal avg `0.0026` n `21`; unknown avg `1.3512` n `1263`
- 1h: commodity avg `0.0265` n `13`; crypto_alt avg `-0.2837` n `240`; crypto_major avg `-0.4573` n `8`; equity avg `-0.1252` n `169`; fx avg `-0.0459` n `6`; index avg `-0.0114` n `27`; metal avg `0.0043` n `21`; unknown avg `1.4609` n `1241`
- 4h: commodity avg `0.027` n `13`; crypto_alt avg `-0.1224` n `240`; crypto_major avg `0.179` n `8`; equity avg `-0.2433` n `169`; fx avg `-0.0412` n `6`; index avg `-0.0431` n `27`; metal avg `-0.0086` n `21`; unknown avg `209.5914` n `1197`
- 24h: commodity avg `0.108` n `13`; crypto_alt avg `3.9204` n `240`; crypto_major avg `6.006` n `8`; equity avg `1.3346` n `169`; fx avg `-0.0096` n `6`; index avg `0.0824` n `27`; metal avg `0.134` n `21`; unknown avg `77.7751` n `1055`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1625`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1481`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1342`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1093`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0988`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0982`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0855`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0821`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0821`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0802`, n `668`, weak_sample_signal
