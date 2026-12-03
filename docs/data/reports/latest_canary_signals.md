# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T23:37:32.437358+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `3.2628` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `2.9014` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `2.2927` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- polymarket_volume_spike: score `2.04` - Polymarket crypto volume is unusually high.
- 1h_index_leads_crypto: score `1.5172` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0152` n `13`; crypto_alt avg `-0.0651` n `240`; crypto_major avg `-0.0324` n `8`; equity avg `0.0055` n `169`; fx avg `-0.0104` n `6`; index avg `-0.0132` n `27`; metal avg `-0.0494` n `21`; unknown avg `1.6848` n `1267`
- 1h: commodity avg `0.0106` n `13`; crypto_alt avg `-1.4579` n `240`; crypto_major avg `-1.5587` n `8`; equity avg `-0.263` n `169`; fx avg `-0.004` n `6`; index avg `-0.0415` n `27`; metal avg `-0.1322` n `21`; unknown avg `20.7655` n `1257`
- 4h: commodity avg `0.0578` n `13`; crypto_alt avg `2.1333` n `240`; crypto_major avg `2.9592` n `8`; equity avg `0.6665` n `169`; fx avg `0.0028` n `6`; index avg `0.0548` n `27`; metal avg `-0.3036` n `21`; unknown avg `31.8015` n `1223`
- 24h: commodity avg `-0.4201` n `13`; crypto_alt avg `-1.9202` n `240`; crypto_major avg `-3.5814` n `8`; equity avg `3.6099` n `169`; fx avg `-0.1587` n `6`; index avg `0.3374` n `27`; metal avg `0.3847` n `21`; unknown avg `207.2187` n `1024`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1026`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1013`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0833`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0711`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0706`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0667`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0665`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0604`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0577`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0523`, n `668`, weak_sample_signal
