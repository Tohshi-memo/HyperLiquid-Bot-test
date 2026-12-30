# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T11:52:30.357307+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0339` n `13`; crypto_alt avg `-0.1012` n `240`; crypto_major avg `-0.1999` n `8`; equity avg `0.0343` n `206`; fx avg `0.017` n `6`; index avg `0.005` n `27`; metal avg `-0.033` n `21`; unknown avg `1.0867` n `1508`
- 1h: commodity avg `-0.0436` n `13`; crypto_alt avg `0.2049` n `240`; crypto_major avg `0.1509` n `8`; equity avg `0.1121` n `206`; fx avg `-0.0071` n `6`; index avg `0.0102` n `27`; metal avg `-0.1162` n `21`; unknown avg `-0.3568` n `1482`
- 4h: commodity avg `-0.2603` n `13`; crypto_alt avg `0.6336` n `240`; crypto_major avg `0.3999` n `8`; equity avg `0.2246` n `206`; fx avg `-0.0315` n `6`; index avg `0.0036` n `27`; metal avg `-0.2981` n `21`; unknown avg `3.1953` n `1442`
- 24h: commodity avg `-1.0065` n `13`; crypto_alt avg `1.9822` n `240`; crypto_major avg `0.4303` n `8`; equity avg `-0.6141` n `206`; fx avg `-0.2368` n `6`; index avg `-0.029` n `27`; metal avg `-0.8051` n `21`; unknown avg `1.7397` n `1070`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.169`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1583`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1262`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1195`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1178`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0919`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.091`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.088`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.084`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0825`, n `668`, weak_sample_signal
