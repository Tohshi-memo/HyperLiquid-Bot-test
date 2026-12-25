# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T21:52:28.241528+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0023` n `13`; crypto_alt avg `0.0937` n `240`; crypto_major avg `-0.0125` n `8`; equity avg `0.0325` n `198`; fx avg `-0.0013` n `6`; index avg `0.0013` n `27`; metal avg `0.0056` n `21`; unknown avg `0.1662` n `1374`
- 1h: commodity avg `0.001` n `13`; crypto_alt avg `0.4936` n `240`; crypto_major avg `0.5689` n `8`; equity avg `0.1051` n `198`; fx avg `0.0142` n `6`; index avg `0.0027` n `27`; metal avg `0.0137` n `21`; unknown avg `82.2163` n `1210`
- 4h: commodity avg `-0.0272` n `13`; crypto_alt avg `0.7345` n `240`; crypto_major avg `0.8203` n `8`; equity avg `0.1123` n `198`; fx avg `0.0077` n `6`; index avg `0.0136` n `27`; metal avg `0.0102` n `21`; unknown avg `94.8178` n `1194`
- 24h: commodity avg `0.1254` n `13`; crypto_alt avg `0.691` n `240`; crypto_major avg `1.5097` n `8`; equity avg `-0.1195` n `198`; fx avg `-0.0318` n `6`; index avg `-0.041` n `27`; metal avg `0.1046` n `21`; unknown avg `104.6671` n `1110`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1123`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0915`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0873`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0846`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0837`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0807`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0797`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0789`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0772`, n `668`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `0.0673`, n `668`, weak_sample_signal
