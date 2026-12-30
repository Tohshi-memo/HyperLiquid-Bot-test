# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T20:52:29.769274+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0914` n `13`; crypto_alt avg `-0.1783` n `240`; crypto_major avg `-0.1624` n `8`; equity avg `-0.0185` n `206`; fx avg `-0.0029` n `6`; index avg `0.004` n `27`; metal avg `-0.0239` n `21`; unknown avg `3.1687` n `1481`
- 1h: commodity avg `0.2069` n `13`; crypto_alt avg `0.0204` n `240`; crypto_major avg `-0.1004` n `8`; equity avg `0.3284` n `206`; fx avg `-0.0143` n `6`; index avg `0.0399` n `27`; metal avg `0.0086` n `21`; unknown avg `7.0525` n `1435`
- 4h: commodity avg `0.1096` n `13`; crypto_alt avg `-1.0544` n `240`; crypto_major avg `-0.904` n `8`; equity avg `-0.2515` n `206`; fx avg `-0.0257` n `6`; index avg `-0.0245` n `27`; metal avg `0.0128` n `21`; unknown avg `6.8437` n `1435`
- 24h: commodity avg `-0.5939` n `13`; crypto_alt avg `1.2514` n `240`; crypto_major avg `0.0056` n `8`; equity avg `-0.6982` n `206`; fx avg `-0.0878` n `6`; index avg `-0.0891` n `27`; metal avg `-0.2207` n `21`; unknown avg `3.0311` n `1164`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1954`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1809`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1362`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1362`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1293`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1186`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.113`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1029`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `-0.0981`, n `668`, weak_sample_signal
