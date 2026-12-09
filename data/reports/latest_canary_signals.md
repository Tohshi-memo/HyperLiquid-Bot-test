# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T00:22:27.671847+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.07` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0318` n `13`; crypto_alt avg `0.2912` n `240`; crypto_major avg `0.2315` n `8`; equity avg `0.3374` n `169`; fx avg `0.0327` n `6`; index avg `0.0629` n `27`; metal avg `0.08` n `21`; unknown avg `78.9155` n `1266`
- 1h: commodity avg `-0.0218` n `13`; crypto_alt avg `0.0973` n `240`; crypto_major avg `-0.1426` n `8`; equity avg `-0.0251` n `169`; fx avg `0.0603` n `6`; index avg `0.0005` n `27`; metal avg `0.0294` n `21`; unknown avg `40.3341` n `1242`
- 4h: commodity avg `-0.0265` n `13`; crypto_alt avg `-0.1828` n `240`; crypto_major avg `-0.42` n `8`; equity avg `-0.4508` n `169`; fx avg `0.0472` n `6`; index avg `-0.0414` n `27`; metal avg `-0.0356` n `21`; unknown avg `0.1635` n `1145`
- 24h: commodity avg `0.278` n `13`; crypto_alt avg `0.8862` n `240`; crypto_major avg `0.574` n `8`; equity avg `0.3713` n `169`; fx avg `0.2071` n `6`; index avg `0.1554` n `27`; metal avg `-0.2618` n `21`; unknown avg `1.018` n `1078`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1579`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1377`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1094`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1007`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.093`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0889`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0869`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0868`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0863`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0789`, n `668`, weak_sample_signal
