# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T01:37:27.119934+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0345` n `13`; crypto_alt avg `-0.0221` n `240`; crypto_major avg `0.1993` n `8`; equity avg `0.2901` n `206`; fx avg `0.0207` n `6`; index avg `0.0299` n `27`; metal avg `0.112` n `21`; unknown avg `4.1777` n `1510`
- 1h: commodity avg `-0.0602` n `13`; crypto_alt avg `0.0256` n `240`; crypto_major avg `0.1512` n `8`; equity avg `0.3663` n `206`; fx avg `0.0133` n `6`; index avg `0.0325` n `27`; metal avg `0.0143` n `21`; unknown avg `1.3434` n `1484`
- 4h: commodity avg `-0.0524` n `13`; crypto_alt avg `0.3791` n `240`; crypto_major avg `0.5317` n `8`; equity avg `0.2719` n `206`; fx avg `0.0453` n `6`; index avg `0.0601` n `27`; metal avg `-0.0051` n `21`; unknown avg `0.2171` n `1412`
- 24h: commodity avg `-0.4785` n `13`; crypto_alt avg `-0.2527` n `240`; crypto_major avg `-1.8843` n `8`; equity avg `-1.0435` n `206`; fx avg `-0.1228` n `6`; index avg `-0.0418` n `27`; metal avg `-0.4963` n `21`; unknown avg `1.0213` n `1094`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1609`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.139`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1336`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1177`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.101`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.094`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0909`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.086`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0833`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0829`, n `668`, weak_sample_signal
