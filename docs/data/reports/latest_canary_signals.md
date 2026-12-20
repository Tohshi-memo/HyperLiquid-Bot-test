# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T21:22:32.467735+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0083` n `13`; crypto_alt avg `-0.0936` n `240`; crypto_major avg `-0.0656` n `8`; equity avg `-0.0151` n `170`; fx avg `-0.0017` n `6`; index avg `-0.0045` n `27`; metal avg `-0.0068` n `21`; unknown avg `9.7318` n `1289`
- 1h: commodity avg `0.0041` n `13`; crypto_alt avg `-0.6545` n `240`; crypto_major avg `-0.4948` n `8`; equity avg `-0.1518` n `170`; fx avg `-0.0142` n `6`; index avg `-0.0143` n `27`; metal avg `-0.0163` n `21`; unknown avg `0.9712` n `1137`
- 4h: commodity avg `-0.0519` n `13`; crypto_alt avg `-0.3657` n `240`; crypto_major avg `0.0618` n `8`; equity avg `0.0557` n `170`; fx avg `-0.0052` n `6`; index avg `0.0023` n `27`; metal avg `-0.0005` n `21`; unknown avg `0.5701` n `1113`
- 24h: commodity avg `-0.0093` n `13`; crypto_alt avg `-1.3462` n `240`; crypto_major avg `-0.5585` n `8`; equity avg `-0.4007` n `170`; fx avg `-0.0102` n `6`; index avg `-0.0202` n `27`; metal avg `-0.018` n `21`; unknown avg `-0.2717` n `1034`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0823`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0747`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0736`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0693`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0645`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0596`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0591`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0555`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0551`, n `668`, weak_sample_signal
- news_risk_score -> unknown_forward_1h_return_pct: corr `0.0548`, n `668`, weak_sample_signal
