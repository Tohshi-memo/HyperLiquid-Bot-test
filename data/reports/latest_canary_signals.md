# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T16:52:27.932608+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `2.3328` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `2.2313` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0065` n `13`; crypto_alt avg `0.0896` n `239`; crypto_major avg `0.08` n `8`; equity avg `0.0563` n `168`; fx avg `0.0039` n `6`; index avg `0.0041` n `27`; metal avg `0.0028` n `20`; unknown avg `0.5138` n `1267`
- 1h: commodity avg `0.0174` n `13`; crypto_alt avg `0.2891` n `239`; crypto_major avg `0.3147` n `8`; equity avg `0.1743` n `168`; fx avg `0.0017` n `6`; index avg `0.0333` n `27`; metal avg `0.0018` n `20`; unknown avg `23.2959` n `1255`
- 4h: commodity avg `-0.0098` n `13`; crypto_alt avg `1.9239` n `239`; crypto_major avg `2.323` n `8`; equity avg `0.8976` n `168`; fx avg `0.024` n `6`; index avg `0.1011` n `27`; metal avg `0.0917` n `20`; unknown avg `3.0355` n `1237`
- 24h: commodity avg `0.08` n `13`; crypto_alt avg `0.7624` n `239`; crypto_major avg `1.6383` n `8`; equity avg `1.8489` n `168`; fx avg `0.0223` n `6`; index avg `0.2268` n `27`; metal avg `0.0566` n `20`; unknown avg `140.6704` n `1071`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1585`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1378`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1305`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1217`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0955`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0798`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0794`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0695`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0634`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0634`, n `668`, weak_sample_signal
