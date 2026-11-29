# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T16:37:24.554339+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `2.3975` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `2.275` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0151` n `13`; crypto_alt avg `0.0455` n `239`; crypto_major avg `0.0986` n `8`; equity avg `0.0039` n `168`; fx avg `-0.0005` n `6`; index avg `0.0043` n `27`; metal avg `-0.0005` n `20`; unknown avg `3.6464` n `1267`
- 1h: commodity avg `0.0041` n `13`; crypto_alt avg `0.1891` n `239`; crypto_major avg `0.2198` n `8`; equity avg `0.1106` n `168`; fx avg `0.0015` n `6`; index avg `0.0402` n `27`; metal avg `-0.0023` n `20`; unknown avg `21.0768` n `1257`
- 4h: commodity avg `-0.018` n `13`; crypto_alt avg `1.8741` n `239`; crypto_major avg `2.3795` n `8`; equity avg `1.0085` n `168`; fx avg `0.0242` n `6`; index avg `0.1118` n `27`; metal avg `0.1045` n `20`; unknown avg `2.7503` n `1238`
- 24h: commodity avg `0.0659` n `13`; crypto_alt avg `0.6906` n `239`; crypto_major avg `1.7378` n `8`; equity avg `1.8547` n `168`; fx avg `0.0078` n `6`; index avg `0.2254` n `27`; metal avg `0.0686` n `20`; unknown avg `96.2675` n `1071`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1579`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1365`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1298`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1201`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0954`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0796`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0787`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0694`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0634`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0632`, n `668`, weak_sample_signal
