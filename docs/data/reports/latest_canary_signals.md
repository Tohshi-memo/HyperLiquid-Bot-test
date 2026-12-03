# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T23:22:38.649308+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `2.6921` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `2.4686` - Commodity perps and crypto are moving differently; check macro-linked stress.
- polymarket_volume_spike: score `2.04` - Polymarket crypto volume is unusually high.
- 4h_crypto_equity_divergence: score `1.9043` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_index_leads_crypto: score `1.3343` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0097` n `13`; crypto_alt avg `-0.4275` n `240`; crypto_major avg `-0.5053` n `8`; equity avg `-0.1389` n `169`; fx avg `-0.0016` n `6`; index avg `-0.0141` n `27`; metal avg `-0.0343` n `21`; unknown avg `0.3174` n `1265`
- 1h: commodity avg `-0.0011` n `13`; crypto_alt avg `-1.0444` n `240`; crypto_major avg `-1.3588` n `8`; equity avg `-0.2374` n `169`; fx avg `0.0034` n `6`; index avg `-0.0245` n `27`; metal avg `-0.0904` n `21`; unknown avg `179.079` n `1253`
- 4h: commodity avg `-0.0394` n `13`; crypto_alt avg `1.7461` n `240`; crypto_major avg `2.4292` n `8`; equity avg `0.5249` n `169`; fx avg `0.0006` n `6`; index avg `0.057` n `27`; metal avg `-0.2629` n `21`; unknown avg `26.799` n `1221`
- 24h: commodity avg `-0.4384` n `13`; crypto_alt avg `-1.6706` n `240`; crypto_major avg `-3.5345` n `8`; equity avg `3.5168` n `169`; fx avg `-0.1572` n `6`; index avg `0.3502` n `27`; metal avg `0.3828` n `21`; unknown avg `352.6096` n `1026`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.102`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1012`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0821`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0696`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0679`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0663`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0659`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0629`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0578`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0532`, n `668`, weak_sample_signal
