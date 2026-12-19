# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T09:37:48.208749+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0054` n `13`; crypto_alt avg `0.0094` n `240`; crypto_major avg `0.0235` n `8`; equity avg `0.014` n `170`; fx avg `-0.0001` n `6`; index avg `0.0` n `27`; metal avg `0.0046` n `21`; unknown avg `1.2478` n `1276`
- 1h: commodity avg `-0.0067` n `13`; crypto_alt avg `0.0149` n `240`; crypto_major avg `-0.2729` n `8`; equity avg `-0.0294` n `170`; fx avg `-0.0008` n `6`; index avg `-0.0029` n `27`; metal avg `-0.0014` n `21`; unknown avg `0.801` n `1220`
- 4h: commodity avg `-0.0381` n `13`; crypto_alt avg `0.5897` n `240`; crypto_major avg `0.433` n `8`; equity avg `0.0496` n `170`; fx avg `-0.0175` n `6`; index avg `0.0017` n `27`; metal avg `0.0204` n `21`; unknown avg `0.2268` n `1166`
- 24h: commodity avg `0.1493` n `13`; crypto_alt avg `4.5514` n `240`; crypto_major avg `5.76` n `8`; equity avg `2.9314` n `170`; fx avg `-0.0596` n `6`; index avg `0.2012` n `27`; metal avg `0.2997` n `21`; unknown avg `13.5056` n `973`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1175`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0869`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0817`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0802`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0787`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0754`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0752`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.073`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0697`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.066`, n `668`, weak_sample_signal
