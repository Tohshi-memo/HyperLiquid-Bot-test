# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T17:22:32.821406+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0053` n `13`; crypto_alt avg `-0.0457` n `240`; crypto_major avg `-0.39` n `8`; equity avg `-0.3172` n `169`; fx avg `-0.0169` n `6`; index avg `-0.0246` n `27`; metal avg `-0.0442` n `21`; unknown avg `0.5289` n `1275`
- 1h: commodity avg `0.0551` n `13`; crypto_alt avg `0.1088` n `240`; crypto_major avg `-0.3321` n `8`; equity avg `-0.346` n `169`; fx avg `-0.0122` n `6`; index avg `-0.0112` n `27`; metal avg `-0.0212` n `21`; unknown avg `160.4662` n `1261`
- 4h: commodity avg `-0.3633` n `13`; crypto_alt avg `-0.1573` n `240`; crypto_major avg `-0.6` n `8`; equity avg `-0.0225` n `169`; fx avg `-0.0903` n `6`; index avg `0.1272` n `27`; metal avg `-0.2048` n `21`; unknown avg `5.7326` n `1249`
- 24h: commodity avg `-1.3618` n `13`; crypto_alt avg `-0.7794` n `240`; crypto_major avg `-2.687` n `8`; equity avg `-1.0128` n `169`; fx avg `-0.1551` n `6`; index avg `-0.0671` n `27`; metal avg `-0.3186` n `21`; unknown avg `8.4444` n `1000`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1859`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1218`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1167`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1124`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1093`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1078`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1023`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0926`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.084`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0838`, n `668`, weak_sample_signal
