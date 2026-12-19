# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T08:52:30.864353+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0099` n `13`; crypto_alt avg `-0.0611` n `240`; crypto_major avg `-0.163` n `8`; equity avg `-0.0068` n `170`; fx avg `0.0` n `6`; index avg `-0.0022` n `27`; metal avg `-0.0032` n `21`; unknown avg `-0.052` n `1282`
- 1h: commodity avg `0.0016` n `13`; crypto_alt avg `0.103` n `240`; crypto_major avg `-0.1619` n `8`; equity avg `-0.0342` n `170`; fx avg `0.0068` n `6`; index avg `-0.0039` n `27`; metal avg `0.0163` n `21`; unknown avg `0.1322` n `1226`
- 4h: commodity avg `0.0135` n `13`; crypto_alt avg `0.5261` n `240`; crypto_major avg `0.717` n `8`; equity avg `0.0921` n `170`; fx avg `-0.0167` n `6`; index avg `0.0049` n `27`; metal avg `0.0168` n `21`; unknown avg `1.116` n `1204`
- 24h: commodity avg `0.1354` n `13`; crypto_alt avg `4.2599` n `240`; crypto_major avg `5.8988` n `8`; equity avg `3.352` n `170`; fx avg `-0.0429` n `6`; index avg `0.2428` n `27`; metal avg `0.1332` n `21`; unknown avg `207.17` n `991`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1168`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0854`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0818`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0813`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0809`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0792`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0755`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0727`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0698`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0687`, n `668`, weak_sample_signal
