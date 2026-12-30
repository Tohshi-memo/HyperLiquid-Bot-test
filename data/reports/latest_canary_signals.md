# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T23:52:57.559572+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `2.0236` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `1.6014` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0014` n `13`; crypto_alt avg `0.07` n `240`; crypto_major avg `-0.1278` n `8`; equity avg `-0.1223` n `206`; fx avg `0.0042` n `6`; index avg `-0.0212` n `27`; metal avg `-0.051` n `21`; unknown avg `0.302` n `1509`
- 1h: commodity avg `-0.026` n `13`; crypto_alt avg `0.3629` n `240`; crypto_major avg `0.4144` n `8`; equity avg `-0.0939` n `206`; fx avg `-0.0182` n `6`; index avg `-0.0182` n `27`; metal avg `-0.0807` n `21`; unknown avg `0.4324` n `1471`
- 4h: commodity avg `0.3238` n `13`; crypto_alt avg `1.7293` n `240`; crypto_major avg `1.9915` n `8`; equity avg `0.3901` n `206`; fx avg `-0.0068` n `6`; index avg `0.0082` n `27`; metal avg `-0.0321` n `21`; unknown avg `3.6306` n `1193`
- 24h: commodity avg `-0.4495` n `13`; crypto_alt avg `2.4805` n `240`; crypto_major avg `1.8836` n `8`; equity avg `-0.6051` n `206`; fx avg `-0.0636` n `6`; index avg `-0.1156` n `27`; metal avg `-0.2608` n `21`; unknown avg `2.7663` n `1148`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1861`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1752`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1437`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.136`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1349`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1299`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.111`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1089`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.1042`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.095`, n `668`, weak_sample_signal
