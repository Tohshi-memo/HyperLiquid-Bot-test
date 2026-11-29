# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T19:07:26.579120+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0223` n `13`; crypto_alt avg `-0.0605` n `239`; crypto_major avg `-0.0016` n `8`; equity avg `-0.0019` n `168`; fx avg `-0.0192` n `6`; index avg `-0.0451` n `27`; metal avg `0.0071` n `20`; unknown avg `34.4514` n `1253`
- 1h: commodity avg `0.0392` n `13`; crypto_alt avg `0.4479` n `239`; crypto_major avg `0.6073` n `8`; equity avg `0.1787` n `168`; fx avg `-0.0258` n `6`; index avg `-0.0022` n `27`; metal avg `0.0243` n `20`; unknown avg `1.4185` n `1253`
- 4h: commodity avg `0.0939` n `13`; crypto_alt avg `0.9351` n `239`; crypto_major avg `0.9781` n `8`; equity avg `0.3719` n `168`; fx avg `-0.0232` n `6`; index avg `0.0088` n `27`; metal avg `0.0322` n `20`; unknown avg `21.0902` n `1219`
- 24h: commodity avg `0.0518` n `13`; crypto_alt avg `1.2777` n `239`; crypto_major avg `2.2444` n `8`; equity avg `1.9251` n `168`; fx avg `-0.0186` n `6`; index avg `0.192` n `27`; metal avg `0.0878` n `20`; unknown avg `48.9516` n `1038`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1646`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1547`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1366`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1355`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0939`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0917`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0757`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0663`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0638`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0604`, n `668`, weak_sample_signal
