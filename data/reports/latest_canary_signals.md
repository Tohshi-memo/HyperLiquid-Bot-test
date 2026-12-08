# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T08:07:33.733297+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0583` n `13`; crypto_alt avg `0.0548` n `240`; crypto_major avg `-0.0806` n `8`; equity avg `-0.3042` n `169`; fx avg `0.0065` n `6`; index avg `-0.027` n `27`; metal avg `-0.0475` n `21`; unknown avg `0.9566` n `1220`
- 1h: commodity avg `0.3327` n `13`; crypto_alt avg `-0.0632` n `240`; crypto_major avg `-0.2251` n `8`; equity avg `-0.2754` n `169`; fx avg `0.0062` n `6`; index avg `-0.0272` n `27`; metal avg `-0.1139` n `21`; unknown avg `5.7859` n `1220`
- 4h: commodity avg `0.3519` n `13`; crypto_alt avg `0.9326` n `240`; crypto_major avg `0.5175` n `8`; equity avg `0.4102` n `169`; fx avg `0.0454` n `6`; index avg `0.0746` n `27`; metal avg `-0.0951` n `21`; unknown avg `1.1361` n `1188`
- 24h: commodity avg `-0.7195` n `13`; crypto_alt avg `0.6031` n `240`; crypto_major avg `-2.4832` n `8`; equity avg `2.732` n `169`; fx avg `0.1461` n `6`; index avg `0.0156` n `27`; metal avg `-0.2508` n `21`; unknown avg `355.8574` n `1004`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.12`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1199`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1176`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1093`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1076`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1049`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0997`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0961`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0958`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0838`, n `668`, weak_sample_signal
