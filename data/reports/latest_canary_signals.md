# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T05:22:27.595937+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.026` n `13`; crypto_alt avg `-0.1401` n `240`; crypto_major avg `-0.0936` n `8`; equity avg `-0.0778` n `169`; fx avg `-0.0006` n `6`; index avg `-0.006` n `27`; metal avg `-0.009` n `21`; unknown avg `0.3767` n `1277`
- 1h: commodity avg `0.0108` n `13`; crypto_alt avg `0.0202` n `240`; crypto_major avg `0.2792` n `8`; equity avg `-0.0061` n `169`; fx avg `0.0` n `6`; index avg `-0.0052` n `27`; metal avg `-0.0083` n `21`; unknown avg `-0.1409` n `1261`
- 4h: commodity avg `-0.084` n `13`; crypto_alt avg `0.2672` n `240`; crypto_major avg `0.3965` n `8`; equity avg `0.0135` n `169`; fx avg `0.0027` n `6`; index avg `-0.0127` n `27`; metal avg `-0.0037` n `21`; unknown avg `-0.2412` n `1241`
- 24h: commodity avg `-1.0116` n `13`; crypto_alt avg `1.2348` n `240`; crypto_major avg `0.9205` n `8`; equity avg `2.0177` n `169`; fx avg `-0.0846` n `6`; index avg `0.2626` n `27`; metal avg `0.6316` n `21`; unknown avg `479.7267` n `950`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1715`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1162`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1117`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1095`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1092`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.109`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0953`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0931`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0924`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0909`, n `668`, weak_sample_signal
