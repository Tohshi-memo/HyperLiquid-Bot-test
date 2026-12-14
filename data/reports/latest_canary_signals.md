# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T01:22:25.518611+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0131` n `13`; crypto_alt avg `0.0861` n `240`; crypto_major avg `0.0004` n `8`; equity avg `-0.1483` n `169`; fx avg `-0.0071` n `6`; index avg `-0.0143` n `27`; metal avg `-0.0747` n `21`; unknown avg `1.0068` n `1271`
- 1h: commodity avg `0.061` n `13`; crypto_alt avg `0.1156` n `240`; crypto_major avg `-0.322` n `8`; equity avg `0.3793` n `169`; fx avg `-0.0588` n `6`; index avg `0.0597` n `27`; metal avg `-0.0897` n `21`; unknown avg `1.5204` n `1261`
- 4h: commodity avg `0.1141` n `13`; crypto_alt avg `0.0077` n `240`; crypto_major avg `-0.3836` n `8`; equity avg `0.1377` n `169`; fx avg `-0.0737` n `6`; index avg `0.0647` n `27`; metal avg `0.0069` n `21`; unknown avg `145.2154` n `1197`
- 24h: commodity avg `0.1817` n `13`; crypto_alt avg `-0.163` n `240`; crypto_major avg `0.6957` n `8`; equity avg `0.408` n `169`; fx avg `-0.0624` n `6`; index avg `0.0863` n `27`; metal avg `0.0188` n `21`; unknown avg `0.3422` n `1042`

## Correlations

- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1503`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1481`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.137`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.114`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1104`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1054`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.105`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0981`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0979`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.097`, n `668`, weak_sample_signal
