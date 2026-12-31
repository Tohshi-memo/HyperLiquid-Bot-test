# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T05:52:30.622196+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.01` n `13`; crypto_alt avg `-0.0169` n `240`; crypto_major avg `-0.1489` n `8`; equity avg `0.0303` n `206`; fx avg `-0.0129` n `6`; index avg `0.0031` n `27`; metal avg `0.0889` n `21`; unknown avg `45.2117` n `1511`
- 1h: commodity avg `-0.0023` n `13`; crypto_alt avg `-0.326` n `240`; crypto_major avg `-0.1968` n `8`; equity avg `-0.0588` n `206`; fx avg `-0.0334` n `6`; index avg `-0.0153` n `27`; metal avg `-0.1501` n `21`; unknown avg `5.6928` n `1481`
- 4h: commodity avg `0.1799` n `13`; crypto_alt avg `0.5598` n `240`; crypto_major avg `0.745` n `8`; equity avg `0.1359` n `206`; fx avg `-0.0807` n `6`; index avg `0.0228` n `27`; metal avg `1.2249` n `21`; unknown avg `1.4047` n `1459`
- 24h: commodity avg `0.1665` n `13`; crypto_alt avg `3.0706` n `240`; crypto_major avg `3.3498` n `8`; equity avg `-0.7278` n `206`; fx avg `-0.1896` n `6`; index avg `-0.1597` n `27`; metal avg `0.9324` n `21`; unknown avg `160.0682` n `1098`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1747`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1676`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1391`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.133`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1168`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1139`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.1091`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1078`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1076`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1052`, n `668`, weak_sample_signal
