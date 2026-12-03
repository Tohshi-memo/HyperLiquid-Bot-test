# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T20:52:38.428231+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 1h_crypto_metal_divergence: score `1.8953` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_crypto_equity_divergence: score `1.5268` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_index_leads_crypto: score `1.3408` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0191` n `13`; crypto_alt avg `0.4655` n `240`; crypto_major avg `0.6658` n `8`; equity avg `-0.2909` n `169`; fx avg `0.0058` n `6`; index avg `-0.0243` n `27`; metal avg `-0.0351` n `21`; unknown avg `0.509` n `1267`
- 1h: commodity avg `0.0207` n `13`; crypto_alt avg `0.9858` n `240`; crypto_major avg `1.7382` n `8`; equity avg `0.2114` n `169`; fx avg `-0.0113` n `6`; index avg `0.0199` n `27`; metal avg `-0.1571` n `21`; unknown avg `25.3341` n `1241`
- 4h: commodity avg `-0.2804` n `13`; crypto_alt avg `-1.1543` n `240`; crypto_major avg `-1.3836` n `8`; equity avg `-0.7052` n `169`; fx avg `-0.035` n `6`; index avg `-0.0428` n `27`; metal avg `-0.0277` n `21`; unknown avg `136.1977` n `1225`
- 24h: commodity avg `-0.4284` n `13`; crypto_alt avg `-3.9763` n `240`; crypto_major avg `-6.146` n `8`; equity avg `1.6453` n `169`; fx avg `-0.1926` n `6`; index avg `0.1668` n `27`; metal avg `0.37` n `21`; unknown avg `1.3272` n `1002`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0992`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0821`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0718`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0623`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0622`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0575`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0508`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0494`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `0.0455`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0444`, n `668`, weak_sample_signal
