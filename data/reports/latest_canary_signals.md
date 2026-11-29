# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T14:37:31.923393+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `2.895` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `2.7515` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0193` n `13`; crypto_alt avg `0.0891` n `239`; crypto_major avg `0.3697` n `8`; equity avg `0.1872` n `168`; fx avg `0.0013` n `6`; index avg `0.0093` n `27`; metal avg `0.0111` n `20`; unknown avg `-0.0828` n `1257`
- 1h: commodity avg `-0.0053` n `13`; crypto_alt avg `-0.0457` n `239`; crypto_major avg `0.3418` n `8`; equity avg `0.1884` n `168`; fx avg `0.0031` n `6`; index avg `0.0101` n `27`; metal avg `0.0498` n `20`; unknown avg `-0.0708` n `1251`
- 4h: commodity avg `-0.0195` n `13`; crypto_alt avg `2.2499` n `239`; crypto_major avg `2.8755` n `8`; equity avg `1.4313` n `168`; fx avg `0.0157` n `6`; index avg `0.156` n `27`; metal avg `0.124` n `20`; unknown avg `2.626` n `1242`
- 24h: commodity avg `0.0267` n `13`; crypto_alt avg `-0.5944` n `239`; crypto_major avg `1.0906` n `8`; equity avg `1.5761` n `168`; fx avg `0.0221` n `6`; index avg `0.1908` n `27`; metal avg `0.0347` n `20`; unknown avg `47.7796` n `1073`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1565`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1351`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1285`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1196`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.093`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.079`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0783`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.066`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0622`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0618`, n `668`, weak_sample_signal
