# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T17:37:24.356282+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0228` n `13`; crypto_alt avg `-0.1075` n `240`; crypto_major avg `-0.0018` n `8`; equity avg `0.0087` n `169`; fx avg `0.0109` n `6`; index avg `-0.0007` n `27`; metal avg `0.0016` n `21`; unknown avg `0.2936` n `1263`
- 1h: commodity avg `-0.0413` n `13`; crypto_alt avg `-1.0987` n `240`; crypto_major avg `-0.8519` n `8`; equity avg `-0.0505` n `169`; fx avg `0.0117` n `6`; index avg `-0.0164` n `27`; metal avg `0.0037` n `21`; unknown avg `0.0618` n `1229`
- 4h: commodity avg `-0.0369` n `13`; crypto_alt avg `0.5631` n `240`; crypto_major avg `1.2633` n `8`; equity avg `0.8968` n `169`; fx avg `0.011` n `6`; index avg `0.1206` n `27`; metal avg `0.0827` n `21`; unknown avg `542.4655` n `1215`
- 24h: commodity avg `0.1033` n `13`; crypto_alt avg `4.5667` n `240`; crypto_major avg `5.8496` n `8`; equity avg `1.4919` n `169`; fx avg `0.0559` n `6`; index avg `0.0928` n `27`; metal avg `0.1444` n `21`; unknown avg `136.6899` n `1059`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1497`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1335`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1207`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.108`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1027`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0989`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0952`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0939`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0778`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0727`, n `668`, weak_sample_signal
