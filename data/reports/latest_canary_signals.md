# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T01:22:24.805020+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.92` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0159` n `13`; crypto_alt avg `-0.1461` n `240`; crypto_major avg `-0.0075` n `8`; equity avg `-0.1281` n `169`; fx avg `-0.0139` n `6`; index avg `-0.0167` n `27`; metal avg `0.1229` n `21`; unknown avg `0.0519` n `1272`
- 1h: commodity avg `-0.0314` n `13`; crypto_alt avg `-0.5707` n `240`; crypto_major avg `-0.3063` n `8`; equity avg `-0.3701` n `169`; fx avg `-0.0549` n `6`; index avg `-0.0425` n `27`; metal avg `-0.0974` n `21`; unknown avg `-0.1227` n `1258`
- 4h: commodity avg `-0.1` n `13`; crypto_alt avg `-0.5718` n `240`; crypto_major avg `-0.4018` n `8`; equity avg `-0.6899` n `169`; fx avg `0.0027` n `6`; index avg `-0.0638` n `27`; metal avg `-0.0869` n `21`; unknown avg `67.0601` n `1184`
- 24h: commodity avg `0.2551` n `13`; crypto_alt avg `0.4864` n `240`; crypto_major avg `0.7352` n `8`; equity avg `0.0614` n `169`; fx avg `0.1326` n `6`; index avg `0.1203` n `27`; metal avg `-0.4186` n `21`; unknown avg `1.0818` n `1080`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1576`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1483`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1114`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0979`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0965`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.09`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0883`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0877`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0831`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0797`, n `668`, weak_sample_signal
