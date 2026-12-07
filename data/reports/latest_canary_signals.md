# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T19:07:25.765017+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0075` n `13`; crypto_alt avg `-0.0431` n `240`; crypto_major avg `-0.2005` n `8`; equity avg `-0.0118` n `169`; fx avg `0.0009` n `6`; index avg `0.0026` n `27`; metal avg `0.0186` n `21`; unknown avg `3.7177` n `1254`
- 1h: commodity avg `-0.0426` n `13`; crypto_alt avg `0.0386` n `240`; crypto_major avg `-0.3009` n `8`; equity avg `0.1766` n `169`; fx avg `0.0086` n `6`; index avg `0.021` n `27`; metal avg `0.1094` n `21`; unknown avg `7.2501` n `1256`
- 4h: commodity avg `-0.3618` n `13`; crypto_alt avg `0.0601` n `240`; crypto_major avg `-0.3898` n `8`; equity avg `-0.5454` n `169`; fx avg `0.0408` n `6`; index avg `-0.0519` n `27`; metal avg `-0.1424` n `21`; unknown avg `1.1831` n `1242`
- 24h: commodity avg `-0.6974` n `13`; crypto_alt avg `0.7968` n `240`; crypto_major avg `-0.6071` n `8`; equity avg `-3.7465` n `169`; fx avg `-0.0673` n `6`; index avg `-0.3154` n `27`; metal avg `-0.449` n `21`; unknown avg `242.4317` n `1031`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.143`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1198`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1148`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1104`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.1008`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0987`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0984`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0876`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0851`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0829`, n `668`, weak_sample_signal
