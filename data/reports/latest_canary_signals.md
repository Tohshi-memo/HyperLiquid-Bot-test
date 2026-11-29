# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T17:07:56.310654+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `2.0906` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `2.0156` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0057` n `13`; crypto_alt avg `0.1127` n `239`; crypto_major avg `0.0072` n `8`; equity avg `0.0279` n `168`; fx avg `-0.0025` n `6`; index avg `-0.0061` n `27`; metal avg `0.0016` n `20`; unknown avg `0.3654` n `1221`
- 1h: commodity avg `0.002` n `13`; crypto_alt avg `0.3058` n `239`; crypto_major avg `0.279` n `8`; equity avg `0.2357` n `168`; fx avg `0.0034` n `6`; index avg `0.0263` n `27`; metal avg `0.0017` n `20`; unknown avg `0.8338` n `1227`
- 4h: commodity avg `0.0244` n `13`; crypto_alt avg `1.6743` n `239`; crypto_major avg `2.115` n `8`; equity avg `0.9382` n `168`; fx avg `0.0233` n `6`; index avg `0.0937` n `27`; metal avg `0.0994` n `20`; unknown avg `1.7357` n `1207`
- 24h: commodity avg `0.075` n `13`; crypto_alt avg `0.5689` n `239`; crypto_major avg `1.4045` n `8`; equity avg `1.8593` n `168`; fx avg `0.0133` n `6`; index avg `0.223` n `27`; metal avg `0.0572` n `20`; unknown avg `1.1443` n `1039`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1591`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1393`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1312`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1235`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0954`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0809`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0789`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0696`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0634`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0629`, n `668`, weak_sample_signal
