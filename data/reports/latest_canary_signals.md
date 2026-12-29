# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T22:29:33.030113+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0122` n `13`; crypto_alt avg `0.3888` n `240`; crypto_major avg `0.2727` n `8`; equity avg `0.031` n `206`; fx avg `-0.0034` n `6`; index avg `0.0042` n `27`; metal avg `0.0122` n `21`; unknown avg `0.577` n `1492`
- 1h: commodity avg `0.0272` n `13`; crypto_alt avg `0.5598` n `240`; crypto_major avg `0.5054` n `8`; equity avg `-0.0807` n `206`; fx avg `0.0108` n `6`; index avg `0.0018` n `27`; metal avg `0.0674` n `21`; unknown avg `0.1729` n `1432`
- 4h: commodity avg `-0.1086` n `13`; crypto_alt avg `0.9297` n `240`; crypto_major avg `0.8923` n `8`; equity avg `-0.3223` n `206`; fx avg `-0.0083` n `6`; index avg `-0.0165` n `27`; metal avg `-0.0142` n `21`; unknown avg `0.7434` n `1156`
- 24h: commodity avg `-0.3433` n `13`; crypto_alt avg `0.9704` n `240`; crypto_major avg `-1.0658` n `8`; equity avg `-1.1748` n `206`; fx avg `-0.2011` n `6`; index avg `-0.0998` n `27`; metal avg `-0.1839` n `21`; unknown avg `0.6811` n `1112`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1555`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.137`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1361`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1198`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1044`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.0921`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0915`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0879`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0852`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.084`, n `668`, weak_sample_signal
