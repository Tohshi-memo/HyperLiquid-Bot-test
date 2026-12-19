# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T05:52:33.175291+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0312` n `13`; crypto_alt avg `0.2088` n `240`; crypto_major avg `0.3449` n `8`; equity avg `0.0402` n `170`; fx avg `0.0` n `6`; index avg `-0.0004` n `27`; metal avg `0.0088` n `21`; unknown avg `3.3957` n `1280`
- 1h: commodity avg `0.004` n `13`; crypto_alt avg `0.224` n `240`; crypto_major avg `0.5175` n `8`; equity avg `0.0601` n `170`; fx avg `0.0` n `6`; index avg `0.0021` n `27`; metal avg `0.007` n `21`; unknown avg `2.9806` n `1254`
- 4h: commodity avg `-0.1055` n `13`; crypto_alt avg `0.3919` n `240`; crypto_major avg `0.1346` n `8`; equity avg `-0.0704` n `170`; fx avg `0.001` n `6`; index avg `0.0117` n `27`; metal avg `0.0066` n `21`; unknown avg `0.5163` n `1227`
- 24h: commodity avg `-0.1165` n `13`; crypto_alt avg `3.961` n `240`; crypto_major avg `5.8008` n `8`; equity avg `4.0869` n `170`; fx avg `0.007` n `6`; index avg `0.3275` n `27`; metal avg `0.1184` n `21`; unknown avg `237.8145` n `949`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1119`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0828`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0826`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.082`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0786`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0775`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.076`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0727`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0693`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0673`, n `668`, weak_sample_signal
