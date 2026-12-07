# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T15:52:27.155367+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 1h_crypto_metal_divergence: score `1.8013` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0051` n `13`; crypto_alt avg `-0.1289` n `240`; crypto_major avg `-0.1461` n `8`; equity avg `-0.6311` n `169`; fx avg `-0.0119` n `6`; index avg `-0.0418` n `27`; metal avg `-0.0842` n `21`; unknown avg `-0.3659` n `1272`
- 1h: commodity avg `-0.0372` n `13`; crypto_alt avg `1.3348` n `240`; crypto_major avg `1.6337` n `8`; equity avg `0.3121` n `169`; fx avg `0.0313` n `6`; index avg `0.0311` n `27`; metal avg `-0.1676` n `21`; unknown avg `409.1295` n `1256`
- 4h: commodity avg `-0.1091` n `13`; crypto_alt avg `0.0322` n `240`; crypto_major avg `-0.599` n `8`; equity avg `-1.9722` n `169`; fx avg `-0.0132` n `6`; index avg `-0.1688` n `27`; metal avg `-0.1942` n `21`; unknown avg `161.2758` n `1242`
- 24h: commodity avg `-0.3472` n `13`; crypto_alt avg `0.5741` n `240`; crypto_major avg `0.4471` n `8`; equity avg `-3.3808` n `169`; fx avg `-0.0595` n `6`; index avg `-0.264` n `27`; metal avg `-0.4291` n `21`; unknown avg `-0.0316` n `1027`

## Correlations

- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1371`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1224`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1179`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1114`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1108`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0958`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0915`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0798`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0796`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0787`, n `668`, weak_sample_signal
