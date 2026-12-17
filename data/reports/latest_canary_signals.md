# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T06:37:27.379240+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.1288` n `13`; crypto_alt avg `0.1671` n `240`; crypto_major avg `0.1455` n `8`; equity avg `0.0971` n `170`; fx avg `-0.0176` n `6`; index avg `0.0129` n `27`; metal avg `0.0488` n `21`; unknown avg `0.1827` n `1276`
- 1h: commodity avg `-0.1556` n `13`; crypto_alt avg `-0.037` n `240`; crypto_major avg `0.2107` n `8`; equity avg `0.2537` n `170`; fx avg `-0.0317` n `6`; index avg `0.0323` n `27`; metal avg `0.12` n `21`; unknown avg `-0.0888` n `1242`
- 4h: commodity avg `-0.0478` n `13`; crypto_alt avg `0.7926` n `240`; crypto_major avg `0.435` n `8`; equity avg `0.3822` n `170`; fx avg `-0.0539` n `6`; index avg `0.0116` n `27`; metal avg `0.1979` n `21`; unknown avg `0.16` n `1210`
- 24h: commodity avg `0.8901` n `13`; crypto_alt avg `1.8952` n `240`; crypto_major avg `1.3434` n `8`; equity avg `3.4596` n `170`; fx avg `-0.1969` n `6`; index avg `0.3049` n `27`; metal avg `0.3677` n `21`; unknown avg `1.9561` n `1077`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1802`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0946`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0754`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.069`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0661`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0574`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0455`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0414`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0312`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `0.0301`, n `668`, weak_sample_signal
