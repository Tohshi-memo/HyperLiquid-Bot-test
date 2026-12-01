# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T20:37:36.200145+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0176` n `13`; crypto_alt avg `0.066` n `240`; crypto_major avg `0.0334` n `8`; equity avg `0.2158` n `168`; fx avg `0.0016` n `6`; index avg `0.0192` n `27`; metal avg `0.0053` n `21`; unknown avg `1.3213` n `1264`
- 1h: commodity avg `0.0284` n `13`; crypto_alt avg `-0.0952` n `240`; crypto_major avg `-0.1088` n `8`; equity avg `0.084` n `168`; fx avg `0.0048` n `6`; index avg `0.0335` n `27`; metal avg `0.0187` n `21`; unknown avg `6.7647` n `1254`
- 4h: commodity avg `-0.2497` n `13`; crypto_alt avg `-0.1201` n `240`; crypto_major avg `0.2605` n `8`; equity avg `0.7792` n `168`; fx avg `0.0545` n `6`; index avg `0.0784` n `27`; metal avg `0.0861` n `21`; unknown avg `8.2675` n `1236`
- 24h: commodity avg `1.2333` n `13`; crypto_alt avg `3.2532` n `240`; crypto_major avg `3.4479` n `8`; equity avg `3.2944` n `168`; fx avg `0.121` n `6`; index avg `0.253` n `27`; metal avg `0.0985` n `21`; unknown avg `45.0697` n `1084`

## Correlations

- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0845`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0809`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0728`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0715`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0688`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0664`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0609`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0542`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.054`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0491`, n `668`, weak_sample_signal
