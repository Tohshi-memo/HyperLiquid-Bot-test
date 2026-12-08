# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T08:22:30.182062+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0071` n `13`; crypto_alt avg `-0.1518` n `240`; crypto_major avg `-0.1515` n `8`; equity avg `-0.0499` n `169`; fx avg `0.015` n `6`; index avg `0.0031` n `27`; metal avg `0.0066` n `21`; unknown avg `0.2252` n `1222`
- 1h: commodity avg `0.3591` n `13`; crypto_alt avg `0.1109` n `240`; crypto_major avg `0.1377` n `8`; equity avg `-0.3373` n `169`; fx avg `0.029` n `6`; index avg `-0.0271` n `27`; metal avg `-0.1078` n `21`; unknown avg `5.7769` n `1206`
- 4h: commodity avg `0.3794` n `13`; crypto_alt avg `0.6937` n `240`; crypto_major avg `0.2358` n `8`; equity avg `0.358` n `169`; fx avg `0.0758` n `6`; index avg `0.0762` n `27`; metal avg `-0.0249` n `21`; unknown avg `3.5167` n `1186`
- 24h: commodity avg `-0.7213` n `13`; crypto_alt avg `0.2984` n `240`; crypto_major avg `-2.8278` n `8`; equity avg `2.6784` n `169`; fx avg `0.1532` n `6`; index avg `0.0225` n `27`; metal avg `-0.2776` n `21`; unknown avg `12.9193` n `1062`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1194`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1181`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1128`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1081`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1077`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1063`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0992`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.097`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0964`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0857`, n `668`, weak_sample_signal
