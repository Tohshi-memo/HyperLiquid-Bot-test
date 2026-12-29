# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T07:52:34.488176+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0034` n `13`; crypto_alt avg `-0.158` n `240`; crypto_major avg `-0.307` n `8`; equity avg `-0.0692` n `206`; fx avg `-0.0172` n `6`; index avg `-0.0002` n `27`; metal avg `0.003` n `21`; unknown avg `2.1819` n `1406`
- 1h: commodity avg `-0.0159` n `13`; crypto_alt avg `-0.2571` n `240`; crypto_major avg `-0.6209` n `8`; equity avg `0.0599` n `206`; fx avg `-0.0324` n `6`; index avg `0.0011` n `27`; metal avg `0.0023` n `21`; unknown avg `0.5332` n `1382`
- 4h: commodity avg `-0.0532` n `13`; crypto_alt avg `-0.5979` n `240`; crypto_major avg `-0.915` n `8`; equity avg `-0.0378` n `206`; fx avg `-0.0705` n `6`; index avg `0.0197` n `27`; metal avg `0.0819` n `21`; unknown avg `3.1414` n `1332`
- 24h: commodity avg `-0.5359` n `13`; crypto_alt avg `1.8085` n `240`; crypto_major avg `1.1736` n `8`; equity avg `2.268` n `206`; fx avg `-0.1352` n `6`; index avg `0.2372` n `27`; metal avg `0.5119` n `21`; unknown avg `6.667` n `928`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1414`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1327`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1304`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1303`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1242`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0998`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.095`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0923`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0895`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0838`, n `668`, weak_sample_signal
