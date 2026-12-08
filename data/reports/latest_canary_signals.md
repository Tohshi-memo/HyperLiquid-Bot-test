# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T11:37:40.738292+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.021` n `13`; crypto_alt avg `-0.1124` n `240`; crypto_major avg `0.0602` n `8`; equity avg `0.1321` n `169`; fx avg `-0.0157` n `6`; index avg `0.0254` n `27`; metal avg `-0.0251` n `21`; unknown avg `0.6739` n `1270`
- 1h: commodity avg `0.0156` n `13`; crypto_alt avg `0.0948` n `240`; crypto_major avg `0.6341` n `8`; equity avg `0.2865` n `169`; fx avg `-0.0178` n `6`; index avg `0.0386` n `27`; metal avg `-0.0587` n `21`; unknown avg `1.2943` n `1258`
- 4h: commodity avg `0.2389` n `13`; crypto_alt avg `0.8131` n `240`; crypto_major avg `1.0062` n `8`; equity avg `-0.2928` n `169`; fx avg `-0.018` n `6`; index avg `-0.0067` n `27`; metal avg `-0.1426` n `21`; unknown avg `1.6198` n `1200`
- 24h: commodity avg `-0.463` n `13`; crypto_alt avg `1.3458` n `240`; crypto_major avg `-1.2546` n `8`; equity avg `3.2629` n `169`; fx avg `0.0755` n `6`; index avg `0.0334` n `27`; metal avg `-0.1764` n `21`; unknown avg `11.7022` n `1134`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1203`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1123`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1076`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1019`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1015`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1008`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1003`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0972`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0944`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0798`, n `668`, weak_sample_signal
