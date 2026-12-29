# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T16:22:34.877707+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0237` n `13`; crypto_alt avg `0.3293` n `240`; crypto_major avg `0.0681` n `8`; equity avg `-0.1414` n `206`; fx avg `-0.0041` n `6`; index avg `-0.0021` n `27`; metal avg `-0.0434` n `21`; unknown avg `3.8358` n `1412`
- 1h: commodity avg `-0.1798` n `13`; crypto_alt avg `0.2844` n `240`; crypto_major avg `0.3282` n `8`; equity avg `-0.2358` n `206`; fx avg `-0.0545` n `6`; index avg `-0.0053` n `27`; metal avg `-0.0745` n `21`; unknown avg `1.3729` n `1364`
- 4h: commodity avg `-0.0702` n `13`; crypto_alt avg `0.0083` n `240`; crypto_major avg `-0.1455` n `8`; equity avg `-0.2905` n `206`; fx avg `-0.0606` n `6`; index avg `-0.0292` n `27`; metal avg `-0.4255` n `21`; unknown avg `1.4909` n `1366`
- 24h: commodity avg `-0.0618` n `13`; crypto_alt avg `1.4979` n `240`; crypto_major avg `-0.2396` n `8`; equity avg `0.56` n `206`; fx avg `-0.1062` n `6`; index avg `0.0348` n `27`; metal avg `-0.0265` n `21`; unknown avg `1.5081` n `1132`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1336`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.132`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1296`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1163`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1146`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0887`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0844`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0807`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0801`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0793`, n `668`, weak_sample_signal
