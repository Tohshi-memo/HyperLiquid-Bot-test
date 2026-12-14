# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T11:22:29.219690+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.061` n `13`; crypto_alt avg `-0.2765` n `240`; crypto_major avg `-0.1323` n `8`; equity avg `-0.2546` n `169`; fx avg `-0.0205` n `6`; index avg `-0.016` n `27`; metal avg `0.013` n `21`; unknown avg `0.0078` n `1279`
- 1h: commodity avg `-0.1031` n `13`; crypto_alt avg `-0.0136` n `240`; crypto_major avg `0.0734` n `8`; equity avg `0.2055` n `169`; fx avg `-0.0187` n `6`; index avg `0.0243` n `27`; metal avg `0.0803` n `21`; unknown avg `-0.3083` n `1263`
- 4h: commodity avg `0.0353` n `13`; crypto_alt avg `-0.6565` n `240`; crypto_major avg `-0.8476` n `8`; equity avg `-0.4656` n `169`; fx avg `0.0248` n `6`; index avg `-0.0554` n `27`; metal avg `-0.2897` n `21`; unknown avg `385.017` n `1063`
- 24h: commodity avg `0.1879` n `13`; crypto_alt avg `-0.6677` n `240`; crypto_major avg `-0.83` n `8`; equity avg `-0.8349` n `169`; fx avg `0.004` n `6`; index avg `-0.0634` n `27`; metal avg `-0.5953` n `21`; unknown avg `-0.0369` n `988`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.17`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1165`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.114`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1135`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1131`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1022`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1001`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0925`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0905`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0796`, n `668`, weak_sample_signal
