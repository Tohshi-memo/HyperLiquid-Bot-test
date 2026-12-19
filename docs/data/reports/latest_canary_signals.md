# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T04:52:31.585148+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0337` n `13`; crypto_alt avg `0.0992` n `240`; crypto_major avg `-0.093` n `8`; equity avg `-0.003` n `170`; fx avg `-0.0007` n `6`; index avg `0.0011` n `27`; metal avg `0.0017` n `21`; unknown avg `68.3979` n `1280`
- 1h: commodity avg `-0.0812` n `13`; crypto_alt avg `0.184` n `240`; crypto_major avg `-0.0968` n `8`; equity avg `0.0106` n `170`; fx avg `-0.003` n `6`; index avg `-0.0004` n `27`; metal avg `0.0024` n `21`; unknown avg `0.4571` n `1234`
- 4h: commodity avg `-0.1005` n `13`; crypto_alt avg `0.9729` n `240`; crypto_major avg `0.7287` n `8`; equity avg `-0.0148` n `170`; fx avg `0.0044` n `6`; index avg `0.0087` n `27`; metal avg `0.0236` n `21`; unknown avg `8.128` n `1227`
- 24h: commodity avg `-0.1039` n `13`; crypto_alt avg `3.4976` n `240`; crypto_major avg `5.302` n `8`; equity avg `3.7476` n `170`; fx avg `0.0136` n `6`; index avg `0.2974` n `27`; metal avg `0.1255` n `21`; unknown avg `215.6168` n `947`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1134`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0826`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0825`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0823`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0792`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0784`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0764`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0733`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `0.0701`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0694`, n `668`, weak_sample_signal
