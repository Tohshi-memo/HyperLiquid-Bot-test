# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T00:07:47.196113+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0041` n `13`; crypto_alt avg `-0.0436` n `240`; crypto_major avg `-0.2029` n `8`; equity avg `0.003` n `170`; fx avg `0.0027` n `6`; index avg `0.0052` n `27`; metal avg `0.0017` n `21`; unknown avg `0.3409` n `1258`
- 1h: commodity avg `-0.007` n `13`; crypto_alt avg `-0.15` n `240`; crypto_major avg `-0.1702` n `8`; equity avg `0.0172` n `170`; fx avg `-0.0008` n `6`; index avg `0.0053` n `27`; metal avg `0.0031` n `21`; unknown avg `0.4287` n `1258`
- 4h: commodity avg `0.0323` n `13`; crypto_alt avg `0.8618` n `240`; crypto_major avg `0.5049` n `8`; equity avg `0.0519` n `170`; fx avg `0.0042` n `6`; index avg `0.0083` n `27`; metal avg `0.0064` n `21`; unknown avg `1.8332` n `1106`
- 24h: commodity avg `-0.061` n `13`; crypto_alt avg `1.7995` n `240`; crypto_major avg `2.1366` n `8`; equity avg `0.1867` n `170`; fx avg `0.0081` n `6`; index avg `0.0175` n `27`; metal avg `0.0337` n `21`; unknown avg `10.1905` n `939`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.114`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0871`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0814`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.073`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0677`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0637`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0636`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0632`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0614`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0601`, n `668`, weak_sample_signal
