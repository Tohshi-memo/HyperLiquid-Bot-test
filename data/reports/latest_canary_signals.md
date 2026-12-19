# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T06:37:33.378979+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0029` n `13`; crypto_alt avg `0.0876` n `240`; crypto_major avg `0.1519` n `8`; equity avg `0.0508` n `170`; fx avg `0.0` n `6`; index avg `-0.0069` n `27`; metal avg `-0.0012` n `21`; unknown avg `0.025` n `1278`
- 1h: commodity avg `-0.0316` n `13`; crypto_alt avg `0.1326` n `240`; crypto_major avg `0.2264` n `8`; equity avg `0.0971` n `170`; fx avg `-0.0017` n `6`; index avg `-0.007` n `27`; metal avg `0.0003` n `21`; unknown avg `-0.0786` n `1234`
- 4h: commodity avg `-0.0887` n `13`; crypto_alt avg `0.3088` n `240`; crypto_major avg `0.2457` n `8`; equity avg `0.1244` n `170`; fx avg `-0.0031` n `6`; index avg `0.0026` n `27`; metal avg `-0.0009` n `21`; unknown avg `0.3` n `1210`
- 24h: commodity avg `-0.101` n `13`; crypto_alt avg `3.8858` n `240`; crypto_major avg `5.6501` n `8`; equity avg `4.0889` n `170`; fx avg `0.0238` n `6`; index avg `0.326` n `27`; metal avg `0.0932` n `21`; unknown avg `215.8573` n `947`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1115`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0837`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0832`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0826`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0796`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0783`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0777`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0733`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0697`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0696`, n `668`, weak_sample_signal
