# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T16:22:24.875222+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `2.2844` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `2.1344` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0138` n `13`; crypto_alt avg `0.0581` n `239`; crypto_major avg `0.0928` n `8`; equity avg `0.1473` n `168`; fx avg `0.0025` n `6`; index avg `0.024` n `27`; metal avg `-0.0022` n `20`; unknown avg `3.3416` n `1265`
- 1h: commodity avg `-0.0041` n `13`; crypto_alt avg `0.1183` n `239`; crypto_major avg `0.0977` n `8`; equity avg `0.1867` n `168`; fx avg `0.0027` n `6`; index avg `0.0525` n `27`; metal avg `-0.0067` n `20`; unknown avg `22.5881` n `1255`
- 4h: commodity avg `-0.0487` n `13`; crypto_alt avg `1.8127` n `239`; crypto_major avg `2.2357` n `8`; equity avg `0.992` n `168`; fx avg `0.0196` n `6`; index avg `0.1097` n `27`; metal avg `0.1013` n `20`; unknown avg `6.3033` n `1236`
- 24h: commodity avg `0.0479` n `13`; crypto_alt avg `0.6594` n `239`; crypto_major avg `1.5714` n `8`; equity avg `1.8468` n `168`; fx avg `0.0184` n `6`; index avg `0.2212` n `27`; metal avg `0.0648` n `20`; unknown avg `114.2595` n `1071`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.157`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1343`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1289`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1176`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0954`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0797`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0769`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0692`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0635`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0629`, n `668`, weak_sample_signal
